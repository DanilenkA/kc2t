# ARCHITECTURE

[Русский](ARCHITECTURE.md) | English

## Purpose

kc2t adds Telegram as the second factor to a Keycloak realm and owns the
password-reset and recovery flows around it. It does not replace Keycloak: the
passwords, roles, sessions and the browser redirect stay in Keycloak. kc2t keeps
the Telegram binding, the confirmation state and the reset links. It also has an
optional plain SMTP notification receiver for equipment in a closed contour.

## Components

| Component | Runs where | Responsibility |
| --- | --- | --- |
| `kc2t-provider.jar` | inside Keycloak | the `kc2t-telegram` authenticator, the waiting page, polling, recovery-code form, themes `kc2t` and `kc2t-v2` |
| `kc2t` | one process per node | plain HTTP pages, SPI API, Telegram bot, LDAPS client, Keycloak Admin client, optional plain SMTP notification receiver |
| PostgreSQL | shared database | challenges, chats, reset links, recovery codes, audit, leases, SMTP email queue |
| AD DS 2025 | domain controllers | user profile, `kc2tTelegramId`, group membership, password write |
| Keycloak | one or two nodes | realm, LDAP federation, OIDC provider for the cabinet, session logout |
| Reverse proxy | Angie reverse proxy or Cloudflare Tunnel (`cloudflared`) | public HTTPS edge for Keycloak and kc2t; both options are supported |

The provider and the service talk over HTTP with a shared bearer token. The
browser never calls the SPI API; it only sees the Keycloak pages and the kc2t
pages. kc2t does not terminate TLS: it listens on plain HTTP behind a trusted
proxy or tunnel, and `KC2T_PUBLIC_URL` fixes the external HTTPS origin. The
supported deployment scheme sets `browserFlow=kc2t browser` realm-wide and
`kc2t.forgot.url=https://<public-host>/forgot` in every realm; the supported
ingress options are an Angie reverse proxy and a Cloudflare Tunnel on one public
hostname.

## Trust boundaries

| Boundary | What crosses it | Control |
| --- | --- | --- |
| Browser to Keycloak | password, OIDC callback | Keycloak TLS at the proxy, realm policies, `prompt=login` |
| Browser to kc2t | forgot form, reset form, cabinet pages, Mini App exchange | sealed cookies, CSRF token, TLS at the proxy or tunnel |
| Keycloak to kc2t | challenge create, state, consume, recovery verify | one listener `KC2T_HTTP_ADDR`, bearer service token, listener contract in [docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md) |
| kc2t to Telegram | messages, buttons, `getUpdates` | bot token, one polling owner |
| kc2t to AD | LDAPS bind, search, `unicodePwd` | `svc-kc2t`, limited delegation |
| kc2t to PostgreSQL | DSN, queries | database credentials, network policy |
| Equipment to kc2t SMTP | envelope sender, recipients, message body, optional AUTH credentials | closed contour, bind address `KC2T_SMTP_ADDR` and host firewall, plain port 25 without TLS, optional AUTH PLAIN LOGIN for one shared account, size/recipient/session limits |
| Operator to kc2t | `kc2tctl`, metrics, probes | private listener `KC2T_ADMIN_ADDR` (`127.0.0.1:8081` by default), admin token |

## Listener contract

`KC2T_HTTP_ADDR` is the single public and SPI HTTP listener. Its default is
`127.0.0.1:8080`. `KC2T_ADMIN_ADDR` is a separate private listener and stays on
loopback; its default is `127.0.0.1:8081`. Both the reverse proxy and the
Keycloak SPI reach the same HTTP listener through the layout described in
[docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md):

- single node: loopback bind for a local proxy, Keycloak and SPI;
- two nodes behind Angie: `0.0.0.0:8090` with the host firewall allowing only
  loopback and the Angie source, and `service_url=http://127.0.0.1:8090` in
  the realm execution config on both nodes;
- node-address bind: the firewall allows only the proxy and loopback, and the
  SPI `service_url` is the address reachable from both Keycloak nodes.

`KC2T_SMTP_ADDR` is a separate optional plain TCP SMTP listener, distinct from
the HTTP listener `KC2T_HTTP_ADDR`. It is empty by default (off). In the closed
contour it binds an explicit internal node address on port 25, usually
`<node-ip>:25`; when a local MTA already owns `127.0.0.1:25`, do not bind
`0.0.0.0:25`. The listener is never an HTTP proxy upstream or a tunnel origin.
The bind address and the host firewall are its security boundary. On two nodes
each listener binds its own node address; an internal TCP VIP/NLB or DNS name in
front of both nodes gives equipment one stable endpoint and belongs to
infrastructure outside kc2t: the service owns no data plane and does not create
the VIP. The systemd unit grants `CAP_NET_BIND_SERVICE` so the process can listen
on port 25. Optional SMTP AUTH (`KC2T_SMTP_AUTH_USERNAME` with
`KC2T_SMTP_AUTH_PASSWORD` or `KC2T_SMTP_AUTH_PASSWORD_FILE`) adds
`AUTH PLAIN LOGIN` for one shared system account without TLS, by closed-contour
decision.

There is no hidden NAT or DNAT in the product.

## Browser login

1. The user opens the cabinet. The client sends the authorization request with
   `response_type=code`, `state`, `nonce`, PKCE S256 and `prompt=login`.
2. kc2t stores the request in a sealed cookie for 10 minutes and redirects to
   Keycloak.
3. The realm-wide `browserFlow` is `kc2t browser`; Keycloak runs that flow:
   `auth-cookie` is `ALTERNATIVE` and the `kc2t forms` subflow is `ALTERNATIVE`.
   Inside `kc2t forms`, the Username Password Form and `kc2t-telegram` are both
   `REQUIRED`.
4. `kc2t-telegram` calls `POST /api/v1/challenges` with the user login and
   locale. The service checks AD, the configured group (DN in
   `KC2T_AD_GROUP_DN`), the Telegram ID and the activated chat, then queues one
   message with Approve and Cancel buttons.
5. The waiting page reloads itself every 2 seconds and asks
   `GET /api/v1/challenges/{id}` with the per-challenge token. The challenge
   expires after 120 seconds.
6. The button press approves or denies the challenge. The provider consumes an
   approved challenge exactly once with `POST /api/v1/challenges/{id}/consume`
   and calls `context.success()`.
7. Keycloak redirects to `/auth/callback`. kc2t checks `state`, exchanges the
   code with the PKCE verifier, verifies the ID token signature and claims, and
   opens the cabinet session.

A repeated consume answers 409. An unknown status, a timeout or a non-2xx answer
fails the login closed.

## Mini App login

The Telegram web view cannot keep a cross-domain Keycloak cookie. The Mini App
therefore skips the OIDC redirect:

1. `/tma` loads the Mini App page and sends the Telegram `initData` to
   `POST /auth/tma` as a same-origin request.
2. The service rebuilds the HMAC from the bot token. `auth_date` must be no older
   than 5 minutes; the client clock may run 60 seconds ahead.
3. The service finds the AD user by `kc2tTelegramId`, checks the group and the
   activated chat, and opens the same sealed cabinet session for 2 hours.
4. Every later page request rechecks the Telegram binding, the chat and the
   group. A changed attribute, a blocked bot or a removed group closes the
   cabinet on the next request.

A failed exchange answers `webapp_not_linked`, `webapp_not_activated`,
`access_denied` or `rate_limited`. The endpoint stops after 10 attempts per
minute per address.

## Forgot and reset

1. `POST /forgot` accepts a login or an email and always answers the same text:
   if the account exists and Telegram works, a message was sent.
2. The service applies the forgot limits, creates a password-reset challenge and
   returns a sealed reference. A request that created nothing still returns a
   reference with an empty id.
3. `/forgot/wait?ref=...` reloads every 2 seconds through a native `<meta
   refresh>` and shows `pending`, `sent` or `expired` for 2 minutes. The page
   cannot distinguish an existing account from a missing one.
4. The Telegram message approves the reset. The service creates a one-time link
   valid for 15 minutes and sends it to the same chat.
5. `/reset/{token}` shows the policy and the form. A successful submit writes
   `unicodePwd` through `svc-kc2t`, marks the link completed and logs out the
   Keycloak sessions.
6. Five failed submissions cancel the link. An expired or used link answers the
   state page, not a form.

`svc-kc2t` cannot write `pwdLastSet`. The reset is not marked as a forced
change; the answer carries `forced_change: false`, and the old password may keep
working for a short time.

## Recovery codes

A login that lost its Telegram path can use a recovery code on the waiting page:

1. The provider posts the typed code to `POST /api/v1/recovery/verify`.
2. The service normalises the code, finds it in the active batch, and marks it
   used in one transaction.
3. Generation of a new batch requires a separate Telegram confirmation. Ten codes
   of 10 base32 characters are shown once; the previous batch is revoked.
4. Five wrong codes lock the account for 15 minutes. The counter is derived from
   `audit`, so a restart does not reset it.

The codes are stored as HMAC-SHA256 with `recovery-code.key`, which lives outside
the database.

## SMTP notification gateway

1. Equipment and old software in the closed contour send plain SMTP to the node
   on `KC2T_SMTP_ADDR` (port 25). The listener supports `HELO`/`EHLO`,
   `MAIL FROM` including the empty reverse path `<>`, `RCPT TO`, `DATA`, `RSET`,
   `NOOP`, `QUIT` and `SIZE`; it opens no outbound SMTP connection and never
   relays a message.
2. When SMTP AUTH is enabled (`KC2T_SMTP_AUTH_USERNAME` with
   `KC2T_SMTP_AUTH_PASSWORD` or `KC2T_SMTP_AUTH_PASSWORD_FILE`), `EHLO`
   advertises `AUTH PLAIN LOGIN` and the listener requires successful
   authentication before `MAIL FROM`: `530 5.7.0 Authentication required`
   without it, `535 5.7.8 Authentication failed` for wrong credentials. One
   shared system account serves all equipment; the credentials are compared in
   constant time over SHA-256, and the password never appears in a log, error or
   SMTP reply. `RSET` keeps authentication, `QUIT` or a new connection resets
   it. With both variables empty AUTH is off and unadvertised. AUTH runs over
   plain TCP on port 25 without TLS by the closed-contour decision.
3. On `RCPT TO` the full envelope address is matched against the exact AD
   `userPrincipalName` with `FindUserByUPN`; the `mail` attribute is not used as
   a fallback. The directory result must carry a non-empty valid
   `kc2tTelegramId`, and `ChatByTelegramID` must return an activated, unblocked
   chat. Any other recipient gets one neutral `550` before `DATA` and an
   `email.rejected` audit event without the message body. A directory or chat
   lookup outage answers `451`.
4. On `DATA` enmime parses the MIME message into `From` (the header, else the
   envelope sender, else an explicit marker), `To` (the header, else the
   envelope recipients), `Subject` and the plain text body. Attachments and
   inline parts are ignored; an HTML-only message is down-converted to plain
   text by enmime. Headers are collapsed to one line.
5. The Telegram text is fixed plain text:

   ```text
   From: <from>
   To: <to>
   Subject: <subject>

   <body>
   ```

   If the result exceeds 4096 runes, it is cut by rune and ends with
   `[truncated]`. There is no `parse_mode`, `ForceReply` or inline keyboard.
6. One `email_messages` row per envelope recipient is inserted in one
   transaction, and only then the server answers `250 OK`. A queue write failure
   answers `451` with a neutral message. The text body is stored only while the
   message is queued or failed and is cleared on successful delivery;
   attachments are never stored.
7. The background worker runs under the `telegram-poller` lease. It selects
   queued rows with `attempts < 3` and `next_at <= now`, claims a row by moving
   `next_at` into the future, sends the text through the existing bot
   `SendText` (no second `getUpdates` consumer), and records the result. A
   failed send retries with 5, 15 and 45 second backoff and marks the row
   `failed` after the third attempt. A blocked bot marks the chat blocked.
8. Both nodes may accept SMTP connections when configured, each bound to its
   own internal address on port 25. An internal TCP VIP/NLB/DNS endpoint in
   front of both nodes gives equipment one stable address; kc2t owns no data
   plane and does not create that VIP. The shared PostgreSQL queue and the
   `next_at` claim prevent two workers from sending one row; a graceful stop
   closes the listener and leaves queued rows for the next lease holder. Audit
   actions `email.received`, `email.delivered`, `email.failed` and
   `email.rejected` and the `kc2t_email_*` metrics record outcomes without the
   body. Listener limits: 1 MiB per message, 10 recipients, 16 concurrent
   sessions, 5 minutes of read time and 30 seconds of write time.

## Cabinet session and revocation

| Value | Lifetime | Storage |
| --- | --- | --- |
| Authorization request (state, nonce, PKCE verifier) | 10 minutes | sealed cookie `Path=/auth`, `SameSite=None; Secure` |
| Cabinet session | 8 hours | sealed cookie `HttpOnly; Secure; SameSite=Lax` |
| Mini App session | 2 hours | the same sealed session format |
| `id_token_hint` for logout | 12 hours | sealed cookie `Path=/auth` |

The session is encrypted with AES-256-GCM under `secret.key`. It is not a bearer
token by itself: every cabinet page calls `AuthorizeSession`, which rechecks the
directory. A webapp session rechecks `kc2tTelegramId`, the chat and the group; a
browser session rechecks the login and the group. A failed recheck writes
`cabinet.access_denied` and ends the session.

## Data model

Schema version 6. Migrations are additive; an older binary keeps serving.

| Table | Key fields | Purpose |
| --- | --- | --- |
| `challenges` | id, token hash, kind, realm, user key, Telegram id, nonce, status, expiry | one confirmation request |
| `chats` | Telegram id, activation time, blocked time, timezone offset | a bot chat that pressed Start |
| `deliveries` | challenge id, attempts, next attempt, last error | Telegram send queue |
| `password_resets` | challenge id, token hash, status, attempts, expiry | one-time reset links |
| `recovery_batches`, `recovery_codes` | user key, batch, code HMAC, used time | recovery codes |
| `audit` | ts, realm, user key, username, challenge id, action, details, ip | decisions and access checks |
| `leases` | name, owner, epoch, acquired, renewed, expires | background role |
| `email_messages` | id, user key, UPN, username, Telegram id, envelope sender, From/To headers, subject, body, source IP, `received_at`, status, `attempts`, `next_at`, `last_error`, `sent_at` | inbound SMTP notification queue |

Retention: challenges 30 days, audit 365 days, deliveries 7 days, email
messages 30 days. A pending challenge is never removed; the text body of a
delivered email message is cleared immediately after the send.

## HA and the lease

HTTP is active/active on both nodes. The background role is exclusive:

- `telegram-poller` is a row in `leases` with an epoch;
- acquisition is conditional on an expired row or the same owner, and increments
  the epoch;
- the owner renews every 10 seconds and needs 30 seconds without a renewal to
  lose the role;
- the holder runs long polling, delivery retries, the SMTP email worker and
  retention;
- a graceful stop releases the role immediately; a crash costs up to 30 seconds.

Two pollers with the same bot token would cause `Conflict: terminated by other
getUpdates request`. The lease prevents that. Both nodes need the same
`secret.key` to read sealed cookies, and the same PostgreSQL for state.

## API surface

The public contract is `api/openapi.yaml`, version `0.3.1`. These paths are in
the contract:

| Path | Purpose |
| --- | --- |
| `GET /healthz` | liveness |
| `GET /readyz` | readiness, 503 when PostgreSQL is down |
| `POST /api/v1/challenges` | create a login challenge |
| `GET /api/v1/challenges/{id}` | read the state |
| `POST /api/v1/challenges/{id}/consume` | consume an approved challenge once |
| `POST /api/v1/recovery/verify` | check a recovery code |

The SPI side of the same calls is described in `provider/SPI-API.md`. The service
mirrors that document; a field change goes through the OpenAPI file first.

These paths are internal and are not in the public OpenAPI:

| Path | Purpose |
| --- | --- |
| `GET/POST /forgot`, `GET /forgot/wait` | forgot flow |
| `GET/POST /reset/{token}` | one-time reset |
| `GET /tma`, `POST /auth/tma` | Mini App entry and exchange |
| `/auth/login`, `/auth/callback`, `/auth/logout`, `/auth/signed-out` | cabinet OIDC |
| `/cabinet`, `/cabinet/password`, `/cabinet/recovery`, `/cabinet/history` | cabinet pages |
| `/admin/v1/*` | private admin API |
| `/metrics` | Prometheus on the private listener |

The contract types `ip` as IPv4. A request through a dual-stack proxy can carry
IPv6; the service stores the address as a string. Treat the field as display
data, not as an IPv4 assertion.

## Failure behaviour

- The API is unreachable: the provider shows the service-unavailable page.
- The challenge expired or was consumed: the failure page.
- Telegram delivery fails: up to 3 attempts, then `delivery_failed`; the login
  fails closed.
- AD is unreachable: the user cannot be resolved; the provider refuses.
- PostgreSQL is down: `/readyz` answers 503; the process stays up.
- The lease is lost: the replica stops background work; HTTP keeps serving.
- A rate limit or a delivery problem is a soft refusal: the user sees the form or
  the wait page, and Keycloak does not count a failed login attempt.
- SMTP AUTH is enabled and the client did not authenticate: `MAIL FROM` answers
  `530 5.7.0 Authentication required`; wrong credentials answer
  `535 5.7.8 Authentication failed` on `AUTH` without revealing the password.
- SMTP recipient checks fail: an unknown UPN, missing or invalid Telegram id, or
  an inactive/blocked chat answers a neutral `550` before `DATA`; an AD or
  database outage answers `451`.
- SMTP queue write fails on `DATA`: the server answers `451` and queues nothing.
  If Telegram delivery fails after `250`, the worker retries three times (5, 15
  and 45 seconds) and marks the row failed; there is no reply channel to the
  sender.

## Deployment forms

| Form | Shape | Use |
| --- | --- | --- |
| systemd single node | Keycloak, kc2t, PostgreSQL and one proxy on one host | small installation |
| systemd two nodes | two Keycloak and kc2t nodes, shared PostgreSQL and `secret.key`, one public hostname | HA |

The public product has no official Docker image or Docker Compose deployment.
It is an operating-system service plus a Keycloak provider; the administrator
provides AD DS, PostgreSQL, Keycloak, TLS termination, reverse proxy or tunnel,
DNS, firewalls and backups. Manual systemd steps are in
[deploy/README.md](../deploy/README.en.md) and [docs/INSTALL.md](INSTALL.en.md).

Limitations are described in [docs/OPERATIONS.en.md](OPERATIONS.en.md#limitations).
