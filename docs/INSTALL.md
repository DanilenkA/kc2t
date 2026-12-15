# INSTALL

A new installation has six parts: Active Directory, PostgreSQL, the Keycloak
distribution, the kc2t service, the realm and the Telegram side. The manual
steps are complete; the deployment files live in [deploy/README.md](../deploy/README.md).
The AD and database objects stay with the infrastructure administrator.

## Versions

| Component | Version | Notes |
| --- | --- | --- |
| Active Directory | Windows Server 2025, LDAPS on 636 | attribute `kc2tTelegramId`, an AD group, delegated `svc-kc2t` |
| PostgreSQL | 18 | database `kc2t` |
| Keycloak | 26.6.4 to 26.8.2 | 26.8.1 is the primary build version |
| Go | 1.27 | build from source only |
| Java | 21 | build the provider only |
| Maven | 3.9 | build the provider only |

## 1. Active Directory

### Schema attribute `kc2tTelegramId`

The attribute holds the numeric Telegram user ID on the `user` class. It is
single-valued and holds no secret. An administrator can read and change it; the
user cannot.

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
5. Wait for schema replication to every DC, then reopen the schema console and
   verify the attribute on `user`.

Verify from a domain-joined host:

```powershell
Get-ADUser jdoe -Properties kc2tTelegramId |
  Select-Object sAMAccountName, kc2tTelegramId
```

A schema extension cannot be undone. Test on a lab forest first if the schema
is not already extended.

### Group

Only members of this group pass the provider and the cabinet check. The DN is
configured by `KC2T_AD_GROUP_DN`; the name `kc2t_required` below is only an
example. Use the same DN in the Keycloak LDAP user filter.

```powershell
New-ADGroup -Name kc2t_required -GroupScope Global `
  -Path "OU=Users,OU=kc2t,DC=example,DC=com"
Add-ADGroupMember -Identity kc2t_required -Members jdoe
```

The Keycloak LDAP federation filters users by this membership
(`customUserSearchFilter=(memberOf=<group-DN>)`), and the service checks the
same `KC2T_AD_GROUP_DN` on every cabinet request.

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

Do not delegate write on `kc2tTelegramId`. Changing the binding is a domain
administrator action. `svc-kc2t` cannot write `pwdLastSet`; the service does not
try and reports `forced_change: false`.

## 2. PostgreSQL

```sql
CREATE USER kc2t WITH PASSWORD '<generated>';
CREATE DATABASE kc2t OWNER kc2t;
```

Keycloak needs its own database and user when it shares this server. Goose
applies `migrations/` up to schema version 5. Keep `max_connections=200`.
Keycloak defaults to a pool of up to 100 per node; set `db-pool-max-size` to 20
to 25 per Keycloak node when the service pool is 10 and two Keycloak nodes share
the server. Enable TLS on the PostgreSQL listener when the database crosses an
untrusted network.

## 3. Keycloak distribution

Install Keycloak 26.6.4 to 26.8.2 from the official archive. The service needs:

- the Admin REST API over HTTPS (or over an isolated local network with an
  explicit `KC2T_KEYCLOAK_ALLOW_HTTP=true`; never for a public address);
- HTTPS at the public hostname through a reverse proxy or tunnel;
- a writable `providers/` directory and `bin/kc.sh`.

Build the provider JAR (one artifact for every installation):

```bash
make provider
# or build and package the bundle in one go:
make dist
```

The JAR is independent of the installation domain. The login page reads the
public forgot URL from the realm attribute `kc2t.forgot.url`; set it after
creating the realm (section 5) to `https://<public-host>/forgot`, the same
external hostname as `KC2T_PUBLIC_URL`. Without the attribute the forgot link
is hidden: there is no default domain. Changing the public domain updates
`KC2T_PUBLIC_URL` and the realm attribute; it does not require rebuilding the
JAR or running `kc.sh build`.

Install the JAR and rebuild the distribution:

```bash
install -o keycloak -g keycloak -m 0644 \
  keycloak/kc2t-provider.jar /opt/keycloak/providers/kc2t-provider.jar
sudo -u keycloak /opt/keycloak/bin/kc.sh build
systemctl restart keycloak
curl -fsS http://127.0.0.1:8080/realms/master/.well-known/openid-configuration
```

The provider JAR contains the authenticator, both login themes (`kc2t` on the
classic parent and `kc2t-v2` on `keycloak.v2`) and the theme registration. The
theme is selected per realm in the Keycloak admin console; no separate theme
copy is required unless a branding theme is merged as described in
[docs/KEYCLOAK.md](KEYCLOAK.md#theme).

Keycloak behind a proxy has its own settings, separate from kc2t:
`KC_PROXY_HEADERS=xforwarded`, `KC_PROXY_TRUSTED_ADDRESSES` limited to the
controlled proxies, and an explicit `KC_HOSTNAME`. See
[docs/REVERSE-PROXY.md](REVERSE-PROXY.md#keycloak-behind-the-proxy).

## 4. kc2t service

The deployment forms are described in [deploy/README.md](../deploy/README.md):
systemd single node and systemd two nodes. There is no official Docker image
or Docker Compose deployment; the administrator supplies PostgreSQL, Keycloak,
AD DS, TLS termination, reverse proxy or tunnel, and firewalls. The manual
systemd path is:

1. Build the binaries with `make build` or unpack the release bundle.
2. Create the user and directories:

   ```bash
   useradd --system --home-dir /var/lib/kc2t --shell /usr/sbin/nologin kc2t
   install -d -m 0755 /opt/kc2t
   install -m 0755 bin/kc2t bin/kc2tctl /opt/kc2t/
   install -d -m 0750 -o root -g kc2t /etc/kc2t
   install -d -m 0700 -o kc2t -g kc2t /var/lib/kc2t
   install -m 0644 deploy/kc2t.service /etc/systemd/system/kc2t.service
   ```

3. Install `/etc/kc2t/kc2t.env` (0600 `root:kc2t`) from `deploy/env.example`
   and the secret files (0600 `kc2t:kc2t`):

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

   The provider token is the same value as `service-token` in a separate file:
   `/etc/keycloak/kc2t-provider-token`, mode 0640 `keycloak:keycloak`. Keycloak
   cannot enter `/etc/kc2t` (0750 `root:kc2t`).

4. Apply the schema once. On a fresh database set
   `KC2T_DB_MIGRATE_ON_START=true` in `/etc/kc2t/kc2t.env`, start `kc2t`, wait
   for `/readyz`, then set it back to `false`. In the two-node form keep the
   flag `false` on both nodes and run the one-shot migration on one node only;
   the other node starts with the new binary and never migrates on its own.

   ```bash
   systemctl daemon-reload
   systemctl enable --now kc2t
   curl -fsS http://127.0.0.1:8081/healthz
   curl -fsS http://127.0.0.1:8081/readyz
   ```

5. Back up `secret.key` and `recovery-code.key` with the database. Without
   `secret.key` the sealed values cannot be read; without
   `recovery-code.key` stored code HMACs cannot be compared.

### Listener contracts

Set these values together on every node. The full proxy examples are in
[docs/REVERSE-PROXY.md](REVERSE-PROXY.md).

- `KC2T_HTTP_ADDR` is one HTTP listener, default `127.0.0.1:8080`. It serves
  both the public pages and the SPI API.
- `KC2T_ADMIN_ADDR` is the private listener, default `127.0.0.1:8081`. It stays
  on loopback and serves `/healthz`, `/readyz`, `/metrics` and `/admin/v1/*`.
  It is never a proxy upstream.
- `KC2T_PUBLIC_URL` is required at start. It must be an absolute HTTPS URL
  without query or fragment; a trailing slash is normalized. It is not derived
  from `Host` or `X-Forwarded-Host`. The service refuses to start with a
  missing or invalid value.
- `KC2T_TRUSTED_PROXIES` is a comma- or whitespace-separated CIDR list. Bare IP
  addresses are rejected; host bits are masked and IPv4-mapped IPv6 prefixes
  are normalized. Forwarding headers are believed only from a listed peer.
- `KC2T_TRUST_PROXY=true` without a CIDR list is legacy compatibility only: it
  accepts `CF-Connecting-IP` from any peer. Do not use it for a new
  installation.

Layouts:

1. **Single node, local proxy or tunnel**: keep `KC2T_HTTP_ADDR=127.0.0.1:8080`.
   The proxy and Keycloak both connect to loopback. Set
   `KC2T_TRUSTED_PROXIES=127.0.0.1/32,::1/128` when the proxy runs on the same
   host; cloudflared on loopback is covered by the same entries.
2. **Single or two nodes behind Angie**: Angie reaches each node on its own
   address. Use `KC2T_HTTP_ADDR=0.0.0.0:8090` (or the node's own address) and a
   host firewall that accepts port 8090 only from Angie and loopback. The
   Keycloak SPI execution config uses `service_url=http://127.0.0.1:8090` on
   each node, so both Keycloak nodes find their local kc2t through loopback.
   No DNAT rule is required.
3. **Node-IP bind with a remote connector**: set `KC2T_HTTP_ADDR=<node-ip>:8090`
   and point cloudflared at the same address, not `127.0.0.1`. Firewall the port
   to the connector and Angie; add `<node-ip>/32` to `KC2T_TRUSTED_PROXIES`
   when the local connector connects back through the node address.
4. **`0.0.0.0` bind**: any wildcard bind needs a host firewall that permits only
   loopback, the proxy nodes and the connector source. Never expose
   `KC2T_HTTP_ADDR` directly to the Internet.

`KC2T_TRUSTED_PROXIES` must contain the real source addresses of every proxy
hop, including a multi-homed proxy's addresses and the node's own `/32` when a
local connector uses the node address. If the list is empty, every request uses
the transport peer address and all clients share one rate-limit bucket.

## 5. Realm

The realm can be created in the console or from the reference template
`deploy/keycloak/kc2t-realm.json.tmpl`. The confirmed and tested scheme sets
the realm-wide `browserFlow=kc2t browser` in every realm that uses kc2t; the
template does that. No client-level flow overrides are required. Every
browser-flow client in that realm then uses the kc2t flow.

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

Set `kc2t.forgot.url` in every realm that uses a kc2t theme: in the Keycloak
Admin Console in the Realm settings → Attributes tab, or through the Admin API
by updating the realm representation's `attributes["kc2t.forgot.url"]` (the
exact request is in [docs/KEYCLOAK.md](KEYCLOAK.md#the-artifact)). Use
`https://<public-host>/forgot` with the same external hostname as
`KC2T_PUBLIC_URL`. If the attribute is missing or blank, the login page hides
the forgot link; the JAR has no default domain. The change takes effect on the
next page render without rebuilding the JAR, running `kc.sh build` or restarting
Keycloak.

The top-level `auth-cookie` and `kc2t forms` entries are `ALTERNATIVE`, so a
live SSO cookie can skip the password and Telegram steps. Inside `kc2t forms`,
the password form and `kc2t-telegram` are `REQUIRED`: both run when that subflow
is selected. Do not make `kc2t forms` `REQUIRED` next to `auth-cookie`: that
disables SSO and forces the password and Telegram steps on every authorize.

Set `browserFlow` to `kc2t browser` realm-wide (`Realm settings → Authentication
→ Browser flow`). The reference template sets it in the realm representation.
No client-level overrides are needed; a client that must keep the stock
Keycloak flow belongs in a separate realm. The cabinet sends `prompt=login` on
every authorization request, so a live SSO cookie cannot skip the Telegram step
for `kc2t-cabinet`.

Multi-realm operation:

- `KC2T_REALM` is the default realm; `KC2T_ALLOWED_REALMS` lists additional
  realms the public reset pages and `kc2tctl` accept. The default realm is
  always allowed.
- The forgot link carries the realm (`/forgot?realm=<realm>`), and `kc2tctl
  reset-password --realm <realm>` targets one allowed realm. Each realm that
  uses a kc2t theme sets its own `kc2t.forgot.url` attribute. Logout after the
  reset goes to the realm that owns the reset, so each allowed realm needs its
  own `kc2t-admin` service-account client with `view-users`, `query-users` and
  `manage-users`.
- `kc2t-cabinet` and its redirect URIs exist only in the realm whose cabinet is
  used.
- `KC2T_AD_GROUP_DN` is the AD group DN the service checks; do not assume the
  Keycloak LDAP filter name or a hardcoded group. The Keycloak LDAP filter must
  use the same DN.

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

Follow [docs/TELEGRAM.md](TELEGRAM.md): create the bot, write the token, bind the
Mini App domain in BotFather, press Start once with a test user. Publish
`<KC2T_PUBLIC_URL>` to the service and the Keycloak hostname to Keycloak.
Deployment is verified through both an Angie reverse proxy and a Cloudflare
Tunnel (`cloudflared`), using one public hostname for Keycloak and kc2t across
both paths; do not create a separate ingress hostname.

## Compatibility matrix

The provider is built and tested against every version below. The integration
test installs the JAR into the real image, imports the realm and flow, and drives
the whole login: login page with the `kc2t` theme and the configured forgot link,
the hidden link without the attribute, waiting page, rate-limited page, recovery
form, `pending → approved → success`.

| Keycloak | Build | Provider and flow | Login page and theme | Recovery and rate limit | Verdict |
| --- | --- | --- | --- | --- | --- |
| 26.6.4 | pass | pass | pass | pass | supported |
| 26.7.5 | pass | pass | pass | pass | supported |
| 26.8.1 | pass | pass | pass | pass | supported, primary |
| 26.8.2 | pass | pass | pass | pass | supported |

Each version runs the provider unit and integration suites: 62 unit tests and
22 integration tests per version. `/tma` is rendered by the service, not by
Keycloak: its HTML does not depend on the Keycloak version. The install smoke
checks it once per installation (`curl -fsS http://127.0.0.1:8080/tma`).

The 26.6.x line needs one file that later versions ship in the base theme:
`theme/kc2t/login/theme-resources.ftl`. Without it the login page answers 500
with `TemplateNotFoundException`. The copy is part of the theme and is inert on
26.7 and later.

## Verification checklist

1. `systemctl is-active kc2t` and `/readyz` answers 200.
2. `kc2tctl lease telegram-poller` names one node.
3. The login page shows the chosen `kc2t` theme and, when the realm attribute
   `kc2t.forgot.url` is set, the forgot link with the realm; a realm without the
   attribute hides the link instead of showing a foreign domain.
4. A login with a test user delivers one Telegram message and completes.
5. `/forgot` sends a message and follows `pending → sent`; the link resets the
   password.
6. A recovery code completes a login and is consumed.
7. `/tma` opens the cabinet in the Mini App after Start.
8. In the unpacked bundle, `sha256sum -c SHA256SUMS` passes.

A disposable installation without AD can check `/healthz`, `/readyz`, `/tma`,
`/forgot`, the rendered theme, the forgot link and `sha256sum -c SHA256SUMS`.
Items 4 to 7 need a real AD and Telegram and are part of acceptance in a
specific environment.
