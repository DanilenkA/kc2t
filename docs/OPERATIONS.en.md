# Operations

[Русский](OPERATIONS.md) | English

## Topology

Two nodes (`<node-a>`, `<node-b>`) run the same Keycloak distribution, the same kc2t binary and the same systemd unit. PostgreSQL is a shared database (for example Patroni with one write node). A reverse proxy or Cloudflare Tunnel publishes the single public hostname. Angie reverse proxy and a Cloudflare Tunnel (`cloudflared`) are supported on one public hostname, with realm-wide `browserFlow=kc2t browser`. The service is stateless apart from PostgreSQL and the shared keys; only the background role is exclusive.

When `KC2T_SMTP_ADDR` is set, each node listens on plain TCP port 25 on its own internal address for the closed contour. Bind the node address explicitly (`<node-ip>:25`), not `0.0.0.0:25`, when a local MTA already owns `127.0.0.1:25`. Equipment uses one stable internal TCP VIP/NLB or DNS endpoint forwarding port 25 to both node addresses; the VIP, health check and DNS are infrastructure responsibilities. The SMTP listener is never an HTTP proxy upstream or a tunnel origin, and access is restricted by the bind address and host firewall. The shipped systemd unit grants `CAP_NET_BIND_SERVICE`; a custom unit must add `AmbientCapabilities=CAP_NET_BIND_SERVICE` and `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`.

## Reverse proxy and HTTP HA

Both HTTP nodes are active. Sealed cabinet cookies work on either node because both read the same `secret.key`; challenges, audit and lease state are stored in PostgreSQL. Keep `KC2T_PUBLIC_URL` identical on both nodes, with the same single hostname in Angie and cloudflared. The realm attribute `kc2t.forgot.url` in every realm must use that same external hostname; changing the public hostname updates `KC2T_PUBLIC_URL` on both nodes and the attribute in each realm, without rebuilding the provider JAR.

`KC2T_TRUSTED_PROXIES` must contain the actual proxy source CIDRs. Match each node's `KC2T_HTTP_ADDR` to its cloudflared origin and firewall an internal bind to Angie and loopback. The admin listener never leaves loopback. Configuration examples, the listener contract and the two-node `service_url` layout are in [docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md).

During a rolling stop, drain the node on its private listener, wait until `/readyz` answers 503, and only then stop the service:

```bash
/opt/kc2t/kc2tctl drain
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/readyz
systemctl stop kc2t
```

`drain` changes what readiness reports and nothing else: the process keeps serving the requests it already has, keeps its leases, and the lease holder keeps delivering. `/healthz` stays 200 while the process is draining, so a 503 from `/readyz` is not a crash. `kc2tctl resume` puts the node back into the upstream; a restarted process starts ready and never keeps the drain state.

Angie must not retry non-idempotent POST requests: `forgot`, reset and consume can have side effects on the first node even when the response is lost. Public health, metrics and admin paths return 404.

Keycloak HA is a separate concern: Infinispan/JGroups and the shared Keycloak database carry its SSO sessions. They are not kc2t sealed cabinet sessions.

## Schema and migrations

Schema version 6 adds `email_messages`; version 5 added `leases`. Migrations are additive: an older binary keeps serving on a newer schema and logs a warning only when the schema is behind the binary.

- A migration is a one-shot operation run on one node before the new binary serves.
- In the two-node form keep `KC2T_DB_MIGRATE_ON_START=false` on both nodes. For the release procedure set the flag to `true` on one node only, restart `kc2t`, confirm `database migrations applied`, set it back to `false` and restart. The second node never migrates on start.
- Reapplying the same migrations changes nothing.
- A binary rollback does not roll back the schema.

## The background role

`telegram-poller` is a row in `leases`. The holder long-polls Telegram, delivers queued messages, runs the retention sweep and, when `KC2T_SMTP_ADDR` is set, runs the SMTP email delivery worker for `email_messages`. Every replica reports its own `kc2t_lease_owner` value.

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

The epoch grows on every acquisition. A renewal must match both owner and epoch, so a paused replica cannot renew a role that another node took over. Lease time comes from `now()` in PostgreSQL, not from the node clocks.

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

A graceful stop releases the role at once (a hand-over takes less than a second). A crash or a killed host costs up to 30 seconds, the lease expiry.

A restart of the holder moves the role to the other node and back. Challenges survive because their rows are stored in PostgreSQL.

## SMTP notification queue

The optional SMTP gateway writes one `email_messages` row per envelope recipient and replies `250` only after the transaction commits. Every row carries the UPN, username, Telegram id, envelope sender, From/To headers, subject, plain text body, source IP, received time, status (`queued`/`sent`/`failed`), attempts, next attempt, last error and sent time.

- **AUTH.** Optional shared `KC2T_SMTP_AUTH_USERNAME` with `KC2T_SMTP_AUTH_PASSWORD` or `KC2T_SMTP_AUTH_PASSWORD_FILE` enables `AUTH PLAIN LOGIN` for one shared system account on plain port 25; both empty keeps AUTH off and unadvertised. Set the same credentials on both nodes. With AUTH enabled, `MAIL FROM` answers `530 5.7.0 Authentication required` before authentication and `535 5.7.8 Authentication failed` for wrong credentials; `RSET` keeps the session authenticated, `QUIT` or a new connection resets it. The password is compared in constant time and never logged or returned in an SMTP reply.
- **Claim and retry.** The worker selects queued rows with `attempts < 3` and `next_at <= now`. Moving `next_at` to `now + 1 minute` is the claim; two competing workers get one winner. A failed send increments attempts and schedules the next attempt after 5, 15 or 45 seconds; after the third failed attempt the status becomes `failed`. A Telegram `403` also records `blocked_at` on the chat.
- **Delivery.** The text goes through the existing bot `SendText` as plain text without a keyboard or parse mode. There is no second `getUpdates` consumer and no reply path. On success the row becomes `sent` and its text body is cleared; the metadata remains for the retention window.
- **Retention.** The sweep removes `email_messages` rows with `received_at` older than 30 days (default; not configurable separately). The queues of the other tables keep their own windows.
- **HA.** Both nodes may accept SMTP connections when `KC2T_SMTP_ADDR` is set on both; each binds its own node address on port 25. Put one internal TCP VIP/NLB or load balancer in front of both nodes for equipment that supports only one SMTP server address, with an internal DNS name for the VIP. Do not use the HTTP reverse proxy or Cloudflare Tunnel. A DNS round-robin without a health-checked TCP VIP is only a fallback because old devices may cache one address. The email worker runs under the `telegram-poller` lease together with long polling and retention; the PostgreSQL `next_at` claim keeps one send per row if two workers ever overlap. Queued rows stay in PostgreSQL across a lease move or restart.
- **Graceful stop.** On SIGTERM/SIGINT the process stops accepting new SMTP connections, lets active sessions finish up to `KC2T_SHUTDOWN_TIMEOUT` (15 seconds by default) and force-closes on timeout. Rows already committed remain queued for the next lease holder.
- **Limits.** Message size 1 MiB, 10 recipients per message, 16 concurrent sessions, 5-minute read timeout, 30-second write timeout. These are protocol limits of the listener, not content filters.
- **Observability.** Audit actions `email.received`, `email.delivered`, `email.failed` and `email.rejected` carry metadata and the source IP only, never the body or a token. Metrics are `kc2t_email_received_total`, `kc2t_email_rejected_total{reason}` and `kc2t_email_delivery_attempts_total{result}`.
- **Disabling.** An empty `KC2T_SMTP_ADDR` leaves the listener and worker off and the rest of the service unchanged.

## Backups

| What | How | Restore |
| --- | --- | --- |
| PostgreSQL `kc2t` | database backup or replica plus WAL archiving | restore the backup or promote a replica |
| `secret.key` | copy from `/etc/kc2t/secret.key` (0600) | without it the sealed values cannot be read; a database backup alone is not enough |
| `recovery-code.key` | same | without it stored code HMACs cannot be compared |
| `/etc/kc2t/kc2t.env` | configuration backup | recreate from the bundle and installation notes |
| `kc2t-provider.jar` | part of the release bundle | reinstall from the bundle |

Back up the two keys with the database, in the same schedule. Store them apart from the database media: a stolen pair of both is a full compromise.

## Secret rotation

| Secret | Procedure | Effect |
| --- | --- | --- |
| Bot token | rotate in BotFather, write the new file on both nodes, restart both | every open Mini App page must be reopened; a delivery attempt with the old token fails |
| SPI token | write the same new value to `/etc/kc2t/service-token` and `/etc/keycloak/kc2t-provider-token` on a node, restart `kc2t` and Keycloak | a mismatch between the two files on a node makes the provider fail until both are updated |
| Admin API token | new value in `/etc/kc2t/admin-token`, restart `kc2t` | `kc2tctl` on that node uses the same file |
| Cabinet/client secret | rotate in Keycloak, update the file, restart `kc2t` | open cabinet sessions survive; the next token refresh uses the new secret |
| AD bind password | change in AD, write `/etc/kc2t/ad-bind-password`, restart | a wrong value makes all AD operations fail closed |
| SMTP AUTH password | write the new value or file with the same shared credentials on both nodes, restart both | existing SMTP sessions keep their authentication until `QUIT`; new sessions need the new password; the login and password are compared in constant time and never logged |
| Master key, recovery-code key | not rotatable in place | rotating invalidates every sealed value or code; treat as a migration |

Rotate the Keycloak `kc2t-admin` secret per realm when the client is recreated or the secret is exposed; update `/etc/kc2t/keycloak-client-secret` and restart `kc2t`. The full procedure with commands is in [deploy/RUNBOOK.md](../deploy/RUNBOOK.en.md).

## PostgreSQL pools

The service opens at most `KC2T_DB_MAX_CONNS=10` connections per replica. Keycloak defaults to a pool of up to 100 per node. With `max_connections=200`, two Keycloak nodes alone can exhaust the server. Set `db-pool-max-size` to 20 to 25 per Keycloak node. Keep the sum of both pools plus the service below the server limit with headroom for administration.

## Changing kc2tTelegramId

Only a domain administrator writes the attribute. The order matters:

1. If the user has a new Telegram account, they press Start in the bot first.
2. Write the numeric ID into `kc2tTelegramId`, or clear it.
3. The Mini App session and the open cabinet page close on the next request; the next login uses the new binding.
4. Review `audit` for `challenge.approved`, `admin.password_reset` and `password_reset.completed` in the window between the compromise and the change.

Do not delegate the write to users or support. There is no kc2t command for it; the attribute is the source of truth.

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

The service tolerates a rolling restart of either node without a window: the other replica serves HTTP, and the lease moves. Keycloak restarts are visible to users on that node; do them one node at a time and keep the second node in the pool. A schema migration is the only step that needs a short window: apply it once on one node with `KC2T_DB_MIGRATE_ON_START=true`, then set the flag back to `false` and restart both replicas.

## Limitations

The product limitations are listed below.

| Limitation | Condition to close |
| --- | --- |
| The production domain is not predefined; `KC2T_PUBLIC_URL` and the realm attribute `kc2t.forgot.url` are set per installation. | Choose the domain and set `KC2T_PUBLIC_URL=https://<public-host>` in the service environment and `kc2t.forgot.url=https://<public-host>/forgot` in every realm; the provider JAR is domain-independent and needs no rebuild. |
| `pwdLastSet` is not delegated and `forced_change` is not supported. | Delegate the right, or accept resets without forced change; the reset reports `forced_change: false`. |
| The database TLS mode depends on the PostgreSQL deployment. | Enable a TLS listener on the database before using an untrusted network. |
| `KC2T_DB_MIGRATE_ON_START` must be `false` on both nodes after the one-shot migration. | Keep migrations in the release procedure and run the flag on one node only. |
| `secret.key` and `recovery-code.key` cannot be rotated in place. | Treat rotation as a data migration with a planned re-sealing window. |
