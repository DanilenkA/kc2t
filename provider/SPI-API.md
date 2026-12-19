# Контракт SPI ↔ API сервиса (в том виде, в каком его ожидает провайдер)

Русский | [English](SPI-API.en.md)

Провайдер обращается к Go-сервису kc2t по HTTP. Этот файл описывает сторону SPI контракта: приведённые ниже структуры — то, что JAR отправляет и что принимает. Эталонный файл OpenAPI — `api/openapi.yaml`, и Go-обработчики должны повторять этот документ; если поле меняется здесь, изменение сначала вносится в `api/openapi.yaml`, после чего обе стороны следуют ему.

URL сервиса берётся из конфигурации выполнения (`service_url`), поэтому пути ниже добавляются к нему. Токен сервиса читается из `service_token_file` и отправляется с каждым запросом:

```text
Authorization: Bearer <service token>
```

## POST /api/v1/challenges

Создаёт challenge входа. Тело запроса:

```json
{
  "kind": "login",
  "realm": "kc2t",
  "keycloak_user_id": "kc2t-user",
  "username": "alice",
  "email": "alice@example.com",
  "client_id": "account-console",
  "ip": "203.0.113.7",
  "user_agent": "Mozilla/5.0 ...",
  "locale": "ru"
}
```

`username` — имя пользователя Keycloak (sAMAccountName без доменной части), `keycloak_user_id` — UUID пользователя Keycloak (в примерах выше сокращён), `locale` — локаль, определённая для пользователя, или `message_locale` из конфигурации.

`200` с одним из следующих ответов:

```json
{"status": "pending", "challenge_id": "<uuid>", "challenge_token": "<opaque>", "expires_at": "2026-12-11T19:30:00Z"}
{"status": "no_telegram"}
{"status": "not_activated"}
{"status": "not_in_group"}
{"status": "user_not_found"}
{"status": "ambiguous_user"}
{"status": "delivery_failed"}
```

`pending` без `challenge_id` или `challenge_token` считается ошибкой. Любой другой HTTP-статус, некорректный JSON или неизвестный статус — ошибка: вход завершается отказом (fail closed) со страницей ошибки.

## GET /api/v1/challenges/{id}

Запрашивает текущее состояние. Помимо bearer-токена запрос содержит токен конкретного challenge:

```text
X-Kc2t-Challenge-Token: <challenge_token>
```

`200` с `{"status": "pending" | "approved" | "denied" | "expired" | "consumed"}`. Неизвестные значения и ответы с кодом, отличным от 200, считаются ошибками.

## POST /api/v1/challenges/{id}/consume

Принимает одобренный challenge ровно один раз, с тем же заголовком `X-Kc2t-Challenge-Token` и без тела запроса.

`200` с `{"status": "consumed"}` (пустое тело также принимается). Повторный consume должен вернуть конфликт (`409`): провайдер считает ошибкой любой ответ, кроме `200`, и не выполняет вход пользователя.

## POST /api/v1/recovery/verify

Проверяет код восстановления. Тело запроса:

```json
{
  "realm": "kc2t",
  "keycloak_user_id": "kc2t-user",
  "username": "alice",
  "email": "alice@example.com",
  "code": "ABCDE-FGHIJ",
  "client_id": "account-console",
  "ip": "203.0.113.7",
  "user_agent": "Mozilla/5.0 ...",
  "locale": "ru"
}
```

`200` с одним из следующих ответов:

```json
{"status": "ok"}
{"status": "invalid", "attempts_left": 4}
{"status": "used"}
{"status": "locked", "retry_after_seconds": 900}
{"status": "no_codes"}
```

`ok` завершает сценарий Keycloak без обращения к Telegram. `invalid` и `used` оставляют форму ввода кода на экране; `locked` показывает время блокировки и оставляет форму; `no_codes` завершает вход с подсказкой администратора. Ответ с кодом, отличным от 200, считается ошибкой, и вход завершается отказом (fail closed).

## Поведение при ошибках

- Таймаут подключения 2 с, таймаут запроса 3 с по умолчанию (оба настраиваются).
- Таймаут, ошибка соединения, ответ не из диапазона 2xx, некорректный JSON, неизвестный статус: провайдер записывает в журнал короткую строку с методом и путём и отображает `login-kc2t-error.ftl`. Токен сервиса и токен challenge никогда не попадают ни в сообщение журнала, ни на страницу.
- Провайдер никогда не вызывает `context.success()` без успешного `consume` или ответа `ok` при проверке кода восстановления.

## Примечания по Keycloak

- Action URL, который формирует Keycloak, содержит код сессии, меняющийся с каждым ответом. Страница опроса должна отправлять POST на action формы из последнего ответа; повторное использование старого URL заставляет Keycloak вернуть редирект вместо запуска аутентификатора. `kc2t-poll.js` делает это.
