# SPI ↔ service API contract (as the provider expects it)

[Русский](SPI-API.md) | English

The provider calls the kc2t Go service over HTTP. This file is the SPI side of
the contract: the shapes below are what the JAR sends and what it accepts. The
authoritative OpenAPI file is `api/openapi.yaml`, and the Go handlers must
mirror this document; if a field changes here, the change goes through
`api/openapi.yaml` first and both sides follow it.

The service URL comes from the execution config (`service_url`), so paths below
are appended to it. The service token is read from `service_token_file` and
sent on every request:

```text
Authorization: Bearer <service token>
```

## POST /api/v1/challenges

Creates a login challenge. Request body:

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

`username` is the Keycloak username (sAMAccountName without the domain part),
`keycloak_user_id` is the Keycloak user UUID (shortened in the examples above),
`locale` is the locale resolved for the user or `message_locale` from the
config.

`200` with one of:

```json
{"status": "pending", "challenge_id": "<uuid>", "challenge_token": "<opaque>", "expires_at": "2026-12-11T19:30:00Z"}
{"status": "no_telegram"}
{"status": "not_activated"}
{"status": "not_in_group"}
{"status": "user_not_found"}
{"status": "ambiguous_user"}
{"status": "delivery_failed"}
```

`pending` without `challenge_id` or `challenge_token` is an error. Any other
HTTP status, malformed JSON or an unknown status is an error: the login fails
closed with an error page.

## GET /api/v1/challenges/{id}

Asks for the current state. Besides the bearer token, the request carries the
per-challenge token:

```text
X-Kc2t-Challenge-Token: <challenge_token>
```

`200` with `{"status": "pending" | "approved" | "denied" | "expired" | "consumed"}`.
Unknown values and non-200 answers are errors.

## POST /api/v1/challenges/{id}/consume

Takes an approved challenge exactly once, with the same
`X-Kc2t-Challenge-Token` header and no request body.

`200` with `{"status": "consumed"}` (an empty body is also accepted). A second
consume must answer a conflict (`409`) — the provider treats anything but `200`
as an error and does not log the user in.

## POST /api/v1/recovery/verify

Checks a recovery code. Request body:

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

`200` with one of:

```json
{"status": "ok"}
{"status": "invalid", "attempts_left": 4}
{"status": "used"}
{"status": "locked", "retry_after_seconds": 900}
{"status": "no_codes"}
```

`ok` ends the Keycloak flow without a Telegram round. `invalid` and `used` keep
the code form on screen; `locked` shows the lock time and keeps the form;
`no_codes` ends the login with an administrator hint. A non-200 answer is an
error, and the login fails closed.

## Failure behaviour

- Connect timeout 2 s, request timeout 3 s by default (both configurable).
- Timeout, connection failure, non-2xx, malformed JSON, unknown status: the
  provider logs a short line naming the method and path and renders
  `login-kc2t-error.ftl`. The service token and the challenge token never appear
  in a message or on a page.
- The provider never calls `context.success()` without a successful `consume`
  or recovery `ok`.

## Keycloak notes

- The action URL Keycloak renders carries a session code that rotates with every
  response. The polling page must post to the action of the form in the latest
  answer; replaying an older URL makes Keycloak answer a redirect instead of
  running the authenticator. `kc2t-poll.js` does this.
