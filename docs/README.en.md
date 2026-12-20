# kc2t documentation

[Русский](README.md) | English

kc2t is a standalone Telegram second factor, password reset and recovery
service for Keycloak. It is not tied to one management panel: any Keycloak
realm can use the `kc2t-telegram` execution and the kc2t cabinet, while the
optional [portalAWG3 integration](PORTALAWG3-INTEGRATION.en.md) shows one
deployment that passes OIDC claims, roles and `acr=kc2t` between the products.

The default documentation is Russian; English versions live in `*.en.md` files.

## Screenshots

Cabinet profile, Telegram binding and password policy:

![kc2t cabinet profile](screenshots/cabinet-profile.png)

Password reset page:

![kc2t forgot password page](screenshots/forgot.png)

## Start here

- [INSTALL](INSTALL.en.md) — AD DS preparation, PostgreSQL, Keycloak, the kc2t
  service, realm objects, listener contracts and the SMTP gateway.
- [REVERSE-PROXY](REVERSE-PROXY.en.md) — one public hostname with Angie,
  Cloudflared or direct origin, trusted proxies, headers and SPI `service_url`.
- [KEYCLOAK](KEYCLOAK.en.md) — provider JAR, themes, browser flow, multi-realm
  operation and upgrades.
- [OPERATIONS](OPERATIONS.en.md) — HA topology, lease/epoch, drain, SMTP queue,
  backup, key rotation and known limitations.
- [ADMIN](ADMIN.en.md) — `kc2tctl`, password reset, audit and recovery codes.
- [SECURITY](SECURITY.en.md) — trust boundaries, secrets, PII, revocation and
  rate limits.
- [TELEGRAM](TELEGRAM.en.md) — BotFather, the Mini App, `initData` and Bot API
  limits.
- [ARCHITECTURE](ARCHITECTURE.en.md) — components, login/reset/cabinet flows,
  SMTP gateway, data model and API surface.
- [TROUBLESHOOTING](TROUBLESHOOTING.en.md) — common errors and checks.
- [UPGRADE](UPGRADE.en.md) — schema versions, release order and rollback.
- [PORTALAWG3-INTEGRATION](PORTALAWG3-INTEGRATION.en.md) — optional OIDC
  integration with portalAWG3.
- [SPI-API](../provider/SPI-API.en.md) — provider-to-service HTTP contract.
- [CHANGELOG](../CHANGELOG.en.md) — release history.

## Deployment responsibilities

The supported deployment is the kc2t service on Linux with systemd, single-node
or two-node HA. The public product has no official Docker image or Docker
Compose deployment. The supported authentication scheme is the realm-wide
`browserFlow=kc2t browser`; Angie reverse proxy and Cloudflare Tunnel
(`cloudflared`) are supported on the same public HTTPS hostname.

The administrator provides and operates AD DS and LDAPS, PostgreSQL, Keycloak,
the public hostname, TLS termination, the ingress, DNS, firewall rules, backups
and the Telegram bot.
