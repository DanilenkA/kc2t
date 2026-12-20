# kc2t

Русский | [English](README.en.md)

**kc2t — автономный сервис для Keycloak: второй фактор через Telegram, сброс
пароля и восстановление доступа.** Он работает с AD DS по LDAPS и с любым
realm Keycloak и не зависит от portalAWG3 или другой панели управления.
Keycloak остаётся провайдером идентификации и хранит пароли, роли и браузерные
сессии.

Релиз: **v0.2.0**. Подписанный комплект, контрольные суммы, подпись и ключ
релиза — в [CHANGELOG.md](CHANGELOG.md) и среди релизных ассетов.

Публичный репозиторий: <https://github.com/DanilenkA/kc2t>.

Продукт также интегрируется с portalAWG3 1.5.0 как опциональный второй фактор
OIDC. Публичная документация портала:
<https://github.com/DanilenkA/awg3-portal>; руководство по развёртыванию и
интеграции — [docs/PORTALAWG3-INTEGRATION.md](docs/PORTALAWG3-INTEGRATION.md).

## Скриншоты

Веб-кабинет — профиль, привязка Telegram, коды восстановления и политика
паролей:

![Профиль кабинета kc2t](docs/screenshots/cabinet-profile.png)

Страница сброса пароля, которую обслуживает kc2t:

![Страница «Забыли пароль?» kc2t](docs/screenshots/forgot.png)

## Компоненты

| Компонент | Назначение |
| --- | --- |
| `kc2t-provider.jar` | Keycloak SPI: страница ожидания, опрос, форма кодов восстановления, темы входа `kc2t` и `kc2t-v2` |
| `kc2t` | сервис на Go: API, Telegram-бот, forgot/reset, кабинет, LDAPS, Keycloak Admin API, опциональный plain SMTP-шлюз уведомлений |
| PostgreSQL | challenge, чаты, ссылки сброса, коды восстановления, аудит, lease и очередь писем SMTP |
| AD DS 2025 | профиль, `kc2tTelegramId`, членство в группах, сброс и смена пароля |
| Keycloak 26.6.4–26.8.2 | realm, LDAP-федерация, OIDC-кабинет, выход из сессий |
| Reverse proxy | Angie reverse proxy или Cloudflare Tunnel (`cloudflared`) на одном публичном HTTPS-hostname |

Сервис не завершает TLS. Он слушает обычный HTTP за доверенным прокси или
туннелем; `KC2T_PUBLIC_URL` задаёт внешний HTTPS-origin для ссылок сброса и
кабинета.

Поддерживаемая схема развёртывания использует один публичный HTTPS hostname и
realm-wide параметр `browserFlow=kc2t browser` в каждом realm, где применяется
kc2t. Поддерживаются Angie reverse proxy и Cloudflare Tunnel (`cloudflared`);
оба варианта используют один hostname для Keycloak и kc2t, один
`KC2T_PUBLIC_URL` и один атрибут realm `kc2t.forgot.url`.

## Возможности kc2t

- **Подтверждение входа через Telegram.** После формы пароля Keycloak execution
  `kc2t-telegram` отправляет одно сообщение с кнопками «Подтвердить» и
  «Отмена». Challenge истекает через 120 секунд; повторное использование
  отклоняется.
- **Сброс пароля через Telegram и AD.** `/forgot?realm=<realm>` проходит
  `pending → sent → expired` в `/forgot/wait` и выдаёт одноразовую ссылку
  сброса на 15 минут. Пароль записывается в AD DS по LDAPS от `svc-kc2t` через
  делегированный `unicodePwd`; сервис сообщает `forced_change: false`.
- **Коды восстановления.** Десять одноразовых кодов генерируются в кабинете
  после подтверждения в Telegram, хранятся как HMAC-SHA256 вне базы данных и
  показываются один раз. Пять неверных кодов блокируют аккаунт на 15 минут.
- **Веб-кабинет и Telegram Mini App.** Веб-кабинет использует OIDC
  authorization code с PKCE S256 и sealed cookie. Mini App на `/tma`
  аутентифицирует Telegram `initData` и использует двухчасовую sealed-сессию.
  Каждый запрос кабинета заново проверяет привязку AD и группу.
- **Сервис с поддержкой HA.** Реплики HTTP и Mini App работают в режиме
  active/active; разделяемый lease PostgreSQL с epoch даёт одного владельца для
  long polling Telegram, доставки и retention. В kc2t нет data plane, VIP и
  failover WireGuard.
- **SMTP-шлюз для закрытого контура.** Опциональный `KC2T_SMTP_ADDR`
  включает plain TCP-приёмник на порту 25 без TLS, relay и ответного адреса.
  Получатель из `RCPT TO` должен совпадать с точным AD `userPrincipalName`;
  письмо ставится в очередь PostgreSQL и доставляется в Telegram под
  существующим lease `telegram-poller`. Опциональный `SMTP AUTH PLAIN`/`LOGIN`
  (`KC2T_SMTP_AUTH_USERNAME` и `KC2T_SMTP_AUTH_PASSWORD` или
  `KC2T_SMTP_AUTH_PASSWORD_FILE`) использует один общий логин и пароль;
  вложения и inline-части игнорируются.
- **Темы Keycloak и работа с несколькими realm.** В комплект входят обе темы
  входа `kc2t` и `kc2t-v2`, включая fallback-страницы для branding-темы без
  шаблонов kc2t. `/forgot` и `kc2tctl reset-password` принимают realm из
  `KC2T_ALLOWED_REALMS`.

## Модель развёртывания и ответственность

kc2t — сервис и провайдер Keycloak, а не полноценная платформа идентификации.
В публичном продукте **нет официального Docker-образа и развёртывания через
Docker Compose**. Поддерживаемая схема развёртывания — сервис ОС на Linux с
systemd: один узел или два узла для HA; описание — в
[docs/INSTALL.md](docs/INSTALL.md) и [deploy/README.md](deploy/README.md).

За инфраструктурными администраторами, как и для других модулей Keycloak и
компонентов identity provider, остаются:

- Active Directory DS, расширение схемы, сертификаты LDAPS, членство в группах
  и делегированные права сброса пароля для `svc-kc2t`;
- PostgreSQL, его хранилище, резервное копирование, доступность и политика TLS;
- установка Keycloak, его база данных, конфигурация кластера/Infinispan,
  настройки realm и клиентов;
- публичный hostname, DNS, сертификаты TLS, выбранный ingress (Angie reverse
  proxy или Cloudflare Tunnel), доверенные CIDR прокси и firewall хоста;
- для SMTP-шлюза инфраструктура предоставляет внутренний TCP VIP/NLB или
  DNS-эндпоинт и firewall; порт 25 не публикуется через Angie и Cloudflare
  Tunnel;
- Telegram-бот, привязка его домена, хранение токена и настройки BotFather;
- пользователи ОС, права на файлы секретов, systemd-юниты и резервные копии
  `secret.key` и `recovery-code.key`.

## Быстрый старт

1. Подготовьте AD DS: атрибут `kc2tTelegramId`, группу из
   `KC2T_AD_GROUP_DN`, делегированную учётную запись `svc-kc2t` и LDAPS.
2. Подготовьте PostgreSQL 18 и Keycloak 26.8.1 (поддерживаемые версии: 26.6.4,
   26.7.5, 26.8.1, 26.8.2).
3. Следуйте [docs/INSTALL.md](docs/INSTALL.md) и выберите развёртывание systemd
   на одном или двух узлах в [deploy/README.md](deploy/README.md).
4. Создайте бота в BotFather, привяжите домен Mini App, один раз нажмите Start
   и выполните [Проверку после установки](docs/INSTALL.md#проверка-после-установки).

JAR провайдера не зависит от домена установки. Страница входа читает публичный
URL восстановления пароля из атрибута realm `kc2t.forgot.url`, заданного как
`https://<public-host>/forgot` в каждом realm, использующем тему kc2t;
`KC2T_PUBLIC_URL` использует тот же внешний hostname. Без этого атрибута ссылка
«Забыли пароль?» скрыта. В релизный комплект входит универсальный JAR; при
смене домена обновляются `KC2T_PUBLIC_URL` и атрибут realm без пересборки JAR и
без запуска `kc.sh build`.

## Релизные ассеты

В релизе поставляются `kc2t-v0.2.0-bundle.tar.gz` (и стабильный alias
`kc2t-bundle.tar.gz`), `SHA256SUMS`, `SHA256SUMS.sig` и `release-key.asc`.
Проверьте подписанные контрольные суммы перед распаковкой:

```bash
gpg --import release-key.asc
gpg --verify SHA256SUMS.sig SHA256SUMS
sha256sum -c SHA256SUMS
```

Затем распакуйте архив и проверьте файлы внутри:

```bash
tar -xzf kc2t-v0.2.0-bundle.tar.gz
cd kc2t-v0.2.0
sha256sum -c SHA256SUMS
```

## Документация

| Документ | Содержание |
| --- | --- |
| [INSTALL](docs/INSTALL.md) | AD DS, PostgreSQL, Keycloak, сервис, realm и контракты listener |
| [REVERSE-PROXY](docs/REVERSE-PROXY.md) | Angie, Cloudflared, доверенные прокси и service URL SPI |
| [KEYCLOAK](docs/KEYCLOAK.md) | JAR, темы, browser flow, работа с несколькими realm, обновления |
| [OPERATIONS](docs/OPERATIONS.md) | HA, lease/epoch, drain, резервное копирование, ротация ключей и ограничения |
| [ADMIN](docs/ADMIN.md) | `kc2tctl`, сброс пароля, аудит, коды восстановления, drain |
| [SECURITY](docs/SECURITY.md) | границы доверия, секреты, PII, отзыв и ограничения частоты |
| [TELEGRAM](docs/TELEGRAM.md) | BotFather, Mini App, `initData`, ограничения |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | компоненты, потоки, модель данных и поверхность API |
| [TROUBLESHOOTING](docs/TROUBLESHOOTING.md) | известные ошибки и исправления |
| [UPGRADE](docs/UPGRADE.md) | версии схемы, порядок релиза и откат |
| [PORTALAWG3-INTEGRATION](docs/PORTALAWG3-INTEGRATION.md) | опциональная интеграция с portalAWG3, OIDC claims и роли |
| [SPI-API](provider/SPI-API.md) | HTTP-контракт провайдер–сервис |
| [CHANGELOG](CHANGELOG.md) | история релизов |

## Лицензия

kc2t распространяется под лицензией GNU Affero General Public License v3.0 или
более поздней. См. [LICENSE](LICENSE) и [NOTICE](NOTICE).
