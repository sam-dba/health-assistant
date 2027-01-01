> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`AGENTS.md`](../AGENTS.md) · Полный реестр ревизии: [Ревизия русских документов](DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален с оговорками (оригинал частично обновлён)** (сходство текста оригинала с редакцией базы `a71223f4`: **97,9%**).

### Сверка с английским оригиналом 0.18.2

Тело перевода соответствует прежней редакции; ниже перечислены изменения разделов оригинала в 0.18.2.

- Путь оригинала: `AGENTS.md` (не менялся).
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **97,9%**.
- Для точного содержания этих разделов используйте английский оригинал: [`AGENTS.md`](../AGENTS.md).

# AGENTS.md — Health Assistant (core)

Health Assistant — это self-hosted, privacy-first, open-source платформа медицинских записей (FastAPI + React + FHIR + Движок биомаркеров). Этот репозиторий (`core/`) содержит **бэкенд, подсистему расширений (интеграционный фреймворк) и веб-фронтенд**. Сопутствующее приложение для Android находится в отдельном репозитории; мостовой Kotlin SDK поставляется здесь в `integrations/health-assistant-bridge/kotlin-sdk/`.

API — server-first и всегда аутентифицированный: мульти-тенантный с жёсткой фильтрацией по `tenant_id` в каждом запросе, роли, приглашения, области SMART-on-FHIR, каскад владения и ключи подписи по назначению (session / refresh / data-at-rest).

## Карта репозитория
```
core/
├── backend/      # FastAPI app (app/), alembic migrations, tests/, scripts/, venv/
│   └── app/extensions/   # the extension subsystem (family extension
│                         # charter home): vendored family contract modules,
│                         # registry, runtime, the authoring SDK and builtin/
├── integrations/ # bridge client SDK satellites only (python/ts/kotlin —
│                 # consumer-facing packages, never imported by the backend);
│                 # the framework itself lives in backend/app/extensions/
├── frontend/     # React 18 + Vite + TS + Tailwind + Zustand
├── docs/         # docs-tree.json is the source of truth for public nav + SEO
└── docker/ scripts/ uploads/ logging/
```

## Сборка и тесты
```bash
# Backend (needs the dev DB up: docker/docker-compose.dev-db.yml)
./scripts/run-dev.sh                          # honcho: backend + worker + beat + flower + frontend
cd backend && ./run-tests.sh [tests/test_x.py] # pytest (async; requires the migrated test DB)
cd backend && ruff check && ruff format        # lint/format
bash scripts/install.selftest.sh              # install path (offline; no Docker daemon)
# Frontend
cd frontend && npm run build && npm run lint   # build = tsc && vite build
```
- Тесты бэкенда: `backend/pyproject.toml` `[tool.pytest.ini_options]` (`asyncio_mode=auto`, `.env.test`). Требуется тестовая БД на реальном Postgres (`conftest.py` выполняет `alembic upgrade head`).
- `PYTHONPATH=.` из `backend/` — подсистема расширений является обычным пакетом `app.*` (`app/extensions/`).

## Соглашения, действующие везде
- **Изоляция тенантов — жёсткая**: каждый запрос фильтрует по `tenant_id`; роль `USER`
  дополнительно ограничена условием `Patient.user_id == current_user.user_id`.
- **Для мутаций JSONB** перед commit необходимо вызывать `flag_modified(obj, "field")`.
- **Комментарии — только по запросу**; docstrings в стиле Google для публичных API.
- **Источник истины для расширений — `backend/app/extensions/`** (реестр, SDK,
  рантайм, `builtin/`); в `integrations/` находятся только спутниковые клиентские SDK
  моста (никогда не импортируются бэкендом).
- **Всегда обновляйте `CHANGELOG.md`** в разделе `## [Unreleased]` при пользовательски
  видимых изменениях.
- **Каждое выпущенное обновление дополняет `core/docs/capabilities.json`**
  (семейный контракт: `contracts/product-capabilities.schema.json`) в том же изменении.
- **По умолчанию никогда не выполняйте push в онлайн-репозиторий** — `version_manager.py --git`
  останавливается на локальном commit + tag; добавляйте `--push` только при явном запросе.
- **Универсальные UI-примитивы** берутся из
  [`@neuronection/assistant-ui`](https://github.com/neuronection/assistant-ui)
  (first-party: опубликованный npm-пакет + публичный репозиторий, общий с другими
  ассистентами Neuronection) — расширяйте библиотеку, а не форкайте её; в её
  репозитории описан процесс контрибьюции.
- **Переводы выпускаются полностью, в том же изменении**: `frontend/src/locales/en.json`
  — источник истины, и каждый выпущенный локаль (`el`, `es`, `de`, `fr`,
  `zh-Hans`) должен соответствовать ему в полном CLDR-объёме — `es`/`fr`
  добавляют `_many`, `zh-Hans`
  содержит только `_other`
  (`python3 scripts/translations/check_translations.py` — семейный менеджер,
  контролируется CI). Четыре барьера обеспечивают контроль: этот гейт (словарь ↔ словарь),
  `frontend/src/tests/i18n.audit.test.ts` (статические ключи `t()` + динамические
  семейства), `backend/tests/test_frontend_i18n_keys.py` (ключи, которые выдаёт бэкенд:
  подписи, опции настроек, шаги мастера настройки, тексты сидированных событий), и
  `scripts/translations/inventory.py --check` (достижимость — нет ключей, которые
  нигде не рендерятся). `scripts/check-zh-hans.mjs` — китайский гейт-замена H3
  (традиционные иероглифы, смешение 您/你, плейсхолдеры, непереведённые
  строки, отсутствующий/пустой каталог). Никогда не
  оставляйте английское `defaultValue` там, где должен быть ключ: отсутствующий ключ
  отображается пользователю как есть. См. `docs/DEVELOPMENT.md § Internationalization`.

## Git и GitHub

Ветка `main` защищена ruleset репозитория `ruleset_v1` (создан 2026-11-07):

- изменения попадают через pull request; прямые push отклоняются (`GH013`);
- шесть обязательных проверок, с условием «ветки должны быть актуальны перед
  слиянием»:
  - `Run Test Suite / Run Backend Pytest Suite`
  - `Run Test Suite / Run Frontend Lint & Build Test`
  - `Run Test Suite / Run Frontend Vitest Suite`
  - `pip-audit (backend)`
  - `pnpm audit (frontend)`
  - `gitleaks (repo history)`
- нет bypass-акторов; нулевое число обязательных аппрувов; разрешены merge, squash и rebase;
- auto-merge отключён.

Работайте на feature-ветке, выполняйте push в `github` (публичный репозиторий), открывайте
PR против `main`, дождитесь шести проверок, затем сливайте. Никогда не выполняйте push в `main`,
не добавляйте bypass-актора и не отключайте ruleset для внесения изменения. Remote
`origin` — приватное зеркало; не используйте его для релизов или PR-работы.

## Мобильная версия (Android)
Спутниковый Kotlin SDK моста коммитится в этом репозитории
(`integrations/health-assistant-bridge/`); собирайте его через Gradle после установки
`JAVA_HOME` (JDK 25) и `ANDROID_HOME` на путь к вашему локальному SDK:
```bash
cd integrations/health-assistant-bridge/kotlin-sdk && ./gradlew build
```

## Документация
Публичная документация находится в `docs/` и навигируется через `docs-tree.json`
(источник истины для навигации сайта и SEO-метаданных). Планы, внутренние
процессные документы и инструкции для мейнтейнеров поддерживаются **локально,
вне этого репозитория**.
