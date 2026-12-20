# INSTALL

[Русский](INSTALL.md) | English

A new installation has six parts: Active Directory, PostgreSQL, the Keycloak distribution, the kc2t service, the realm and the Telegram side. The deployment files live in [deploy/README.md](../deploy/README.en.md). The AD and database objects stay with the infrastructure administrator.

## Versions

| Component | Version | Notes |
| --- | --- | --- |
| Active Directory | Windows Server 2025, LDAPS on 636 | attribute `kc2tTelegramId`, an AD group, delegated `svc-kc2t` |
| PostgreSQL | 18 | database `kc2t` |
| Keycloak | 26.6.4 to 26.8.2 | 26.8.1 is the primary version |
| Release bundle | `kc2t`, `kc2tctl`, `kc2t-provider.jar` | shipped ready-made; building from source is not part of the public distribution |

## 1. Active Directory

### Schema attribute `kc2tTelegramId`

The attribute holds the numeric Telegram user ID on the `user` class. It is single-valued and holds no secret. An administrator can read and change it; the user cannot.

On the Schema Master of the forest:

1. Register the schema snap-in: `regsvr32 schmmgmt.dll`.
2. Open `mmc` and add the **Active Directory Schema** snap-in.
3. Attributes → **Create Attribute**:
   - Common Name: `kc2tTelegramId`
   - Unique X500 Object ID: a new OID from the organisation's arc
   - Syntax: **Unicode String**
   - Minimum: 1, Maximum: 64
   - Single-valued: yes
4. Classes → `user` → **Add** the attribute to the class as optional.
5. Wait for schema replication to every DC, then reopen the schema console and verify the attribute on `user`.

Verify from a domain-joined host:

```powershell
Get-ADUser jdoe -Properties kc2tTelegramId |
  Select-Object sAMAccountName, kc2tTelegramId
```

A schema extension cannot be undone. Test on a lab forest first if the schema is not already extended.

### Group

Only members of this group pass the provider and the cabinet check. The DN is configured by `KC2T_AD_GROUP_DN`; the name `kc2t_required` below is only an example. Use the same DN in the Keycloak LDAP user filter.

```powershell
New-ADGroup -Name kc2t_required -GroupScope Global `
  -Path "OU=Users,OU=kc2t,DC=example,DC=com"
Add-ADGroupMember -Identity kc2t_required -Members jdoe
```

The Keycloak LDAP federation filters users by this membership (`customUserSearchFilter=(memberOf=<group-DN>)`), and the service checks the same `KC2T_AD_GROUP_DN` on every cabinet request.

### Service account `svc-kc2t`

```powershell
New-ADUser -Name svc-kc2t -SamAccountName svc-kc2t `
  -Path "OU=ServiceAccounts,OU=kc2t,DC=example,DC=com" `
  -AccountPassword (Read-Host -AsSecureString) `
  -PasswordNeverExpires $true -Enabled $true
```

Delegate exactly two extended rights on the user OU and nothing else:

```cmd
dsacls "OU=kc2t,DC=example,DC=com" /I:S /G "EXAMPLE\svc-kc2t:CA;Reset Password;user"
dsacls "OU=kc2t,DC=example,DC=com" /I:S /G "EXAMPLE\svc-kc2t:CA;Change Password;user"
```

Do not delegate write on `kc2tTelegramId`. Changing the binding is a domain administrator action. `svc-kc2t` cannot write `pwdLastSet`; the service does not try and reports `forced_change: false`.

## 2. PostgreSQL

```sql
CREATE USER kc2t WITH PASSWORD '<generated>';
CREATE DATABASE kc2t OWNER kc2t;
```

Keycloak needs its own database and user when it shares this server. Goose applies `migrations/` up to schema version 6. Keep `max_connections=200`. Keycloak defaults to a pool of up to 100 per node; set `db-pool-max-size` to 20 to 25 per Keycloak node when the service pool is 10 and two Keycloak nodes share the server. Enable TLS on the PostgreSQL listener when the database crosses an untrusted network.

## 3. Keycloak distribution

Install Keycloak 26.6.4 to 26.8.2 from the official archive. The service needs:

- the Admin REST API over HTTPS (or over an isolated local network with an explicit `KC2T_KEYCLOAK_ALLOW_HTTP=true`; never for a public address);
- HTTPS at the public hostname through a reverse proxy or tunnel;
- a writable `providers/` directory and `bin/kc.sh`.

The ready-made `kc2t-provider.jar` ships in the release bundle (one artifact for every installation). Take `kc2t-provider.jar` from the unpacked release bundle and install it to `/opt/keycloak/providers/`.

The JAR is independent of the installation domain. The login page reads the public forgot URL from the realm attribute `kc2t.forgot.url`; set it after creating the realm (section 5) to `https://<public-host>/forgot`, the same external hostname as `KC2T_PUBLIC_URL`. Without the attribute the forgot link is hidden: there is no default domain. Changing the public domain updates `KC2T_PUBLIC_URL` and the realm attribute; it does not require rebuilding the JAR or running `kc.sh build`.

Install the JAR and rebuild the distribution:

```bash
install -o keycloak -g keycloak -m 0644 \
  kc2t-provider.jar /opt/keycloak/providers/kc2t-provider.jar
sudo -u keycloak /opt/keycloak/bin/kc.sh build
systemctl restart keycloak
curl -fsS http://127.0.0.1:8080/realms/master/.well-known/openid-configuration
```

The provider JAR contains the authenticator, both login themes (`kc2t` on the classic parent and `kc2t-v2` on `keycloak.v2`) and the theme registration. The theme is selected per realm in the Keycloak admin console; no separate theme copy is required unless a branding theme is merged as described in [docs/KEYCLOAK.md](KEYCLOAK.en.md#theme).

Keycloak behind a proxy has its own settings, separate from kc2t: `KC_PROXY_HEADERS=xforwarded`, `KC_PROXY_TRUSTED_ADDRESSES` limited to the controlled proxies, and an explicit `KC_HOSTNAME`. See [docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md#keycloak-behind-the-proxy).

## 4. kc2t service

The deployment forms are described in [deploy/README.md](../deploy/README.en.md): systemd single node and systemd two nodes. There is no official Docker image or Docker Compose deployment; the administrator supplies PostgreSQL, Keycloak, AD DS, TLS termination, reverse proxy or tunnel, and firewalls. The manual systemd path is:

1. Unpack the release bundle.
2. Create the user and directories:

   ```bash
   useradd --system --home-dir /var/lib/kc2t --shell /usr/sbin/nologin kc2t
   install -d -m 0755 /opt/kc2t
   install -m 0755 bin/kc2t bin/kc2tctl /opt/kc2t/
   install -d -m 0750 -o root -g kc2t /etc/kc2t
   install -d -m 0700 -o kc2t -g kc2t /var/lib/kc2t
   install -m 0644 deploy/kc2t.service /etc/systemd/system/kc2t.service
   ```

   The shipped `deploy/kc2t.service` unit sets `AmbientCapabilities=CAP_NET_BIND_SERVICE` and `CapabilityBoundingSet=CAP_NET_BIND_SERVICE` so the unprivileged `kc2t` user can listen on port 25 for the SMTP gateway. If you use your own unit, add both lines to its `[Service]` section, or choose a port above 1024 or remap the port.

3. Install `/etc/kc2t/kc2t.env` (0600 `root:kc2t`) from `deploy/env.example` and the secret files (0600 `kc2t:kc2t`):

   | Secret file | Content |
   | --- | --- |
   | `db.dsn` | one-line PostgreSQL DSN |
   | `secret.key` | base64 of 32 random bytes; seals database values and cookies |
   | `recovery-code.key` | base64 of at least 32 random bytes |
   | `service-token` | shared SPI bearer token |
   | `admin-token` | `kc2tctl` and admin API token |
   | `telegram-bot-token` | BotFather token |
   | `oidc-client-secret` | secret of `kc2t-cabinet` |
   | `keycloak-client-secret` | secret of `kc2t-admin` |
   | `ad-bind-password` | password of `svc-kc2t` |
   | `smtp-auth-password` | shared SMTP AUTH password; optional, only when SMTP AUTH is enabled |

   The provider token is the same value as `service-token` in a separate file: `/etc/keycloak/kc2t-provider-token`, mode 0640 `keycloak:keycloak`. Keycloak cannot enter `/etc/kc2t` (0750 `root:kc2t`).

4. Apply the schema once. On a fresh database set `KC2T_DB_MIGRATE_ON_START=true` in `/etc/kc2t/kc2t.env`, start `kc2t`, wait for `/readyz`, then set it back to `false`. In the two-node form keep the flag `false` on both nodes and run the one-shot migration on one node only; the other node starts with the new binary and never migrates on its own.

   ```bash
   systemctl daemon-reload
   systemctl enable --now kc2t
   curl -fsS http://127.0.0.1:8081/healthz
   curl -fsS http://127.0.0.1:8081/readyz
   ```

5. Back up `secret.key` and `recovery-code.key` with the database. Without `secret.key` the sealed values cannot be read; without `recovery-code.key` stored code HMACs cannot be compared.

### Listener contracts

Set these values together on every node. The full proxy examples are in [docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md).

- `KC2T_HTTP_ADDR` is one HTTP listener, default `127.0.0.1:8080`. It serves both the public pages and the SPI API.
- `KC2T_ADMIN_ADDR` is the private listener, default `127.0.0.1:8081`. It stays on loopback and serves `/healthz`, `/readyz`, `/metrics` and `/admin/v1/*`. It is never a proxy upstream.
- `KC2T_PUBLIC_URL` is required at start. It must be an absolute HTTPS URL without query or fragment; a trailing slash is normalized. It is not derived from `Host` or `X-Forwarded-Host`. The service refuses to start with a missing or invalid value.
- `KC2T_TRUSTED_PROXIES` is a comma- or whitespace-separated CIDR list. Bare IP addresses are rejected; host bits are masked and IPv4-mapped IPv6 prefixes are normalized. Forwarding headers are believed only from a listed peer.
- `KC2T_TRUST_PROXY=true` without a CIDR list is legacy compatibility only: it accepts `CF-Connecting-IP` from any peer. Do not use it for a new installation.

Layouts:

1. **Single node, local proxy or tunnel**: keep `KC2T_HTTP_ADDR=127.0.0.1:8080`. The proxy and Keycloak both connect to loopback. Set `KC2T_TRUSTED_PROXIES=127.0.0.1/32,::1/128` when the proxy runs on the same host; cloudflared on loopback is covered by the same entries.
2. **Single or two nodes behind Angie**: Angie reaches each node on its own address. Use `KC2T_HTTP_ADDR=0.0.0.0:8090` (or the node's own address) and a host firewall that accepts port 8090 only from Angie and loopback. The Keycloak SPI execution config uses `service_url=http://127.0.0.1:8090` on each node, so both Keycloak nodes find their local kc2t through loopback. No DNAT rule is required.
3. **Node-IP bind with a remote connector**: set `KC2T_HTTP_ADDR=<node-ip>:8090` and point cloudflared at the same address, not `127.0.0.1`. Firewall the port to the connector and Angie; add `<node-ip>/32` to `KC2T_TRUSTED_PROXIES` when the local connector connects back through the node address.
4. **`0.0.0.0` bind**: any wildcard bind needs a host firewall that permits only loopback, the proxy nodes and the connector source. Never expose `KC2T_HTTP_ADDR` directly to the Internet.

`KC2T_TRUSTED_PROXIES` must contain the real source addresses of every proxy hop, including a multi-homed proxy's addresses and the node's own `/32` when a local connector uses the node address. If the list is empty, every request uses the transport peer address and all clients share one rate-limit bucket.

### SMTP notification gateway

`KC2T_SMTP_ADDR` is optional. Empty or unset keeps the SMTP listener off and the service behaves exactly as before. When set it must be a TCP `host:port` with a numeric port; an invalid value stops the start with an error naming `KC2T_SMTP_ADDR`.

The listener binds one address on each node, normally the node's internal address on port 25. Bind the node address explicitly rather than `0.0.0.0:25` when the host already has a local MTA on `127.0.0.1:25`: a wildcard bind then conflicts with that loopback listener. Single node example:

```ini
KC2T_SMTP_ADDR=<node-ip>:25
```

Two nodes example — each node binds its own address:

```ini
# node A
KC2T_SMTP_ADDR=<node-a-ip>:25
# node B
KC2T_SMTP_ADDR=<node-b-ip>:25
```

Both nodes are active/active: each can accept SMTP and writes the message to the shared PostgreSQL queue; only the lease holder runs the Telegram delivery worker. Equipment that can hold only one SMTP server address should use one stable internal endpoint in front of both nodes, for example an internal TCP VIP/NLB or a DNS name with two A records:

```text
smtp.<domain>:25 → internal TCP VIP/NLB → <node-a-ip>:25, <node-b-ip>:25
```

The TCP VIP/NLB, its health check and internal DNS are infrastructure responsibilities, not kc2t features. A DNS A-record round-robin without a TCP health-checked VIP is only a fallback: legacy equipment may cache one address and lose delivery when that node is down. The SMTP endpoint is separate from the HTTP reverse proxy: never publish port 25 through an Angie HTTP vhost or the Cloudflare Tunnel. The closed contour is the access control: bind an internal node address, allow TCP port 25 only from the equipment and monitoring hosts in the host firewall and on any internal TCP load balancer, and never expose the port to an untrusted network.

The listener is plain TCP without TLS, STARTTLS or certificates. It accepts mail only for the recipient's exact AD `userPrincipalName` with a valid `kc2tTelegramId` and an activated, unblocked chat; there is no relay, no outbound SMTP and no reply path.

Optional SMTP AUTH is configured with `KC2T_SMTP_AUTH_USERNAME` (the shared login, not a secret) and `KC2T_SMTP_AUTH_PASSWORD` or `KC2T_SMTP_AUTH_PASSWORD_FILE` (the shared password, never both sources). Both empty keeps AUTH off and the listener behaves as before. Only one of the two set, an unreadable or empty password file, or two password sources stops the start with an error naming the variable and without the password. With AUTH enabled, `EHLO` advertises `AUTH PLAIN LOGIN`, the server allows plain AUTH on port 25 without TLS by closed-contour decision, and `MAIL FROM` requires a successful authentication: `530 5.7.0 Authentication required` without it, `535 5.7.8 Authentication failed` for wrong credentials. The login and password are compared in constant time, and the password never appears in logs, errors, audit details or SMTP replies. There is one shared system account for all equipment, no per-user database. Set the same login and password on both nodes. Configure equipment with the internal endpoint `<smtp-host>:25` (for example the VIP/NLB DNS name), the shared username and the shared password.

The listener requires the AD section and the Telegram bot token; with either missing the service refuses to start. The protocol limits are constants, not sender or content filters: message size 1 MiB, 10 recipients per message, 16 concurrent sessions, 5-minute read timeout and 30-second write timeout. The server does not advertise STARTTLS, SMTPUTF8, BINARYMIME or DSN. With AUTH disabled it does not advertise AUTH and a client that only uses `HELO`, `MAIL FROM`, `RCPT TO`, `DATA`, `RSET`, `NOOP` or `QUIT` works without any ESMTP extension; with AUTH enabled it must authenticate before `MAIL FROM`.

## 5. Realm

The realm can be created in the console or from the reference template `deploy/keycloak/kc2t-realm.json.tmpl`. The supported scheme sets the realm-wide `browserFlow=kc2t browser` in every realm that uses kc2t; the template does that. No client-level flow overrides are required. Every browser-flow client in that realm then uses the kc2t flow.

| Object | Setting |
| --- | --- |
| Realm | `kc2t`, SSL required `external`, brute-force protection on, access token 600 s |
| Localisation | enabled, `ru` and `en`, default `ru` |
| Theme | `kc2t` or `kc2t-v2` (per realm) |
| Realm attribute | `kc2t.forgot.url` = `https://<public-host>/forgot`, the same external hostname as `KC2T_PUBLIC_URL`; set it in every realm. Without the attribute the login page hides the forgot link. |
| Flow `kc2t browser` | top level: `auth-cookie` `ALTERNATIVE`, subflow `kc2t forms` `ALTERNATIVE` |
| Subflow `kc2t forms` | `Username Password Form` `REQUIRED` and `kc2t-telegram` `REQUIRED` with config `kc2t-spi` |
| Client `kc2t-cabinet` | confidential, standard flow, PKCE S256, redirect `<public-host>/auth/callback`, logout redirect `<public-host>/*` |
| Clients `kc2t-admin` | confidential, service account with `view-users`, `query-users`, `manage-users`, present in every realm listed in `KC2T_ALLOWED_REALMS` |
| LDAP federation | read-only, `ldaps://<dc-host>:636`, filter `(memberOf=<KC2T_AD_GROUP_DN>)`, users under the base DN |

Set `kc2t.forgot.url` in every realm that uses a kc2t theme: in the Keycloak Admin Console in the Realm settings → Attributes tab, or through the Admin API by updating the realm representation's `attributes["kc2t.forgot.url"]` (the exact request is in [docs/KEYCLOAK.md](KEYCLOAK.en.md#the-artifact)). Use `https://<public-host>/forgot` with the same external hostname as `KC2T_PUBLIC_URL`. If the attribute is missing or blank, the login page hides the forgot link; the JAR has no default domain. The change takes effect on the next page render without rebuilding the JAR, running `kc.sh build` or restarting Keycloak.

The top-level `auth-cookie` and `kc2t forms` entries are `ALTERNATIVE`, so a live SSO cookie can skip the password and Telegram steps. Inside `kc2t forms`, the password form and `kc2t-telegram` are `REQUIRED`: both run when that subflow is selected. Do not set `kc2t forms` to `REQUIRED` next to `auth-cookie`: that disables SSO and forces the password and Telegram steps on every authorize.

Set `browserFlow` to `kc2t browser` realm-wide (`Realm settings → Authentication → Browser flow`). The reference template sets it in the realm representation. No client-level overrides are needed; a client that must keep the stock Keycloak flow belongs in a separate realm. The cabinet sends `prompt=login` on every authorization request, so a live SSO cookie cannot skip the Telegram step for `kc2t-cabinet`.

Multi-realm operation:

- `KC2T_REALM` is the default realm; `KC2T_ALLOWED_REALMS` lists additional realms the public reset pages and `kc2tctl` accept. The default realm is always allowed.
- The forgot link carries the realm (`/forgot?realm=<realm>`), and `kc2tctl reset-password --realm <realm>` targets one allowed realm. Each realm that uses a kc2t theme sets its own `kc2t.forgot.url` attribute. Logout after the reset goes to the realm that owns the reset, so each allowed realm needs its own `kc2t-admin` service-account client with `view-users`, `query-users` and `manage-users`.
- `kc2t-cabinet` and its redirect URIs exist only in the realm whose cabinet is used.
- `KC2T_AD_GROUP_DN` is the AD group DN the service checks; do not assume the Keycloak LDAP filter name or a hardcoded group. The Keycloak LDAP filter must use the same DN.

`kc2t-spi` configuration:

| Key | Value |
| --- | --- |
| `service_url` | `http://127.0.0.1:8080` for a loopback bind; `http://127.0.0.1:8090` for the two-node layout with `KC2T_HTTP_ADDR=0.0.0.0:8090` |
| `service_token_file` | `/etc/keycloak/kc2t-provider-token` |
| `challenge_ttl_seconds` | `120` |
| `poll_interval_ms` | `2000` |
| `message_locale` | `ru` |
| `connect_timeout_ms` / `read_timeout_ms` | `2000` / `3000` |
| `bot_url` | `https://t.me/<bot>` |

## 6. Telegram and the public route

Follow [docs/TELEGRAM.md](TELEGRAM.en.md): create the bot, write the token, bind the Mini App domain in BotFather, press Start once. Publish `<KC2T_PUBLIC_URL>` to the service and the Keycloak hostname to Keycloak. Angie reverse proxy and Cloudflare Tunnel (`cloudflared`) are supported on one public hostname; do not create a separate ingress hostname.

## Supported Keycloak versions

| Keycloak | Status | Note |
| --- | --- | --- |
| 26.6.4 | supported | needs `theme-resources.ftl` (26.6.x line) |
| 26.7.5 | supported | |
| 26.8.1 | supported, primary | primary version |
| 26.8.2 | supported | |

`/tma` is rendered by the service, not by Keycloak: its HTML does not depend on the Keycloak version.

The 26.6.x line needs one file that later versions ship in the base theme: `theme/kc2t/login/theme-resources.ftl`. Without it the login page answers 500 with `TemplateNotFoundException`. The copy is part of the theme and is inert on 26.7 and later.

## Post-install check

1. `systemctl is-active kc2t` and `/readyz` answers 200.
2. `kc2tctl lease telegram-poller` names one node.
3. The login page shows the chosen `kc2t` theme and, when the realm attribute `kc2t.forgot.url` is set, the forgot link with the realm; a realm without the attribute hides the link instead of showing a foreign domain.
4. A login with a real account delivers one Telegram message and completes.
5. `/forgot` sends a message and follows `pending → sent`; the link resets the password.
6. A recovery code completes a login and is consumed.
7. `/tma` opens the cabinet in the Mini App after Start.
8. In the unpacked bundle, `sha256sum -c SHA256SUMS` passes.
9. The SMTP gateway is optional: when `KC2T_SMTP_ADDR` is set, send a message from an old SMTP client on port 25 to an activated UPN; expect `250`, one plain text Telegram message and a `sent` row in `email_messages`. An unknown UPN gets `550`. If SMTP AUTH is enabled, a client without credentials gets `530` on `MAIL FROM`, a wrong password gets `535` on `AUTH`, and the same login and password work on both nodes. On two nodes, send directly to each node and through the TCP VIP/DNS, then stop the accepting node and confirm delivery through the remaining node.
