---
name: ASP.NET Staff API
description: Work on the staff practice API controllers, DTOs, ProblemDetails, pagination, JWT policies, idempotency and HTTP error codes
---

# ASP.NET Staff API

Используйте этот скилл при любой работе с HTTP-слоем `src/PracticeManager.Staff.Api`.

## Слои

- Controllers тонкие: разбирают `JsonElement`/`IFormFile`, вызывают сервис приложения, возвращают `IActionResult`. Бизнес-правила не живут в контроллерах.
-Все прикладные операции — в `PracticeManager.Staff.Application.Services` через интерфейсы из `Abstractions/`.
- Общий базовый контроллер `StaffControllerBase` содержит `Problem()`/`WriteProblemAsync()` и единый ответ `X-Trace-Id`.

## Единообразие ответов

- Успешные списки: `{ "items": [...], "page": 1, "pageSize": 20, "total": 42 }`; `pageSize` 1–100.
- Сортировка: `sort=field:asc|desc`, поле проверяется по первой записи, неизвестное — игнорируется. `search` — подстроковый поиск по текстовым полям.
- Ошибки: `application/problem+json; charset=utf-8`, ключи `type`, `title`, `status`, `detail`, `instance`, `traceId`, при необходимости `errors`.
- Русские сообщения для пользователя; English для кода, API и БД.

| Код | Причина |
|---|---|
| `400` | некорректный JSON/обязательное поле/короткий комментарий |
| `401` | нет или истёк JWT |
| `403` | роль не разрешает операцию |
| `404` | нет ресурса или он вне area teacher |
| `409` | конфликт статуса, дубль, параллельное изменение (`xmin`) |
| `413` | файл > 10 МБ (шаблон > 5 МБ) |
| `415` | extension/signature не совпали |
| `422` | бизнес-правило |
| `429` | лимит логина 10/5 мин или загрузки 30/мин, заголовок `Retry-After` |

## Авторизация

- Роли только `admin` и `teacher`; student login не существует.
- `Jwt:Key` не короче 32 символов. В Development — заглушка, в проде — секрет из окружения.
- Teacher-scoping делается в сервисе: чужая практика/участник/документ/задание → `404`, административные операции → `403`. Не добавляйте маршруты без проверки。
- Идентификаторы из маршрута не подтверждают право доступа: всегда фильтруйте по `TeacherId` текущего пользователя.

## Идемпотентность и гонки

- Повторный `PUT /participants/{id}/assessment` обновляет одну строку; интерцептор аудита пишет каждое изменение.
- Для обнаружения параллельных изменений используйте `xmin` (concurrency token) и возвращайте `409`.
- Статусы практики: `draft → planned|cancelled`, `planned → active|cancelled`, `active → completed|cancelled`; `active` требует `TeacherId`.
- Статусы договора: `draft → onApproval`, `onApproval → active|draft`, `active → expired|terminated`, `expired → terminated`.

## Проверка перед влитием

1. `dotnet build PracticeManager.Staff.sln --no-restore -v minimal` — ожидается `0` предупреждений.
2. `dotnet test PracticeManager.Staff.sln` — unit и integration.
3. Обновить `docs/frontend-contract.md` и `docs/openapi.json` при изменении маршрутов.
4. Проверить, что все пользовательские строки ошибок на русском языке.
