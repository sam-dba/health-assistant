> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/sdk/quickstart.md`](../../../../docs/dev/sdk/quickstart.md) · Полный реестр ревизии: [Ревизия русских документов](../../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **100,0%**).

# Быстрый старт — временный сервер, dev-dummy и ваши первые синхронизированные наблюдения

Один путь, примерно десять минут: поднять временную базу данных, запустить бэкенд Health Assistant против неё, подключить референсную расширенную надстройку `dev_dummy`, инициировать синхронизацию — и реальные наблюдения появятся. Все команды ниже выполнялись против одноразового Postgres + Redis (docker) ровно в том виде, как показано; JSON-ответы — фактический вывод, обрезанный до значимых полей. Тот же конвейер закреплён тестами `backend/tests/test_dev_dummy_provider.py` (хуки провайдера, без БД) и наборами тестов движка синхронизации (`backend/tests/test_integration_sync_telemetry_split.py`).

**Предварительные требования**

- Клон `backend/` с настроенным окружением (`uv sync` — dev-поток репозитория запускает всё через `uv run`).
- Docker, для временного TimescaleDB + Redis (образ тот же, что использует dev-стек репозитория, `timescale/timescaledb:latest-pg16`).
- Временный каталог: `mkdir -p /tmp/ha-sdk-quickstart && cd /tmp/ha-sdk-quickstart`
  (ни одна команда ниже не пишет в ваше рабочее дерево).

**Критерий успеха:** одна синхронизация возвращает
`"metrics_synced": 5`, а `GET /observations` перечисляет строки артериального давления, массы тела и настроения для вашего пациента, тогда как частота сердечных сокращений попадает в хранилище телеметрии (TimescaleDB) — это штатная маршрутизация движка, а не ошибка вашей синхронизации.

## 1. Временный Postgres + Redis

```bash
docker run -d --name ha-qs-pg \
  -e POSTGRES_USER=qs_owner -e POSTGRES_PASSWORD=qs_pw_ha_sdk \
  -e POSTGRES_DB=ha_sdk_qs -p 127.0.0.1:5437:5432 \
  timescale/timescaledb:latest-pg16
docker run -d --name ha-qs-redis -p 127.0.0.1:6381:6379 redis:7-alpine
```

Схема Health требует TimescaleDB (гипертаблицы), поэтому обычный образ `postgres` не подойдёт.

## 2. Миграция временной базы данных

Выполняется из `backend/`; переменные окружения `POSTGRES_*` / `REDIS_URL` — единственные параметры БД/Redis, которые читаются настройками:

```bash
cd backend
POSTGRES_USER=qs_owner POSTGRES_PASSWORD=qs_pw_ha_sdk \
POSTGRES_DB=ha_sdk_qs POSTGRES_PORT=5437 \
REDIS_URL=redis://localhost:6381 \
uv run alembic upgrade head
```

Фактический вывод (хвост):

```text
INFO  [alembic.runtime.migration] Running upgrade  -> 0001_baseline, Baseline schema — the single root of the health-assistant migration chain.
INFO  [alembic.runtime.migration] Running upgrade 0001_baseline -> 0002_telemetry, Telemetry aggregate ladder — created once, frozen.
INFO  [alembic.runtime.migration] Running upgrade t1e2m3p4r5o6 -> c1h2a4t5t6r, Model rows gain the chat_transport seam.
```

## 3. Запуск dev-сервера на временной БД

То же окружение, затем запуск приложения FastAPI (uvicorn — прямой аналог того, что `scripts/run-dev.sh` запускает под honcho):

```bash
POSTGRES_USER=qs_owner POSTGRES_PASSWORD=qs_pw_ha_sdk \
POSTGRES_DB=ha_sdk_qs POSTGRES_PORT=5437 \
REDIS_URL=redis://localhost:6381 \
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

`HA_APP_ENV` по умолчанию равен `development`, поэтому мастер настройки первого запуска открыт, а ключи подписи генерируются на каждый процесс
(правило «ключи автогенерируются в dev» — перезапуски осиротавливают сессии;
для временного прогона это не проблема).

## 4. Инициализация, создание пациента, поиск расширения

```bash
# First-run setup wizard: creates tenant + SYSTEM_ADMIN, returns tokens.
curl -s -X POST http://127.0.0.1:8000/api/v1/auth/setup \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@quickstart.local","password":"quickstart-pass-1","full_name":"QS Admin","tenant_name":"Quickstart"}'
# → {"access_token": "...", "refresh_token": "...", "token_type": "bearer", ...}

TOKEN=<paste the access_token>

curl -s -X POST http://127.0.0.1:8000/api/v1/patients \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"name":{"family":"Demo","given":["Ada"]},"gender":"female","birth_date":"1990-01-01"}'
# → {"id": "4b0939ec-…", "gender": "FEMALE", "birth_date": "1990-01-01", …}

PATIENT_ID=<paste the patient id>

# The bundled extensions are enabled by default (admin-curated host profile):
curl -s "http://127.0.0.1:8000/api/v1/integrations/available" \
  -H "Authorization: Bearer $TOKEN"
```

Фактический вывод каталога (сокращено по строкам):

```text
dev_dummy | Developer Dummy Data
fhir_server | FHIR Server (Hospital Sync)
health_assistant_bridge | Health Assistant Bridge
mcp_client | MCP Client
webhook | Universal Webhook
```

## 5. Подключение dev-dummy через config flow

Интерфейс конфигурации — это данные (JSON-схема, которую рендерит фронтенд —
[Core Concepts → config flow](../../../../docs/dev/sdk/core-concepts.md)); тот же эндпоинт работает
через curl:

```bash
curl -s "http://127.0.0.1:8000/api/v1/integrations/dev_dummy/config-flow" \
  -H "Authorization: Bearer $TOKEN"
```

Фактический ответ (сокращён):

```text
instance_name       | Instance Name                | default "Dev Dummy"
sync_interval       | Sync Interval (Minutes)      | default 15
webhook_secret      | Webhook Signing Secret       | optional
generate_heart_rate | Generate Heart Rate (bpm)    | default true
generate_blood_pressure | Generate Blood Pressure (mmHg) | default true
...
```

Отправьте (это создаёт **инстанс** и возвращает machine secrets, выданные платформой —
отображаются ровно один раз):

```bash
curl -s -X POST "http://127.0.0.1:8000/api/v1/integrations/dev_dummy/config-flow?patient_id=$PATIENT_ID" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"instance_name":"SDK Quickstart","sync_interval":5,"generate_heart_rate":true,
       "generate_blood_pressure":true,"generate_weight":true,"generate_mood":true,
       "enable_clinical_events":true,"enable_examinations":true,
       "enable_catalog_proposals":true,"enable_hitl_proposals":true,"enable_documents":true}'
```

Структура ответа (два секрета генерируются на инстанс и отображаются один раз;
значения ниже — заглушки):

```json
{
  "message": "Integration configured successfully.",
  "webhook_secret": "<generated-webhook-secret>",
  "api_secret": "<generated-api-secret>",
  "secret_notice": "Store these secrets now — they are shown only once and are required to sign webhook/API requests (HMAC-SHA256)."
}
```

Всё, что объявляет входящий интерфейс (вебхук или двунаправленный API),
получает свой HMAC-секрет, выданный здесь и зашифрованный Fernet с id инстанса
в качестве контекстной привязки — UUID в URL лишь идентифицирует,
но никогда не аутентифицирует.

## 6. Синхронизация и просмотр наблюдений

```bash
curl -s "http://127.0.0.1:8000/api/v1/integrations/active?patient_id=$PATIENT_ID" \
  -H "Authorization: Bearer $TOKEN"
# → [{"id": "e6fd2b8f-…", "domain": "dev_dummy", "status": "ACTIVE", "last_synced_at": null, …}]

INSTANCE_ID=<paste the id>

curl -s -X POST "http://127.0.0.1:8000/api/v1/integrations/instance/$INSTANCE_ID/sync?patient_id=$PATIENT_ID" \
  -H "Authorization: Bearer $TOKEN"
```

Реальный ответ:

```json
{
  "message": "Sync completed successfully",
  "metrics_synced": 5,
  "pulled": 5,
  "dropped_invalid": 0,
  "status": "success",
  "last_synced_at": "2026-10-18T01:14:06.959206Z"
}
```

Один цикл синхронизации dev-dummy-инстанса полного охвата сделал всё это:

```bash
curl -s "http://127.0.0.1:8000/api/v1/observations?patient_id=$PATIENT_ID&limit=10" \
  -H "Authorization: Bearer $TOKEN"
```

Реальные строки (сокращённые):

```text
    8480-6  Systolic blood pressure      120.0 mmHg
    8462-4  Diastolic blood pressure     87.0 mmHg
   29463-7  Body weight                  70.4 kg
dev-dummy-mood  Mood (self-reported)         ok
```

Четыре записи FHIR Observation — и пятое значение (частота сердечных сокращений `8867-4`) *не потеряно*: ЧСС — это биомаркер с флагом телеметрии, поэтому движок направил его в гипертаблицу `telemetry_data` (TimescaleDB), а не в FHIR-таблицу. То же самое видно на стороне сервера:

```sql
SELECT device_id, slug, value, unit FROM telemetry_data;
--     device_id     |    slug     | value | unit
--  "SDK Quickstart" | heart-rate  |   98  | bpm
```

И остальная часть данных тоже поступила: демо-осмотр (`General Examination`, 2026-10-18), клиническое событие «Influenza-like illness (dev_dummy demo)», импортированный документ `dev_dummy_demo_report.txt` (с меткой `source_integration_id`), автоматически применённое предложение биомаркера `dev_dummy_sleep_quality_score` и одно поставленное в очередь HITL-предложение концепции (`create_concept`, статус `proposed`).

## Что дальше

- [Core Concepts](../../../../docs/dev/sdk/core-concepts.md) — для терминов, которые вы только что использовали, а затем [Authoring & Configuration](../../../../docs/dev/sdk/authoring-and-configuration.md), чтобы заменить синтетический генератор dev-dummy на ваш реальный источник.
- Рецепт моста показывает, как *клиент* отправляет данные в этот же конвейер: [Examples → the bridge recipe](../../../../docs/dev/sdk/examples-and-use-cases.md).
- Для очистки: остановите сервер, затем выполните `docker rm -f ha-qs-pg ha-qs-redis` и удалите временный каталог.
