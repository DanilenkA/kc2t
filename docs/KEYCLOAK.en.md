# KEYCLOAK

[Русский](KEYCLOAK.md) | English

## The artifact

`kc2t-provider.jar` contains the SPI, two login themes and their registration:

| Part | Path inside the JAR |
| --- | --- |
| SPI and provider | provider classes and `META-INF/services/org.keycloak.authentication.AuthenticatorFactory` |
| Theme `kc2t` | `theme/kc2t/login/` |
| Theme `kc2t-v2` | `theme/kc2t-v2/login/` |
| Theme registration | `META-INF/keycloak-themes.json` |

The provider package namespace is an implementation detail; install the JAR as a
single artifact and do not copy individual classes.

The classic theme has its own copies of `login.ftl` and `template.ftl` from the
base theme. `login.ftl` replaces the Keycloak reset link with the public
`/forgot?realm=<realm>`. The JAR is independent of the installation domain and
contains no build-time forgot URL: the template reads the realm attribute
`kc2t.forgot.url` on every render. Set it in each realm to the absolute public
forgot page URL, for example `https://<public-host>/forgot`.

In the Keycloak Admin Console the setting is in the Realm settings →
Attributes tab. Through the Admin API, update the realm representation while
keeping its other attributes:

```bash
# TOKEN is an admin access token for the master realm.
curl -sS -H "Authorization: Bearer $TOKEN" \
  https://<keycloak-host>/admin/realms/<realm> |
  jq '.attributes["kc2t.forgot.url"] = "https://<public-host>/forgot"' |
  curl -sS -X PUT -H "Authorization: Bearer $TOKEN" \
    -H 'Content-Type: application/json' --data-binary @- \
    https://<keycloak-host>/admin/realms/<realm>
```

The attribute takes effect on the next page render; no JAR rebuild, no
`kc.sh build` and no restart are required. When the attribute is missing or
blank the forgot link is not rendered: the JAR never falls back to `example.com`
or to Keycloak's own reset-credentials action, which cannot work against the
read-only LDAP profile.

`kc2t.forgot.url` and the service's `KC2T_PUBLIC_URL` must name the same
external hostname: `KC2T_PUBLIC_URL` is the origin of the reset and cabinet
links (`https://<public-host>`), while `kc2t.forgot.url` is the login-page link
to that service (`https://<public-host>/forgot`).

`template.ftl` drops the `authChecker` imports. Keycloak's session timers
navigate to `login-actions/restart` when the SSO cookie appears, which on the
waiting page happens right after the confirmation. The wait page is a plain form,
not a timer.

`theme-resources.ftl` is a copy of the base file. Keycloak 26.6.x does not ship
it while `template.ftl` imports it. Without the copy the login page answers 500
with `TemplateNotFoundException`. On 26.6.x the `themeResources` object is never
set, so the macros are not called and the fallbacks render. On 26.7 and later the
local copy shadows the identical base file.

## Install

The ready `kc2t-provider.jar` ships in the release bundle. Install it into
`/opt/keycloak/providers/` on each Keycloak node, run `kc.sh build`, restart
Keycloak and check discovery:

```bash
install -o keycloak -g keycloak -m 0644 \
  keycloak/kc2t-provider.jar /opt/keycloak/providers/kc2t-provider.jar
sudo -u keycloak /opt/keycloak/bin/kc.sh build
systemctl restart keycloak
curl -fsS http://127.0.0.1:8080/realms/master/.well-known/openid-configuration
```

`kc.sh build` re-augments the distribution. A theme or provider change is picked
up only by a restart. Run the build on each Keycloak node when the JAR changes.

## Provider token

The provider reads the token from `service_token_file` in the execution config.
The file lives at `/etc/keycloak/kc2t-provider-token`, mode 0640
`keycloak:keycloak`, because Keycloak cannot enter `/etc/kc2t` (0750
`root:kc2t`). The service reads the same value from `/etc/kc2t/service-token` and
compares it.

```bash
tr -d '\n' </etc/kc2t/service-token | sha256sum
tr -d '\n' </etc/keycloak/kc2t-provider-token | sha256sum
sudo -u keycloak test -r /etc/keycloak/kc2t-provider-token && echo readable
```

A mismatch, an unreadable file or a wrong owner produces
`The confirmation service is unavailable` on the login page and
`Kc2tException: service token file is unreadable` in `keycloak.log`.

## The flow

| Step | Requirement | Note |
| --- | --- | --- |
| `auth-cookie` | alternative | a live SSO cookie wins and skips the form; `prompt=login` forces the full flow |
| `kc2t forms` (subflow) | alternative | required forms next to an alternative cookie disable SSO |
| Username Password Form | required | inside `kc2t forms` |
| `kc2t-telegram` | required with config `kc2t-spi` | inside `kc2t forms`; creates the challenge, polls, consumes |

The top-level `auth-cookie` and `kc2t forms` are both `ALTERNATIVE`. Inside
`kc2t forms`, the password form and `kc2t-telegram` are both `REQUIRED`.

`kc2t-spi` values:

| Key | Value |
| --- | --- |
| `service_url` | `http://127.0.0.1:8080` for single-node loopback; `http://127.0.0.1:8090` for the two-node layout in [docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md#spi-service_url-and-two-keycloak-nodes) |
| `service_token_file` | `/etc/keycloak/kc2t-provider-token` |
| `challenge_ttl_seconds` | `120` |
| `poll_interval_ms` | `2000` |
| `message_locale` | `ru` |
| `connect_timeout_ms` / `read_timeout_ms` | `2000` / `3000` |
| `bot_url` | `https://t.me/<bot>` |

The manual console steps are in [docs/INSTALL.md](INSTALL.en.md#5-realm).

### Realm-wide browser flow

The supported deployment scheme sets the realm-wide browser flow
`browserFlow=kc2t browser` in every realm that uses kc2t:

`Realm settings → Authentication → Browser flow` → `kc2t browser`.

The reference template `deploy/keycloak/kc2t-realm.json.tmpl` sets
`"browserFlow": "kc2t browser"`. No client-level
`authenticationFlowBindingOverrides` are required, and the supported scheme does
not use them. Because the flow is realm-wide, every browser-flow client in that
realm uses the kc2t flow; a client that must keep the stock Keycloak flow belongs
in a separate realm.

The flow applies to `prompt=login` requests as well.

## prompt=login

The cabinet adds `prompt=login` to every authorization request. That prevents a
surviving Keycloak SSO cookie from completing a login without the Telegram step.
If the provider still reports `already_logged_in`, the cabinet logs out through
the provider and restarts the login once. A second refusal ends on the restart
page.

The parameter is passed in every authorization request, so an SSO cookie cannot
bypass Telegram; on a repeated `already_logged_in` the cabinet logs out and
restarts the login once. The parameter is per request, not a realm setting: a
client attribute cannot enforce it. To check it in practice, open the login page
with `prompt=login` and confirm that the kc2t theme and the forgot link render
when `kc2t.forgot.url` is set.

## Multi-realm operation

- `KC2T_REALM` names the default realm. `KC2T_ALLOWED_REALMS` lists additional
  realms accepted by `/forgot?realm=<realm>`, the theme forgot link and
  `kc2tctl reset-password --realm <realm>`; the default realm is always
  allowed.
- The forgot link passes the realm: `<kc2t.forgot.url>?realm=<realm>`. One
  Keycloak can serve several realms; each realm that uses `kc2t` or `kc2t-v2`
  sets its own `kc2t.forgot.url` attribute, and each reset lands in the realm
  the login page belongs to.
- Logout after a reset goes to the realm that owns the reset. Give every realm
  in `KC2T_ALLOWED_REALMS` a `kc2t-admin` client with a service account and the
  realm roles `view-users`, `query-users` and `manage-users`; without it the
  reset cannot close sessions in that realm.
- `kc2t-cabinet` and its redirect URIs exist in the realm whose cabinet is
  used. A realm not listed in `KC2T_ALLOWED_REALMS` is refused by `/forgot` and
  `kc2tctl` and creates no row.
- The realm's login theme is selected per realm between `kc2t` (classic) and
  `kc2t-v2` (`keycloak.v2`); both ship in the JAR.

## Theme

Two login themes ship in the JAR:

| Theme | Parent | Use |
| --- | --- | --- |
| `kc2t` | `keycloak` (classic) | older installations and the manual console steps |
| `kc2t-v2` | `keycloak.v2` (PatternFly) | Keycloak 26.x installations that use the current login theme |

Both register in `META-INF/keycloak-themes.json` and carry the same pages:

| Page | Template |
| --- | --- |
| Login with the forgot link | `login.ftl` (classic) or the parent's `login.ftl` plus `field.ftl` (v2) |
| Waiting and confirmation | `login-kc2t-wait.ftl` |
| Rate limited | `login-kc2t-rate-limited.ftl` |
| Recovery code | `login-kc2t-recovery.ftl` |
| Access denied, bot not configured, error | `login-kc2t-access-denied.ftl`, `login-kc2t-not-configured.ftl`, `login-kc2t-error.ftl` |

`field.ftl` in `kc2t-v2` is a copy of the 26.6.4 file from `keycloak.v2` with one
change: the "forgot password" link opens the kc2t page instead of Keycloak's own
reset action, which cannot work against the read-only LDAP profile. It reads
the realm attribute `kc2t.forgot.url` at render time and omits the link when
the attribute is missing. The copy is identical for 26.6.4 through 26.8.2.

Locales: `ru`, `en` (`theme.properties`, `messages_ru.properties`,
`messages_en.properties`). The realm enables localisation with the same locales
and `ru` as default.

The JAR contains no default domain: both login templates read the realm
attribute `kc2t.forgot.url` at render time.

### An existing branding theme

A realm renders one login theme. If that theme is a branding theme that predates
the provider, the Telegram step has no `login-kc2t-wait.ftl` and would fail after
the password form. Two ways out:

1. Point the realm at `kc2t` or `kc2t-v2` and copy the branding resources into
   it.
2. Add the kc2t pages to the branding theme with `scripts/theme-merge.sh`.

Extract the template sources from the provider JAR and call the bundled script
directly:

```bash
work="$(mktemp -d)"
unzip -q keycloak/kc2t-provider.jar 'theme/kc2t-v2/login/*' -d "$work"
scripts/theme-merge.sh \
  --source "$work/theme/kc2t-v2/login" \
  --target /opt/keycloak/themes/<brand>/login \
  --replace-login
```

For the classic theme use `theme/kc2t/login/*` and `login.ftl` instead of
`field.ftl`. The script adds the kc2t templates, styles, scripts and the missing
message keys; it does not touch the branding theme's own `template.ftl`,
`theme.properties` or branded login page. `--replace-login` installs `field.ftl`
(v2) or `login.ftl` (classic) as well, so the forgot link points at kc2t when
the realm attribute `kc2t.forgot.url` is set. A repeated run reports the files
already in place. After the merge run `kc.sh build` and restart Keycloak so the
theme cache sees the files.

If a realm still uses a theme without the kc2t pages, the provider does not
answer 500 in the middle of the flow. It renders a self-contained fallback page:
the waiting page keeps polling and the recovery form still works, and the page
names the theme and `scripts/theme-merge.sh` as the fix. Fallback responses carry
`Cache-Control: no-store`.

## Reverse proxy and HA

For a proxied Keycloak, use `KC_PROXY_HEADERS=xforwarded`, restrict
`KC_PROXY_TRUSTED_ADDRESSES` to the controlled proxies and set `KC_HOSTNAME`
explicitly. Forwarded headers from other sources are spoofable. This Keycloak
configuration is separate from `KC2T_TRUSTED_PROXIES`, which protects kc2t audit
IPs and rate limits. The listener, Angie and Cloudflared contract is in
[docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md).

Keycloak active/active uses Infinispan/JGroups and the shared Keycloak database;
`JDBC_PING` can provide discovery. kc2t HTTP active/active instead relies on its
shared `secret.key`, sealed cookies and PostgreSQL state. The two session types
are not interchangeable. A live Keycloak SSO cookie can skip a new Telegram
challenge, while `prompt=login` requires one. The supported deployment scheme
sets `browserFlow=kc2t browser` realm-wide in the realm.

## Supported Keycloak versions

| Keycloak | Status | Notes |
| --- | --- | --- |
| 26.6.4 | supported | the classic theme carries its own `theme-resources.ftl`; `kc2t-v2` needs none |
| 26.7.5 | supported | |
| 26.8.1 | supported | primary build version |
| 26.8.2 | supported | |

## Upgrading Keycloak

1. Check the target version against the supported versions table.
2. Install `kc2t-provider.jar` from the matching release bundle into
   `/opt/keycloak/providers/`.
3. Run `kc.sh build`.
4. Restart the Keycloak nodes one at a time.
5. Open the login, forgot and waiting pages and check `kc2t.forgot.url` in each
   realm.

Support is not claimed for a version outside the supported list; an upgrade
outside supported versions is not covered.
