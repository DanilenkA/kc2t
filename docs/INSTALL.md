# INSTALL

Русский | [English](INSTALL.en.md)

Установка состоит из шести частей: Active Directory, PostgreSQL, дистрибутив Keycloak, сервис kc2t, realm и сторона Telegram. Файлы развёртывания находятся в [deploy/README.md](../deploy/README.md). Объекты AD и базы данных остаются на попечении администратора инфраструктуры.

## Версии

| Компонент | Версия | Примечания |
| --- | --- | --- |
| Active Directory | Windows Server 2025, LDAPS на порту 636 | атрибут `kc2tTelegramId`, группа AD, делегированная учётная запись `svc-kc2t` |
| PostgreSQL | 18 | база данных `kc2t` |
| Keycloak | 26.6.4 – 26.8.2 | 26.8.1 — основная версия |
| Релизный бандл | `kc2t`, `kc2tctl`, `kc2t-provider.jar` | поставляются готовыми; сборка из исходников в публичную поставку не входит |

## 1. Active Directory

### Атрибут схемы `kc2tTelegramId`

Атрибут хранит числовой Telegram user ID в классе `user`. Он имеет одно значение и не содержит секретов. Администратор может читать и изменять его; пользователь не может.

На Schema Master леса:

1. Зарегистрируйте оснастку схемы: `regsvr32 schmmgmt.dll`.
2. Откройте `mmc` и добавьте оснастку **Active Directory Schema**.
3. Attributes → **Create Attribute**:
   - Common Name: `kc2tTelegramId`
   - Unique X500 Object ID: новый OID из дуги организации
   - Syntax: **Unicode String**
   - Minimum: 1, Maximum: 64
   - Single-valued: yes
4. Classes → `user` → **Add** атрибут в класс как необязательный (optional).
5. Дождитесь репликации схемы на все DC, затем снова откройте консоль схемы и проверьте атрибут у `user`.

Проверка с присоединённого к домену хоста:

```powershell
Get-ADUser jdoe -Properties kc2tTelegramId |
  Select-Object sAMAccountName, kc2tTelegramId
```

Расширение схемы нельзя отменить. Если схема ещё не расширена, сначала проверьте на лабораторном лесу.

### Группа

Только участники этой группы проходят проверку провайдера и кабинета. DN задаётся параметром `KC2T_AD_GROUP_DN`; имя `kc2t_required` ниже — только пример. Используйте тот же DN в фильтре пользователей LDAP в Keycloak.

```powershell
New-ADGroup -Name kc2t_required -GroupScope Global `
  -Path "OU=Users,OU=kc2t,DC=example,DC=com"
Add-ADGroupMember -Identity kc2t_required -Members jdoe
```

Федерация LDAP в Keycloak фильтрует пользователей по этому членству (`customUserSearchFilter=(memberOf=<group-DN>)`), а сервис проверяет тот же `KC2T_AD_GROUP_DN` при каждом запросе к кабинету.

### Учётная запись службы `svc-kc2t`

```powershell
New-ADUser -Name svc-kc2t -SamAccountName svc-kc2t `
  -Path "OU=ServiceAccounts,OU=kc2t,DC=example,DC=com" `
  -AccountPassword (Read-Host -AsSecureString) `
  -PasswordNeverExpires $true -Enabled $true
```

Делегируйте ровно два расширенных права на OU пользователей и ничего больше:

```cmd
dsacls "OU=kc2t,DC=example,DC=com" /I:S /G "EXAMPLE\svc-kc2t:CA;Reset Password;user"
dsacls "OU=kc2t,DC=example,DC=com" /I:S /G "EXAMPLE\svc-kc2t:CA;Change Password;user"
```

Не делегируйте запись `kc2tTelegramId`. Изменение привязки — действие администратора домена. `svc-kc2t` не может записывать `pwdLastSet`; сервис не пытается это делать и сообщает `forced_change: false`.

## 2. PostgreSQL

```sql
CREATE USER kc2t WITH PASSWORD '<generated>';
CREATE DATABASE kc2t OWNER kc2t;
```

Keycloak нужны собственные база данных и пользователь, если он использует этот же сервер. Goose применяет `migrations/` до версии схемы 6. Оставляйте `max_connections=200`. По умолчанию Keycloak использует пул до 100 соединений на узел; задайте `db-pool-max-size` от 20 до 25 на узел Keycloak, если пул сервиса равен 10 и два узла Keycloak используют тот же сервер. Включите TLS на слушателе PostgreSQL, если база данных передаётся по недоверенной сети.

## 3. Дистрибутив Keycloak

Установите Keycloak 26.6.4 – 26.8.2 из официального архива. Сервису требуется:

- Admin REST API по HTTPS (или в изолированной локальной сети с явным `KC2T_KEYCLOAK_ALLOW_HTTP=true`; никогда не для публичного адреса);
- HTTPS на публичном hostname через обратный прокси или туннель;
- доступный для записи каталог `providers/` и `bin/kc.sh`.

Готовый `kc2t-provider.jar` поставляется в релизном бандле — один артефакт для всех установок. Возьмите `kc2t-provider.jar` из распакованного релизного бандла и установите его в `/opt/keycloak/providers/`.

JAR не зависит от домена установки. Страница входа читает публичный forgot URL из атрибута realm `kc2t.forgot.url`; установите его после создания realm (раздел 5) в `https://<public-host>/forgot` — тот же внешний hostname, что и у `KC2T_PUBLIC_URL`. Без атрибута ссылка забытого пароля скрыта: домена по умолчанию нет. При изменении публичного домена обновляются `KC2T_PUBLIC_URL` и атрибут realm; пересборка JAR и запуск `kc.sh build` не требуются.

Установите JAR и пересоберите дистрибутив:

```bash
install -o keycloak -g keycloak -m 0644 \
  kc2t-provider.jar /opt/keycloak/providers/kc2t-provider.jar
sudo -u keycloak /opt/keycloak/bin/kc.sh build
systemctl restart keycloak
curl -fsS http://127.0.0.1:8080/realms/master/.well-known/openid-configuration
```

Provider JAR содержит аутентификатор, обе темы входа (`kc2t` на классической родительской теме и `kc2t-v2` на `keycloak.v2`) и регистрацию темы. Тема выбирается для каждого realm в консоли администратора Keycloak; отдельная копия темы не нужна, если брендинговая тема не объединяется с ней, как описано в [docs/KEYCLOAK.md](KEYCLOAK.md#тема).

Keycloak за обратным прокси имеет собственные настройки, отдельные от kc2t: `KC_PROXY_HEADERS=xforwarded`, `KC_PROXY_TRUSTED_ADDRESSES`, ограниченный контролируемыми прокси, и явный `KC_HOSTNAME`. См. [docs/REVERSE-PROXY.md](REVERSE-PROXY.md#keycloak-за-прокси).

## 4. Сервис kc2t

Формы развёртывания описаны в [deploy/README.md](../deploy/README.md): systemd на одном узле и systemd на двух узлах. Официального Docker-образа или развёртывания через Docker Compose нет; администратор обеспечивает PostgreSQL, Keycloak, AD DS, завершение TLS, обратный прокси или туннель и межсетевые экраны. Порядок ручной установки через systemd:

1. Распакуйте релизный бандл.
2. Создайте пользователя и каталоги:

   ```bash
   useradd --system --home-dir /var/lib/kc2t --shell /usr/sbin/nologin kc2t
   install -d -m 0755 /opt/kc2t
   install -m 0755 bin/kc2t bin/kc2tctl /opt/kc2t/
   install -d -m 0750 -o root -g kc2t /etc/kc2t
   install -d -m 0700 -o kc2t -g kc2t /var/lib/kc2t
   install -m 0644 deploy/kc2t.service /etc/systemd/system/kc2t.service
   ```

   Unit `deploy/kc2t.service` поставляется с `AmbientCapabilities=CAP_NET_BIND_SERVICE` и `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`, чтобы непривилегированный пользователь `kc2t` мог слушать порт 25 для SMTP-шлюза. Если используется собственный unit, добавьте обе строки в его секцию `[Service]` либо выберите порт выше 1024 или переназначьте порт.

3. Установите `/etc/kc2t/kc2t.env` (0600 `root:kc2t`) из `deploy/env.example` и файлы секретов (0600 `kc2t:kc2t`):

   | Файл секрета | Содержимое |
   | --- | --- |
   | `db.dsn` | однострочный PostgreSQL DSN |
   | `secret.key` | base64 от 32 случайных байт; шифрует значения в базе данных и cookie |
   | `recovery-code.key` | base64 как минимум от 32 случайных байт |
   | `service-token` | общий bearer-токен SPI |
   | `admin-token` | токен `kc2tctl` и admin API |
   | `telegram-bot-token` | токен BotFather |
   | `oidc-client-secret` | секрет `kc2t-cabinet` |
   | `keycloak-client-secret` | секрет `kc2t-admin` |
   | `ad-bind-password` | пароль `svc-kc2t` |
   | `smtp-auth-password` | общий пароль SMTP AUTH; опционально, только при включённом AUTH |

   Токен провайдера — то же значение, что `service-token`, в отдельном файле: `/etc/keycloak/kc2t-provider-token`, режим 0640 `keycloak:keycloak`. Keycloak не может войти в `/etc/kc2t` (0750 `root:kc2t`).

4. Примените схему один раз. На новой базе задайте `KC2T_DB_MIGRATE_ON_START=true` в `/etc/kc2t/kc2t.env`, запустите `kc2t`, дождитесь `/readyz`, затем верните значение `false`. В двухузловой форме держите флаг `false` на обоих узлах и запустите разовую миграцию только на одном узле; второй узел стартует с новым бинарником и никогда не мигрирует самостоятельно.

   ```bash
   systemctl daemon-reload
   systemctl enable --now kc2t
   curl -fsS http://127.0.0.1:8081/healthz
   curl -fsS http://127.0.0.1:8081/readyz
   ```

5. Сделайте резервную копию `secret.key` и `recovery-code.key` вместе с базой данных. Без `secret.key` зашифрованные значения невозможно прочитать; без `recovery-code.key` нельзя сравнить HMAC сохранённых кодов.

### Контракты слушателей

Задавайте эти значения вместе на каждом узле. Полные примеры для прокси — в [docs/REVERSE-PROXY.md](REVERSE-PROXY.md).

- `KC2T_HTTP_ADDR` — один HTTP-слушатель, по умолчанию `127.0.0.1:8080`. Обслуживает и публичные страницы, и SPI API.
- `KC2T_ADMIN_ADDR` — приватный слушатель, по умолчанию `127.0.0.1:8081`. Остаётся на loopback и обслуживает `/healthz`, `/readyz`, `/metrics` и `/admin/v1/*`. Никогда не используется как upstream прокси.
- `KC2T_PUBLIC_URL` — обязателен при запуске. Должен быть абсолютным HTTPS URL без query и fragment; завершающий слеш нормализуется. Не выводится из `Host` или `X-Forwarded-Host`. При отсутствующем или недопустимом значении сервис отказывается запускаться.
- `KC2T_TRUSTED_PROXIES` — список CIDR через запятую или пробелы. Голые IP-адреса отклоняются; биты хоста маскируются, IPv4-mapped IPv6 префиксы нормализуются. Заголовки пересылки принимаются только от перечисленного пира.
- `KC2T_TRUST_PROXY=true` без списка CIDR — только устаревшая совместимость: принимает `CF-Connecting-IP` от любого пира. Не используйте для новой установки.

Схемы:

1. **Один узел, локальный прокси или туннель**: оставьте `KC2T_HTTP_ADDR=127.0.0.1:8080`. Прокси и Keycloak оба подключаются к loopback. Задайте `KC2T_TRUSTED_PROXIES=127.0.0.1/32,::1/128`, если прокси работает на том же хосте; cloudflared на loopback покрывается теми же записями.
2. **Один или два узла за Angie**: Angie обращается к каждому узлу по его собственному адресу. Используйте `KC2T_HTTP_ADDR=0.0.0.0:8090` (или собственный адрес узла) и хост-фаервол, принимающий порт 8090 только от Angie и loopback. Конфигурация исполнения Keycloak SPI использует `service_url=http://127.0.0.1:8090` на каждом узле, поэтому оба узла Keycloak находят локальный kc2t через loopback. Правило DNAT не требуется.
3. **Привязка к IP узла с удалённым коннектором**: задайте `KC2T_HTTP_ADDR=<node-ip>:8090` и направьте cloudflared на тот же адрес, а не на `127.0.0.1`. Ограничьте порт фаерволом до коннектора и Angie; добавьте `<node-ip>/32` в `KC2T_TRUSTED_PROXIES`, если локальный коннектор подключается обратно через адрес узла.
4. **Привязка `0.0.0.0`**: любая привязка к wildcard требует хост-фаервола, разрешающего только loopback, узлы прокси и источник коннектора. Никогда не открывайте `KC2T_HTTP_ADDR` напрямую в Интернет.

`KC2T_TRUSTED_PROXIES` должен содержать реальные исходные адреса каждого хопа прокси, включая адреса многодомного (multi-homed) прокси и собственный `/32` узла, когда локальный коннектор использует адрес узла. Если список пуст, каждый запрос использует адрес транспортного пира, и все клиенты делят одну корзину rate limit.

### SMTP-шлюз уведомлений

`KC2T_SMTP_ADDR` необязателен. Пустое или незаданное значение оставляет SMTP-слушатель выключенным, и сервис работает в точности как раньше. Если значение задано, оно должно быть TCP-адресом `host:port` с числовым портом; недопустимое значение останавливает запуск с ошибкой, называющей `KC2T_SMTP_ADDR`.

Слушатель привязан к одному адресу на каждом узле, обычно к внутреннему адресу узла на порту 25. Привязывайте адрес узла явно, а не `0.0.0.0:25`, если на хосте уже работает локальный MTA на `127.0.0.1:25`: привязка к wildcard в этом случае конфликтует с этим loopback-слушателем. Пример для одного узла:

```ini
KC2T_SMTP_ADDR=<node-ip>:25
```

Пример для двух узлов — каждый узел привязывается к собственному адресу:

```ini
# node A
KC2T_SMTP_ADDR=<node-a-ip>:25
# node B
KC2T_SMTP_ADDR=<node-b-ip>:25
```

Оба узла работают в режиме active/active: каждый принимает SMTP и записывает сообщение в общую очередь PostgreSQL; воркер доставки в Telegram работает только у держателя lease. Оборудование, которое может хранить только один адрес SMTP-сервера, должно использовать одну стабильную внутреннюю точку входа перед обоими узлами, например внутренний TCP VIP/NLB или DNS-имя с двумя A-записями:

```text
smtp.<domain>:25 → internal TCP VIP/NLB → <node-a-ip>:25, <node-b-ip>:25
```

TCP VIP/NLB, его проверка работоспособности и внутренний DNS относятся к инфраструктуре, а не к возможностям kc2t. DNS A-записи с round-robin без TCP VIP с проверкой работоспособности — только запасной вариант: старое оборудование может кэшировать один адрес и терять доставку, когда этот узел недоступен. SMTP-эндпоинт отделён от HTTP обратного прокси: никогда не публикуйте порт 25 через HTTP vhost Angie или Cloudflare Tunnel. Контроль доступа обеспечивает закрытый контур: привяжите внутренний адрес узла, разрешите TCP-порт 25 только оборудованию и хостам мониторинга в хост-фаерволе и на внутреннем TCP-балансировщике и никогда не открывайте порт в недоверенную сеть.

Слушатель использует простой TCP без TLS, STARTTLS и сертификатов. Он принимает почту только для точного AD `userPrincipalName` получателя с валидным `kc2tTelegramId` и активированным, незаблокированным чатом; релей, исходящий SMTP и обратный путь отсутствуют.

Опциональный SMTP AUTH настраивается `KC2T_SMTP_AUTH_USERNAME` (общий логин, не секрет) и `KC2T_SMTP_AUTH_PASSWORD` или `KC2T_SMTP_AUTH_PASSWORD_FILE` (общий пароль, никогда не оба источника сразу). Если оба пусты, AUTH выключен и слушатель ведёт себя как раньше. Если задан только один из двух, файл пароля нечитаем или пуст либо указаны два источника пароля, запуск останавливается с ошибкой, называющей переменную, но не пароль. При включённом AUTH `EHLO` объявляет `AUTH PLAIN LOGIN`, сервер разрешает plain AUTH на порту 25 без TLS по решению о закрытом контуре, а `MAIL FROM` требует успешной аутентификации: без неё `530 5.7.0 Authentication required`, при неверных учётных данных `535 5.7.8 Authentication failed`. Логин и пароль сравниваются за постоянное время, пароль никогда не попадает в журналы, ошибки, детали аудита и ответы SMTP. Есть одна общая системная учётная запись для всего оборудования, без базы пользователей. Задайте одинаковые логин и пароль на обоих узлах. Настройте оборудование на внутренний эндпоинт `<smtp-host>:25` (например DNS-имя VIP/NLB), общий логин и общий пароль.

Слушателю нужны раздел AD и токен Telegram-бота; если чего-то из этого нет, сервис отказывается запускаться. Ограничения протокола — константы, а не фильтры отправителя или содержимого: размер сообщения 1 MiB, 10 получателей на сообщение, 16 одновременных сессий, таймаут чтения 5 минут и таймаут записи 30 секунд. Сервер не объявляет STARTTLS, SMTPUTF8, BINARYMIME и DSN. При выключенном AUTH он не объявляет AUTH, и клиент, использующий только `HELO`, `MAIL FROM`, `RCPT TO`, `DATA`, `RSET`, `NOOP` или `QUIT`, работает без расширений ESMTP; при включённом AUTH он должен аутентифицироваться до `MAIL FROM`.

## 5. Realm

Realm можно создать в консоли или из эталонного шаблона `deploy/keycloak/kc2t-realm.json.tmpl`. Поддерживаемая схема задаёт `browserFlow=kc2t browser` на уровне realm в каждом realm, который использует kc2t; шаблон это делает. Переопределения flow на уровне клиента не требуются. Тогда все клиенты browser flow в этом realm используют flow kc2t.

| Объект | Настройка |
| --- | --- |
| Realm | `kc2t`, SSL required `external`, защита от перебора включена, access token 600 с |
| Локализация | включена, `ru` и `en`, по умолчанию `ru` |
| Тема | `kc2t` или `kc2t-v2` (для каждого realm) |
| Атрибут realm | `kc2t.forgot.url` = `https://<public-host>/forgot`, тот же внешний hostname, что и `KC2T_PUBLIC_URL`; задайте в каждом realm. Без атрибута страница входа скрывает ссылку забытого пароля. |
| Flow `kc2t browser` | верхний уровень: `auth-cookie` `ALTERNATIVE`, подпроцесс (subflow) `kc2t forms` `ALTERNATIVE` |
| Subflow `kc2t forms` | `Username Password Form` `REQUIRED` и `kc2t-telegram` `REQUIRED` с конфигурацией `kc2t-spi` |
| Клиент `kc2t-cabinet` | confidential, standard flow, PKCE S256, redirect `<public-host>/auth/callback`, logout redirect `<public-host>/*` |
| Клиенты `kc2t-admin` | confidential, service account с `view-users`, `query-users`, `manage-users`, присутствует в каждом realm из `KC2T_ALLOWED_REALMS` |
| Федерация LDAP | read-only, `ldaps://<dc-host>:636`, фильтр `(memberOf=<KC2T_AD_GROUP_DN>)`, пользователи под base DN |

Задайте `kc2t.forgot.url` в каждом realm, который использует тему kc2t: в Keycloak Admin Console в Realm settings → Attributes, либо через Admin API, обновив `attributes["kc2t.forgot.url"]` в представлении realm (точный запрос — в [docs/KEYCLOAK.md](KEYCLOAK.md#артефакт)). Используйте `https://<public-host>/forgot` с тем же внешним hostname, что и `KC2T_PUBLIC_URL`. Если атрибут отсутствует или пуст, страница входа скрывает ссылку забытого пароля; у JAR нет домена по умолчанию. Изменение вступает в силу при следующем рендеринге страницы без пересборки JAR, запуска `kc.sh build` или перезапуска Keycloak.

Верхнеуровневые `auth-cookie` и `kc2t forms` — `ALTERNATIVE`, поэтому действующая SSO cookie может пропустить шаги пароля и Telegram. Внутри `kc2t forms` форма пароля и `kc2t-telegram` — `REQUIRED`: оба выполняются, когда выбран этот subflow. Не делайте `kc2t forms` `REQUIRED` рядом с `auth-cookie`: это отключает SSO и принудительно выполняет шаги пароля и Telegram при каждой авторизации.

Установите `browserFlow` в `kc2t browser` на уровне realm (Realm settings → Authentication → Browser flow). Эталонный шаблон задаёт это в представлении realm. Переопределения на уровне клиента не нужны; клиент, которому нужно сохранить штатный flow Keycloak, должен находиться в отдельном realm. Кабинет отправляет `prompt=login` при каждом запросе авторизации, поэтому действующая SSO cookie не может пропустить шаг Telegram для `kc2t-cabinet`.

Работа с несколькими realm:

- `KC2T_REALM` — realm по умолчанию; `KC2T_ALLOWED_REALMS` перечисляет дополнительные realm, которые принимают публичные страницы сброса пароля и `kc2tctl`. Realm по умолчанию разрешён всегда.
- Ссылка забытого пароля передаёт realm (`/forgot?realm=<realm>`), а `kc2tctl reset-password --realm <realm>` нацелен на один разрешённый realm. Каждый realm, использующий тему kc2t, задаёт собственный атрибут `kc2t.forgot.url`. Выход после сброса идёт в realm, который владеет сбросом, поэтому каждому разрешённому realm нужен собственный клиент service account `kc2t-admin` с `view-users`, `query-users` и `manage-users`.
- `kc2t-cabinet` и его redirect URI существуют только в том realm, чей кабинет используется.
- `KC2T_AD_GROUP_DN` — DN группы AD, которую проверяет сервис; не полагайтесь на имя фильтра LDAP в Keycloak или захардкоженную группу. Фильтр LDAP в Keycloak должен использовать тот же DN.

Конфигурация `kc2t-spi`:

| Ключ | Значение |
| --- | --- |
| `service_url` | `http://127.0.0.1:8080` для привязки к loopback; `http://127.0.0.1:8090` для двухузловой схемы с `KC2T_HTTP_ADDR=0.0.0.0:8090` |
| `service_token_file` | `/etc/keycloak/kc2t-provider-token` |
| `challenge_ttl_seconds` | `120` |
| `poll_interval_ms` | `2000` |
| `message_locale` | `ru` |
| `connect_timeout_ms` / `read_timeout_ms` | `2000` / `3000` |
| `bot_url` | `https://t.me/<bot>` |

## 6. Telegram и публичный маршрут

Следуйте [docs/TELEGRAM.md](TELEGRAM.md): создайте бота, запишите токен, привяжите домен Mini App в BotFather, нажмите Start один раз. Направьте `<KC2T_PUBLIC_URL>` на сервис, а hostname Keycloak — на Keycloak. Поддерживаются Angie reverse proxy и Cloudflare Tunnel (`cloudflared`) на одном публичном hostname; не создавайте отдельный ingress hostname.

## Поддерживаемые версии Keycloak

| Keycloak | Статус | Примечание |
| --- | --- | --- |
| 26.6.4 | поддерживается | нужен `theme-resources.ftl` (линейка 26.6.x) |
| 26.7.5 | поддерживается | |
| 26.8.1 | поддерживается, основная | основная версия |
| 26.8.2 | поддерживается | |

`/tma` рендерит сервис, а не Keycloak: его HTML не зависит от версии Keycloak.

Линейке 26.6.x нужен файл `theme/kc2t/login/theme-resources.ftl`, который более поздние версии поставляют в базовой теме. Без него страница входа отвечает 500 с `TemplateNotFoundException`. Копия входит в тему и не используется на 26.7 и более поздних версиях.

## Проверка после установки

1. `systemctl is-active kc2t` и `/readyz` отвечает 200.
2. `kc2tctl lease telegram-poller` называет один узел.
3. Страница входа показывает выбранную тему `kc2t` и, если атрибут realm `kc2t.forgot.url` задан, ссылку забытого пароля с realm; realm без атрибута скрывает ссылку, а не показывает чужой домен.
4. Вход с рабочей учётной записью доставляет одно сообщение в Telegram и завершается.
5. `/forgot` отправляет сообщение и проходит `pending → sent`; ссылка сбрасывает пароль.
6. Код восстановления завершает вход и расходуется.
7. `/tma` открывает кабинет в Mini App после Start.
8. В распакованном бандле проходит `sha256sum -c SHA256SUMS`.
9. SMTP-шлюз опционален: если `KC2T_SMTP_ADDR` задан, отправьте письмо старым SMTP-клиентом на порт 25 активированному UPN; ожидайте ответ `250`, одно plain-текстовое сообщение в Telegram и строку `sent` в `email_messages`. Неизвестный UPN должен получить `550`. При включённом AUTH проверьте `530` на `MAIL FROM` без логина, `535` на `AUTH` с неверным паролем и что общие логин и пароль работают на обеих нодах. Для двух узлов отправьте письма напрямую на каждый узел и через TCP VIP/DNS, затем остановите узел, принявший соединение, и убедитесь, что доставка идёт через оставшийся.
