# RUNBOOK — kc2t on two nodes

[Русский](RUNBOOK.md) | English

Every command is run as `root` on the named node unless it says otherwise. The
service unit is `kc2t`; the environment lives in `/etc/kc2t/kc2t.env` (0600).
The examples use `<public-host>` for the canonical HTTPS origin and
`<node-a>` / `<node-b>` for the two nodes.

## Health

```bash
systemctl is-active kc2t
curl -fsS http://127.0.0.1:8081/healthz
curl -fsS http://127.0.0.1:8081/readyz          # 503: PostgreSQL unreachable or draining
journalctl -u kc2t -n 50 --no-pager
```

Expected: `active`, `{"status":"ok",...}`, `{"status":"ready"}`. The public
checks are `curl -s -o /dev/null -w '%{http_code}' https://<public-host>/tma`
and the same for `/forgot`; both answer 200. Health, readiness, metrics and the
admin API must answer 404 on the public hostname.

## SMTP gateway

`KC2T_SMTP_ADDR` binds one address per node, normally `<node-a-ip>:25` and
`<node-b-ip>:25`. Check `ss -ltn` on both nodes and send a test message from
the equipment network directly to each node address and through the
equipment-facing internal TCP VIP/DNS name (`smtp.<domain>:25`), which must
forward only TCP/25 to both nodes. Do not use the HTTP reverse-proxy hostname
or the Cloudflare Tunnel for SMTP. Verify the `email_messages` row, `sent`
status and one Telegram message; stop the accepting node and confirm the
remaining node or VIP accepts mail and the shared PostgreSQL queue survives.

When SMTP AUTH is enabled, set the same `KC2T_SMTP_AUTH_USERNAME` and the same
password value (for example the same `/etc/kc2t/smtp-auth-password` file, mode
0600 `kc2t:kc2t`) on both nodes, and configure the equipment with the server
`smtp.<domain>:25`, that login and password inside the closed contour. `EHLO`
must advertise `AUTH PLAIN LOGIN`; a client without credentials gets `530` on
`MAIL FROM` and a wrong password gets `535` on `AUTH`. Neither the password nor
the credentials appear in the journal or in `kc2tctl` output.

The service runs as the unprivileged `kc2t` user. For binding port 25 the
shipped `deploy/kc2t.service` sets `AmbientCapabilities=CAP_NET_BIND_SERVICE`
and `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`; in your own unit or drop-in
add these lines to the `[Service]` section and run `systemctl daemon-reload`.

## Which replica holds the background role

```bash
/opt/kc2t/kc2tctl lease telegram-poller
curl -s http://127.0.0.1:8081/metrics | grep kc2t_lease_owner
```

`kc2t_lease_owner{lease="telegram-poller"} 1` marks the holder on this node;
`0` means the other one works. The holder renews every 10 seconds and the role
expires after 30 seconds without a renewal. The epoch in the lease row grows on
every acquisition, so a paused replica cannot renew a role that another node
already took over.

## Failover on purpose

```bash
# on the current holder
systemctl stop kc2t
# on the other node, within a few seconds
/opt/kc2t/kc2tctl lease telegram-poller      # owner changes after the release
```

A graceful stop releases the lease at once, so the new holder usually takes
over in under a second. A crash or a killed host costs up to 30 seconds (the
lease expiry).

Expected after the hand-over:

- a new login challenge arrives in Telegram and its button works;
- no second copy of the same challenge message appears;
- `/tma` answers 200 on both nodes.

## Restart one node

```bash
/opt/kc2t/kc2tctl drain
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/readyz   # 503
systemctl restart kc2t
sleep 3
curl -fsS http://127.0.0.1:8081/readyz                                   # 200, a new process starts ready
```

`drain` only changes what readiness reports: the process finishes the requests
it has, keeps the lease until it stops, and `/healthz` still answers 200. The
proxy sees 503 on `/readyz` and stops sending new requests; give it a moment
before the stop. `kc2tctl resume` is only needed when the process keeps running
after the drain. Angie does not retry non-idempotent POST requests, so a
`/forgot` or consume call that reached the draining node is not replayed on the
other one.

A restart on the holder moves the role to the other node and back; logins that
were waiting keep working because their challenge rows stay in PostgreSQL.

## Rollback a binary

```bash
install -m 0755 /opt/kc2t/kc2t.prev /opt/kc2t/kc2t
systemctl restart kc2t
curl -fsS http://127.0.0.1:8081/readyz
```

A binary older than the schema logs a version warning at start but keeps
serving: the schema is additive (schema 6 adds `email_messages`, schema 5 added
`leases`; an older binary never reads those tables). The polling node of the
older binary does not take the lease, so a mixed pair during a rollback delivers
through the new binary only.

## Migration

The schema is applied once before the new binary serves. `KC2T_DB_MIGRATE_ON_START`
stays `false` on both nodes in normal operation.

```bash
# on one node only
sed -i 's/^KC2T_DB_MIGRATE_ON_START=.*/KC2T_DB_MIGRATE_ON_START=true/' /etc/kc2t/kc2t.env
systemctl restart kc2t
journalctl -u kc2t -n 50 --no-pager | grep 'database migrations applied'
sed -i 's/^KC2T_DB_MIGRATE_ON_START=.*/KC2T_DB_MIGRATE_ON_START=false/' /etc/kc2t/kc2t.env
systemctl restart kc2t
# the other node keeps false and is restarted with the new binary only
```

Applying the same migrations twice is safe and changes nothing. Do not roll
back the schema when rolling back a binary; it is additive on purpose.

## Password reset from the console

```bash
/opt/kc2t/kc2tctl reset-password <username>
```

The answer names the user, whether Telegram delivered, whether the Keycloak
sessions closed and the `forced_change: false` note. It never shows the
password: only the user's Telegram chat receives it. If the answer is
`telegram_not_available`, nothing was changed; give the user a Start in the bot
first.

## Lease stuck

Symptom: both nodes report `kc2t_lease_owner ... 0` and logins still work but no
Telegram message arrives.

```bash
/opt/kc2t/kc2tctl lease telegram-poller        # look at expires_at
journalctl -u kc2t | grep -i lease
```

The lease expires by itself at `expires_at`; no manual delete is needed. A row
whose `expires_at` is in the past is taken by the next acquisition. Deleting the
row is safe but unnecessary and resets the epoch counter.

## Telegram conflicts

`Conflict: terminated by other getUpdates request` in the journal means two
processes poll with the same bot token. Check that only `kc2t` on the nodes uses
the token, and that no laptop still runs a local copy against the same bot.

## Secrets

Rotate the admin token:

```bash
tr -dc 'A-Za-z0-9' </dev/urandom | head -c 48 > /etc/kc2t/admin-token
chown kc2t:kc2t /etc/kc2t/admin-token
chmod 0600 /etc/kc2t/admin-token
systemctl restart kc2t
# repeat on the second node with its own value, or copy the same file to both
```

Rotate the bot token in BotFather, write the new value into
`/etc/kc2t/telegram-bot-token` on both nodes, restart both. Every open Mini App
page has to be reopened afterwards: `initData` is signed with the old token.

Rotate the SPI token by writing the same new value to
`/etc/kc2t/service-token` and `/etc/keycloak/kc2t-provider-token` on a node,
then restart `kc2t` and Keycloak; repeat on the second node.

Rotate the optional shared SMTP AUTH password by writing the same new value to
`/etc/kc2t/smtp-auth-password` (mode 0600 `kc2t:kc2t`) on both nodes and
restarting both, then update the equipment configuration. Both nodes must keep
the same login and password; the service never logs the password.

`secret.key` and `recovery-code.key` are not rotatable in place. Rotating them
invalidates sealed database values or stored recovery-code HMACs; treat that as
a data migration, not a routine rotation. Back both keys up with the database.
