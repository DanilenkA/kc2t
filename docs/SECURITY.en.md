# SECURITY

[Русский](SECURITY.md) | English

## What kc2t protects

kc2t is the second factor of the browser login in a Keycloak realm and the owner
of the password-reset flow. A password alone does not complete a login. Keycloak
runs the `kc2t-telegram` step, which creates a challenge and waits for the button
in the user's Telegram chat.

The trust boundaries and the request paths are in
[docs/ARCHITECTURE.md](ARCHITECTURE.en.md).

## Threat model

| Threat | Mitigation |
| --- | --- |
| Stolen password | The login waits for the Telegram confirmation. The challenge is bound to one token and one nonce and expires after 120 seconds |
| Stolen Telegram account | An AD administrator changes or clears `kc2tTelegramId`. The old binding stops working for logins, the Mini App and the cabinet |
| Replay of a confirmation | The challenge token is single use. A second consume answers 409 and never a success |
| Enumerating accounts | `/forgot` answers the same for an existing and a missing account. The reference link carries an empty id for a request that created nothing |
| Brute force on recovery codes | Five wrong codes lock the account for 15 minutes. Attempts are counted from `audit`, not from a mutable counter |
| Brute force on a reset link | A link is valid for 15 minutes and cancels after five failed submissions |
| Session theft in the cabinet | The sealed cookie is bound to the account. Every page request rechecks `kc2tTelegramId` and the chat, or the login and the group |
| Token leak from a log | Tokens, passwords and DSNs are never logged. A handler returns a fixed code and keeps the backend text for the log only |
| Compromised service account | `svc-kc2t` can reset and change passwords inside the delegated user OU only. It cannot write `pwdLastSet` and has no generic write on the domain |
| Replay of Mini App data | `initData` is HMAC-signed with the bot token, `auth_date` must be no older than 5 minutes, and the clock tolerance is 60 seconds |
| Forged client address | Forwarding headers are accepted only from `KC2T_TRUSTED_PROXIES`; an untrusted peer cannot choose its audit IP or rate-limit bucket |
| Spoofed SMTP sender or relay abuse | The SMTP listener is inbound only, accepts no relay and sends no outbound mail; it binds an internal address in the closed contour behind the host firewall, optionally requires AUTH PLAIN LOGIN with one shared system account, and only accepts an exact AD `userPrincipalName` with a valid Telegram binding and activated chat |

## Fail closed

Every dependency failure ends in a refusal, never in a bypass:

- the API is unreachable: the provider shows the service-unavailable page;
- the challenge expired or was consumed: the failure page;
- Telegram delivery fails: the login fails closed and the user is asked to retry;
- AD is unreachable: the login cannot resolve the user and the provider refuses;
- the lease is lost: the replica stops delivering messages; HTTP keeps serving.

A soft refusal (rate limit, delivery problem) does not count as a failed login
attempt in Keycloak. The user sees the form or the wait page again.

## Tokens and secrets

| Secret | Where | Who reads it |
| --- | --- | --- |
| SPI token | `/etc/kc2t/service-token` 0600 `kc2t`, `/etc/keycloak/kc2t-provider-token` 0640 `keycloak` | the service and the provider |
| Master key (seals DB values and cookies) | `/etc/kc2t/secret.key` 0600 | the service |
| Recovery-code HMAC key | `/etc/kc2t/recovery-code.key` 0600 | the service |
| Admin API token | `/etc/kc2t/admin-token` 0600 | `kc2tctl` and the service |
| Telegram bot token | `/etc/kc2t/telegram-bot-token` 0600 | the service only |
| SMTP AUTH password | `/etc/kc2t/smtp-auth-password` 0600 (optional) | the service only |
| Client secrets | `/etc/kc2t/oidc-client-secret`, `/etc/kc2t/keycloak-client-secret` 0600 | the service |
| AD bind password | `/etc/kc2t/ad-bind-password` 0600 | the service |

`/etc/kc2t` is 0750 `root:kc2t`. The provider token lives outside it because
Keycloak runs as `keycloak` and must not read the directory. The service refuses
a secret file with any group or world bits.

`secret.key` and `recovery-code.key` are part of every backup and cannot be
rotated in place: rotating them invalidates sealed values or stored HMACs. A
rotation is a data migration, not a routine key change.

The bot token is the HMAC key of `initData`. Rotating it in BotFather invalidates
every open Mini App page, and a delivery that still uses the old token fails. The
new value goes to both replicas and the service restarts.

The admin API has its own token. Without it, `/admin/v1/*` answers 503 while
`/metrics` and the probes stay available.

Rotation procedures for the bot, SPI, admin, client and AD secrets and the shared
SMTP AUTH password are in
[docs/OPERATIONS.md](OPERATIONS.en.md#secret-rotation).

## Service account

`svc-kc2t` has delegated reset and change password on the user OU and nothing
else. It does not write `kc2tTelegramId` and does not have generic write on the
domain. The service uses it over LDAPS only; plain LDAP is refused at
configuration load.

The service account cannot write `pwdLastSet`. An administrative reset therefore
reports `forced_change: false`, and the user is not forced to choose a new
password at the next login. Do not describe the reset as a temporary password
that must be changed.

## PII and retention

The service stores:

| Table | Content | Retention |
| --- | --- | --- |
| `challenges` | user login, token hash, kind, status, timestamps, IP, user agent | 30 days |
| `chats` | Telegram chat id, `kc2tTelegramId`, activation time, timezone offset | kept while the binding exists |
| `password_resets` | challenge reference, status, attempts, expiry | with the challenge |
| `audit` | actor, action, details, timestamp, IP | 365 days |
| `leases` | owner, epoch, expiry | replaced in place |
| `email_messages` | UPN, username, Telegram id, envelope sender, From/To headers, subject, body, source IP, status, attempts | 30 days; body cleared on delivery |

The delivery rows are kept for 7 days; `email_messages` rows are kept for 30
days and the body is cleared after successful delivery. A pending challenge is
never removed by the sweep, so a stale row cannot hide behind retention while its
Telegram message is still alive.

Password values, recovery codes in clear and bot tokens are never stored.
Recovery codes are stored as HMAC-SHA256 with a key outside the database.

## Rate limits

| Limit | Value | State |
| --- | --- | --- |
| Resend for the same kind | 60 seconds | `challenges` rows |
| Challenges per user, all kinds | 3 in 5 minutes | `challenges` rows |
| Forgot requests per username | 3 in 15 minutes | `audit` |
| Forgot requests per IP | 10 in 15 minutes | `audit` |
| Recovery-code failures | 5, then 15-minute lock | `audit` |
| Mini App exchange attempts | 10 per minute per address | in memory |

A rate-limit refusal is `429` with `Retry-After`. The provider shows the
rate-limited page with the number of seconds. It is not a failed password
attempt.

## Reverse proxy trust

Forwarding headers cross a trust boundary only from `KC2T_TRUSTED_PROXIES`.
That list accepts CIDRs, rejects bare addresses and normalizes IPv4-mapped
IPv6. `CF-Connecting-IP`, `X-Real-IP` and XFF from any other peer are ignored,
so a direct client cannot choose its audit IP or move into another rate-limit
bucket. Two clients behind one trusted proxy keep separate buckets.

Angie must replace forwarding headers with its resolved `$remote_addr`; blindly
appending with `$proxy_add_x_forwarded_for` preserves spoofed input. The legacy
`KC2T_TRUST_PROXY=true` without a CIDR list accepts only `CF-Connecting-IP` and
exists for old installations, not as a substitute for the explicit list.

`KC2T_PUBLIC_URL` is the fixed external HTTPS origin and is required at start;
it is never derived from request headers. kc2t does not terminate TLS and
listens on plain HTTP behind the trusted proxy or tunnel. `KC2T_ADMIN_ADDR` stays
on loopback, and public proxies reject health, metrics and admin routes.
Password-reset and fallback responses carry `Cache-Control: no-store`; public
pages send a strict CSP with `style-src 'self'`. The full contract is in
[docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md).

## SMTP notification gateway

The optional SMTP listener (`KC2T_SMTP_ADDR`) is plain TCP on port 25 without
TLS, STARTTLS or certificates. It is intended only for equipment in a closed
network segment: the closed contour, the internal node bind and the host firewall
are the access control for the listener. Restrict TCP port 25 to the equipment
and monitoring hosts with the host firewall and bind an explicit internal node
address (not `0.0.0.0:25` when a local MTA owns `127.0.0.1:25`). On two nodes each
listener binds its own node address; if an internal TCP VIP/NLB gives equipment
one stable endpoint, it must be reachable only from the closed equipment
networks and pass only TCP/25 to the two node addresses. Never publish the port
through Angie or the Cloudflare Tunnel and never expose it to an untrusted
network.

- **Optional AUTH.** `KC2T_SMTP_AUTH_USERNAME` with
  `KC2T_SMTP_AUTH_PASSWORD` or `KC2T_SMTP_AUTH_PASSWORD_FILE` enables
  `AUTH PLAIN LOGIN` for one shared system account; both empty keeps AUTH off
  and unadvertised. AUTH runs on plain port 25 without TLS by the closed-contour
  decision, so the shared password has the protection of the network boundary;
  use a dedicated password and never reuse another service credential. The
  login and password are compared in constant time over SHA-256. With AUTH
  enabled, `MAIL FROM` refuses an unauthenticated session with
  `530 5.7.0 Authentication required`, wrong credentials get
  `535 5.7.8 Authentication failed`, `RSET` keeps the session authenticated and
  `QUIT` or a new connection resets it. The password is never written to logs, errors, audit
  details or SMTP replies; an error only names the variable. Rotation of the
  shared password is described in
  [docs/OPERATIONS.md](OPERATIONS.en.md#secret-rotation).
- **No relay and no reply.** The service accepts a message only for local
  delivery to a Telegram chat. It never opens an outbound SMTP connection,
  never forwards to another host, and has no reply path, `ForceReply` button
  or second `getUpdates` consumer.
- **Recipient allow check.** `RCPT TO` must name the exact AD
  `userPrincipalName` of a user with a non-empty valid `kc2tTelegramId` and an
  activated, unblocked chat; the `mail` attribute is not used as a fallback. The
  SMTP reply is one neutral `550` for every permanent refusal, so a client
  cannot tell an unknown user from a missing ID, inactive chat or blocked bot.
  The internal reason is kept in the `email.rejected` audit event and the
  metrics label; it carries no body.
- **No attachments, no markup.** MIME attachments, inline images and other
  non-text parts are discarded and never stored or sent. An HTML-only message
  is converted to plain text. The Telegram text is fixed plain text with
  `From:`, `To:` and `Subject:` lines, capped at 4096 runes.
- **Body handling.** The message body is never written to logs or audit
  details. It is stored only in `email_messages` while the message waits for
  delivery or after a failed attempt; a successful delivery clears the body
  immediately and removes all triggers from the Telegram message. Audit events
  and metrics carry metadata, source IP and outcome only, with no message body
  and no token.
- **Resource limits.** The listener caps a message at 1 MiB, 10 recipients, 16
  concurrent sessions, 5 minutes of read time and 30 seconds of write time.
  These protocol limits are constants, not sender or content filters; there
  are no filter rules or spambox.

## Telegram takeover

An attacker with the Telegram account can confirm logins until the binding is
changed. The reaction is an AD action, not a kc2t action:

1. A domain administrator clears or replaces `kc2tTelegramId` on the account.
2. The next login cannot find the user by the old ID. The Mini App and the open
   cabinet session close on their next request.
3. Review `audit` for `challenge.approved`, `admin.password_reset` and
   `password_reset.completed` in the window. Reset the password and revoke the
   Keycloak sessions.

The right to write the attribute is not delegated to users or support. The
responsibility for the reaction sits with the AD administrators.

## Reporting

Security issues go to the owner of the installation, not into a public issue.
Do not paste tokens, DSNs or password values into tickets. Name the file and the
node instead.
