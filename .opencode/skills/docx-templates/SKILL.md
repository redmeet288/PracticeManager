---
name: DOCX Templates
description: Create, validate and render DOCX templates with {{placeholders}} for the staff practice portal using OpenXML only
---

# DOCX template workflow

1. Работайте только с утверждёнными шаблонами `templates/contract.docx` и `templates/direction.docx`. Не пересобирайте вёрстку с нуля и не заменяйте DOCX на HTML/PDF.
2. Сохраняйте размер страницы, поля, стили, шрифты, колонтитулы, секции и существующие поля `PAGE`.
3. Заменяйте только переменный текст на токены `{{snake_case}}`; фиксированный юридический текст не трогайте.
4. Один токен — в одном абзаце. Рендер (`DocxEditor.ReplaceTokens`) должен обрабатывать токены, разрезанные между runs, включая корневой `Paragraph`.
5. Повторяющиеся строки таблицы задавайте блоком `{{#block}}` — строка шаблона — `{{/block}}`. Вложенные блоки, макросы, отслеживаемые изменения, комментарии и внешние ссылки запрещены.
6. Манифест `<name>.json` содержит `code`, `document type`, `version`, `tokens`, `blocks`, `sections`, `SHA-256`.
7. Договор: 3 секции, средняя — ландшафтная. Направление: 1 portrait-секция.
8. Генерация разрешена только для `contract` и `direction`. Никогда не создавайте `characteristic`, `report`, `diary`, `individual-plan`, приказ, график и аттестационный лист.
9. Проверка: `dotnet run --project tools/PracticeManager.Staff.Tools -- verify` — ноль незаполненных `{{`, число секций совпадает с манифестом.
10. Открытие в Word/LibreOffice делается вручную на машине с офисным пакетом; в CI достаточно OpenXML-проверки `ContractTests`.

Полный словарь токенов — `references/placeholders.md`. Реализация — `DocxRenderer`, `DocxEditor` в `src/PracticeManager.Staff.Infrastructure/Documents/`.
