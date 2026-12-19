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

Rotation procedures for the bot, SPI, admin, client and AD secrets are in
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

The delivery rows are kept for 7 days. A pending challenge is never removed by
the sweep, so a stale row cannot hide behind retention while its Telegram message
is still alive.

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
