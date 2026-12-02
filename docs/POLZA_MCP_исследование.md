# Polza.ai и MCP: что есть на самом деле

**Короткий вывод.** Официальный MCP-сервер у Polza.ai **есть** (статус — бета):
`https://polza.ai/api/mcp`, транспорт Streamable HTTP, авторизация — отдельный MCP-токен
в заголовке `Authorization: Bearer <токен>`. Он даёт агенту доступ к **управлению аккаунтом**
(баланс, ключи, организации, история генераций), а не к самим языковым моделям — модели
по-прежнему подключаются как обычный провайдер.

Проверено 02.12.2026: запрос без токена возвращает `401` с заголовком
`www-authenticate: Bearer realm="polza-mcp"`, то есть маршрут живой и ждёт именно Bearer-токен.

---

## 1. Первоисточники

| Что | Ссылка |
|---|---|
| Документация MCP | https://polza.ai/docs/gaidy/mcp.md |
| Индекс всей документации | https://polza.ai/docs/llms.txt |
| Создание токена | https://polza.ai/dashboard/mcp |
| API-ключи (это другое!) | https://polza.ai/dashboard/api-keys |

В индексе `llms.txt` страница описана так: «MCP-сервер: Подключение AI-агентов к аккаунту
Polza.AI через Model Context Protocol».

---

## 2. Живая проверка

Запрос `initialize` без токена:

```powershell
curl.exe -sS -i -X POST "https://polza.ai/api/mcp" `
  -H "Content-Type: application/json" `
  -H "Accept: application/json, text/event-stream" `
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}'
```

Ответ:

```
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer realm="polza-mcp"
access-control-allow-headers: Content-Type, Authorization, client_id, Cache-Control,
  mcp-protocol-version, mcp-session-id
content-type: application/json; charset=utf-8

{"error":{"code":"UNAUTHORIZED","message":"Требуется Bearer токен","trace_id":"..."}}
```

`401`, а не `404` — сервер существует и работает. С фиктивным токеном ответ тоже `401`, но с
текстом «Недействительный или просроченный MCP-токен».

---

## 3. Токен — отдельный, не API-ключ

1. Открыть https://polza.ai/dashboard/mcp → «Создать токен».
2. Задать название и выбрать разрешения (есть пресеты «Только чтение» и «Разработчик»).
3. Скопировать токен сразу: он показывается **один раз**.

Разрешения (scopes) в формате `ресурс.уровень`:

| Группа | Чтение | Запись | Опасные |
|---|---|---|---|
| Профиль | `profile.read` | `profile.write` | — |
| Организации | `orgs.read` | `orgs.write` | `orgs.danger` |
| API-ключи | `keys.read` | `keys.write` | `keys.danger` |
| Биллинг | `billing.read` | `billing.write` | `billing.danger` |
| История генераций | `history.read` | — | — |

Пресет **«Только чтение»** = `profile.read`, `orgs.read`, `keys.read`, `billing.read`,
`history.read`. Для начала этого достаточно: агент сможет посмотреть баланс и ключи, но ничего
не удалит и не спишет.

Ограничения: запись — 60 запросов в минуту, опасные операции — 5 за 10 минут.

---

## 4. Что даёт подключение

| Группа инструментов | Примеры |
|---|---|
| Профиль | `get_profile`, `get_balance`, `list_organizations`, `switch_organization` |
| Организации | `get_organization`, `list_org_members`, `create_organization`, `invite_member` |
| API-ключи | `list_api_keys`, `create_api_key`, `update_api_key`, `delete_api_key` |
| Биллинг | `get_balance_details`, `get_transaction_history`, `create_topup_link` |
| История | `list_generations`, `get_generation` (метаданные, без промптов) |

То есть агент сможет отвечать на вопросы «сколько денег на балансе», «какие ключи активны»,
«сколько было генераций», не заходя в браузер.

---

## 5. Готовый фрагмент для `opencode.jsonc`

Конфиг уже использует схему V2: `mcp` → `servers`. Добавить внутрь `servers`:

```jsonc
"polza": {
  "type": "remote",
  "url": "https://polza.ai/api/mcp",
  "oauth": false,
  "headers": {
    "Authorization": "Bearer {env:POLZA_MCP_TOKEN}"
  }
}
```

Важные детали:

- **`oauth: false` обязателен.** Без него OpenCode увидит `www-authenticate: Bearer` и уйдёт в
  OAuth-авторизацию, которой у этого сервера нет — подключение зависнет.
- Токен лучше держать в переменной окружения `POLZA_MCP_TOKEN`, а не в файле конфига. Если
  переменные окружения не используются — вписать токен прямо в строку и не коммитить файл.
- Провайдер `polza` в конфиге уже настроен отдельно (`baseURL: https://polza.ai/api/v1`), MCP его
  не заменяет и не конфликтует с ним: провайдер — это модели, MCP — это управление аккаунтом.

Полный вид блока:

```jsonc
"mcp": {
  "servers": {
    "figma": { "type": "remote", "url": "https://mcp.figma.com/mcp", "enabled": false },
    "polza": {
      "type": "remote",
      "url": "https://polza.ai/api/mcp",
      "oauth": false,
      "headers": { "Authorization": "Bearer {env:POLZA_MCP_TOKEN}" }
    }
  }
}
```

После правки — перезапустить OpenCode. Проверка: попросить агента «покажи баланс Polza».

---

## 6. Частые ошибки

| Симптом | Причина |
|---|---|
| `401 Требуется Bearer токен` | Заголовок не передан или токен пустой |
| `401 Недействительный или просроченный MCP-токен` | Токен отозван, истёк или скопирован с пробелом |
| `tool not available` | У токена нет нужного скоупа — создать новый токен |
| Подключение зависает | Не выставлен `oauth: false` |
| `404` | Использован неверный адрес (например, `api.polza.ai/mcp`) — правильный `polza.ai/api/mcp` |

---

## 7. Осторожно

MCP-токен даёт агенту доступ к аккаунту. Не включайте `*.danger`-скоупы без необходимости
(удаление ключей и организаций, списание средств) и не храните токен в публичном репозитории.

---

*Проверено 02.12.2026: страница документации отдаёт 200 (10 466 байт), эндпоинт отвечает 401 с
`realm="polza-mcp"`. Конфиг `opencode.jsonc` не изменялся — фрагмент выше для ручной вставки.*
