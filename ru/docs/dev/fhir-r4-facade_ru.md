> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/fhir-r4-facade.md`](../../../docs/dev/fhir-r4-facade.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **99,3%**).

# FHIR R4 Фасад — Руководство разработчика

Health Assistant предоставляет **соответствующий стандарту FHIR R4 REST API** по адресу `/api/v1/fhir/R4/*`.
Это **интерфейс взаимодействия** для внешних систем — не API фронтенда.
Фронтенд использует доменные эндпоинты (`/patients/*`, `/observations/*`,
`/examinations/*`, `/medications/*` и т. д.), которые возвращают словари в форме ORM с
полями, специфичными для приложения и необходимыми UI. В этом документе описано, как использовать фасад
и как добавлять новые ресурсы.

> **Покрытие**: 20 зарегистрированных ресурсов FHIR; стандартные параметры поиска + ответы Bundle
> + канонический CRUD + маркеры мягкого удаления + Provenance при записи.
> Включает два **вычисляемых** ресурса терминологии (`CodeSystem`/`ValueSet`), которые
> проецируются из таблицы `concepts` без отдельной backing-таблицы.
> Расширенное соответствие (`POST /_search`, `_format=xml`, transaction/batch
> Bundle) отложено.

---

## Архитектура в одном абзаце

Фасад — это **тонкий HTTP-слой** над существующими ORM-моделями. У каждой модели
уже есть метод `to_fhir_dict()` (валидируемый через `fhir.resources`).
Фасад парсит входящий канонический FHIR JSON через конвертеры `fhir_to_orm()`,
сохраняет через SQLAlchemy и сериализует ответ через `to_fhir_dict()`.
Центральный `RESOURCE_REGISTRY` управляет регистрацией маршрутов, генерацией CapabilityStatement
и диспетчеризацией поиска — **добавление нового ресурса занимает ~5 строк кода реестра**.

Это архитектура **гибридного хранения**: без dual-write. Существующие таблицы стали
FHIR-каноническими через проекции `to_fhir_dict()`. Созданы только три новые таблицы
(`fhir_provenance`, `fhir_devices`, `fhir_communications`) для концепций,
не имеющих аналога в таблицах приложения.

---

## HTTP-интерфейс

Все маршруты требуют Bearer-токен через `get_api_principal`, **только OAuth2
client-credentials** — фасад является исключительно внешним интерфейсом взаимодействия,
и фронтенд его не вызывает. Внешние системы получают токен через
`POST /api/v1/oauth/token` (RFC 6749 §4.4) с SMART-on-FHIR скоупами;
см. [API_LAYERS.md](../../../docs/dev/api-layers.md) и
[Authentication & SMART scopes](#authentication--smart-scopes). **Исключение:**
`GET /metadata` не требует аутентификации согласно спецификации FHIR.

| Метод | Путь | Поведение |
|--------|------|----------|
| `GET` | `/fhir/R4/metadata` | CapabilityStatement (динамический, Cache-Control 5 мин). |
| `GET` | `/fhir/R4/{Resource}` | Поиск → Bundle (`type=searchset`) с `total` + `link[]`. |
| `GET` | `/fhir/R4/{Resource}/{id}` | Чтение одного → канонический FHIR JSON + `ETag`/`Last-Modified`. Возвращает `410 Gone`, если объект мягко удалён. |
| `POST` | `/fhir/R4/{Resource}` | Создание → `201 Created` + `Location` + каноническое тело. Записывает `Provenance`. |
| `PUT` | `/fhir/R4/{Resource}/{id}` | Обновление → 200 + каноническое тело (инкремент `VersionedMixin.version`). Учитывает заголовок запроса `If-Match` → **`412 Precondition Failed`** при несовпадении версий. |
| `DELETE` | `/fhir/R4/{Resource}/{id}` | Мягкое удаление (`deleted_at = now()`) → `204 No Content`. Записывает финальный `Provenance`. |

**Стандартные параметры поиска** (для каждого ресурса):
- `_id` (token, повторяемый)
- `_lastUpdated` (дата с префиксами FHIR: `gt`, `ge`, `lt`, `le`, `eq`, `sa`, `eb`, `ap`)
- `_count` (целое; по умолчанию 50, максимум 250)
- `_sort` (через запятую; префикс `-` = по убыванию; allowlist на каждый ресурс)
- `_format` (`json` по умолчанию; `xml` — фаза 8)

**Специфичные параметры ресурса**: `patient`/`subject`, `encounter`, `code`, `status`,
`category`, `date`, `onset-date`, `effective`, `intent` и т. д. Полный allowlist по каждому ресурсу —
в `app/facade/search_params.py:RESOURCE_PARAMS`.

**Ошибки**: каждый ответ об ошибке — это FHIR `OperationOutcome`:

```json
{
  "resourceType": "OperationOutcome",
  "issue": [
    {
      "severity": "error",
      "code": "not-found",
      "diagnostics": "Patient/abc not found"
    }
  ]
}
```

Коды состояния: `400` (некорректный FHIR), `404` (не найден / неизвестный тип ресурса),
`405` (взаимодействие не поддерживается — например, DELETE для неизменяемого Provenance),
`410` (tombstone), `500` (непредвиденная; включает correlation id).

---

## Аутентификация и области SMART

Фасад — это **исключительно внешняя** поверхность взаимодействия (фронтенд никогда
не обращается к нему — см. [API_LAYERS.md](../../../docs/dev/api-layers.md)). Аутентификация — OAuth2
**client-credentials** (RFC 6749 §4.4), grant для взаимодействия «машина-машина».

### Получение токена

1. Администратор регистрирует клиента:
   `POST /api/v1/oauth/clients` с `display_name` и списком областей SMART.
   В ответе возвращаются `client_id` и `client_secret` (показываются один раз).
2. Внешняя система обменивает свои учётные данные на access token:
   ```
   POST /api/v1/oauth/token
   Content-Type: application/x-www-form-urlencoded

   grant_type=client_credentials
   client_id=ci_...
   client_secret=...
   scope=system/Observation.read system/Patient.read
   ```
   Запрошенный `scope` пересекается с зарегистрированными областями клиента.
3. Используйте токен для обращения к фасаду:
   ```
   GET /api/v1/fhir/R4/Observation?patient=Patient/{id}
   Authorization: Bearer <access_token>
   ```

Access token представляет собой JWT, содержащий `iss`, `aud=health-assistant-api`,
`client_id`, `tenant_id`, `scope` и `token_kind=api`. TTL короткий
(по умолчанию 60 мин); клиент повторно аутентифицируется для обновления.

### Словарь областей SMART

`<context>/<resource>.<permission>`:

| Контекст | Значение | Ограничение по тенанту |
|---|---|---|
| `system` | Сервис бэкенда, действующий на уровне тенанта | Привязан к тенанту клиента |
| `patient` | Ограничен одним привязанным пациентом | `bound_patient_id` клиента фильтрует каждый запрос/запись |
| `user` | От имени пользователя | Зарезервировано для будущего authorize flow (Stage 4) |

`resource` — любой зарегистрированный тип FHIR-ресурса или `*`; `permission` —
`read`, `write` или `*`.

Применение областей по взаимодействию:
- `read` / `search-type` → требуется соответствующая `.read` (или `.*` / `*`).
- `create` / `update` / `delete` → требуется соответствующая `.write` (или `.*` / `*`).
- Несовпадение области возвращает `403` с FHIR `OperationOutcome`.

### Discovery

- `GET /.well-known/smart-configuration` — объявляет эндпоинт получения токена,
  поддерживаемые области, типы grant и возможности.
- `GET /fhir/R4/metadata` — CapabilityStatement включает расширение SMART
  `rest.security`, указывающее на URL discovery.

### Provenance

Записи, выполненные через фасад, фиксируют `Provenance`, в котором `agent`
указывает OAuth-клиента, так что внешние записи подлежат аудиту на всём протяжении.

---

## Зарегистрированные ресурсы (20)

| Ресурс | База данных | Примечания |
|----------|-----------|-------|
| `Patient` | `fhir_patients` | |
| `Observation` | `fhir_observations` | Параметры поиска: `patient`, `code`, `date`, `status`, `category`, `value-quantity`, `value-concept` (биомаркеры STATE — токен-поиск по `valueCodeableConcept.coding[].code`), `value-string`, `component-code` (многокомпонентные панели). См. [STATE_BIOMARKERS.md](../../../docs/dev/state-biomarkers.md). |
| `Condition` | `clinical_events` | Проецируется через `ClinicalEvent.to_fhir_condition_dict()`. Метаданные в JSONB не изменяются. |
| `EpisodeOfCare` | `clinical_events` | Проецируется через `ClinicalEvent.to_fhir_episode_of_care_dict()` из **того же ряда**, что и Condition. `Condition` = факт диагноза; `EpisodeOfCare` = лонгитюдный вид (статус, период, список диагнозов). |
| `Encounter` | `examinations` | Проецируется через `ExaminationModel.to_fhir_dict()`. Статус по умолчанию `finished`, класс `AMB`. |
| `AllergyIntolerance` | `fhir_allergy_intolerances` | Реакции пациента. |
| `MedicationStatement` | `fhir_medications` | Фильтр: `intent = statement` (по умолчанию) |
| `MedicationRequest` | `fhir_medications` | Фильтр: `intent != statement` (заказ/план/предложение) |
| `Medication` | `medication_catalog` | Определения препаратов. Только чтение через фасад. |
| `Substance` | `allergy_catalog` | Определения аллергенов (сами вещества — арахис, пенициллин, латекс). Проецируется через `AllergyCatalog.to_fhir_dict()`. Только чтение через фасад; REST CRUD по `/allergies/catalog/*`. Маппинг enum `category` → коды FHIR substance-category (`food` / `medication` / `biologic` / `other`). |
| `Immunization` | `patient_immunizations` | Записи о дозах пациента. Только чтение + поиск (REST CRUD по `/vaccines/*`). `date`→`administered_at`, `vaccine-code`→JSONB text, `encounter`→`examination_id` (осмотр, при котором была введена доза; зеркалит `fhir_medications.examination_id`). |
| `DiagnosticReport` | `fhir_diagnostic_reports` | |
| `DocumentReference` | `documents` | Вложение — только метаданные (`urn:ha-document:<id>`); бинарные данные резолвятся через существующий эндпоинт загрузки, а не через фасад. Документы из интеграций отображают своё происхождение через `meta.tag[]` (система `urn:health-assistant:document-provenance`, code = `source_integration_id`, display = `integration/{external_id}`), когда обе колонки заполнены. |
| `Device` | `fhir_devices` (new) | Заполняется из `user_integrations`. |
| `Communication` | `fhir_communications` (new) | Клиническая переписка — не путать с push-уведомлениями. |
| `Organization` | `fhir_organizations` | Теперь включает `TimestampMixin` (аудит D15 — добавлены `created_at`/`updated_at` + индексы) и `SoftDeleteMixin` (аудит D6). |
| `Practitioner` | `doctors` (DoctorModel) | |
| `Provenance` | `fhir_provenance` (new) | Неподвижный; только создание + чтение + поиск (без обновления/удаления). |
| `CodeSystem` | `concepts` (computed) | **Вычисляемый ресурс** — нет отдельной таблицы. Проецирует концепции вида «заболевание» (`kind=disease`, ICD-10) как FHIR `CodeSystem` (`id=ha-diseases`). Только чтение + поиск; использует хуки `read_fn`/`search_fn` (`app/facade/terminology.py`), которые обходят общий диспетчер запросов к таблицам. |
| `ValueSet` | `concepts` (computed) | **Вычисляемый ресурс** — публикует концепции заболеваний как `ValueSet` (`id=ha-diseases`, compose включает систему ICD-10). Только чтение + поиск. |

---

## Как добавить новый FHIR-ресурс в фасад

Два случая:

### Случай A — модель уже существует и имеет `to_fhir_dict()`

1. **Добавьте обратный конвертер** в `backend/app/services/fhir/fhir_converter.py`:
   ```python
   def fhir_to_my_resource_orm(f: Dict[str, Any]) -> Dict[str, Any]:
       return _clean({
           "id": f.get("id"),
           # ... map FHIR camelCase → ORM snake_case
       })

   _TO_ORM = {
       ...
       "MyResource": fhir_to_my_resource_orm,
   }
   ```

2. **Зарегистрируйте** в `register_all()` файла `backend/app/facade/registry.py`:
   ```python
   RESOURCE_REGISTRY.register(
       ResourceEntry(
           resource_type="MyResource",
           model=MyModel,
           fhir_to_orm_fn=fhir_to_my_resource_orm,
       )
   )
   ```

3. **Добавьте параметры поиска** (опционально) в `backend/app/facade/search_params.py`:
   - `RESOURCE_PARAMS["MyResource"] = frozenset({"patient", "code", ...})`
   - `SORT_COLUMNS["MyResource"] = {"_id": "id", "_lastUpdated": "updated_at", ...}`

4. **Добавьте колонку мягкого удаления**, если её нет (чтобы `DELETE` работал):
   - Миграция: `ALTER TABLE my_table ADD COLUMN deleted_at TIMESTAMPTZ NULL`
   - Миксин: добавьте `SoftDeleteMixin` в объявление класса модели.

5. **Тесты**: добавьте `tests/test_fhir_r4_my_resource.py`, покрывающий прямую проекцию,
   обратный конвертер, round-trip и отклонение при валидации.

На этом всё. CapabilityStatement, HTTP-маршруты, диспетчер поиска
и хук Provenance-on-write автоматически подхватывают новый ресурс.

### Случай B — вашей модели нужна новая таблица (нет аналога в приложении)

1. **Создайте модель** в `backend/app/models/fhir/my_resource.py` с
   `Base, UUIDMixin, TenantMixin, TimestampMixin, SoftDeleteMixin` и методом
   `to_fhir_dict()`, использующим `build_fhir_resource`.
2. **Миграция** для создания таблицы.
3. **Зарегистрируйте** модель в `backend/app/models/__init__.py` (чтобы Alembic её увидел).
4. **Обратный конвертер** + **запись в реестре** (как в случае A).
5. **Тесты**.

### Случай C — вычисляемый ресурс (без базовой таблицы — например, CodeSystem/ValueSet)

Ресурсы терминологии, такие как `CodeSystem` и `ValueSet`, не отображаются 1:1 на одну
таблицу — они агрегируют строки из таблицы `concepts` в один FHIR-ресурс.
Фасад поддерживает это через опциональные хуки `read_fn`/`search_fn` в
`ResourceEntry`, которые обходят универсальный диспетчер запросов к таблице:

1. **Постройте проекцию** в `backend/app/facade/terminology.py` — асинхронная
   функция, которая запрашивает исходную таблицу, конструирует словарь в формате FHIR
   и валидирует его через `build_fhir_resource`.
2. **Зарегистрируйте** с установленными `read_fn`/`search_fn` (без `fhir_to_orm_fn` — запись
   не поддерживается):
   ```python
   RESOURCE_REGISTRY.register(ResourceEntry(
       resource_type="CodeSystem",
       model=Concept,  # projection source (not queried generically)
       interactions=frozenset({"read", "search-type"}),
       read_fn=make_read_fn("CodeSystem"),
       search_fn=make_search_fn("CodeSystem"),
       tenant_scope="none",
       versioned=False,
       soft_delete=False,
   ))
   ```
3. Универсальные `crud.read`/`crud.search` сначала проверяют наличие этих хуков
   и делегируют при их наличии; иначе выполняется обычный путь запроса к таблице.
4. **Тесты**: `tests/test_codesystem_facade.py` покрывает read/search/404 +
   объявление в CapabilityStatement + write-not-supported (405).

---

## Архитектурные решения

### Почему гибридное хранилище (а не одна таблица на ресурс)

Каждый проект FHIR-сервера сталкивается с этим выбором. Паттерн HAPI/JPA (одна выделенная таблица на FHIR-ресурс) чист по спецификации, но вводит двойную запись для любого ресурса, у которого есть аналог на уровне приложения (Condition ↔ Clinical Event, Encounter ↔ Examination, DocumentReference ↔ Document). Health Assistant выбрал **гибридную** модель: существующие таблицы стали каноническими для FHIR через `to_fhir_dict()`, новые таблицы для ресурсов с аналогом не создавались. Три новые таблицы были оправданы только там, где таблица приложения не существует (`Provenance`, `Device`, `Communication`).

Именно так уже работали существующие JSONB-колонки в формате FHIR (Patient, Observation, MedicationStatement, AllergyIntolerance, Organization, DiagnosticReport — все они являются «относительными строками, расширенными FHIR»). Фасад просто выставляет этот результат на HTTP-уровне.

### Почему отдельный фасад (а не переделка доменных эндпоинтов)

Доменные эндпоинты (`/patients/*`, `/observations/*`, ...) говорят на языке **ORM-формы** (snake_case + поля приложения, такие как `tenant_id`, `biomarker_id`, `normalized_value`). Фронтенд зависит от этого контракта. Переделка их в канонический FHIR сломала бы фронтенд и противоречила бы модели данных FHIR. Фасад на `/api/v1/fhir/R4/*` говорит на **каноническом FHIR** (camelCase, валидация через `fhir.resources`) и предназначен для внешних систем. Это стандартный паттерн в healthcare-IT: внутренний API приложения для UI + поверхность FHIR-интероперабельности для внешних клиентов (Cerner/Epic работают так же).

### Почему мягкое удаление (а не жёсткое)

Спецификация FHIR требует, чтобы удалённые ресурсы возвращали `410 Gone` (tombstone), а не `404 Not Found` — чтобы вызывающая сторона могла отличить «никогда не существовал» от «был удалён». Жёсткое удаление теряет этот сигнал. Колонка `SoftDeleteMixin.deleted_at` nullable; при чтении проверяется `deleted_at IS NULL`; DELETE в фасаде устанавливает её в `now()`. Последующие чтения возвращают `410` с OperationOutcome.

### Почему Provenance-on-write — best-effort

Provenance неизменяема и append-only — никогда не блокирует запись родительского ресурса. Если вставка Provenance не удалась (например, проблема валидации, сбой БД), фасад логирует предупреждение и продолжает. Клиническая запись успешна; только в журнале аудита есть пробел. Это соответствует типовому поведению FHIR-серверов.

---

## Что использует фронтенд вместо этого

Фронтенд **не** обращается к `/fhir/R4/*`. Он использует доменные эндпоинты, которые возвращают словари в ORM-форме (snake_case + поля приложения):

- `/patients/*` — CRUD для идентификации пациента
- `/observations/*` — CRUD для показаний биомаркеров
- `/examinations/*` — рабочий процесс осмотра (AI-извлечение, документы, врачи)
- `/medications/*` — назначения + каталог
- `/allergies/*` — непереносимость аллергенов + каталог
- `/clinical-events/*` — событийная система на основе метаданных
- `/biomarkers/*` — каталог определений биомаркеров
- `/documents/*` — хранение файлов + OCR-конвейер
- `/analytics/*` — агрегация трендов/дашбордов
- `/telemetry/*` — чтение гипертаблиц TimescaleDB

## Карта файлов

```
backend/app/
├── facade/                                 # the facade package (outside api/v1 — no circular imports)
│   ├── __init__.py                         # docstring
│   ├── registry.py                         # RESOURCE_REGISTRY + register_all() (20 resources)
│   ├── terminology.py                      # computed CodeSystem/ValueSet projections (Phase 6)
│   ├── search_params.py                    # FhirSearchParams + parse_search_params + RESOURCE_PARAMS + SORT_COLUMNS
│   ├── responses.py                        # OperationOutcome + 201/200/204/410/404 helpers
│   ├── bundle.py                           # build_search_bundle (searchset Bundle + pagination links)
│   └── crud.py                             # generic search/read/create/update/delete dispatcher
├── api/v1/endpoints/
│   ├── fhir_r4.py                          # the 6 HTTP routes (GET/POST/PUT/DELETE /fhir/R4/...)
│   ├── patients.py                         # domain endpoint — Patient CRUD (ORM-shape, frontend-facing)
│   └── observations.py                     # domain endpoint — Observation CRUD (ORM-shape, frontend-facing)
├── models/
│   ├── base.py                             # SoftDeleteMixin (deleted_at)
│   ├── clinical_event.py                   # to_fhir_condition_dict() → Condition; to_fhir_episode_of_care_dict() → EpisodeOfCare
│   ├── examination_model.py                # to_fhir_dict() → Encounter
│   ├── document_model.py                   # to_fhir_dict() → DocumentReference
│   ├── fhir/
│   │   ├── medication.py                   # intent discriminator; MedicationCatalog.to_fhir_dict() → Medication
│   │   ├── allergy.py                      # to_fhir_dict() (already existed; now gated by assert_valid_fhir)
│   │   ├── provenance.py                   # new — ProvenanceModel
│   │   ├── device.py                       # new — DeviceModel
│   │   └── communication.py                # new — CommunicationModel
│   └── enums.py                            # MedicationIntent enum (statement|order|plan|proposal)
└── services/
    ├── fhir_facade_service.py              # CapabilityStatement builder + get_software_version()
    ├── fhir_converter.py                   # fhir_to_*_orm() reverse converters + _TO_ORM dispatch table
    ├── fhir_helpers.py                     # build_fhir_resource, parse_fhir_resource, assert_valid_fhir, build_meta
    └── provenance_service.py               # record_provenance() best-effort hook

backend/alembic/versions/                   # 4 new migrations
├── a7484842ecd4_add_deleted_at_to_fhir_tables.py
├── 0ecc9ad85909_add_intent_to_fhir_medications.py
├── c987390e2778_create_fhir_provenance.py
└── 34414d55a822_create_devices_and_communications.py

backend/tests/                              # 131 new tests across 6 files
├── test_fhir_r4_phase1.py                  # scaffolding (38 tests)
├── test_fhir_r4_condition.py               # C7 + C16 (21 tests)
├── test_fhir_r4_encounter.py               # C8 (21 tests)
├── test_fhir_r4_document_reference.py      # C14 (19 tests)
├── test_fhir_r4_medication.py              # C11 + C12 (23 tests)
├── test_fhir_r4_allergy_gate.py            # C13 (5 tests)
├── test_fhir_r4_provenance.py              # C10 model + service (13 tests)
├── test_fhir_r4_device_communication.py    # C9 + C15 (18 tests)
└── test_fhir_r4_facade_http.py             # HTTP layer wiring (17 tests)
```

---

## Отложено

| Пункт | Где | Причина |
|------|-------|--------|
| `POST /fhir/R4/{Resource}/_search` | Фаза 8 | Полезно для длинных строковых запросов; пока нет запросов от пользователей. |
| `_format=xml` | Фаза 8 | Добавляет зависимость `lxml`; JSON достаточно для интероперабельности. |
| Transaction/batch Bundle (`POST /fhir/R4` с `type=transaction\|batch`) | Фаза 8 | Сложно; низкий приоритет, отложено. Примечание: **путь импорта** (`/import/*`, см. `docs/EXPORT_IMPORT.md` §6) уже поддерживает `entry.request.method` (`PUT`/`POST`/`DELETE`/`ifNoneExist`) для round-trip обработки транзакционных Bundle сторонних систем — данный отложенный пункт относится именно к *системному* эндпоинту `POST /fhir/R4` фасада (аудит G4), отдельной поверхности. |
| Пользовательский OAuth2 authorize-поток (`grant_type=authorization_code`, PKCE, скоупы `launch`/`launch/patient`, `user/*`) | Этап 4 | Сегодня фасад обслуживает потоки backend-сервисов через client-credentials; интерактивный authorize-поток (для SMART-приложений, запускаемых внутри EHR, или мобильного приложения, действующего от имени пользователя) — в дорожной карте. |
| Валидация профилей US Core | Этап 4 | Профили — внутренняя лучшая практика, не обязательны для интероперабельности. |
| Сцепленные параметры поиска `_include` / `_revinclude` | Фаза 8 | По умолчанию depth=1; без рекурсии для v1. |
| FHIR compartments (формальные) | Этап 4 | Изоляция тенантов уже обеспечивает неформальные compartments. |

---

## Ссылки

- **Архитектура**: `docs/ARCHITECTURE.md`, «FHIR R4 Facade (Stage 3)».
- **Спецификация FHIR R4**: <https://hl7.org/fhir/R4/>
