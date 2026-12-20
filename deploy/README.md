# Развёртывание (deploy)

Русский | [English](README.en.md)

Две формы установки через systemd используют один и тот же бинарник, один и тот же JAR-файл провайдера и одни и те же переменные окружения:

- **systemd, один узел** — один хост с Keycloak, kc2t, PostgreSQL и обратным прокси или Cloudflare Tunnel.
- **systemd, два узла** — два хоста, на каждом из которых работают Keycloak и kc2t, внешний PostgreSQL и один публичный hostname перед обоими узлами.

Официального Docker-образа и развёртывания через Docker Compose нет. Поддерживаются два варианта ingress: обратный прокси Angie и Cloudflare Tunnel (`cloudflared`). Оба используют один публичный hostname и настройку уровня realm `browserFlow=kc2t browser`. AD DS, PostgreSQL, Keycloak, терминацию TLS, ingress, DNS и правила firewall эксплуатируют администраторы инфраструктуры.

`env.example` перечисляет все переменные окружения, которые читает сервис, со значениями по умолчанию и файловой альтернативой для каждого секрета. Полное руководство по установке находится в [docs/INSTALL.md](../docs/INSTALL.md), параметры прокси и слушателей — в [docs/REVERSE-PROXY.md](../docs/REVERSE-PROXY.md).

## SMTP-шлюз (опционально)

`deploy/env.example` содержит `KC2T_SMTP_ADDR`, `KC2T_SMTP_AUTH_USERNAME` и `KC2T_SMTP_AUTH_PASSWORD`/`KC2T_SMTP_AUTH_PASSWORD_FILE`. Оставьте `KC2T_SMTP_ADDR` пустым, чтобы слушатель SMTP не запускался. На одном узле задайте `KC2T_SMTP_ADDR=<node-ip>:25`. На двух узлах каждый узел слушает собственный внутренний адрес на порту 25 (`<node-a-ip>:25` и `<node-b-ip>:25`), а перед обеими нодами поставьте внутренний TCP VIP/NLB или DNS-имя для оборудования. Никогда не публикуйте порт 25 через Angie или Cloudflare Tunnel. Firewall закрытого контура пропускает TCP/25 только с хостов оборудования и мониторинга. Подробности — в [docs/INSTALL.md](../docs/INSTALL.md#smtp-шлюз-уведомлений) и [docs/REVERSE-PROXY.md](../docs/REVERSE-PROXY.md#smtp-эндпоинт-и-два-узла).

## Предварительные требования

| Компонент | Версия | Примечания |
| --- | --- | --- |
| Active Directory | Windows Server 2025, LDAPS на порту 636 | атрибут `kc2tTelegramId`, группа AD, делегированная учётная запись `svc-kc2t` |
| Keycloak | 26.6.4 – 26.8.2 | см. таблицу совместимости в [docs/INSTALL.md](../docs/INSTALL.md#поддерживаемые-версии-keycloak) |
| PostgreSQL | 18 | база данных `kc2t` (и отдельная база для Keycloak) |
| Telegram-бот | BotFather | токен, домен, привязанный к Mini App, кнопка меню |
| Обратный прокси | Angie или Cloudflare Tunnel | один публичный hostname для kc2t |

JAR-файл провайдера не зависит от домена установки: установите один и тот же `keycloak/kc2t-provider.jar` в любой Keycloak и задайте публичный URL восстановления пароля для каждого realm через атрибут realm `kc2t.forgot.url`. Укажите `https://<public-host>/forgot`, тот же внешний hostname, что и в `KC2T_PUBLIC_URL`. Для realm, созданного вручную, атрибут задаётся на вкладке Realm settings → Attributes или через Admin API (см. [docs/KEYCLOAK.md](../docs/KEYCLOAK.md#артефакт)). Без атрибута страница входа скрывает ссылку восстановления пароля.

## Релизный бандл

Релизный бандл уже содержит всё необходимое для установки: бинарники `kc2t` и `kc2tctl`, JAR-файл провайдера `keycloak/kc2t-provider.jar`, файлы развёртывания в каталоге `deploy/` и контрольные суммы `SHA256SUMS`. Распакуйте архив и проверьте контрольные суммы:

```bash
tar -xzf kc2t-<version>-bundle.tar.gz
cd kc2t-<version>
sha256sum -c SHA256SUMS
```

## Вариант A: systemd, один узел

1. Распакуйте релизный бандл. Создайте системного пользователя `kc2t` и установите бинарники и unit-файл:

   ```bash
   useradd --system --home-dir /var/lib/kc2t --shell /usr/sbin/nologin kc2t
   install -d -m 0755 /opt/kc2t
   install -m 0755 bin/kc2t bin/kc2tctl /opt/kc2t/
   install -d -m 0750 -o root -g kc2t /etc/kc2t
   install -d -m 0700 -o kc2t -g kc2t /var/lib/kc2t
   install -m 0644 deploy/kc2t.service /etc/systemd/system/kc2t.service
   ```

   Unit запускает сервис под пользователем `kc2t` и содержит `AmbientCapabilities=CAP_NET_BIND_SERVICE` и `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`, чтобы непривилегированный процесс мог слушать порт 25 для SMTP-шлюза. Если вы используете собственный unit или drop-in, добавьте эти строки в раздел `[Service]`.

2. Скопируйте JAR-файл провайдера в Keycloak и пересоберите дистрибутив:

   ```bash
   install -o keycloak -g keycloak -m 0644 \
     keycloak/kc2t-provider.jar /opt/keycloak/providers/kc2t-provider.jar
   sudo -u keycloak /opt/keycloak/bin/kc.sh build
   systemctl restart keycloak
   ```

3. Установите файл окружения и файлы секретов. За основу возьмите `deploy/env.example`, скопированный в `/etc/kc2t/kc2t.env` с правами 0600 и владельцем `root:kc2t`. Секреты хранятся в файлах с правами 0600 и владельцем `kc2t:kc2t`; токен провайдера находится в `/etc/keycloak/kc2t-provider-token` с правами 0640 и владельцем `keycloak:keycloak` и совпадает по значению с `/etc/kc2t/service-token`. Полный список и права приведены ниже.

4. Примените схему и запустите сервис. На новой базе данных установите `KC2T_DB_MIGRATE_ON_START=true` на первый запуск, дождитесь готовности `/readyz`, затем верните значение `false`:

   ```bash
   systemctl daemon-reload
   systemctl enable --now kc2t
   curl -fsS http://127.0.0.1:8081/healthz
   curl -fsS http://127.0.0.1:8081/readyz
   ```

5. Создайте realm, flow, клиентов и федерацию LDAP, как описано в [docs/INSTALL.md](../docs/INSTALL.md#5-realm). Задайте `browserFlow=kc2t browser` на уровне realm и атрибут realm `kc2t.forgot.url=https://<public-host>/forgot`, установите тему и проверьте страницу входа, `/forgot` и `/tma` через прокси или туннель.

6. Включите публичный маршрут. Если слушатель привязан к loopback, используйте значение по умолчанию `KC2T_HTTP_ADDR=127.0.0.1:8080` и направьте локальный прокси или cloudflared на `http://127.0.0.1:8080`. Укажите в `KC2T_PUBLIC_URL` HTTPS-origin; переменная обязательна, и её значение не должно вычисляться из заголовков запроса.

## Вариант B: systemd, два узла

На обоих узлах работают один и тот же дистрибутив Keycloak, один и тот же бинарник kc2t и один и тот же unit. HTTP работает в режиме active/active; только у фоновой lease `telegram-poller` в каждый момент времени один владелец.

1. Подготовьте общую базу данных PostgreSQL и общий `secret.key`. Один и тот же `secret.key` устанавливается на оба узла, чтобы запечатанные cookie работали на любом из них. Скопируйте также `recovery-code.key` или используйте одно общее значение.

2. На каждом узле выполните шаги варианта A для пользователя, каталогов, бинарников, unit-файла, JAR-файла провайдера и `kc.sh build`. После однократной миграции оставляйте `KC2T_DB_MIGRATE_ON_START=false` на обоих узлах. Выполните миграцию только на одном узле: установите флаг в `true` в `/etc/kc2t/kc2t.env` на узле A, перезапустите `kc2t`, проверьте журнал на наличие строки `database migrations applied`, верните флаг в `false` и перезапустите сервис. Узел B никогда не выполняет миграцию самостоятельно.

3. Требования к слушателям и firewall для двух узлов:

   - `KC2T_HTTP_ADDR=127.0.0.1:8080`, если у каждого узла есть собственный локальный коннектор cloudflared; origin коннектора — тот же loopback-адрес.
   - `KC2T_HTTP_ADDR=0.0.0.0:8090`, если общий Angie или удалённый коннектор обращается к адресу узла. Разрешите порт 8090 только с прокси-узлов и loopback в firewall хоста (`nftables`, `iptables` или security group облака); никогда не открывайте его в LAN или Интернет.
   - `KC2T_ADMIN_ADDR` остаётся на `127.0.0.1:8081` на каждом узле. Он никогда не используется как upstream прокси.

   Конфигурация выполнения SPI хранит один `service_url`, общий для обоих узлов Keycloak. Рабочая схема для двух узлов:

   - kc2t на каждом узле слушает `0.0.0.0:8090` с `KC2T_ADMIN_ADDR=127.0.0.1:8081`;
   - firewall хоста принимает порт 8090 на адресе узла только от Angie и loopback, а на loopback — для локального Keycloak;
   - конфигурация выполнения Keycloak использует `service_url=http://127.0.0.1:8090` на обоих узлах.

   Так каждый узел Keycloak получает локальный loopback-путь к своему kc2t, а Angie может обращаться к обоим узлам без необъявленного правила NAT или DNAT. Если выбрана другая схема, пропишите в firewall явные узкие CIDR-правила и используйте один `service_url`, который разрешается с обоих узлов Keycloak. См. [docs/REVERSE-PROXY.md](../docs/REVERSE-PROXY.md#spi-service_url-и-два-узла-keycloak).

4. Поставьте перед двумя узлами один публичный hostname через обратный прокси Angie или Cloudflare Tunnel (`cloudflared`); поддерживаются оба варианта ingress. Примеры конфигураций находятся в `deploy/angie/kc2t.conf.example` и `deploy/cloudflared/config.yml.example`. Укажите в `KC2T_TRUSTED_PROXIES` фактические CIDR-адреса источников прокси; адреса без маски отклоняются. Не включайте `KC2T_TRUST_PROXY` в новой установке.

5. Синхронизируйте realm на обоих узлах (сессии Keycloak хранятся в базе данных и Infinispan). Схема задаёт `browserFlow=kc2t browser` на уровне realm и не использует переопределения flow на уровне клиентов; задайте `kc2t.forgot.url=https://<public-host>/forgot` в каждом realm, как описано в [docs/INSTALL.md](../docs/INSTALL.md#5-realm).

## Файлы и права доступа (вариант systemd)

| Путь | Права | Владелец |
| --- | --- | --- |
| `/opt/kc2t/kc2t` | 0755 | `root:root` |
| `/opt/kc2t/kc2tctl` | 0755 | `root:root` |
| `/opt/kc2t/kc2t.prev` | 0755 | `root:root` — предыдущий бинарник |
| `/etc/kc2t/` | 0750 | `root:kc2t` |
| `/etc/kc2t/kc2t.env` | 0600 | `root:kc2t` |
| `/etc/kc2t/db.dsn` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/secret.key`, `recovery-code.key` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/admin-token`, `service-token` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/telegram-bot-token` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/oidc-client-secret`, `keycloak-client-secret` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/ad-bind-password` | 0600 | `kc2t:kc2t` |
| `/etc/kc2t/smtp-auth-password` | 0600 | `kc2t:kc2t` |
| `/etc/keycloak/kc2t-provider-token` | 0640 | `keycloak:keycloak` |
| `/opt/keycloak/providers/kc2t-provider.jar` | 0644 | `keycloak:keycloak` |
| `/var/lib/kc2t/` | 0700 | `kc2t:kc2t` |

Токен сервиса — одно значение в двух файлах: `/etc/kc2t/service-token` (сервис проверяет его) и `/etc/keycloak/kc2t-provider-token` (провайдер отправляет его). Keycloak работает под собственным пользователем и не должен иметь доступ на чтение к `/etc/kc2t`.
