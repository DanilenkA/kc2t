# TROUBLESHOOTING

[Русский](TROUBLESHOOTING.md) | English

Start with the logs of the service and Keycloak on the node that failed:

```bash
journalctl -u kc2t -n 100 --no-pager
journalctl -u keycloak -n 100 --no-pager
```

The service never logs tokens, passwords or DSNs. If a log line contains one of
them, rotate the value.

## Configuration and startup

| Symptom | Cause | Fix |
| --- | --- | --- |
| startup fails naming `KC2T_PUBLIC_URL` | the required canonical origin is missing or is not an absolute HTTPS URL without query or fragment | set `KC2T_PUBLIC_URL=https://<public-host>`; a trailing slash is normalized, a missing value never falls back to a built-in domain |
| startup rejects `KC2T_TRUSTED_PROXIES` | the entry is a bare IP, hostname or malformed CIDR | use a prefix such as `192.0.2.10/32`; the error names `KC2T_TRUSTED_PROXIES` |
| startup rejects an HTTP Keycloak URL | `KC2T_KEYCLOAK_URL=http://...` without `KC2T_KEYCLOAK_ALLOW_HTTP=true` | use `https://` for an external Keycloak; set the explicit allow flag only on an isolated local trust boundary |
| startup fails on `KC2T_AD_GROUP_DN` or AD fields | AD section is half-configured or the password source is wrong | set every required `KC2T_AD_*` value and one password source |
| startup rejects `KC2T_SMTP_ADDR` | the value is not a TCP `host:port` or the port is not 1 to 65535 | set a value such as `<node-ip>:25`, or leave it empty to keep the SMTP listener off |
| startup refuses the SMTP gateway | `KC2T_SMTP_ADDR` is set while the AD section or the Telegram bot token is missing | configure AD and the bot, or unset `KC2T_SMTP_ADDR` |
| startup rejects SMTP AUTH credentials | only one of `KC2T_SMTP_AUTH_USERNAME` and the password is set, the password file is unreadable or empty, or both password sources are set | set both username and exactly one password source (0600 file or value), or leave both empty to keep AUTH off; the error names the variable and never prints the password |
| EHLO has no `AUTH` while the equipment requires a login | `KC2T_SMTP_AUTH_USERNAME` and the password are both unset (or only one is set and startup refused) | set both and the same shared credentials on both nodes; when both are empty AUTH is off by design |
| `database migrations required` at start | the schema is older than the binary | apply the migrations once, see [docs/UPGRADE.md](UPGRADE.en.md) |
| `database schema is behind the binary` | the service started before the one-shot migration | run the migration on one node, then restart |

## LDAPS and AD

| Symptom | Cause | Fix |
| --- | --- | --- |
| `ad: URL scheme "ldap" is not supported, want ldaps` | plain LDAP in the environment | use `ldaps://<dc-host>:636`; AD refuses password writes otherwise |
| `x509: certificate signed by unknown authority` | the DC certificate is not in the system roots | put the CA chain in `/etc/kc2t/ad-ca.pem` and set `KC2T_AD_CA_FILE` |
| `connect: connection refused` on 636 | LDAPS is not enabled on the DC or a firewall blocks 636 | check `Test-NetConnection <dc-host> -Port 636` on the DC side |
| bind fails with `49` | wrong `svc-kc2t` password or DN | check `/etc/kc2t/ad-bind-password` and `KC2T_AD_BIND_DN` |
| reset fails with `50` | `svc-kc2t` has no delegated right | check the delegation on the user OU for reset and change password |
| reset fails with `19` | password policy rejected the generated value | check the domain length and complexity policy |

### unicodePwd

- The attribute is written with `replace` and a UTF-16LE value in quotes. The
  service does this; do not test it with an LDIF that uses plain UTF-8.
- Password modify extended operation (RFC 3062) is not supported by the DC. The
  service uses `replace unicodePwd`.
- Writing `pwdLastSet` fails with code 50. The service does not write it and
  reports `forced_change: false`.
- `minPwdAge` blocks a change, not a reset. When the domain sets it, a user who
  changed a password recently cannot change it again until the age passes. A
  reset through `/forgot` still works.

## Keycloak and the provider

| Symptom | Cause | Fix |
| --- | --- | --- |
| `The confirmation service is unavailable` | the provider cannot call the API, or the token file is unreadable | see `provider-service-token` below and check `service_url` |
| `Kc2tException: service token file is unreadable` in `keycloak.log` | `/etc/kc2t` is 0750 `root:kc2t` and Keycloak cannot enter it | keep the provider token in `/etc/keycloak/kc2t-provider-token` 0640 `keycloak:keycloak` |
| login page answers 500 with `TemplateNotFoundException: theme-resources.ftl` | Keycloak 26.6.x has no such base file | the theme ships its own copy; rebuild the JAR and run `kc.sh build` |
| the wait or recovery page is a plain fallback page | the realm theme is a branding theme without the kc2t templates | run `scripts/theme-merge.sh --replace-login`, then `kc.sh build`; see [docs/KEYCLOAK.md](KEYCLOAK.en.md#an-existing-branding-theme) |
| `already_logged_in` in the Keycloak log | a Keycloak SSO cookie survived the flow | the cabinet sends `prompt=login` and restarts the login once; on a second refusal the user sees the restart page |
| `temporarily_unavailable` after a long idle | the auth session expired while the SSO cookie stayed | the cabinet logs out through the provider and starts a new login |
| login loops back to the password form | the user is not in the configured group | check the group membership against `KC2T_AD_GROUP_DN`; the page says `access_denied` |
| Multi-realm reset does not log out sessions of another realm | that realm has no `kc2t-admin` service account or lacks `view-users`/`query-users`/`manage-users` | create `kc2t-admin` in every realm listed in `KC2T_ALLOWED_REALMS` with those roles and the configured secret |
| `not_configured` page | the execution has no `kc2t-spi` configuration | set the execution config in the Keycloak console or re-import the realm template |
| wrong `service_url` in a two-node realm | one execution config is shared by both Keycloak nodes | use `service_url=http://127.0.0.1:8090` on both nodes with `KC2T_HTTP_ADDR=0.0.0.0:8090` and firewall to loopback and Angie, or another documented layout in [docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md#spi-service_url-and-two-keycloak-nodes) |
| the forgot link is missing on the login page | the realm attribute `kc2t.forgot.url` is missing or blank | set `kc2t.forgot.url` to `https://<public-host>/forgot` in that realm (Keycloak Console or Admin API, see [docs/KEYCLOAK.md](KEYCLOAK.en.md#the-artifact)); no JAR rebuild or restart is needed |
| the forgot link opens the wrong host | `kc2t.forgot.url` points at another domain or differs from `KC2T_PUBLIC_URL` | set `kc2t.forgot.url` and `KC2T_PUBLIC_URL` to the same external hostname (`https://<public-host>/forgot` and `https://<public-host>`); edit the realm attribute, no rebuild needed |

### provider-service-token

The service token is one value in two files. The provider sends it as
`Authorization: Bearer`; the service compares it. When they differ, the API
answers 401 and the provider shows the unavailable page.

```bash
# both files must hold the same line
tr -d '\n' </etc/kc2t/service-token | sha256sum
tr -d '\n' </etc/keycloak/kc2t-provider-token | sha256sum
sudo -u keycloak test -r /etc/keycloak/kc2t-provider-token && echo readable
```

## Telegram

| Symptom | Cause | Fix |
| --- | --- | --- |
| `403 Forbidden: bot was blocked by the user` | the user blocked the bot | the user unblocks it and presses Start |
| `400 Bad Request: chat not found` | Start was never pressed | the user opens the bot and presses Start |
| `Conflict: terminated by other getUpdates request` | two processes poll with the same token | stop the extra copy; only the lease owner polls |
| menu button missing | BotFather has no domain for the bot | `/setdomain` in BotFather, restart the service |
| Mini App shows `webapp_not_linked` | no AD account carries the Telegram ID | an AD administrator writes `kc2tTelegramId` |
| Mini App shows `webapp_not_activated` | no Start, or the bot is blocked | press Start or unblock the bot |
| `initData` rejected | clock skew over 60 seconds, or the page is older than 5 minutes | check the client clock and reopen the Mini App |

## Rate limit, no-store and leases

`429` with `Retry-After` is the normal answer to a repeated challenge. The user
waits the shown number of seconds; an administrator does not need to act. A
`429` for every attempt means a client loops on the challenge: look for a second
browser tab or a script.

A resend for the same kind waits 60 seconds. The user may still request 3
challenges in 5 minutes across login, reset and codes.

If a reset or fallback page is cached, an intermediary overrides the application
policy: preserve `Cache-Control: no-store` and disable proxy caching for
forgot/reset as in [deploy/angie/kc2t.conf.example](../deploy/angie/kc2t.conf.example).

Both nodes report `kc2t_lease_owner 0`:

```bash
/opt/kc2t/kc2tctl lease telegram-poller
journalctl -u kc2t | grep -i lease
```

The row expires by itself. A graceful stop releases the lease at once; a crash
costs up to 30 seconds.

## Reverse proxy and Cloudflare Tunnel

| Symptom | Cause | Fix |
| --- | --- | --- |
| every client gets `429` together | forwarding headers are ignored and all requests share the proxy IP | add the actual proxy source CIDR to `KC2T_TRUSTED_PROXIES`; do not enable global header trust |
| audit shows `127.0.0.1` or the Angie address | the connector source is missing from the CIDR list | include the exact Angie/cloudflared source, including the node's own address when it connects through `KC2T_HTTP_ADDR` |
| a direct client can spoof `CF-Connecting-IP` | legacy `KC2T_TRUST_PROXY=true` without a CIDR list | set explicit trusted CIDRs and leave the legacy flag false |
| `502 Bad Gateway` from Cloudflare | the tunnel is up but the origin port is closed or the address is wrong | check that cloudflared targets the exact `KC2T_HTTP_ADDR`; `curl -fsS http://<origin>/tma` on the node |
| `504` on a slow path | upstream timeout or a stopped node | check `/readyz` on both nodes and the proxy upstream list |
| `502` after moving to a node-address bind | cloudflared still targets `127.0.0.1` or the old port | set the origin to exactly match `KC2T_HTTP_ADDR` and check the firewall |
| `/healthz`, `/readyz`, `/metrics` or `/admin/*` is public | the proxy forwards every path | add the 404 rules from [deploy/angie/kc2t.conf.example](../deploy/angie/kc2t.conf.example) and [deploy/cloudflared/config.yml.example](../deploy/cloudflared/config.yml.example) |
| `1033` | the tunnel process is down | `systemctl status cloudflared`, restart it |
| the login page loads but assets are stale | the edge cached `/assets` | assets carry `?v=<commit>`; a new deploy changes the URL |
| a reset page is cached | an intermediary overrides the application policy | preserve `Cache-Control: no-store` and disable proxy caching for forgot/reset |

XFF is accepted only after `CF-Connecting-IP` and `X-Real-IP` fail, and only from
a trusted peer. If XFF contains a spoofed first address, check that Angie assigns
`X-Forwarded-For $remote_addr` instead of `$proxy_add_x_forwarded_for`.

## Database

| Symptom | Cause | Fix |
| --- | --- | --- |
| `/readyz` returns 503 | PostgreSQL is unreachable | check PostgreSQL and `/etc/kc2t/db.dsn` |
| `too many connections` | Keycloak and the service share `max_connections=200` | set `db-pool-max-size` 20 to 25 per Keycloak node; the service uses 10 |
| `database migrations required` at start | the schema is older than the binary | apply the migrations once, see [docs/UPGRADE.md](UPGRADE.en.md) |

## SMTP notification gateway

The SMTP listener is enabled only when `KC2T_SMTP_ADDR` is set. Check the journal on the node the equipment connects to and the `audit` table with `action` in `email.received`, `email.delivered`, `email.failed` and `email.rejected`.

| Symptom | Cause | Fix |
| --- | --- | --- |
| `530 5.7.0 Authentication required` on `MAIL FROM` | SMTP AUTH is enabled and the client has not authenticated in this session | configure the equipment for `AUTH PLAIN` or `AUTH LOGIN` with the shared login and password, or leave both `KC2T_SMTP_AUTH_*` values empty if the closed contour does not require AUTH |
| `535 5.7.8 Authentication failed` on `AUTH` | wrong shared username or password, or the two nodes carry different values | set the same `KC2T_SMTP_AUTH_USERNAME` and password value/file on both nodes and in the equipment; the reply does not include the password and there is no account lockout |
| `523 5.7.10 TLS is required` on `AUTH` | the client sends AUTH while SMTP AUTH is disabled on this node; the server does not advertise AUTH and has no TLS | enable the shared AUTH credentials on both nodes or configure the equipment not to send AUTH |
| `550 5.1.1 recipient not deliverable` on `RCPT TO` | the exact AD `userPrincipalName` was not found or is empty, `kc2tTelegramId` is empty or invalid, or the chat never pressed Start or is blocked | check the AD `userPrincipalName` and `kc2tTelegramId`, ask the user to press Start, and read `email.rejected` `details` (`upn`, `reason`). The SMTP reply stays neutral on purpose |
| `451 4.3.0 temporary failure` on `RCPT TO` or `DATA` | AD or PostgreSQL is unreachable, the chat lookup failed, or the queue insert failed | check the directory, `/readyz` and `journalctl -u kc2t`; the message was not queued, retry later |
| `250 OK` accepted but no Telegram message | the row in `email_messages` is `queued` and no worker is running, or `failed` after three attempts (for example the chat is blocked and Telegram answers `403`) | check `kc2tctl lease telegram-poller` on both nodes, that `KC2T_TELEGRAM_POLLER_ENABLED=true` on the lease holder, and the row's `status`, `attempts`, `next_at` and `last_error`; for Telegram `403` or a blocked chat the user unblocks the bot and presses Start; read audit `email.received`, `email.delivered`, `email.failed` and `email.rejected` |
| `421 4.3.2 too many concurrent sessions` | 16 SMTP sessions are already open on this node | retry later; check for stale clients or loops from the equipment |
| `452 4.5.3` after ten `RCPT TO` commands | the message has more than 10 recipients | send at most 10 recipients per message |
| `552 5.3.4` on `MAIL` or `DATA` | the message exceeds 1 MiB or the client declared a larger `SIZE` | split or shorten the message |
| connection refused or timeout on port 25 | the listener is off, bound to another address, or the firewall blocks the equipment | check `KC2T_SMTP_ADDR` on both nodes, `ss -ltn` on the node and the host firewall; bind the node address rather than `0.0.0.0:25` if the host has a local MTA on `127.0.0.1:25`; the port is not reachable through Angie or the tunnel |
| the process exits with `permission denied` while binding port 25 | the service runs as a non-root user without `CAP_NET_BIND_SERVICE`, and port 25 is below 1024 | use the shipped `deploy/kc2t.service`, which sets `AmbientCapabilities=CAP_NET_BIND_SERVICE` and `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`, or add those lines to your own unit or a systemd drop-in, then run `systemctl daemon-reload` and restart the service |
| port 25 works on only one node or failover does not work | equipment is pointed at one node IP or at a DNS round-robin without a health-checked TCP VIP that the device cached | publish one internal TCP VIP/NLB on port 25 to `<node-a-ip>:25` and `<node-b-ip>:25`, add an internal DNS name for the VIP and verify health checks; do not use the HTTP reverse-proxy hostname or Cloudflare Tunnel |
| `EHLO` does not advertise `STARTTLS` and TLS is not negotiated | TLS, STARTTLS and certificates are absent by design; the listener speaks plain TCP only | nothing to fix; send mail only inside the closed contour and restrict port 25 by bind address and firewall |
| message arrives without attachments or formatting | attachments and inline parts are ignored by design and HTML-only mail is converted to plain text | nothing to fix; audit `email.received` carries metadata only |
| accepted message has an empty body | the message contained only attachments or an empty text part | nothing to fix; headers are still delivered |
| a row stays `queued` with `next_at` in the future | the row is claimed by a worker for up to one minute, or backoff is running | wait; if it stays longer than the attempt window, check the lease and `attempts`/`last_error` |

The listener does not advertise STARTTLS, SMTPUTF8, BINARYMIME or DSN. With SMTP AUTH disabled it does not advertise AUTH and old equipment that sends `HELO` and `MAIL FROM` without any ESMTP extension works as is. With AUTH enabled it advertises `AUTH PLAIN LOGIN`, requires successful authentication before `MAIL FROM` (`530` without it, `535` for wrong credentials), and compares the shared credentials in constant time without logging or returning the password. There is no filter, spambox or cabinet page for this queue; the controls are the optional shared AUTH, the AD UPN, `kc2tTelegramId`, the activated chat and the network boundary. Listener setup is described in [docs/INSTALL.md](INSTALL.en.md#smtp-notification-gateway), the queue and background role in [docs/OPERATIONS.md](OPERATIONS.en.md#smtp-notification-queue), and network requirements in [docs/REVERSE-PROXY.md](REVERSE-PROXY.en.md#smtp-endpoint-and-two-nodes).

## Static assets

`/assets/*` is served with `Cache-Control: public, max-age=3600`, and an edge
proxy may keep its own copy. Templates reference the files through a versioned
URL (`?v=<commit>`), so a new build is fetched without a cache purge. If a page
still shows old JavaScript, the page itself is cached: reload it.
