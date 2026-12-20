# Reverse proxy and public ingress

[Русский](REVERSE-PROXY.md) | English

kc2t has one public origin: `https://kc2t.example.com`. The supported deployment scheme includes an Angie reverse proxy and a Cloudflare Tunnel (`cloudflared`); both publish the same hostname and use the same `KC2T_PUBLIC_URL`, trusted-proxy policy, realm-wide `browserFlow=kc2t browser` and `kc2t.forgot.url` realm attribute. Direct origin access and Cloudflare to Angie remain documented variants, not separate hostnames. Do not create a separate hostname for each ingress path. `KC2T_PUBLIC_URL` fixes the external scheme and authority; kc2t does not build reset or cabinet links from `Host` or `X-Forwarded-Host`, and `X-Forwarded-Proto` does not change the canonical origin. kc2t itself does not terminate TLS; it listens on plain HTTP behind the trusted proxy or tunnel.

The examples are [deploy/angie/kc2t.conf.example](../deploy/angie/kc2t.conf.example) and [deploy/cloudflared/config.yml.example](../deploy/cloudflared/config.yml.example). Addresses in this document are RFC 5737 documentation addresses.

## Supported ingress schemes

Both ingress paths are supported:

- **Angie reverse proxy** — Angie terminates TLS for the single public hostname and proxies to both kc2t nodes (active/active upstream).
- **Cloudflare Tunnel** — `cloudflared` publishes the same public hostname to each node's `KC2T_HTTP_ADDR`; TLS terminates at Cloudflare's edge.

Both schemes use one hostname for Keycloak and kc2t, identical `KC2T_PUBLIC_URL` on all nodes, `kc2t.forgot.url=https://<public-host>/forgot` in every realm, and only the actual proxy or connector sources in `KC2T_TRUSTED_PROXIES`.

## Listener contract

Set these values together on every node:

```ini
KC2T_PUBLIC_URL=https://kc2t.example.com
KC2T_HTTP_ADDR=0.0.0.0:8090
KC2T_ADMIN_ADDR=127.0.0.1:8081
KC2T_TRUSTED_PROXIES=127.0.0.1/32,::1/128,198.51.100.10/32
KC2T_TRUST_PROXY=false
```

`KC2T_HTTP_ADDR` is one HTTP listener, default `127.0.0.1:8080`. It serves both the public pages and the SPI API. `KC2T_ADMIN_ADDR` is the separate private listener, default `127.0.0.1:8081`, and stays on loopback. The admin listener is never an Angie or cloudflared upstream.

The bind variants:

- **Loopback bind** (`127.0.0.1:8080` or `127.0.0.1:8090`): a proxy or connector on the same host reaches `127.0.0.1`; the traffic never leaves the host. This is the single-node default.
- **Node-address bind** (`<node-ip>:8090`): the cloudflared origin and the Angie upstream both use the same node address, not `127.0.0.1`. When a local connector connects back through the node address, add the node's own `/32` to `KC2T_TRUSTED_PROXIES`.
- **Wildcard bind** (`0.0.0.0:8090`): the host firewall accepts port 8090 only from loopback and the proxy or Keycloak sources. Never expose this port to the LAN or the Internet.

`KC2T_PUBLIC_URL` is required at start. It must be an absolute HTTPS URL without query or fragment; a trailing slash is normalized. A missing or invalid value stops the service with an error naming `KC2T_PUBLIC_URL`. It is never inferred from the request.

## SMTP endpoint and two nodes

SMTP is not an HTTP vhost. `KC2T_SMTP_ADDR` binds a plain TCP listener per node; do not proxy it through Angie's HTTP vhosts or the Cloudflare Tunnel. In a two-node installation bind each node's internal address on port 25 (`<node-a-ip>:25`, `<node-b-ip>:25`) and put one internal TCP VIP/NLB or DNS name in front of both nodes for equipment that supports only one SMTP server address. The VIP, health check, DNS and firewall are infrastructure responsibilities; kc2t itself has no data plane and only binds its node address. When a local MTA already owns `127.0.0.1:25` on a node, bind the node address explicitly rather than `0.0.0.0:25`. The shipped systemd unit grants `CAP_NET_BIND_SERVICE`; a custom unit must add `AmbientCapabilities=CAP_NET_BIND_SERVICE` and `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`. Optional SMTP AUTH is negotiated inside the same plain TCP session and does not change this routing: the shared credentials are configured on both nodes, and the port still must not be published through the HTTP proxy or the tunnel. Do not confuse this listener with the HTTP `KC2T_HTTP_ADDR`/Angie contract above.

## Which forwarding headers kc2t trusts

`KC2T_TRUSTED_PROXIES` is a comma- or whitespace-separated CIDR list. Bare IP addresses without a mask are rejected at startup. Host bits are masked, and an IPv4-mapped IPv6 prefix is normalized to IPv4.

For a request from a trusted peer, kc2t tries these sources in order:

1. `CF-Connecting-IP`;
2. `X-Real-IP`;
3. the first valid address in `X-Forwarded-For`.

An empty or invalid source falls through to the next one. If none is usable, kc2t keeps the transport peer. A request from any other peer uses only `RemoteAddr`; its forwarding headers cannot change the audit IP or the rate-limit bucket. Hostnames, ports and IPv6 zones are not accepted as client addresses. IPv4-mapped IPv6 values become IPv4.

`CF-Connecting-IP` is trusted only from cloudflared or another explicitly listed proxy. The first valid XFF entry is safe only when Angie replaces the incoming header with the resolved `$remote_addr`, as in the example. Do not replace that assignment with `$proxy_add_x_forwarded_for`: appending to an attacker-supplied header does not establish trust.

For compatibility, `KC2T_TRUST_PROXY=true` without `KC2T_TRUSTED_PROXIES` keeps the old behavior and accepts only `CF-Connecting-IP`. It does not enable `X-Real-IP` or XFF. New installations should set an explicit CIDR list and leave the legacy flag false.

The resolved address feeds the forgot-request IP limit, the Mini App limiter and audit rows. Two clients behind one proxy therefore have separate buckets and separate audit addresses.

## Angie requirements

The example configures real IP resolution before proxying:

- `set_real_ip_from` lists the actual previous hops only: local cloudflared, another Angie, or the Cloudflare address ranges used by the installation when Cloudflare connects to Angie directly. Do not list clients. A multi-homed proxy requires every source address it uses.
- `real_ip_header CF-Connecting-IP` and `real_ip_recursive on` resolve the client address through the trusted chain.
- After real IP resolution, Angie rewrites all three client headers with the resolved `$remote_addr`:

  ```angie
  proxy_set_header CF-Connecting-IP $remote_addr;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $remote_addr;
  ```

  Never use `$proxy_add_x_forwarded_for` for `X-Forwarded-For`.

- `proxy_next_upstream` does not include `non_idempotent`. Do not add it. A proxy must not repeat `POST /forgot`, reset submissions or challenge consume calls on another node. With `proxy_next_upstream error timeout http_503`, a connection-level failure may move an idempotent request, while a POST that reached a node is not replayed.
- `/healthz`, `/readyz`, `/metrics` and `/admin/*` return 404 at the public virtual host. The 404 locations come before the catch-all.
- Password-reset routes (`/forgot`, `/forgot/wait`, `/reset/`) keep `Cache-Control: no-store`; the application sets it and the example also disables intermediary caching. Do not cache public pages or reset responses.
- The application sends a strict Content Security Policy with `style-src 'self'`; do not add `unsafe-inline` or rewrite it in the proxy.
- `least_conn` distributes requests while sealed cabinet cookies and PostgreSQL state work on either node. Sticky sessions are not needed and must not be required. `max_fails=1 fail_timeout=10s` removes a failed node temporarily. Community Angie has no active upstream probes, so the rolling procedure is explicit: `kc2tctl drain` makes `/readyz` answer 503, the proxy stops sending new requests, in-flight work finishes, and only then the node is stopped. `kc2tctl resume` reverses it. `/healthz` keeps answering 200 while draining, so a 503 from `/readyz` is not a crash.

## Keycloak behind the proxy

Keycloak has its own proxy settings, separate from `KC2T_TRUSTED_PROXIES`:

- `KC_PROXY_HEADERS=xforwarded`;
- `KC_PROXY_TRUSTED_ADDRESSES` restricted to the controlled proxy addresses;
- `KC_HOSTNAME` set explicitly to the public Keycloak URL;
- the public Keycloak hostname and the kc2t hostname both stay HTTPS at the edge; the internal HTTP hop to Keycloak is only on the trusted network.

Forwarded headers from any other source are spoofable. This Keycloak configuration does not protect kc2t audit IPs or rate limits; that is the job of `KC2T_TRUSTED_PROXIES`.

## cloudflared requirements

- Use one ingress hostname. The first rule rejects `/healthz`, `/readyz`, `/metrics` and `/admin` with `http_status:404`; the path rule comes before the catch-all. The next rule sends every other path to the local `KC2T_HTTP_ADDR`; the final rule returns `http_status:404`.
- The origin is exactly the node's `KC2T_HTTP_ADDR`. If kc2t binds to a node address, the origin is that node address, not loopback. If kc2t binds to loopback, the origin is `http://127.0.0.1:<port>`.
- For a local connector that connects back through the node address, include the node's own `/32` in `KC2T_TRUSTED_PROXIES`. For a loopback bind include the loopback CIDR(s). For a remote connector include its exact address or a narrow connector subnet, not the whole LAN.
- A remote-managed tunnel must set `httpHostHeader` to the public hostname (`kc2t.example.com`) so the origin sees the canonical host. A local tunnel uses the `ingress` rules in the example.
- TLS terminates at Cloudflare's edge; the origin plain HTTP is allowed only along the trusted tunnel path. `KC2T_PUBLIC_URL` remains the HTTPS origin.
- `CF-Connecting-IP` is accepted only from a trusted peer. Do not use the legacy `KC2T_TRUST_PROXY=true` without a CIDR list for a new installation.

## SPI service_url and two Keycloak nodes

The Keycloak execution config `kc2t-spi` stores one `service_url`, and that value is shared by every Keycloak node in the realm. In the two-node layout the service must therefore be reachable from each Keycloak node without an undeclared NAT or DNAT rule.

A working layout:

1. On both kc2t nodes set `KC2T_HTTP_ADDR=0.0.0.0:8090` and `KC2T_ADMIN_ADDR=127.0.0.1:8081`.
2. On both nodes set `KC2T_TRUSTED_PROXIES` to the real Angie and cloudflared source CIDRs, plus loopback entries for local hops.
3. In the host firewall accept TCP 8090 on the node address only from the Angie nodes (and the connector if it uses the node address); accept it on loopback for the local Keycloak. Drop every other source.
4. In the Keycloak execution config set `service_url=http://127.0.0.1:8090` on both nodes. Each Keycloak node reaches its local kc2t through loopback; Angie reaches both kc2t nodes on their node addresses.

An alternative is a node-address bind with a narrow firewall rule for both Keycloak nodes and a `service_url` that resolves to one reachable address from both Keycloak nodes (for example a shared service address). Whatever variant is chosen, write the exact addresses and firewall rules in the installation notes; do not rely on an undocumented NAT rule.

Single-node installations keep `service_url=http://127.0.0.1:8080` with the default loopback listener.

## HA boundaries

HTTP is active/active. Both nodes use the same `secret.key` for sealed cookies and the same PostgreSQL database for challenges, reset state, audit and leases. Only `telegram-poller`, queued delivery and retention have one lease owner with an epoch. A lost lease stops background work; it does not turn HTTP passive.

Keycloak active/active uses Infinispan/JGroups and its shared database. Its SSO session is separate from the kc2t sealed cabinet session. An active Keycloak SSO cookie may skip a repeated Telegram challenge; `prompt=login` forces a fresh one. The scheme sets `browserFlow=kc2t browser` realm-wide in the realm; `prompt=login` still forces a fresh challenge when required.

kc2t has no data plane. Data VIP, keepalived, NAT shim and WireGuard failover do not belong to this deployment. An internal TCP VIP/NLB used to give equipment one SMTP address is also infrastructure-provided and outside the kc2t service.

References:

- <https://www.keycloak.org/server/reverseproxy>
- <https://developers.cloudflare.com/fundamentals/reference/http-request-headers/>
- <https://angie.software/en/http/#proxy_set_header>
- <https://angie.software/en/http/#real_ip_recursive>
- <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_next_upstream>
