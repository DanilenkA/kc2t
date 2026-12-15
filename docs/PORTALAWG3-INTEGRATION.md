# Интеграция kc2t с AD DS, Keycloak и portalAWG3

kc2t — самостоятельный продукт; это руководство описывает необязательную
интеграцию с portalAWG3 и не ограничивает kc2t одним порталом.

Руководство для администратора, который разворачивает связку, проверяет вход и
откатывает изменения без чтения исходников. Базовая модель входа, роли,
`acr.loa.map`, привязка Telegram и откат описаны в [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md). Этот
документ собирает порядок внедрения, границы компонентов, proxy/HA и чек-лист
приёмки и ссылается на [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md) вместо повтора тех же разделов.

Названия `kc2tTelegramId` и `acr=kc2t` относятся к этой связке. Значение
`acr=kc2t` — пример для маппера Keycloak, а не универсальный стандарт для
любого IdP.

## 1. Компоненты и владельцы данных

```text
Browser / Telegram Mini App
        |
        v
portalAWG3 --OIDC--> Keycloak --kc2t provider--> kc2t
   |                    |                         |
   |                    |                         +--> Telegram Bot API
   |                    +--> AD DS / LDAPS <-------+
   +--> PostgreSQL                                  |
                            kc2t --> PostgreSQL ---+
```

Схема показывает связи компонентов, а не последовательность прохождения всего
трафика. Потоки разделяются:

- OIDC browser flow: браузер → portalAWG3 `/auth/oidc/...` → Keycloak (realm
  `<realm>`) → шаг `kc2t-telegram` → kc2t. kc2t отправляет подтверждение через
  Telegram Bot API, провайдер опрашивает kc2t, после подтверждения Keycloak
  возвращает код, portalAWG3 проверяет ID token.
- LDAP/LDAPS: Keycloak федерацией читает AD DS; kc2t читает AD DS и сбрасывает
  пароль по LDAPS через сервисную учётку `svc-kc2t`. portalAWG3 в этой связке
  работает через OIDC и получает данные только из claims ID token; LDAP
  портала во входе не участвует.
- Telegram confirmation/reset: kc2t → Telegram Bot API → чат пользователя;
  approve или кнопка подтверждения → kc2t. Страницы `/forgot`, `/forgot/wait`,
  `/reset/{token}`, `/tma` и кабинет обслуживает kc2t.
- Запросы к БД: portalAWG3 → PostgreSQL (схема 32), kc2t → PostgreSQL (схема 5),
  Keycloak → своя БД. Компоненты не делят схему и не читают базу друг друга.

| Компонент | Владелец данных | Ответственность |
| --- | --- | --- |
| AD DS | учётные записи, группы, атрибут `kc2tTelegramId` | авторитетная привязка Telegram ID; атрибут пишет только администратор домена |
| Keycloak | федерация LDAP, browser flow, OIDC-токены | выдаёт токены, выполняет flow, передаёт claims, вычисляет `acr` из LoA сессии и `acr.loa.map` клиента; пароли не хранит |
| kc2t | подтверждения Telegram, reset-ссылки, recovery codes, кабинет | подтверждает второй фактор, сбрасывает пароль по LDAPS, ведёт audit, обслуживает `/forgot`, `/reset`, `/forgot/wait`, `/tma` и кабинет |
| portalAWG3 | профили, роли, сессии | проверяет OIDC-токен, принимает только доверенный `acr`, создаёт или находит профиль, назначает роли по группам, использует IdP как источник Telegram-привязки |

kc2t provider не выставляет `acr` сам. Провайдер завершает шаг
`kc2t-telegram` и сообщает Keycloak успешный вход; `acr` вычисляет
`AcrProtocolMapper` Keycloak из уровня аутентификации (LoA) сессии и атрибута
`acr.loa.map` клиента. portalAWG3 читает `acr` из проверенного ID token, а не из
query-параметров или userinfo.

## 2. Realm, flow и clients

Пример для realm `<realm>` и второго realm `<second-realm>`:
`KC2T_REALM=<realm>`, `KC2T_ALLOWED_REALMS=<realm>,<second-realm>`, issuer
portalAWG3 `https://kc.example.com/realms/<realm>`.

- `KC2T_ALLOWED_REALMS` — allowlist для reset/logout: публичные страницы
  `/forgot`, `kc2tctl reset-password --realm` и закрытие сессий. Это не список
  OIDC-issuer. Issuer портала остаётся
  `https://kc.example.com/realms/<realm>`.
- Подтверждённая и проверенная схема — realm-wide `browserFlow=kc2t browser` в
  каждом realm, где используется kc2t. Шаблон
  `deploy/keycloak/kc2t-realm.json.tmpl` задаёт `browserFlow: "kc2t browser"`;
  client-level `authenticationFlowBindingOverrides` не требуются и в проверенной
  схеме не используются. Все клиенты browser flow этого realm проходят flow
  kc2t; клиенту, которому нужен stock flow Keycloak, нужен отдельный realm.
- В flow `auth-cookie` и subflow `kc2t forms` находятся на одном уровне как
  `ALTERNATIVE`; внутри subflow `Username Password Form` и `kc2t-telegram` —
  `REQUIRED`. Живая SSO cookie пропускает Telegram; `prompt=login` требует
  свежую аутентификацию. `prompt=login` — параметр конкретного authorization
  request, а не настройка realm или client attribute; cabinet kc2t добавляет его
  к каждому запросу. OIDC-адаптер portalAWG3 (`AuthorizationURL` в
  `internal/adapters/oidc/oidc.go`) добавляет только PKCE S256 и nonce и не
  принуждает к `prompt=login` автоматически. Обещать fresh Telegram challenge на
  каждый вход в портал нельзя. Отключать `auth-cookie` глобально нельзя.

Клиент `portalawg3`:

| Параметр | Значение |
| --- | --- |
| тип | `confidential` |
| standard flow | включён |
| PKCE | `S256`, обязателен |
| Valid redirect URI | `https://vpn.example.com/auth/oidc/callback`, точное совпадение |
| `acr.loa.map` | `{"kc2t":1}` |

Не добавлять отдельные hostname для каждого ingress: портал и Keycloak
используют один внешний hostname портала и один hostname Keycloak.

Claims и мапперы:

| Claim | Источник и настройка | Назначение |
| --- | --- | --- |
| `preferred_username` | LDAP federation username = `sAMAccountName` без домена | логин профиля портала; `UpsertIdentity` связывает по `lower(login)` |
| `groups` | group mapper из AD для `cn=awg3porta_*`, `full.path=false` | роли портала: `awg3porta_admin`, `awg3porta_operators`, `awg3porta_users` |
| `kc2tTelegramId` | user attribute mapper из одноимённого AD attribute | привязка Telegram при `PORTAL_TELEGRAM_LINK_SOURCE=idp` |
| `acr` | `acr.loa.map={"kc2t":1}` и LoA сессии | доверенный второй фактор; `amr` не обязателен |

- `{"kc2t":1}`: свежий вход через kc2t даёт LoA 1 → `acr=kc2t`. Вход только по
  SSO-cookie даёт LoA 0 → `acr=0`; Telegram повторно не запрашивается, но
  portalAWG3 при `auto` и `PORTAL_OIDC_TRUSTED_ACR=kc2t` требует свой локальный
  MFA. Это не bypass второго фактора портала.
- `{"kc2t":0}` считает kc2t и свежий вход, и SSO. Значение `{"kc2t":1}` строже:
  `acr=0` отличает SSO от свежего подтверждения. Менять его на `{"kc2t":0}`
  можно только осознанным решением администратора.
- `amr` для интеграции не обязателен. Доказательство — доверенный `acr` из
  проверенного ID token: подпись, issuer, audience и nonce проверяет
  `internal/adapters/oidc/oidc.go`; значение из query-строки или userinfo не
  принимается.
- Роли портала идут только из `awg3porta_admin`, `awg3porta_operators`,
  `awg3porta_users`. Прочие группы каталога, включая группу администраторов
  каталога, ролей в портале не дают и порталом не читаются.
- Имя обязательной AD-группы доступа к kc2t задаёт `KC2T_AD_GROUP_DN`; это
  параметр развёртывания, а не фиксированное имя продукта.

## 3. Конфигурация portalAWG3

Пример без секретов:

```ini
PORTAL_AUTH_MODE=oidc
PORTAL_AUTH_MFA_MODE=auto
PORTAL_OIDC_ISSUER=https://kc.example.com/realms/<realm>
PORTAL_OIDC_CLIENT_ID=portalawg3
PORTAL_OIDC_CLIENT_SECRET_FILE=/etc/portalawg3/oidc-secret
PORTAL_OIDC_REDIRECT_URL=https://vpn.example.com/auth/oidc/callback
PORTAL_OIDC_GROUPS_CLAIM=groups
PORTAL_OIDC_ADMIN_GROUPS=awg3porta_admin
PORTAL_OIDC_OPERATOR_GROUPS=awg3porta_operators
PORTAL_OIDC_TRUSTED_ACR=kc2t
PORTAL_OIDC_TELEGRAM_CLAIM=kc2tTelegramId
PORTAL_LDAP_TELEGRAM_ATTRIBUTE=kc2tTelegramId
PORTAL_TELEGRAM_LINK_SOURCE=idp
```

- `PORTAL_OIDC_CLIENT_SECRET_FILE` — файл `0600` с секретом клиента. Секреты,
  DSN, LDAP bind и остальные пароли задаются по [INSTALL.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/INSTALL.md) и
  [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md); в примере только имена файлов.
- `PORTAL_AUTH_MFA_MODE=auto` требует OIDC-провайдера и хотя бы один непустой
  список доверия; здесь это `PORTAL_OIDC_TRUSTED_ACR=kc2t`. Пустой или чужой
  `acr` оставляет локальный фактор обязательным (fail closed).
- Проверка `validateTelegramLinkSource` в `internal/platform/config/auth.go`:
  при `PORTAL_TELEGRAM_LINK_SOURCE=idp` включённый OIDC требует непустой
  `PORTAL_OIDC_TELEGRAM_CLAIM`, а настроенный LDAP (`PORTAL_LDAP_URL`) требует
  непустой `PORTAL_LDAP_TELEGRAM_ATTRIBUTE`. При заданном `PORTAL_LDAP_URL`
  одного claim недостаточно: портал не стартует с ошибкой
  `PORTAL_TELEGRAM_LINK_SOURCE=idp requires PORTAL_LDAP_TELEGRAM_ATTRIBUTE with
  PORTAL_LDAP_URL`. Отдельной доработки кода portalAWG3 для связки не требуется:
  нужные параметры есть в 1.5.0, а при заданном `PORTAL_LDAP_URL` достаточно
  задать `PORTAL_LDAP_TELEGRAM_ATTRIBUTE=kc2tTelegramId`.
- `UpsertIdentity` в `internal/store/users.go`: в транзакции ищет
  `user_identities` по `provider` + `subject`; если привязки нет, ищет
  пользователя по `lower(login)` (`login` из `preferred_username`); если не
  нашёл, создаёт новый профиль. При `preferred_username=sAMAccountName`
  повторный вход не создаёт второй профиль. Автоматического слияния произвольных
  старых дублей нет: совпадения по email и слияния идентичностей
  администратором не предусмотрено. Дубли разбираются в AD или маппере до
  включения OIDC.
- Если `groups` не содержит `awg3porta_admin` или `awg3porta_operators`,
  действует роль `user`. Списки групп по `sub` — путь начальной настройки, а не
  замена группам AD.

## 4. Привязка Telegram и миграция

AD DS — источник привязки Telegram и её отзыва. `kc2tTelegramId` пишет только
администратор домена. Изменение или очистка `kc2tTelegramId` и исключение
пользователя из обязательной AD-группы доступа закрывают кабинет kc2t на
следующем запросе: `AuthorizeSession` повторно проверяет привязку, чат и
группу, при отказе пишет `cabinet.access_denied` и завершает сессию. В портале
привязка и роль обновляются из claims при каждом входе.

Переход `manual → idp`:

1. Снять дамп базы портала и сохранить `secret.key` по [UPGRADE.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/UPGRADE.md).
2. Заполнить `kc2tTelegramId` у всех, кому нужен Telegram, и убедиться, что
   claim доходит до ID token.
3. Включить `PORTAL_TELEGRAM_LINK_SOURCE=idp`, `PORTAL_OIDC_TELEGRAM_CLAIM` и
   атрибут LDAP, если задан `PORTAL_LDAP_URL`.
4. При старте портал удаляет строки `telegram_links`, которые IdP не
   подтверждал (`source<>'idp'` или `synced_at IS NULL`), с событием
   `telegram.link_cleared` и `reason=idp_mode_enabled`. Это ожидаемая миграция
   источника; при следующем входе привязка восстанавливается из AD.
5. Ручные пути в `idp` отвечают 409 `telegram.managed_by_idp`, включая
   админский эндпоинт и бот `/start <код>`.

Откат на `manual`, `on`, `ldap`/`mixed` описан в разделе «Откат»
[IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md). При первом старте в `idp` ручные привязки уже удалены;
обратное переключение не возвращает их автоматически. Строки `source=idp`
продолжают работать. Возврат `PORTAL_AUTH_MFA_MODE=on` включает локальный
фактор на всех входах.

Порядок внедрения:

1. Backup базы и ключей; проверить заполненность `kc2tTelegramId`.
2. AD DS: атрибут `kc2tTelegramId`, ролевые группы `awg3porta_*`, обязательная
   группа доступа к kc2t.
3. Keycloak: клиенты `portalawg3` и `kc2t-cabinet`, мапперы, `acr.loa.map`,
   realm-wide `browserFlow=kc2t browser` (подтверждённая схема, без
   client-level overrides) и `kc2t.forgot.url` в каждом realm.
4. kc2t: realm и allowlist, доверенные proxy, flow, тема; проверить `/readyz` и
   discovery.
5. portalAWG3: конфигурация из раздела 3; миграция портала отдельным шагом.
6. Контрольный вход тестовой учёткой: claims, `acr`, привязка, роль.
7. Переключить остальных пользователей после успешной контрольной проверки.

## 5. Reset, recovery и кабинет

- `/forgot` и `/reset/` обслуживает kc2t, не Keycloak. Ссылка «Забыли пароль?»
  на странице входа Keycloak ведёт на `<kc2t.forgot.url>?realm=<realm>` (тема
  kc2t); атрибут realm `kc2t.forgot.url` задаётся в каждом realm, без него
  ссылка скрыта.
- Reset учитывает `?realm=<realm>`; realm сохраняется в sealed reference,
  `password_resets`, rate limits, audit и закрытии сессий. `/forgot/wait?ref=...`
  показывает `pending`, `sent` или `expired` через `<meta refresh>` без
  JavaScript. Одноразовая reset-ссылка действует 15 минут; форма не раскрывает
  существование учётной записи: ответ одинаков для существующего и
  отсутствующего логина. Пять неверных отправок отменяют ссылку; истёкшая или
  использованная ссылка не открывает форму.
- Пароль AD меняется через LDAPS записью `unicodePwd` от `svc-kc2t`, у которого
  есть только делегирование reset/change password в `OU=kc2t`. Писать
  `pwdLastSet` и общий write учётка не может, поэтому ответ несёт
  `forced_change:false`: пользователь не обязан менять пароль при следующем
  входе и пользуется выданным, пока не сменит его в кабинете. `minPwdAge` в AD
  блокирует смену пароля, а не reset; ослаблять политику AD не нужно.
- После успешного reset kc2t закрывает Keycloak-сессии realm, к которому
  относится reset.
- Recovery codes: десять кодов по 10 base32-символов показываются один раз и
  проверяются один раз. Регенерация требует подтверждения Telegram, отзывает
  предыдущий набор и недоступна администратору за пользователя. Пять неверных
  кодов блокируют ввод на 15 минут; блокировка считается по строкам `audit` и
  снимается сама, команды unlock нет. Коды хранятся как HMAC-SHA256 с ключом
  `recovery-code.key` вне БД.
- Browser cabinet и Mini App используют разные сессии. Браузерный кабинет —
  OIDC redirect, sealed cookie на 8 часов (`HttpOnly; Secure; SameSite=Lax`),
  authorization request — sealed cookie 10 минут. Mini App открывается `/tma` и
  отправляет `initData` в `POST /auth/tma` (HMAC токеном бота, `auth_date` не
  старше 5 минут с допуском 60 секунд), получает ту же sealed-сессию на 2 часа.
  OIDC-редиректа внутри Telegram WebView нет. Каждый запрос кабинета повторно
  проверяет привязку `kc2tTelegramId`, чат и группу AD.
- Секреты, DSN, reset links, recovery codes и Telegram ID в примеры и логи не
  попадают.

## 6. Reverse proxy, Cloudflare Tunnel и доверенные proxy

Проверенные пути развёртывания — Angie reverse proxy и Cloudflare Tunnel
(cloudflared). Оба работают с одним публичным hostname, одинаковым
`KC2T_PUBLIC_URL` на нодах, realm-wide `browserFlow=kc2t browser` и атрибутом
`kc2t.forgot.url` в каждом realm.

| Путь | Как устроен | Статус |
| --- | --- | --- |
| Angie | `https://kc2t.example.com` → upstream оба узла `:8090` | подтверждён и проверен |
| Cloudflare Tunnel | публичный `https://kc2t.example.com` → cloudflared на ноде → origin ноды | подтверждён и проверен |
| direct origin | HTTP на адрес ноды `<node-ip>:8090` | диагностический origin-доступ |
| Cloudflare → Angie | публичный hostname → Angie → узлы; только если такая цепочка настроена | условный вариант |

Cloudflare → Angie — условный вариант. Не заявляйте его подтверждённым, если
цепочка не настроена.

Пример модели:

- public HTTP на каждой ноде: `<node-ip>:8090` (`192.0.2.11:8090`,
  `192.0.2.12:8090`);
- admin и metrics: `127.0.0.1:8081`, никогда не upstream Angie или
  cloudflared; публичные vhost и connector отвечают 404 на `/healthz`,
  `/readyz`, `/metrics`, `/admin`;
- Angie upstream: оба node IP (`192.0.2.11:8090`, `192.0.2.12:8090`), не
  loopback; `least_conn`, `max_fails=1 fail_timeout=10s`, sticky-сессии не
  нужны;
- Cloudflare origin: node IP с `httpHostHeader=kc2t.example.com`; connector на
  каждой ноде подключается к `KC2T_HTTP_ADDR` этой ноды;
- внутренний split-horizon DNS ведёт на Angie, внешний DNS — на Cloudflare;
- `KC2T_TRUSTED_PROXIES` содержит loopback (`127.0.0.1/32`, `::1/128`), адрес
  Angie, адрес источника tunnel-коннектора и `/32` самой ноды для локального
  connector. Список минимальный: доверять целой подсети без необходимости
  нельзя. Bare IP без маски отклоняется на старте; маска и IPv4-mapped IPv6
  нормализуются.

Client IP:

- только от trusted transport peer kc2t перебирает источники по порядку
  `CF-Connecting-IP` → `X-Real-IP` → первый валидный адрес в
  `X-Forwarded-For`. Пустое или невалидное значение передаёт ход следующему;
  если ничего нет, остаётся transport peer.
- от untrusted peer forwarding headers игнорируются, используется `RemoteAddr`:
  audit IP и bucket rate limit изменить заголовком нельзя.
- Angie после `real_ip_recursive on` с `set_real_ip_from` реальных предыдущих
  hop'ов перезаписывает входящие `CF-Connecting-IP`, `X-Real-IP`,
  `X-Forwarded-For` значением `$remote_addr`. `$proxy_add_x_forwarded_for` не
  заменяет входящие заголовки и сохраняет spoofed значения; в конфиге Angie его
  не использовать.
- `proxy_next_upstream` не включает `non_idempotent`: `POST /forgot`, `/reset`,
  `/consume` и другие non-idempotent POST не должны повторяться на следующем
  upstream.
- ответы reset и кабинета несут `Cache-Control: no-store`; внешний CSS требует
  `style-src 'self'` в CSP.
- `KC2T_TRUST_PROXY=true` без списка оставлен для совместимости и принимает
  только `CF-Connecting-IP`; новые установки задают явный CIDR list и держат
  legacy-флаг `false`.

## 7. HA и миграции БД

- HTTP и Mini App работают active/active на обеих нодах. Sealed cabinet cookies
  с общим `secret.key` обслуживаются любой нодой без sticky sessions; при
  каждом запросе повторно проверяются AD-привязка и группа.
- Telegram poller, delivery и retention выполняет один владелец PostgreSQL
  lease `telegram-poller`: renewal каждые 10 с, expiry 30 с без продления,
  retry 1 с. Epoch растёт при захвате, продление проверяет owner и epoch;
  прежний владелец после потери lease продолжить работу не может. Advisory lock
  может ускорить передачу роли, но не заменяет lease. Graceful stop освобождает
  роль сразу; crash takeover ограничен TTL lease, до 30 с. Второй poller с тем же
  токеном получил бы `getUpdates` conflict.
- Доступность сессий Keycloak зависит от его кластера Infinispan/JGroups и общей
  БД Keycloak; это не гарантия lease kc2t. SSO-сессия Keycloak и sealed-сессия
  кабинета kc2t не взаимозаменяемы.
- kc2t использует schema 5 (`00001`…`00005`), portalAWG3 — schema 32. Это
  разные миграции и разные release-границы; откат схемы портала не откатывает
  kc2t и наоборот.
- Миграции kc2t запускает один one-shot migrator;
  `KC2T_DB_MIGRATE_ON_START=false` на обеих нодах. Повторное применение не
  меняет схему; additive-миграции позволяют старому бинарю продолжать
  обслуживание.
- У kc2t есть собственный drain: `POST /admin/v1/drain` на private listener
  (`kc2tctl drain`) переводит `/readyz` в 503, а `/healthz` оставляет 200;
  `POST /admin/v1/resume` возвращает ноду в rotation. Drain не освобождает
  lease и не обрывает in-flight запросы; после него ноду останавливают штатно.
  У portalAWG3 собственный drain (`/readyz` 503 и передача фоновой роли); это
  другой продукт и другой `/readyz`.
- Не копировать в kc2t из portalAWG3 data VIP, keepalived, NAT shim,
  portal-agent и WireGuard failover: у kc2t нет data plane.
- Backup и rollback: бинарь, JAR, env, unit, а также client и flow configuration
  восстанавливаются из backup. БД откатывается только по отдельному решению
  администратора после анализа миграций; автоматический DB rollback не
  предусмотрен. `secret.key` и `recovery-code.key` хранятся с бэкапом БД и
  отдельно от носителя БД.

## 8. Ограничения и чек-лист приёмки

Ограничения:

- Руководство описывает нормативное поведение и порядок внедрения. Результаты
  приёмки конкретного контура и подпись релиза в документе не заявляются.
- `prompt=login` не добавляется OIDC-адаптером portalAWG3 автоматически: fresh
  Telegram challenge на каждый вход в портал не гарантируется. Живая SSO-cookie
  Keycloak пропускает Telegram, а при `{"kc2t":1}` портал требует локальный MFA
  из-за `acr=0`.
- Профиль портала связывается только по совпадению `preferred_username` с
  логином без учёта регистра; автоматического слияния старых дублей нет.
- Откат БД не автоматизирован; бинарь и flow восстанавливаются из backup, схема
  БД откатывается только отдельным решением администратора.

- [ ] Fresh login с `prompt=login`: пароль → Telegram approve → `acr=kc2t`;
      корректные `preferred_username`, `groups`, `kc2tTelegramId`.
- [ ] Повторный SSO без нового Telegram challenge; отдельно проверено, что при
      `{"kc2t":1}` портал требует локальный MFA из-за `acr=0`; `prompt=login`
      снова требует свежую аутентификацию.
- [ ] Reset в каждом realm: ссылка одноразовая, пароль AD изменён, logout
      выполнен в том же realm, форма не раскрывает наличие пользователя.
- [ ] Recovery: старый набор отозван после regeneration, новый код работает один
      раз, lockout срабатывает после пяти ошибок.
- [ ] Proxy/HA: Angie и Cloudflare Tunnel (cloudflared) обслуживают один
      публичный hostname; spoofed headers от untrusted peer игнорируются, POST
      не дублируется, rolling stop и передача lease не оставляют два poller,
      обе ноды обслуживают кабинет.
- [ ] Права и изоляция: admin, operator и user получают свои роли; realm-wide
      `browserFlow=kc2t browser` и `kc2t.forgot.url` заданы; повторный запуск
      конфигурации не даёт drift.

| Симптом | Первая проверка | Документ |
| --- | --- | --- |
| отсутствует Telegram link | `kc2tTelegramId` в AD и claim в ID token; события `telegram.link_cleared`, `telegram.link_invalid`, `telegram.link_conflict` в аудите | [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md), [TROUBLESHOOTING.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TROUBLESHOOTING.md) |
| неверный `acr` | `acr.loa.map` клиента `portalawg3`, свежий вход или SSO, `acr` в ID token | [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md), [TROUBLESHOOTING.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TROUBLESHOOTING.md) |
| чужая тема Keycloak ломает login | в теме нет `login-kc2t-wait.ftl`; fallback называет тему и `theme-merge.sh`; влить шаблоны kc2t или переключить realm на `kc2t`/`kc2t-v2` | документация kc2t: KEYCLOAK |
| 502/504 через Angie | upstream-адреса нод и порт, bind `KC2T_HTTP_ADDR`, firewall для Angie и источника коннектора, timeouts | документация kc2t: REVERSE-PROXY |
| портал не стартует из-за LDAP attribute | ошибка `PORTAL_TELEGRAM_LINK_SOURCE=idp requires ... LDAP_TELEGRAM_ATTRIBUTE`; задать атрибут или убрать `PORTAL_LDAP_URL` | [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md), [TROUBLESHOOTING.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TROUBLESHOOTING.md) |
| дубли профиля | `preferred_username` в ID token равен `sAMAccountName`; `UpsertIdentity` ищет по `lower(login)`; старые дубли не сливаются автоматически | [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md) |
| запрос пришёл с неверным client IP | `KC2T_TRUSTED_PROXIES` содержит точный CIDR источника; Angie перезаписывает заголовки `$remote_addr`; untrusted peer даёт `RemoteAddr` | документация kc2t: REVERSE-PROXY |

Связанные документы: [IDP.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/IDP.md), [INSTALL.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/INSTALL.md),
[SECURITY.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/SECURITY.md), [TELEGRAM.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TELEGRAM.md),
[TROUBLESHOOTING.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/TROUBLESHOOTING.md), [UPGRADE.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/UPGRADE.md),
[HA-TOPOLOGY.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/HA-TOPOLOGY.md), [HA-RUNBOOK.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/HA-RUNBOOK.md),
[HA-ACCEPTANCE.md](https://github.com/DanilenkA/awg3-portal/blob/main/docs/HA-ACCEPTANCE.md).
