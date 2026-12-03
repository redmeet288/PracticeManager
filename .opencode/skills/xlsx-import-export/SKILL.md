---
name: XLSX import and export
description: Work with ClosedXML curriculum import templates, preview to confirm flow, styled exports, autofilter and row-level errors
---

# XLSX import / export

Используйте при изменении `ExcelService`, `CurriculumService`, отчётов XLSX и шаблона `templates/curriculum-import.xlsx`.

## Импорт учебного плана

1. Шаблон создаётся командой `dotnet run --project tools/PracticeManager.Staff.Tools -- curriculum-template` и коммитится в `templates/`.
2. Заголовки: `№`, `Профессиональный модуль`, `Вид практики`, `Наименование практики`, `Семестр`, `Курс`, `Часы`, `Дата начала`, `Дата окончания`. Парсер игнорирует лишние колонки.
3. Загрузка — multipart `file`. `POST /curriculum-plans/import/preview` возвращает строки с `rowNumber`, `professionalModule`, `practiceType`, `name`, `semester`, `course`, `hours`, `plannedStart`, `plannedEnd`, `errors`, `warnings`.
4. Строки с `errors` не применяются: подтверждение отвечает `422` «Исправьте ошибки в строках импорта». Ошибки привязаны к номеру строки (например, ключ `row3`).
5. `POST /curriculum-plans/{id}/import/confirm` сначала удаляет старые строки плана, затем добавляет подготовленные — повторное подтверждение не создаёт дубли.
6. Практика из строки плана наследует модуль, вид, часы, семестр, курс и даты.

## Экспорт отчётов

- `GET /api/v1/reports/{report}/export` возвращает XLSX; `report` — `practices`, `students`, `documents`, `organizations`, `summary`.
- JSON и XLSX строятся из одного набора scoped-строк в `ReportService`.
- Обязательные элементы оформления: жирная шапка, `FreezeRows(1)`, автофильтр на диапазоне данных, формат дат `dd.MM.yyyy`, числовые ячейки — числа, подпись листа из названия отчёта.
- `ExcelServiceTests` проверяет шапку, тип значения, автофильтр, формат даты и footer.

## Лимиты и ошибки

- Импорт `.xlsx` до 10 МБ, сигнатура проверяется по первым байтам; несовпадение → `415`, превышение → `413`.
- Teacher не может импортировать → `403`.
- Все пользовательские сообщения об ошибках импорта — на русском языке.
