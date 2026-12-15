# deploy

Two systemd installation forms share the same binary, the same provider JAR
and the same environment variables:

- **systemd, single node** — one host with Keycloak, kc2t, PostgreSQL and a
  reverse proxy or Cloudflare Tunnel.
- **systemd, two nodes** — two hosts with Keycloak and kc2t each, an external
  PostgreSQL and one public hostname in front of both nodes.

There is no official Docker image or Docker Compose deployment. AD DS,
PostgreSQL, Keycloak, TLS termination, reverse proxy or tunnel, DNS and
firewall rules are operated by the infrastructure administrators.

`env.example` lists every environment variable the service reads, with the
defaults and the file-based alternative for each secret. The full installation
walkthrough is in [docs/INSTALL.md](../docs/INSTALL.md); proxy and listener
details are in [docs/REVERSE-PROXY.md](../docs/REVERSE-PROXY.md).

## Prerequisites

| Component | Version | Notes |
| --- | --- | --- |
| Active Directory | Windows Server 2025, LDAPS on 636 | attribute `kc2tTelegramId`, an AD group, delegated `svc-kc2t` |
| Keycloak | 26.6.4 – 26.8.2 | see the compatibility table in [docs/INSTALL.md](../docs/INSTALL.md#compatibility-matrix) |
| PostgreSQL | 18 | database `kc2t` (and a separate database for Keycloak) |
| Go | 1.27 | only to build from source |
| Java | 21 | only to build the provider |
| Telegram bot | BotFather | token, domain bound to the Mini App, menu button |
| Reverse proxy | Angie or Cloudflare Tunnel | one public hostname for kc2t |

The public forgotten-password URL is embedded in the provider JAR at build
time. Build the bundle for the installation domain:

```bash
make dist KC2T_FORGOT_URL=https://<public-host>/forgot
make bundle-verify
```

`make provider` without `KC2T_FORGOT_URL` uses the neutral
`https://kc2t.example.com/forgot` placeholder for source builds and tests.
Changing the domain later requires rebuilding the JAR and running `kc.sh build`
on each Keycloak node.

## Form A: systemd, single node

1. Build or unpack the release bundle. Create the `kc2t` system user and
   install the binaries and the unit:

   ```bash
   useradd --system --home-dir /var/lib/kc2t --shell /usr/sbin/nologin kc2t
   install -d -m 0755 /opt/kc2t
   install -m 0755 bin/kc2t bin/kc2tctl /opt/kc2t/
   install -d -m 0750 -o root -g kc2t /etc/kc2t
   install -d -m 0700 -o kc2t -g kc2t /var/lib/kc2t
   install -m 0644 deploy/kc2t.service /etc/systemd/system/kc2t.service
   ```

2. Copy the provider JAR into Keycloak and rebuild the distribution:

   ```bash
   install -o keycloak -g keycloak -m 0644 \
     keycloak/kc2t-provider.jar /opt/keycloak/providers/kc2t-provider.jar
   sudo -u keycloak /opt/keycloak/bin/kc.sh build
   systemctl restart keycloak
   ```

3. Install the environment file and the secret files. Start from
   `deploy/env.example` copied to `/etc/kc2t/kc2t.env` with mode 0600
   `root:kc2t`. Secrets are files with mode 0600 `kc2t:kc2t`; the provider
   token is `/etc/keycloak/kc2t-provider-token` with mode 0640
   `keycloak:keycloak` and carries the same value as
   `/etc/kc2t/service-token`. The full list and modes are below.

4. Apply the schema and start the service. On a fresh database set
   `KC2T_DB_MIGRATE_ON_START=true` for the first start, wait for `/readyz`,
   then set it back to `false`:

   ```bash
   systemctl daemon-reload
   systemctl enable --now kc2t
   curl -fsS http://127.0.0.1:8081/healthz
   curl -fsS http://127.0.0.1:8081/readyz
   ```

5. Create the realm, the flow, the clients and the LDAP federation as described
   in [docs/INSTALL.md](../docs/INSTALL.md#5-realm). Install the theme and check
   the login page, `/forgot` and `/tma` through the proxy.

6. Enable the public route. With a loopback listener use the default
   `KC2T_HTTP_ADDR=127.0.0.1:8080` and point the local proxy or cloudflared at
   `http://127.0.0.1:8080`. Set `KC2T_PUBLIC_URL` to the HTTPS origin; it is
   required and must not be derived from request headers.

## Form B: systemd, two nodes

Both nodes run the same Keycloak distribution, the same kc2t binary and the
same unit. HTTP is active/active; only the background `telegram-poller` lease
has one holder at a time.

1. Prepare the shared PostgreSQL database and a shared `secret.key`. The same
   `secret.key` is installed on both nodes so sealed cookies work on either
   node. Copy `recovery-code.key` as well, or keep one shared value.

2. On each node follow Form A for the user, directories, binaries, unit,
   provider JAR and `kc.sh build`. Keep `KC2T_DB_MIGRATE_ON_START=false` on
   both nodes after the one-shot migration. Run the migration on one node
   only: set the flag to `true` in `/etc/kc2t/kc2t.env` on node A, restart
   `kc2t`, check the log for `database migrations applied`, set the flag back
   to `false` and restart. Node B never migrates on its own.

3. Listener and firewall contract for two nodes:

   - `KC2T_HTTP_ADDR=127.0.0.1:8080` when each node has its own local
     cloudflared connector; the connector origin is the same loopback address.
   - `KC2T_HTTP_ADDR=0.0.0.0:8090` when a shared Angie or remote connector
     reaches the node address. Allow port 8090 only from the proxy nodes and
     loopback in the host firewall (`nftables`, `iptables` or the cloud
     security group); never open it to the LAN or the Internet.
   - `KC2T_ADMIN_ADDR` stays on `127.0.0.1:8081` on every node. It is never a
     proxy upstream.

   The SPI execution config stores one `service_url` shared by both Keycloak
   nodes. A working two-node layout is:

   - each node's kc2t binds `0.0.0.0:8090` with `KC2T_ADMIN_ADDR=127.0.0.1:8081`;
   - the host firewall accepts port 8090 on the node address only from Angie
     and loopback, and accepts it on loopback for the local Keycloak;
   - the Keycloak execution config uses `service_url=http://127.0.0.1:8090`
     on both nodes.

   That gives each Keycloak node a local loopback path to its kc2t and lets
   Angie reach both nodes without an undeclared NAT or DNAT rule. If you choose
   a different layout, write the explicit narrow CIDR rules in your firewall
   and use one `service_url` that resolves from both Keycloak nodes. See
   [docs/REVERSE-PROXY.md](../docs/REVERSE-PROXY.md#spi-service-url-and-two-keycloak-nodes).

4. Front the two nodes with one public hostname. Example Angie and cloudflared
   configurations are in `deploy/angie/kc2t.conf.example` and
   `deploy/cloudflared/config.yml.example`. Set `KC2T_TRUSTED_PROXIES` to the
   actual proxy source CIDRs; bare addresses are rejected. Do not enable
   `KC2T_TRUST_PROXY` for a new installation.

5. Reconcile the realm on both nodes (the database and Infinispan carry the
   Keycloak sessions). Keep `browserFlow=browser` for a shared realm and bind
   `kc2t browser` per client, or use a dedicated `kc2t` realm as described in
   [docs/INSTALL.md](../docs/INSTALL.md#5-realm).

## Files and modes (systemd form)

| Path | Mode | Owner |
| --- | --- | --- |
| `/opt/kc2t/kc2t` | 0755 | `root:root` |
| `/opt/kc2t/kc2tctl` | 0755 | `root:root` |
| `/opt/kc2t/kc2t.prev` | 0755 | `root:root` — previous binary |
| `/etc/kc2t/` | 0750 | `root:kc2t` |
| `/etc/kc2t/kc2t.env` | 0600 | `root:kc2t` |
| `/etc/kc2t/db.dsn` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/secret.key`, `recovery-code.key` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/admin-token`, `service-token` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/telegram-bot-token` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/oidc-client-secret`, `keycloak-client-secret` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/ad-bind-password` | 0600 | `kc2t:kc2t` |
| `/etc/keycloak/kc2t-provider-token` | 0640 | `keycloak:keycloak` |
| `/opt/keycloak/providers/kc2t-provider.jar` | 0644 | `keycloak:keycloak` |
| `/var/lib/kc2t/` | 0700 | `kc2t:kc2t` |

The service token is one value in two files: `/etc/kc2t/service-token` (the
service checks it) and `/etc/keycloak/kc2t-provider-token` (the provider sends
it). Keycloak runs as its own user and must not read `/etc/kc2t`.

