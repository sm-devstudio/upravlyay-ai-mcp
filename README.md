# Управляй AI (Upravlyay AI): MCP server for Bitrix24

Upravlyay AI by SM DevStudio is a hosted MCP server that connects AI clients to Bitrix24. It offers 27 tools for CRM records, smart processes, tasks, employees, chats, open lines, Disk files and the Bitrix24 REST API. This repository contains documentation for the hosted service.

- MCP endpoint: `https://mcp.upravlyai-ai.ru/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE (S256) and Dynamic Client Registration
- Official MCP Registry: `ru.sm-devstudio/upravlyay-ai`
- Website: [smitc.ru/upravlyai](https://smitc.ru/upravlyai)
- Install from [Bitrix24 Market](https://www.bitrix24.ru/apps/app/smitc.upravlyay_ai/)
- Support: [support@sm-devstudio.ru](mailto:support@sm-devstudio.ru)

To connect, install the app on your Bitrix24 portal, add the endpoint to a client that supports remote MCP servers with OAuth, and complete the sign-in. Access is limited to the employee's Bitrix24 permissions and the rights set by the portal administrator. Sending chat messages requires a separate permission. Bulk deletion is disabled in every access mode.

The detailed documentation below is in Russian: [tools and parameters](docs/TOOLS.md), [example prompts](docs/SCENARIOS.md), [FAQ](docs/FAQ.md).

## Русский

«Управляй AI» подключает ИИ-агента к порталу Битрикс24. Сотрудник пишет агенту обычным языком, а тот находит сделки и контакты, ставит задачи, читает переписку и файлы на Диске. Если у сотрудника есть права на запись, агент может создать или изменить запись CRM и задачу.

Приложение работает с удалёнными MCP-клиентами, в том числе Claude, ChatGPT и Cursor. Для подключения через OAuth 2.1 клиент должен поддерживать эту авторизацию.

### Подключение через OAuth 2.1

1. Установите «Управляй AI - MCP-сервер для ИИ-агентов» из [Битрикс24 Маркета](https://www.bitrix24.ru/apps/app/smitc.upravlyay_ai/). Администратор портала настраивает права сотрудников в разделе «Права доступа» приложения.
2. Добавьте удалённый MCP-сервер в ИИ-клиент и укажите адрес `https://mcp.upravlyai-ai.ru/mcp`. Этот адрес одинаковый для всех пользователей.
3. На странице входа укажите рабочую почту и введите шестизначный код из письма.
4. Укажите адрес своего портала Битрикс24 и найдите свою учётную запись сотрудника по имени.
5. Введите код, который пришлёт чат-бот «Управляй AI» в Битрикс24.

Проверить подключение можно запросом: «Покажи мою карточку сотрудника в Битрикс24».

В Claude Code сервер добавляется командой:

```bash
claude mcp add --transport http upravlyay-ai https://mcp.upravlyai-ai.ru/mcp
```

После добавления пройдите авторизацию в Claude Code.

Для разработчиков MCP-клиентов:

- Транспорт: Streamable HTTP
- Авторизация: OAuth 2.1, PKCE S256, динамическая регистрация клиентов, scope `mcp:tools`
- Метаданные защищённого ресурса: `https://mcp.upravlyai-ai.ru/.well-known/oauth-protected-resource`
- Метаданные сервера авторизации: `https://mcp.upravlyai-ai.ru/.well-known/oauth-authorization-server`

### Подключение по личной ссылке

В разделе «Подключение» приложения можно скопировать личную ссылку и вставить её в ИИ-клиент. Доступ уже встроен в эту ссылку, поэтому не передавайте её другим людям. Администратор выдаёт каждому сотруднику отдельную ссылку, может перевыпустить её или отозвать.

### Официальный MCP Registry

Сервер опубликован в [официальном MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ru.sm-devstudio%2Fupravlyay-ai/versions/latest) под именем `ru.sm-devstudio/upravlyay-ai`, версия записи 1.0.1. Документация в этом репозитории описывает инструменты приложения версии 1.1.3.

### Инструменты

Всего 27 инструментов в 7 группах. Параметры каждого инструмента перечислены в [справочнике](docs/TOOLS.md).

| Группа | Инструменты |
| --- | --- |
| CRM (5) | [`crm_get`](docs/TOOLS.md#crm_get), [`crm_list`](docs/TOOLS.md#crm_list), [`crm_add`](docs/TOOLS.md#crm_add), [`crm_update`](docs/TOOLS.md#crm_update), [`crm_delete`](docs/TOOLS.md#crm_delete) |
| Смарт-процессы (6) | [`spa_type_list`](docs/TOOLS.md#spa_type_list), [`spa_list`](docs/TOOLS.md#spa_list), [`spa_get`](docs/TOOLS.md#spa_get), [`spa_add`](docs/TOOLS.md#spa_add), [`spa_update`](docs/TOOLS.md#spa_update), [`spa_delete`](docs/TOOLS.md#spa_delete) |
| Задачи (4) | [`task_list`](docs/TOOLS.md#task_list), [`task_get`](docs/TOOLS.md#task_get), [`task_add`](docs/TOOLS.md#task_add), [`task_update`](docs/TOOLS.md#task_update) |
| Пользователи (2) | [`user_list`](docs/TOOLS.md#user_list), [`user_get`](docs/TOOLS.md#user_get) |
| Таймлайн и коммуникации (5) | [`timeline_list`](docs/TOOLS.md#timeline_list), [`timeline_add`](docs/TOOLS.md#timeline_add), [`dialog_history`](docs/TOOLS.md#dialog_history), [`openlines_history`](docs/TOOLS.md#openlines_history), [`send_chat_message`](docs/TOOLS.md#send_chat_message) |
| Диск и файлы (1) | [`disk_file_read`](docs/TOOLS.md#disk_file_read) |
| Универсальный REST API Битрикс24 (4) | [`bitrix_methods`](docs/TOOLS.md#bitrix_methods), [`bitrix_scopes`](docs/TOOLS.md#bitrix_scopes), [`bitrix_rest_call`](docs/TOOLS.md#bitrix_rest_call), [`bitrix_rest_batch`](docs/TOOLS.md#bitrix_rest_batch) |

Примеры запросов собраны в разделе [Сценарии](docs/SCENARIOS.md), ответы на вопросы о доступе и установке есть в [FAQ](docs/FAQ.md).

### Права доступа

Для каждой ссылки сотрудника доступны два режима прав:

- **«Как на портале»** - агент работает строго по личному токену и реальным правам сотрудника в Битрикс24 без расширения прав. Чтобы режим заработал, сотруднику достаточно один раз открыть приложение «Управляй AI» в Битрикс24, дальше токен автоматически продлевается в фоне.
- **«Индивидуальные права»** - администратор вручную настраивает матрицу прав по разделам портала или выбирает один из пресетов (Безопасный, Стандартный, Полный доступ).

Отправка сообщений в чат через `send_chat_message` работает только при включённом разрешении на отправку сообщений.

### Поддержка

- Почта: [support@sm-devstudio.ru](mailto:support@sm-devstudio.ru)
- Телефон: +7 (928) 985-45-45
- Telegram: [https://t.me/79288008352](https://t.me/79288008352)
- Время работы: Пн-Пт 10:00-18:00 МСК

Страница приложения: [https://smitc.ru/upravlyai](https://smitc.ru/upravlyai). Установка: [«Управляй AI» в Битрикс24 Маркете](https://www.bitrix24.ru/apps/app/smitc.upravlyay_ai/). [Политика конфиденциальности](https://smitc.ru/upravlyai-privacy), [условия использования](https://smitc.ru/upravlyai-terms).
