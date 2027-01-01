> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/clinical-events.md`](../../../docs/dev/clinical-events.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **99,0%**).

# Health Assistant — Клинические события и health journey

Health Assistant отслеживает **клинические события** — долгосрочные health journey с несколькими визитами, длящиеся дни, месяцы или годы. Беременность, цикл хронической боли, послеоперационное восстановление, длительный приём медикаментов: каждое из них — одна строка `ClinicalEvent`, агрегирующая связанные осмотры, наблюдения, анатомические ссылки и дискретные эпизоды в единую навигируемую временную шкалу. Этот документ является каноническим справочником по формату JSON для сидирования, полям шаблона типа (`schedule_kind`, `metadata_schema`, шаблоны health journey), системе категорий и способам локализации.

Клинические события — это FHIR-ресурсы `Condition` (доступные через фасад `/fhir/R4/Condition`) — см. [FHIR_R4_FACADE.md](../../../docs/dev/fhir-r4-facade.md). REST-эндпоинты для создания / обновления / получения списка — см. [API.md](../../../docs/dev/api.md).

## 1. Двухуровневая модель

| Слой | Таблица | Содержимое | Примеры |
|---|---|---|---|
| **Шаблон типа** | `clinical_event_types` | *Вид* health journey — имя, подсказка для рендеринга, схема динамических полей, шаблон health journey. Не зависит от тенанта; часть каталога по умолчанию, устанавливаемого администратором. | "Pregnancy", "Pain Episode", "Surgical Recovery" |
| **Экземпляр** | `clinical_events` | Конкретная health journey пациента — заголовок, даты начала/решения, статус, заполненные динамические поля, связанные ссылки на осмотры/наблюдения. Привязан к тенанту и пациенту. | "Third Pregnancy (2026)", "Chronic Lower Back Pain" |

Тип объявляет контракт; экземпляр его заполняет. `metadata_schema` типа определяет поля формы, которые пользователь заполняет при создании экземпляра данного типа.

## 2. JSON сидирования — обёртка и пример

Каждый тип — это строка в пакете репозитория сидирования `items/clinical_event_types/clinical_event_types.json`. Файл использует стандартную обёртку `{metadata, items}`, которую потребляет `SeedService.seed_clinical_event_types` при установке каталога по умолчанию (или при применении импортированного пакета) — пайплайн загрузки никогда не применяет её (см. [INSTALL.md § First-run seeding & catalogs](../../../docs/user/install.md#first-run-seeding--catalogs) и [SEEDING_AND_DEMOS.md](../../../docs/dev/seeding-and-demos.md)).

```json
{
  "metadata": {
    "version": "3.1.0",
    "source": "Health Assistant",
    "last_updated": "2026-07-20",
    "schema_note": "Field descriptors use the typed MetadataFieldType/CatalogType enums. schedule_kind values: state | range | recurring | point."
  },
  "items": [
    {
      "slug": "pregnancy",
      "name": "Pregnancy",
      "category_slug": "reproductive-health",
      "description": "Monitor pregnancy milestones, LMP, and estimated due date.",
      "icon": { "type": "lucide", "value": "Baby" },
      "color": "#ec4899",
      "schedule_kind": "state",
      "metadata_schema": {
        "fields": [
          { "name": "lmp",    "label": "LMP Date",         "type": "date",   "required": false },
          { "name": "edd",    "label": "EDD Date",         "type": "date",   "required": false },
          { "name": "trimester", "label": "Current Trimester", "type": "number", "required": false }
        ]
      }
    }
  ]
}
```

Загрузчик сидирования **идемпотентен** — повторные запуски выполняют upsert по `slug`. Изменение поля и перезапуск приводят к согласованию существующих строк; сидирование никогда ничего не удаляет.

## 3. Поля верхнего уровня

| Поле | Тип | Обязательное | Примечания |
|---|---|---|---|
| `slug` | string | да | Стабильный идентификатор в kebab-case (`pregnancy`, `pain-episode`). Глобально уникален. Используется как суффикс ключа i18n. |
| `name` | string | да | Отображаемое имя. Английский источник — локализации находятся на фронтенде (см. *Localization*). |
| `category_slug` | string | да | Slug родительской концепции `event_category` (см. *Category system*). При отсутствии подставляется `general-event`; каждый тип должен принадлежать к категории. |
| `description` | string | нет | Описание на английском (источник). Отображается в селекторе типов + панели выбранного типа. Локализации находятся на фронтенде (см. *Localization*). |
| `icon` | object | нет | `{type: "lucide", value: "<IconName>"}`. Фронтенд сопоставляет известные slug со специфическими иконками в `EventTypeCard.tsx` — добавление новой иконки требует ветки `case` в этом switch. |
| `color` | string | нет | Цвет в hex-формате (`#ec4899`), используемый для акцента типа в карточках, чипах и панели выбранного типа. |
| `schedule_kind` | enum | да | Способ отрисовки события в календаре (§4). |
| `metadata_schema` | object | нет | Динамические поля формы (§5). |
| `default_duration_days` | integer | нет | Подсказка для journey-template — типичная длительность для типа. Отображается через insights endpoint. |
| `phases` | array | нет | Фазы journey-template (§6). |
| `milestones` | array | нет | Вехи journey-template (§6). |
| `severity_scale` | object | нет | Конфигурация severity для journey-template (§6). |

> **Модель идентичности:** slug — стабильный ключ соединения; `name` — изменяемое отображаемое имя. Взаимоссылки между файлами сидирования используют slug (например, `category_slug` ссылается на slug концепции в `concepts.json`).

## 4. `schedule_kind` — отрисовка в календаре

Обязательное. Объявляет, как экземпляры этого типа должны отображаться на поверхностях календаря/расписания. Соответствует `backend/app/models/enums.py:ScheduleKind`.

| Значение | Поведение в календаре | Примеры типов |
|---|---|---|
| `state` | Одна карточка на дату начала. **Никогда не расширяется по дням.** Активные состояния отображаются на каждый покрываемый день через пилюлю ячейки дня + панель деталей дня. Отметьте как Resolved, чтобы зафиксировать дату окончания и отслеживать общую длительность. | Pregnancy, Pain Episode, Dental, Vision |
| `range` | Одна карточка на дату начала с полем `endDate` (из `resolved_date`). Ограниченный эпизод по определению — дата окончания всегда видна в форме. | Flare-up, Surgical Recovery, Aesthetic |
| `recurring` | Расширяется по дням на основе `event_metadata.frequency` (ежедневно / еженедельно / ежемесячно). Блок повторения всегда виден в форме для этого типа. Отметьте как Resolved, чтобы прекратить генерацию вхождений. | Routine Maintenance |
| `point` | Однодневное событие — одна карточка на дату, поле даты окончания не отображается. | Acute Accident |

### Значения по умолчанию на уровне столбца

- `schedule_kind` по умолчанию равно `state` (безопасная отрисовка «без подневного расширения») на уровне БД. Загрузчик сидирования также подставляет `state`, если запись сидирования не содержит это поле — но каждый поставляемый сид его объявляет.
- `category_concept_id` — NOT NULL с `ondelete="RESTRICT"`. Загрузчик сидирования подставляет системную концепцию `general-event`, если запись сидирования не содержит `category_slug`.

## 5. `metadata_schema` — динамические поля формы

`ClinicalEventType` может объявлять типизированный набор дополнительных полей, которые пользователь заполняет при создании экземпляра. Фронтенд рендерит их динамически через `DynamicMetadataForm`. Схема валидируется через `app/schemas/clinical_event.py:MetadataSchema` (Pydantic) при создании/обновлении — некорректная запись сидирования вызывает исключение, а не молча рендерит пустоту.

### Структура

```json
"metadata_schema": {
  "fields": [
    {
      "name": "lmp",
      "label": "LMP Date",
      "type": "date",
      "required": false,
      "placeholder": "YYYY-MM-DD"
    }
  ]
}
```

В `fields` должно быть как минимум одна запись, а значения `name` полей должны быть уникальными в рамках схемы.

### Значения `MetadataFieldType`

| Значение | Рендерится как | Дополнительные поля |
|---|---|---|
| `text` | Текстовое поле ввода | `placeholder` |
| `number` | Числовое поле ввода | `placeholder`, `min`, `max` |
| `date` | `DatePicker` | — |
| `boolean` | Переключатель | — |
| `catalog-select` | Выбор элемента каталога — поиск в другом каталоге Health Assistant | `catalogs` (обязательно), `multi`, `concept_kind`, `relation` |

### `catalog-select` — подробности

Поле `catalog-select` позволяет форме выбирать элементы из другого каталога (анатомия, биомаркеры, препараты и т. д.). Оно объявляет, какие каталоги допустимо искать, и как выбранный элемент связан с событием.

```json
{
  "name": "affected_region",
  "label": "Affected body region",
  "type": "catalog-select",
  "catalogs": ["anatomy"],
  "multi": true,
  "relation": "primary_site"
}
```

| Поле | Обязательное | Значения |
|---|---|---|
| `catalogs` | **да** (непустой список) | `biomarker`, `medication`, `allergy`, `anatomy`, `vaccine`, `concept` (отражает enum `CatalogType`) |
| `multi` | нет (по умолчанию `false`) | Одиночный или множественный выбор. |
| `concept_kind` | нет | Действительно только при `catalogs == ["concept"]`. Сужает до одного ConceptKind (например, `event_category`, `examination_category`, `specialty`). |
| `relation` | нет | Как выбранный элемент связан с событием: `primary_site`, `radiates_to`, `referred_to`, `monitors`, `treats`, `indicates` (отражает enum `CatalogRelationType`). |

**Правила валидации** (принудительно выполняются схемой Pydantic):
- Поле `catalog-select` должно объявлять непустой список `catalogs`.
- `concept_kind` может быть задан только при `catalogs == ["concept"]` — фильтр по kind бессмысленен для других каталогов.
- Непринадлежащие каталогу типы полей (`text`, `number` и т. д.) молча игнорируют `catalogs` / `relation` / `multi` — это не ошибки, а просто no-op (позволяет записи сидирования содержать безвредные значения по умолчанию без вызова исключения).

## 6. Шаблоны health journey (необязательно)

Три необязательных поля объявляют «шаблон health journey», который обеспечивает работу эндпоинта insights (`GET /clinical-events/{id}/insights`):

- **`default_duration_days`** — типичная длительность для данного типа. Эндпоинт insights использует это значение для вычисления флагов «превышена ли ожидаемая длительность?».
- **`phases`** — массив дескрипторов фаз. Каждая фаза имеет имя + временное окно относительно начала. Передаётся через эндпоинт insights как `current_phase`.
- **`milestones`** — массив дескрипторов вех. Каждая веха имеет имя + ожидаемое смещение от начала. Передаётся как `upcoming_milestones` + `overdue_milestones`.
- **`severity_scale`** — настраивает слайдер тяжести для эпизодов данного типа. Числовой или категориальный.

Эти значения читаются в `clinical_event_service.get_event_insights`. Они не влияют на рендеринг — только на аналитику.

## 7. Система категорий — концепты `event_category`

Каждый `ClinicalEventType` относится ровно к одной **категории** — `Concept` вида `event_category` (см. [TAXONOMY.md](../../../docs/dev/taxonomy.md)). Категории сидируются в пакете сидов репозитория, файл `items/concepts/concepts.json`:

```json
{
  "slug": "reproductive-health",
  "name": "Reproductive Health",
  "color": "#ec4899",
  "icon": { "type": "lucide", "value": "baby" },
  "kinds": ["event_category"]
}
```

### Встроенные категории

| Slug | Название | Типы |
|---|---|---|
| `reproductive-health` | Репродуктивное здоровье | Беременность |
| `acute-chronic` | Острые и хронические | Эпизод боли, Обострение хронического, Острый несчастный случай |
| `specialized-care` | Специализированная помощь | Послеоперационное восстановление, Стоматологическое лечение, Зрение и офтальмология, Эстетика и кожа |
| `routine-wellness` | Регулярное и оздоровление | Регулярное обслуживание |
| `general-event` | Общие | *(системный fallback — типы, не относящиеся к более узкой специализации)* |

### Добавление новой категории

1. Добавьте запись концепта в `items/concepts/concepts.json` пакета с `"kinds": ["event_category"]` и уникальным `slug`.
2. Добавьте slug в блок `case` в `frontend/src/components/events/EventTypeCard.tsx:getEventIcon`, чтобы в пикере отображалась иконка.
3. Добавьте переводы фронтенда по ключам `events.category.{slug}.{name,description}` в `frontend/src/locales/en.json` и во все поставляемые файлы локалей (см. *Локализация*).
4. Перезапустите — загрузчик сидов синхронизирует новый концепт, и типы смогут ссылаться на него через `category_slug`.

Категория `general-event` **всегда присутствует** (сидируется через `concepts.json` + защитно вставляется миграцией `p8e5f6g7h8i9` при создании новой БД). Она служит целью обратного заполнения (NOT-NULL backfill) для типов, у которых в сиде отсутствует `category_slug`. Вам редко придётся назначать тип в эту категорию — каждый встроенный тип относится к одной из четырёх предметных категорий выше.

## 8. Локализация (i18n)

Сид хранит **исходные строки на английском** (`name`, `description` для типов и категорий). Фронтенд переводит их в момент отображения через два i18n-пространства с ключами по slug в каждом поставляемом файле локали (`frontend/src/locales/{en,el,es,de,fr,zh-Hans}.json`):

```
events.type.{slug}.name           → "Pregnancy" / "Εγκυμοσύνη"
events.type.{slug}.description    → "Monitor pregnancy milestones..." / "Пαρακολούθηση οροσημείων εγκυμοσύνης..."
events.category.{slug}.name       → "Reproductive Health" / "Αναπαραγωγική Υγεία"
events.category.{slug}.description → "Pregnancy, fertility, and..." / "Εγκυμοσύνη, γονιμότητα και..."
```

**Поведение при отсутствии перевода:** каждая точка отображения вызывает `t(`events.type.${slug}.name`, type.name)` — второй аргумент является fallback. Пользовательский тип, созданный тенантом, у которого slug отсутствует в i18n-файлах, отобразит «сырые» `name`/`description` из бэкенда, а не сломается. Локализация **постепенная** — вам не обязательно поставлять переводы для каждого пользовательского типа.

**Поиск на нескольких языках:** поиск в пикере типов (`buildSearchableIndex` в `frontend/src/utils/clinicalEventSearch.ts`) сопоставляет **и** исходные английские строки, **и** переводы текущей локали. Пользователь из Греции найдёт «Pregnancy», введя `pregnancy` или `εγκυμοσύνη`; пользователь из Китая — введя `怀孕`.

## 9. Вхождения (эпизоды в определённый момент времени)

Помимо полей формы, управляемых типом, некоторые типы (Эпизод боли, Обострение) поддерживают дискретные **вхождения** — эпизоды в определённый момент времени, вложенные в родительское событие. Каждое вхождение содержит:

- `date` + `time` — когда это произошло
- `intensity` — шкала 1–10 (рендерится через `ScaleSlider`)
- `location` — ссылка на анатомию (рендерится через `CatalogField` с `allowedTypes={['anatomy']}`)
- `notes` — свободный текст

Вхождения генерируются как события `kind='point'` на свои даты (в дополнение к рендерингу `state`/`range` родительского события). Они хранятся в выделенной таблице `clinical_event_occurrences` (`ClinicalEventOccurrence` в `backend/app/models/clinical_event.py`); `ClinicalEvent._serialize_occurrences()` сначала читает из этой таблицы и обращается к устаревшей JSONB-колонке `occurrences` в строке события только тогда, когда связь не загружена. Форма управляет доступом к разделу отслеживания вхождений по slug типа (`pain-episode` / `flare-up`).

## 10. Примеры — 9 встроенных типов

| Slug | Category | Kind | Ключевые поля метаданных |
|---|---|---|---|
| `pregnancy` | reproductive-health | state | LMP Date, EDD Date, Current Trimester |
| `pain-episode` | acute-chronic | state | *(поддерживает отслеживание эпизодов)* |
| `flare-up` | acute-chronic | range | *(поддерживает отслеживание эпизодов)* |
| `accident` | acute-chronic | point | *(одноразовое событие)* |
| `surgical-recovery` | specialized-care | range | |
| `dental` | specialized-care | state | |
| `vision` | specialized-care | state | |
| `aesthetic` | specialized-care | range | |
| `maintenance` | routine-wellness | recurring | *(блок повторения: еженедельно/ежемесячно)* |

Полный JSON любого из этих типов можно найти в `items/clinical_event_types/clinical_event_types.json` пакета.

## 11. Добавление нового типа — чек-лист

1. **Выберите slug** — kebab-case, уникальный среди всех типов.
2. **Выберите категорию** — один из встроенных slug `event_category` (§7), либо сначала добавьте новую категорию.
3. **Выберите `schedule_kind`** в соответствии с желаемым поведением в календаре (§4).
4. **Объявите `metadata_schema`**, если типу нужны пользовательские поля формы (§5). В противном случае опустите.
5. **Добавьте запись типа** в `items/clinical_event_types/clinical_event_types.json` пакета.
6. **Добавьте slug в `getEventIcon`** в `frontend/src/components/events/EventTypeCard.tsx`, чтобы в пикере отображалась иконка.
7. **Добавьте переводы** в `events.type.{slug}.{name,description}` в обоих файлах `en/common.json` и `el/common.json` (см. *Локализация*). Необязательно, но рекомендуется.
8. **Перезапустите** — `SeedService.seed_clinical_event_types` синхронизирует новую запись.

## 12. Эндпоинты (сводка)

Полный REST-контракт описан в [API.md](../../../docs/dev/api.md). Ключевые эндпоинты:

| Method | Path | Назначение |
|---|---|---|
| `GET` | `/api/v1/clinical-events/types` | Список всех типов событий (используется пикером формы). |
| `POST` | `/api/v1/clinical-events/types` | Создание типа (админ). Тело запроса валидируется по `ClinicalEventTypeBase` — `schedule_kind` и `category_concept_id` обязательны. |
| `GET` | `/api/v1/clinical-events` | Список событий. Поддерживает фильтры `patient_id`, `examination_id`, `active_on`, `onset_on`, `date_range`. |
| `POST` | `/api/v1/clinical-events` | Создание экземпляра события. |
| `GET` | `/api/v1/clinical-events/{id}` | Чтение одного события (с type_details, examinations, observations, anatomy_links). |
| `POST` | `/api/v1/clinical-events/{id}/occurrences` | Добавление дискретного вхождения (§9). |
| `POST` | `/api/v1/clinical-events/{id}/link-anatomy` | Связывание анатомической структуры с типом отношения. |
| `GET` | `/api/v1/clinical-events/{id}/insights` | Аналитика journey-шаблона (§6). |

## См. также

- [ARCHITECTURE.md](../../../docs/dev/architecture.md) — как клинические события вписываются в общую модель данных.
- [SEEDING_AND_DEMOS.md](../../../docs/dev/seeding-and-demos.md) — конвейер сидирования (clinical_event_types — этап 5).
- [TAXONOMY.md](../../../docs/dev/taxonomy.md) — система концептов и рёбер, частью которой являются категории.
- [API.md](../../../docs/dev/api.md) — полное справочное руководство по REST API.
- [FHIR_R4_FACADE.md](../../../docs/dev/fhir-r4-facade.md) — клинические события представлены как ресурсы FHIR `Condition`.
