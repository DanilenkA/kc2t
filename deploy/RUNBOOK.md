# RUNBOOK — kc2t на двух узлах

Русский | [English](RUNBOOK.en.md)

Если не указано иное, каждая команда выполняется от имени `root` на указанном узле. Сервисный unit называется `kc2t`; переменные окружения находятся в `/etc/kc2t/kc2t.env` (права 0600). В примерах `<public-host>` обозначает канонический HTTPS-origin, а `<node-a>` и `<node-b>` — два узла.

## Состояние сервиса

```bash
systemctl is-active kc2t
curl -fsS http://127.0.0.1:8081/healthz
curl -fsS http://127.0.0.1:8081/readyz          # 503: PostgreSQL unreachable or draining
journalctl -u kc2t -n 50 --no-pager
```

Ожидаемый результат: `active`, `{"status":"ok",...}`, `{"status":"ready"}`. Публичные проверки выполняются командой `curl -s -o /dev/null -w '%{http_code}' https://<public-host>/tma` и такой же командой для `/forgot`; обе возвращают 200. Health, readiness, metrics и admin API должны отвечать 404 на публичном hostname.

## SMTP-шлюз

`KC2T_SMTP_ADDR` привязывает по одному адресу на узел, обычно `<node-a-ip>:25` и `<node-b-ip>:25`. Проверьте `ss -ltn` на обеих нодах и отправьте тестовое письмо из сети оборудования напрямую на адрес каждой ноды и через внутреннее TCP VIP/DNS-имя `smtp.<domain>:25`, которое должно перенаправлять только TCP/25 на обе ноды и быть доступно оборудованию. Не используйте для SMTP имя HTTP-обратного прокси или Cloudflare Tunnel. Проверьте строку в `email_messages`, статус `sent` и одно сообщение в Telegram; остановите принимающую ноду и убедитесь, что оставшаяся нода или VIP принимает письма, а общая очередь PostgreSQL сохраняется.

При включённом SMTP AUTH задайте одинаковые `KC2T_SMTP_AUTH_USERNAME` и пароль (например, один и тот же файл `/etc/kc2t/smtp-auth-password`, права 0600, владелец `kc2t:kc2t`) на обеих нодах и настройте оборудование на сервер `smtp.<domain>:25` с этим логином и паролем внутри закрытого контура. `EHLO` должен рекламировать `AUTH PLAIN LOGIN`; клиент без учётных данных получает `530` на `MAIL FROM`, неверный пароль — `535` на `AUTH`. Пароль и учётные данные не попадают в журнал и вывод `kc2tctl`.

Служба работает под непривилегированным пользователем `kc2t`. Для bind порта 25 штатный `deploy/kc2t.service` задаёт `AmbientCapabilities=CAP_NET_BIND_SERVICE` и `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`; в собственном unit или drop-in добавьте эти строки в раздел `[Service]` и выполните `systemctl daemon-reload`.

## Какая реплика выполняет фоновую роль

```bash
/opt/kc2t/kc2tctl lease telegram-poller
curl -s http://127.0.0.1:8081/metrics | grep kc2t_lease_owner
```

`kc2t_lease_owner{lease="telegram-poller"} 1` означает, что владелец находится на этом узле; `0` — что работает другой. Владелец продлевает lease каждые 10 секунд, роль истекает через 30 секунд без продления. Epoch в строке lease увеличивается при каждом захвате, поэтому приостановленная реплика не может продлить роль, которую уже перехватил другой узел.

## Намеренное переключение (failover)

```bash
# on the current holder
systemctl stop kc2t
# on the other node, within a few seconds
/opt/kc2t/kc2tctl lease telegram-poller      # owner changes after the release
```

Штатная остановка освобождает lease сразу, поэтому новый владелец обычно перехватывает роль менее чем за секунду. Аварийное завершение или потеря хоста обходится до 30 секунд (пока истечёт lease).

После переключения:

- в Telegram приходит новый login challenge, и его кнопка работает;
- второе сообщение с тем же challenge не появляется;
- `/tma` отвечает 200 на обоих узлах.

## Перезапуск одного узла

```bash
/opt/kc2t/kc2tctl drain
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/readyz   # 503
systemctl restart kc2t
sleep 3
curl -fsS http://127.0.0.1:8081/readyz                                   # 200, a new process starts ready
```

`drain` меняет только то, что сообщает readiness: процесс завершает текущие запросы, удерживает lease до остановки, а `/healthz` по-прежнему отвечает 200. Прокси видит 503 на `/readyz` и перестаёт отправлять новые запросы; перед остановкой дайте ему немного времени. `kc2tctl resume` нужен только тогда, когда процесс продолжает работать после drain. Angie не повторяет неидемпотентные POST-запросы, поэтому вызов `/forgot` или consume, попавший на узел в режиме drain, не воспроизводится на другом узле.

Перезапуск узла-владельца передаёт роль другому узлу и обратно; входы, ожидавшие подтверждения, продолжают работать, потому что их строки challenge остаются в PostgreSQL.

## Откат бинарника

```bash
install -m 0755 /opt/kc2t/kc2t.prev /opt/kc2t/kc2t
systemctl restart kc2t
curl -fsS http://127.0.0.1:8081/readyz
```

Бинарник старше версии схемы пишет при запуске предупреждение о версии, но продолжает обслуживать запросы: схема аддитивна (схема 6 добавляет `email_messages`, схема 5 добавила `leases`; старый бинарник эти таблицы никогда не читает). Узел опроса старого бинарника не захватывает lease, поэтому при смешанной паре во время отката доставка идёт только через новый бинарник.

## Миграция

Схема применяется один раз до того, как новый бинарник начнёт обслуживать запросы. В штатном режиме `KC2T_DB_MIGRATE_ON_START` остаётся `false` на обоих узлах.

```bash
# on one node only
sed -i 's/^KC2T_DB_MIGRATE_ON_START=.*/KC2T_DB_MIGRATE_ON_START=true/' /etc/kc2t/kc2t.env
systemctl restart kc2t
journalctl -u kc2t -n 50 --no-pager | grep 'database migrations applied'
sed -i 's/^KC2T_DB_MIGRATE_ON_START=.*/KC2T_DB_MIGRATE_ON_START=false/' /etc/kc2t/kc2t.env
systemctl restart kc2t
# the other node keeps false and is restarted with the new binary only
```

Повторное применение тех же миграций безопасно и ничего не меняет. Не откатывайте схему при откате бинарника: она намеренно сделана аддитивной.

## Сброс пароля из консоли

```bash
/opt/kc2t/kc2tctl reset-password <username>
```

Ответ содержит имя пользователя, признак доставки в Telegram, признак закрытия сессий Keycloak и примечание `forced_change: false`. Пароль в ответе никогда не показывается: его получает только чат пользователя в Telegram. Если ответ равен `telegram_not_available`, ничего не изменено; сначала попросите пользователя нажать Start в боте.

## Зависший lease

Симптом: оба узла показывают `kc2t_lease_owner ... 0`, входы работают, но сообщение в Telegram не приходит.

```bash
/opt/kc2t/kc2tctl lease telegram-poller        # look at expires_at
journalctl -u kc2t | grep -i lease
```

Lease истекает сам в момент `expires_at`; удалять его вручную не нужно. Строку, у которой `expires_at` уже в прошлом, захватит следующая попытка получения. Удаление строки безопасно, но не требуется и сбрасывает счётчик epoch.

## Конфликты Telegram

`Conflict: terminated by other getUpdates request` в журнале означает, что два процесса опрашивают Telegram с одним токеном бота. Проверьте, что токен использует только `kc2t` на узлах и что ни на одном ноутбуке не запущена локальная копия с тем же ботом.

## Секреты

Ротация admin-токена:

```bash
tr -dc 'A-Za-z0-9' </dev/urandom | head -c 48 > /etc/kc2t/admin-token
chown kc2t:kc2t /etc/kc2t/admin-token
chmod 0600 /etc/kc2t/admin-token
systemctl restart kc2t
# repeat on the second node with its own value, or copy the same file to both
```

Смените токен бота в BotFather, запишите новое значение в `/etc/kc2t/telegram-bot-token` на обоих узлах и перезапустите `kc2t` на обоих узлах. После этого все открытые страницы Mini App нужно открыть заново: `initData` подписан старым токеном.

Для ротации SPI-токена запишите одно и то же новое значение в `/etc/kc2t/service-token` и `/etc/keycloak/kc2t-provider-token` на узле, затем перезапустите `kc2t` и Keycloak; повторите на втором узле.

Для ротации опционального общего пароля SMTP AUTH запишите одно и то же новое значение в `/etc/kc2t/smtp-auth-password` (права 0600, владелец `kc2t:kc2t`) на обеих нодах, перезапустите оба узла и обновите конфигурацию оборудования. На обеих нодах должны оставаться одинаковые логин и пароль; сервис никогда не пишет пароль в журнал.

`secret.key` и `recovery-code.key` нельзя ротировать на месте. Их смена делает недействительными запечатанные значения в базе данных или сохранённые HMAC кодов восстановления; рассматривайте это как миграцию данных, а не как штатную ротацию. Делайте резервные копии обоих ключей вместе с базой данных.
