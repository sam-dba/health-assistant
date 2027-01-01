> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/development.md`](../../../docs/dev/development.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален с оговорками (оригинал частично обновлён)** (сходство текста оригинала с редакцией базы `a71223f4`: **96,1%**).

### Сверка с английским оригиналом 0.18.2

Тело перевода соответствует прежней редакции; ниже перечислены изменения разделов оригинала в 0.18.2.

- Прежний путь оригинала: `docs/DEVELOPMENT.md` → текущий путь: `docs/dev/development.md`.
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **96,1%**.
- Новые или переименованные заголовки разделов оригинала (1): «Brand assets».
- Для точного содержания этих разделов используйте английский оригинал: [`docs/dev/development.md`](../../../docs/dev/development.md).

# Health Assistant — руководство по разработке

Это руководство описывает локальную разработку для Health Assistant — self-hosted платформы открытых медицинских записей, построенной на FastAPI, React и PostgreSQL/TimescaleDB. См. [ARCHITECTURE.md](../../../docs/dev/architecture.md) для описания архитектуры системы.

## Настройка окружения разработки

### Быстрый старт

1. **Установите Docker** и Docker Compose на вашей системе, если вы ещё этого не сделали.
2. **Склонируйте проект:**
   ```bash
   git clone https://github.com/health-assistant-io/health-assistant.git
   cd health-assistant
   ```
3. **Настройте окружение:**
   Скопируйте файл примера Docker-окружения в `.env` в корневом каталоге и обновите его своими значениями (например, добавьте `OPENAI_API_KEY`):
   ```bash
   cp .env.example .env
   ```
4. **Запустите базу данных:**
   ```bash
   docker compose --env-file .env -f docker/docker-compose.dev-db.yml up -d
   ```
5. **Запустите приложение в режиме разработки:**
   Выполните единый скрипт разработки:
   ```bash
   ./scripts/run-dev.sh
   ```
6. **Откройте приложение:**
   После завершения запуска сервисов скриптом откройте веб-браузер и перейдите по адресам:
   - **Основное приложение (фронтенд):** [http://localhost:3000](http://localhost:3000) — *Основной пользовательский интерфейс, в котором вы взаимодействуете с Health Assistant.*
   - **Документация API (бэкенд):** [http://localhost:8000/docs](http://localhost:8000/docs) — *Интерактивная документация для разработчиков по API бэкенда.*
   - **Flower (мониторинг Celery):** [http://localhost:5555](http://localhost:5555) — *Просмотр в реальном времени фоновых воркеров, очередей и истории задач.*

   **Worktrees:** `.env` (и `backend/.env.test`) не отслеживаются и не разделяются между git worktrees. Скопируйте `.env` из основного checkout, либо передайте `--env-file /path/to/primary/.env`. `run-dev.sh` теперь завершается с ошибкой, если окружение не настроено, если настроенный порт Postgres/Redis не совпадает с портом запущенных dev-контейнеров, или если сервис недоступен — вместо того чтобы позволять Alembic и воркеру повторять запросы к `localhost:5432` по умолчанию. Используйте `--no-env-check` только для намеренно внешнего БД/кэша.

   Единый скрипт (`scripts/run-dev.sh`) запускает все dev-процессы под управлением [honcho](https://github.com/nickstenxing/honcho) с использованием `Procfile.dev`: `backend`, `worker`, `beat`, `flower` и `frontend`. Одно нажатие `Ctrl+C` корректно останавливает все процессы, а если какой-либо процесс аварийно завершится, honcho остановит остальные, чтобы вы сразу увидели ошибку в терминале. Чтобы запустить только один процесс (например, воркер): `honcho start worker -f Procfile.dev`.

   **Учётные данные администратора для разработки:** скрипт создаёт
   `admin@healthassistant.local` / `devadmin12345` (SYSTEM_ADMIN), чтобы вы
   могли пропустить вход — пароль соответствует политике минимальной длины 10 символов
   (старый `admin123` больше не проходит валидацию).
   Dev-БД подключается как `POSTGRES_USER=neuronection_health_owner` (переименование
   роли H6) — если в `.env` из более раннего checkout всё ещё указано `admin`, обновите его.

   **Тестирование мастера настройки при первом запуске:** передайте `--no-admin` и начните
   с чистой БД:

   ```bash
   ./scripts/reset-dev-db.sh -y --migrate
   ```

   ```bash
   ./scripts/run-dev.sh --no-admin
   ```

   В приложении теперь нет ни одного пользователя, поэтому при переходе на http://localhost:3000 вы будете перенаправлены
   на `/setup`. (В dev/test-инстансах токен настройки пропускается; в production он обязателен.)

**Очистка dev-базы данных:** когда миграция расходится с вашей локальной схемой или сидированные данные попадают в некорректное состояние, `scripts/reset-dev-db.sh` останавливает dev-контейнеры Postgres + Redis, удаляет их тома и поднимает новую пустую базу данных + кэш (скрипт запрашивает подтверждение перед удалением и ждёт, пока Postgres станет доступен). Флаги: `-y` (пропустить подтверждение), `--keep-redis`, `--no-start`, `--migrate`, `--purge-dangling`.
   Затем запустите `./scripts/run-dev.sh` — он повторно применяет встроенный пакет сидирования на новой базе.

   ```bash
   ./scripts/reset-dev-db.sh -y        # wipe + restart the dev DB stack
   ./scripts/reset-dev-db.sh -y --migrate   # also apply migrations so pytest works immediately
   ```

### Альтернатива: разработка полностью в Docker

Если вы предпочитаете запускать весь dev-стек (включая код бэкенда и фронтенда) внутри Docker-контейнеров с примонтированными томами, используйте скрипт `run-docker.sh` или файл `docker-compose.dev.yml` напрямую:

```bash
# Using the helper script:
./scripts/run-docker.sh

# Or using docker compose directly:
docker compose --env-file .env -f docker/docker-compose.dev.yml up --build
```
*(Примечание: этот подход полностью изолирует вашу среду, но hot-reload может работать чуть медленнее в зависимости от производительности обмена файлами между вашей ОС и Docker).*

### Конфигурация окружения
- **Бэкенд**: для AI-функций нужен провайдер — `OPENAI_API_KEY` — самый быстрый путь, но подойдёт любой OpenAI-совместимый эндпоинт, а провайдеры можно настроить для каждого тенанта во время выполнения (см. [AI_SYSTEM.md](../../../docs/user/ai-system.md)). Всё остальное работает без него.
- **Фронтенд**: настраивается через `VITE_API_URL`.

Требования: **Python 3.12+** (uv управляет окружением бэкенда — `uv sync --frozen`, `uv run …`) и **Node 26+** для фронтенда.

### Ручной запуск

Рекомендуемый путь — `./scripts/run-dev.sh` (он управляет всеми 5 процессами через honcho). Если нужно запускать сервисы по отдельности, вам придётся вручную воспроизвести его окружение — и помните, что запуск только `uvicorn` без воркера означает, что фоновые задачи (OCR, экспорт, импорт, уведомления, синхронизация интеграций) будут молча накапливаться в очереди и никогда не выполняться.

#### Бэкенд

```bash
cd backend
# (uv manages the environment)
export PYTHONPATH=.:../   # ../ so `integrations.*` resolves
uvicorn app.main:app --reload
```

#### Фронтенд

```bash
cd frontend
pnpm run dev
```

#### Celery Worker + Beat + Flower

```bash
cd backend
# (uv manages the environment)
export PYTHONPATH=.:../

celery -A app.workers.celery_app worker --loglevel=info
# In a separate shell:
celery -A app.workers.celery_app beat --loglevel=info
# And another for monitoring (http://localhost:5555):
celery -A app.workers.celery_app flower --port=5555
```

## Тестирование

### Бэкенд

Сюит `pytest` асинхронно тестирует эндпоинты FastAPI-бэкенда.

```bash
# Run the entire test suite
./backend/run-tests.sh

# With coverage
./backend/run-tests.sh --coverage
```

### Фронтенд

```bash
# Unit tests (vitest + jsdom; CI runs exactly this — non-watch)
pnpm exec vitest run

# Build check
pnpm run build

# Lint check
pnpm run lint
```

### Интернационализация (i18n)

В UI поставляются локали `en` (эталон), `el`, `es`, `de`, `fr` и `zh-Hans`,
каталогизированные как один JSON-файл с вложенным пространством имён на каждый
локаль под `frontend/src/locales/` (`en.json`, `el.json`, …). Менеджер — семейный
инструмент, поддерживаемый побайтово идентичным семейному шаблону переводов
гейтом дрейфа связывания — редактируйте `scripts/translations/translations.toml`,
а не скрипт.

```bash
# CI gate: fails on a missing, empty or orphan key in any shipped locale
python3 scripts/translations/check_translations.py
# H3-substitute Chinese gate (Traditional characters, 您/你 mixing, placeholders)
node scripts/check-zh-hans.mjs --self-test && node scripts/check-zh-hans.mjs
# inside frontend/: pnpm i18n · pnpm i18n:review · pnpm i18n:fix

# LLM flows (-fix/-review) need TRANSLATION_API_KEY / TRANSLATION_MODEL in .env;
# bootstrap the file with --init-env. Prompts and family glossaries live in
# scripts/translations/prompts/ — repo additions go in *.local.* files only.
```

Правила, поддерживающие целостность каталога:

- Каждый `t('key')` должен существовать в `en.json`; `frontend/src/tests/i18n.audit.test.ts`
  обеспечивает это, а также полноту ключей по CLDR для каждой поставляемой локали
  (`es`/`fr` добавляют `_many`, `zh-Hans` содержит только `_other`), идентичные
  плейсхолдеры интерполяции, и **нижнюю границу для каждой динамической группы**
  (форма ``t(`prefix.${value}`)`` должна соответствовать ключам каталога либо быть
  указана как осознанно управляемая значением).
- Каждый ключ, который **бэкенд** выдаёт для отображаемого текста — `label_key` каталога,
  определения/категории/опции настроек, заголовки и описания шагов мастера настройки,
  сидированные slug типа/категории событий — валидируется
  `backend/tests/test_frontend_i18n_keys.py`. Эти ключи, выдаваемые сервером, отображаются
  как сырые ключи, если их нет в каталоге, и ни один словарь или сканирование TSX
  их не увидит.
- Значения справочного каталога (языки, страны) **не являются** ключами перевода
  (политика языковых семей): опции enum не несут `label_key` и разрешаются через
  `languageOptionLabel()` / `languageDisplayName()`.
- Даты и числа проходят через `frontend/src/lib/dateFormats.ts`
  (`formatDate(date, DATE_SHORT)`, `formatTimestamp`, `formatNumber`,
  `uiLocale()`). Никогда не пишите сырой паттерн date-fns (`'MMM d'`) или
  `toLocale*String()` без локали: `src/tests/i18n.dateFormats.test.ts` падает
  на обоих случаях, потому что они следуют локали браузера, а не языку приложения.
- Жёстко закодированный текст ограничен: `src/tests/i18n.literals.test.ts` сравнивает
  текстовые узлы JSX и литералы `title`/`placeholder`/`aria-label`/`alt` с
  `i18n.literals.baseline.json`. Новый текст должен проходить через `t()`; после
  конвертации снизьте базовую линию с помощью
  `I18N_LITERALS_UPDATE=1 pnpm exec vitest run src/tests/i18n.literals.test.ts`.
- Каждый ключ должен быть **достижим**: `python3 scripts/translations/inventory.py`
  классифицирует каталог как статический / серверный / динамический / мёртвый, и
  `--check` роняет CI при недостижимом ключе — устаревший ключ переживает переименования
  и продолжает врать о полноте. `--write-baseline` фиксирует намеренную отсрочку;
  базовая линия начинается пустой и должна оставаться таковой.
- Класс жёстко закодированного текста — тот, который не виден ни одной словарной проверке.
  Он ограничен `i18n.literals.test.ts` (см. выше) и должен быть сконвертирован,
  а не отложен.
- Поставляемые языки живут в **одном реестре локалей**
  (`src/lib/locales.ts`); `src/tests/i18n.registry.test.ts` связывает ресурсы i18n,
  языковые меню, `translations.toml` и enum `localization.language` бэкенда,
  чтобы локаль не могла быть зарегистрирована только на одной стороне.
- Браузерный тег `zh-TW`/`zh-HK`/`zh-MO`/`zh-Hant` разрешается в `zh-Hans`
  (единственный китайский каталог). `TraditionalChineseNotice` показывает подписанный
  текст H14 один раз, с переключением на английский и подписанной кнопкой закрытия;
  закрытие и явный выбор языка сохраняются в `localStorage`.
- Не передавайте английский fallback (`t('key', 'English')`) для строки,
  которая должна быть переведена — добавьте ключ. Отсутствующий ключ отображается
  как сырая строка ключа в UI.
- Некоторые ключи динамические (`setup.step_desc.<step id>`, `events.type.<slug>.name`)
  и поэтому должны присутствовать для каждого id/slug, зарегистрированного бэкендом.
- Ключи не содержат `.` кроме как разделителя вложенности; step id, содержащие
  точку, объединяются через `__` в месте вызова.
- Поставляемая локаль полная — английский fallback в селекторе не является
  допустимым отклонением для релиза.

## Рабочий процесс разработки

### 1. Backend Development
- Сервер автоматически перезапускается при изменениях кода.
- Документация API: http://localhost:8000/docs
- Проверяйте терминал на наличие логов перезагрузчика.

### 2. Frontend Development
- Vite обеспечивает HMR (Hot Module Replacement).
- Проверяйте консоль браузера на наличие ошибок.
- Используйте React DevTools для отладки состояния.

## Система сидирования

Все справочные и каталожные данные (препараты, типы клинических событий, аллергии, анатомия, таксономия, каталог биомаркеров по умолчанию, составы панелей биомаркеров) поставляются в виде **сид-пакета**. Единственным местом авторинга является **опубликованный репозиторий сидов** (`health-assistant-seeds`); приложение не содержит второй копии каталога и определяет расположение через `seed_content_home` (`HA_SEEDS_DIR`, затем запечённый в образ `HA_SEED_BUNDLE_DIR`, затем соседний checkout). Образ запекает опубликованный, верифицированный по lock-файлу пакет в `/app/seed_bundle`, закреплённый файлом `backend/seed_bundle.lock.json` на `v2026.12.04.3`; при неверном или отсутствующем lock-файле сборка завершается с ошибкой. При запуске строки каталога **не** записываются — сидируются только необходимые приложению словари (`retention_policies`, `proposal_kinds`, `ai_task_defs`); установка `SYSTEM_ADMIN` запечённого в образе источника `default` (`install-default`) применяет его через трек планировщика/применителя (с аудитом, одной транзакцией на этап, отслеживаемостью происхождения, приоритизацией, повторными попытками отложенных ссылок и выводом из эксплуатации — см. [SEEDING_AND_DEMOS.md §0b](../../../docs/dev/seeding-and-demos.md)). Порядок этапов объявлен в `_SEED_STAGE_NAMES`, чтобы зависимости загружались первыми (напр. `concepts` перед `concept_edges`; `body_parts` перед `concept_edges`, которые разрешают анатомические slug-идентификаторы).

Каждый этап возвращает стандартный контракт статистики `{added, updated, skipped, errors}` и является **идемпотентным** — повторные запуски приводят существующие строки в соответствие с JSON (включая многовидовые теги концепта), поэтому редактирование пакета и повторное применение — нормальный способ эволюции каталожных данных. Файлы сидов используют стандартную обёртку `{metadata, items}`.

Чтобы повторно запустить один этап против работающей БД (без перезапуска приложения):
```bash
cd backend && # (uv manages the environment)
export PYTHONPATH=.:../
python -c "
import asyncio
from app.core.database import AsyncSessionLocal
from app.services.seed.service import SeedService

async def main():
    async with AsyncSessionLocal() as session:
        print(await SeedService().seed_concepts(session))
        await session.commit()

asyncio.run(main())
"
```
(замените `seed_concepts` на любой из методов `_SEED_STAGE_NAMES`; сидер принимает сессию и никогда не коммитит — транзакцией управляет вызывающая сторона.)

**Экспорт инстанса обратно в сиды** — обратная операция к сидированию. Постройте каноническую таксономию/анатомию/каталог в работающем инстансе (UI + ИИ), затем сохраните снимок в пакет сидов репозитория. `SeedExportService` (`backend/app/services/seed/seed_export_service.py`) формирует формат с ключами-идентификаторами для всех файлов сидов; вывод детерминирован, поэтому diff получается чистым.
```bash
python scripts/export_seeds.py --dry-run           # preview counts
python scripts/export_seeds.py                     # global -> resolved loose home (backed up)
python scripts/export_seeds.py --source TENANT_ID  # a template tenant as source
python scripts/unpack_seeds_zip.py seeds.zip --dir <loose-tree>  # unpack a downloaded ZIP
```
Также есть путь через UI для инстансов на другой машине: кнопка **Export seeds** на панели инструментов рабочей области Catalogs (`/catalogs`, доступ только для SYSTEM_ADMIN) скачивает ZIP, который вы переносите на dev-машину и распаковываете. См. [SEEDING_AND_DEMOS.md §7](../../../docs/dev/seeding-and-demos.md#7-exporting-an-instance-back-to-seeds).

См. [SEEDING_AND_DEMOS.md](../../../docs/dev/seeding-and-demos.md) для графа анатомии, демо-данных и сидирования с замороженной датой для скриншотов.

## Расширение клинических событий

Система клинических событий управляется метаданными. Чтобы добавить новые категории или типы клинических событий:

1.  **Редактирование файла сидов**: добавьте новую конфигурацию в `items/clinical_event_types/clinical_event_types.json` пакета сидов репозитория.
    -   Каждый элемент объявляет `category_slug` (разрешается в концепт `event_category`) и `metadata_schema`.
    -   `metadata_schema` **валидируется** типизированной моделью Pydantic (`app/schemas/clinical_event.py:MetadataSchema`) при загрузке сидов и при создании через API — некорректное поле вызывает точную ошибку вместо молчаливого отсутствия рендеринга.
2.  **Синхронизация с базой данных**:
    ```bash
    cd backend && # (uv manages the environment)
    export PYTHONPATH=$PYTHONPATH:.
    python -c "import asyncio; from app.core.database import AsyncSessionLocal; from app.services.seed.service import SeedService; asyncio.run(SeedService().seed_clinical_event_types())"
    ```
3.  **Автоматическая генерация в UI**: `ClinicalEventModal` автоматически отрисует новую категорию как вкладку, а `DynamicMetadataForm` сгенерирует поля ввода на основе схемы, которую вы определили.

### Типы полей (`metadata_schema.fields[]`)

Каждое поле — типизированный дескриптор. Дискриминатор `type` управляет исчерпывающим переключателем рендерера в `DynamicMetadataForm` (добавление нового типа без ветки рендеринга — ошибка компиляции).

| `type` | Рендер | Специфичные для поля ключи |
|---|---|---|
| `text` | Текстовое поле | `required` |
| `number` | Числовое поле + необязательный бейдж масштаба | `min`, `max`, `required` |
| `date` | Выбор даты | `required` |
| `boolean` | Переключатель | `required` |
| `catalog-select` | **`CatalogField` → `CatalogItemPicker`** (поиск в любом каталоге) | `catalogs` (обязательный), `concept_kind`, `multi`, `relation` |

### Создание поля `catalog-select`

Поле `catalog-select` позволяет пользователю выбирать из одного или нескольких каталогов (биомаркер, медикамент, аллергия, анатомия, вакцина, концепт) через тот же переиспользуемый пикер, что используется в рабочей области каталогов. Выбранное значение сохраняется в `event_metadata[field.name]` в виде `{type, id, label}` (одиночное) или массива таких значений (когда `multi: true`).

```jsonc
// Pick a single anatomy site (the legacy "body-parts" use case)
{"name": "body_location", "label": "Body Location",
 "type": "catalog-select", "catalogs": ["anatomy"], "multi": false,
 "relation": "primary_site"}

// Pick multiple related medications/allergies
{"name": "triggers", "label": "Related triggers",
 "type": "catalog-select", "catalogs": ["medication", "allergy"], "multi": true}

// Pick an examination category concept (narrowed by ConceptKind)
{"name": "category", "label": "Category",
 "type": "catalog-select", "catalogs": ["concept"],
 "concept_kind": "examination_category", "multi": false}
```

**Ограничения (принудительно выполняются на стороне сервера, с явным сбоем):**
- Для `catalog-select` требуется непустой список `catalogs`.
- Параметр `concept_kind` может быть задан только при `catalogs` в точности `["concept"]` (фильтр по виду не имеет смысла для других каталогов).

Фильтр `concept_kind` применяется через `search_catalogs(kind=…)` (`GET /catalogs/search?kind=…`), что обеспечивает выбор категорий осмотра / категорий событий / специальностей через один и тот же эндпоинт.

## Расширение системы уведомлений

Каркас уведомлений является единым и многоисточниковым — любой тип уведомления (запланированные напоминания, пороги биомаркеров, предложения HITL, синхронизация интеграций, клинические события, системные рассылки) проходит через единый API `notification_service.emit()`. Подробные инструкции по добавлению нового источника или подключению новых триггеров см. в [NOTIFICATION_SYSTEM.md](../../../docs/dev/notification-system.md).

## Версионирование проекта

Для синхронизации версий между конфигурациями бэкенда, API, пакетами фронтенда и документацией по установке используется централизованный скрипт управления семантическим версионированием, расположенный в
`scripts/version_manager.py`.

> **Правило changelog:** каждое видимое пользователем изменение добавляет **один пункт** под
> `## [Unreleased]` в `CHANGELOG.md` в момент коммита. Делайте это проактивно — не
> ждите, пока вас попросят.

> **Политика push:** по умолчанию менеджер версий работает в режиме **только локально**. Используйте `--git`
> для stage + commit + tag локально, и **остановитесь на этом**. Не **добавляйте** `--push`,
> если вы явно не хотите опубликовать в онлайн-репозитории (он выполняет push во
> **все** настроенные remote и запускает CI/CD — сборку образов Docker + автоматизацию
> GitHub Release). В случае сомнений — спросите перед push.

Полный процесс релиза (поток RC/финальный, процедура догоняющего релиза, автоматизация
GitHub Release, периодичность remote) поддерживается **локально**, вне этого репозитория.

### Команды версионирования:
- **Показать текущую версию**:
  ```bash
  python3 scripts/version_manager.py show
  ```
- **Задать явную версию**:
  ```bash
  python3 scripts/version_manager.py set 0.3.0-rc.2
  ```
- **Автоматически повысить версию**:
  ```bash
  python3 scripts/version_manager.py bump [major | minor | patch | rc]
  ```
  *   `major`: Повышает до следующей major-версии (напр. `0.3.0` -> `1.0.0`)
  *   `minor`: Повышает до следующей minor-версии (напр. `0.3.0` -> `0.4.0`)
  *   `patch`: Повышает до следующей patch-версии или убирает суффикс release candidate (напр. `0.3.0` -> `0.3.1`, `0.3.0-rc.2` -> `0.3.0`)
  *   `rc`: Устанавливает или инкрементирует номер release candidate для предстоящего релиза (напр. `0.3.0` -> `0.3.1-rc.1`, `0.3.0-rc.1` -> `0.3.0-rc.2`)

### Флаги Git (по умолчанию — локально):
- `--git` или `-g` (**точка остановки по умолчанию**): добавляет обновлённые файлы (версионные файлы
  + `CHANGELOG.md`) в индекс, коммитит их с сообщением
  `chore(release): bump version to X.Y.Z` и создаёт аннотированный git-тег
  `vX.Y.Z` — **только локально**. Без push.
- `--push` или `-p` (**опционально — только если вы явно хотите опубликовать**):
  отправляет и новый коммит, и тег релиза на **все** настроенные remote,
  что запускает:
  - **Сборку Docker-образов** (`.github/workflows/docker-publish.yml`) —
    публикует образы backend + frontend в `ghcr.io`.
  - **GitHub Release** (`.github/workflows/release.yml`) — создаёт
    GitHub Release с примечаниями, извлечёнными из `CHANGELOG.md`, автоматически
    помеченный как **prerelease** для версий RC/beta/alpha.
- **Доводка (коммит + тег для версии, уже указанной в `config.py`)**:
  ```bash
  python3 scripts/version_manager.py release --git
  ```
  Используйте это, если вы выполнили `set`/`bump` без `--git` или отредактировали
  `CHANGELOG.md` после изменения версии. Добавляйте `--push` только если хотите
  опубликовать.

**Примеры:**
```bash
# Bump patch version, local commit + local tag (DEFAULT — no push)
python3 scripts/version_manager.py bump patch --git

# Bump RC version, local commit + local tag (DEFAULT — no push)
python3 scripts/version_manager.py bump rc --git

# Catch-up: you forgot --git earlier, or edited CHANGELOG after bump (local only)
python3 scripts/version_manager.py release --git

# ONLY when you explicitly want to publish to the online repository + trigger CI:
python3 scripts/version_manager.py release --git --push
```

## Ключевые файлы

### Backend (`backend/app/`)
- `main.py`: Точка входа.
- `core/`: Конфигурация, безопасность, подключение к БД.
- `api/v1/endpoints/`: Обработчики маршрутов.
- `services/`: Бизнес-логика и операции с БД.
- `models/`: Модели SQLAlchemy (Core + FHIR).
- `ai/`: AI/ML-конвейер — фабрика провайдеров (`providers/`), OCR (`processors/ocr/`), структурированное извлечение (`processors/nlp/`), сервис медицинской обработки (`pipeline/`), агентный чат-цикл (`agents/`), инструменты чата (`tools/`) и схемы Pydantic (`schemas/`).
- `processors/`: Устаревшие NLP-хелперы и импортёры (большинство AI-логики теперь находится в `ai/`).
- `workers/`: Фоновые задачи.

### Frontend (`frontend/src/`)
- `App.tsx`: Маршрутизация.
- `components/ui/`: Компоненты Immersion и переиспользуемые компоненты.
- `pages/`: Компоненты представлений.
- `store/`: Управление состоянием Zustand.
- `services/`: Слой абстракции API.

## Известные проблемы
1. **DICOM**: Локальное преобразование требует `pydicom` и `numpy` в окружении.

## Стиль кода
- **Backend**: PEP 8, type hints, docstrings в стиле Google.
- **Frontend**: Функциональные компоненты, TypeScript для всех props/state, Tailwind для вёрстки.

## Рецепты для контрибьюторов

Рецепты для наиболее распространённых точек расширения. Каждый находится здесь, чтобы пользовательская документация оставалась ориентированной на оператора.

### Расширение мастера настройки

Шаги — это подключаемые оценщики в `backend/app/services/setup/setup_checklist_service.py`:

```python
async def my_evaluator(db, user: TokenData, scope: dict) -> StepResult:
    completed = ...  # boolean derived from live data
    return _step(
        "my_namespace.my_step",     # stable id
        "setup.steps.my_namespace.my_step",  # i18n key
        "redirect",                 # redirect | inline_form | external_config | derived
        completed=completed,
        optional=False,
        payload_hint={"route": "/my-page"},
    )
```

Добавьте его в нужный кортеж реестра — `ROLE_CHECKLISTS[Role.ADMIN]` для шагов роли, `ENTITY_CHECKLISTS["patient"]` для шагов сущности пациента. Эндпоинт, схема и фронтенд подхватывают его автоматически (мастер настройки работает на данных). Руководимые многостраничные шаги используют `"external_config"` с `payload_hint={"sub_steps": [{"id", "done", "route"}, …]}` — `GuidedExternalStep` на фронтенде рендерит чек-лист без какого-либо кода на клиенте. Добавьте заголовок/описание шага в `frontend/src/locales/en.json` и в каждый поставляемый файл локали под `setup.steps` / `setup.step_desc` (ключи описания шага используют `__` там, где id шага содержит `.`); шаги `inline_form` также регистрируют компонент секции в `components/setup/sections/registry.ts`. Завершите выполнением `python3 scripts/translations/check_translations.py` — он падает при любом пропуске локали. Шаги сущности пациента выполняются после `check_patient_access` (`USER` → только собственный пациент).

Ключевые файлы: `setup_checklist_service.py` (реестры оценщиков + сборщик каталога расширений), `schemas/setup_checklist.py`, `api/v1/endpoints/setup_checklist.py`, `services/fhir/fhir_extensions.py`, `items/omb_race_ethnicity/omb_race_ethnicity.json` из пакета сидов; фронтенд: `pages/Setup/RoleSetupWizard.tsx`, `pages/Patients/PatientSetupWizard.tsx`, `components/setup/**` (drawer, layout, stepper, рендереры шагов, inline-секции + реестр), `services/setupService.ts`, `types/setup.ts`.

### Добавление нового источника уведомлений

Единая модель означает, что **вы не добавляете новые «типы уведомлений» — вы добавляете новые источники, которые вызывают `emit`**:

1. Выберите или добавьте значение перечисления `NotificationSource` в `backend/app/models/enums.py` (новые значения `NotificationType`/`NotificationCategory` работают аналогично; требуется миграция).
2. Вызовите `emit` из вашего сервиса:

```python
from app.services.notifications.notification_service import emit
from app.models.enums import (
    NotificationSource, NotificationType, NotificationCategory,
    NotificationSeverity, RecipientKind,
)

await emit(
    source=NotificationSource.BILLING,
    type=NotificationType.SYSTEM_BROADCAST,
    category=NotificationCategory.SYSTEM,
    severity=NotificationSeverity.WARNING,
    title="Invoice overdue",
    body="Your subscription invoice is 7 days overdue.",
    tenant_id=tenant_uuid,
    targets=[{"kind": RecipientKind.USER.value, "id": str(user_id)}],
    payload={"invoice_id": str(invoice_id)},
)
```

3. (Фронтенд) добавьте случай иконки категории в `frontend/src/components/layout/NotificationBell.tsx`, если вы добавили категорию.

Колокольчик, рассылка через WebSocket, входящие, лента администратора, журнал доставки и модальные окна деталей — всё это заработает автоматически, поскольку управляется едиными таблицами. См. [NOTIFICATION_SYSTEM.md](../../../docs/dev/notification-system.md) для вида оператора.

### Внутреннее устройство таксономии (схема + именование)

Схема таксономии входит в базовую версию Alembic (`alembic/versions/0001_baseline.py`). Устаревшие таблицы связей (`biomarker_relationships`, `biomarker_event_correlations`, `anatomy_relations`) были объединены в `concept_edges` — биомаркер↔биомаркер → `CORRELATES_WITH`, биомаркер↔тип события → `MONITORS` (с `correlation_type`/`description` в JSONB-поле `properties` ребра); эндпоинты привязки клинических событий и запрос инсайта рекомендуемых биомаркеров используют `concept_edges`. Именование FK концептов закреплено в `backend/tests/test_concept_fk_naming_convention.py`.

## Законы покрытия переводов

Контракт семейного i18n — это не только «каждый ключ переведён». Эти законы
покрывают режимы отказа, которые не видит гейт словаря; каждый из них
контролируется или аудируется в CI:

- **Недостижимый ключ** — ключ может быть полным во всех локалях и при этом
  никогда не рендериться. `scripts/translations/inventory.py --check`
  завершается с ошибкой, если ключ каталога не имеет статического потребителя.
- **Ключи, генерируемые на сервере** — метки бэкенда отображаются в UI как
  сырые ключи, если ключ не существует в каталоге фронтенда;
  `tests/test_frontend_i18n_keys.py` фиксирует каждый ключ, генерируемый на
  сервере.
- **Динамическое семейство** — форма `t(`prefix.${value}`)` должна
  соответствовать ключам каталога или быть объявленной как управляемая
  значением, иначе семейство молча опустеет; аудит перечисляет каждое
  динамическое семейство и его допустимые значения.
- **Жёстко закодированный текст** — текст, который никогда не вызывает `t()`,
  невидим для любого гейта словаря; он имеет явный бюджет и задокументированный
  список, пока правило линтера не сможет его контролировать
  (`docs/STATUS.md`).
- **Реестр локалей** — список поставляемых локалей расходится между i18n,
  меню, конфигурацией гейта и enum бэкенда; `SHIPPED_LOCALES` является
  единственным источником, а `i18n.registry.test.ts` фиксирует ресурсы, TOML,
  enum и UI-карту к нему.
