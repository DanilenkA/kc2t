# Changelog

[Русский](CHANGELOG.md) | English

## Unreleased

- Telegram delivery claims the challenge row in PostgreSQL before sending, so
  the request that creates a challenge and the delivery worker of another
  replica send one message instead of two; if the claim is lost, the response
  is `pending` instead of the request failing with HTTP 500.
- `POST /admin/v1/drain` and `POST /admin/v1/resume` (and
  `kc2tctl drain`/`resume`) take a replica out of the upstream rotation:
  `/readyz` answers 503 while `/healthz` stays 200, the process keeps its leases
  and finishes the requests it has. The state is not persisted.
- `KC2T_PUBLIC_URL` is required at start (absolute HTTPS URL without query or
  fragment, trailing slash normalized; a missing value stops the service with
  an error naming the variable), and the built-in default domain is removed.
- The provider JAR is domain-independent: the login themes read the realm
  attribute `kc2t.forgot.url` at render time and hide the forgot link when it
  is missing, instead of embedding a build-time URL. `KC2T_FORGOT_URL` is
  removed.
- The runtime forgot URL works on both themes, multi-realm isolation is
  preserved, Admin API updates apply at runtime, and the link is hidden when
  the realm attribute is absent.
- The release bundle and product documentation cover systemd single-node and
  systemd two-node HA deployments, Angie/Cloudflared, listener/SPI contracts,
  multi-realm operation and themes. There is no official Docker image or
  Docker Compose deployment.
- Password reset works per realm: `/forgot?realm=<realm>` and
  `kc2tctl reset-password --realm` target one realm from
  `KC2T_ALLOWED_REALMS`; the realm travels into the reset row, the limits, the
  audit row and the logout. A request without a realm keeps the old behaviour.
- The theme ships twice: `kc2t` on the classic parent and `kc2t-v2` on
  `keycloak.v2`; the forgot link carries the realm. `scripts/theme-merge.sh`
  adds the pages to an existing branding theme, and a theme without them gets a
  working fallback page instead of a 500.
- `kc2t forms` is `ALTERNATIVE`, so a live SSO cookie skips the password and
  Telegram steps. The supported deployment scheme sets `browserFlow` to
  `kc2t browser` realm-wide in every realm that uses kc2t; no client-level
  overrides are required. Angie reverse proxy and Cloudflare Tunnel
  (`cloudflared`) are supported on one public hostname.
- `/forgot`, `/forgot/wait`, `/reset/{token}` and the result page share the
  cabinet layout: the stylesheet, the card, the notice and error styles.

## v0.1.0 (2026-12-13)

First packaged release: the provider, the service and the repeatable install.

### Login

- Keycloak browser flow `kc2t browser` with the `kc2t-telegram` step: password,
  an Approve button in Telegram, then the session.
- Theme `kc2t` with the login, waiting, rate-limited, recovery, access-denied,
  not-configured and error pages in Russian and English.
- `prompt=login` on the cabinet authorization request. A stale SSO cookie
  restarts the login instead of skipping the second factor.
- Challenge TTL 120 seconds, browser poll every 2 seconds, 3 delivery attempts,
  60-second resend interval per kind, 3 challenges per user in 5 minutes.

### Password and recovery

- Forgot flow with a sealed reference: `/forgot` follows `pending → sent →
  expired` through `/forgot/wait` without JavaScript.
- One-time reset links valid for 15 minutes. Five failed submissions cancel the
  link. `unicodePwd` goes through the delegated account, and Keycloak sessions
  close after the reset.
- Ten recovery codes per batch, 10 base32 characters each, stored as
  HMAC-SHA256 and shown once. Regeneration revokes the previous batch. Five wrong
  codes lock the account for 15 minutes; the counter comes from `audit`.

### Cabinet and Mini App

- Cabinet over OIDC with PKCE S256 and a sealed cookie for 8 hours: profile,
  password, recovery codes and history pages.
- Mini App at `/tma` logging in by `initData`. The menu button and the inline
  button open the same page. A Mini App session rechecks the Telegram binding,
  the activated chat and the AD group on every request.
- Mini App session 2 hours; `initData` `auth_date` no older than 5 minutes;
  server clock tolerance 60 seconds.
- Greeting and the post-approval message follow the user's timezone offset.

### Operations

- Background role `telegram-poller` as a lease with an epoch: one owner for long
  polling, delivery and retention. Renew every 10 seconds, free after 30
  seconds. A graceful failover takes 0.61 to 0.70 seconds; a crash costs up
  to 30 seconds.
- `kc2tctl` over a private admin API on `127.0.0.1:8081` with a separate token.
- Prometheus metrics on the same listener: `kc2t_challenges_total`,
  `kc2t_delivery_attempts_total`, `kc2t_delivery_seconds`,
  `kc2t_telegram_errors_total`, `kc2t_ad_operations_total`,
  `kc2t_recovery_codes_remaining`, `kc2t_lease_owner`,
  `kc2t_cabinet_logins_total`, `kc2t_cabinet_denied_total`,
  `kc2t_ratelimit_hits_total`.
- Retention: challenges 30 days, audit 365 days, deliveries 7 days. A pending
  challenge is never removed.
- Schema 5: `00005` adds `leases` with an epoch.

### Packaging

- systemd deployment on one node or two HA nodes with external PostgreSQL,
  Keycloak and a reverse proxy or Cloudflare Tunnel.
- Release bundle with `MANIFEST.json`, `SHA256SUMS` and GPG signing.
- The provider supports Keycloak 26.6.4, 26.7.5, 26.8.1 and 26.8.2. The 26.6.x
  line needs `theme-resources.ftl` in the theme.

### Release

- The v0.1.0 release bundle is signed; verify `SHA256SUMS.sig` with
  `release-key.asc`.
- Set the realm attribute `kc2t.forgot.url=https://<public-host>/forgot` in
  every realm to match `KC2T_PUBLIC_URL=https://<public-host>`.
