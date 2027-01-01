> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/ontology-catalog.md`](../../../docs/dev/ontology-catalog.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **99,8%**).

# Каталог клинической онтологии

Платформа Health Assistant использует динамическую клиническую онтологию на основе JSON. Это позволяет системным администраторам массово импортировать стандартные медицинские определения (например, биомаркеры LOINC и стандартные единицы измерения) без изменения кода основного приложения.

Каталоги можно импортировать через интерфейс **System Administration -> Clinical Ontology**, указав URL JSON-файла (например, raw-URL GitHub) или загрузив файл `.json` напрямую.

> Определения биомаркеров, каталоги медикаментов, аллергий, вакцин, анатомии и концептов объединены под декларативным `CatalogRegistry` (`app/catalogs/`) с единым контрактом CRUD / доступ по уровням scope / поиска / FHIR / рёбер, доступным через мета-слой `/catalogs/{type}`, единым поиском (`GET /catalogs/search`) и междоменным графом знаний (`GET /catalogs/{type}/{id}/relations`). См. [ARCHITECTURE.md § Catalog Registry](../../../docs/dev/architecture.md#catalog-registry--cross-domain-knowledge-graph-appcatalogs) и [API.md § Catalogs & Search](../../../docs/dev/api.md). Описанный ниже процесс импорта остаётся основным путём для массового импорта определений биомаркеров LOINC.

## Карта кода

Каждое утверждение на этой странице, называющее конкретное поведение, должно быть прослеживаемо до символа, его реализующего. Якорями служат символы, а не номера строк: имя функции переживает рефакторинг, номер строки — нет. Таблица проверяется тестом `backend/tests/test_docs_anchors.py` — переименование, оставляющее эту страницу устаревшей, приводит к падению тестового набора.

| Этап | Входной символ | Модуль |
|---|---|---|
| Единый контракт чтения на каталог | `CatalogRegistry` | `backend/app/catalogs/registry.py` |
| Scope, производный от роли вызывающего | `CatalogAccessPolicy.create_scope` | `backend/app/catalogs/policy.py` |
| Единый путь записи — создание биомаркера | `create_biomarker` | `backend/app/services/catalog/catalog_write_service.py` |
| Серверное вычисление slug | `_derive_slug` | `backend/app/services/catalog/catalog_write_service.py` |
| Типизированный `409` при нарушении ограничения | `_translate_integrity` | `backend/app/services/catalog/catalog_write_service.py` |
| Снимок журнала аудита записи | `_audit_snapshot` | `backend/app/services/catalog/catalog_write_service.py` |
| Разрешение `class_concept_slug` | `_resolve_class_concept` | `backend/app/services/catalog/catalog_write_service.py` |
| Импорт JSON-каталога | `import_catalog` | `backend/app/services/catalog/catalog_import_service.py` |
| Upsert импортированных `allowed_states` | `_upsert_allowed_states` | `backend/app/services/catalog/catalog_import_service.py` |
| Upsert импортированных референсных диапазонов | `_upsert_reference_ranges` | `backend/app/services/catalog/catalog_import_service.py` |
| Предложения каталога от агента / HITL | `apply_proposal` | `backend/app/services/catalog/catalog_proposal_service.py` |
| Каскад маппинга code → name → slug | `map_observations_to_biomarkers` | `backend/app/services/fhir/fhir_service.py` |
| Ретроспективный ремэппинг | `remap_observations` | `backend/app/api/v1/endpoints/biomarkers.py` |
| Фильтры поиска FHIR | `_build_resource_filter` | `backend/app/facade/crud.py` |
| Черновик определения медикамента ИИ | `define_medication` | `backend/app/ai/assistance/definitions.py` |
| Поверхность создания в диалоге просмотра | `CatalogItemPicker` | `frontend/src/components/catalog/CatalogItemPicker.tsx` |

## Единый контракт записи на каталог (записи)

Каждый тип каталога имеет ровно **один** путь записи: типизированные Pydantic-схемы create/update (``extra="forbid"``) + одна сервисная функция на операцию в `app/services/catalog/catalog_write_service.py`. Оба входа диспетчеризуются в неё — универсальные маршруты `POST/PUT/DELETE /catalogs/{type}` (валидация сырого тела по схеме дескриптора, затем вызов сервиса через адаптер) и доменные маршруты (`POST /medications/catalog`, `POST /biomarkers/`, `POST /concepts`, `POST /anatomy`, ...), которые являются тонкими: валидация → вызов того же сервиса → модель ответа. Ни одно поле никогда не отбрасывается молча.

Правила контракта:

- **Неизвестные / системные поля отклоняются с `422`, а не игнорируются:** `scope`, `tenant_id`, `created_by`, `seed_key`, `id` и временные метки отсутствуют в любой схеме записи. `seed_key` (неизменяемый естественный ключ) — только для ответа: он записывается при сидировании/импорте, никогда — клиентами API.
- **`coding_system` + `code` доступны для записи** в medication/allergy (и присутствуют в biomarker/vaccine/concept, где соответствующие столбцы существуют).
- **Scope выводится из роли вызывающего** (SYSTEM_ADMIN→system, ADMIN/MANAGER→tenant, USER→user); concepts следуют RBAC курируемой таксономии `ConceptService` (USER — только чтение, глобальные — только SYSTEM_ADMIN).
- **Конфликты — типизированные `409`** (`{"code": "catalog_conflict", "field": ...}`): дубликат `(coding_system, code)` (medication/allergy, в пределах scope тенанта), дубликат производного slug (vaccine, в пределах scope тенанта), дубликат slug концепта. Сервисы транслируют `IntegrityError` после отката — нарушение ограничения никогда не проявляется как 500.
- **Серверные производные значения:** slug вакцины выводится из названия (клиенты никогда не отправляют его — ключ `slug` → 422); slug биомаркера может быть опущен — сервис выводит его из названия тем же способом (детерминированно, уникально в пределах scope тенанта через авто-суффикс), а явно указанный slug сохраняется (дубликат → 409), поэтому предзаполненные диалоги никогда не отправляют его; `preferred_unit_symbol` биомаркера → id единицы (неизвестный символ → 400), а `class_concept_slug` → концепт `biomarker_class` в scope тенанта (явный `class_concept_id` имеет приоритет, неразрешимый slug — это 400); `class_concept_slug` anatomy → концепт `anatomy_class` (только system + тенант вызывающего, чтобы один тенант никогда не затенял разрешение другого); референсные диапазоны и `allowed_states` сохраняются при создании.
- **Владение имеет ровно одно представление:** `scope` (`system`/`tenant`/`user`) + `tenant_id` (+ `created_by` для строк user). Прежний булев `is_custom` был производным дубликатом и удалён из каждого ответа и фильтра каталога (переключатель «Только кастомные» в UI каталогов читает `scope`).
- **Связи vaccine → disease — это строки графа, а не поле:** читаемые ссылки `target_diseases` из `vaccines.json` материализуются как одобренные строки `PREVENTS` в `concept_edges` (миграция `0012` удалила столбец JSONB); правки идут через API граф-связей (`POST /concept-edges`, `edge_endpoint_type=immunization`), никогда — через поле записи вакцины.
- **Каждая запись фиксируется в журнале аудита** (`catalog_audit_log`), независимо от того, через какой вход она прошла; полная сериализованная строка — те же ключи, что возвращают read-эндпоинты, включая вычисляемые поля (`class_concept_slug`, `preferred_unit_symbol`, `allowed_states`, коды, `seed_key`) — возвращается из create, update и promote.

## Одна поверхность ручного определения (диалог просмотра)

Пользователи создают определения каталога из **диалога просмотра каталога**, а не из форм записей: каждый пикер, подкреплённый каталогом (`CatalogItemPicker`), может включить действие **New \<type\>** в заголовке списка просмотра (поля одного типа, режим одиночного выбора, вид списка). Открывается один общий диалог создания на каждый тип — medication, allergy, vaccine и биомаркер — построенный на тех же формах реестра, что использует рабочее пространство администратора, и пишущий через общий контракт `POST /catalogs/{type}`, описанный выше. Диалог никогда не отправляет `slug`/`seed_key` (идентификатор, управляемый сервером — бэкенд выводит slug биомаркера из имени, если в payload он отсутствует, а форма отображает поле slug в заблокированном состоянии, чтобы правка, которая была бы молча отброшена, не могла произойти); после создания он согласует стратифицированные референсные диапазоны биомаркера (`POST /biomarkers/{id}/reference-ranges/...` sync) и сохраняет ссылки графа (`POST /concept-edges` batch, `src_type` из `edge_endpoint_type` дескриптора типа), затем выбирает новый элемент в пикере.

Формы записей (рецепты, аллергии, вакцинации, измерения биомаркеров) только **выбирают существующие** элементы каталога — нет встроенной панели создания нового, и при отправке записи строка каталога не создаётся. Созданное определение переиспользуемо и видимо для всей медицинской записи (тенант), даже если ограничено своим создателем (строки с `scope=user` остаются видимыми для тенанта). Определения medication предлагают AI-ассистента (`define_medication`), который черновиком заполняет description/indications/dosage/contraindications/side effects для проверки; для allergy или биомаркера такой ассистент намеренно отсутствует.

## JSON Schema Structure

Корень JSON-файла должен содержать три основных массива/объекта: `metadata`, `units` и `biomarkers`.

### Пример payload

```json
{
  "metadata": {
    "version": "1.0.0",
    "source": "Health-Assistant Community Catalog",
    "last_updated": "2026-06-11"
  },
  "units": [
    { 
      "symbol": "mg/dL", 
      "name": "Milligrams per deciliter", 
      "quantity_type": "MASS_CONCENTRATION" 
    }
  ],
  "biomarkers": [
    {
      "slug": "glucose-fasting",
      "coding_system": "loinc",
      "code": "2345-7",
      "name": "Fasting Glucose",
      "class_concept_slug": "blood-laboratory",
      "preferred_unit_symbol": "mg/dL",
      "aliases": ["FBS", "Fasting Blood Sugar"],
      "reference_range_min": 70,
      "reference_range_max": 99,
      "info": "Measures blood sugar levels after fasting. Critical for diabetes screening."
    }
  ]
}
```

## Определения полей

### 1. `metadata` (Object)
Справочные данные о каталоге, который импортируется.
- **`version`** (String): Версия каталога.
- **`source`** (String): Автор или организация, предоставляющая каталог.
- **`last_updated`** (String): Строка с датой (например, YYYY-MM-DD).

### 2. `units` (Array of Objects)
Определяет стандартные единицы измерения. Система использует их для нормализации данных.
- **`symbol`** (String, Required): Точное текстовое представление единицы (например, "mg/dL", "%", "bpm"). Должно быть уникальным.
- **`name`** (String, Required): Человекочитаемое имя.
- **`quantity_type`** (String, Optional): Категоризация для движков конвертации. Должно соответствовать одному из системных Enum:
  - `MASS_CONCENTRATION`
  - `MOLAR_CONCENTRATION`
  - `NUMBER_CONCENTRATION`
  - `PERCENTAGE`
  - `PRESSURE`
  - `VOLUME`
  - `MASS`
  - `TIME`
  - `RATIO`
  - `TEMPERATURE`
  - `OTHER` (Default)

### 3. `biomarkers` (Array of Objects)
Определяет медицинские анализы, жизненно важные показатели и измерения.
- **`slug`** (String, Required): Уникальный идентификатор в формате kebab-case, пригодный для URL, используемый внутренне базой данных (напр., `heart-rate`).
- **`coding_system`** (String, Optional): Официальная система медицинских кодов, к которой относится данный биомаркер. По умолчанию — `loinc`. Должно соответствовать перечислению `CodingSystem`:
  - `loinc` (Logical Observation Identifiers Names and Codes)
  - `snomed` (SNOMED Clinical Terms)
  - `custom` (Для проприетарных кодов больниц или нестандартизированных метрик)
- **`code`** (String, Optional): Точный идентификатор из `coding_system` (напр., `"2345-7"` для LOINC Glucose).
- **`name`** (String, Required): Чистое отображаемое имя биомаркера.
- **`class_concept_slug`** (String, Optional): Слаг **концепта** класса биомаркера (напр., `blood-laboratory`, `vital-signs`), разрешаемый в `biomarker_definitions.class_concept_id` (см. [TAXONOMY.md](../../../docs/dev/taxonomy.md)). Это единственный ключ класса, который принимает импорт — колонки свободного текста `category` нет, и перевод имён не выполняется; явное указание `class_concept_id` имеет приоритет над слагом.
- **`preferred_unit_symbol`** (String, Optional): Значение `symbol` единицы измерения, определённой в массиве `units`, которую данный биомаркер должен использовать по умолчанию при отрисовке графиков.
- **`aliases`** (Array of Strings, Optional): Синонимы или распространённые сокращения, используемые ИИ для сопоставления данных OCR с этим определением (напр., `["WBC", "White Count"]`).
- **`reference_range_min`** (Float, Optional): Стандартная нижняя клиническая граница. Только для биомаркеров QUANTITY — биомаркеры STATE вместо этого используют `allowed_states` с флагами `is_normal`.
- **`reference_range_max`** (Float, Optional): Стандартная верхняя клиническая граница. Только для биомаркеров QUANTITY.
- **`info`** (String, Optional): Текст в формате Markdown, объясняющий пациенту клиническое значение биомаркера.
- **`value_type`** (String, Optional): Дискриминатор — `quantity` (по умолчанию, числовое) или `state` (категориальное, из контролируемого словаря). Биомаркеры STATE не имеют `preferred_unit_symbol` / `reference_range_min` / `reference_range_max`; вместо этого они объявляют `allowed_states`. См. [STATE_BIOMARKERS.md](../../../docs/dev/state-biomarkers.md).
- **`supports_multi_state`** (Boolean, Optional, default false): Только для биомаркеров STATE. Если true, биомаркер принимает `Observation.component[]` (один `valueCodeableConcept` на подконтекст, напр., один микроорганизм на строку в панели микробиологии) вместо единственного верхнеуровневого значения.
- **`allowed_states`** (Array of Objects, Optional): Только для биомаркеров STATE. Каждая запись имеет вид `{state_slug: <biomarker_states.slug>, is_normal: <bool>, sort_order: <int>}`. Обязательна непустая для биомаркеров STATE. Слаги разрешаются в универсальный каталог `biomarker_states` при импорте; неизвестный слаг приводит к ошибке импорта.

## Import Behavior

При запуске импорта:
1. **Upsert Logic:** Система использует `slug` (для биомаркеров) и `symbol` (для единиц измерения) в качестве первичных ключей. Если запись с таким ключом уже существует, она будет **обновлена**. Если не существует — **создана**.
2. **Safety:** Импорт каталога *никогда* не удаляет существующие записи или данные пациентов. Он только добавляет или обновляет определения.
3. **Background Execution:** Поскольку каталоги могут содержать тысячи записей, импорт выполняется как асинхронная фоновая задача. Прогресс можно отслеживать в Task Logs.

## Distributing Catalogs (LOINC Licensing)

Если вы создаёте публичный репозиторий GitHub для разделения каталога, содержащего коды LOINC, вы **обязаны** включить атрибуцию LOINC в соответствии с их лицензионными требованиями:

> This material contains content from LOINC (https://loinc.org). LOINC is copyright © Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes (LOINC) Committee and is available at no cost under the license at https://loinc.org/license. LOINC® is a registered United States trademark of Regenstrief Institute, Inc.
## Маппинг и нормализация данных

Когда внешние данные поступают в систему (через OCR Document Extraction, интеграции API или вебхуки), они должны быть привязаны к единому `BiomarkerDefinition`. Система использует строгую каскадную логику для установления этой связи `biomarker_id`:

1. **Основное совпадение (по коду):** Если входящий payload содержит стандартизированный медицинский код (например, LOINC), система выполняет запрос `BiomarkerDefinition.code == incoming_code`.
2. **Резервный вариант 1 (по имени):** Если код отсутствует, система выполняет поиск без учёта регистра по отображаемому имени биомаркера (`BiomarkerDefinition.name.ilike(incoming_text)`).
3. **Резервный вариант 2 (по slug/алиасам):** Если поиск по имени не дал результата, система преобразует входящий текст в slug (например, "Heart Rate" -> "heart-rate") и пытается найти совпадение по `BiomarkerDefinition.slug`. (Алиасы также проверяются в аналитических запросах).
4. **Автоматическое создание (страховочный механизм):** Если совпадений не найдено, система динамически вставляет новый пользовательский `BiomarkerDefinition` в каталог, используя предоставленное имя и сгенерированный slug, чтобы гарантировать, что клинические данные не будут потеряны из-за отсутствия записи в каталоге.

### Ретроспективный ремэппинг

Когда наблюдения существуют без связи `biomarker_id` (например, импортированы до создания определения), они отображаются в списках биомаркеров с необработанными, неформатированными именами и индикатором ⚡ «не сопоставлено». Пользователи могут решить это на месте через всплывающее окно, предлагающее:
- **Создать биомаркер**: открывает общий диалог определения, предзаполненный необработанным именем, и автоматически пересоздаёт связь после создания.
- **Сопоставить с существующим**: выполняет поиск в каталоге и пересоздаёт связь с выбранным определением.

Оба действия вызывают `POST /api/v1/biomarkers/{biomarker_id}/remap` с параметром `source_name` (сопоставляется с `code.text`) и необязательной областью `patient_id`. Со стороны аналитики запрос трендов (`GET /analytics/trends`) также расширяет фильтры `biomarker_codes` по именам/алиасам определений, чтобы несопоставленные наблюдения отображались на странице деталей даже до ремэппинга.
