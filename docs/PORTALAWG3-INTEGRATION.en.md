# kc2t Integration with AD DS, Keycloak and portalAWG3

[Русский](PORTALAWG3-INTEGRATION.md) | English

kc2t is a standalone product; this guide describes an optional integration with
portalAWG3 and does not limit kc2t to one portal.

A guide for an administrator who deploys the integration, verifies login and
rolls back changes without reading the source code. The base login model, roles,
`acr.loa.map`, Telegram binding and rollback are described in [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md). This
document describes the implementation order, component boundaries, proxy/HA and
limitations and refers to [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md) instead of repeating the same sections.

The names `kc2tTelegramId` and `acr=kc2t` belong to this integration. The value
`acr=kc2t` is an example for the Keycloak mapper, not a universal standard for
any IdP.

## 1. Components and data owners

```text
Browser / Telegram Mini App
        |
        v
portalAWG3 --OIDC--> Keycloak --kc2t provider--> kc2t
   |                    |                         |
   |                    |                         +--> Telegram Bot API
   |                    +--> AD DS / LDAPS <-------+
   +--> PostgreSQL                                  |
                            kc2t --> PostgreSQL ---+
```

The diagram shows component links, not the sequence of all traffic. The flows
are separate:

- OIDC browser flow: browser → portalAWG3 `/auth/oidc/...` → Keycloak (realm
  `<realm>`) → `kc2t-telegram` step → kc2t. kc2t sends a confirmation through
  the Telegram Bot API, the provider polls kc2t, after confirmation Keycloak
  returns a code, and portalAWG3 verifies the ID token.
- LDAP/LDAPS: Keycloak reads AD DS through federation; kc2t reads AD DS and
  resets the password over LDAPS with the `svc-kc2t` service account. In this
  integration portalAWG3 works over OIDC and receives data only from ID token
  claims; the portal's LDAP does not participate in login.
- Telegram confirmation/reset: kc2t → Telegram Bot API → user chat; approve or
  the confirmation button → kc2t. kc2t serves `/forgot`, `/forgot/wait`,
  `/reset/{token}`, `/tma` and the cabinet.
- Database queries: portalAWG3 → PostgreSQL (schema 32), kc2t → PostgreSQL
  (schema 5), Keycloak → its own database. The components do not share a schema
  and do not read each other's database.

| Component | Data owner | Responsibility |
| --- | --- | --- |
| AD DS | accounts, groups, the `kc2tTelegramId` attribute | authoritative Telegram ID binding; only a domain administrator writes the attribute |
| Keycloak | LDAP federation, browser flow, OIDC tokens | issues tokens, runs the flow, passes claims, computes `acr` from the session LoA and the client's `acr.loa.map`; does not store passwords |
| kc2t | Telegram confirmations, reset links, recovery codes, cabinet | confirms the second factor, resets the password over LDAPS, writes the audit trail, serves `/forgot`, `/reset`, `/forgot/wait`, `/tma` and the cabinet |
| portalAWG3 | profiles, roles, sessions | verifies the OIDC token, accepts only a trusted `acr`, creates or finds the profile, assigns roles by groups, uses the IdP as the source of the Telegram binding |

The kc2t provider does not set `acr` itself. The provider completes the
`kc2t-telegram` step and tells Keycloak that login succeeded; Keycloak's
`AcrProtocolMapper` computes `acr` from the session authentication level (LoA)
and the client's `acr.loa.map` attribute. portalAWG3 reads `acr` from the
validated ID token, not from query parameters or userinfo.

## 2. Realm, flow and clients

Example for realm `<realm>` and a second realm `<second-realm>`:
`KC2T_REALM=<realm>`, `KC2T_ALLOWED_REALMS=<realm>,<second-realm>`, portalAWG3
issuer `https://kc.example.com/realms/<realm>`.

- `KC2T_ALLOWED_REALMS` is the allowlist for reset/logout: public pages
  `/forgot`, `kc2tctl reset-password --realm` and session logout. It is not a
  list of OIDC issuers. The portal issuer remains
  `https://kc.example.com/realms/<realm>`.
- The supported scheme is realm-wide `browserFlow=kc2t browser` in every realm
  that uses kc2t. The template
  `deploy/keycloak/kc2t-realm.json.tmpl` sets `browserFlow: "kc2t browser"`;
  client-level `authenticationFlowBindingOverrides` are not required and are
  not used. All browser-flow clients in that realm pass the
  kc2t flow; a client that needs Keycloak's stock flow needs a separate realm.
- In the flow, `auth-cookie` and the `kc2t forms` subflow are siblings, both
  `ALTERNATIVE`; inside the subflow, `Username Password Form` and
  `kc2t-telegram` are `REQUIRED`. A Keycloak SSO cookie skips Telegram; `prompt=login`
  requires fresh authentication. `prompt=login` is a parameter of a specific
  authorization request, not a realm setting or client attribute; the kc2t
  cabinet adds it to every request. The portalAWG3 OIDC adapter adds only PKCE
  S256 and nonce and does not force `prompt=login` automatically. A fresh
  Telegram challenge cannot be promised on every portal login. Do not disable
  `auth-cookie` globally.

Client `portalawg3`:

| Parameter | Value |
| --- | --- |
| type | `confidential` |
| standard flow | enabled |
| PKCE | `S256`, required |
| Valid redirect URI | `https://vpn.example.com/auth/oidc/callback`, exact match |
| `acr.loa.map` | `{"kc2t":1}` |

Do not add a separate hostname for each ingress: the portal and Keycloak use one
external portal hostname and one Keycloak hostname.

Claims and mappers:

| Claim | Source and configuration | Purpose |
| --- | --- | --- |
| `preferred_username` | LDAP federation username = `sAMAccountName` without the domain | portal profile login; `UpsertIdentity` matches by `lower(login)` |
| `groups` | AD group mapper for `cn=awg3porta_*`, `full.path=false` | portal roles: `awg3porta_admin`, `awg3porta_operators`, `awg3porta_users` |
| `kc2tTelegramId` | user attribute mapper from the AD attribute of the same name | Telegram binding when `PORTAL_TELEGRAM_LINK_SOURCE=idp` |
| `acr` | `acr.loa.map={"kc2t":1}` and session LoA | trusted second factor; `amr` is not required |

- `{"kc2t":1}`: a fresh login through kc2t yields LoA 1 → `acr=kc2t`. A login
  with only the SSO cookie yields LoA 0 → `acr=0`; Telegram is not requested
  again, but with `auto` and `PORTAL_OIDC_TRUSTED_ACR=kc2t` portalAWG3 requires
  its own local MFA. This is not a bypass of the portal's second factor.
- `{"kc2t":0}` treats both a fresh login and SSO as kc2t. The value
  `{"kc2t":1}` is stricter: `acr=0` distinguishes SSO from a fresh confirmation.
  Change it to `{"kc2t":0}` only by a deliberate administrator decision.
- `amr` is not required for the integration. The proof is the trusted `acr` from
  the validated ID token: the portalAWG3 OIDC adapter verifies the signature,
  issuer, audience and nonce; a value from the query string or userinfo is not
  accepted.
- Portal roles come only from `awg3porta_admin`, `awg3porta_operators`,
  `awg3porta_users`. Other directory groups, including the directory
  administrators group, grant no portal roles and are not read by the portal.
- The name of the required AD group for kc2t access is set by
  `KC2T_AD_GROUP_DN`; it is a deployment parameter, not a fixed product name.

## 3. portalAWG3 configuration

Example without secrets:

```ini
PORTAL_AUTH_MODE=oidc
PORTAL_AUTH_MFA_MODE=auto
PORTAL_OIDC_ISSUER=https://kc.example.com/realms/<realm>
PORTAL_OIDC_CLIENT_ID=portalawg3
PORTAL_OIDC_CLIENT_SECRET_FILE=/etc/portalawg3/oidc-secret
PORTAL_OIDC_REDIRECT_URL=https://vpn.example.com/auth/oidc/callback
PORTAL_OIDC_GROUPS_CLAIM=groups
PORTAL_OIDC_ADMIN_GROUPS=awg3porta_admin
PORTAL_OIDC_OPERATOR_GROUPS=awg3porta_operators
PORTAL_OIDC_TRUSTED_ACR=kc2t
PORTAL_OIDC_TELEGRAM_CLAIM=kc2tTelegramId
PORTAL_LDAP_TELEGRAM_ATTRIBUTE=kc2tTelegramId
PORTAL_TELEGRAM_LINK_SOURCE=idp
```

- `PORTAL_OIDC_CLIENT_SECRET_FILE` is a `0600` file with the client secret.
  Secrets, the DSN, the LDAP bind and other passwords are set according to
  [INSTALL.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/INSTALL.md) and
  [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md); the example shows only file names.
- `PORTAL_AUTH_MFA_MODE=auto` requires an OIDC provider and at least one
  non-empty trust list; here it is `PORTAL_OIDC_TRUSTED_ACR=kc2t`. An empty or
  foreign `acr` leaves the local factor mandatory (fail closed).
- Startup configuration check: with `PORTAL_TELEGRAM_LINK_SOURCE=idp`, enabled
  OIDC requires a non-empty `PORTAL_OIDC_TELEGRAM_CLAIM`, and configured LDAP
  (`PORTAL_LDAP_URL`) requires a non-empty `PORTAL_LDAP_TELEGRAM_ATTRIBUTE`.
  With `PORTAL_LDAP_URL` set, a claim alone is not enough: the portal does not
  start and reports the error `PORTAL_TELEGRAM_LINK_SOURCE=idp requires PORTAL_LDAP_TELEGRAM_ATTRIBUTE with PORTAL_LDAP_URL`.
  No separate portalAWG3 code change is required for the
  integration: the required parameters exist in 1.5.0, and with
  `PORTAL_LDAP_URL` set it is enough to set
  `PORTAL_LDAP_TELEGRAM_ATTRIBUTE=kc2tTelegramId`.
- `UpsertIdentity`: inside a transaction it looks up `user_identities` by
  `provider` + `subject`; if there is no link, it looks up the user by
  `lower(login)` (`login` from `preferred_username`); if none is found, it
  creates a new profile. With `preferred_username=sAMAccountName`, a repeat login
  does not create a second profile. There is no automatic merge of arbitrary
  existing duplicates: neither email matching nor administrator identity merging
  is provided. Resolve duplicates in AD or the mapper before enabling OIDC.
- If `groups` does not contain `awg3porta_admin` or `awg3porta_operators`, the
  role is `user`. Group lists by `sub` are an initial setup path, not a
  replacement for AD groups.

## 4. Telegram binding and migration

AD DS is the source of the Telegram binding and its revocation. Only a domain
administrator writes `kc2tTelegramId`. Changing or clearing `kc2tTelegramId`, or
removing a user from the required AD access group, closes the kc2t cabinet on
the next request: `AuthorizeSession` rechecks the binding, chat and group, writes
`cabinet.access_denied` on denial and ends the session. In the portal, the
binding and role are updated from the claims on every login.

`manual → idp` switch:

1. Dump the portal database and save `secret.key` as described in [UPGRADE.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/UPGRADE.md).
2. Populate `kc2tTelegramId` for everyone who needs Telegram and confirm that
   the claim reaches the ID token.
3. Enable `PORTAL_TELEGRAM_LINK_SOURCE=idp`, `PORTAL_OIDC_TELEGRAM_CLAIM` and
   the LDAP attribute if `PORTAL_LDAP_URL` is set.
4. On startup the portal deletes `telegram_links` rows that the IdP did not
   confirm (`source<>'idp'` or `synced_at IS NULL`), with the event
   `telegram.link_cleared` and `reason=idp_mode_enabled`. This is the expected
   source migration; on the next login the binding is restored from AD.
5. Manual paths in `idp` answer 409 `telegram.managed_by_idp`, including the
   admin endpoint and the bot `/start <code>`.

Rollback to `manual`, `on`, `ldap`/`mixed` is described in the “Rollback”
section of [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md). On the first start in `idp`, manual bindings are already deleted;
switching back does not restore them automatically. `source=idp` rows keep
working. Setting `PORTAL_AUTH_MFA_MODE=on` again enables the local factor on
every login.

Implementation order:

1. Back up the database and keys; verify that `kc2tTelegramId` is populated.
2. AD DS: the `kc2tTelegramId` attribute, the `awg3porta_*` role groups, the
   required kc2t access group.
3. Keycloak: the `portalawg3` and `kc2t-cabinet` clients, mappers,
   `acr.loa.map`, realm-wide `browserFlow=kc2t browser` (the supported scheme,
   without client-level overrides) and `kc2t.forgot.url` in every realm.
4. kc2t: realm and allowlist, trusted proxies, flow, theme; check `/readyz` and
   discovery.
5. portalAWG3: the configuration from section 3; migrate the portal as a
   separate step.
6. A control login with a real account: claims, `acr`, binding, role.
7. Switch the remaining users after the control login succeeds.

## 5. Reset, recovery and the cabinet

- `/forgot` and `/reset/` are served by kc2t, not Keycloak. The “Forgot
  password?” link on the Keycloak login page points to
  `<kc2t.forgot.url>?realm=<realm>` (the kc2t theme); the realm attribute
  `kc2t.forgot.url` is set in every realm; without it the link is hidden.
- Reset honors `?realm=<realm>`; the realm is stored in the sealed reference,
  `password_resets`, rate limits, audit and session logout.
  `/forgot/wait?ref=...` shows `pending`, `sent` or `expired` through
  `<meta refresh>` without JavaScript. A one-time reset link is valid for 15
  minutes; the form does not reveal whether the account exists: the response is
  the same for an existing or a missing login. Five failed submissions cancel
  the link; an expired or used link does not open the form.
- The AD password is changed over LDAPS by writing `unicodePwd` as `svc-kc2t`,
  which has only the reset/change password delegation in `OU=kc2t`. The service
  account cannot write `pwdLastSet` or perform a general write, so the response carries
  `forced_change:false`: the user is not required to change the password at the
  next login and keeps using the issued one until changing it in the cabinet.
  `minPwdAge` in AD blocks a password change, not a reset; there is no need to
  weaken the AD policy.
- After a successful reset, kc2t logs out the Keycloak sessions of the realm the
  reset belongs to.
- Recovery codes: ten codes of 10 base32 characters each are shown once and
  validated once. Regeneration requires a Telegram confirmation, revokes the
  previous batch and is not available to an administrator on behalf of the user.
  Five wrong codes lock input for 15 minutes; the lock is computed from `audit`
  rows and clears by itself; there is no unlock command. Codes are stored as
  HMAC-SHA256 with the `recovery-code.key` key outside the database.
- The browser cabinet and the Mini App use different sessions. The browser
  cabinet uses an OIDC redirect and a sealed cookie for 8 hours
  (`HttpOnly; Secure; SameSite=Lax`); the authorization request uses a sealed
  cookie for 10 minutes. The Mini App opens at `/tma` and sends `initData` to `POST /auth/tma`
  (HMAC with the bot token, `auth_date` no older than 5 minutes with a 60-second
  allowance), and receives the same sealed session for 2 hours. There is no OIDC
  redirect inside the Telegram WebView. Every cabinet request rechecks the
  `kc2tTelegramId` binding, the chat and the AD group.
- Secrets, DSNs, reset links, recovery codes and Telegram IDs do not appear in
  examples or logs.

## 6. Reverse proxy, Cloudflare Tunnel and trusted proxies

The supported deployment paths are an Angie reverse proxy and a Cloudflare
Tunnel (`cloudflared`). Both work with one public hostname, the same
`KC2T_PUBLIC_URL` on the nodes, realm-wide `browserFlow=kc2t browser` and the
`kc2t.forgot.url` attribute in every realm.

| Path | How it works | Status |
| --- | --- | --- |
| Angie | `https://kc2t.example.com` → upstream both nodes `:8090` | supported |
| Cloudflare Tunnel | public `https://kc2t.example.com` → cloudflared on the node → node origin | supported |
| direct origin | HTTP to the node address `<node-ip>:8090` | diagnostic origin access |
| Cloudflare → Angie | public hostname → Angie → nodes; only if such a chain is configured | separate setup |

Cloudflare → Angie requires a separately configured chain; it is not treated
as supported by default.

Example layout:

- public HTTP on each node: `<node-ip>:8090` (`192.0.2.11:8090`,
  `192.0.2.12:8090`);
- admin and metrics: `127.0.0.1:8081`, never an Angie or cloudflared upstream;
  public vhosts and the connector answer 404 for `/healthz`, `/readyz`,
  `/metrics`, `/admin`;
- Angie upstream: both node IPs (`192.0.2.11:8090`, `192.0.2.12:8090`), not
  loopback; `least_conn`, `max_fails=1 fail_timeout=10s`, sticky sessions are not
  needed;
- Cloudflare origin: the node IP with `httpHostHeader=kc2t.example.com`; the
  connector on each node connects to that node's `KC2T_HTTP_ADDR`;
- internal split-horizon DNS points to Angie, external DNS points to Cloudflare;
- `KC2T_TRUSTED_PROXIES` contains loopback (`127.0.0.1/32`, `::1/128`), the Angie
  address, the tunnel connector source address and the node's own `/32` for a
  local connector. Keep the list minimal: do not trust a whole subnet without a
  reason. A bare IP without a mask is rejected at startup; host bits are masked
  and IPv4-mapped IPv6 addresses are normalized.

Client IP:

- Only for a trusted transport peer does kc2t try the sources in order
  `CF-Connecting-IP` → `X-Real-IP` → the first valid address in
  `X-Forwarded-For`. An empty or invalid value falls through to the next one; if
  nothing is present, the transport peer remains.
- For an untrusted peer, forwarding headers are ignored and `RemoteAddr` is
  used: a header cannot change the audit IP or the rate-limit bucket.
- After `real_ip_recursive on` with `set_real_ip_from` for the actual previous
  hops, Angie rewrites the incoming `CF-Connecting-IP`, `X-Real-IP`,
  `X-Forwarded-For` with `$remote_addr`. `$proxy_add_x_forwarded_for` does not
  replace the incoming headers and preserves spoofed values; do not use it in
  the Angie configuration.
- `proxy_next_upstream` does not include `non_idempotent`: `POST /forgot`,
  `/reset`, `/consume` and other non-idempotent POST requests must not be
  repeated on the next upstream.
- reset and cabinet responses carry `Cache-Control: no-store`; external CSS
  requires `style-src 'self'` in the CSP.
- `KC2T_TRUST_PROXY=true` without a list is kept for compatibility and accepts
  only `CF-Connecting-IP`; new installations set an explicit CIDR list and keep
  the legacy flag `false`.

## 7. HA and database migrations

- HTTP and the Mini App run active/active on both nodes. Sealed cabinet cookies
  with a shared `secret.key` are served by either node without sticky sessions;
  the AD binding and group are rechecked on every request.
- One owner of the PostgreSQL lease `telegram-poller` performs the Telegram
  poller, delivery and retention: renewal every 10 s, expiry 30 s without
  renewal, retry 1 s. The epoch grows on acquisition, renewal checks the owner
  and epoch; a previous owner cannot continue after losing the lease. An
  advisory lock may speed up role handover but does not replace the lease. A
  graceful stop releases the role immediately; crash takeover is bounded by the
  lease TTL, up to 30 s. A second poller with the same token would get a
  `getUpdates` conflict.
- Keycloak session availability depends on its Infinispan/JGroups cluster and
  shared Keycloak database; this does not guarantee the kc2t lease. A Keycloak
  SSO session and a sealed kc2t cabinet session are not interchangeable.
- kc2t uses schema 5 (`00001`…`00005`), portalAWG3 uses schema 32. These are
  separate migrations and separate release boundaries; rolling back the portal
  schema does not roll back kc2t and vice versa.
- kc2t migrations are run by one one-shot migrator;
  `KC2T_DB_MIGRATE_ON_START=false` on both nodes. Reapplying them does not
  change the schema; additive migrations let an older binary keep serving.
- kc2t has its own drain: `POST /admin/v1/drain` on the private listener
  (`kc2tctl drain`) makes `/readyz` answer 503 and leaves `/healthz` at 200;
  `POST /admin/v1/resume` returns the node to rotation. Drain does not release
  the lease or abort in-flight requests; after it, stop the node normally.
  portalAWG3 has its own drain (`/readyz` 503 and background role handover); it
  is a different product and a different `/readyz`.
- Do not copy data VIP, keepalived, NAT shim, portal-agent or WireGuard failover
  from portalAWG3 into kc2t: kc2t has no data plane.
- Backup and rollback: the binary, JAR, env, unit, and the client and flow
  configuration are restored from backup. The database is rolled back only by a
  separate administrator decision after analyzing the migrations; automated DB
  rollback is not provided. `secret.key` and `recovery-code.key` are stored with
  the database backup and separately from the database media.

## 8. Limitations

- `prompt=login` is not added by the portalAWG3 OIDC adapter automatically: a
  fresh Telegram challenge on every portal login is not guaranteed. A Keycloak
  SSO cookie skips Telegram, and with `{"kc2t":1}` the portal requires local MFA
  because of `acr=0`.
- The portal profile is matched only when `preferred_username` equals the login,
  case-insensitively; there is no automatic merge of existing duplicates.
- Database rollback is not automated; the binary and flow are restored from
  backup, and the database schema is rolled back only by a separate
  administrator decision.
- kc2t has no separate public drain endpoint: `POST /admin/v1/drain` and
  `POST /admin/v1/resume` (`kc2tctl drain` and `kc2tctl resume`) are available only on the
  private listener, and the drain state is not kept across restarts. `/readyz`
  answers 503 when PostgreSQL is unavailable and during drain; otherwise it
  reflects only PostgreSQL availability. `/healthz` stays 200.

## 9. Diagnostics

| Symptom | First check | Document |
| --- | --- | --- |
| missing Telegram link | `kc2tTelegramId` in AD and the claim in the ID token; events `telegram.link_cleared`, `telegram.link_invalid`, `telegram.link_conflict` in the audit | [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md), [TROUBLESHOOTING.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TROUBLESHOOTING.md) |
| wrong `acr` | the `portalawg3` client's `acr.loa.map`, a fresh login or SSO, `acr` in the ID token | [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md), [TROUBLESHOOTING.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TROUBLESHOOTING.md) |
| a foreign Keycloak theme breaks login | the theme has no `login-kc2t-wait.ftl`; the fallback names the theme and `theme-merge.sh`; merge the kc2t templates or switch the realm to `kc2t`/`kc2t-v2` | [KEYCLOAK.md](KEYCLOAK.en.md) |
| 502/504 through Angie | node upstream addresses and port, `KC2T_HTTP_ADDR` bind, firewall for Angie and the connector source, timeouts | [REVERSE-PROXY.md](REVERSE-PROXY.en.md) |
| the portal does not start because of the LDAP attribute | the error `PORTAL_TELEGRAM_LINK_SOURCE=idp requires ... LDAP_TELEGRAM_ATTRIBUTE`; set the attribute or remove `PORTAL_LDAP_URL` | [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md), [TROUBLESHOOTING.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TROUBLESHOOTING.md) |
| duplicate profiles | `preferred_username` in the ID token equals `sAMAccountName`; `UpsertIdentity` matches by `lower(login)`; existing duplicates are not merged automatically | [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md) |
| a request arrives with the wrong client IP | `KC2T_TRUSTED_PROXIES` contains the exact source CIDR; Angie rewrites the headers with `$remote_addr`; an untrusted peer yields `RemoteAddr` | [REVERSE-PROXY.md](REVERSE-PROXY.en.md) |

Related documents: [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md), [INSTALL.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/INSTALL.md),
[SECURITY.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/SECURITY.md), [TELEGRAM.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TELEGRAM.md),
[TROUBLESHOOTING.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TROUBLESHOOTING.md), [UPGRADE.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/UPGRADE.md),
[HA-TOPOLOGY.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/HA-TOPOLOGY.md), [HA-RUNBOOK.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/HA-RUNBOOK.md).
