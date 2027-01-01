> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`README.md`](../README.md) · Полный реестр ревизии: [Ревизия русских документов](DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **требует полной переработки новых фрагментов (оригинал существенно изменён)** (сходство текста оригинала с редакцией базы `a71223f4`: **8,2%**).

### Сверка с английским оригиналом 0.18.2

Тело ниже — перевод прежней редакции. Перед использованием сверяйте перечисленные ниже изменения с английским оригиналом.

- Путь оригинала: `README.md` (не менялся).
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **8,2%**.
- Новые или переименованные заголовки разделов оригинала (9): «Self-host»; «1. Prepare the installer folder»; «2. Download the installer»; «3. Install and start»; «4. Access the application»; «5. First steps»; «Supported providers»; «Privacy & data»; «Community & support».
- Удалённые или переименованные прежние заголовки оригинала (22) (и ещё 12): «Self-hosted, privacy-first health records»; «Table of contents»; «What's different»; «Bring all your health data together»; «Understand your results»; «Track the long view»; «An AI assistant that helps — carefully»; «Private by default»; «For multiple people»; «Make it yours».
- Для точного содержания этих разделов используйте английский оригинал: [`README.md`](../README.md).

<div align="center">

<img src="../frontend/public/icon.svg" width="120" height="120" alt="Логотип Health Assistant">

# Health Assistant
### Self-hosted медицинские записи с приоритетом приватности

[![Version](https://img.shields.io/badge/version-v0.14.0--rc.2-blue.svg)](https://github.com/health-assistant-io/health-assistant/releases)
[![Status](https://img.shields.io/badge/status-beta-orange.svg)](#scope--limitations)
[![License](https://img.shields.io/badge/license-Apache%202.0-green.svg)](../LICENSE)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Docker%20%7C%20Self--Hosted-lightgrey.svg)](#quick-start)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)


[![Визуальный тур Health Assistant](../docs/images/visual-tour.gif)](../docs/SCREENSHOTS.md)

*Часть семейства [Neuronection](https://neuronection.com) — одна экосистема, четыре гайда.*

**Сайт**: [health-assistant.io](https://health-assistant.io) · **Репозиторий**: [health-assistant-io/health-assistant](https://github.com/health-assistant-io/health-assistant)

</div>


> **Независимый проект.** Health Assistant вдохновлён философией приватности и локального контроля Home Assistant. Проект не связан с Home Assistant или Nabu Casa, не одобрен ими и не является их частью.

---

## Содержание

- [Что такое Health Assistant?](#what-is-health-assistant)
- [Чем отличается](#whats-different)
- [Возможности](#features)
- [Языки](#languages)
- [Совместимость с клиникой по дизайну](#clinic-compatible-by-design)
- [Визуальный тур](#visual-tour)
- [Быстрый старт](#quick-start)
  - [Продакшен (Docker, рекомендуется)](#production-docker-recommended)
  - [Разработка](#development)
- [Архитектура вкратце](#architecture-at-a-glance)
- [Документация](#documentation)
- [Технологический стек](#tech-stack)
- [Область применения и ограничения](#scope--limitations)
- [Ключевые особенности](#highlights)
- [Вклад в проект](#contributing)
- [Поддержать проект](#support-the-project)
- [Безопасность](#security)
- [Лицензия](#license)
- [Отказ от ответственности](#disclaimer)

---

## Что такое Health Assistant?

Self-hosted веб-приложение для централизации медицинских данных, которые вам важны — результаты анализов, визиты к врачу, медикаменты, данные с носимых устройств и заметки между ними. Вы разворачиваете его на собственной инфраструктуре, поэтому данные не покидают ваши серверы, пока вы сами не решите иначе.

В основе — тот же стандарт **HL7 FHIR**, который используют больницы, движок биомаркеров, нормализующий ваши результаты между лабораториями, и хранилище временных рядов для данных устройств. Повседневный опыт остаётся простым — но фундамент есть, если вы захотите подключиться к клинике, получить записи из больницы или масштабировать ту же установку до клинического уровня.

Это программное обеспечение в статусе **Beta**, созданное в первую очередь для self-hosters и технических пользователей.

## Чем отличается

- **Ваши данные остаются на вашей инфраструктуре.** Без привязки к облаку, без перепродажи данных третьим лицам. База данных, загруженные файлы и очередь задач размещаются там, где вы их развернёте.
- **Понимайте свои результаты, а не просто храните их.** Анализы от разных лабораторий нормализуются к единым единицам измерения и оцениваются относительно референсных диапазонов, чтобы динамика оставалась сопоставимой во времени. ИИ-ассистент объясняет результаты простым языком.
- **ИИ помогает — но никогда не записывает в вашу медкарту.** Чат-ассистент предлагает действия (отследить новую health journey, добавить препарат, определить биомаркер); вы проверяете и одобряете каждую запись через структурный барьер «человек в контуре».
- **Растёт вместе с вами.** Сегодня оно обслуживает одного пользователя или небольшую группу; FHIR-нативный мульти-тенантный фундамент позволяет масштабировать ту же установку до уровня клинической медкарты без переписывания.

## Features

### Соберите все ваши медицинские данные в одном месте

- **Загружайте что угодно** — результаты анализов, письма врачей, снимки, выписные эпикризы. Сделайте фото или загрузите PDF; конвейер OCR + ИИ извлекает структурированные данные (биомаркеры, препараты, находки) за вас.
- **Осмотры** группируют каждый клинический визит: документы, ваши заметки и результаты биомаркеров — всё в одном месте.
- **Препараты, аллергии и прививки** отслеживаются по каждому человеку, каждый со своим справочным каталогом.
- **Заметки в формате rich-text / Markdown** для каждого осмотра — ваши слова, оформленные так, как вам удобно.

### Понимайте свои результаты

- **Динамика биомаркеров во времени** — холестерин, глюкоза, щитовидная железа, витамины, всё, что вы сдавали, отображается в виде лонгитудинального графика с пометками нормы/отклонения.
- **Нормализация между лабораториями** — результаты от разных лабораторий автоматически конвертируются в единые единицы измерения, чтобы линия динамики оставалась осмысленной, даже если вы меняете лабораторию.
- **Относительная оценка** — каждый результат позиционируется внутри своего референсного диапазона (0.0–1.0), давая вам независимое от лаборатории понимание вашего положения.
- **ИИ-ассистент, который объясняет** — спросите «что означает этот результат?» или «как изменился мой холестерин?» и получите ответ, основанный на ваших собственных данных, со ссылками на первоисточник.

### Отслеживайте долгосрочную перспективу

- **Health journeys** — беременность, хроническое заболевание, восстановление после операции, снижение веса. Health journeys охватывают несколько визитов, имеют собственные пользовательские поля (триместр, интенсивность боли, дозировка) и связаны с осмотрами, которые их сформировали.
- **Данные носимых устройств и гаджетов** — частота сердечных сокращений, шаги, непрерывный мониторинг глюкозы, сон. Высокочастотные данные попадают в выделенное хранилище временных рядов (TimescaleDB), чтобы не раздувать ваши клинические записи, с умным даунсемплингом, сохраняющим пики на дашборде.
- **Напоминания и оповещения** — напоминания о приёме препаратов и повторных визитах, а также оповещения, когда новый результат выходит за пределы референсного диапазона.

### ИИ-ассистент, который помогает — осторожно

- **Основано на ваших данных** — ассистент отвечает, опираясь на историю ваших биомаркеров, препараты, документы и каталог. Он указывает, на что опирается.
- **Предлагает, но не записывает** — может предложить «отслеживать это как новый health journey», «добавить этот препарат» или «определить этот биомаркер». Открывается карточка проверки; вы редактируете и подтверждаете. Каждая запись проходит через тот же REST-эндпоинт, что и ручное действие. **ИИ не может напрямую редактировать вашу клиническую запись.**
- **Свой LLM** — подойдёт любой провайдер, совместимый с OpenAI: OpenAI, локальная модель через vLLM или Ollama, self-hosted шлюз. Настройка на уровне инстанса.
- **Magic Fill** — вставьте выписной эпикриз или текст лабораторных результатов; ассистент преобразует их в структурированные записи осмотра для вашего подтверждения.

### Приватность по умолчанию

- **Self-hosted** — база данных, объектное хранилище и очередь размещены на вашей инфраструктуре. Ничего не отправляется наружу.
- **Не нужно создавать аккаунты у нас** — вы запускаете систему; вы управляете пользователями.
- **Шифрованные ключи ИИ** — ваш API-ключ LLM шифруется алгоритмом Fernet при хранении и маскируется в каждом ответе.
- **Скрининг на промпт-инъекцию** для всех входных данных ИИ, а также журнал аудита для каждой клинической записи.

### Для нескольких человек

- **Записи нескольких человек** в одной установке — ваши и тех, за кем вы ведёте учёт.
- **Доступ по ролям** — администратор управляет записями всех; каждый человек может иметь ограниченный вид своих данных.
- **Умное переключение контекста пациента** — весь интерфейс перефокусируется на выбранном человеке.
- **Мульти-тенантность под капотом** — сегодня это «одна установка на тенант»; завтра та же изоляция может обслуживать «одна установка на клинику, с разделением по отделениям».

### Сделайте по-своему

- **Устанавливаемая PWA** — добавьте на телефон или десктоп, работает офлайн, поддерживает push-уведомления.
- **Перетаскиваемый дашборд** — расставьте карточки (графики трендов, предпросмотр изображений, напоминания) для каждого человека и сохраните раскладку.
- **Безопасные полноэкранные просматриватели** для изображений, PDF и документов в формате Markdown.

### Подключите свои инструменты

- **Вебхук** — получайте данные из любого приложения или пользовательского скрипта через HTTP POST (с проверкой HMAC).
- **Bridge SDK** (Python + TypeScript) — подключите мобильное приложение или любой пользовательский клиент.
- **Синхронизация с FHIR Server** — получайте записи из больницы или personal-health-record, поддерживающего SMART-on-FHIR.
- **MCP-клиент** — подключите внешние серверы инструментов Model Context Protocol к ИИ-ассистенту.
- **Создайте свой** с помощью Integrations SDK (`BaseHealthProvider`, `BaseConfigFlow`, `ObservationBuilder`) — пулинг соединений, обработка rate-limit, дельта-синхронизация по курсору и OAuth2+PKCE включены.

<!-- NEURONECTION:LANGUAGES:START -->
## Языки

Интерфейс поставляется на 6 языках; выберите один в Настройки → Язык.

| Language | Native name | Locale |
| --- | --- | --- |
| English | English | `en` |
| Greek | Ελληνικά | `el` |
| Spanish | español | `es` |
| German | Deutsch | `de` |
| French | français | `fr` |
| Chinese (Simplified) | 简体中文 | `zh-Hans` |
<!-- NEURONECTION:LANGUAGES:END -->

## Совместимость с клиникой по дизайну

Health Assistant — это self-hosted решение с приоритетом приватности. Но фундамент тот же, что используют больницы, поэтому та же установка может вырасти в запись клинического уровня — или взаимодействовать с ней — без переписывания. Для повседневного использования вам не нужно об этом думать; это здесь на тот случай, если понадобится.

- **HL7 FHIR R4 storage** — клинические данные хранятся в виде FHIR-расширенных реляционных строк и валидируются при записи, поэтому некорректный FHIR никогда не попадает в базу данных.
- **FHIR R4 server facade** — соответствующий стандарту REST API по адресу `/api/v1/fhir/R4/*` предоставляет **20 ресурсов** (Patient, Observation, Condition, EpisodeOfCare, Encounter, AllergyIntolerance, MedicationStatement, MedicationRequest, Medication, Substance, Immunization, DiagnosticReport, DocumentReference, Device, Communication, Organization, Practitioner, Provenance, CodeSystem, ValueSet) с CapabilityStatement, поисковыми Bundles, пагинацией, Provenance-on-write и маркерами мягкого удаления.
- **Unified clinical catalogs** — биомаркеры, медикаменты, аллергии, вакцины, анатомия и таксономия/граф знаний (25 типов связей) с рекурсивным многошаговым обходом.
- **Hard multi-tenant isolation** — каждый запрос ограничен рамками тенанта; кросс-тенантовый доступ невозможен.
- **Role-based access control** — четыре роли: System Admin, Admin, Manager, User.
- **Export & import** — FHIR R4B Bundle + ZIP-резервные копии в стиле BagIt на уровне пациента/группы/системы, с верификацией SHA256-манифеста и переназначением идентификаторов между тенантами при восстановлении.
- **Audit provenance** — каждое клиническое создание/удаление фиксирует кто, что и когда.

Внешние терминологические кодовые наборы (LOINC, SNOMED CT, ICD-10, ATC, CVX) используются в каталогах сидирования под соответствующими лицензиями — см. [NOTICE](../NOTICE) для условий по каждой системе и примечания о доступности SNOMED по странам.

## Визуальный обзор

Воспроизводимые скриншоты, снятые на сидированном клиническом наборе данных — см. [полный визуальный обзор](../docs/user/visual-tour.md).

| | |
| --- | --- |
| [![Patient dashboard](../docs/images/dashboard-desktop.png)](../docs/images/dashboard-desktop.png) — *Перетаскиваемый дашборд* | [![AI assistant](../docs/images/ai-chat-desktop.png)](../docs/images/ai-chat-desktop.png) — *AI-чат с карточками проверки* |
| [![Biomarker detail](../docs/images/biomarker-detail-desktop.png)](../docs/images/biomarker-detail-desktop.png) — *Долгосрочные тренды биомаркеров* | [![Examination detail](../docs/images/examination-detail-desktop.png)](../docs/images/examination-detail-desktop.png) — *Осмотр со связанными health journey* |

## Быстрый старт

### Продакшен (Docker, рекомендуется)

Самый быстрый путь от свежего клонирования до работающего экземпляра — одна команда:

```bash
git clone https://github.com/health-assistant-io/health-assistant.git
cd health-assistant
./scripts/install.sh    # asks the app URL, generates secure keys, starts the standalone stack
```

Инсталлятор задаёт один вопрос (публичный URL приложения — нажмите Enter на этой машине для `http://localhost`), генерирует все безопасные ключи и пароли, проверяет, что порты хоста свободны, запускает стек и выводит ваши URL-адреса, а также ссылку для первого запуска в один клик. Повторный запуск безопасен: он сохраняет `.env`, обновляет образы и перезапускает только то, что изменилось. Предпочитаете вообще без клонирования? `curl -fsSL https://neuronection.com/install/health.sh | bash` — каноническая однострочная точка входа (старый URL `health-assistant.io/install.sh` перенаправляет на тот же релизный артефакт; см. [Installation Guide](../docs/user/install.md)).

Создайте начального администратора, открыв **http://localhost** — свежая установка автоматически перенаправляет в мастер настройки, где вы выбираете email, пароль и название организации. Стандартных учётных данных нет — вы определяете их сами.

Уже используете reverse proxy, хотите ручные шаги или headless/автоматизированный деплой? См. [Installation Guide](../docs/user/install.md) — варианты развёртывания, чек-лист безопасности, устранение неполадок и обновления.

### Разработка

```bash
./scripts/run-dev.sh                  # venv, deps, migrations, then honcho (backend + worker + beat + flower + frontend)
```

Фронтенд: http://localhost:3000 · Документация API: http://localhost:8000/docs · Flower: http://localhost:5555

### Требования

- **Docker** и Docker Compose (production) или **Python 3.12+ / Node 26+** (разработка).
- **PostgreSQL с расширением TimescaleDB** — обязательно: обычный Postgres упадёт при миграции hypertable телеметрии. В файлах Docker compose уже включён совместимый образ.
- **LLM-провайдер, совместимый с OpenAI** (API-ключ + endpoint) для OCR, извлечения данных из документов и чат-ассистента. Настройте его в `/settings/ai-config` или через env-переменные. Приложение работает и без него — просто без AI-функций.
- **Redis** для очереди задач (включён в compose-файлы).

## Архитектура вкратце

Фронтенд обращается к **доменным эндпоинтам**, оптимизированным под UI. Внешние системы (FHIR-сервер больницы, отправщик вебхуков) обращаются к **фасад FHIR R4**. Оба интерфейса работают поверх одних и тех же реляционных таблиц с расширением FHIR — dual-write отсутствует.

Фоновые задачи (OCR/извлечение из документов, синхронизация интеграций, напоминания, проверка оповещений) выполняются в отдельном процессе Celery с координацией через Redis; процесс FastAPI сам фоновые задачи не запускает.

Подробный разбор — диаграмма системы, модель данных и описание подсистем: [ARCHITECTURE.md](../docs/dev/architecture.md).

## Документация

**Начало работы**
- [Visual Tour](../docs/user/visual-tour.md) — пошаговый обзор с воспроизводимыми скриншотами
- [Installation Guide](../docs/user/install.md) — Docker, ручная настройка, чек-лист безопасности для production, nginx, устранение неполадок
- [Getting Started Guide](../docs/user/getting-started-guide.md) — ваш первый час с приложением
- [Setup Wizard](../docs/user/setup-wizard.md) — встроенный мастер настройки с пошаговым онбордингом
- [Architecture Overview](../docs/dev/architecture.md) — диаграмма системы, схема БД, движок биомаркеров, AI-конвейер

**Ежедневное использование и основные системы**
- [User Management & Tenancy](../docs/dev/tenancy-and-user-management.md) — тенанты, роли, связывание identity ↔ записи
- [Ontology & Catalog](../docs/dev/ontology-catalog.md) — как входящие данные маппятся на ваш каталог
- [Taxonomy & Knowledge Graph](../docs/dev/taxonomy.md) — концепты, рёбра, междоменный обход
- [Notification System](../docs/dev/notification-system.md) — напоминания, оповещения, Web Push
- [Telemetry & Aggregation](../docs/dev/telemetry-and-aggregation.md) — данные с носимых устройств, даунсемплинг
- [Export & Import (Backup)](../docs/user/export-import.md) — FHIR Bundle + ZIP, манифест SHA256

**AI**
- [AI System & Configuration](../docs/user/ai-system.md) — настройка провайдера, чат-бот, предложения с человеком в контуре

**Интеграции и API**
- [REST API Reference](../docs/dev/api.md) · [FHIR R4 Facade](../docs/dev/fhir-r4-facade.md)
- [Integrations Framework](../docs/dev/integrations-framework.md) · [Integration SDK (набор документации)](../docs/dev/sdk/overview.md)

**Разработка и эксплуатация**
- [Development Guide](../docs/dev/development.md) · [CI/CD Deployment](../docs/dev/ci-cd-setup.md)
- [Seeding & Demos](../docs/dev/seeding-and-demos.md) · [Task Debugging Guide](../docs/dev/task-debugging-guide.md)

Интерактивная документация API также доступна по адресу `/docs` на запущенном бэкенде.

## Технологический стек

| Слой | Технология |
|---|---|
| Бэкенд | FastAPI (Python 3.12+), async, SQLAlchemy 2.0 (`asyncpg`), Pydantic v2 |
| Фронтенд | React 18 + Vite 5 + TypeScript 5.3 (strict) + Tailwind 3.4 |
| Состояние | Zustand 4 (slices, some persisted) |
| База данных | PostgreSQL + TimescaleDB (required) |
| Кэш / Очередь | Redis + Celery (JSON serializer, UTC, per-task event loops) |
| Миграции | Alembic (sync `psycopg2` engine) |
| ИИ / NLP | LangChain unified factory, OpenAI-compatible (`langchain_openai.ChatOpenAI`), spaCy fallback |
| Контейнер | Docker + Docker Compose |
| PWA | vite-plugin-pwa (injectManifest), Web Push (VAPID), Dexie offline cache |
| Графики / UI | recharts, react-grid-layout, lucide-react, react-markdown, i18next |

## Область применения и ограничения

Health Assistant находится в статусе **Beta** (`0.8.x`). Перечисленные ниже пункты — честно обозначенные границы возможностей; не каждое ограничение является багом.

- **API до 1.0.** REST-эндпоинты, схемы БД и FHIR-проекции могут измениться до `1.0`. Для продакшен-развёртываний фиксируйте конкретную версию.
- **Только self-hosted.** Управляемого/облачного предложения нет. Вы разворачиваете его на Linux через Docker, на собственных VM в AWS или Azure или на on-prem-оборудовании. Нативных установщиков для Windows или macOS нет.
- **TimescaleDB обязателен.** Обычный Postgres упадёт при миграции гипертаблицы телеметрии. Используйте поставляемый compose-образ или установите расширение.
- **Celery — отдельный процесс.** Процесс FastAPI не выполняет фоновые задачи. Если вы запускаете `uvicorn` отдельно, извлечение документов, напоминания и синхронизация интеграций будут молча накапливаться в очереди Redis. Поставляемые compose-файлы и `run-dev.sh` запускают их вместе.
- **Функции ИИ требуют внешнего LLM.** OCR, извлечение документов и чат-ассистент обращаются к OpenAI-совместимому эндпоинту, который вы предоставляете (OpenAI, vLLM, Ollama и т. д.). Остальное приложение работает без него.
- **Мобильные данные поступают через интеграции.** Высокочастотная телеметрия (частота сердечных сокращений, шаги, CGM) хранится и отображается в графиках через вебхук, bridge SDK или интеграцию с FHIR-сервером; собственное мобильное приложение — в планах.
- **Каналы уведомлений.** В приложении (WebSocket) и Web Push (VAPID) полностью реализованы. Email и SMS — заглушки.
- **Покрытие FHIR.** 20 R4-ресурсов доступны через фасад (не полная спецификация). `_format=xml`, обработка transaction/batch Bundle и `POST /_search` — в планах. Данные телеметрии хранятся вне строгого FHIR (компромисс по производительности) и исключаются из FHIR-экспорта.
- **Покрытие тестами.** Бэкенд имеет 3900+ тестов pytest; фронтенд — 100+ файлов vitest (775 тестов), запускаемых в CI; end-to-end-набора пока нет.
- **Нет медицинского сертификата.** Это программное обеспечение не сертифицировано для клинического использования, не имеет сертификатов HIPAA/GDPR и не должно использоваться для принятия решений о диагностике или лечении (см. [Disclaimer](#disclaimer)).

## Ключевые особенности

**Недавно выпущено** — единый реестр каталогов с доступом на основе владения, межкаталожный граф знаний, гибридный поиск (trigram + FTS + RRF), фасад FHIR R4, предложения с участием человека в контуре и автовозобновлением, единая система уведомлений и Android bridge SDK для двусторонней мобильной синхронизации.

**В планах**

- **Собственное мобильное приложение** — bridge SDK уже обеспечивает двустороннюю синхронизацию; следующее — выделенное приложение.
- **Более глубокие инсайты по биомаркерам** — корреляции органов/симптомов, контекстные объяснения «почему это важно?».
- **Расширенное соответствие FHIR R4** — `_format=xml`, обработка transaction/batch Bundle, `POST /_search` (для взаимодействия с клиниками).
- **Полный набор сквозных тестов** — Playwright или Cypress, покрывающие конвейер: документ → извлечение → биомаркер.

## Contributing

Вклад в проект приветствуется. Ознакомьтесь с [CONTRIBUTING.md](../CONTRIBUTING.md) и [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md), настройте рабочую среду разработки через [Quick start → Development](#quick-start) и прочитайте [Development Guide](../docs/dev/development.md) для информации о стиле кода, тестировании и процессе версионирования.

Для изменений бэкенда перед отправкой выполните `ruff check` / `ruff format` и набор тестов pytest (`cd backend && ./run-tests.sh`). Для изменений фронтенда `pnpm run build` (tsc strict + vite) и `pnpm run lint` должны завершаться успешно.

## Support the project

Если Health Assistant помог вам взять под контроль свои медицинские данные или вы считаете, что инфраструктура здоровья с приоритетом приватности должна существовать, пожалуйста, рассмотрите возможность поддержки дальнейшего развития и сопровождения проекта.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/neuronection)

## Security

Обнаружили уязвимость? Не создавайте публичную issue — ознакомьтесь с [SECURITY.md](../SECURITY.md)
и используйте [конфиденциальное сообщение об уязвимости](https://github.com/health-assistant-io/health-assistant/security/advisories/new) на GitHub
для ответственного раскрытия.

<!-- NEURONECTION:ECOSYSTEM:START -->
---

<div align="center">

### Часть семейства Neuronection

**Health Assistant** — один из четырёх связанных open-source (Apache-2.0) ИИ-ассистентов
для важных жизненных решений: структурированные данные вместо потоков текста, ИИ,
объясняющий свои рассуждения, и вы — в контроле над своими данными.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://neuronection.com/logos/health-light.svg?v=2">
        <img src="https://neuronection.com/logos/health.svg?v=2" height="34" alt="Health Assistant">
      </picture>
      <br>
      <a href="https://neuronection.com/en/health/"><strong>Health Assistant</strong> <sub>· этот репозиторий</sub></a>
      <br><sub>Self-hosted медицинские записи с приоритетом приватности — результаты анализов, биомаркеры, документы и AI-инсайты по вашим собственным данным.</sub>
      <br><sub><a href="https://github.com/health-assistant-io/health-assistant">GitHub</a> · <a href="https://health-assistant.io">health-assistant.io</a></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://neuronection.com/logos/career-light.svg?v=2">
        <img src="https://neuronection.com/logos/career.svg?v=2" height="34" alt="Career Assistant">
      </picture>
      <br>
      <a href="https://neuronection.com/en/career/"><strong>Career Assistant</strong></a>
      <br><sub>Карта мира профессий — генеалогическое дерево + граф связей, AI-скоринг соответствия и пути в университеты, создано для студентов, определяющих своё будущее.</sub>
      <br><sub><a href="https://github.com/neuronection/career-assistant">GitHub</a> · <a href="https://github.com/neuronection/career-assistant/tree/main/docs">Docs</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://neuronection.com/logos/study.svg?v=2" height="34" alt="Study Assistant">
      <br>
      <a href="https://neuronection.com/en/study/"><strong>Study Assistant</strong></a>
      <br><sub>Локальный учебный рабочий стол, в браузере или на десктопе — AI-библиотека курсов, рукописный ввод, чат и практика; математика в приоритете, не привязано к предмету.</sub>
      <br><sub><a href="https://github.com/neuronection/study-assistant">GitHub</a> · <a href="https://github.com/neuronection/study-assistant/tree/main/docs">Docs</a></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://neuronection.com/logos/desktop.svg?v=2" height="34" alt="Desktop Assistant">
      <br>
      <a href="https://neuronection.com/en/desktop/"><strong>Desktop Assistant</strong></a>
      <br><sub>AI-лаунчер в системном трее для Windows, Linux и macOS — глобальная горячая клавиша, стриминговый чат, голосовой ввод, вложения; история хранится только локально.</sub>
      <br><sub><a href="https://github.com/neuronection/desktop-assistant">GitHub</a> · <a href="https://github.com/neuronection/desktop-assistant/tree/main/docs">Docs</a></sub>
    </td>
  </tr>
</table>

Создано и поддерживается [Ilias Chatzopoulos](https://github.com/constLiakos)
· [LinkedIn](https://www.linkedin.com/in/ilias-chatzopoulos-aabb22163/)
· [info@health-assistant.io](mailto:info@health-assistant.io) · [info@neuronection.com](mailto:info@neuronection.com)

[neuronection.com](https://neuronection.com) — одна экосистема, четыре продукта
· [♥ Поддержать разработку](https://buymeacoffee.com/neuronection) · поставьте звезду тому, чем пользуетесь

</div>
<!-- NEURONECTION:ECOSYSTEM:END -->

## Лицензия

Apache License 2.0 — см. [LICENSE](../LICENSE) и [NOTICE](../NOTICE) для подробностей. Третьесторонние ресурсы (диаграммы анатомических поверхностей, CC BY-SA 3.0) и наборы кодов клинической терминологии (LOINC, SNOMED CT, ICD-10, ATC, CVX) используются в соответствии с их лицензиями — см. NOTICE для условий по каждой системе и примечания о доступности SNOMED по странам.

## Отказ от ответственности

Данное программное обеспечение, включая его ИИ-чат-бота и агентные функции, которые могут предоставлять информацию, рекомендации или объяснения, связанные со здоровьем и приёмом лекарственных средств, предназначено исключительно для информационных и оздоровительных целей. Оно **не** предоставляет медицинскую диагностику и не является заменой профессиональной медицинской помощи. Всегда консультируйтесь с квалифицированными медицинскими специалистами по вопросам здоровья, диагностики или перед принятием каких-либо медицинских решений на основе вывода программного обеспечения.
