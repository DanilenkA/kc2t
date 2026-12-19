# ARCHITECTURE

Русский | [English](ARCHITECTURE.en.md)

## Назначение

kc2t добавляет Telegram как второй фактор к realm Keycloak и владеет сценариями
сброса пароля и восстановления вокруг него. Он не заменяет Keycloak: пароли,
роли, сессии и перенаправление браузера остаются в Keycloak. kc2t хранит
привязку Telegram, состояние подтверждения и ссылки сброса.

## Компоненты

| Компонент | Где работает | Ответственность |
| --- | --- | --- |
| `kc2t-provider.jar` | внутри Keycloak | аутентификатор `kc2t-telegram`, страница ожидания, опрос, форма кода восстановления, темы `kc2t` и `kc2t-v2` |
| `kc2t` | один процесс на узел | обычные HTTP-страницы, SPI API, Telegram-бот, LDAPS-клиент, клиент Keycloak Admin |
| PostgreSQL | общая база данных | challenges, чаты, ссылки сброса, коды восстановления, аудит, lease |
| AD DS 2025 | контроллеры домена | профиль пользователя, `kc2tTelegramId`, членство в группах, запись пароля |
| Keycloak | один или два узла | realm, федерация LDAP, OIDC-провайдер для кабинета, logout сессий |
| Обратный прокси | Angie reverse proxy или Cloudflare Tunnel (`cloudflared`) | публичный HTTPS-вход для Keycloak и kc2t; поддерживаются оба варианта |

Провайдер и сервис общаются по HTTP с общим bearer-токеном. Браузер никогда не
вызывает SPI API; он видит только страницы Keycloak и страницы kc2t. kc2t не
завершает TLS: он слушает plain HTTP за доверенным прокси или туннелем, а
`KC2T_PUBLIC_URL` фиксирует внешний HTTPS origin. Поддерживаемая схема
развёртывания задаёт `browserFlow=kc2t browser` на уровне realm и
`kc2t.forgot.url=https://<public-host>/forgot` в каждом realm; поддерживаемые
варианты входа — Angie reverse proxy и Cloudflare Tunnel на одном публичном
hostname.

## Границы доверия

| Граница | Что пересекает | Контроль |
| --- | --- | --- |
| Браузер → Keycloak | пароль, OIDC callback | TLS Keycloak на прокси, политики realm, `prompt=login` |
| Браузер → kc2t | форма восстановления, форма сброса, страницы кабинета, обмен Mini App | sealed cookies, CSRF-токен, TLS на прокси или в туннеле |
| Keycloak → kc2t | создание challenge, состояние, consume, проверка кода восстановления | один слушатель `KC2T_HTTP_ADDR`, bearer service token, контракт слушателя в [docs/REVERSE-PROXY.md](REVERSE-PROXY.md) |
| kc2t → Telegram | сообщения, кнопки, `getUpdates` | токен бота, единственный владелец polling |
| kc2t → AD | LDAPS bind, поиск, `unicodePwd` | `svc-kc2t`, ограниченное делегирование |
| kc2t → PostgreSQL | DSN, запросы | учётные данные базы данных, сетевая политика |
| Оператор → kc2t | `kc2tctl`, метрики, пробы | приватный слушатель `KC2T_ADMIN_ADDR` (`127.0.0.1:8081` по умолчанию), admin token |

## Контракт слушателей

`KC2T_HTTP_ADDR` — единственный публичный HTTP-слушатель и слушатель SPI. По
умолчанию он равен `127.0.0.1:8080`. `KC2T_ADMIN_ADDR` — отдельный приватный
слушатель, он остаётся на loopback; по умолчанию `127.0.0.1:8081`. И обратный
прокси, и Keycloak SPI обращаются к одному HTTP-слушателю по схеме, описанной в
[docs/REVERSE-PROXY.md](REVERSE-PROXY.md):

- один узел: привязка к loopback для локального прокси, Keycloak и SPI;
- два узла за Angie: `0.0.0.0:8090`, при этом firewall хоста разрешает только
  loopback и источник Angie, а `service_url=http://127.0.0.1:8090` задан в
  конфигурации execution realm на обоих узлах;
- привязка к адресу узла: firewall разрешает только прокси и loopback, а SPI
  `service_url` — адрес, доступный с обоих узлов Keycloak.

Скрытого NAT или DNAT в продукте нет.

## Вход через браузер

1. Пользователь открывает кабинет. Клиент отправляет authorization request с
   `response_type=code`, `state`, `nonce`, PKCE S256 и `prompt=login`.
2. kc2t сохраняет запрос в sealed cookie на 10 минут и перенаправляет в Keycloak.
3. `browserFlow` уровня realm равен `kc2t browser`; Keycloak выполняет этот
   flow: `auth-cookie` имеет тип `ALTERNATIVE`, subflow `kc2t forms` —
   `ALTERNATIVE`. Внутри `kc2t forms` форма Username Password Form и
   `kc2t-telegram` обе имеют тип `REQUIRED`.
4. `kc2t-telegram` вызывает `POST /api/v1/challenges` с логином пользователя и
   локалью. Сервис проверяет AD, настроенную группу (DN в `KC2T_AD_GROUP_DN`),
   Telegram ID и активированный чат, затем ставит в очередь одно сообщение с
   кнопками Approve и Cancel.
5. Страница ожидания перезагружается каждые 2 секунды и запрашивает
   `GET /api/v1/challenges/{id}` с токеном конкретного challenge. Challenge
   истекает через 120 секунд.
6. Нажатие кнопки одобряет или отклоняет challenge. Провайдер потребляет
   одобренный challenge ровно один раз через `POST /api/v1/challenges/{id}/consume`
   и вызывает `context.success()`.
7. Keycloak перенаправляет на `/auth/callback`. kc2t проверяет `state`,
   обменивает code с PKCE verifier, проверяет подпись и claims ID token и
   открывает сессию кабинета.

Повторный consume отвечает 409. Неизвестный статус, таймаут или ответ не 2xx
переводят вход в состояние отказа (fail closed).

## Вход через Mini App

Веб-представление Telegram не может сохранять кросс-доменную cookie Keycloak.
Поэтому Mini App пропускает OIDC-редирект:

1. `/tma` загружает страницу Mini App и отправляет Telegram `initData` на
   `POST /auth/tma` как same-origin запрос.
2. Сервис заново вычисляет HMAC из токена бота. `auth_date` должен быть не
   старше 5 минут; часы клиента могут идти вперёд на 60 секунд.
3. Сервис находит пользователя AD по `kc2tTelegramId`, проверяет группу и
   активированный чат и открывает ту же sealed-сессию кабинета на 2 часа.
4. Каждый последующий запрос страницы заново проверяет привязку Telegram, чат и
   группу. Изменённый атрибут, заблокированный бот или удалённая группа закрывают
   кабинет при следующем запросе.

Неудачный обмен отвечает `webapp_not_linked`, `webapp_not_activated`,
`access_denied` или `rate_limited`. Endpoint прекращает обработку после 10
попыток в минуту с одного адреса.

## Восстановление и сброс пароля

1. `POST /forgot` принимает логин или email и всегда отвечает одним и тем же
   текстом: если учётная запись существует и Telegram работает, сообщение
   отправлено.
2. Сервис применяет лимиты forgot, создаёт challenge сброса пароля и возвращает
   sealed-ссылку. Запрос, не создавший challenge, всё равно возвращает ссылку с
   пустым id.
3. `/forgot/wait?ref=...` перезагружается каждые 2 секунды через нативный
   `<meta refresh>` и показывает `pending`, `sent` или `expired` в течение
   2 минут. Страница не может отличить существующую учётную запись от
   отсутствующей.
4. Сообщение в Telegram одобряет сброс. Сервис создаёт одноразовую ссылку,
   действительную 15 минут, и отправляет её в тот же чат.
5. `/reset/{token}` показывает политику и форму. Успешная отправка записывает
   `unicodePwd` через `svc-kc2t`, помечает ссылку завершённой и выполняет logout
   сессий Keycloak.
6. Пять неудачных отправок аннулируют ссылку. Истёкшая или использованная ссылка
   показывает страницу состояния, а не форму.

`svc-kc2t` не может записывать `pwdLastSet`. Сброс не помечается как
принудительная смена; ответ содержит `forced_change: false`, и старый пароль
может ещё некоторое время работать.

## Коды восстановления

Вход, потерявший доступ к Telegram, может использовать код восстановления на
странице ожидания:

1. Провайдер отправляет введённый код на `POST /api/v1/recovery/verify`.
2. Сервис нормализует код, находит его в активном пакете и помечает
   использованным в одной транзакции.
3. Генерация нового пакета требует отдельного подтверждения в Telegram. Десять
   кодов по 10 символов base32 показываются один раз; предыдущий пакет
   отзывается.
4. Пять неверных кодов блокируют учётную запись на 15 минут. Счётчик строится по
   `audit`, поэтому перезапуск его не сбрасывает.

Коды хранятся как HMAC-SHA256 с `recovery-code.key`, который находится вне базы
данных.

## Сессия кабинета и отзыв

| Значение | Время жизни | Хранилище |
| --- | --- | --- |
| Authorization request (state, nonce, PKCE verifier) | 10 минут | sealed cookie `Path=/auth`, `SameSite=None; Secure` |
| Сессия кабинета | 8 часов | sealed cookie `HttpOnly; Secure; SameSite=Lax` |
| Сессия Mini App | 2 часа | тот же формат sealed-сессии |
| `id_token_hint` для logout | 12 часов | sealed cookie `Path=/auth` |

Сессия шифруется AES-256-GCM под `secret.key`. Сама по себе она не служит
bearer-токеном: каждая страница кабинета вызывает `AuthorizeSession`, который
заново проверяет директорию. Сессия webapp заново проверяет `kc2tTelegramId`,
чат и группу; сессия браузера заново проверяет логин и группу. Неудачная
проверка записывает `cabinet.access_denied` и завершает сессию.

## Модель данных

Версия схемы 5. Миграции аддитивные; старая версия бинарника продолжает
работать.

| Таблица | Ключевые поля | Назначение |
| --- | --- | --- |
| `challenges` | id, token hash, kind, realm, user key, Telegram id, nonce, status, expiry | один запрос подтверждения |
| `chats` | Telegram id, activation time, blocked time, timezone offset | чат бота, нажавший Start |
| `deliveries` | challenge id, attempts, next attempt, last error | очередь отправки в Telegram |
| `password_resets` | challenge id, token hash, status, attempts, expiry | одноразовые ссылки сброса |
| `recovery_batches`, `recovery_codes` | user key, batch, code HMAC, used time | коды восстановления |
| `audit` | ts, realm, user key, username, challenge id, action, details, ip | решения и проверки доступа |
| `leases` | name, owner, epoch, acquired, renewed, expires | фоновая роль |

Хранение: challenges 30 дней, аудит 365 дней, deliveries 7 дней. Ожидающий
challenge никогда не удаляется.

## HA и lease

HTTP работает в режиме active/active на обоих узлах. Фоновая роль эксклюзивна:

- `telegram-poller` — строка в `leases` с epoch;
- захват возможен, только если строка истекла или принадлежит тому же владельцу,
  и увеличивает epoch;
- владелец продлевает lease каждые 10 секунд; для потери роли нужно 30 секунд без
  продления;
- держатель выполняет long polling, повторные доставки и очистку по retention;
- корректная остановка освобождает роль сразу; сбой стоит до 30 секунд.

Два процесса polling с одним токеном бота вызовут
`Conflict: terminated by other getUpdates request`. Lease этого не допускает.
Обоим узлам нужен один `secret.key` для чтения sealed cookies и одна PostgreSQL
для состояния.

## API

Публичный контракт — `api/openapi.yaml`, версия `0.3.1`. В контракт входят эти
пути:

| Путь | Назначение |
| --- | --- |
| `GET /healthz` | liveness |
| `GET /readyz` | readiness, 503 при недоступной PostgreSQL |
| `POST /api/v1/challenges` | создать challenge входа |
| `GET /api/v1/challenges/{id}` | прочитать состояние |
| `POST /api/v1/challenges/{id}/consume` | потребить одобренный challenge один раз |
| `POST /api/v1/recovery/verify` | проверить код восстановления |

SPI-сторона тех же вызовов описана в `provider/SPI-API.md`. Сервис повторяет
этот документ; изменение поля сначала проходит через файл OpenAPI.

Эти пути внутренние и не входят в публичный OpenAPI:

| Путь | Назначение |
| --- | --- |
| `GET/POST /forgot`, `GET /forgot/wait` | flow восстановления |
| `GET/POST /reset/{token}` | одноразовый сброс |
| `GET /tma`, `POST /auth/tma` | вход Mini App и обмен |
| `/auth/login`, `/auth/callback`, `/auth/logout`, `/auth/signed-out` | OIDC кабинета |
| `/cabinet`, `/cabinet/password`, `/cabinet/recovery`, `/cabinet/history` | страницы кабинета |
| `/admin/v1/*` | приватный admin API |
| `/metrics` | Prometheus на приватном слушателе |

В контракте `ip` типизирован как IPv4. Запрос через dual-stack прокси может
нести IPv6; сервис хранит адрес как строку. Относитесь к полю как к отображаемым
данным, а не как к утверждению об IPv4.

## Поведение при сбоях

- API недоступен: провайдер показывает страницу недоступности сервиса.
- Challenge истёк или уже потреблён: страница ошибки.
- Доставка в Telegram не удалась: до 3 попыток, затем `delivery_failed`; вход
  завершается отказом (fail closed).
- AD недоступен: пользователь не может быть разрешён; провайдер отказывает.
- PostgreSQL недоступна: `/readyz` отвечает 503; процесс продолжает работать.
- Lease потерян: реплика прекращает фоновую работу; HTTP продолжает
  обслуживаться.
- Лимит частоты или проблема доставки — мягкий отказ: пользователь видит форму
  или страницу ожидания, а Keycloak не засчитывает неудачную попытку входа.

## Формы развёртывания

| Форма | Состав | Использование |
| --- | --- | --- |
| systemd, один узел | Keycloak, kc2t, PostgreSQL и один прокси на одном хосте | небольшая установка |
| systemd, два узла | два узла Keycloak и kc2t, общие PostgreSQL и `secret.key`, один публичный hostname | HA |

Публичный продукт не поставляет официальных Docker-образа или развёртывания
Docker Compose. Это сервис операционной системы плюс провайдер Keycloak;
администратор предоставляет AD DS, PostgreSQL, Keycloak, завершение TLS,
обратный прокси или туннель, DNS, firewall и резервные копии. Ручные шаги
systemd — в [deploy/README.md](../deploy/README.md) и
[docs/INSTALL.md](INSTALL.md).

Ограничения описаны в [docs/OPERATIONS.md](OPERATIONS.md#ограничения).
