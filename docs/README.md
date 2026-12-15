# kc2t documentation

kc2t is a standalone Telegram second factor, password reset and recovery
service for Keycloak. It is not tied to one management panel: any Keycloak
realm can use the `kc2t-telegram` execution and the kc2t cabinet, while the
optional [portalAWG3 integration](PORTALAWG3-INTEGRATION.md) shows one
deployment that passes OIDC claims, roles and `acr=kc2t` between the products.

## Screenshots

Cabinet profile, Telegram binding and password policy:

![kc2t cabinet profile](screenshots/cabinet-profile.png)

Password reset page:

![kc2t forgot password page](screenshots/forgot.png)

## Start here

- [INSTALL](INSTALL.md) — AD DS preparation, PostgreSQL, Keycloak, the kc2t
  service, realm objects and listener contracts.
- [REVERSE-PROXY](REVERSE-PROXY.md) — one public hostname with Angie,
  Cloudflared or direct origin, trusted proxies, headers and SPI `service_url`.
- [KEYCLOAK](KEYCLOAK.md) — provider JAR, themes, browser flow, multi-realm
  operation and upgrades.
- [OPERATIONS](OPERATIONS.md) — HA topology, lease/epoch, drain, backup, key
  rotation and known limitations.
- [ADMIN](ADMIN.md) — `kc2tctl`, password reset, audit and recovery codes.
- [SECURITY](SECURITY.md) — trust boundaries, secrets, PII, revocation and
  rate limits.
- [TELEGRAM](TELEGRAM.md) — BotFather, the Mini App, `initData` and Bot API
  limits.
- [ARCHITECTURE](ARCHITECTURE.md) — components, login/reset/cabinet flows,
  data model and API surface.
- [TROUBLESHOOTING](TROUBLESHOOTING.md) — common errors and checks.
- [UPGRADE](UPGRADE.md) — schema versions, release order and rollback.
- [PORTALAWG3-INTEGRATION](PORTALAWG3-INTEGRATION.md) — optional OIDC
  integration with portalAWG3 and the acceptance checklist.
- [SPI-API](../provider/SPI-API.md) — provider-to-service HTTP contract.
- [CHANGELOG](../CHANGELOG.md) — release history.

## Deployment responsibilities

The supported deployment shape is the kc2t service on Linux with systemd,
single-node or two-node HA. The public product has no official Docker image or
Docker Compose deployment. The confirmed and tested authentication scheme is
the realm-wide `browserFlow=kc2t browser`; the verified ingress paths are an
Angie reverse proxy and a Cloudflare Tunnel (`cloudflared`), both on the same
public HTTPS hostname.

The administrator provides and operates AD DS and LDAPS, PostgreSQL, Keycloak,
the public hostname, TLS termination, the ingress, DNS, firewall rules, backups
and the Telegram bot.
