# ADMIN

[Русский](ADMIN.md) | English

Operational tasks of the kc2t administrator. Every command runs as `root` on a
node unless it says otherwise.

## Admin CLI

`kc2tctl` talks to the private admin API on `127.0.0.1:8081`. It never opens the
database. The token comes from `/etc/kc2t/admin-token` (0600). The CLI refuses a
file with wider permissions, allows plain HTTP only on loopback and requires
HTTPS for any other address.

```text
kc2tctl [--addr URL] [--token-file PATH] [--json] COMMAND

reset-password <username>        set a temporary password and deliver it in Telegram
                                 (--realm NAME, default is the configured realm)
test-message <telegram-id>       prove that the bot can reach one chat
challenges list [filter]         recent challenges (--user, --since, --limit)
audit list [filter]              recent audit rows (--user, --since, --limit)
lease <name>                     current holder of a background role
version                          print the build version
```

Defaults: `--addr` is `$KC2T_ADMIN_URL` or `http://127.0.0.1:8081`;
`--token-file` is `$KC2T_ADMIN_TOKEN_FILE` or `/etc/kc2t/admin-token`.

### reset-password

```bash
/opt/kc2t/kc2tctl reset-password jdoe
/opt/kc2t/kc2tctl reset-password jdoe --realm ops
```

Without `--realm` the reset targets `KC2T_REALM`. A named realm must be listed
in `KC2T_ALLOWED_REALMS` (the default realm is always allowed); anything else is
refused with `unknown_realm` and changes nothing.

The flow:

1. Find the user in AD and read `kc2tTelegramId`.
2. Check that the bot chat is activated. The check runs before the directory
   write, so a user without Telegram keeps the old password.
3. Generate a 20-character password and write it through `svc-kc2t`.
4. Send the password to the user's Telegram chat.
5. Close the Keycloak sessions of the target realm.

The answer names the user, the realm, whether Telegram delivered, whether the
sessions closed, and the `forced_change: false` note:

```json
{
  "status": "ok",
  "username": "jdoe",
  "realm": "ops",
  "delivered": true,
  "sessions_closed": true,
  "forced_change": false,
  "note": "Temporary password delivered to Telegram only. Forced change at the next login is not enabled: the service account receives error 50 when it writes pwdLastSet."
}
```

The password never appears in the answer, the log or the audit table. The note
is returned in Russian; the example translates it. The CLI usage text says
"temporary password", but the reset does not force a change. Do not repeat that
wording to the user.

`forced_change: false` is a limitation, not a choice. `svc-kc2t` receives AD
error 50 (`0500: Insufficient access rights`) when it writes `pwdLastSet`, so the
service cannot mark the password as temporary. The user keeps the password until
they change it in the cabinet. Do not describe the reset as a "temporary
password" to the user.

Error answers:

| Answer | Meaning | Action |
| --- | --- | --- |
| `telegram_not_available` (409) | the chat is missing or blocked; nothing changed | ask the user to open the bot and press Start, then repeat |
| `user_not_found` (404) | no such AD user, or the account is disabled | check the login in AD |
| `unknown_realm` (400) | the realm is not in `KC2T_ALLOWED_REALMS`; nothing changed | fix the flag or add the realm to the list and restart `kc2t` |
| `internal_error` (500) | the password was written but Telegram or another step failed, or the directory call failed before the answer | read the service log; if the password was written but not delivered, repeat after Telegram works |
| `admin_not_configured` (503) | the admin listener has no token | check `/etc/kc2t/admin-token` and restart `kc2t` |

The admin cannot read a generated password after a delivery failure. That is
intentional: the only copy goes to the user's chat.

## Audit

Every decision and access check writes a row to `audit`. Read-only queries run
on the Patroni write node. The table columns are `ts`, `realm`, `user_key`,
`username`, `challenge_id`, `action`, `details`, `ip`.

```sql
SELECT ts, username, action, details, host(ip) AS ip
FROM audit
WHERE username = 'jdoe'
ORDER BY ts DESC
LIMIT 50;
```

Actions written by the service:

| Action | When |
| --- | --- |
| `challenge.created`, `challenge.approved`, `challenge.denied`, `challenge.delivery_failed` | login, reset and recovery challenges |
| `password_reset.request`, `password_reset.approved`, `password_reset.completed`, `password_reset.failed` | the public forgot and reset flow |
| `admin.password_reset` | `kc2tctl reset-password` |
| `password.changed`, `password.change_failed` | the cabinet password form |
| `cabinet.login`, `cabinet.logout`, `cabinet.access_denied` | cabinet sessions, including a revoked binding |
| `recovery.generated`, `recovery.used`, `recovery.reused`, `recovery.failed` | recovery codes |
| `recovery.delivered`, `recovery.delivery_failed` | sending a code batch to Telegram |

The retention sweep keeps audit rows for 365 days. Export what the policy needs
before the sweep removes it.

A multi-realm installation writes `realm` from the request that caused the
event: `/forgot?realm=ops` and `kc2tctl reset-password --realm ops` produce
rows with `realm = 'ops'`, and the reset closes the `ops` sessions only. Add
`WHERE realm = 'ops'` when one realm is investigated.

## A user without Telegram

There is no bypass: the second factor is the Telegram confirmation, and the
browser login cannot complete without it. Options, in order:

1. The user still has recovery codes. They enter one on the waiting page; the
   code is consumed and the login completes.
2. The user has a phone with Telegram but a new account. An AD administrator
   writes the new numeric ID into `kc2tTelegramId`; the user presses Start in the
   bot first. The next login and the Mini App use the new binding.
3. The user has no Telegram at all. The account cannot use kc2t. Issue a device
   with Telegram or accept that this account is out of scope. Do not disable the
   flow for one user.

Changing `kc2tTelegramId` closes the Mini App session and the open cabinet page
on the next request. The write is not delegated to users or support; only a
domain administrator performs it. Details:
[docs/OPERATIONS.md](OPERATIONS.en.md#changing-kc2ttelegramid).

## Recovery codes

The user generates a new batch in the cabinet after a Telegram confirmation. Ten
codes of 10 base32 characters are shown once. The old batch is revoked at once.
An administrator cannot generate codes for a user: the generation needs the
user's Telegram confirmation.

After five wrong codes the account is locked for 15 minutes. The lock is computed
from `audit` rows and clears by itself. There is no unlock command, and none is
needed.

## Check the service

```bash
systemctl is-active kc2t
/opt/kc2t/kc2tctl lease telegram-poller
curl -fsS http://127.0.0.1:8081/healthz
curl -fsS http://127.0.0.1:8081/readyz
```

`/readyz` answers 503 when PostgreSQL is unreachable and while the process is
draining; `/healthz` answers 200 in both cases. Compare the two before calling
a node dead.

## Drain before a stop

The readiness switch lives on the private listener, so it never leaves the
host:

```bash
/opt/kc2t/kc2tctl drain     # /readyz answers 503 until resume
/opt/kc2t/kc2tctl resume    # /readyz answers 200 again
```

Both commands are idempotent and use the same `--addr` and `--token-file` as
the rest of `kc2tctl`. Drain only changes what readiness reports: in-flight
requests finish, the lease is kept, and the process still delivers the queued
Telegram messages while it holds the role. Stopping the service stays a
separate step. A restarted process starts ready, because the state is not
stored.

`/metrics` on the same listener exposes these families:

| Metric | Meaning |
| --- | --- |
| `kc2t_lease_owner` | 1 on the replica that holds the role |
| `kc2t_challenges_total` | challenges by kind and status |
| `kc2t_delivery_attempts_total`, `kc2t_delivery_seconds` | Telegram delivery |
| `kc2t_telegram_errors_total` | Bot API errors |
| `kc2t_ad_operations_total` | directory operations |
| `kc2t_recovery_codes_remaining` | codes left in the active batch |
| `kc2t_cabinet_logins_total`, `kc2t_cabinet_denied_total` | cabinet access |
| `kc2t_ratelimit_hits_total` | rate-limit refusals |
