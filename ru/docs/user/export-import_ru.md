> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/user/export-import.md`](../../../docs/user/export-import.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **98,2%**).

# Экспорт и импорт (резервная копия)

Health Assistant позволяет экспортировать и повторно импортировать данные в виде **файлов резервной копии** — в трёх уровнях и в трёх форматах. Экспортируемые данные соответствуют FHIR R4B и проходят проверку целостности; импорт валидируется с помощью [`fhir.resources`](https://pypi.org/project/fhir.resources/) и выполняется upsert по естественному ключу с автоматическим переназначением id между тенантами.

> **Файлы**: `backend/app/services/{export/export_service,fhir/fhir_converter}.py + backend/app/services/imports/`, `backend/app/api/v1/endpoints/{export,import_data}.py`, `backend/app/workers/tasks.py` (`export_backup`, `import_backup`), `backend/app/models/export_import_job.py`, `backend/app/schemas/backup.py`.

---

## 1. Уровни (Scopes)

Уровни соответствуют уровням FHIR [Bulk Data Access](https://hl7.org/fhir/uv/bulkdata/). Каждый уровень хранится в задаче экспорта как **SMART-совместимая строка scope** (`smart_scope`) — это claims только на уровне словаря, принудительно обеспечиваемые существующим RBAC + изоляцией тенантов платформы; отдельный сервер авторизации OAuth2 не требуется.

| Scope | SMART claim | Кто может запросить | Покрытие |
|---|---|---|---|
| `patient` | `patient/*.rs` | `USER` (один собственный пациент), `MANAGER`, `ADMIN`, `SYSTEM_ADMIN` | Один пациент (`patient_ids` обязателен, для `USER` — один id) |
| `group` | `system/*.rs` | `MANAGER`, `ADMIN`, `SYSTEM_ADMIN` | Несколько пациентов (`patient_ids` обязателен) |
| `system` | `system/*.cruds` | `ADMIN`, `SYSTEM_ADMIN` | Весь тенант (`patient_ids` игнорируется) |

`SYSTEM_ADMIN` обходит все проверки ролей (существующее поведение).

---

## 2. Типы экспорта

| Тип | Файл | Содержимое |
|---|---|---|
| `fhir_only` | `<job_id>.fhir.json` | Единый **FHIR R4B `Bundle`** (`type: transaction`). Переносим на любой FHIR-сервер. Ресурсы: `Patient`, `Observation`, `MedicationStatement`, `AllergyIntolerance`, `DiagnosticReport`, `Organization`, `Practitioner`, `DocumentReference` (только метаданные — без встроенных бинарных данных). Без телеметрии, без интеграций, без конфигурации ИИ. |
| `full_backup` | `<job_id>.zip` | **ZIP в стиле BagIt**, содержащий FHIR Bundle, а также не-FHIR sidecar-файлы, исходные файлы документов и манифест SHA256. Повторный импорт этого ZIP восстанавливает тенанта/пациента. |
| `catalog_only` | `<job_id>.catalog.json` | Определения биомаркеров/единиц, каталоги медикаментов/аллергий + определения `metadata_schema` для типов клинических событий. Переносим между тенантами (используется для сидирования нового развёртывания). |

### Структура ZIP (`full_backup`)

```
<job_id>.zip
├── manifest.json              # BackupManifest: schema_version, exported_at, tenant_id, fhir_version, scope, export_type, smart_scope, counts{}, files[]{path,sha256,size}, options, notes
├── manifest-sha256.txt        # <sha256>  <path>  (BagIt-style, one line per file)
├── bag-info.txt               # tenant id, job id, export timestamp, schema/FHIR version, smart scope
├── fhir/
│   └── bundle.json            # the FHIR R4B transaction Bundle (clinical core)
├── nonfhir/
│   ├── examinations.json
│   ├── clinical_events.json
│   ├── clinical_event_types.json
│   ├── biomarker_definitions.json
│   ├── medication_catalog.json
│   ├── allergy_catalog.json
│   ├── documents.json         # document metadata + _archive_path mapping
│   ├── telemetry.json         # group/system scope only (see §5)
│   ├── integrations.json      # user_integrations incl. encrypted user_config + OAuth tokens
│   ├── notification_triggers.json
│   └── ai_config.json         # system scope + include_ai_config only (restore not supported in v1)
└── documents/                 # raw uploaded files (not base64), referenced by documents.json
    └── <doc_id>.<ext>
```

---

## 3. Эндпоинты

Все под `/api/v1`, требуется аутентификация JWT.

### Экспорт

| Метод | Путь | Назначение |
|---|---|---|
| `POST` | `/export` | Создание задания на экспорт (тело: `BackupRequest`). Ставит в очередь задачу Celery `export_backup`. Возвращает `ExportJobResponse`. |
| `GET` | `/export/jobs` | Список заданий на экспорт для текущего тенанта. |
| `GET` | `/export/jobs/{job_id}` | Получение статуса задания (`PENDING` → `PROCESSING` → `COMPLETED`/`FAILED`/`PARTIAL`). |
| `GET` | `/export/jobs/{job_id}/download` | Скачивание сгенерированного файла (с проверкой JWT, в рамках тенанта). |

**Тело запроса `POST /export`:**
```json
{
  "scope": "patient",
  "export_type": "full_backup",
  "patient_ids": ["<uuid>"],
  "include_documents": true,
  "include_telemetry": true,
  "include_integrations": true,
  "include_ai_config": false
}
```

### Импорт

| Метод | Путь | Назначение |
|---|---|---|
| `POST` | `/import/backup` | Загрузка ZIP **или** «голого» `bundle.json`/`catalog.json`. Ставит в очередь задачу Celery `import_backup`. Возвращает `ImportJobResponse`. |
| `GET` | `/import/jobs/{job_id}` | Получение статуса задания импорта резервной копии + `restore_result` (количество созданных/обновлённых записей, проверка манифеста). |
| `POST` | `/import/fhir` | Синхронный импорт FHIR Bundle (небольшие бандлы, без отслеживания задания). |
| `POST` | `/import/csv` | Импорт CSV (устаревший). |
| `POST` | `/import/ocr` | Извлечение текста (OCR). Назначение AI-задачи `ocr` определяет провайдера, модель и ключ (разрешение в рамках области, BYOK при хранении); запрос содержит только файл и необязательный `patient_id`. |

**`POST /import/backup`** — multipart-поле `file`. Сервер определяет формат:
- ZIP → проверка SHA256 манифеста, восстановление FHIR-бандла + сопутствующих файлов + документов.
- «Голый» JSON с `resourceType: "Bundle"` → восстановление как FHIR-транзакция.
- «Голый» JSON с ключами `units`/`biomarkers` → upsert каталога онтологии.

---

## 4. Конвертация и валидация FHIR

- **Библиотека**: `fhir.resources==8.2.0` (подпакет R4B, нативная поддержка Pydantic v2). Обеспечивает *структурную* валидацию (типы, кардинальность, структура JSON) без сервера терминологии.
- **`services/fhir/fhir_converter.py`** преобразует вывод ORM `to_dict()` (snake_case + расширения приложения) в канонический JSON FHIR R4B и обратно:
  - Поля, используемые только в приложении (`tenant_id`, `user_id`, `biomarker_id`, `normalized_value`, `dashboard_layout`, `org_type`, …), удаляются из вывода FHIR.
  - `Patient.mrn` → `identifier[{system: "urn:healthassistant:mrn"}]`.
  - Регистр перечислений нормализуется (`Gender.FEMALE` → `"female"`; `MedicationStatus.ACTIVE` → `"active"`).
  - `Medication` ORM → FHIR `MedicationStatement`; `DoctorModel` → FHIR `Practitioner`.
  - Корректировки кардинальности для R4B: `Organization.type`, `DiagnosticReport.conclusionCode`/`presentedForm`/`category` оборачиваются в списки; `Observation.comment` → `note`; `MedicationStatement.timing.repeat.timeOfDay` дополняется до `HH:MM:SS`. (`Observation.interpretation` теперь хранится нативно как канонический список CodeableConcept `0..*` FHIR — колонка JSONB — поэтому экспорт выполняется как прямое прохождение; `Observation.component` также хранится и экспортируется нативно.)
- Каждый экспортируемый ресурс содержит `meta.versionId`, `meta.lastUpdated`, `meta.source` и тег происхождения `meta.tag` (`{system: "https://healthassistant.local/fhir/export", code: "ha-export"}`).
- При импорте каждая запись валидируется с помощью `fhir.resources.R4B.get_fhir_model_class(rt).model_validate(...)`; некорректные записи фиксируются как ошибки и пропускаются. Обрабатываются все 13 импортируемых типов ресурсов FHIR (`Patient`, `Observation`, `MedicationStatement`, `MedicationRequest`, `AllergyIntolerance`, `DiagnosticReport`, `Organization`, `Practitioner`, `Condition`, `Encounter`, `Device`, `Communication`, `Provenance`; `DocumentReference` намеренно пропускается при импорте с предупреждением, поскольку бинарное содержимое хранится в сопутствующем каталоге `documents/`). Фасад FHIR R4 в целом предоставляет 19 типов ресурсов — см. [FHIR_R4_FACADE.md](../../../docs/dev/fhir-r4-facade.md).

---

## 5. Целостность данных

- **Манифест SHA256**: `manifest.json` содержит список всех файлов с их `sha256` + `size`; `manifest-sha256.txt` — дубликат в формате BagIt `"<sha256>  <path>"`. При импорте хеш каждого файла пересчитывается и сравнивается → флаг `manifest_verified` в результате.
- **Тег происхождения**: каждый ресурс FHIR содержит `meta.tag` `ha-export`; импортеры могут проверить его для подтверждения источника.
- **Обратное преобразование**: экспорт сериализует через `fhir.resources`; импорт валидирует теми же классами R4B, поэтому схема общая. Равенство полей Pydantic + совпадение хеша — гарантия целостности.

---

## 6. Поведение при восстановлении и особенности

- **Маршрутизация по глаголу транзакции**: путь импорта учитывает `request.method` каждого элемента (FHIR transaction Bundles). `PUT Type/<id>` обновляет существующую строку того же тенанта или создаёт новую **с указанным id** (а не со случайным UUID); `POST` + `ifNoneExist` выполняет условное создание (пропускается, если совпадение найдено — на данный момент поиск Patient `identifier` → `mrn`; неподдерживаемые формы логируют предупреждение и создают запись, а не молча трактуют «не удалось сопоставить» как «совпадения нет»); `DELETE` выполняет мягкое удаление (идемпотентно при отсутствии id). Элементы без блока `request` по умолчанию обрабатываются как `POST` (создание нового) — историческое поведение. Это обеспечивает сохранение ссылочной целостности при обратном импорте transaction Bundles сторонних EHR / SMART.
- **Upsert по id с переназначением между тенантами**: для каждого FHIR-ресурса, если импортируемый `id` уже существует **в том же тенанте** → обновление на месте; если он существует в **другом тенанте** → генерируется новый UUID, записывается переназначение, **и выводится предупреждение** в результате ImportJob (например, `"Patient/<id> already exists in tenant <other>; created new with id <new>"`), чтобы коллизии были видны. Все поля со ссылками (`subject`/`patient`/`performer`/`partOf`/`context`/`encounter`/`author`/`device`/`specimen`/`sender`/`recipient`) переписываются через словарь переназначений; «голые» ссылки `urn:uuid:` маршрутизируются к правильному типу ресурса через карту `FIELD_HINT_TO_TYPE` + предварительный просмотр бандла (неоднозначные подсказки вроде `sender`/`recipient` разрешаются путём определения типа ссылаемого ресурса в бандле).
- **Provenance для каждого элемента**: для каждой созданной/обновлённой/удалённой записи фиксируется ресурс `Provenance` (best-effort — никогда не прерывает импорт) с кодом активности `CREATE`/`UPDATE`/`DELETE`, импортирующим пользователем в качестве агента и ссылкой `ImportJob/<id>` в `entity_inputs`, чтобы Provenance пакетного импорта можно было отличить от Provenance записи через фасад.
- **`BundleRestoreResult`**: `ImportService.restore_fhir_bundle` возвращает dataclass с полями `created`/`updated`/`deleted`/`skipped`/`errors`/`warnings`/`id_remap` (доступ по атрибутам). *Breaking change* (до v0.3.0 возвращался 5-кортеж).
- **Телеметрия**: для области **patient** телеметрия **исключается** (строки телеметрии привязаны к тенанту; в манифест записывается примечание). Для области `group`/`system` включается вся телеметрия тенанта. При восстановлении строки телеметрии переимпортируются с id целевого тенанта.
- **Документы**: исходные файлы архивируются по пути `documents/<doc_id>.<ext>`; при восстановлении они записываются обратно в `HA_UPLOAD_DIR/<tenant_id>/<new-uuid>.<ext>`, а `DocumentModel.file_path` пересчитывается. OCR-поля `extracted_text`/`entities` сохраняются (повторный OCR не требуется).
- **Интеграции**: `user_integrations.user_config` экспортируется **с Fernet-зашифрованными секретами как есть** (токены вида `{"_encrypted": ...}`) плюс OAuth-токены `access_token`/`refresh_token` в открытом виде. **Восстановление на развёртывании с другим `HA_DATA_KEY` сделает секреты нечитаемыми** — строки импортируются, но интеграция не сможет пройти аутентификацию. Если `HA_DATA_KEY` не задан на целевой стороне, добавляется предупреждение. Для переноса данных при смене ключа: сохраните ключ на момент экспорта в `HA_DATA_KEY_PREVIOUS` целевой среды (кольцо ротации — строки импортируются и расшифровываются), затем перешифруйте под новым ключом перед отменой старого (см. runbook ротации в `docs/atrest.md` auth-kit). Никогда не используйте хелпер `mask_fields` в пути экспорта.

- **AI config** (`ai_config.json`): экспортируется только при `scope=system` и `include_ai_config=true`. **Восстановление не поддерживается в v1** (только экспорт) — записывается предупреждение. Значения `api_key` экспортируются как есть (они уже хранятся в открытом виде в БД).
- **Типы/категории клинических событий**: upsert по `slug` (вставляются только при отсутствии; существующие определения не перезаписываются).
- **Каталог биомаркеров**: делегировано в `CatalogImportService.import_catalog` (upsert по `slug`/`symbol`).

---

## 7. Жизненный цикл задач (Celery)

Экспорт/импорт выполняются как **асинхронные задачи Celery** (долгие задачи не блокируют запрос):
1. `POST /export` (или `/import/backup`) создаёт запись `ExportJobModel`/`ImportJobModel` (`PENDING`) и вызывает `export_backup.delay(job_id)` / `import_backup.delay(job_id, archive_path, user_id)`.
2. Задача привязывает новую сессию к **разделяемому движку воркера** через `get_async_session()` (движок является синглтоном с `NullPool` и никогда не освобождается на каждую задачу), выполняет `ExportService.run_export` / `ImportService.run_import` и обновляет запись задачи (`PROCESSING` → `COMPLETED`/`PARTIAL`/`FAILED`).
3. Задача импорта удаляет временный файл загрузки в `finally`.
4. Опрашивайте `GET /export/jobs/{id}` (или `/import/jobs/{id}`) для отслеживания прогресса; скачивание через `GET /export/jobs/{id}/download`.

Сгенерированные файлы записываются в `HA_UPLOAD_DIR/exports/<tenant_id>/`. Очистка управляется
политиками: запись `export_jobs` в `retention_policies` (по умолчанию 365
дней) удаляет старые записи задач, а удаление субъекта очищает пути к файлам
задачи, манифест и `patient_ids` для любого экспорта, содержавшего данного
субъекта (см. §10).

---

## 8. Добавление в новое развёртывание

`fhir.resources` указана в `backend/pyproject.toml`. Таблицы `export_jobs` и `import_jobs` создаются базовой миграцией Alembic (`0001_baseline`). Выполните `alembic upgrade head` после обновления.

---

## 9. Пользовательский интерфейс

Администраторы получают доступ к функции по пути **Settings → Export & Import** (`/settings/export-import`, `ADMIN`+). Две вкладки — Экспорт (область, состав, запуск) и Импорт (загрузка, dry-run, история) — с модальным окном подтверждения перед любым изменяющим запуском. Прогресс задач опрашивается в реальном времени из таблиц задач; перезагрузка страницы не требуется.

---

## 10. Удаление и экспорт

Удаление предлагает экспорт субъекта как предварительный артефакт: установите
`export_before_erase=true` в `POST /api/v1/data-lifecycle/erasures` (или
сначала выполните dry-run), и задача `full_backup` будет создана **до** того,
как обходчик удалит что-либо; её id попадает в отчёт об удалении. Относитесь
к этому артефакту как к конфиденциальному: он содержит полную запись субъекта.

Затем удаление устраняет артефакты экспорта, ссылавшиеся на субъекта:

- удаление пациента сопоставляет `export_jobs.patient_ids` и отвязывает ZIP и
  манифест, очищая `file_path`/`manifest_path`/`patient_ids` (запись задачи
  остаётся как реестр);
- удаление пользователя удаляет записи задач экспорта/импорта и файлы пользователя;
- удаление тенанта удаляет все артефакты экспорта тенанта.

Файлы документов, привязанные к удалённой записи, отвязываются до удаления
их строк. Резервные копии, сделанные до удаления, обрабатываются повторным
проигрыванием журнала удаления плюс TTL резервных копий — см. `SECURITY.md`
(«Data lifecycle: erasure, retention, backups»).
