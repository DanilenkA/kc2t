# TELEGRAM

[Русский](TELEGRAM.md) | English

## Create the bot

1. Open `@BotFather`, send `/newbot`, choose a name and a username that ends in
   `bot`. The username is `kc2t_bot_username`; the login page links to
   `https://t.me/<username>`.
2. Copy the token into `/etc/kc2t/telegram-bot-token` (0600 `kc2t:kc2t`). The
   token never goes into git, a chat or a ticket.
3. Send `/setdescription` and `/setabouttext` only if the service does not set
   them. On start the service writes the commands, the description, the short
   description and the menu button itself, and falls back silently when
   Telegram refuses.

## Domain and the Mini App

The Mini App runs at `<KC2T_PUBLIC_URL>/tma` over HTTPS. Telegram opens a
`web_app` button only when the URL host is bound to the bot:

1. `/setdomain` in BotFather, choose the bot, send the host of
   `KC2T_PUBLIC_URL` without the scheme, for example `kc2t.example.com`.
2. The service sets the menu button to `web_app` with that URL. Check from a
   client that the menu shows one button that opens the cabinet inside Telegram.
3. If Telegram rejects the menu button, the service keeps the commands
   (`/start`, `/help`) and the inline button falls back to a text message. The
   cabinet stays reachable in a browser.

The Mini App does not use the OIDC redirect: the web view cannot keep the
cross-domain cookie. `/tma` sends `initData` to `POST /auth/tma`; the service
validates the HMAC with the bot token and issues the sealed cabinet cookie.

## initData

Telegram signs the launch parameters with a key derived from the bot token:

- the signature covers every field except `hash`; `signature` is part of the
  signed payload and is not ignored;
- `auth_date` must be no older than 5 minutes;
- the server clock may differ by 60 seconds at most;
- `user.id` is matched against `kc2tTelegramId` in AD; `webapp_not_linked` means
  no account carries that ID;
- the chat must be activated (`/start` once); otherwise `webapp_not_activated`.

The session lives 2 hours. Every page request rechecks the binding, so a change
of `kc2tTelegramId` closes the cabinet on the next request.

The exchange endpoint accepts 10 attempts per minute per address and then answers
`429`. A valid `initData` carries a signature, so this limit stops hammering, not
guessing.

## Start is mandatory

The service can write to a chat only after the user pressed Start. A challenge
for a chat that never started fails with `not_activated`, and the login page says
so. The forgot flow behaves the same: no Start, no message.

A user who blocked the bot gets a delivery error. The login refuses and asks to
unblock the bot and press Start again. A blocked chat also reports
`not_activated` for a new challenge.

## Bot API limits

| Limit | Consequence |
| --- | --- |
| 4096 characters per message | long texts are truncated by the service |
| about 30 messages per second to different chats | the delivery queue is processed by one lease owner |
| about 1 message per second to one chat | a retry waits; the message is not dropped silently |
| `429` with `retry_after` | the service returns `429` to the provider, which shows the rate-limited page with the wait |
| one `getUpdates` consumer per token | two polling processes cause `Conflict: terminated by other getUpdates request` |

Long polling runs only on the replica that holds the `telegram-poller` lease.
Both replicas may run the service; only one talks to Telegram.

Delivery is attempted up to 3 times. A blocked chat stops the attempts. A
message that still fails is recorded with `challenge.delivery_failed`.

The request that creates a challenge and the delivery worker of the lease
holder can both reach the same queued row. Before calling Telegram, each sender
claims the delivery row in PostgreSQL with one conditional update, so one
challenge produces one message. A lost claim is not an error: the request
answers `pending` with the challenge token, and the wait page follows the
outcome by polling. A message whose challenge was replaced while it was in
flight stays in the chat with its buttons removed, and the replacement carries
the retry.

## Rate limits of kc2t

| Limit | Value |
| --- | --- |
| Resend for the same kind (login, reset, codes) | 60 seconds |
| Challenges per user, all kinds | 3 in 5 minutes |
| Forgot requests per username | 3 in 15 minutes |
| Forgot requests per IP | 10 in 15 minutes |

A refusal is `429` with `Retry-After`, and the provider renders
`kc2t-rate-limited` with the number of seconds. The limit is a soft refusal: it
does not increase the failed-login counter of the Keycloak account.

The resend interval is per kind, so a password reset right after a login is not
blocked. The 3-in-5-minutes cap counts every kind together.

## Check after setup

1. `getMe` returns the bot with the expected username.
2. `getChatMenuButton` returns `web_app` with `<KC2T_PUBLIC_URL>/tma`.
3. `/start` in the client stores the chat; the log shows `chat.activated`.
4. A login with a real account on the Keycloak page delivers one message with
   the confirmation buttons; the Approve button opens the confirmation page
   inside Telegram.
5. `/tma` opens the cabinet in the Mini App after Start.
