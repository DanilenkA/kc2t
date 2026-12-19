# ADMIN

Русский | [English](ADMIN.en.md)

Операционные задачи администратора kc2t. Каждая команда выполняется от `root` на узле, если не указано иное.

## CLI администратора

`kc2tctl` обращается к приватному admin API на `127.0.0.1:8081`. Он не открывает базу данных напрямую. Токен берётся из `/etc/kc2t/admin-token` (0600). CLI отклоняет файл с более широкими правами, допускает обычный HTTP только на loopback и требует HTTPS для любого другого адреса.

```text
kc2tctl [--addr URL] [--token-file PATH] [--json] COMMAND

reset-password <username>        set a temporary password and deliver it in Telegram
                                 (--realm NAME, default is the configured realm)
test-message <telegram-id>       prove that the bot can reach one chat
challenges list [filter]         recent challenges (--user, --since, --limit)
audit list [filter]              recent audit rows (--user, --since, --limit)
lease <name>                     current holder of a background role
version                          print the build version
```

Значения по умолчанию: `--addr` берётся из `$KC2T_ADMIN_URL` или равен `http://127.0.0.1:8081`; `--token-file` берётся из `$KC2T_ADMIN_TOKEN_FILE` или равен `/etc/kc2t/admin-token`.

### reset-password

```bash
/opt/kc2t/kc2tctl reset-password jdoe
/opt/kc2t/kc2tctl reset-password jdoe --realm ops
```

Без `--realm` сброс выполняется для `KC2T_REALM`. Указанный realm должен входить в `KC2T_ALLOWED_REALMS` (realm по умолчанию разрешён всегда); в остальных случаях запрос отклоняется с `unknown_realm`, и ничего не меняется.

Порядок действий:

1. Найти пользователя в AD и прочитать `kc2tTelegramId`.
2. Проверить, что чат с ботом активирован. Проверка выполняется до записи в каталог, поэтому пользователь без Telegram сохраняет старый пароль.
3. Сгенерировать пароль из 20 символов и записать его через `svc-kc2t`.
4. Отправить пароль в Telegram-чат пользователя.
5. Закрыть сессии Keycloak целевого realm.

Ответ содержит пользователя, realm, признак доставки в Telegram, признак закрытия сессий и примечание `forced_change: false`:

```json
{
  "status": "ok",
  "username": "jdoe",
  "realm": "ops",
  "delivered": true,
  "sessions_closed": true,
  "forced_change": false,
  "note": "Temporary password delivered to Telegram only. Forced change at the next login is not enabled: the service account receives error 50 when it writes pwdLastSet."
}
```

Пароль никогда не попадает в ответ, журнал или таблицу аудита. Примечание возвращается на русском языке; в примере показан его перевод на английский. В справке CLI написано «temporary password», но сброс не принуждает к смене пароля. Не повторяйте эту формулировку пользователю.

`forced_change: false` вызван ограничением прав, а не решением администратора. `svc-kc2t` получает ошибку AD 50 (`0500: Insufficient access rights`) при записи `pwdLastSet`, поэтому служба не может пометить пароль как временный. Пароль остаётся действительным, пока пользователь не сменит его в кабинете. Не называйте сброс «временным паролем» в разговоре с пользователем.

Ответы с ошибками:

| Ответ | Значение | Действие |
| --- | --- | --- |
| `telegram_not_available` (409) | чат отсутствует или заблокирован; ничего не изменено | попросить пользователя открыть бота и нажать Start, затем повторить |
| `user_not_found` (404) | такого пользователя в AD нет или учётная запись отключена | проверить логин в AD |
| `unknown_realm` (400) | realm отсутствует в `KC2T_ALLOWED_REALMS`; ничего не изменено | исправить флаг или добавить realm в список и перезапустить `kc2t` |
| `internal_error` (500) | пароль записан, но не удался шаг Telegram или другой шаг, либо обращение к каталогу завершилось ошибкой до формирования ответа | прочитать журнал службы; если пароль записан, но не доставлен, повторить после восстановления Telegram |
| `admin_not_configured` (503) | у admin-слушателя нет токена | проверить `/etc/kc2t/admin-token` и перезапустить `kc2t` |

Администратор не может прочитать сгенерированный пароль после ошибки доставки. Это сделано намеренно: единственная копия уходит в чат пользователя.

## Аудит

Каждое решение и каждая проверка доступа записывают строку в `audit`. Запросы только на чтение выполняются на write-узле Patroni. Колонки таблицы: `ts`, `realm`, `user_key`, `username`, `challenge_id`, `action`, `details`, `ip`.

```sql
SELECT ts, username, action, details, host(ip) AS ip
FROM audit
WHERE username = 'jdoe'
ORDER BY ts DESC
LIMIT 50;
```

Действия, записываемые службой:

| Действие | Когда |
| --- | --- |
| `challenge.created`, `challenge.approved`, `challenge.denied`, `challenge.delivery_failed` | challenge входа, сброса и восстановления |
| `password_reset.request`, `password_reset.approved`, `password_reset.completed`, `password_reset.failed` | публичный сценарий «забыли пароль» и сброса |
| `admin.password_reset` | `kc2tctl reset-password` |
| `password.changed`, `password.change_failed` | форма смены пароля в кабинете |
| `cabinet.login`, `cabinet.logout`, `cabinet.access_denied` | сессии кабинета, включая отозванную привязку |
| `recovery.generated`, `recovery.used`, `recovery.reused`, `recovery.failed` | коды восстановления |
| `recovery.delivered`, `recovery.delivery_failed` | отправка набора кодов в Telegram |

Строки аудита хранятся 365 дней, затем очистка по сроку их удаляет. Выгрузите всё, что требуется по политике, до этого момента.

При установке с несколькими realm поле `realm` записывается из запроса, вызвавшего событие: `/forgot?realm=ops` и `kc2tctl reset-password --realm ops` создают строки с `realm = 'ops'`, а сброс закрывает сессии только в `ops`. Добавляйте `WHERE realm = 'ops'`, если расследуется один realm.

## Пользователь без Telegram

Обхода нет: второй фактор — подтверждение в Telegram, и вход через браузер без него не завершается. Варианты по порядку:

1. У пользователя остались коды восстановления. Он вводит один код на странице ожидания; код расходуется, и вход завершается.
2. У пользователя есть телефон с Telegram, но новая учётная запись. Администратор AD записывает новый числовой ID в `kc2tTelegramId`; пользователь сначала нажимает Start в боте. Следующий вход и Mini App используют новую привязку.
3. У пользователя нет Telegram. Эта учётная запись не может использовать kc2t. Выдайте устройство с Telegram или признайте, что учётная запись вне области применимости. Не отключайте сценарий ради одного пользователя.

Изменение `kc2tTelegramId` закрывает сессию Mini App и открытую страницу кабинета при следующем запросе. Запись не делегируется пользователям или поддержке; её выполняет только администратор домена. Подробности: [docs/OPERATIONS.md](OPERATIONS.md#изменение-kc2ttelegramid).

## Коды восстановления

Пользователь создаёт новый набор в кабинете после подтверждения в Telegram. Десять кодов по 10 символов base32 показываются один раз. Старый набор отзывается сразу. Администратор не может сгенерировать коды для пользователя: для генерации нужно подтверждение пользователя в Telegram.

После пяти неверных кодов учётная запись блокируется на 15 минут. Блокировка вычисляется по строкам `audit` и снимается автоматически. Команды разблокировки нет, и она не нужна.

## Проверка службы

```bash
systemctl is-active kc2t
/opt/kc2t/kc2tctl lease telegram-poller
curl -fsS http://127.0.0.1:8081/healthz
curl -fsS http://127.0.0.1:8081/readyz
```

`/readyz` отвечает 503, когда PostgreSQL недоступен и пока процесс находится в состоянии drain; `/healthz` отвечает 200 в обоих случаях. Сравнивайте оба ответа, прежде чем считать узел мёртвым.

## Drain перед остановкой

Переключатель готовности находится на приватном слушателе и не покидает хост:

```bash
/opt/kc2t/kc2tctl drain     # /readyz answers 503 until resume
/opt/kc2t/kc2tctl resume    # /readyz answers 200 again
```

Обе команды идемпотентны и используют те же `--addr` и `--token-file`, что и остальной `kc2tctl`. Drain меняет только ответ readiness: текущие запросы завершаются, lease сохраняется, а процесс продолжает доставлять очередь Telegram-сообщений, пока удерживает роль. Остановка службы остаётся отдельным шагом. Перезапущенный процесс стартует готовым, потому что состояние не сохраняется.

`/metrics` на том же слушателе отдаёт следующие семейства метрик:

| Метрика | Значение |
| --- | --- |
| `kc2t_lease_owner` | 1 на реплике, удерживающей роль |
| `kc2t_challenges_total` | challenge по типу и статусу |
| `kc2t_delivery_attempts_total`, `kc2t_delivery_seconds` | доставка в Telegram |
| `kc2t_telegram_errors_total` | ошибки Bot API |
| `kc2t_ad_operations_total` | операции с каталогом |
| `kc2t_recovery_codes_remaining` | остаток кодов в активном наборе |
| `kc2t_cabinet_logins_total`, `kc2t_cabinet_denied_total` | доступ к кабинету |
| `kc2t_ratelimit_hits_total` | отказы по лимиту запросов |
