---
name: EF Core PostgreSQL
description: Work with the shared practice_portal schema, migrations, snake_case mappings, xmin, jsonb, CHECK constraints, indexes, seed and transactions
---

# EF Core / PostgreSQL

Используйте при изменении модели, конфигураций, миграций, запросов и seed-данных.

## Владение схемой

- Staff-сервис — единственный владелец схемы и миграций. Студенческий сервис не запускает `Migrate()`, `EnsureCreated()` и свой seed.
- База `practice_portal`, schema `public`, PostgreSQL 16. Одна таблица `__EFMigrationsHistory`.
- Никогда не переименовывайте и не удаляйте колонки, используемые другим сервисом. Новые поля добавляйте nullable.
- Канонические имена tables/columns фиксированы в `docs/integration/student-service.md`.

## Соглашения модели

- `Guid` PK, `DateOnly` для `date`, `DateTimeOffset` для `timestamptz`, `string` для `jsonb`.
- `UseSnakeCaseNamingConvention()` + явные `ToTable("...")`/`HasColumnName("...")` где нужно.
- Перечисления хранятся строками (`HasConversion<string>()`), значения camelCase, CHECK-ограничения с теми же значениями.
- `ReviewDecision.@return` сериализуется в `"return"`.
- Concurrency: `xmin` как token; конфликт → `409`.
- Индексы по внешним ключам и часто фильтруемым полям (`status`, `practice_id`, `participant_id`, `date`).

## Миграции и seed

```powershell
dotnet tool restore
dotnet ef migrations add <Name> --project src/PracticeManager.Staff.Infrastructure --startup-project src/PracticeManager.Staff.Api
dotnet ef database update --project src/PracticeManager.Staff.Infrastructure --startup-project src/PracticeManager.Staff.Api
```

- Проверяйте миграцию на пустой временной БД перед влитием; не применяйте её к общей демо-базе вслепую.
- `DemoDataSeeder` пропускает seed, если `Users` не пусто. Детерминированные GUID вида `00000000-0000-0000-0000-0000000000NN`.
- Seed-пароли — только development-заглушки; реальные секреты задаются окружением.

## Транзакции и аудит

- Изменения статусов и связанных строк выполняйте в одной транзакции.
- `AuditInterceptor` пишет `audit_logs` со старыми/новыми JSON, IP, UserAgent и TraceId.
- teacher-scoping реализован в сервисах: никогда не возвращайте чужую практику через прямой `DbSet.Find`.
