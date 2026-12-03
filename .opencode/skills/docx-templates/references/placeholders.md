# Словарь токенов DOCX

Источник истины — манифесты `templates/contract.json` и `templates/direction.json`. Значения подставляет `ContractService` / `DirectionService` через `DocxRenderer`. Неизвестный токен приводит к `422`.

## Общие токены

| Токен | Источник |
|---|---|
| `college_full_name`, `college_legal_address`, `college_actual_address`, `college_phone`, `college_email` | `college_settings` |
| `college_director_position`, `college_director_position_genitive`, `college_director_full_name`, `college_director_name_genitive`, `college_director_short_name`, `college_director_authority`, `college_director_acting_form` | `college_settings` |
| `year`, `city` | текущая дата / настройки |
| `organization_full_name`, `organization_legal_address`, `organization_inn`, `organization_kpp`, `organization_ogrn`, `organization_okpo`, `organization_okved`, `organization_postal_address`, `organization_phone`, `organization_email` | `organizations` |
| `organization_contact_person`, `organization_contact_person_position`, `organization_contact_person_phone` | `organizations` |
| `organization_director_position`, `organization_director_position_genitive`, `organization_director_full_name`, `organization_director_name_genitive`, `organization_director_short_name`, `organization_director_authority`, `organization_director_acting_form` | `organizations` |
| `organization_name_quoted`, `organization_legal_form_genitive` | производные от названия и формы организации |

## Договор

| Токен | Источник |
|---|---|
| `contract_number`, `contract_date`, `contract_date_long`, `contract_valid_from`, `contract_valid_to` | `contracts` |
| `program_level`, `program_kind`, `program_code`, `program_name`, `qualification` | `contracts` |

Блоки:

- `component_rows` — по строке на практику (`curriculum_practices` / `practices`): модуль, вид, название, семестр, часы.
- `premises_rows` — по строке на помещение (`contract_premises`): `name`, `address`.

## Направление

| Токен | Источник |
|---|---|
| `direction_number`, `direction_date`, `date_start`, `date_end` | параметры запроса / практика |
| `student_dative_full_name`, `student_genitive_full_name`, `student_group`, `student_course` | `students`, `student_groups` |
| `specialty_code`, `specialty_name`, `education_form` | `specialties`, `student_groups` |
| `practice_name`, `practice_type`, `professional_module`, `practice_hours` | `practices` |
| `organization_supervisor_full_name`, `organization_supervisor_position` | `practice_participants` |
| `college_supervisor_full_name`, `college_supervisor_position`, `college_supervisor_short_name` | `teachers` |

Блоков нет; секция одна, портретная.

## Правила подстановки

- Даты: `dd.MM.yyyy` для коротких, LongDate для `contract_date_long`.
- Отсутствующие значения — пустая строка, но токен не должен остаться в документе.
- Строки с `{{` после рендера — ошибка `422` «В результате генерации документа остались незаполненные токены».
- Рендер меняет только текст; разметку и секции сохраняет `DocxEditor`.
