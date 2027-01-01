> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/architecture.md`](../../../docs/dev/architecture.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален с оговорками (оригинал частично обновлён)** (сходство текста оригинала с редакцией базы `a71223f4`: **94,2%**).

### Сверка с английским оригиналом 0.18.2

Тело перевода соответствует прежней редакции; ниже перечислены изменения разделов оригинала в 0.18.2.

- Прежний путь оригинала: `docs/ARCHITECTURE.md` → текущий путь: `docs/dev/architecture.md`.
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **94,2%**.
- Для точного содержания этих разделов используйте английский оригинал: [`docs/dev/architecture.md`](../../../docs/dev/architecture.md).

# Health Assistant — Техническая архитектура

Health Assistant — это self-hosted open-source-платформа для централизации данных о здоровье и медицинских записях. В данном документе описана техническая архитектура: бэкенд на FastAPI, модель данных PostgreSQL + TimescaleDB, слой хранения HL7 FHIR R4 с движком биомаркеров, конвейер обработки AI/OCR и фронтенд на React. Таблица технологического стека находится в [README](../../../README.md).

## Диаграмма системы

```mermaid
flowchart LR
    subgraph Clients
        FE[React PWA<br/>Vite + Zustand]
        RN[Mobile / custom clients<br/>via Bridge SDKs]
    end
    subgraph Server["FastAPI server"]
        API[REST + WebSocket<br/>+ FHIR R4 facade]
        W[Celery worker + beat<br/>OCR · extraction · sync · reminders]
    end
    subgraph Datastore
        PG[(PostgreSQL + TimescaleDB<br/>records + telemetry)]
        RQ[(Redis<br/>queue + pub/sub)]
    end
    LLM[Your LLM<br/>OpenAI-compatible]
    INT[Integrations<br/>FHIR server · Webhook · MCP]

    FE --> API
    RN --> API
    INT --> API
    API <--> PG
    API <--> RQ <--> W
    W <--> PG
    W --> LLM
```

Фронтенд обращается к **доменным эндпоинтам**, оптимизированным под UI; внешние системы (FHIR-сервер больницы, отправитель вебхуков) обращаются к **FHIR R4 фасаду**. Оба интерфейса работают поверх одних и тех же реляционных таблиц с расширением FHIR — двойной записи (dual-write) нет.

## Структура репозитория

```
core/
├── backend/       # FastAPI app (app/), alembic migrations, tests/, scripts/
├── integrations/  # bridge client SDK satellites (python/ts/kotlin) — the extension subsystem itself lives in backend/app/extensions/
├── frontend/      # React 18 + Vite + TS + Tailwind + Zustand
├── docs/          # this documentation (docs-tree.json = website nav)
├── docker/        # compose flavors + init scripts
└── scripts/       # run-dev.sh, install.sh, backup.sh, version_manager.py, …
```

## Схема базы данных

### Базовые модели (`app/models/`)

- **tenants**: Multi-тенантная изоляция (id, name, settings)
- **users**: Идентификация и аутентификация (id, tenant_id, email, role, settings)
- **fhir_organizations**: Иерархическая группировка (id, tenant_id, name, org_type, part_of_id, created_at, updated_at, deleted_at)
- **fhir_patients**: Клинические профили (id, tenant_id, user_id, name, gender, birth_date, mrn)
- **clinical_event_types**: Шаблон для конкретных health journey. Содержит `metadata_schema` для динамического рендеринга полей, `schedule_kind` для рендеринга календаря и NOT NULL `category_concept_id` FK → `concepts.id` (event_category). См. [CLINICAL_EVENTS.md](../../../docs/dev/clinical-events.md) для JSON-схемы сидирования и справочника полей.
- **clinical_events**: Долгосрочные health journey (patient_id, type_id, status, `event_metadata`). Эпизоды хранятся в дочерней таблице `clinical_event_occurrences` (прежний JSONB-столбец `occurrences` удалён — единый источник истины). См. [CLINICAL_EVENTS.md](../../../docs/dev/clinical-events.md).
- **event_examination_links**: Связь «многие-ко-многим» между событиями и осмотрами с клиническим обоснованием.
- **examinations**: Контейнеры клинических визитов (id, patient_id, organization_id, examination_date, notes, patient_notes, `category_concept_id` FK → `concepts.id`)
- **doctors**: Профили команды ухода (id, tenant_id, user_id, name, `specialty_concept_id` FK → `concepts.id`, license_number, contact_info)
- **documents**: Учёт файлов (id, owner_id, filename, file_path, status, progress, extracted_text, entities, `category_concept_id` FK → `concepts.id`)
- **fhir_observations**: Биомаркеры/показатели (id, `patient_id` FK → `fhir_patients.id` ON DELETE CASCADE, `document_id` FK → `documents.id` ON DELETE SET NULL, biomarker_id, raw_value, normalized_value, relative_score, effective_datetime). Числовые результаты хранятся в `value_quantity`, свободный текст — в `value_string`, категориальные значения STATE-биомаркеров — в `value_codeableConcept`. Панели с несколькими состояниями используют `component[]`.
- **units**: Умные единицы с логикой конвертации (id, symbol, quantity_type, conversion_multiplier)
- **biomarker_definitions**: Глобальный каталог (id, slug, coding_system, code, name, aliases, preferred_unit_id, `class_concept_id` FK → `concepts.id`, дискриминатор `value_type` `quantity|state`, `supports_multi_state` для панелей component[]). STATE-биомаркеры имеют связующую таблицу `allowed_states` с флагами `is_normal`. См. [STATE_BIOMARKERS.md](../../../docs/dev/state-biomarkers.md).
- **biomarker_states**: Универсальный каталог категориальных значений биомаркеров (Positive/Negative/Detected/...) на основе HL7 v3-ObservationInterpretation, SNOMED CT и FHIR DataAbsentReason. Ссылается из STATE-биомаркеров через `biomarker_allowed_states`.
- **laboratories**: Учёт источников лабораторных отчётов (id, name, location)
- **telemetry_data**: Гипертаблица TimescaleDB в длинном формате — одна строка на `(timestamp, device, slug)` с `value` + `unit`, составной PK `(id, timestamp)`, `tenant_id`/`patient_id` NOT NULL. Новый метрический показатель — это только добавление строки (`BiomarkerDefinition.is_telemetry`), никогда DDL. Агрегатная лестница (`telemetry_hourly`/`_daily`/`_monthly`, realtime, 7-дневные чанки, политики refresh + 2-летний retention) создаётся один раз миграцией `0002_telemetry`.
- **concepts** + **concept_kind_tags** + **concept_edges**: единая многоуровневая таксономия / граф знаний, классифицирующая все перечисленные выше сущности. Одна концепция несёт несколько доменных тегов (напр. "Blood Laboratory" — это одновременно категория осмотра, класс биомаркера и категория документа). См. [TAXONOMY.md](../../../docs/dev/taxonomy.md).

- **notification_triggers**: Правила планирования напоминаний TIME/RECURRING (приём лекарств / осмотр). `TriggerType.EVENT` и устаревший хук `biomarker_update` были удалены (используйте движок правил ниже).
- **notifications**: Неизменяемое событие **уведомления** (1 строка на каждое срабатывание). Source/category/severity/type, title/body/payload, nullable `patient_id`/`tenant_id` для системных рассылок, опциональные `communication_id` + `trigger_id`.
- **notification_recipients**: Состояние входящих (N строк, 1 на каждого определённого пользователя). `user_id`, `status` (unread/read/dismissed). Индекс `(user_id, status)`.
- **notification_deliveries**: Журнал доставки по каналам (N строк на получателя). `channel` (IN_APP/PUSH/EMAIL/SMS), `status` (pending/sent/delivered/failed), метки времени, ошибка.
- **notification_rules**: Событийные правила порогов биомаркеров — заменяет удалённую таблицу `alerts`. Вычисляются при приёме наблюдения (`fhir_service.create_observation` → `evaluate_and_fire`).
- **notification_subscriptions**: Учётные данные Web Push (VAPID) на пользователя. Автоматическое удаление недействительных конечных точек при HTTP 410/404.
- **user_integrations** + **integration_credentials** + **integration_sync_state**: фреймворк коннекторов. `user_integrations.user_config` — это **только конфигурация**; запечатанные секреты хранятся в `integration_credentials` (один слот на `(instance, kind)` — `oauth2|api_key|signed`, шифровальная обёртка at-rest в `sealed_blob`, отпечаток ключа в `kid`, `scopes`, срок действия access/refresh, `rotated_at`/`revoked_at`), а курсоры + состояние синхронизации хранятся в `integration_sync_state` (`stream` = `observations|documents|appointments|labs|telemetry`, `cursor_key` для под-курсоров, привязанных к провайдеру, `cursor_kind` = `timestamp|page_token|etag|commit`, `cursor_value`, `last_success_at`/`last_error_at`/`last_error_class`, `consecutive_failures`, `next_retry_at`). Backoff — это данные: beat читает `next_retry_at`. Каждая запись коннектора проходит через `services/integrations/integration_ingest.py`.
- **proposals** + **proposal_kinds**: единственное хранилище предложений «человек в контуре». Каждая AI-предложенная запись — карточки чата, спецификации `pull_hitl_proposals` расширений, задания автоматизации — это одна строка: `source` (`chat|extension|automation`, CHECK-mirrored) + `source_ref` (сообщение чата / экземпляр интеграции / задание) + `ordinal` (порядок карточки), `kind_id` FK → сидированный словарь `proposal_kinds`, `status` (семисостояточный автомат `proposed|approved|rejected|applied|failed|expired|superseded`), версионированный документ карточки (`payload` + `payload_schema_version`), утверждённый пользователем `final_payload`, уникальный в рамках тенанта `dedup_key`, метки времени состояний и `resolution_trace` уровня аудита. `proposal_kinds` сидируется при запуске из `contracts/hitl-proposal-kinds.json` (канонический в наборе общих контрактов семейства, вендорится в `backend/app/extensions/`); новый вид — это запись в контракте плюс строка, никогда DDL.
- **erasure_requests**: реестр удаления данных субъекта. `subject_type` (`user|patient|tenant`, CHECK-mirrored), `subject_id`, `requested_by`, `status` (`queued|running|done|failed|dry_run_done`), `dry_run`, отчёт о влиянии упорядоченного обхода (`report` + `report_schema_version`) и метки времени выполнения. Строки `done` воспроизводятся при каждом восстановлении, чтобы резервная копия не могла возродить удалённого субъекта; `tenant_id` nullable (`ON DELETE SET NULL`), чтобы удаление тенанта переживало сам тенант.

- **retention_policies**: политики хранения как данные, редактируемые оператором — `scope` (`class|table`) + `scope_value`, `action` (`delete|anonymize`), `days`, `timestamp_column`, `enabled`. Сидируются при запуске (только insert-missing), читаются ежедневным джобом `apply_retention_policies` и прунером чекпоинтов; окно хранения не зашито в коде и не задаётся через env.

### Управление схемой

Схема построена по принципу **model-first**: `backend/app/models/` — единственный источник истины, и каждая миграция точно соответствует ей.

- **Одна линейная цепочка** в `backend/alembic/versions/`, сжатая в
  `0001_baseline` на 2026-10-21. Идентификаторы ревизий последовательные
  (`NNNN_slug`, с нулевым дополнением до четырёх цифр) — мнемонические идентификаторы отменены.
  `0001_baseline` воспроизводит модели (65 таблиц, Timescale-гипертаблица,
  расширения, индексы выражений) и не содержит структуры CAGG;
  `0002_telemetry` создаёт лестницу замороженных агрегатов. DDL-ревизии
  сериализуются через **единственную миграционную полосу**: параллельная ветка делает rebase
  и перенумерацию на новую head перед коммитом.
- **`naming_convention` на `Base.metadata`** генерирует имена всех ограничений и
  индексов (`pk_`, `fk_`, `ck_`, `uq_`, `ix_`). Имена ограничений на стороне модели
  — в краткой форме; `op.drop_constraint` принимает краткое имя, никогда не сгенерированное.
- **Шлюз дрейфа** (`tests/test_schema_drift_gate.py`): autogenerate против
  базы данных, мигрированной до head, должен давать пустой diff — изменение модели без
  миграции (или наоборот) приводит к падению тестов. Шлюз покрывает DDL, принадлежащий моделям;
  объекты TimescaleDB защищены `tests/test_telemetry_caggs.py`, а
  индексы поиска на raw-SQL — тестом их существования в
  `tests/test_schema_parameters.py`.
- **Паритет словаря** (`tests/test_enum_check_parity.py`): каждый enum-столбец
  — это `StrEnum`, зеркально отражённый в БД (нативные метки PG enum или CHECK, если
  обычный столбец несёт словарь). Добавление члена без расширения
  зеркала приводит к падению.
- **Инвентарь JSONB** (`contracts/data-model.jsonb-inventory.txt`): каждый
  JSON/JSONB-столбец классифицирован как `keep-open` (открытые полезные нагрузки: блоки LLM, структуры FHIR,
  документы макета) или `typed-out` (контракт, который становится типизированными
  столбцами). Шлюз D5 читает файл.
- **Тенантность**: `TenantMixin` — `NOT NULL` с `ON DELETE CASCADE`;
  `SystemScopeTenantMixin` — явное исключение на уровне таблицы для таблиц,
  где системные/глобальные строки смешаны со строками тенанта (сидированная таксономия, каталоги,
  глобальные врачи, системные события аудита). Тенантность
  гипертаблицы — задокументированное отличие Timescale; именованная задача очистки отвечает за неё.
- **Tombstones**: жёсткое удаление — по умолчанию. `deleted_at` существует только на
  ресурсах, экспортируемых в FHIR-R4, где удалённый ресурс должен отвечать
  `410 Gone`; набор зафиксирован в `tests/test_schema_parameters.py` и
  `tests/test_data_lifecycle.py` (второй также фиксирует само использование `SoftDeleteMixin`).
- **Инвентари жизненного цикла и словаря**: каждая таблица классифицирована
  как `record|operational|transient` в `contracts/data-model.lifecycle.txt`
  и отражена в
  `app/core/data_lifecycle.py`; каждый JSONB-столбец классифицирован в
  `contracts/data-model.jsonb-inventory.txt` (шлюз D5). Классы управляют
  обходчиком стирания (`app/services/data_lifecycle/erasure.py`) и задачами удержания
  (`app/services/data_lifecycle/retention_service.py`).
- **Шлюз именования (D7, строгий)**: `scripts/check-data-model.sh --self` запускает этот
  репозиторий в **строгом** режиме — все семь проверок семейства (D1–D7) зелёные с
  нулевым числом находок. Словарь D7 — это файл данных
  `scripts/check-data-model.patterns.txt` (`legacy`, `deprecated`, `old_*`,
  `*_v2`, `TODO(ai-refactor)`), сканируемый по `backend/app` + `frontend/src`;
  это данные, а не код, поэтому шлюз никогда не может совпасть с собственными паттернами.
  Актуальное понятие именуется без этих слов — единственные санкционированные
  исключения несут строковый pragma `# gate-allow: *, <reason>`: пара записей аудита
  изменений (`old_value`/`new_value`, контракт diff, а не legacy

shape) и подпуть пакета `react-grid-layout/legacy`. Устаревшие формы
  имеют собственную секцию в `tests/test_retired_shapes.py` (`chat_messages.tasks`
  удалено, нет `priority`/хранящегося `is_active` в `ai_task_assignments`, нет
  JSONB-курсорных хелперов, один реестр задач).
- **Гейт без легаси, специфичный для репозитория**: `scripts/check-no-legacy.sh`
  добавляет только то, что D7 не видит — **N1** каждый файл в `frontend/src/components/**`
  достижим из реальной точки входа (сканирование нулевых импортеров,
  `scripts/lib/check_frontend_importers.py`), **N2** ровно один lockfile фронтенда
  (`pnpm-lock.yaml`), **N3** задокументированные счётчики совпадают с кодом
  (`backend/scripts/check_docs_counts.py`: 20 FHIR-ресурсов, 44 модуля роутеров,
  358 обработчиков), **N4** устаревшие формы схемы программы остаются удалёнными,
  **N5** удалённые дублирующиеся/мёртвые поверхности никогда не возвращаются
  (`scripts/gate-patterns/deleted-surfaces.txt`), **N6** одна регистрация
  service-worker и настоящий catch-all для 404, **N7** устаревшая терминология
  провайдер-проб `supports_*` никогда не возвращается
  (`scripts/gate-patterns/retired-probes.txt`). Его самопроверка размещает один
  красный хост на каждую проверку.
- **Сброс**: `./scripts/reset-dev-db.sh` — единственный поддерживаемый dev-сброс
  (стирает том Postgres, пересоздаёт базы данных и выполняет
  `alembic upgrade head`). Сквош разрушителен по замыслу; он появился
  **после** публикации v0.8.0, поэтому в базе данных v0.8.0 зафиксирована
  ревизия, которая больше не существует. Такие базы данных отклоняются
  preflight-проверкой в `alembic/env.py` с указанием поддерживаемых путей
  (новая установка, либо резервная копия и восстановление в новую базу pg16) — см.
  [INSTALL.md → Обновление с v0.8.0](../../../docs/user/install.md#upgrading-from-v080).

#### Заметки о миграциях (новые сверху)

**2026-11-10 — `0014_audit_chain` (доказательство неизменяемости журнала аудита).**
Добавляет цепочку хэшей в `audit_events` — `chain_key` (`"system"` для
цепочки NULL-тенанта, `"t:<tenant_id>"` для цепочки тенанта; ключ на уровне
строки вместо уникальности `(tenant_id, seq)`, чтобы в системной цепочке не
было дыр из-за различий NULL), `seq` (нумерация с 1 в пределах цепочки),
`prev_hash` (генезис: 64 нуля) и `entry_hash` (канонический SHA-256 по
неизменяемым полям) — с `unique (chain_key, seq)` (удалённая средняя строка
оставляет обнаруживаемый разрыв, а не перенумерованный хвост), плюс
`audit_chain_heads` (одна строка на цепочку: блокировка добавления + якорь
хэша головы; `tenant_id` отражает тенант цепочки, чтобы цепочка удалённого
тенанта исчезала целиком через CASCADE). Существующие строки заполняются
задним числом по цепочкам в порядке `(created_at, id)` канонической функцией
добавления; цепочка доказывает целостность последовательности
только-добавление (изменяемая нагрузка — исполнитель + диффы — по замыслу
находится вне хэша, чтобы санкционированное стирание/анонимизация по
политике хранения никогда не вызывали ложных тревог). Жизненный цикл:
`audit_chain_heads :: operational` (отключённая строка хранения фиксирует
«живёт столько, сколько живёт её цепочка»). Откат удаляет ограничение,
четыре столбца и таблицу голов.

**2026-10-24 — `0008_extension_sources` (канал импортированных расширений).**
Четыре таблицы, обеспечивающие канал импорта T2/T3 (персистентность хартии
расширений): `extension_sources` (зарегистрированные источники — `kind
git|file|registry`, `uri`, зафиксированный `ref_spec`, ссылка на слот
секрета `auth_secret_ref`, `trust_tier T2|T3`, `enabled`, столбцы ошибок
получения; nullable `tenant_id` для системных источников, иначе CASCADE),
`extension_source_versions` (**неизменяемое** содержимое с зафиксированным
дайджестом — `digest`/`manifest_digest`, JSONB-обёртка `envelope`,
`contract_version`, машина состояний `pending|approved|rejected|revoked` и
типизированная `reason`, которую отклонённая регистрация хранит в строке;
уникальность по `(source_id, digest)` — изменение дайджеста создаёт НОВУЮ
строку, требующую повторного одобрения), `extension_consents` (одно решение
на `(user, version, capability)` — `granted|denied` + `scope_json`; согласие
привязано к ДАЙДЖЕСТУ манифеста, поэтому обновления запрашивают заново) и
`extension_isolation_posture` (доказательства на `(version, host_profile)`:
`requested_tier` против `derived_tier` — `contract.derive_tier` — единственная
функция вывода — плюс JSONB-поле `posture` с оценкой DETECTION;
`operational`). Классы жизненного цикла: sources/versions/consents —
`record`, posture — `operational` (record 53 / operational 23 / transient 1).
Откат удаляет все четыре таблицы и восстанавливает структуру `0007`.

**2026-10-22 — `0007_data_lifecycle` (реестр стирания + политики хранения).**
Две таблицы: `erasure_requests` (запись о стирании данных субъекта и реестр
времени восстановления; `subject_type user|patient|tenant`, `status
queued|running|done|failed|dry_run_done`, `dry_run`, версионированный
`report` JSONB, nullable `tenant_id ON DELETE SET NULL`, чтобы стирание
тенанта переживало его удаление) и `retention_policies` (область
`class|table`, действие `delete|anonymize`, `days`, `timestamp_column`,
`enabled`; уникальность по `(scope, scope_value)`). Обходчик стирания,
ежедневные задачи хранения/очистки осиротевших и очиститель контрольных
точек читают эти строки; `AI_CHECKPOINT_RETENTION_DAYS` уничтожается (строка
политики `checkpoints` — единственный источник). Откат удаляет обе таблицы;
строки политик пересидируются при запуске, никогда не восстанавливаются DDL.
Инвентаризация жизненного цикла становится полной (record 49 / operational
22 / transient 1), и гейт D6 становится зелёным.

**2026-10-22 — `0006_connector_framework` (типизированные учётные данные + синхронизация первого класса).** Две новые таблицы и одна типизированная колонка:
`integration_credentials` (запечатанные слоты учётных данных — шифртекст + `kid` +
`scopes` + срок действия + `rotated_at`/`revoked_at`, уникальные по
`(user_integration_id, kind)`) и `integration_sync_state` (курсор по
`(integration, stream, cursor_key)` + строка состояния с
`cursor_kind/current_value`, `consecutive_failures` и `next_retry_at`),
плюс `integration_sync_logs.error_class` (типизированный класс сбоя — коды хартии
плюс только движковые `mapping_gap`/`credential`). Старый
JSONB-мешок курсоров `user_config["_sync_state"]` **не заполняется задним числом**:
методы JSONB `get_sync_cursor`/`set_sync_cursor` SDK удалены в пользу
API `get_cursor`/`set_cursor`, основанного на строках, а `alembic downgrade
0005_telemetry_unified` удаляет обе таблицы и колонку журнала. В инвентарь
жизненного цикла добавляются `integration_credentials :: record` и
`integration_sync_state :: operational`.

**2026-10-21 — `0004_proposals_unified` (единое хранилище предложений «человек в контуре»).**
`integration_proposals` заменяется на `proposals` (создание + копирование + удаление,
так что каждое ограничение/индекс несёт новое имя), а `chat_messages.tasks`
удаляется **без заменяющей колонки** — порядок хранится в
`proposals.ordinal`. Новая таблица добавляет `source`/`source_ref`/`ordinal`,
`kind_id` → новый сидированный справочник `proposal_kinds`, `payload` +
`payload_schema_version`, `final_payload`, уникальную для тенанта `dedup_key`,
`expires_at`/`resolved_at`/`applied_at`, `resolution_trace` и
`superseded_by`. Статус переходит в семисостоянную машину
(`proposed|approved|rejected|applied|failed|expired|superseded`, varchar +
зеркальный CHECK); миграция мапит `confirmed→applied`,
`dismissed→rejected`. Чат-карточки мигрируют из JSONB-массива (нерегистрированные
`task_type` удаляются), дедупликация переопределяется с per-integration на per-tenant,
а `alembic downgrade 0003_ai_task_registry` воссоздаёт
`integration_proposals` + `chat_messages.tasks` и перестраивает обе
из унифицированных строк.

**2026-10-21 — `0003_ai_task_registry` (реестр AI-задач, закон назначения,
аудит по каждому AI-вызову).** Три формы в одной ревизии:
`ai_task_defs` (сидированный словарь задач; строка `ai_task_assignments.task_type` →
FK `task_type_id`, устаревшие строки engine-task удалены), `ai_task_assignments`
получает `fallback_provider_id`/`fallback_model_id` + `revoked_at` и теряет
`priority`/`is_active`, а также создаётся `ai_call_logs`. Закон одного слота —
частичный уникальный индекс с `NULLS NOT DISTINCT` (PG15+; CI/dev/prod на PG16)
по `(tenant_id, user_id, task_type_id) WHERE revoked_at IS NULL`.
`alembic downgrade 0002_telemetry` восстанавливает предыдущую форму (два удалённых
назначения engine-task намеренно не воскрешаются). Требуется
`alembic upgrade head` в БД; существующие dev-БД обновляются без проблем
(устаревшие строки задач заполняются кодом, неизвестные удаляются).

**2026-10-21 — `0001_baseline` + `0002_telemetry` (сквош базовой ревизии,
замороженная лестница телеметрии).** 29 мнемонических ревизий → одна базовая;
принята конвенция именования; лестница CAGG создана один раз.

### Архитектура FHIR и движок биомаркеров (`app/models/fhir/`)

Проект следует стандарту **HL7 FHIR**, но расширяет его высокопроизводительным **Biomarker Engine**:
- **Patient**: демографические и административные данные.
- **Observation**: основная модель для биомаркеров. Связана с **BiomarkerDefinition** для стандартизированной идентификации.
- **Динамическая онтология**: приложение использует модульную систему клинической онтологии. Вместо жёсткого кодирования маппингов LOINC в Python администраторы могут импортировать обширные пользовательские каталоги (например, официальный Open Source Community Catalog через JSON). Все определения биомаркеров указывают точный Enum `CodingSystem` (например, `LOINC`, `SNOMED`, `CUSTOM`), что позволяет выполнять точную сериализацию FHIR JSON, пригодную для обеспечения внешнего взаимодействия. (См. [Ontology Catalog Schema](../../../docs/dev/ontology-catalog.md))
- **Нормализованное значение**: все измерения автоматически конвертируются в «единицу системы» с использованием множителей, управляемых базой данных, что обеспечивает плавные лонгитудинальные графики между различными лабораториями.
- **Относительный балл (0.0 - 1.0)**: отражает положение результата в пределах референсного диапазона конкретной лаборатории, что позволяет проводить анализ тенденций, независимый от лаборатории.
- **Клиническая группировка**: биомаркеры организованы в **панели** (например, Lipid Panel, CBC) через концепты `biomarker_panel`, связанные через `MEMBER_OF` `concept_edges` — см. [TAXONOMY.md](../../../docs/dev/taxonomy.md).

### Реестр каталогов и междоменный граф знаний (`app/catalogs/`)

Каждый клинический каталог (анатомия, таксономия/концепты, биомаркеры, препараты, аллергии, вакцины) соответствует единому **контракту CRUD/доступ по уровням scope/поиск/FHIR/рёбра** через декларативный `CatalogRegistry`. Каждый каталог регистрирует `CatalogDescriptor` (модель, адаптер сервиса, колонки поиска, связь концептов, тип конечной точки рёбер, резолвер, проектор FHIR, политика RBAC, метаданные UI) и получает унифицированный доступ через тонкий **мета-слой `/catalogs`** — `GET /catalogs` (список типов), `GET/POST/PUT/DELETE /catalogs/{type}[/{id}]`, `POST /catalogs/{type}/{id}/promote` (переход уровня scope), `GET /catalogs/{type}/{id}/history` (журнал аудита), `GET /catalogs/search?q=&types=`, и `GET /catalogs/{type}/{id}/relations`. Доступ основан на **владении через уровни scope** (`system`/`tenant`/`user`): любой пользователь может создавать записи (scope определяется из роли); каждая запись фиксируется в журнале аудита. Этот мета-слой **дополняет** доменные эндпоинты (`/biomarkers`, `/medications`, `/anatomy`, …); он не заменяет их.

Полиморфная таблица **`concept_edges`** является единственной системой междоменных связей. Рёбра полиморфно ссылаются на любую сущность (`src_type`/`src_id`/`dst_type`/`dst_id` — 11 значений `EdgeEndpointType`, 25 значений `ConceptRelationType`, включая `AFFECTS`, `TREATS`, `PREVENTS`, `MONITORS`, `MEMBER_OF`). **Рекурсивный обход CTE** (`app/services/catalog_graph_service.traverse()`) отвечает на многошаговые запросы вида «какой орган затрагивает этот биомаркер → какие заболевания затрагивают этот орган → какие препараты их лечат» — с ограничением глубины, устойчивостью к циклам, ограничением по тенанту. **Реестр резолверов конечных точек** (`concept_endpoint_resolver.py`, покрыто 8 из 11 типов) преобразует пары `(type, id)` в данные для отображения `{type, id, label, icon, color, kind}`, чтобы UI графа не нужно было знать каждую таблицу сущностей. Устаревшие таблицы `biomarker_relationships` + `biomarker_event_correlations` + `anatomy_relations` удалены — их семантика перенесена в `concept_edges`.

**Аналог в области пациента** — это унифицированный поиск инстансов (`app/instances/` + `GET /instances/search`), который аналогичен `search_catalogs`, но ищет *инстансы записей* (осмотры, препараты, наблюдения, документы, клинические события, аллергии, вакцины), а не *определения*. Реестр функций поиска `ILIKE` для каждой сущности (в области тенанта + пациента) распределяет запрос по запрошенным типам; безопасность обеспечивается централизованно на уровне эндпоинта (`check_patient_access` + 403 для обзора всего тенанта `USER`). Он поддерживает фронтенд-компоненты `InstancePicker` / `InstanceBrowseModal` — аналог каталожного `CatalogItemPicker` для записей пациента.

### Синхронизация телеметрии и IoT-устройств

Для обеспечения абсолютной конфиденциальности данных Health Assistant использует «headless»-архитектуру мобильной синхронизации, а не опрашивает сторонние облачные сервисы (такие как Google Fit или Apple iCloud).
Данные устройств высокой частоты направляются в TimescaleDB с помощью динамических флагов `is_telemetry` в определениях биомаркеров. Это позволяет быстро выполнять запросы к миллионам строк, избегая разрастания FHIR-наблюдений. **Примечание:** это архитектурный компромисс — телеметрические данные хранятся вне строгого соответствия FHIR по соображениям производительности и в настоящее время исключаются из стандартных FHIR-экспортов пациента.
Поставляемый интерфейс мобильного моста — это расширение [`health_assistant_bridge`](../../backend/app/extensions/builtin/health_assistant_bridge/), клиентские SDK-спутники которого находятся в [`integrations/health-assistant-bridge/`](../../integrations/health-assistant-bridge/) и поставляют Python + TS SDK для отправки данных о здоровье с устройства (Android Health Connect, iOS HealthKit) непосредственно на self-hosted-инстанс через стандартный Integrations Framework, полностью обходя сторонние облачные сервисы.

### Долгосрочное отслеживание здоровья

Health Assistant заполняет разрыв между разрозненными клиническими визитами и долгосрочными историями здоровья с помощью **движка событий на основе метаданных**:
- **Health journey**: события представляют health journey (например, беременность 9 месяцев или ортодонтическое лечение 2 года), охватывающий несколько осмотров.
- **Категоризированный опыт**: health journey группируются по клиническим категориям (Reproductive, Acute & Chronic, Routine и др.) со специализированными вкладками UI для фильтрации.
- **UI на основе схем**: вместо жёстко закодированной логики каждый тип health journey использует гибкую **схему метаданных JSONB**. Фронтенд динамически рендерит корректные поля ввода (числовые метрики, временные поля, булевы флаги) на основе этого шаблона.
- **Эпизоды/Случаи**: позволяют отслеживать конкретные моменты времени в рамках health journey (например, конкретную мигрень в рамках health journey хронической боли) с логированием времени и интенсивности с высокой точностью. См. [CLINICAL_EVENTS.md § Occurrences](../../../docs/dev/clinical-events.md#9-occurrences-point-in-time-episodes).
- **Картирование ассоциаций**: осмотры связываются с health journey с помощью поля `reason`, предоставляя клинический контекст того, как конкретный визит способствовал достижению общей цели здоровья.

## Система уведомлений

Унифицированная система уведомлений платформы — это многоисточниковая, многополучательная, многоканальная, ролево-осведомлённая платформа с доставкой в реальном времени. См. [NOTIFICATION_SYSTEM.md](../../../docs/dev/notification-system.md) для полной архитектуры.

- **Модель fan-out** (в стиле GitHub/Slack): одна неизменяемая строка события `Notification` → N строк состояния входящих `NotificationRecipient` → N строк журнала доставки по каналам `NotificationDelivery`. Единственный API `notification_service.emit()` — точка входа, которую вызывает каждый источник.
- **Многоисточниковость**: SCHEDULED (напоминания по расписанию), RULE (событийные пороги биомаркеров), AGENT (предложения «человек в контуре»), INTEGRATION (результаты синхронизации), CLINICAL (жизненный цикл клинических событий), SYSTEM (рассылки администраторов).
- **Разрешатель адресатов**: спецификации адресатов (`USER`/`PATIENT`/`DOCTOR`/`TENANT`/`SYSTEM`) раскрываются в конкретные `user_id`. PATIENT включает `user_id` пациента + команду наблюдения; ограничение по тенанту, поэтому id из других тенантов не разрешаются никому.
- **Доставка в реальном времени**: WebSocket `/ws/notifications` на пользователя поверх Redis pub/sub (канал `user:{id}:notifications`). Аутентификация по Bearer-подпротоколу; автоматическое переподключение с backoff и fallback-опрос на клиенте.
- **Каналы**: IN_APP (всегда; помечается DELIVERED при emit), PUSH (Web Push через VAPID; `pywebpush` из воркера Celery), EMAIL/SMS (заглушки).
- **Движок правил**: `NotificationRule` заменяет удалённые `AlertModel`/`/alerts/*`. Вычисляется при каждом поступлении наблюдения.
- **Связь с FHIR**: клинические источники (`RULE`/`CLINICAL`/`AGENT` с `patient_id`) пишут связанный ресурс `Communication` для экспозиции в клинической записи.
- **Web Push (VAPID)**: подписки на пользователя, самоочистка мёртвых эндпоинтов при 410/404, журнал доставки на каждого получателя, модальное окно «клик → детали» в админ-центре.

## AI / OCR Processing Pipeline

Health Assistant использует унифицированную, не зависящую от провайдера архитектуру ИИ. Для глубокого погружения в дизайн и способы расширения см. [AI_SYSTEM.md](../../../docs/user/ai-system.md).

1. **Ингест**: файл безопасно сохраняется и ставится в очередь фоновой задачи.
2. **Разрешение модели**: `AIProviderService` определяет активную модель для задачи (OCR/NLP) на основе конфигураций в БД и правил мультитенантности.
3. **Извлечение текста (OCR)**: `LangChainOCRProcessor` преобразует изображения/PDF/DICOM в текст Markdown.
4. **Пасс 1 — Маппинг каталога (NLP)**: `LangChainStructuredExtractor` сопоставляет извлечённые метрики со slug'ами существующего каталога.
5. **Пасс 2 — Генерация онтологии (NLP)**: генерирует стандартизированные определения для неизвестных метрик для автоматического расширения каталога.
6. **Детерминированная нормализация**: `MedicalProcessingService` выполняет конвертацию единиц и вычисляет `relative_score`.
7. **Персистентность**: сохраняет FHIR Observations с отслеживанием прогресса в реальном времени.

## Data Serialization & FHIR Interoperability

Внутренние модели — это **FHIR-обогащённые реляционные строки**: JSONB-колонки в форме FHIR (`code`, `subject`, `value_quantity`) *плюс* специфичные для приложения реляционные колонки (`biomarker_id`, `normalized_value`, `tenant_id`). Поскольку Движок биомаркеров требует реляционных колонок, приложение не хранит чистые FHIR-ресурсы. Каждая модель, следовательно, предоставляет **два пути сериализации**:

- **`to_dict()`** — форма ORM (snake_case + поля приложения). То, что возвращает REST API, потребляет фронтенд и читают инструменты ИИ. Не является валидным FHIR JSON.
- **`to_fhir_dict()`** — форма FHIR R4B (camelCase, валидный FHIR JSON). Строится и валидируется библиотекой **`fhir.resources`** (`Model(**fields).model_dump(by_alias=True, exclude_none=True, mode="json")`). Используется в функции экспорта/импорта.

**`fhir.resources` является единственным источником истины для FHIR-формы** на двух границах интероперабельности (`app/services/fhir/fhir_helpers.py` → `build_fhir_resource` / `parse_fhir_resource`):
- **Экспорт** (`to_fhir_dict()`): ORM → построение модели `fhir.resources` → канонический дамп. Валидация на этапе построения гарантирует соответствие спецификации. Цикл экспорта применяет политику **fail-loud** — ресурс, не прошедший валидацию, вызывает `ExportError` и прерывает резервную копию, чтобы данные никогда не терялись молча. (При этом строгая валидация на этапе записи не допускает попадания некорректных данных в базу данных изначально).
- **Импорт** (`fhir_converter.fhir_to_orm()`): канонический FHIR → `fhir.resources.model_validate()` (валидация + типизация) → dict в форме ORM. Некорректные ресурсы вызывают `FhirSerializationError` и пропускаются + логируются.

REST CRUD-путь (эндпоинты `/fhir/*` + `fhir_service.create_*`) **не** использует `fhir.resources` для парсинга — фронтенд работает с ORM-формой (snake_case), поэтому `create_*` лишь приводит типы (str→UUID/date, interpretation-list→string). При этом валидация на запись **выполняется**: каждый `create_*`/`update_*`, а также записи через интеграции и OCR, вызывают `assert_valid_fhir()` (→ `to_fhir_dict()`) перед сохранением, так что некорректный FHIR никогда не может быть сохранён; `FhirSerializationError` маппится на HTTP 400 или «пропустить и залогировать» в зависимости от пути. Парсинг FHIR канонического ввода происходит на границе импорта.

Низкоуровневые примитивы (`_clean`, `_as_list`, `build_meta`, `_normalize_timing`, `_extract_patient_id`, `_flatten_interpretation`) находятся в `app/services/fhir/fhir_helpers.py`. `validate_bundle()` (на уровне Bundle) остаётся в `fhir_converter.py`.

Телеметрия (`TelemetryDataModel`) намеренно исключена из FHIR-экспорта по дизайну (см. `TELEMETRY_AND_AGGREGATION.md`).

### FHIR Server Integration

Помимо экспорта/импорта (на основе файлов), Health Assistant может подключаться к **живому внешнему FHIR-серверу** как интеграция под SDK — референсный провайдер — `integrations/fhir_server/`. Он извлекает `Observation` пациента в Biomarker Engine:

- **Режимы аутентификации** (конфиг `auth_mode`): `smart` (запуск SMART-on-FHIR standalone + Dynamic Client Registration, для больниц/`r4.smarthealthit.org`) или `none` (без токена, для локального/открытого сервера вроде vanilla HAPI FHIR). Инстансы `smart` стартуют в `PENDING` до OAuth-колбэка; `none` сразу переходят в `ACTIVE`.
- **Извлечение** (`provider.pull_data`): ограниченный FHIR-запрос `Observation?_lastUpdated=gt<cursor>&_count=100&_sort=_lastUpdated[&patient][&category]` → каждый FHIR Observation маппится в `ObservationCreate` для **локального** пациента (`sdk/fhir.fhir_observation_to_create`) → существующий каскад маппинга биомаркеров резолвит `biomarker_id` и маршрутизирует телеметрию.
- Хелперы SDK для auth/HTTP/FHIR (`backend/app/extensions/sdk/{auth,http,fhir}.py`) переиспользуются любой облачной интеграцией и фасадом Stage 3 (см. ниже).

### FHIR R4 Facade

Health Assistant также **выступает** в роли соответствующего FHIR R4 REST-сервера на `/api/v1/fhir/R4/*` — это **поверхность интероперабельности** для внешних систем (FHIR-серверы, HL7-импортеры, задачи экспорта/импорта, клиенты SMART-on-FHIR). Фронтенд **не** использует фасад; он работает с доменными эндпоинтами (`/patients/*`, `/observations/*`, `/examinations/*` и т.д.), которые возвращают dict в форме ORM, оптимизированные для UI.

- **`GET /fhir/R4/metadata`** возвращает динамический CapabilityStatement, построенный на основе `RESOURCE_REGISTRY` (без аутентификации согласно спецификации FHIR; Cache-Control — 5 мин). Объявляет все зарегистрированные ресурсы + поддерживаемые взаимодействия + параметры поиска.
- **`GET /fhir/R4/{Resource}`** возвращает FHIR Bundle (`type=searchset`) с `total`, пагинацией `link[]` (self/first/last/previous/next) и `entry[]` в формате `{fullUrl, resource}`. Поддерживает стандартные параметры поиска (`_id`, `_lastUpdated`, `_count` с ограничением 250, `_sort`, `_format`), а также параметры конкретного ресурса (`patient`, `code`, `date`, `status`, `category`, …). По умолчанию ограничен рамками тенанта; строки с мягким удалением исключаются.
- **`GET /fhir/R4/{Resource}/{id}`** возвращает канонический FHIR JSON + заголовки `ETag`/`Last-Modified`. Чтение удалённых строк возвращает `410 Gone` (OperationOutcome) — семантика надгробной записи, а не `404 Not Found`.
- **`POST /fhir/R4/{Resource}`** принимает канонический FHIR JSON, валидирует через `fhir.resources`, возвращает `201 Created` + заголовок `Location` + каноническое тело. Записывает ресурс `Provenance`, ссылающийся на новую строку.
- **`PUT /fhir/R4/{Resource}/{id}`** — полная замена, инкрементирует `VersionedMixin.version`, возвращает 200 + каноническое тело.
- **`DELETE /fhir/R4/{Resource}/{id}`** — мягкое удаление (`deleted_at = now()`), возвращает `204 No Content`. Записывает финальный Provenance.

**19 зарегистрированных ресурсов**: Patient, Observation, Condition, EpisodeOfCare (← представление journey из ClinicalEvent), Encounter, AllergyIntolerance, MedicationStatement, MedicationRequest, Medication (каталог, только чтение через фасад), Immunization (записи доз пациента), DiagnosticReport, DocumentReference, Device, Communication, Organization, Practitioner, Provenance, CodeSystem, ValueSet. Последние два — **вычисляемые** терминологические ресурсы: они проецируют концепции видов заболеваний из таблицы `concepts` как единый FHIR-ресурс (без выделенной таблицы-основы) через хуки `read_fn`/`search_fn` на `ResourceEntry`. Condition и EpisodeOfCare оба проецируются из одной и той же строки `ClinicalEvent` (Condition = факт диагноза, EpisodeOfCare = лонгитюдное представление journey).

**Гибридное хранилище (без двойной записи)**: существующие таблицы стали каноническими в FHIR через проекции `to_fhir_dict()`. `Condition` ← `clinical_events` (управляемый метаданными JSONB остаётся нетронутым; проекция интерпретирует его согласно `metadata_schema`). `Encounter` ← `examinations` (модель и терминология UI не изменились — «Examination» — слово для пользователя, «Encounter» — FHIR-название). `DocumentReference` ← `documents` (вложение только метаданных; бинарные данные хранятся в хранилище приложения, ссылаются через `urn:ha-document:<id>`). Три **новые таблицы** хранят концепции, не имеющие аналога в таблицах приложения: `fhir_provenance` (неизменяемый, многоцелевой аудит), `fhir_devices` (справочная таблица, заполненная из `user_integrations`), `fhir_communications` (клиническая переписка, отличная от push-уведомлений).

**Дискриминатор намерения медикамента**: одна таблица `fhir_medications` обслуживает и MedicationStatement (`intent=statement`), и MedicationRequest (`intent=order|plan|proposal`). Фасад маршрутизирует на нужный FHIR-ресурс на основе колонки-дискриминатора.

**Provenance при записи**: каждый `POST`/`PUT`/`DELETE` фасада записывает `Provenance`, ссылающийся на затронутый ресурс (best-effort — никогда не прерывает родительскую запись при сбое Provenance). Агенты — это OAuth-клиент (API-токены несут `client_id`; отображение агента — `OAuth Client: <client_id>`) или интеграция.

**Аутентификация (только внешняя)**: фасад является публичной поверхностью взаимодействия и аутентифицирует внешние системы через OAuth2 **client-credentials** grant (`POST /api/v1/oauth/token`, RFC 6749 §4.4) с **SMART-on-FHIR scopes**. Клиенты, управляемые администратором (`POST /api/v1/oauth/clients` — UI администратора «API Clients»), привязаны к тенанту и несут выданные scopes; каждое CRUD-взаимодействие контролируется по scopes через `require_fhir_scopes` (чтение и запись для каждого ресурса), а клиенты со scope `patient/` ограничены compartment'ом своего привязанного пациента. Discovery по `GET /.well-known/smart-configuration` + расширение SMART в CapabilityStatement `rest.security`. **Сессионные JWT (фронтенд) отклоняются на фасаде; API-токены отклоняются на доменном REST API** — см. [API_LAYERS.md](../../../docs/dev/api-layers.md). Интерактивный OAuth2 *authorize* flow (контекст `user/`, `launch`) — это roadmap Stage-4; на данный момент фасад обслуживает backend-сервисные потоки через client-credentials.

**Формат ошибок**: каждый ответ с ошибкой — это FHIR-ресурс `OperationOutcome` с блоками `issue[]` (severity, code, diagnostics). Существующий глобальный обработчик исключений по-прежнему оборачивает неожиданные 500 с correlation id; специфичные для фасада ошибки маппятся на 400/404/405/410 с телом OperationOutcome.

Руководство разработчика: [FHIR_R4_FACADE.md](../../../docs/dev/fhir-r4-facade.md).

## Архитектура фронтенда

### Централизованный экстрактор данных (`useBiomarkers`)
Кастомный хук выступает единственным источником истины для всего рендеринга биомаркеров:
- **Толерантный к формату парсинг**: Обрабатывает известные, неизвестные и устаревшие форматы данных биомаркеров.
- **Обогащение определениями**: Загружает каталог определений биомаркеров один раз за сессию и обогащает каждую observation каноническим именем определения + UUID, так что `BiomarkerDefinition` является авторитетным источником как для идентификации, так и для отображения (а не сырой текст observation). Неотмеченные observation (без определения) помечаются и показывают popup для создания или привязки.
- **Многоперспективные представления**: Предоставляет динамическую логику группировки для трёх перспектив:
    - **По системе**: Клинические панели (напр., Heart Health, Liver Function).
    - **По техническому**: Технический источник (напр., Blood Lab, Imaging, Vitals).
    - **По осмотру**: Группировка по конкретным клиническим визитам.
- **Логика интерпретации**: Стандартизирует отображение флагов отклонений (High/Low) и референсных диапазонов.

### Управление состоянием (Zustand)
Слайсы находятся в `frontend/src/store/slices/` — их 10:
- **authSlice**: Управление сессией и идентичностью.
- **userSlice**: Профиль + предпочтения для текущего пользователя.
- **patientSlice**: Контекстные данные для текущего активного пациента.
- **tenantSlice** + **tenantSwitchSlice**: Текущий тенант + переключение контекста между тенантами (SYSTEM_ADMIN).
- **dashboardSlice**: Конфигурации макета и карточек.
- **uiSlice**: Глобальное управление модалками и уведомлениями.
- **aiConfigSlice**: Назначения AI-провайдера/модели (зеркало админ-UI).
- **chartSlice**: Общее состояние графиков (зум, активная серия).
- **settingsSlice**: Зеркало настроек приложения/пользователя.


### Перетаскиваемый дашборд
Использует `react-grid-layout` с персистентным backend-хранилищем для макетов. Пользователи могут настраивать, какие карточки биомаркеров, графики трендов и превью изображений отображаются для каждого пациента.

## Развёртывание

Полностью контейнеризированная среда через `docker-compose`:
- **Postgres/TimescaleDB**: Хранение основных данных и временных рядов.
- **Redis**: Брокер фоновых задач.
- **Celery Worker**: Выделенный узел обработки AI/OCR.
- **FastAPI**: Основной API-сервис.
- **React**: Раздаётся через Vite в разработке / Nginx в production.

Варианты развёртывания (автономный с встроенным гейтвеем vs. собственный прокси), TLS и чек-лист безопасности: [INSTALL.md](../../../docs/user/install.md).

## HTTP-поверхность безопасности (ограничение частоты + заголовки)

- **Ограничение частоты** — это семейный лимитер auth-kit (`nx_auth.ratelimit`)
  за `app/core/rate_limit.py`: счётчики фиксированного окна Redis,
  общие для всех воркеров uvicorn/Celery (ключи сохраняют форму `rl:*`),
  зафиксированный набор из пяти бакетов (`AUTH`, `AUTH_EMAIL`, `AI`, `MCP`, `DEFAULT`)
  и семейное правило **degrade-open** — отказ Redis логируется,
  и запросы пропускаются; лимитер никогда не является причиной отказа. Пороги
  по бакетам (`HA_RATELIMIT_{ENABLED,AUTH,AUTH_EMAIL,AI,MCP,DEFAULT}`, запросов
  в минуту; `0` отключает бакет; не задано — сохраняется значение по умолчанию
  для маршрута) и идентификация по IP (`HA_TRUSTED_PROXY_COUNT` — правые
  хопы `X-Forwarded-For`) не изменяются. Имена зависимостей
  (`rate_limit`, `rate_limit_user`, `rate_limit_integration`,
  `check_account_limit`) — тонкие обёртки над политикой кита.
- **Заголовки безопасности** поступают из `SecurityHeadersMiddleware`
  кита с политикой health: `nosniff`, `X-Frame-Options: DENY`
  (переопределения по маршруту имеют приоритет — инлайн-превью PDF
  ослабляется до `SAMEORIGIN`), `Referrer-Policy`, `Content-Security-Policy`
  в каждом ответе, и HSTS только если соединение клиента действительно
  пришло по TLS.
- **CSP имеет единый источник на каждый слой раздачи.** Тело политики
  находится в `backend/app/core/csp.py` (`DOCUMENT_CSP`) и выдаётся в
  ответах API middleware кита; документ SPA раздаётся вне API,
  поэтому production-образ фронтенда содержит идентичную политику в
  `frontend/public/serve.json` (применяется `serve`, пропускается
  встроенным nginx — там никогда не дублируется), а vite dev server
  содержит HMR-совместимый вариант в `frontend/vite.config.ts`
  (инлайн-преамбула React Refresh + `ws:` для HMR; production никогда
  не расширяет `script-src`/`connect-src`). `backend/tests/test_csp_headers.py`
  фиксирует две production-копии вместе и утверждает, что `index.html`
  не содержит инлайн-скриптов. Две намеренные отклонения Health
  от семейного шаблона: `blob:` в `img-src`/`media-src`/`worker-src`
  (превью документов/DICOM, создаваемые браузером) и `frame-ancestors 'self'`
  (same-origin инлайн-превью PDF, соответствующее его per-route
  `X-Frame-Options: SAMEORIGIN`). nginx остаётся внешним слоем
  для ограничений соединений, TLS и HSTS на границе.
