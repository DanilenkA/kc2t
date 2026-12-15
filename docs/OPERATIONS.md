# OPERATIONS

## Topology

Two nodes (`<node-a>`, `<node-b>`) run the same Keycloak distribution, the same
kc2t binary and the same systemd unit. PostgreSQL is a shared database (for
example Patroni with one write node). A reverse proxy or Cloudflare Tunnel
publishes the single public hostname. Deployment is verified both behind an
Angie reverse proxy and through a Cloudflare Tunnel (`cloudflared`), with
realm-wide `browserFlow=kc2t browser`. The service is stateless apart from
PostgreSQL and the shared keys; only the background role is exclusive.

## Reverse proxy and HTTP HA

Both HTTP nodes are active. Sealed cabinet cookies work on either node because
both read the same `secret.key`; challenges, audit and lease state live in
PostgreSQL. Keep `KC2T_PUBLIC_URL` identical on both nodes, with the same single
hostname in Angie and cloudflared. The realm attribute `kc2t.forgot.url` in
every realm must use that same external hostname; changing the public hostname
updates `KC2T_PUBLIC_URL` on both nodes and the attribute in each realm, without
rebuilding the provider JAR.

`KC2T_TRUSTED_PROXIES` must contain the actual proxy source CIDRs. Match each
node's `KC2T_HTTP_ADDR` to its cloudflared origin and firewall an internal bind
to Angie and loopback. The admin listener never leaves loopback. Configuration
examples, the listener contract and the two-node `service_url` layout are in
[docs/REVERSE-PROXY.md](REVERSE-PROXY.md).

During a rolling stop, drain the node on its private listener, wait until
`/readyz` answers 503, and only then stop the service:

```bash
/opt/kc2t/kc2tctl drain
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/readyz
systemctl stop kc2t
```

`drain` changes what readiness reports and nothing else: the process keeps
serving the requests it already has, keeps its leases, and the lease holder
keeps delivering. `/healthz` stays 200 while the process is draining, so a 503
from `/readyz` is not a crash. `kc2tctl resume` puts the node back into the
upstream; a restarted process starts ready and never keeps the drain state.

Angie must not retry non-idempotent POST requests:
`forgot`, reset and consume can have side effects on the first node even when
the response is lost. Public health, metrics and admin paths return 404.

Keycloak HA is a separate concern: Infinispan/JGroups and the shared Keycloak
database carry its SSO sessions. They are not kc2t sealed cabinet sessions.

## Schema and migrations

Schema version 5 adds `leases`. Migrations are additive: an older binary keeps
serving on a newer schema and logs a warning only when the schema is behind the
binary.

- A migration is a one-shot operation run on one node before the new binary
  serves.
- In the two-node form keep `KC2T_DB_MIGRATE_ON_START=false` on both nodes.
  For the release procedure set the flag to `true` on one node only, restart
  `kc2t`, confirm `database migrations applied`, set it back to `false` and
  restart. The second node never migrates on start.
- Applying the same migrations twice is a no-op (`make db-migrate-check` proves
  it on a fresh database).
- A binary rollback does not roll back the schema.

## The background role

`telegram-poller` is a row in `leases`. The holder long-polls Telegram, delivers
queued messages and runs the retention sweep. Every replica reports its own
`kc2t_lease_owner` value.

```bash
/opt/kc2t/kc2tctl lease telegram-poller
curl -s http://127.0.0.1:8081/metrics | grep kc2t_lease_owner
```

| Value | Meaning |
| --- | --- |
| renew | every 10 seconds |
| expiry without renew | 30 seconds |
| retry for a replica without the role | 1 second |
| graceful release on shutdown | immediately |

The epoch grows on every acquisition. A renewal must match both owner and epoch,
so a paused replica cannot renew a role that another node took over. Lease time
comes from `now()` in PostgreSQL, not from the node clocks.

## Failover

```bash
# on the current holder
systemctl stop kc2t
# on the other node
/opt/kc2t/kc2tctl lease telegram-poller
```

Expected:

- the role moves to the other node;
- a new login challenge arrives and its button works;
- no duplicate message appears;
- `/tma` answers 200 on both nodes.

A graceful stop releases the role at once (a measured hand-over on the test
installation was 0.61 to 0.70 seconds). A crash or a killed host costs up to 30
seconds, the lease expiry.

A restart of the holder moves the role to the other node and back. Challenges
survive because their rows live in PostgreSQL.

## Backups

| What | How | Restore |
| --- | --- | --- |
| PostgreSQL `kc2t` | database backup or replica plus WAL archiving | restore the backup or promote a replica |
| `secret.key` | copy from `/etc/kc2t/secret.key` (0600) | without it the sealed values cannot be read; a database backup alone is not enough |
| `recovery-code.key` | same | without it stored code HMACs cannot be compared |
| `/etc/kc2t/kc2t.env` | configuration backup | recreate from the bundle and installation notes |
| `kc2t-provider.jar` | part of the release bundle | reinstall from the bundle |

Back up the two keys with the database, in the same schedule. Store them apart
from the database media: a stolen pair of both is a full compromise.

## Secret rotation

| Secret | Procedure | Effect |
| --- | --- | --- |
| Bot token | rotate in BotFather, write the new file on both nodes, restart both | every open Mini App page must be reopened; a delivery attempt with the old token fails |
| SPI token | write the same new value to `/etc/kc2t/service-token` and `/etc/keycloak/kc2t-provider-token` on a node, restart `kc2t` and Keycloak | a mismatch between the two files on a node makes the provider fail until both are updated |
| Admin API token | new value in `/etc/kc2t/admin-token`, restart `kc2t` | `kc2tctl` on that node uses the same file |
| Cabinet/client secret | rotate in Keycloak, update the file, restart `kc2t` | open cabinet sessions survive; the next token refresh uses the new secret |
| AD bind password | change in AD, write `/etc/kc2t/ad-bind-password`, restart | a wrong value makes all AD operations fail closed |
| Master key, recovery-code key | not rotatable in place | rotating invalidates every sealed value or code; treat as a migration |

Rotate the Keycloak `kc2t-admin` secret per realm when the client is recreated
or the secret is exposed; update `/etc/kc2t/keycloak-client-secret` and restart
`kc2t`. The full procedure with commands is in [deploy/RUNBOOK.md](../deploy/RUNBOOK.md).

## PostgreSQL pools

The service opens at most `KC2T_DB_MAX_CONNS=10` connections per replica.
Keycloak defaults to a pool of up to 100 per node. With `max_connections=200`,
two Keycloak nodes alone can exhaust the server. Set `db-pool-max-size` to 20 to
25 per Keycloak node. Keep the sum of both pools plus the service below the
server limit with headroom for administration.

## Changing kc2tTelegramId

Only a domain administrator writes the attribute. The order matters:

1. If the user has a new Telegram account, they press Start in the bot first.
2. Write the numeric ID into `kc2tTelegramId`, or clear it.
3. The Mini App session and the open cabinet page close on the next request; the
   next login uses the new binding.
4. Review `audit` for `challenge.approved`, `admin.password_reset` and
   `password_reset.completed` in the window between the compromise and the
   change.

Do not delegate the write to users or support. There is no kc2t command for it;
the attribute is the source of truth.

## Routine checks

```bash
systemctl is-active kc2t keycloak cloudflared
curl -fsS http://127.0.0.1:8081/readyz
curl -s -o /dev/null -w '%{http_code}\n' https://<public-host>/tma
curl -s -o /dev/null -w '%{http_code}\n' https://<public-host>/forgot
/opt/kc2t/kc2tctl lease telegram-poller
journalctl -u kc2t --since '-1h' | grep -c 'level=ERROR'
```

## Maintenance window

The service tolerates a rolling restart of either node without a window: the
other replica serves HTTP, and the lease moves. Keycloak restarts are visible to
users on that node; do them one node at a time and keep the second node in the
pool. A schema migration is the only step that needs a short window: apply it
once on one node with `KC2T_DB_MIGRATE_ON_START=true`, then set the flag back to
`false` and restart both replicas.

## Known limitations

These items are not verified or not finished in v0.1.0. Each one names the
condition that closes it.

| Limitation | Condition to close |
| --- | --- |
| The automated install smoke runs without AD; environment-specific acceptance with real AD and Telegram is performed by the administrator. | Run the checklist in [docs/INSTALL.md](INSTALL.md#verification-checklist) end to end in the target environment. |
| The v0.1.0 candidate is unsigned (`dist/SIGNATURE-BLOCKED`). | Sign `dist/SHA256SUMS` with the release key and verify with `make verify-release`. |
| The production domain is not chosen; `KC2T_PUBLIC_URL` and the realm attribute `kc2t.forgot.url` are set per installation. | Choose the domain and set `KC2T_PUBLIC_URL=https://<public-host>` in the service environment and `kc2t.forgot.url=https://<public-host>/forgot` in every realm; the provider JAR is domain-independent and needs no rebuild. |
| `pwdLastSet` is not delegated and `forced_change` is not supported. | Delegate the right, or accept resets without forced change; the reset reports `forced_change: false`. |
| The database TLS mode depends on the PostgreSQL deployment. | Enable a TLS listener on the database before using an untrusted network. |
| `KC2T_DB_MIGRATE_ON_START` must be `false` on both nodes after the one-shot migration. | Keep migrations in the release procedure and run the flag on one node only. |
| `secret.key` and `recovery-code.key` cannot be rotated in place. | Treat rotation as a data migration with a planned re-sealing window. |
| Recovery-code generation and login, the Mini App cabinet walk-through, and a password change after the last reset belong to live acceptance. | Finish the matrix with real accounts. |
