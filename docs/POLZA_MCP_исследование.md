# Polza.ai и MCP: есть ли сервер и как подключить к OpenCode

Дата проверки: 2 декабря 2026.

## Короткий вывод

Да, у Polza.ai есть **официальный MCP-сервер**. Он работает в режиме беты, поднимается по адресу `https://polza.ai/api/mcp`, использует транспорт **Streamable HTTP** и авторизацию по заголовку `Authorization: Bearer <MCP-токен>`. Токен создаётся отдельно на странице `polza.ai/dashboard/mcp` — это **не** обычный API-ключ из `dashboard/api-keys`.

Живая проверка подтвердила: эндпоинт существует и отвечает `401 Unauthorized` на запрос без токена и с фиктивным токеном (то есть сервер есть, но нужен настоящий токен).

## Что нашёл в документации

Главная страница: **«MCP-сервер»** — <https://polza.ai/docs/gaidy/mcp.md> (в браузере: <https://polza.ai/docs/gaidy/mcp>).

Ключевые факты оттуда:

| Параметр | Значение |
| --- | --- |
| URL | `https://polza.ai/api/mcp` |
| Транспорт | HTTP (Streamable HTTP) |
| Авторизация | `Authorization: Bearer <ваш MCP-токен>` |
| Статус | Бета, возможны изменения API и ограничения |
| Требования | Аккаунт Polza.AI с пополненным балансом + MCP-клиент |

Токен создаётся так:

1. Открыть <https://polza.ai/dashboard/mcp> → «Создать токен».
2. Задать название (например, «OpenCode») и выбрать разрешения (пресет «Только чтение» или «Разработчик»).
3. Скопировать токен — он показывается **один раз**.

Что даёт MCP-сервер (инструменты по группам разрешений):

- **Профиль**: `get_profile`, `get_balance`, `list_organizations`, `switch_organization`
- **Организации**: `get_organization`, `list_org_members`, `create_organization`, `invite_member` и др.
- **API-ключи**: `list_api_keys`, `create_api_key`, `update_api_key`, `delete_api_key`
- **Биллинг**: `get_balance_details`, `get_transaction_history`, `create_topup_link`
- **История**: `list_generations`, `get_generation`
- **Подсказки**: системные промпты

Разрешения (scopes) в формате `ресурс.уровень`:

- чтение: `profile.read`, `orgs.read`, `keys.read`, `billing.read`, `history.read`
- запись: `profile.write`, `orgs.write`, `keys.write`, `billing.write`
- опасные (необратимые действия): `orgs.danger`, `keys.danger`, `billing.danger`

Лимиты из документации: операции записи — 60 запросов/мин, опасные операции — 5 запросов за 10 минут.

Дополнительно по теме:

- **Интеграция с OpenCode** — <https://polza.ai/docs/integracii/opencode.md>: описывает только подключение Polza как OpenAI-совместимого провайдера моделей (`baseURL: https://polza.ai/api/v1`), про MCP там ничего нет.
- **Введение в API** — <https://polza.ai/docs/api-reference/introduction.md>: базовый URL `https://polza.ai/api`, OpenAI-совместимые вызовы идут через `https://polza.ai/api/v1`, авторизация `Authorization: Bearer YOUR_API_KEY`.
- **Индекс всей документации** — <https://polza.ai/docs/llms.txt> (именно там нашлась страница про MCP; отдельного домена `docs.polza.ai` у них нет, документация живёт на `polza.ai/docs`).

## Проверка запросом (живой эндпоинт)

Отправлял через `curl.exe` в PowerShell (не через встроенный fetch).

### 1. POST без токена

```powershell
curl.exe -sS -i --max-time 60 -X POST "https://polza.ai/api/mcp" `
  -H "Content-Type: application/json" `
  -H "Accept: application/json, text/event-stream" `
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"1.0"}}}'
```

Ответ:

```
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer realm="polza-mcp"
access-control-allow-headers: Content-Type, Authorization, client_id, Cache-Control, mcp-protocol-version, mcp-session-id
access-control-allow-methods: GET, POST, PUT, DELETE, OPTIONS, PATCH
content-type: application/json; charset=utf-8

{"error":{"code":"UNAUTHORIZED","message":"Требуется Bearer токен","trace_id":"..."},"trace_id":"..."}
```

### 2. POST с фиктивным токеном

Тот же запрос с `-H "Authorization: Bearer test"`:

```
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer realm="polza-mcp", error="invalid_token"

{"error":{"code":"UNAUTHORIZED","message":"Недействительный или просроченный MCP-токен","trace_id":"..."},"trace_id":"..."}
```

### 3. GET без токена

```
HTTP/1.1 401 Unauthorized

{"error":{"code":"UNAUTHORIZED","message":"Требуется Bearer токен","trace_id":"..."},"trace_id":"..."}
```

### 4. OPTIONS (preflight)

```
HTTP/1.1 400 Bad Request

Invalid Preflight Request
```

**Как это читать:** `404` не было ни разу — значит маршрут `/api/mcp` реально существует. `401` с заголовком `www-authenticate: Bearer realm="polza-mcp"` и разными сообщениями («Требуется Bearer токен» / «Недействительный или просроченный MCP-токен») — прямое подтверждение, что сервер живой и проверяет именно Bearer-токен. Заголовки `mcp-session-id` и `mcp-protocol-version` в списке разрешённых/экспонируемых подтверждают транспорт Streamable HTTP.

Реальный `initialize` с рабочим токеном не выполнялся — токена у нас нет.

## Готовый фрагмент конфига для opencode.jsonc

Файл: `C:\Users\komro\.config\opencode\opencode.jsonc`. У вас уже используется схема V2, где серверы лежат в `mcp.servers` (там сейчас прописан `figma`), а провайдер Polza уже настроен через `providers.polza` с `baseURL: https://polza.ai/api/v1`.

Добавьте в объект `mcp.servers` ещё один сервер:

```jsonc
{
  "mcp": {
    "servers": {
      "polza-ai": {
        "type": "remote",
        "url": "https://polza.ai/api/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Bearer {env:POLZA_MCP_TOKEN}"
        }
      }
    }
  }
}
```

Важные моменты:

- `"oauth": false` обязателен: иначе OpenCode попытается идти в OAuth-авторизацию, а Polza ждёт обычный Bearer-токен.
- Токен лучше держать в переменной окружения `POLZA_MCP_TOKEN`, а не вписывать в файл. Подстановка `{env:NAME}` — штатный синтаксис OpenCode. Можно также использовать `{file:...}`, как у вас сделано для API-ключа провайдера.
- Чтобы сервер был настроен, но не подключался, по документации V2 используется `"disabled": true` (не `enabled: false`).
- Имя сервера `polza-ai` даст инструменты с префиксом `polza-ai_` (например, `polza-ai_get_balance`), а в режиме Code Mode — `tools.polza_ai.get_balance(...)`.

Альтернатива через CLI (сама запишет конфиг, `--global` — в глобальный):

```powershell
opencode mcp add polza-ai --global --url https://polza.ai/api/mcp --header "Authorization=Bearer {env:POLZA_MCP_TOKEN}"
```

После правки конфига: перезапустить OpenCode и проверить `/mcps` (или `opencode mcp list`) — сервер должен быть `connected`. Затем попросить агента, например, «покажи мой баланс Polza» — вызовется `get_balance`.

Если в ответе придёт `401`, по документации проверяют: токен скопирован целиком без пробелов, не отозван на <https://polza.ai/dashboard/mcp>, не истёк срок действия.

## Если MCP нет (на случай отключения беты)

Сейчас MCP есть, но он помечен как бета — могут отключить или поменять. Тогда остаётся вариант «Polza только как провайдер моделей»:

- Base URL: `https://polza.ai/api/v1` (OpenAI-совместимый, из <https://polza.ai/docs/api-reference/introduction.md>)
- Авторизация: `Authorization: Bearer <API-ключ из dashboard/api-keys>`
- У вас это уже работает: блок `providers.polza` в `opencode.jsonc` смотрит ровно на этот `baseURL`.

То есть даже без MCP OpenCode продолжит работать с моделями Polza — пропадёт только доступ к управлению аккаунтом (баланс, ключи, организации, история).

Сторонние MCP-серверы: в поиске GitHub есть community-проекты вроде `ivanantigravity-lgtm/seedance-polza-mcp-server`, `perplexity-polza-mcp-server`, `nanobanana-2-polzaia-mcp-server` — это **неофициальные** обёртки над медиа-моделями Polza, не связанные с аккаунтным MCP. Опираться на них как на официальное решение не стоит.

## Список источников

1. Polza.ai — «MCP-сервер» (основной первоисточник): <https://polza.ai/docs/gaidy/mcp.md>
2. Polza.ai — индекс документации (где нашлась страница MCP): <https://polza.ai/docs/llms.txt>
3. Polza.ai — «Введение в API» (базовый URL, авторизация, коды ошибок): <https://polza.ai/docs/api-reference/introduction.md>
4. Polza.ai — «OpenCode» (подключение как провайдера моделей): <https://polza.ai/docs/integracii/opencode.md>
5. Страница создания MCP-токенов: <https://polza.ai/dashboard/mcp>
6. OpenCode — «MCP servers» (синтаксис `mcp.servers`, `type: remote`, `oauth: false`, headers): <https://opencode.ai/docs/mcp-servers/>
7. Живая проверка эндпоинта `https://polza.ai/api/mcp` через `curl.exe` (2 декабря 2026): коды 401/400, тела ответов приведены выше.
