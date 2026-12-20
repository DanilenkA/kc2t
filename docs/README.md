# Документация kc2t

Русский | [English](README.en.md)

kc2t — автономный сервис для Keycloak: второй фактор через Telegram, сброс
пароля и восстановление доступа. Он не привязан к одной панели управления:
любой realm Keycloak может использовать execution `kc2t-telegram` и кабинет
kc2t, а [интеграция с portalAWG3](PORTALAWG3-INTEGRATION.md) показывает один
вариант развёртывания с передачей OIDC claims, ролей и `acr=kc2t` между
продуктами.

Документация по умолчанию на русском; английские версии — файлы `*.en.md`.

## Скриншоты

Профиль кабинета, привязка Telegram и политика паролей:

![Профиль кабинета kc2t](screenshots/cabinet-profile.png)

Страница сброса пароля:

![Страница «Забыли пароль?» kc2t](screenshots/forgot.png)

## С чего начать

- [INSTALL](INSTALL.md) — подготовка AD DS, PostgreSQL, Keycloak, сервис kc2t,
  объекты realm, контракты listener и SMTP-шлюз.
- [REVERSE-PROXY](REVERSE-PROXY.md) — один публичный hostname с Angie,
  Cloudflared или прямым origin, доверенные прокси, заголовки и `service_url`
  SPI.
- [KEYCLOAK](KEYCLOAK.md) — JAR провайдера, темы, browser flow, работа с
  несколькими realm и обновления.
- [OPERATIONS](OPERATIONS.md) — топология HA, lease/epoch, drain, очередь SMTP,
  резервное копирование, ротация ключей и известные ограничения.
- [ADMIN](ADMIN.md) — `kc2tctl`, сброс пароля, аудит и коды восстановления.
- [SECURITY](SECURITY.md) — границы доверия, секреты, PII, отзыв и ограничения
  частоты.
- [TELEGRAM](TELEGRAM.md) — BotFather, Mini App, `initData` и ограничения Bot
  API.
- [ARCHITECTURE](ARCHITECTURE.md) — компоненты, потоки входа/сброса/кабинета,
  SMTP-шлюз, модель данных и поверхность API.
- [TROUBLESHOOTING](TROUBLESHOOTING.md) — типовые ошибки и проверки.
- [UPGRADE](UPGRADE.md) — версии схемы, порядок релиза и откат.
- [PORTALAWG3-INTEGRATION](PORTALAWG3-INTEGRATION.md) — опциональная интеграция
  OIDC с portalAWG3.
- [SPI-API](../provider/SPI-API.md) — HTTP-контракт провайдер–сервис.
- [CHANGELOG](../CHANGELOG.md) — история релизов.

## Ответственность при развёртывании

Поддерживаемая схема развёртывания — сервис kc2t на Linux с systemd, один узел
или HA на двух узлах. В публичном продукте нет официального Docker-образа и
развёртывания через Docker Compose. Поддерживаемая схема аутентификации —
realm-wide `browserFlow=kc2t browser`; поддерживаются Angie reverse proxy и
Cloudflare Tunnel (`cloudflared`) на одном публичном HTTPS-hostname.

Администратор предоставляет и эксплуатирует AD DS и LDAPS, PostgreSQL,
Keycloak, публичный hostname, завершение TLS, ingress, DNS, правила firewall,
резервные копии и Telegram-бота.
