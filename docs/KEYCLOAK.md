# KEYCLOAK

Русский | [English](KEYCLOAK.en.md)

## Артефакт

`kc2t-provider.jar` содержит SPI, две темы входа и их регистрацию:

| Часть | Путь внутри JAR |
| --- | --- |
| SPI и провайдер | классы провайдера и `META-INF/services/org.keycloak.authentication.AuthenticatorFactory` |
| Тема `kc2t` | `theme/kc2t/login/` |
| Тема `kc2t-v2` | `theme/kc2t-v2/login/` |
| Регистрация тем | `META-INF/keycloak-themes.json` |

Пространство имён пакетов провайдера — деталь реализации; устанавливайте JAR одним
артефактом и не копируйте отдельные классы.

Классическая тема содержит собственные копии `login.ftl` и `template.ftl` из
базовой темы. `login.ftl` заменяет ссылку сброса Keycloak на публичную
`/forgot?realm=<realm>`. JAR не зависит от домена установки и не содержит
заданного при сборке URL восстановления: шаблон читает атрибут realm
`kc2t.forgot.url` при каждом рендере. Задайте его в каждом realm как абсолютный
публичный URL страницы восстановления, например `https://<public-host>/forgot`.

В Keycloak Admin Console параметр находится в Realm settings →
Attributes. Через Admin API обновите представление realm, сохранив остальные
атрибуты:

```bash
# TOKEN is an admin access token for the master realm.
curl -sS -H "Authorization: Bearer $TOKEN" \
  https://<keycloak-host>/admin/realms/<realm> |
  jq '.attributes["kc2t.forgot.url"] = "https://<public-host>/forgot"' |
  curl -sS -X PUT -H "Authorization: Bearer $TOKEN" \
    -H 'Content-Type: application/json' --data-binary @- \
    https://<keycloak-host>/admin/realms/<realm>
```

Атрибут вступает в силу при следующем рендере страницы; пересборка JAR,
`kc.sh build` и перезапуск не требуются. Если атрибут отсутствует или пуст,
ссылка восстановления не отображается: JAR никогда не подставляет `example.com`
и не переходит к собственному действию сброса учётных данных Keycloak, которое
не работает с read-only профилем LDAP.

`kc2t.forgot.url` и `KC2T_PUBLIC_URL` сервиса должны указывать на один и тот же
внешний hostname: `KC2T_PUBLIC_URL` — origin ссылок сброса и ссылок кабинета
(`https://<public-host>`), а `kc2t.forgot.url` — ссылка со страницы входа на
этот сервис (`https://<public-host>/forgot`).

`template.ftl` убирает импорты `authChecker`. Таймеры сессии Keycloak переходят
на `login-actions/restart`, когда появляется SSO-cookie; на странице ожидания
это происходит сразу после подтверждения. Страница ожидания — обычная форма,
а не таймер.

`theme-resources.ftl` — копия базового файла. Keycloak 26.6.x не поставляет его,
хотя `template.ftl` его импортирует. Без копии страница входа отвечает 500 с
`TemplateNotFoundException`. На 26.6.x объект `themeResources` никогда не
задаётся, поэтому макросы не вызываются и рендерятся резервные варианты. В 26.7
и новее локальная копия перекрывает идентичный базовый файл.

## Установка

Готовый `kc2t-provider.jar` лежит в релизном бандле. Установите его в
`/opt/keycloak/providers/` на каждом узле Keycloak, выполните `kc.sh build`,
перезапустите Keycloak и проверьте discovery:

```bash
install -o keycloak -g keycloak -m 0644 \
  keycloak/kc2t-provider.jar /opt/keycloak/providers/kc2t-provider.jar
sudo -u keycloak /opt/keycloak/bin/kc.sh build
systemctl restart keycloak
curl -fsS http://127.0.0.1:8080/realms/master/.well-known/openid-configuration
```

`kc.sh build` заново собирает дистрибутив (re-augment). Изменение темы или
провайдера подхватывается только после перезапуска. Выполняйте сборку на каждом
узле Keycloak, когда JAR меняется.

## Токен провайдера

Провайдер читает токен из `service_token_file` в конфигурации execution.
Файл расположен по пути `/etc/keycloak/kc2t-provider-token`, права 0640,
владелец `keycloak:keycloak`, потому что Keycloak не может войти в `/etc/kc2t`
(0750 `root:kc2t`). Сервис читает то же значение из `/etc/kc2t/service-token`
и сравнивает его.

```bash
tr -d '\n' </etc/kc2t/service-token | sha256sum
tr -d '\n' </etc/keycloak/kc2t-provider-token | sha256sum
sudo -u keycloak test -r /etc/keycloak/kc2t-provider-token && echo readable
```

Несовпадение, нечитаемый файл или неверный владелец приводят к
`The confirmation service is unavailable` на странице входа и
`Kc2tException: service token file is unreadable` в `keycloak.log`.

## Flow

| Шаг | Требование | Примечание |
| --- | --- | --- |
| `auth-cookie` | alternative | активная SSO-cookie выигрывает и пропускает форму; `prompt=login` принудительно запускает полный flow |
| `kc2t forms` (subflow) | alternative | обязательные формы рядом с alternative-cookie отключают SSO |
| Username Password Form | required | внутри `kc2t forms` |
| `kc2t-telegram` | required с конфигурацией `kc2t-spi` | внутри `kc2t forms`; создаёт challenge, опрашивает состояние, потребляет |

Верхнеуровневые `auth-cookie` и `kc2t forms` имеют тип `ALTERNATIVE`. Внутри
`kc2t forms` форма пароля и `kc2t-telegram` обе имеют тип `REQUIRED`.

Значения `kc2t-spi`:

| Ключ | Значение |
| --- | --- |
| `service_url` | `http://127.0.0.1:8080` для single-node loopback; `http://127.0.0.1:8090` для схемы из двух узлов в [docs/REVERSE-PROXY.md](REVERSE-PROXY.md#spi-service_url-и-два-узла-keycloak) |
| `service_token_file` | `/etc/keycloak/kc2t-provider-token` |
| `challenge_ttl_seconds` | `120` |
| `poll_interval_ms` | `2000` |
| `message_locale` | `ru` |
| `connect_timeout_ms` / `read_timeout_ms` | `2000` / `3000` |
| `bot_url` | `https://t.me/<bot>` |

Ручные шаги в консоли описаны в [docs/INSTALL.md](INSTALL.md#5-realm).

### Browser flow на уровне realm

Поддерживаемая схема развёртывания задаёт browser flow уровня realm
`browserFlow=kc2t browser` в каждом realm, использующем kc2t:

`Realm settings → Authentication → Browser flow` → `kc2t browser`.

Эталонный шаблон `deploy/keycloak/kc2t-realm.json.tmpl` задаёт
`"browserFlow": "kc2t browser"`. Client-level
`authenticationFlowBindingOverrides` не требуются, и поддерживаемая схема их не
использует. Поскольку flow задан на уровне realm, все клиенты с browser flow в
этом realm используют flow kc2t; клиент, которому нужен штатный flow Keycloak,
выносится в отдельный realm.

Flow применяется и к запросам с `prompt=login`.

## prompt=login

Кабинет добавляет `prompt=login` к каждому authorization request. Это не
позволяет сохранившейся SSO-cookie Keycloak завершить вход без шага Telegram.
Если провайдер всё же возвращает `already_logged_in`, кабинет выполняет logout
через провайдера и один раз перезапускает вход. При повторном отказе
пользователь попадает на страницу перезапуска.

Параметр передаётся в каждом authorization request, поэтому SSO-cookie не
обходит Telegram; при повторном `already_logged_in` кабинет делает logout и один
раз перезапускает вход. Параметр действует на уровне запроса, а не realm:
атрибут клиента не может его обеспечить. Для практической проверки откройте
страницу входа с `prompt=login` и убедитесь, что отображаются тема kc2t и
ссылка восстановления при заданном `kc2t.forgot.url`.

## Работа с несколькими realm

- `KC2T_REALM` задаёт realm по умолчанию. `KC2T_ALLOWED_REALMS` перечисляет
  дополнительные realm, принимаемые `/forgot?realm=<realm>`, ссылкой
  восстановления в теме и `kc2tctl reset-password --realm <realm>`; realm по
  умолчанию разрешён всегда.
- Ссылка восстановления передаёт realm: `<kc2t.forgot.url>?realm=<realm>`. Один
  Keycloak может обслуживать несколько realm; каждый realm, использующий `kc2t`
  или `kc2t-v2`, задаёт свой атрибут `kc2t.forgot.url`, и каждый сброс попадает
  в тот realm, к которому относится страница входа.
- Logout после сброса выполняется в realm, которому принадлежит сброс. Каждому
  realm из `KC2T_ALLOWED_REALMS` нужен клиент `kc2t-admin` с service account и
  realm-ролями `view-users`, `query-users` и `manage-users`; без него сброс не
  может закрыть сессии в этом realm.
- `kc2t-cabinet` и его redirect URI существуют в том realm, чей кабинет
  используется. Realm, не указанный в `KC2T_ALLOWED_REALMS`, отклоняется
  `/forgot` и `kc2tctl` и не создаёт запись.
- Тема входа выбирается для каждого realm между `kc2t` (classic) и `kc2t-v2`
  (`keycloak.v2`); обе входят в JAR.

## Тема

В JAR входят две темы входа:

| Тема | Родитель | Использование |
| --- | --- | --- |
| `kc2t` | `keycloak` (classic) | старые установки и ручные шаги в консоли |
| `kc2t-v2` | `keycloak.v2` (PatternFly) | установки Keycloak 26.x с текущей темой входа |

Обе регистрируются в `META-INF/keycloak-themes.json` и содержат одинаковые
страницы:

| Страница | Шаблон |
| --- | --- |
| Вход со ссылкой восстановления | `login.ftl` (classic) или `login.ftl` родительской темы плюс `field.ftl` (v2) |
| Ожидание и подтверждение | `login-kc2t-wait.ftl` |
| Превышен лимит частоты | `login-kc2t-rate-limited.ftl` |
| Код восстановления | `login-kc2t-recovery.ftl` |
| Доступ запрещён, бот не настроен, ошибка | `login-kc2t-access-denied.ftl`, `login-kc2t-not-configured.ftl`, `login-kc2t-error.ftl` |

`field.ftl` в `kc2t-v2` — копия файла 26.6.4 из `keycloak.v2` с одним
изменением: ссылка «forgot password» открывает страницу kc2t вместо
собственного действия сброса Keycloak, которое не работает с read-only профилем
LDAP. Шаблон читает атрибут realm `kc2t.forgot.url` во время рендера и опускает
ссылку, если атрибут отсутствует. Копия одинакова для 26.6.4–26.8.2.

Локали: `ru`, `en` (`theme.properties`, `messages_ru.properties`,
`messages_en.properties`). Realm включает локализацию с теми же локалями
и `ru` по умолчанию.

JAR не содержит домена по умолчанию: оба шаблона входа читают атрибут realm
`kc2t.forgot.url` во время рендера.

### Существующая брендированная тема

Realm рендерит одну тему входа. Если эта тема — брендированная тема, созданная
до появления провайдера, в ней нет `login-kc2t-wait.ftl` для шага Telegram, и
вход завершится ошибкой после формы пароля. Два варианта решения:

1. Переключить realm на `kc2t` или `kc2t-v2` и скопировать ресурсы брендирования
   в неё.
2. Добавить страницы kc2t в брендированную тему с помощью `scripts/theme-merge.sh`.

Распакуйте исходные шаблоны из provider JAR и вызовите скрипт из бандла
напрямую:

```bash
work="$(mktemp -d)"
unzip -q keycloak/kc2t-provider.jar 'theme/kc2t-v2/login/*' -d "$work"
scripts/theme-merge.sh \
  --source "$work/theme/kc2t-v2/login" \
  --target /opt/keycloak/themes/<brand>/login \
  --replace-login
```

Для классической темы используйте `theme/kc2t/login/*` и `login.ftl` вместо
`field.ftl`. Скрипт добавляет шаблоны, стили, скрипты kc2t и недостающие ключи
сообщений; он не трогает собственные `template.ftl`, `theme.properties` и
брендированную страницу входа темы. `--replace-login` также устанавливает
`field.ftl` (v2) или `login.ftl` (classic), чтобы ссылка восстановления вела на
kc2t при заданном атрибуте realm `kc2t.forgot.url`. Повторный запуск сообщает о
файлах, которые уже на месте. После слияния выполните `kc.sh build` и
перезапустите Keycloak, чтобы кеш тем увидел файлы.

Если realm всё ещё использует тему без страниц kc2t, провайдер не отвечает 500
посреди flow. Он рендерит самодостаточную резервную страницу: страница ожидания
продолжает опрос, форма кода восстановления работает, а страница называет тему и
`scripts/theme-merge.sh` как способ исправления. Резервные ответы несут
`Cache-Control: no-store`.

## Обратный прокси и HA

Для Keycloak за прокси используйте `KC_PROXY_HEADERS=xforwarded`, ограничьте
`KC_PROXY_TRUSTED_ADDRESSES` контролируемыми прокси и явно задайте
`KC_HOSTNAME`. Forwarded-заголовки из других источников можно подделать. Эта
конфигурация Keycloak отделена от `KC2T_TRUSTED_PROXIES`, которая защищает IP
аудита kc2t и лимиты частоты. Контракт слушателя, Angie и Cloudflared описан в
[docs/REVERSE-PROXY.md](REVERSE-PROXY.md).

Keycloak active/active использует Infinispan/JGroups и общую базу данных
Keycloak; `JDBC_PING` может обеспечивать discovery. kc2t HTTP active/active,
напротив, опирается на общий `secret.key`, sealed cookies и состояние в
PostgreSQL. Два типа сессий не взаимозаменяемы. Активная SSO-cookie Keycloak
может пропустить новый Telegram challenge, тогда как `prompt=login` требует его.
Поддерживаемая схема развёртывания задаёт `browserFlow=kc2t browser` на уровне
realm.

## Поддерживаемые версии Keycloak

| Keycloak | Статус | Примечания |
| --- | --- | --- |
| 26.6.4 | поддерживается | классическая тема несёт собственный `theme-resources.ftl`; `kc2t-v2` он не нужен |
| 26.7.5 | поддерживается | |
| 26.8.1 | поддерживается | основная версия сборки |
| 26.8.2 | поддерживается | |

## Обновление Keycloak

1. Проверьте целевую версию в таблице поддерживаемых версий.
2. Установите `kc2t-provider.jar` из соответствующего релизного бандла в
   `/opt/keycloak/providers/`.
3. Выполните `kc.sh build`.
4. Перезапустите узлы Keycloak по одному.
5. Откройте страницы входа, восстановления и ожидания и проверьте
   `kc2t.forgot.url` в каждом realm.

Для версии вне поддерживаемого списка поддержка не заявлена; обновление на такую
версию не покрывается.
