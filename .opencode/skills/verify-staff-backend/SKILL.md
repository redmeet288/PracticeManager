---
name: Verify staff backend
description: Acceptance workflow for the staff backend - build, tests, migrations, smoke scripts, DOCX and XLSX checks, checklist
---

# Приёмка Staff API

Используйте перед сдачей изменений. Результаты заносите в `docs/acceptance.md`.

## 1. Сборка и тесты

```powershell
$dotnet = 'C:\Users\user\AppData\Local\Temp\opencode\dotnet8\dotnet.exe'
& $dotnet build PracticeManager.Staff.sln --no-restore -v minimal
$env:STAFF_TEST_FORCE_LOCAL='1'
& $dotnet test PracticeManager.Staff.sln --no-build -v quiet
```

Ожидается `Предупреждений: 0, Ошибок: 0` и ноль проваленных тестов. Если Docker daemon недоступен, интеграционные тесты используют локальный PostgreSQL через `STAFF_TEST_FORCE_LOCAL=1`.

## 2. Миграции на пустой БД

```powershell
& $dotnet ef database update --project src/PracticeManager.Staff.Infrastructure --startup-project src/PracticeManager.Staff.Api --connection 'Host=localhost;Port=5432;Database=staff_verify_empty;Username=postgres;Password=postgres'
& $dotnet ef migrations list --project src/PracticeManager.Staff.Infrastructure --startup-project src/PracticeManager.Staff.Api --no-build
```

`HostAbortedException` из design-time host безвредна. Временную БД удалите после проверки.

## 3. Рантайм

Запустите API на `http://localhost:5081` и проверьте:

- `/health` → `200`, `/ready` → `200`, `/swagger` → `200`, `/openapi.json` → `200`.
- `smoke.ps1` → `FAILURES=0`; `errors.ps1` → `ERROR_PATH_FAILURES=0`.
- `401` возвращает `application/problem+json`, `429` содержит `Retry-After` и `X-Trace-Id`.
- Teacher не видит чужие практики (`404`) и не может создавать практики/договоры (`403`).

## 4. Документы и таблицы

- `dotnet run --project tools/PracticeManager.Staff.Tools -- verify` — ноль замечаний.
- `ContractTests` проверяет DOCX: 3 секции, средняя ландшафтная, отсутствие `{{`, версии 1 и 2 байт-идентичны для первой версии.
- `ExcelServiceTests` проверяет жирную шапку, автофильтр, заморозку, формат дат и числовые values.
- Не генерируйте characteristic/report/diary/individual-plan/приказ/график/аттестационный лист.

## 5. Статика и документация

- Поиск маркеров незавершённого кода (регистрочувствительно) — пусто.
- В конфигурации только development-заглушки секретов; `.env` и ключи игнорируются.
- `docs/source/` содержит только `README.md` как неигнорируемый файл; sample DOCX не коммитятся.
- `docs/openapi.json` соответствует запущенному API; `docs/acceptance.md` обновлён.

Ограничения среды фиксируйте честно: Docker, Word/LibreOffice и Git-история могут быть недоступны — это не повод выдавать source-only доказательства за рантайм.
