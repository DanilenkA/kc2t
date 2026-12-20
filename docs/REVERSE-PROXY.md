# Обратный прокси и публичный ingress

Русский | [English](REVERSE-PROXY.en.md)

У kc2t один публичный origin: `https://kc2t.example.com`. Поддерживаемая схема развёртывания включает Angie reverse proxy и Cloudflare Tunnel (`cloudflared`); обе публикуют один и тот же hostname и используют одинаковые `KC2T_PUBLIC_URL`, политику trusted proxy, `browserFlow=kc2t browser` на уровне realm и атрибут realm `kc2t.forgot.url`. Прямой доступ к origin и схема Cloudflare → Angie остаются документированными вариантами, а не отдельными hostname. Не создавайте отдельный hostname для каждого варианта ingress. `KC2T_PUBLIC_URL` фиксирует внешнюю схему и authority; kc2t не строит ссылки сброса пароля или кабинета из `Host` или `X-Forwarded-Host`, а `X-Forwarded-Proto` не меняет канонический origin. Сам kc2t не завершает TLS; он слушает обычный HTTP за доверенным прокси или туннелем.

Примеры: [deploy/angie/kc2t.conf.example](../deploy/angie/kc2t.conf.example) и [deploy/cloudflared/config.yml.example](../deploy/cloudflared/config.yml.example). Адреса в этом документе — документационные адреса из RFC 5737.

## Поддерживаемые схемы ingress

Поддерживаются оба варианта ingress:

- **Angie reverse proxy** — Angie завершает TLS для единственного публичного hostname и проксирует запросы на оба узла kc2t (active/active upstream).
- **Cloudflare Tunnel** — `cloudflared` публикует тот же публичный hostname на `KC2T_HTTP_ADDR` каждого узла; TLS завершается на edge Cloudflare.

Обе схемы используют один hostname для Keycloak и kc2t, одинаковый `KC2T_PUBLIC_URL` на всех узлах, `kc2t.forgot.url=https://<public-host>/forgot` в каждом realm и только фактические источники прокси или коннектора в `KC2T_TRUSTED_PROXIES`.

## Контракт слушателей

Задайте эти значения вместе на каждом узле:

```ini
KC2T_PUBLIC_URL=https://kc2t.example.com
KC2T_HTTP_ADDR=0.0.0.0:8090
KC2T_ADMIN_ADDR=127.0.0.1:8081
KC2T_TRUSTED_PROXIES=127.0.0.1/32,::1/128,198.51.100.10/32
KC2T_TRUST_PROXY=false
```

`KC2T_HTTP_ADDR` — единственный HTTP listener, по умолчанию `127.0.0.1:8080`. Он обслуживает и публичные страницы, и SPI API. `KC2T_ADMIN_ADDR` — отдельный приватный listener, по умолчанию `127.0.0.1:8081`; он всегда остаётся на loopback. Admin-listener никогда не используется как upstream в Angie или cloudflared.

Варианты bind:

- **Loopback bind** (`127.0.0.1:8080` или `127.0.0.1:8090`): прокси или коннектор на том же хосте обращается к `127.0.0.1`; трафик не покидает хост. Это вариант по умолчанию для одного узла.
- **Node-address bind** (`<node-ip>:8090`): origin для cloudflared и upstream Angie используют один и тот же адрес узла, а не `127.0.0.1`. Если локальный коннектор подключается обратно через адрес узла, добавьте собственный `/32` узла в `KC2T_TRUSTED_PROXIES`.
- **Wildcard bind** (`0.0.0.0:8090`): firewall хоста принимает порт 8090 только от loopback и источников прокси или Keycloak. Никогда не открывайте этот порт в LAN или Интернет.

`KC2T_PUBLIC_URL` обязателен при старте. Это должен быть абсолютный HTTPS URL без query и fragment; завершающий слэш нормализуется. Отсутствующее или некорректное значение останавливает сервис с ошибкой, в которой указано `KC2T_PUBLIC_URL`. Значение никогда не выводится из запроса.

## SMTP-эндпоинт и два узла

SMTP не является HTTP-vhost. `KC2T_SMTP_ADDR` открывает обычный TCP-listener на каждой ноде; не проксируйте его через HTTP-vhosts Angie или Cloudflare Tunnel. В двухузловой установке привяжите внутренний адрес каждой ноды к порту 25 (`<node-a-ip>:25`, `<node-b-ip>:25`) и поставьте перед обеими нодами один внутренний TCP VIP/NLB или DNS-имя для оборудования, которое поддерживает только один адрес SMTP-сервера. VIP, health-check, DNS и firewall — зона ответственности инфраструктуры; у kc2t нет data plane, он только привязывается к адресу своей ноды. Если локальный MTA уже занимает `127.0.0.1:25` на ноде, привязывайте адрес ноды явно, а не `0.0.0.0:25`. Штатный systemd unit даёт процессу `CAP_NET_BIND_SERVICE`; собственный unit должен добавить `AmbientCapabilities=CAP_NET_BIND_SERVICE` и `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`. Опциональный SMTP AUTH согласуется внутри той же обычной TCP-сессии и не меняет эту маршрутизацию: общие учётные данные задаются на обеих нодах, а порт по-прежнему нельзя публиковать через HTTP-прокси или туннель. Не путайте этот listener с контрактом HTTP `KC2T_HTTP_ADDR`/Angie выше.

## Каким forwarding-заголовкам доверяет kc2t

`KC2T_TRUSTED_PROXIES` — список CIDR через запятую или пробелы. IP-адреса без маски отклоняются при старте. Биты хоста маскируются, а IPv4-mapped IPv6-префикс нормализуется до IPv4.

Для запроса от доверенного peer kc2t проверяет источники в таком порядке:

1. `CF-Connecting-IP`;
2. `X-Real-IP`;
3. первый корректный адрес в `X-Forwarded-For`.

Пустой или некорректный источник пропускается, и проверяется следующий. Если ни один не пригоден, kc2t оставляет transport peer. Для запроса от любого другого peer используется только `RemoteAddr`; его forwarding-заголовки не могут изменить IP в audit или bucket rate limit. Hostname, порты и IPv6-зоны не принимаются как адреса клиента. IPv4-mapped IPv6-значения преобразуются в IPv4.

`CF-Connecting-IP` принимается только от cloudflared или другого явно указанного прокси. Первый корректный элемент XFF безопасен только тогда, когда Angie заменяет входящий заголовок разрешённым `$remote_addr`, как в примере. Не заменяйте это назначение на `$proxy_add_x_forwarded_for`: добавление к заголовку, подставленному атакующим, не создаёт доверия.

Для совместимости `KC2T_TRUST_PROXY=true` без `KC2T_TRUSTED_PROXIES` сохраняет старое поведение и принимает только `CF-Connecting-IP`. Он не включает `X-Real-IP` или XFF. В новых установках задавайте явный список CIDR, а legacy-флаг оставляйте `false`.

Разрешённый адрес используется для IP-лимита запросов forgot, лимитера Mini App и строк audit. Поэтому два клиента за одним прокси получают отдельные bucket и отдельные адреса в audit.

## Требования к Angie

В примере перед проксированием настроено определение реального IP (real IP):

- `set_real_ip_from` перечисляет только фактические предыдущие hop'ы: локальный cloudflared, другой Angie или диапазоны адресов Cloudflare, используемые в установке, когда Cloudflare подключается к Angie напрямую. Не указывайте клиентов. Прокси с несколькими сетевыми интерфейсами требует указания каждого используемого адреса-источника.
- `real_ip_header CF-Connecting-IP` и `real_ip_recursive on` определяют адрес клиента по цепочке доверенных прокси.
- После определения real IP Angie перезаписывает все три клиентских заголовка разрешённым `$remote_addr`:

  ```angie
  proxy_set_header CF-Connecting-IP $remote_addr;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $remote_addr;
  ```

  Никогда не используйте `$proxy_add_x_forwarded_for` для `X-Forwarded-For`.

- `proxy_next_upstream` не включает `non_idempotent`. Не добавляйте его. Прокси не должен повторять `POST /forgot`, отправку reset или вызовы consume challenge на другом узле. При `proxy_next_upstream error timeout http_503` сбой на уровне соединения может перевести идемпотентный запрос на другой узел, а POST, который уже дошёл до узла, не повторяется.
- `/healthz`, `/readyz`, `/metrics` и `/admin/*` возвращают 404 на публичном virtual host. Локации с 404 идут перед catch-all.
- Маршруты сброса пароля (`/forgot`, `/forgot/wait`, `/reset/`) сохраняют `Cache-Control: no-store`; приложение устанавливает его, а пример также отключает промежуточное кэширование. Не кэшируйте публичные страницы и ответы reset.
- Приложение отправляет строгую Content Security Policy с `style-src 'self'`; не добавляйте `unsafe-inline` и не изменяйте её в прокси.
- `least_conn` распределяет запросы, поскольку запечатанные cookie кабинета и состояние в PostgreSQL работают на любом узле. Sticky-сессии не нужны, и их нельзя делать обязательными. `max_fails=1 fail_timeout=10s` временно исключает отказавший узел. В Community Angie нет активных проверок upstream, поэтому rolling-процедура выполняется явно: `kc2tctl drain` переводит `/readyz` на 503, прокси перестаёт отправлять новые запросы, текущие запросы завершаются, и только затем узел останавливается. `kc2tctl resume` отменяет drain. `/healthz` продолжает отвечать 200 во время drain, поэтому 503 от `/readyz` не означает сбой.

## Keycloak за прокси

У Keycloak свои настройки прокси, не связанные с `KC2T_TRUSTED_PROXIES`:

- `KC_PROXY_HEADERS=xforwarded`;
- `KC_PROXY_TRUSTED_ADDRESSES` ограничен адресами контролируемых прокси;
- `KC_HOSTNAME` явно задан как публичный URL Keycloak;
- публичный hostname Keycloak и hostname kc2t оба остаются HTTPS на edge; внутренний HTTP-hop к Keycloak проходит только по доверенной сети.

Forwarded-заголовки из любого другого источника можно подделать. Эта конфигурация Keycloak не защищает IP в audit kc2t и rate limit; за это отвечает `KC2T_TRUSTED_PROXIES`.

## Требования к cloudflared

- Используйте один ingress hostname. Первое правило отклоняет `/healthz`, `/readyz`, `/metrics` и `/admin` с `http_status:404`; правило для путей идёт перед catch-all. Следующее правило направляет все остальные пути на локальный `KC2T_HTTP_ADDR`; последнее правило возвращает `http_status:404`.
- Origin в точности совпадает с `KC2T_HTTP_ADDR` узла. Если kc2t привязан к адресу узла, origin — этот адрес узла, а не loopback. Если kc2t привязан к loopback, origin — `http://127.0.0.1:<port>`.
- Для локального коннектора, который подключается обратно через адрес узла, включите собственный `/32` узла в `KC2T_TRUSTED_PROXIES`. Для loopback bind включите loopback CIDR(ы). Для удалённого коннектора укажите его точный адрес или узкую подсеть коннектора, а не всю LAN.
- Удалённо управляемый туннель должен задавать `httpHostHeader` равным публичному hostname (`kc2t.example.com`), чтобы origin видел канонический host. Локальный туннель использует правила `ingress` из примера.
- TLS завершается на edge Cloudflare; обычный HTTP на origin допустим только по доверенному пути туннеля. `KC2T_PUBLIC_URL` остаётся HTTPS-origin.
- `CF-Connecting-IP` принимается только от доверенного peer. Не используйте legacy `KC2T_TRUST_PROXY=true` без списка CIDR в новой установке.

## SPI service_url и два узла Keycloak

Конфигурация выполнения Keycloak `kc2t-spi` хранит один `service_url`, и это значение общее для всех узлов Keycloak в realm. Поэтому в двухузловой схеме сервис должен быть доступен с каждого узла Keycloak без необъявленных правил NAT или DNAT.

Рабочая схема:

1. На обоих узлах kc2t задайте `KC2T_HTTP_ADDR=0.0.0.0:8090` и `KC2T_ADMIN_ADDR=127.0.0.1:8081`.
2. На обоих узлах задайте `KC2T_TRUSTED_PROXIES` равным фактическим CIDR-источникам Angie и cloudflared, а также loopback-записям для локальных hop'ов.
3. В firewall хоста разрешите TCP 8090 на адресе узла только для узлов Angie (и коннектора, если он использует адрес узла); разрешите его на loopback для локального Keycloak. Отбрасывайте все остальные источники.
4. В конфигурации выполнения Keycloak задайте `service_url=http://127.0.0.1:8090` на обоих узлах. Каждый узел Keycloak обращается к локальному kc2t через loopback; Angie обращается к обоим узлам kc2t по их адресам узлов.

Альтернатива — node-address bind с узким правилом firewall для обоих узлов Keycloak и `service_url`, который разрешается в один адрес, доступный с обоих узлов Keycloak (например, общий служебный адрес). Какой бы вариант ни выбран, запишите точные адреса и правила firewall в заметки по установке; не полагайтесь на недокументированное правило NAT.

В одноузловых установках оставляют `service_url=http://127.0.0.1:8080` и стандартный loopback listener.

## Границы HA

HTTP работает в режиме active/active. Оба узла используют один и тот же `secret.key` для запечатанных cookie и одну и ту же базу PostgreSQL для challenges, состояния reset, audit и leases. Только `telegram-poller`, доставка из очереди и retention имеют одного владельца lease с epoch. Потеря lease останавливает фоновую работу, но не переводит HTTP в пассивный режим.

В режиме active/active Keycloak использует Infinispan/JGroups и общую базу данных. Его SSO-сессия отделена от запечатанной сессии кабинета kc2t. Действующая SSO-cookie Keycloak может позволить пропустить повторный Telegram challenge; `prompt=login` принудительно требует новый. Схема задаёт `browserFlow=kc2t browser` на уровне realm; `prompt=login` по-прежнему принудительно запрашивает новый challenge, когда это необходимо.

У kc2t нет data plane. Data VIP, keepalived, NAT shim и WireGuard failover не входят в эту схему развёртывания. Внутренний TCP VIP/NLB, дающий оборудованию один SMTP-адрес, также предоставляется инфраструктурой и находится вне сервиса kc2t.

Ссылки:

- <https://www.keycloak.org/server/reverseproxy>
- <https://developers.cloudflare.com/fundamentals/reference/http-request-headers/>
- <https://angie.software/en/http/#proxy_set_header>
- <https://angie.software/en/http/#real_ip_recursive>
- <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_next_upstream>
