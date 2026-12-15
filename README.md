# kc2t

**kc2t is a standalone Telegram second factor, password reset and recovery
service for Keycloak.** It works with AD DS over LDAPS and any Keycloak realm;
it does not depend on portalAWG3 or another management panel. Keycloak remains
the identity provider and keeps the passwords, roles and browser sessions.

Release: **v0.1.0**. See [CHANGELOG.md](CHANGELOG.md) and the release assets for
the signed bundle, checksums, signature and release key.

Public repository: <https://github.com/DanilenkA/kc2t>.

The product is also integrated with portalAWG3 1.5.0 as an optional OIDC
second factor. The public portal documentation is
<https://github.com/DanilenkA/awg3-portal>; the deployment and integration guide
is [docs/PORTALAWG3-INTEGRATION.md](docs/PORTALAWG3-INTEGRATION.md).

## Screenshots

Browser cabinet — profile, Telegram binding, recovery codes and password
policy:

![kc2t cabinet profile](docs/screenshots/cabinet-profile.png)

Password reset page served by kc2t:

![kc2t forgot password page](docs/screenshots/forgot.png)

## Components

| Component | Role |
| --- | --- |
| `kc2t-provider.jar` | Keycloak SPI: waiting page, polling, recovery-code form, login themes `kc2t` and `kc2t-v2` |
| `kc2t` | Go service: API, Telegram bot, forgot/reset, cabinet, LDAPS, Keycloak Admin API |
| PostgreSQL | challenges, chats, reset links, recovery codes, audit and leases |
| AD DS 2025 | profile, `kc2tTelegramId`, group membership, password reset and change |
| Keycloak 26.6.4–26.8.2 | realm, LDAP federation, OIDC cabinet, session logout |
| Reverse proxy | Angie reverse proxy or Cloudflare Tunnel (`cloudflared`); both verified on one public HTTPS hostname |

The service does not terminate TLS. It listens on plain HTTP behind a trusted
proxy or tunnel; `KC2T_PUBLIC_URL` fixes the external HTTPS origin used in
reset and cabinet links.

The verified deployment scheme uses one public HTTPS hostname and the
realm-wide `browserFlow=kc2t browser` setting in every realm that uses kc2t.
Deployment is verified both behind an Angie reverse proxy and through a
Cloudflare Tunnel (`cloudflared`); both paths use the same hostname for
Keycloak and kc2t, the same `KC2T_PUBLIC_URL`, and the same realm attribute
`kc2t.forgot.url`.

## What kc2t provides

- **Telegram confirmation at sign-in.** After the Keycloak password form, the
  `kc2t-telegram` execution sends one message with Approve and Cancel buttons.
  The challenge expires after 120 seconds; a second consume is rejected.
- **Password reset through Telegram and AD.** `/forgot?realm=<realm>` follows
  `pending → sent → expired` in `/forgot/wait` and issues a one-time reset link
  for 15 minutes. The password is written to AD DS over LDAPS by `svc-kc2t`
  through delegated `unicodePwd`; the service reports `forced_change: false`.
- **Recovery codes.** Ten one-time codes are generated in the cabinet after a
  Telegram confirmation, stored as HMAC-SHA256 outside the database and shown
  once. Five wrong codes lock the account for 15 minutes.
- **Browser cabinet and Telegram Mini App.** The browser cabinet uses OIDC
  authorization code with PKCE S256 and a sealed cookie. The Mini App at `/tma`
  authenticates Telegram `initData` and uses a two-hour sealed session. Every
  cabinet request rechecks the AD binding and group.
- **HA-ready service.** HTTP and Mini App replicas are active/active; a shared
  PostgreSQL lease with an epoch gives one owner for Telegram long polling,
  delivery and retention. There is no data plane, no VIP and no WireGuard
  failover in kc2t.
- **Keycloak themes and multi-realm operation.** Both `kc2t` and `kc2t-v2`
  login themes are bundled, including fallback pages for a branding theme that
  does not carry the kc2t templates. `/forgot` and `kc2tctl reset-password`
  accept realms listed in `KC2T_ALLOWED_REALMS`.

## Deployment model and responsibilities

kc2t is a service and a Keycloak provider, not a complete identity platform.
There is **no official Docker image or Docker Compose deployment** in the
public product. The supported deployment shape is the operating-system service
on Linux with systemd — one node or two nodes for HA — described in
[docs/INSTALL.md](docs/INSTALL.md) and [deploy/README.md](deploy/README.md).

The following remain the responsibility of the infrastructure administrators,
as with other Keycloak modules and identity-provider components:

- Active Directory DS, its schema extension, LDAPS certificates, group
  membership and delegated password reset rights for `svc-kc2t`;
- PostgreSQL, its storage, backup, availability and TLS policy;
- Keycloak installation, its database, cluster/Infinispan configuration,
  realm and client settings;
- the public hostname, DNS, TLS certificates, the chosen ingress (verified
  paths: Angie reverse proxy or Cloudflare Tunnel), trusted proxy CIDRs and
  host firewall;
- the Telegram bot, its domain binding, token storage and BotFather settings;
- operating-system users, secret-file permissions, systemd units and backups
  of `secret.key` and `recovery-code.key`.

## Quick start

1. Prepare AD DS: the `kc2tTelegramId` attribute, the group referenced by
   `KC2T_AD_GROUP_DN`, the delegated account `svc-kc2t` and LDAPS.
2. Prepare PostgreSQL 18 and Keycloak 26.8.1 (supported versions: 26.6.4,
   26.7.5, 26.8.1, 26.8.2).
3. Follow [docs/INSTALL.md](docs/INSTALL.md) and choose the single-node or
   two-node systemd deployment in [deploy/README.md](deploy/README.md).
4. Create the bot in BotFather, bind the Mini App domain, press Start once, and
   run the verification checklist in
   [docs/INSTALL.md](docs/INSTALL.md#verification-checklist).

The provider JAR is independent of the installation domain. The login page
reads the public forgot-password URL from the realm attribute
`kc2t.forgot.url`, set to `https://<public-host>/forgot` in every realm that
uses a kc2t theme; `KC2T_PUBLIC_URL` uses the same external hostname. Without
the attribute the forgot link is hidden. The release bundle contains the
universal JAR; changing the domain updates `KC2T_PUBLIC_URL` and the realm
attribute without rebuilding the JAR or running `kc.sh build`.

## Release assets

A release provides `kc2t-v0.1.0-bundle.tar.gz` (and the stable alias
`kc2t-bundle.tar.gz`), `SHA256SUMS`, `SHA256SUMS.sig` and `release-key.asc`.
Verify the signed checksums before unpacking:

```bash
gpg --import release-key.asc
gpg --verify SHA256SUMS.sig SHA256SUMS
sha256sum -c SHA256SUMS
```

Then unpack the archive and verify the files inside:

```bash
tar -xzf kc2t-v0.1.0-bundle.tar.gz
cd kc2t-v0.1.0
sha256sum -c SHA256SUMS
```

## Documentation

| Document | Content |
| --- | --- |
| [INSTALL](docs/INSTALL.md) | AD DS, PostgreSQL, Keycloak, service, realm and listener contracts |
| [REVERSE-PROXY](docs/REVERSE-PROXY.md) | Angie, Cloudflared, trusted proxies and SPI service URL |
| [KEYCLOAK](docs/KEYCLOAK.md) | JAR, themes, browser flow, multi-realm operation, upgrades |
| [OPERATIONS](docs/OPERATIONS.md) | HA, lease/epoch, drain, backup, key rotation and limitations |
| [ADMIN](docs/ADMIN.md) | `kc2tctl`, password reset, audit, recovery codes, drain |
| [SECURITY](docs/SECURITY.md) | trust boundaries, secrets, PII, revocation and rate limits |
| [TELEGRAM](docs/TELEGRAM.md) | BotFather, Mini App, `initData`, limits |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | components, flows, data model and API surface |
| [TROUBLESHOOTING](docs/TROUBLESHOOTING.md) | known errors and fixes |
| [UPGRADE](docs/UPGRADE.md) | schema versions, release order and rollback |
| [PORTALAWG3-INTEGRATION](docs/PORTALAWG3-INTEGRATION.md) | optional integration with portalAWG3, OIDC claims, roles and acceptance checklist |
| [SPI-API](provider/SPI-API.md) | provider-to-service HTTP contract |
| [CHANGELOG](CHANGELOG.md) | release history |

## License

kc2t is licensed under the GNU Affero General Public License v3.0 or later.
See [LICENSE](LICENSE) and [NOTICE](NOTICE).
