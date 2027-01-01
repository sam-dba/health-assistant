# Health Assistant: учебник и методические рекомендации по запуску, совместной работе и использованию приложения

> Актуальность под upstream 0.18.2 и полный реестр переводов: [Ревизия русских документов](DOCUMENTATION_AUDIT_RU.md).

**Версия документа:** 31 декабря 2026 г.  
**Проверено на реальном хосте:** Windows (Git Bash + PowerShell), Docker Desktop (`Docker Engine 29.10.2`, Compose `v5.8.1`), Python `.venv` = `3.12.0` (системный `python` — `3.11.9`, для backend недостаточен!), Node `v26.13.0`.  
**Проверенная конфигурация стека:** ветка `feat/ru-locale` с правками ревизии, локальные образы `health-assistant-backend:ru-local` и `health-assistant-frontend:ru-local`, `docker-compose.standalone.yml`, HTTP `http://localhost:8090` (`127.0.0.1`), PostgreSQL на `127.0.0.1:5433`, Redis на `127.0.0.1:16380`.

Сопутствующие документы этой ревизии (в том же каталоге `ru/`):
- [LOCALIZATION_AUDIT_RU.md](LOCALIZATION_AUDIT_RU.md) — технический отчёт по локализации интерфейса, гейтам и оставшимся английским участкам.
- [NSI_CLASSIFIERS_AUDIT_RU.md](NSI_CLASSIFIERS_AUDIT_RU.md) — проверка классификаторов по официальному реестру НСИ Минздрава (OID, версии, машинная сверка 57 кодов диагнозов с МКБ-10 v2.27).

> **О безопасности и чужих приложениях.** Во всех командах ниже никогда не используйте `docker compose down -v`, `scripts/reset-dev-db.sh` или `pytest` на боевой/чужой БД. Флаг `-v` удаляет именованные тома вместе с базой данных и загруженными файлами. На этом хосте порт `5432` принадлежит **чужому** контейнеру `doctrag-db` (PostgreSQL 18) — его нельзя ни останавливать, ни указывать в конфигурации Health Assistant.

---

## Оглавление

1. [Что это за приложение и из каких частей состоит](#1-что-это-за-приложение-и-из-каких-частей-состоит)
2. [Проверка хоста и карта портов](#2-проверка-хоста-и-карта-портов)
3. [Режимы запуска — какой выбрать](#3-режимы-запуска--какой-выбрать)
4. [Всё о `.env` и `docker compose`](#4-всё-о-env-и-docker-compose)
5. [Сценарий А — Docker Standalone с локальными русскими образами (основной, проверенный)](#5-сценарий-а--docker-standalone-с-локальными-русскими-образами-основной-проверенный)
6. [Сценарий Б — совместный запуск со сторонними приложениями и существующими БД](#6-сценарий-б--совместный-запуск-со-сторонними-приложениями-и-существующими-бд)
7. [Сценарий В — подключение к существующему PostgreSQL (внешняя БД)](#7-сценарий-в--подключение-к-существующему-postgresql-внешняя-бд)
8. [Сценарий Г — режим разработки на Windows без `run-dev.sh` (нативный backend + frontend)](#8-сценарий-г--режим-разработки-на-windows-без-run-devsh-нативный-backend--frontend)
9. [Тесты и проверки качества (Windows)](#9-тесты-и-проверки-качества-windows)
10. [Учебник пользователя: работа в приложении](#10-учебник-пользователя-работа-в-приложении)
11. [Руководство администратора: справочники, пользователи, ИИ, обслуживание](#11-руководство-администратора-справочники-пользователи-ии-обслуживание)
12. [Типовые ошибки и их решения (проверенные случаи)](#12-типовые-ошибки-и-их-решения-проверенные-случаи)
13. [Методические рекомендации по приведению к РФ-локализации и НСИ](#13-методические-рекомендации-по-приведению-к-рф-локализации-и-нси)
14. [Приложения: шаблоны `.env`, override-файлы, чек-листы](#14-приложения-шаблоны-env-override-файлы-чек-листы)

---

## 1. Что это за приложение и из каких частей состоит

**Health Assistant** — самостоятельно размещаемая (self-hosted) платформа персональных и семейных медицинских записей с приоритетом приватности: FastAPI на Python 3.12, React 18 SPA (Vite + TypeScript), PostgreSQL (пак `health-core-catalog` и FHIR R4 фасад), фоновые задачи Celery, интеграция с языковыми моделями (чат, извлечение показателей из документов, OCR, заполнение форм). Проект многопользовательский с изоляцией по организациям (`tenant_id`, роли, приглашения, TOTP/MFA, ключи шифрования данных).

### 1.1. Компоненты в Docker

| Сервис в Compose | Образ (в нашем `.env`) | Назначение | Открывается ли наружу в `standalone` |
|---|---|---|---|
| `nginx` | `nginx:1.30.6-alpine` | Единый шлюз: `/` → frontend SPA, `/api/` и WebSocket → backend, `/health`, `/ready`, `/flower/` (опционально) | **Да**, `HTTP_BIND:HTTP_PORT` (`127.0.0.1:8090` → порт `80` контейнера) |
| `frontend` | `health-assistant-frontend:ru-local` (или из реестра) | Раздача собранного SPA сервером `serve` на порту `3000` | Нет (доступен через nginx) |
| `backend` | `health-assistant-backend:ru-local` | API FastAPI (`uvicorn`), роль БД `neuronection_health_app` (только DML) | Нет (внутри Docker-сети `8000`) |
| `migrate` | тот же backend-образ | Одноразовый контейнер: `provision_db.py pre` → `alembic upgrade head` → `setup_checkpoints.py` → `provision_db.py post`. Завершается с кодом `0` | Нет (`restart: "no"`) |
| `worker` | backend-образ | Фоновые задачи Celery (OCR, NLP-извлечение, импорт/экспорт, синхронизация интеграций, уведомления) | Нет |
| `beat` | backend-образ | Планировщик периодических задач Celery (ровно **один** экземпляр, не масштабировать!) | Нет |
| `flower` | backend-образ | Мониторинг очередей Celery | Профиль `flower` (по умолчанию выключен), путь `/flower/` за basic-auth |
| `postgres` | `timescale/timescaledb:2.32.0-pg16` | PostgreSQL 16 + TimescaleDB | Только loopback `127.0.0.1:POSTGRES_PORT` |
| `redis` | `redis:7.4.12-alpine` | Брокер Celery, хранение токенов refresh/MFA-challenge, rate-limit и OAuth state. В контейнере стартует с `requirepass` | Только loopback `127.0.0.1:REDIS_PORT` |
| `backup` | `timescale/timescaledb:...` | Профиль `backup`: периодический `pg_dump -Fc` в `./backups` | Профиль `backup` (по умолчанию выключен) |

### 1.2. Две роли в базе данных (правило ADR-0064)

Приложение разделяет права БД на две роли (их имена жёстко заданы в скриптах `provision_db.py` и `init-roles.sh`):

- **`neuronection_health_owner`** — владелец базы/схемы (`OWNER`). Запускает миграции DDL и создаёт расширения. Пароль — `POSTGRES_PASSWORD`. Эта роль и её пароль должны быть только у сервиса `migrate` и административных скриптов бэкапа. Обычным контейнерам (`backend`, `worker`, `beat`) пароль владельца не передаётся.
- **`neuronection_health_app`** — роль времени исполнения, только `SELECT/INSERT/UPDATE/DELETE` (DML-only: без права `CREATE TABLE`, `SUPERUSER`, `CREATEROLE`, `CREATEDB`). Пароль — `HA_DB_PASSWORD` (должен **отличаться** от `POSTGRES_PASSWORD`). На таблицах включена политика Row-Level Security (RLS): приложение дополнительно передаёт контекст `tenant_id` или `system` через GUC-переменные сессии.

Это объясняет, почему обычный SQL-клиент под ролью приложения не сможет создать таблицу, а часть административных скриптов требует явного системного контекста (см. п. 11.2 про `create_system_admin.py`).

---

## 2. Проверка хоста и карта портов

### 2.1. Что уже занято на этом компьютере (зафиксировано 31.12.2026)

| Порт | Кто слушает / контейнер | Назначение | Рекомендация для Health Assistant |
|---|---|---|---|
| `127.0.0.1:5432` | **`doctrag-db`** (`pgvector/pgvector:pg18`), Docker-прокси `com.docker.backend.exe` | БД чужого проекта DocTrag (PostgreSQL 18) | **Не трогать и не подключать HA.** Наш HA Postgres ставим на `5433` (или другой свободный нестандартный) |
| `8080`, `8642`, `8643` | `doctrag-hermes`, `doctrag-logproxy` | HTTP и служебные порты проекта DocTrag | Не использовать под HA |
| `3050` | `firebird15` | Firebird SQL | Не использовать |
| `127.0.0.1:11434` | Ollama на хосте (`api/tags` отвечает `200`) | Локальный сервер LLM; также доступен `http://192.168.1.30:11434` | Для контейнеров не указывать `localhost` (см. п. 6.4) |
| Свободные и проверенные порты | Сейчас HA стек использует `8090` (HTTP), `5433` (PostgreSQL), `16380` (Redis); ранее свободны и `8000`, `3000`, `5555` | См. таблицу выбора режимов ниже | Всегда перепроверять перед `up` (порты меняются при запуске новых контейнеров — так порт `16379` в процессе проверки занял наш же временный тестовый Redis) |

### 2.2. Команды проверки портов и контейнеров

В **PowerShell**:
```powershell
# Список слушающих TCP-портов с PID процесса
Get-NetTCPConnection -State Listen |
  Sort-Object LocalPort |
  Select-Object LocalAddress, LocalPort, OwningProcess |
  Format-Table -AutoSize

# Проверить конкретный порт (пустой вывод = порт не слушается сейчас)
Get-NetTCPConnection -State Listen -LocalPort 5432,5433,8090,16379,16380 -ErrorAction SilentlyContinue

# Какой процесс держит порт (замените 2196 на нужный PID)
Get-Process -Id 2196 | Select-Object Name, Id, Path

# Запущенные контейнеры и их опубликованные порты
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
```

В **Git Bash**:
```bash
netstat -ano -p tcp | grep LISTENING | grep -E ':(5432|5433|6379|8000|8080|8090|16379|16380)\b'
tasklist //FI "PID eq <PID>"

# Самая надёжная проверка именно возможности bind() (Python)
python -c "import socket; s=socket.socket(); print('bind 8090:', s.connect_ex(('127.0.0.1',8090)))"
```
Внимание к Windows-кодировке вывода PowerShell (`tasklist`/CP866): кириллические заголовки в Git Bash могут отображаться крякозябрами — на смысл `LISTENING` и PID это не влияет.

### 2.3. Порты в каждом compose-файле — таблица переменных `.env`

Главное, что нужно понимать: **`POSTGRES_PORT` и `REDIS_PORT` в `.env` меняют только внешний порт, опубликованный на хосте, а не адрес внутреннего подключения между контейнерами.** Контейнеры общаются друг с другом по внутренней Docker-сети: `postgres:5432` и `redis:6379` независимо от того, на каком внешнем порту опубликована БД для вашего `psql` или DBeaver.

| Переменная `.env` | `docker-compose.standalone.yml` | `docker-compose.prod.yml` | `docker-compose.dev.yml` / `dev-db.yml` |
|---|---|---|---|
| `HTTP_PORT` | **Да** — публичный порт nginx (`HTTP_PORT` → `80`). Единственный внешний адрес приложения | Не используется (шлюза nginx нет) | Не основной порт |
| `HTTP_BIND` | **Да** — IP-адрес, на котором слушает nginx (по умолчанию в compose `0.0.0.0`; для локальной работы рекомендуем `127.0.0.1`) | Нет | Нет |
| `POSTGRES_PORT` | Loopback `127.0.0.1:POSTGRES_PORT` → `postgres:5432` | То же (loopback) | Loopback `127.0.0.1:POSTGRES_PORT` → БД |
| `REDIS_PORT` | Loopback `127.0.0.1:REDIS_PORT` → `redis:6379` | Loopback `127.0.0.1:REDIS_PORT` → `redis:6379` | Loopback `127.0.0.1:REDIS_PORT` → `redis:6379` |
| `BACKEND_PORT` | **Не публикуется** (backend только внутри сети, `nginx` ходит на `backend:8000`) | **Да**, `BACKEND_BIND:BACKEND_PORT` → `8000` | Да (`BACKEND_PORT` → `8000`) |
| `BACKEND_BIND` | Не влияет на публикацию backend | **Да** (по умолчанию `127.0.0.1`) | Нет (без host_ip в dev) |
| `FRONTEND_PORT` | **Не публикуется** | **Да**, `FRONTEND_BIND:FRONTEND_PORT` → `3000` | Да (`FRONTEND_PORT` → `3000`) |
| `FRONTEND_BIND` | Нет | **Да** (по умолчанию `127.0.0.1`) | Нет |
| `FLOWER_PORT` | Flower работает за nginx `/flower/`, отдельный порт не публикуется | Да, публикация порта flower (профиль) | Публикация порта flower в dev-стеке |
| `STACK_NAME` | **Игнорируется** — в файле жёстко `name: health-assistant` | **Да** — задаёт имя проекта Compose, сети, томов и префикс `container_name` (`${STACK_NAME}-...`) | Проверить по конкретному файлу (`dev` не использует такой общий шаблон) |

Из-за жёстких `name: health-assistant` и `container_name: health-assistant-*` в `standalone.yml` запуск двух standalone-стеков одновременно на одной машине «по умолчанию» невозможен (будут перезаписываться контейнеры первого стека). Для второго параллельного стенда используйте `docker-compose.prod.yml` с отдельным `STACK_NAME` (например `STACK_NAME=health-assistant-ru-dev`) или отдельный override с переопределёнными `container_name` и `name`.

---

## 3. Режимы запуска — какой выбрать

| Режим | Для кого и зачем | Плюсы | Минусы / ограничения на этом хосте |
|---|---|---|---|
| **А. Standalone Docker с локальными `ru-local` образами** | Работа с приложением на русском интерфейсе, эксплуатация одним экземпляром | Один публичный URL (`http://localhost:8090`), nginx, автоматические миграции, работа рядом с `doctrag` без конфликта портов; проверено вживую на этом хосте | Нужно сначала собрать локальные образы (`ghcr.io/...:latest` не содержит русскую ветку); фиксированный проект `health-assistant` |
| **Б. Prod Compose с `STACK_NAME` + `HA_*_IMAGE`** | Несколько изолированных копий рядом или собственный внешний reverse proxy (nginx/Caddy на Windows) | Изоляция сетей/томов/контейнеров через `STACK_NAME` | Нет встроенного nginx-шлюза — нужно настроить прокси перед `backend` и `frontend` и выставить согласованные `APP_URL`/`FRONTEND_URL`/CORS |
| **В. Внешний PostgreSQL (существующий инстанс)** | Разрешено поднять отдельную БД на уже работающем сервере PostgreSQL, не поднимая контейнер `postgres` | Не тратится память на ещё один инстанс БД | Нужна отдельная БД и две роли (`owner`/`app`), расширения `pgcrypto`/`pg_trgm`, обязательно `docker-compose.external-db.example.yml` (через один `.env` не переключается). **Никогда не на чужую БД и не на `doctrag-db` (PG18)** |
| **Г. Dev-инфраструктура в Docker + backend/frontend на Windows** | Разработка кода с горячей перезагрузкой Python и Vite HMR | Быстрая итерация кода; наш `ru.json` подхватывается сразу | Нативно на Windows `run-dev.sh` не работает; нужны специальные команды запуска `uvicorn` (SelectorEventLoop) и Celery (`--pool=solo`) из раздела 8 (проверены вживую) |

---

## 4. Всё о `.env` и `docker compose`

### 4.1. Семь правил, которые экономят часы отладки (все проверены практикой)

1. **Всегда передавайте `--env-file .env` при запуске compose из корня репозитория.**
   Compose ищет файл окружения **в каталоге первого compose-файла** (`docker/.env`), а не в текущей папке. Без `--env-file .env` команда `docker compose -f docker/docker-compose.standalone.yml config` падает с ошибками вида `required variable HA_DB_PASSWORD is missing...`, а команда с `--env-file .env` отрабатывает успешно.

2. **Скрипт `scripts/install.sh` и `docker compose` напрямую ведут себя по-разному с локальными тегами образов.**
   `install.sh` проверяет иммутабельность пинов и отвергает «mutable» теги вроде `ru-local` или `latest` (`Mutable image ref refused`). Поэтому с самосборными образами (`HA_BACKEND_IMAGE=health-assistant-backend:ru-local`) запускайте стек **напрямую через `docker compose ... up -d`**, а не установщиком.

3. **Образ из реестра `ghcr.io/...:latest` — английский.**
   Русская локаль существует в локальной ветке `feat/ru-locale` (коммит `3f22aeaa` + наши правки) и ещё не опубликована в официальных prebuilt-образах. Если в `.env` не заданы `HA_BACKEND_IMAGE`/`HA_FRONTEND_IMAGE` (или не использован `build`), вы получите стандартный английский интерфейс.

4. **Перед каждым `up` проверяйте рендер конфигурации.**
   ```bash
   docker compose --env-file .env -f docker/docker-compose.standalone.yml config
   ```
   Команда не меняет систему и сразу показывает, какие реальные `image`, `ports` и `environment` получит каждый контейнер. Для машинной проверки списка включённых сервисов удобно `config --services`.

5. **Переменная `HA_DATABASE_URL` (если явно задана в `.env`) перекрывает все `POSTGRES_*`.**
   В `backend/app/core/config.py` (`assemble_db_connection`) `HA_DATABASE_URL` строится из `POSTGRES_USER`/`POSTGRES_PASSWORD`/`POSTGRES_HOST`/`POSTGRES_PORT`/`POSTGRES_DB` **только если `HA_DATABASE_URL` пуста**. Если вы скопировали из примера строку `HA_DATABASE_URL=...localhost:5432...` и потом поменяли `POSTGRES_PORT=5433`, подключение останется на `5432`! Аналогично `REDIS_URL` перекрывает `REDIS_PORT`.

6. **При `HA_APP_ENV=production` Python-код не ищет `.env` автоматически.**
   Функция `_resolve_env_file()` в `config.py` ищет `.env` вверх по дереву папок только для окружений `development`, `test`, `testing`. Если backend запускается на хосте с `HA_APP_ENV=production`, задайте переменную окружения **`HA_ENV_FILE=D:/Projects/EMR-Assistant/health-assistant/.env`** (или экспортируйте все нужные переменные в среду процесса). Внутри контейнеров этой проблемы нет — Compose сам передаёт переменные через `environment:`.

7. **Пароли ролей PostgreSQL не меняются в уже созданном томе просто от правки `.env`.**
   Роли и БД создаются скриптами `/docker-entrypoint-initdb.d/` **только при первом старте на пустом каталоге данных**. Для сервиса `migrate` в `standalone` это частично смягчается: `provision_db.py pre` делает `ALTER ROLE neuronection_health_app ... PASSWORD` и синхронизирует пароль приложения с `HA_DB_PASSWORD`, но **пароль роли владельца `neuronection_health_owner` должен совпадать с тем, что был задан при первой инициализации тома**. Мы проверили перед запуском, что `POSTGRES_PASSWORD` из `.env` совпадает с инициализированным томом (сравнение без вывода секретов) — поэтому том поднялся и миграции прошли.

### 4.2. Обязательные секреты и ключи и как их сгенерировать

В `.env` должны быть сильные, разные значения:

- `POSTGRES_PASSWORD` — пароль владельца БД (`python -c "import secrets; print(secrets.token_urlsafe(24))"`). Токен из `token_urlsafe` состоит только из букв, цифр, `-` и `_` — он безопасен вставлять прямо в URL строки подключения без percent-encoding. Не используйте в production `admin123`, `password`, `postgres`, `secret`, `changeme`, `secure_password_here` — валидатор `config.py` **отказывается стартовать** с такими значениями при `HA_APP_ENV=production`.
- `HA_DB_PASSWORD` — пароль роли приложения, **обязательно другой**, чем `POSTGRES_PASSWORD`. При равенстве этих двух паролей скрипт `init-roles.sh` отказывается инициализировать БД.
- `REDIS_PASSWORD` — пароль Redis (нужен для Docker-стеков: `redis-server --requirepass`). Используйте URL-safe строку (без спецсимволов `@`, `:`, `/`, `#`), так как Redis URL в compose вставляет её в `redis://:ПАРОЛЬ@redis:6379` без кодирования.
- `HA_SESSION_KEY` и `HA_REFRESH_KEY` — подписи JWT сессий и refresh-токенов (длинные случайные строки `secrets.token_urlsafe(48)`). Если их потерять или сгенерировать новые — все выданные ранее сессии станут недействительны (пользователей выкинет на вход).
- `HA_DATA_KEY` — ключ шифрования данных/секретов интеграций «at rest» в формате **Fernet** (44 URL-safe base64 символа). Генерация: `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`.
  > **Критически важно:** `HA_DATA_KEY` нельзя менять на уже работающей БД простой правкой `.env` — зашифрованные ранее секреты (токены интеграций, ключи провайдеров ИИ) перестанут расшифровываться! Штатная ротация ключа делается через `HA_DATA_KEY_PREVIOUS` (старый ключ переносится в `HA_DATA_KEY_PREVIOUS`, новый ставится в `HA_DATA_KEY`, выполняется процедура перешифрования из документации бэкапа/безопасности). Храните резервную копию `HA_DATA_KEY` вместе с бэкапами БД — без этого ключа бэкап зашифрованных секретов бесполезен.
- `FLOWER_PASSWORD` — обязательна в production для защиты Flower (проверяется даже если профиль flower выключен — интерполяция Compose проверяет `${FLOWER_PASSWORD:?...}` при рендере `config`).
- `HA_SESSION_KEY`/`HA_REFRESH_KEY`/`HA_DATA_KEY` у вас в текущем корневом `.env` уже существуют — **не перезаписывайте их новыми при настройке портов**, иначе разлогинятся пользователи и сломаются секреты интеграций.

Генерация всех новых ключей разом на хосте (используйте Python 3.12 из `.venv`, чтобы был модуль `cryptography`):
```powershell
& "D:\Projects\EMR-Assistant\health-assistant\.venv\Scripts\python.exe" -c "import secrets; from cryptography.fernet import Fernet; print('POSTGRES_PASSWORD='+secrets.token_urlsafe(24)); print('HA_DB_PASSWORD='+secrets.token_urlsafe(24)); print('REDIS_PASSWORD='+secrets.token_urlsafe(24)); print('FLOWER_PASSWORD='+secrets.token_urlsafe(24)); print('HA_SESSION_KEY='+secrets.token_urlsafe(48)); print('HA_REFRESH_KEY='+secrets.token_urlsafe(48)); print('HA_DATA_KEY='+Fernet.generate_key().decode())"
```
Вывод этой команды содержит секреты — вставляйте в локальный `.env` (который занесён в `.gitignore`), не вставляйте в тикеты, чаты или git.

---

## 5. Сценарий А — Docker Standalone с локальными русскими образами (основной, проверенный)

Это ровно тот путь, который сейчас поднят и проверен на вашем компьютере.

### 5.1. Итоговые значения в `health-assistant/.env` (несекретная часть)

Секреты (`POSTGRES_PASSWORD`, `HA_DB_PASSWORD`, `REDIS_PASSWORD`, `HA_*_KEY`...) оставлены вашими существующими. Несекретные параметры выставлены так:

```dotenv
HA_APP_ENV=production
DEBUG=false
APP_URL=http://localhost:8090

POSTGRES_DB=neuronection_health
POSTGRES_USER=neuronection_health_owner
# POSTGRES_PASSWORD и HA_DB_PASSWORD — ваши существующие разные пароли
POSTGRES_PORT=5433

REDIS_PORT=16380
# REDIS_PASSWORD — ваш существующий пароль

BACKEND_PORT=8000
BACKEND_BIND=127.0.0.1
FRONTEND_PORT=3000
FRONTEND_BIND=127.0.0.1
FLOWER_PORT=5555
HTTP_PORT=8090
HTTP_BIND=127.0.0.1
HA_TRUSTED_PROXY_COUNT=1
ENABLE_API_DOCS=false

# Локально собранные образы с русской локалью:
HA_BACKEND_IMAGE=health-assistant-backend:ru-local
HA_FRONTEND_IMAGE=health-assistant-frontend:ru-local
```
Пояснения:
- `HTTP_BIND=127.0.0.1` вместо стандартного `0.0.0.0` означает, что медицинские данные и вход по HTTP доступны только с этого компьютера, но не по сети Wi-Fi/LAN (по HTTP без TLS открывать наружу небезопасно). Если нужен доступ с других устройств дома — ставьте `HTTP_BIND=0.0.0.0` осознанно и только в доверенной сети/VPN, либо настраивайте TLS (см. `docker/nginx-TLS.conf` в английской документации).
- `HA_TRUSTED_PROXY_COUNT=1` — ровно один доверенный прокси перед backend (встроенный nginx). Так правильно вычисляется реальный IP клиента для rate-limit.
- `BACKEND_PORT`/`FRONTEND_PORT` в `standalone` наружу не выставляются, но оставлены для совместимости скриптов.

### 5.2. Как собрать русские образы

#### Backend (обязательно через проектный `docker/Dockerfile`)

Запускать из корня `health-assistant` (контекст сборки — **вся папка `health-assistant`**, потому что Dockerfile копирует `contracts/` и `backend/`):

```bash
cd /d/Projects/EMR-Assistant/health-assistant
docker build -f docker/Dockerfile -t health-assistant-backend:ru-local .
```
В Dockerfile зашита загрузка и проверка sha256 клинического пака `v2026.12.04.3` (`stage seedbundle`). Убедитесь, что хосту доступны GitHub, Docker Hub (`python:3.12-slim`, `ghcr.io/astral-sh/uv`), Debian apt и PyPI.

> **Почему сборка backend может идти 10–15 минут на Windows:** самый медленный шаг — `RUN useradd ... && chown -R ha:ha /app ...` и финальные `exporting layers`/`unpacking` по тяжёлому виртуальному окружению `.venv` (173+ пакета Python, включая ML-библиотеки). Это нормальная особенность Docker Desktop на Windows при сканировании файлов антивирусом. Наша проверенная сборка заняла 14 мин 06 с — не прерывайте её при долгом шаге `chown -R` или `unpacking`. На следующих сборках (если не менялись зависимости `uv.lock` и `pyproject.toml`) этапы `uv sync` берутся из кэша, но `chown -R` перезапускается после обновления кода.

#### Frontend — два рабочих способа

**Способ 1 (стандартный для CI/Linux) — проектный `Dockerfile.frontend`:**
```bash
cd /d/Projects/EMR-Assistant/health-assistant
docker build -f docker/Dockerfile.frontend -t health-assistant-frontend:ru-local .
```
На мощной машине с Docker Compose можно собрать сразу через добавленный нами шаблон:
```bash
docker compose --env-file .env \
  -f docker/docker-compose.standalone.yml \
  -f docker/docker-compose.ru-local-build.example.yml \
  build backend frontend
```
Шаблон `docker/docker-compose.ru-local-build.example.yml` уже проверен на рендер (`config --format json`): всем backend-сервисам (`migrate`, `backend`, `worker`, `beat`, `flower`) задаёт `build.dockerfile: docker/Dockerfile`, а `frontend` — `docker/Dockerfile.frontend`, контекст `..` (корень репо) и локальные теги образов.

**Способ 2 (быстрый и проверенный на этом хосте с 16 ГБ RAM) — упаковка собранного на хосте `dist` в идентичный runtime-образ:**
На этом компьютере полный контейнерный `tsc && vite build` внутри `Dockerfile.frontend` провисел на компиляции TypeScript более 12 минут (нехватка ресурсов VM/GC и медленный npm registry из контейнера), а `npm run build` на хосте проходит менее чем за минуту. Итоговый runtime-слой в обоих случаях одинаковый (`node:26-alpine` + `serve@14` + команда `serve -s /app/dist ...`).

Пошагово (Git Bash из корня `D:\Projects\EMR-Assistant`):
```bash
# 1. Собрать SPA на хосте (Node v26 уже установлен; используем npm, не сломанный pnpm-шим)
cd /d/Projects/EMR-Assistant/health-assistant/frontend
npm ci --no-audit --no-fund    # только если node_modules ещё нет или менялся lock-файл
npm run build

# 2. Подготовить маленький изолированный build context (~15 МБ)
cd /d/Projects/EMR-Assistant
mkdir -p _translation/fe-image-context
rm -rf _translation/fe-image-context/dist
cp -r health-assistant/frontend/dist _translation/fe-image-context/dist
cat > _translation/fe-image-context/Dockerfile <<'EOF'
FROM node:26-alpine@sha256:0b8e30cad39525bc7475b098af04fae90f37a981945a51bc129288087ec9129f AS runtime
WORKDIR /app
RUN npm install -g serve@14 \
    && addgroup -S ha && adduser -S ha -G ha
COPY --chown=ha:ha dist /app/dist
USER ha
EXPOSE 3000
CMD ["serve", "-s", "/app/dist", "-l", "3000", "--no-clipboard"]
EOF

# 3. Собрать тот же тег образа (проверенно — ~30 секунд)
cd _translation/fe-image-context
docker build -t health-assistant-frontend:ru-local .
```
Проверка идентичности Dockerfile проекта: в оригинальном `docker/Dockerfile.frontend` базовый образ — тот же digest `node:26-alpine@sha256:0b8e...`, команда `RUN npm install -g serve@14 && addgroup...` совпадает, `USER ha`, `EXPOSE 3000` и `CMD ["serve", "-s", "/app/dist", "-l", "3000", "--no-clipboard"]` идентичны. Статика `dist/serve.json` (CSP и заголовки безопасности) копируется из `public/` в `dist/` автоматически во время `vite build`.

### 5.3. Проверка конфигурации, запуск, ожидание готовности

Из корня `health-assistant` в Git Bash:
```bash
cd /d/Projects/EMR-Assistant/health-assistant

# 1. Проверить рендер портов и образов (ничего не запускает)
docker compose --env-file .env -f docker/docker-compose.standalone.yml config

# 2. Поднять стек (существующие тома НЕ удаляются, данные сохраняются)
docker compose --env-file .env -f docker/docker-compose.standalone.yml up -d

# 3. Посмотреть статус сервисов
docker compose --env-file .env -f docker/docker-compose.standalone.yml ps

# 4. Смотреть логи, пока сервисы прогреваются (Ctrl+C просто выходит из просмотра логов, стек продолжает работать)
docker compose --env-file .env -f docker/docker-compose.standalone.yml logs -f migrate backend nginx
```

Проверка готовности (Git Bash):
```bash
curl -sS http://localhost:8090/health
curl -sS http://localhost:8090/ready
```
Ожидаемый ответ:
- `/health` → `{"status":"healthy","database":"connected","redis":"connected",...}` с кодом HTTP 200;
- `/ready` → `{"status":"ready","checks":{"boot":{"ok":true},"db":{"ok":true,"revision":"0028_seed_operator_import"},...},"soft":{"redis":"connected","workers":"online",...}}` с кодом 200.

Команда готовности по `curl -I` (`HEAD`) **не работает** (`405 Method Not Allowed` — health-маршрут принимает только `GET`); используйте обычный `curl -sS -o /dev/null -w "%{http_code}\n" http://localhost:8090/health`.

### 5.4. Остановка, перезапуск, обновление кода и второй стек

```bash
# Остановить сервисы БЕЗ удаления контейнеров и томов
docker compose --env-file .env -f docker/docker-compose.standalone.yml stop

# Снова запустить остановленные сервисы
docker compose --env-file .env -f docker/docker-compose.standalone.yml start

# Перезапустить только backend (например после правки конфигурации в .env)
docker compose --env-file .env -f docker/docker-compose.standalone.yml up -d backend

# Полное снятие стека БЕЗ удаления томов (данные в volume остаются целыми!)
docker compose --env-file .env -f docker/docker-compose.standalone.yml down

# ЗАПРЕЩЕНО без полной резервной копии: down -v — стирает тома postgres_data, redis_data, uploads!
```

Что происходит при `up -d` после пересборки кода:
1. Пересоберите нужные образы и перезапустите тег `ru-local` в `HA_*_IMAGE` или перезапишите тот же тег `:ru-local`.
2. Команда `up -d` сама пересоздаст изменившиеся контейнеры. При пересоздании `backend`/`frontend` одноразовый `migrate` при необходимости запускается заново (миграции Alembic идемпотентны — схема уже на head, повторное применение просто проверяет её).

**Автоматический перезапуск после перезагрузки Windows:** у сервисов в `standalone` стоит `restart: unless-stopped`. После перезапуска Docker Desktop демон сам поднимет контейнеры с прежними томами и параметрами, записанными в их конфигурации. Но если вы потом поменяли `.env` (например порт или образ) — одного перезапуска Docker мало, выполните один раз `up -d` с `--env-file .env`.

---

## 6. Сценарий Б — совместный запуск со сторонними приложениями и существующими БД

На этом хосте одновременно работают `doctrag-db` (`pgvector/pgvector:pg18` на `127.0.0.1:5432`), `doctrag-hermes` (`8080`, `8643`), `doctrag-logproxy` (`8642`) и `firebird15` (`3050`). Наш проверенный запуск доказал: **HA и эти контейнеры работают параллельно без взаимного влияния.** Чтобы так было всегда, соблюдайте пять правил изоляции:

### 6.1. Изоляция сетевых портов (пошаговый алгоритм)

1. **Держите в `.env` только нестандартные внешние порты на loopback:**
   - `POSTGRES_PORT=5433` (или любой свободный, например `15432`, — НЕ `5432`);
   - `REDIS_PORT=16380` (или другой свободный — стандартный `6379` легко окажется занят чужим Redis позже);
   - `HTTP_PORT=8090` (или `18090` — проверьте, не занят ли 8090 другим приложением);
   - `HTTP_BIND=127.0.0.1` (если доступ нужен только с этого компьютера и внешний прокси хоста при этом настроен корректно).
2. **Проверяйте `bind()` сокета и список опубликованных портов всех контейнеров прямо перед `up -d`.** Ошибка `Bind for 127.0.0.1:16379 failed: port is already allocated` возникает в момент создания контейнера, а не при `config`. В нашей практике такой конфликт возник с временным Redis, который мы сами поднимали 20 минутами ранее. Если `up -d` оборвался на `port is already allocated`:
   - узнайте, кто занял порт: `Get-NetTCPConnection -State Listen -LocalPort <PORT>` и `docker ps --format '{{.Names}} {{.Ports}}'`;
   - **не останавливайте чужой контейнер** — просто поменяйте соответствующую `*_PORT` в `.env` на свободную и повторите `up -d`.
3. **Никогда не меняйте стандартные порты внутренних контейнеров.** `5432` внутри контейнера Postgres и `6379` внутри Redis менять не нужно — внутри изолированной bridge-сети HA их порты никому не мешают.
4. **Разделяйте имена проектов и томов.** В `standalone` проект всегда `health-assistant` (жёстко). Если на той же машине нужен второй стек Health Assistant параллельно с первым, поднимайте его через `docker-compose.prod.yml` с `STACK_NAME=health-assistant-second` (в `.env` этого второго проекта — лучше хранить отдельный `.env.prod2` и передавать `--env-file .env.prod2`), своими `POSTGRES_PORT`, `REDIS_PORT`, `BACKEND_PORT`, `FRONTEND_PORT` и собственными папками. Тогда сеть, тома и контейнеры получат префикс `health-assistant-second`.

### 6.2. Что НЕЛЬЗЯ делать с чужими контейнерами БД

- **Не подключайте HA к `doctrag-db` (`127.0.0.1:5432`)**, даже если создадите там отдельную базу:
  - это `pgvector/pgvector:pg18` — PostgreSQL **18**, тогда как все образы и тесты HA закреплены под PostgreSQL **16** + TimescaleDB;
  - на этом хосте нет прав администратора суперпользователя чужой БД по умолчанию в наших `.env`, а `provision_db.py` создаёт расширения и меняет default privileges — это вторжение в чужую БД;
  - при ошибке в имени БД миграции и тесты могут изменить чужие таблицы.
- **Не останавливайте контейнеры `doctrag-*` и `firebird15`** ради «освобождения портов».
- **Держите тестовые контейнеры/порты тестов отдельно от `.env` приложения.** Для наших backend-тестов мы создавали отдельные временные контейнеры `ha-review-test-pg` (порт `15433`, `--tmpfs` без диска) и `ha-review-test-redis` (порт `16379`), и удалили их после проверки — ваши данные HA не хранились на них.

### 6.3. Общий внешний reverse proxy (nginx, Caddy, IIS на хосте)

Если на хосте уже стоит веб-сервер и вы хотите пускать пользователей через него на домен вроде `https://emr.example.local`, а не по `http://localhost:8090`:

1. Пусть встроенный nginx HA слушает только loopback: `HTTP_BIND=127.0.0.1`, `HTTP_PORT=8090`.
2. В `.env` задайте **точный публичный адрес, который вводят в браузере**, без завершающего `/`:
   ```dotenv
   APP_URL=https://emr.example.local
   ```
   (Схема `https` важна: от неё вычисляются флаги `Secure` у cookies, issuer OAuth и редиректы. В `config.py` есть механизм вывода `HA_TLS` из схемы `APP_URL` и поддержка TLS-заголовков `X-Forwarded-Proto`.)
3. Поскольку между браузером и HA `backend` окажутся два прокси (ваш внешний прокси + встроенный `health-assistant-nginx`), выставьте **`HA_TRUSTED_PROXY_COUNT=2`** (если цепочка только из одного внешнего прокси напрямую к `backend` — поставьте `1` или `0` по схеме). Неправильный `HA_TRUSTED_PROXY_COUNT` приводит к обходу rate-limit при подмене `X-Forwarded-For`.
4. Пример блока для внешнего **nginx** (проксируйте на встроенный nginx `127.0.0.1:8090`, сохраняя заголовки — встроенный `docker/nginx.conf` специально умеет принимать внешние `X-Forwarded-*`):
   ```nginx
   server {
       listen 443 ssl;
       server_name emr.example.local;
       # ssl_certificate / ssl_certificate_key — ваши сертификаты
       client_max_body_size 100m;
       location / {
           proxy_pass http://127.0.0.1:8090;
           proxy_set_header Host $host;
           proxy_set_header X-Forwarded-Host $host;
           proxy_set_header X-Forwarded-Proto $scheme;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "upgrade";
           proxy_read_timeout 300s;
       }
   }
   ```
5. После смены `APP_URL` выполните `docker compose --env-file .env -f docker/docker-compose.standalone.yml up -d` (пересоздаст backend с новой переменной) и очистите старые сессии, если браузер хранил cookies со старым доменом.

### 6.4. Совместный доступ к Ollama / локальным LLM на том же хосте

На вашем хосте Ollama отвечает и на `http://127.0.0.1:11434`, и на `http://192.168.1.30:11434`, а в `.env` сейчас `OPENAI_API_BASE=http://192.168.1.30:11434/v1`. При переносе настроек из «нативного» запуска в Docker учитывайте:

- **`localhost` или `127.0.0.1` внутри контейнера — это сам контейнер, а не ваш компьютер.** Если указать `OPENAI_API_BASE=http://127.0.0.1:11434/v1` в контейнерном `.env`, контейнер будет стучаться сам в себя на порт 11434 и получит Connection refused.
- Для обращения из контейнера к сервису, слушающему на хосте, используйте специальное имя **`host.docker.internal`**: `OPENAI_API_BASE=http://host.docker.internal:11434/v1`. Мы проверили из контейнера с помощью `pg_isready -h host.docker.internal`, что шлюз `host.docker.internal` на Docker Desktop достигает и loopback-портов хоста (`127.0.0.1:15433`, `127.0.0.1:5432`). Однако если Ollama строго привязана только к `127.0.0.1`, а не принимает соединения на docker-шлюз, настройте `OLLAMA_HOST=0.0.0.0:11434` (с учётом файрвола Windows) или оставьте рабочий адрес LAN `192.168.1.30`.
- Адрес `192.168.1.30` — внешний сетевой адрес, в `.env` можно продолжать использовать его, если сеть и Ollama настроены на приём из LAN/контейнеров (мы проверили HTTP `200` на `/api/tags`).

---

## 7. Сценарий В — подключение к существующему PostgreSQL (внешняя БД)

Иногда PostgreSQL уже работает на хосте или на отдельном сервере и заводить ещё один контейнер БД не хочется. Этот сценарий **полностью проверен нами вживую** на отдельном PostgreSQL по адресу `host.docker.internal:15433`: миграции, провижининг ролей и проверка прав DML-only прошли с `exit 0`.

### 7.1. Требования к PostgreSQL и его версии

- Рекомендуемая версия — **PostgreSQL 16** (все штатные образы стека — `timescale/timescaledb:...-pg16`, бинарный формат `pg_dump`/совместимость проверены на нём). Не подключайте к PG18 (`doctrag-db`).
- TimescaleDB — **опциональное** расширение по коду миграций: в `0001_baseline.py` и `0002_telemetry.py` hypertables и continuous aggregates создаются только при наличии расширения в сервере (`_has_timescaledb()` проверяет `pg_available_extensions`), иначе применяется пропуск DDL без ошибки. Примечание: в старой английской строке `docs/INSTALL.md` встречается фраза «plain Postgres will crash» — по коду ревизий она устарела, обычный PostgreSQL без TimescaleDB поднимает миграции, но телеметрийные таблицы остаются обычными.
- Обязательные расширения (hard deps, проверены в `provision_db.py` и `0001_baseline.py`): **`pgcrypto`** и **`pg_trgm`**.
- Минимальные права владельца `neuronection_health_owner`: владелец БД (и схемы `public`) или достаточные права `CREATE` в схеме и создания расширений (в PostgreSQL 13+ `pgcrypto` и `pg_trgm` входят в число «trusted» расширений, доступных владельцу БД без полного `SUPERUSER`, но в `provision_db.py` также проверяется возможность `CREATE EXTENSION IF NOT EXISTS timescaledb` при наличии расширения на сервере — на сервере с установленным, но «нетrusted» TimescaleDB владельцу БД может понадобиться суперпользователь один раз при создании расширения).

### 7.2. Почему одного `.env` мало для внешней БД в Docker

В базовых файлах `standalone.yml` и `prod.yml` строки подключения зашиты в YAML так:
```yaml
POSTGRES_HOST: postgres
HA_DATABASE_URL: postgresql+asyncpg://neuronection_health_app:${HA_DB_PASSWORD}@postgres:5432/${POSTGRES_DB:-neuronection_health}
HA_MIGRATIONS_DATABASE_URL: postgresql+asyncpg://neuronection_health_owner:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB:-neuronection_health}
```
Поэтому задать в `.env` одну лишь новую `POSTGRES_PORT` или `POSTGRES_HOST` — недостаточно: шаблон строки DSN в compose всё равно ссылается на имя сервиса `postgres` и порт `5432`. Для этого мы и подготовили проверенный override-файл **`docker/docker-compose.external-db.example.yml`**. Он:
- переопределяет `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER` и оба URL (`HA_DATABASE_URL` для роли приложения и `HA_MIGRATIONS_DATABASE_URL` для роли владельца) на адрес внешнего PostgreSQL из новых переменных `EXTERNAL_POSTGRES_*`;
- удаляет `postgres` из зависимостей `depends_on` у `migrate`, `backend`, `worker` и `backup` (использует YAML-тег `!override`, а не `!reset`: `!reset` в спецификации Compose обнуляет словарь зависимостей в пустой, стирая также нужные связи с `redis` и `migrate` — эта тонкость проверена при тестировании нашего шаблона);
- убирает сервис `postgres` из обычного запуска, присваивая ему профиль `bundled-postgres`, и очищает его публикацию портов (`ports: !reset []`). Проверено `config --format json`: в списке включённых сервисов по умолчанию остаются `backend`, `beat`, `frontend`, `migrate`, `nginx`, `redis`, `worker`, а встроенного `postgres` среди них **нет**;
- перенастраивает даже опциональный `backup`-sidecar на `EXTERNAL_POSTGRES_HOST`/`PGPORT`, чтобы `pg_dump` при профиле `backup` шёл не на несуществующий локальный контейнер.

### 7.3. Создание отдельной БД и двух ролей на существующем PostgreSQL

Подключитесь клиентом `psql` (или DBeaver/pgAdmin) под **суперпользователем вашего внешнего сервера PostgreSQL** и выполните SQL. Пароли в примере замените на сильные случайные URL-safe строки, совпадающие с `POSTGRES_PASSWORD` и `HA_DB_PASSWORD` в `.env`:

```sql
-- Выполняется на КАЖДОМ новом сервере PostgreSQL (не на чужой рабочей БД!)
CREATE ROLE neuronection_health_owner WITH LOGIN NOSUPERUSER NOCREATEROLE NOCREATEDB
  PASSWORD 'ЗАМЕНИТЕ_НА_OWNER_ПАРОЛЬ';
CREATE ROLE neuronection_health_app WITH LOGIN NOSUPERUSER NOCREATEROLE NOCREATEDB
  PASSWORD 'ЗАМЕНИТЕ_НА_APP_ПАРОЛЬ';

CREATE DATABASE neuronection_health
  OWNER neuronection_health_owner
  ENCODING 'UTF8';
```
> Если вы выполняете SQL повторно и роль уже существует — пропустите `CREATE ROLE` и не выполняйте `ALTER ROLE` с новым паролем на томе, чей пароль вам неизвестен. Для новой выделенной БД пароли ролей вы задаёте сами.

Дальнейшее создание расширений `pgcrypto`, `pg_trgm`, грантов прав и таблиц делает сам сервис `migrate` (`provision_db.py pre` + `alembic upgrade head` + `setup_checkpoints.py` + `provision_db.py post`) — ручные `GRANT` на таблицы заранее не нужны, потому что `provision_db` выставляет `DEFAULT PRIVILEGES` для будущих таблиц владельца. Главное — чтобы `neuronection_health_owner` действительно был `OWNER` этой новой БД (а схема `public` имела `OWNER` владельца или права `CREATE`).

### 7.4. Настройка `.env` и запуск стека с внешней БД

В `.env` (или в дополнительном `.env.external` — тогда передавайте `--env-file .env.external` в каждую команду) добавьте:

```dotenv
# Внешний PostgreSQL — внутри Docker-сети адрес host.docker.internal указывает на хост Windows
EXTERNAL_POSTGRES_HOST=host.docker.internal
# Порт, на котором внешний PostgreSQL слушает подключения ОТ КОНТЕЙНЕРОВ (для сервера в LAN — IP/порт сервера)
EXTERNAL_POSTGRES_PORT=15432
EXTERNAL_POSTGRES_DB=neuronection_health

# Оба пароля обязаны быть разными и совпадать с паролями ролей, созданных в SQL выше
POSTGRES_PASSWORD=ЗАМЕНИТЕ_НА_OWNER_ПАРОЛЬ
HA_DB_PASSWORD=ЗАМЕНИТЕ_НА_APP_ПАРОЛЬ

# Встроенный postgres в обычном up не участвует, но его переменные в base compose всё ещё интерполируются —
# оставьте в .env POSTGRES_PORT и REDIS_PORT свободными на всякий случай (например 15433 и 16381)
POSTGRES_PORT=15433
REDIS_PORT=16381

APP_URL=http://localhost:8090
HTTP_PORT=8090
HTTP_BIND=127.0.0.1
HA_BACKEND_IMAGE=health-assistant-backend:ru-local
HA_FRONTEND_IMAGE=health-assistant-frontend:ru-local
```
Переменные `EXTERNAL_POSTGRES_HOST/PORT/DB` используются **только для подстановки в текст override-файла** Compose — внутри контейнеры получают стандартные `POSTGRES_*` и `HA_DATABASE_URL`, поэтому предупреждений о неизвестных env-переменных в `Settings` от них не будет.

Проверка и запуск (из корня `health-assistant`):
```bash
# 1. Проверка: убедиться, что включённые сервисы НЕ содержат postgres и DSN ссылаются на внешний хост
docker compose --env-file .env \
  -f docker/docker-compose.standalone.yml \
  -f docker/docker-compose.external-db.example.yml \
  config | grep -E 'postgres:|HA_DATABASE_URL:|HA_MIGRATIONS_DATABASE_URL:'

# 2. Проверить связность с внешним хостом из контейнерной среды (подставьте логин — пароль не нужен для pg_isready)
docker run --rm postgres:16-alpine pg_isready -h host.docker.internal -p 15432 -t 5

# 3. Сначала прогнать миграции явно и убедиться, что они прошли успешно (exit code 0)
docker compose --env-file .env \
  -f docker/docker-compose.standalone.yml \
  -f docker/docker-compose.external-db.example.yml \
  run --rm --no-deps migrate

# 4. Поднять остальной стек
docker compose --env-file .env \
  -f docker/docker-compose.standalone.yml \
  -f docker/docker-compose.external-db.example.yml \
  up -d
```
Примечание про `docker-compose.override.yml` (проверено фактическим `config`): при явном указании базового файла с нестандартным именем `-f docker/docker-compose.standalone.yml` обычный вызов `docker compose` **НЕ подхватывает `docker/docker-compose.override.yml` автоматически** — автоподхват работает для стандартных имён базового файла (`compose.yaml`/`docker-compose.yml`) либо когда специальные скрипты проекта сами добавляют `-f .../docker-compose.override.yml` (так делают `install.sh` и `backup.sh`, строки 97–98). Поэтому при ручных командах `docker compose` **всегда передавайте override явным вторым `-f`** и не забывайте этот же `-f` в командах `up`, `ps`, `stop`, `down`. Экспериментальный `.example.yml` лучше не переименовывать в `override.yml`, а передавать его явно — так проще видеть, какие файлы применены.

### 7.5. Предупреждения по безопасности внешней БД

- Сервис `migrate` запускает **необратимые DDL-миграции схемы**. Запускайте его только на специально выделенной для Health Assistant базе (или делайте предварительный `pg_dump` этой БД). Существующие записи при штатных миграциях сохраняются, но обновление версии приложения — это всегда процедура «бэкап → проверка на копии → миграция».
- Не включайте `HA_DEMO_MODE=true` на постоянной базе: демо-режим (`config.py` и `boot.py`) предназначен только для отдельной одноразовой БД с именем `*_demo` и периодически сидит/сбрасывает синтетические данные.
- Если на сервере PostgreSQL внешний `pg_hba.conf` не разрешает подключения от подсети Docker Desktop (ошибка `FATAL: no pg_hba.conf entry for host ...`), добавьте для подсети контейнеров правило `host neuronection_health neuronection_health_owner,app 172.16.0.0/12 scram-sha-256` (своя подсеть Docker — смотрите `docker network inspect health-assistant_health-assistant-network`).

---

## 8. Сценарий Г — режим разработки на Windows без `run-dev.sh` (нативный backend + frontend)

Когда правишь Python-код, `ru.json` или компоненты TSX и хочешь мгновенную перезагрузку в браузере, удобно запускать только БД и Redis в Docker, а `uvicorn`, Celery и Vite — на хосте Windows.

### 8.1. Почему штатные скрипты и `.env.test` на Windows сразу не работают

Это проверенные нами факты по коду и прогону:

1. `scripts/run-dev.sh` и `scripts/lib/dev-common.sh` ищут интерпретатор по пути `.venv/bin/python` и запускают процессы через POSIX `honcho start` из `Procfile.dev`. На Windows venv лежит в `.venv/Scripts/python.exe`, а `honcho` не установлен и использует POSIX-процессы/pkill. `bash scripts/run-dev.sh` в Git Bash на Windows штатно упадёт или не найдёт venv.
2. На `PATH` стоит `python` версии **3.11.9** (и `backend/pyproject.toml` требует `>=3.12`). Всегда вызывайте `.venv/Scripts/python.exe` (проверено: это Python `3.12.0` с установленными зависимостями).
3. `pnpm` в текущей Git Bash — это nvm-shim, выдающий `No active Node.js version is configured. Run nvm install...`, хотя сам `node` и `npm` в системе работают (`v26.13.0`). Все локальные команды фронтенда запускайте через **`npm`** (`npm run dev`, `npm run build`, `npm run lint`, `npx vitest run`).
4. **Psycopg async и цикл событий `ProactorEventLoop` на Windows несовместимы:**
   - для `pytest` в проекте уже лежит локальный плагин `backend/_win_loop.py` (он скрыт в `.git/info/exclude`, не потеряйте его) — запускайте pytest с флагом `-p _win_loop`;
   - для `uvicorn` недостаточно просто `asyncio.set_event_loop_policy(WindowsSelectorEventLoopPolicy())`! В проверке `uvicorn 0.54.0` метод `Server.run()` вызывает `asyncio.run(self.serve(), loop_factory=self.config.get_loop_factory())`, а встроенная фабрика `uvicorn.loops.asyncio.asyncio_loop_factory` на `win32` явно возвращает `asyncio.ProactorEventLoop` (кроме режима `use_subprocess=True`). При старте сервер падает на инициализации `CheckpointStore` с ошибкой:
     `psycopg.InterfaceError: Psycopg cannot use the 'ProactorEventLoop' to run in async mode`.
   - **Рабочее решение (проверено вживую, дало `/health` 200 и `/ready` 200):** вызывать `asyncio.run(server.serve(), loop_factory=...)` с фабрикой `SelectorEventLoop` напрямую — она перекрывает фабрику uvicorn. Готовая команда дана в п. 8.4.
5. **Нативный `Settings` собирает `REDIS_URL` без пароля:** в `config.py` `assemble_redis_connection` строит `redis://{REDIS_HOST}:{REDIS_PORT}` без пароля. Если ваш Redis запущен с `requirepass` (как в штатных стеках HA) — задавайте полный `REDIS_URL=redis://:ПАРОЛЬ@127.0.0.1:ПОРТ/0` явно.
6. **Для нативного backend задавайте `HA_DATABASE_URL` под ролью приложения `neuronection_health_app`, а не владельца:** в корневом `.env` стоит `POSTGRES_USER=neuronection_health_owner` и нет `HA_DATABASE_URL`. Если не задать `HA_DATABASE_URL` явно, нативный `uvicorn` и `celery` подключатся к БД под ролью-владельцем (с правами DDL), нарушая модель ADR-0064 и меняя поведение RLS-политик. А для `alembic upgrade head` наоборот нужен `HA_MIGRATIONS_DATABASE_URL` (или временная среда с `POSTGRES_USER`/`POSTGRES_PASSWORD` владельца).

### 8.2. Шаг 1 — поднять инфраструктуру (PostgreSQL + Redis) на нестандартных портах

Используйте отдельный `docker-compose.dev-db.yml` или готовый внешний PostgreSQL — главное, чтобы `POSTGRES_PORT` был не `5432`.

Вариант через штатный файл `dev-db.yml` (порты берутся из `--env-file .env` — у нас уже `POSTGRES_PORT=5433` и `REDIS_PORT=16380`, они свободны для dev-БД, если не запущен `standalone` стек с тем же портом!). **Внимание:** наш рабочий `standalone`-стек сейчас уже занял `5433` и `16380` и имеет собственную БД. Если вы поднимете `dev-db` с теми же `POSTGRES_PORT` и томом, получите конфликт портов. Поэтому для параллельного dev-окружения создайте отдельный маленький файл окружения `dev-native.env` или передайте порты прямо в командной строке.

Самый чистый способ поднять временную/локальную dev-инфраструктуру на отдельных портах без затрагивания рабочего стека `health-assistant` (в примере порты `15440` для PostgreSQL и `16390` для Redis — перед запуском проверьте их свободность!):

```bash
cd /d/Projects/EMR-Assistant/health-assistant

# Прочитать пароль из существующего .env и сгенерировать временные dev-пароли через переменные среды
PG_DEV_PASS=$(.venv/Scripts/python.exe -c "import secrets; print(secrets.token_urlsafe(24))")
APP_DEV_PASS=$(.venv/Scripts/python.exe -c "import secrets; print(secrets.token_urlsafe(24))")
REDIS_DEV_PASS=$(.venv/Scripts/python.exe -c "import secrets; print(secrets.token_urlsafe(24))")

MSYS_NO_PATHCONV=1 docker run -d --name ha-dev-native-pg \
  -p 127.0.0.1:15440:5432 \
  -e POSTGRES_DB=neuronection_health_dev \
  -e POSTGRES_USER=neuronection_health_owner \
  -e POSTGRES_PASSWORD="$PG_DEV_PASS" \
  -e POSTGRES_APP_USER=neuronection_health_app \
  -e POSTGRES_APP_PASSWORD="$APP_DEV_PASS" \
  -e POSTGRES_TEST_DB=neuronection_health_test \
  -v "D:/Projects/EMR-Assistant/health-assistant/docker/init-db.sql:/docker-entrypoint-initdb.d/01-init.sql:ro" \
  -v "D:/Projects/EMR-Assistant/health-assistant/docker/init-roles.sh:/docker-entrypoint-initdb.d/02-init-roles.sh:ro" \
  timescale/timescaledb:2.32.0-pg16

docker run -d --name ha-dev-native-redis -p 127.0.0.1:16390:6379 \
  redis:7-alpine redis-server --requirepass "$REDIS_DEV_PASS"
```
Важно про MSYS: при передаче `-v "D:/..."` в Git Bash всегда ставьте `MSYS_NO_PATHCONV=1`, иначе Git Bash превращает двоеточие в букве диска `D:` в мусорный путь и `docker run` падает с ошибкой `invalid mount path: 'C' mount path must be absolute` (мы столкнулись с этим на первой попытке).

Дождитесь готовности БД (~8–12 с, пока `docker logs ha-dev-native-pg` не покажет `database system is ready to accept connections` после второй строки «ready to accept connections» — первая идёт на этапе init-скриптов, затем сервер перезапускается). Сохраните три пароля выше в переменные вашего текущего терминала (в Git Bash они уже лежат в переменных `$PG_DEV_PASS`, `$APP_DEV_PASS`, `$REDIS_DEV_PASS` в этом же окне).

### 8.3. Шаг 2 — миграции от роли владельца

В том же окне Git Bash из `health-assistant/backend`:
```bash
cd /d/Projects/EMR-Assistant/health-assistant/backend

# Указываем .env явно и перекрываем DSN переменными окружения (имеют приоритет над .env-файлом)
export HA_ENV_FILE="D:/Projects/EMR-Assistant/health-assistant/.env"
export HA_DATABASE_URL="postgresql+asyncpg://neuronection_health_app:${APP_DEV_PASS}@127.0.0.1:15440/neuronection_health_dev"
export HA_MIGRATIONS_DATABASE_URL="postgresql+asyncpg://neuronection_health_owner:${PG_DEV_PASS}@127.0.0.1:15440/neuronection_health_dev"
export REDIS_URL="redis://:${REDIS_DEV_PASS}@127.0.0.1:16390/0"

# Применяем схему под DSN владельца (alembic читает HA_MIGRATIONS_DATABASE_URL / POSTGRES_*):
POSTGRES_USER=neuronection_health_owner POSTGRES_PASSWORD="$PG_DEV_PASS" \
  ../.venv/Scripts/python.exe -B -m alembic upgrade head

# Проверяем, что checkpoint-таблицы LangGraph созданы под владельцем
../.venv/Scripts/python.exe -B scripts/setup_checkpoints.py
```
Примечание: `alembic/env.py` использует DSN владельца из `HA_MIGRATIONS_DATABASE_URL` (см. `db_conninfo.py` — `HA_MIGRATIONS_DATABASE_URL` имеет приоритет, а при `HA_DB_SPLIT=1` отсутствие этого URL запрещено), поэтому одного `HA_MIGRATIONS_DATABASE_URL` достаточно.

### 8.4. Шаг 3 — запуск `uvicorn` на Windows с правильным event loop (проверено: `/health` 200, `/ready` 200)

Команда ниже проверена вживую на этой системе (версия uvicorn `0.54.0`, psycopg `3`): сервер поднялся, подключился к БД и Redis, прошёл проверку миграций и отдал `200` на `/health` и `/ready`.

В **PowerShell** (удобнее для отдельного терминала backend — в каждом новом терминале задайте свои переменные заново, здесь вставьте свои пароли):

```powershell
$env:HA_ENV_FILE = "D:\Projects\EMR-Assistant\health-assistant\.env"
$env:HA_APP_ENV = "development"   # для dev допускаются мягкие проверки старта; в корневом .env стоит production, поэтому перекрываем явно
$env:HA_DATABASE_URL = "postgresql+asyncpg://neuronection_health_app:APP_DEV_ПАРОЛЬ@127.0.0.1:15440/neuronection_health_dev"
$env:HA_MIGRATIONS_DATABASE_URL = "postgresql+asyncpg://neuronection_health_owner:PG_DEV_ПАРОЛЬ@127.0.0.1:15440/neuronection_health_dev"
$env:REDIS_URL = "redis://:REDIS_DEV_ПАРОЛЬ@127.0.0.1:16390/0"

Set-Location "D:\Projects\EMR-Assistant\health-assistant\backend"

& "..\.venv\Scripts\python.exe" -B -c @'
import asyncio, selectors, uvicorn
cfg = uvicorn.Config(
    "app.main:app",
    host="127.0.0.1",
    port=18000,
    log_level="info",
)
server = uvicorn.Server(cfg)
asyncio.run(
    server.serve(),
    loop_factory=lambda: asyncio.SelectorEventLoop(selectors.SelectSelector()),
)
'@
```
Упрощённая однострочная версия (Git Bash и `python -c` с одной строкой тоже работают — проверено):
```bash
../.venv/Scripts/python.exe -B -c "import asyncio, selectors, uvicorn; cfg=uvicorn.Config('app.main:app', host='127.0.0.1', port=18000, log_level='info'); srv=uvicorn.Server(cfg); asyncio.run(srv.serve(), loop_factory=lambda: asyncio.SelectorEventLoop(selectors.SelectSelector()))"
```
Для `--reload` с `uvicorn` важно: autoreload uvicorn запускает основной сервер в **дочернем процессе**, и там нужно чтобы цикл событий снова был `SelectorEventLoop`. Самый простой надёжный способ получить `reload` без сюрпризов на Windows — использовать обычный запуск с перезапуском вручную или написать маленький файл `backend/_win_dev.py` с функцией-фабрикой цикла и передать её в `uvicorn.Config(..., loop=...)`? Не сработает с аргументом `use_subprocess` встроенного пути, поэтому если нужен autoreload — надёжный вариант: держать файл-лаунчер с `loop="none"` и `asyncio.run(..., loop_factory=...)` внутри watchfiles-обёртки или просто перезапускать одну команду выше после правки Python. Не передавайте вместо `loop_factory` произвольный `loop="..."` без проверки — встроенная строка `loop="asyncio"` на Windows снова выберет `ProactorEventLoop`.

Про проверку через браузер/curl при запуске напрямую на `127.0.0.1:18000`:
- В корневом `.env` `APP_URL=http://localhost:8090`. Если вы откроете `http://127.0.0.1:18000/health`, backend вернёт **400 Bad Request от `TrustedHostMiddleware`** (проверено вживую: на `/health` приходило 400, пока не запросили `http://localhost:18001/health`). Причина — валидатор принимает Host, совпадающий с `APP_URL` (`localhost`).
- Для нативного backend на порту `18000` добавьте для этого процесса `APP_URL="http://localhost:18000"` и `FRONTEND_URL="http://localhost:13000"` (или пробрасывайте фронтенд через Vite proxy с `Host` localhost и `changeOrigin: true`). В dev (`HA_APP_ENV=development`) срабатывают мягкие дефолтные origins `FRONTEND_URL`/`APP_URL`.

### 8.5. Шаг 4 — запуск Celery worker на Windows (`--pool=solo`, проверено)

На Windows стандартный пул процессов Celery (`prefork`) работает через библиотеку `billiard` и часто требует дополнительных настроек или падает с ошибками сигналов/процессов. Запуск с пулом `solo` (однопоточное выполнение задач в процессе worker'а) проверен вживую: контейнер/процесс написал `celery@... ready.` за ~8 секунд на временных PostgreSQL и Redis.

В том же окружении переменных (`HA_ENV_FILE`, `HA_DATABASE_URL`, `REDIS_URL` — из п. 8.4), из каталога `backend`:
```powershell
# Celery читает settings.REDIS_URL (celery_app.py передаёт broker=settings.REDIS_URL)
& "D:\Projects\EMR-Assistant\health-assistant\.venv\Scripts\python.exe" -B -m celery `
  -A app.workers.celery_app worker --pool=solo --loglevel=info
```
Если задачи висят по несколько минут в цепочке (например пакетный импорт) — ограничение `--pool=solo` в том, что worker не выполнит две задачи параллельно. Для параллельной обработки на Windows можно проверить пул потоков `--pool=threads --concurrency=4` (потоки в процессе, без fork на Windows).

Остановка `uvicorn` и Celery в окне терминала — `Ctrl+C` (`Celery` при `pool=solo` завершается по `Ctrl+C` штатно или принудительно; на Windows `taskkill` по PID дочернего python не нужен, пока вы не использовали вложенные субпроцессы внутри одного Python-скрипта).

### 8.6. Шаг 5 — запуск Vite dev-сервера с прокси на нестандартный порт backend

В `frontend/vite.config.ts` dev-сервер проксирует `/api` и `/ws` на адрес из **`process.env.VITE_BACKEND_URL`** (это переменная **среды процесса Node**, а не `VITE_*` из JSON/`.env` фронтенда!). Значение по умолчанию — `http://localhost:8000`.

Поэтому для запущенного на порту `18000` нативного backend в новом окне терминала:

В **PowerShell**:
```powershell
Set-Location "D:\Projects\EMR-Assistant\health-assistant\frontend"
# ВАЖНО: VITE_API_URL не задаём (оставляем пустым) — тогда фронтенд использует same-origin '/api/v1',
# и запросы идут через прокси Vite на VITE_BACKEND_URL без CORS-ошибок.
Remove-Item Env:VITE_API_URL -ErrorAction SilentlyContinue
$env:VITE_BACKEND_URL = "http://localhost:18000"
npm run dev -- --host 127.0.0.1 --port 13000
```
Откройте браузер на `http://localhost:13000/` (или `http://127.0.0.1:13000/` — для dev-проверки смотрите `APP_URL`). Если вместо прокси вы решите задать `VITE_API_URL=http://localhost:18000/api/v1` напрямую (как предлагает шаблон `frontend/.env.example`), браузер пойдёт кросс-доменно на порт backend — тогда в backend обязательно должен входить origin `http://localhost:13000` в `FRONTEND_URL`/CORS, а cookies/CSRF должны быть согласованы. Прокси-режим через `VITE_BACKEND_URL` проще и надёжнее.

Для production-сборки фронтенда в Docker параметр `VITE_API_URL` в образе **не запекается**: `Dockerfile.frontend` собирает статику с дефолтным `API_BASE_URL = import.meta.env.VITE_API_URL || '/api/v1'`, то есть с относительным `/api/v1` — поэтому образ универсально работает за nginx-шлюзом на любом домене и порту без пересборки под домен.

---

## 9. Тесты и проверки качества (Windows)

### 9.1. Почему по умолчанию упадает `pytest` (и почему это защищает ваши данные)

Файл `backend/.env.test` содержит фиксированные `POSTGRES_PORT=5434`, `POSTGRES_DB=neuronection_health_test`, `REDIS_URL=redis://localhost:6380`. На этом хосте ни на `5434`, ни на `6380` никто не слушает — прямой запуск `pytest` даёт десятки ошибок подключения (`psycopg` connection failed) **до** выполнения самих тестов.

Порядок чтения настроек в `pydantic-settings` у приложения такой: **переменные среды ОС (реальный environment процесса) → значения из `.env` файла (`HA_ENV_FILE` / `.env.test`) → дефолты кода**. Мы это проверили: при задании `POSTGRES_PORT` в окружении терминала `settings.POSTGRES_PORT` и `HA_DATABASE_URL` приняли внешний порт, игнорируя порт из `.env.test`.

> **Самое важное предупреждение безопасности во всём документе:**
> `backend/tests/conftest.py` при старте сессии выполняет `alembic upgrade head` и **выполняет `TRUNCATE TABLE ... RESTART IDENTITY CASCADE` по всем таблицам `public`**. Защитная проверка стоит на строке `if not settings.POSTGRES_DB.endswith("_test"): return` — она проверяет только имя БД (`_test` на конце)!
> - Никогда не направляйте тесты на порт `5432` (`doctrag-db`) или на `POSTGRES_DB`, оканчивающееся на `_test`, если там лежат нужные вам данные (если в чужой БД создадите базу с `_test` — там окажутся миграции HA и она будет очищена!).
> - Для тестов поднимайте **отдельный одноразовый контейнер PostgreSQL** со своим томом или `--tmpfs`, как мы сделали ниже, на порту вне `5432`/`5433`.

### 9.2. Проверенный способ запуска целевых backend-тестов в изоляции (125/125 passed)

Скрипт ниже поднимает **полностью временную** БД в памяти (`--tmpfs`) на порту `15433` и временный Redis на `16379` (проверьте заранее, что эти порты свободны — после завершения скрипт сам удаляет оба контейнера!). Запуск из корня `health-assistant` в Git Bash:

```bash
cd /d/Projects/EMR-Assistant/health-assistant

# 0. Проверка занятости портов
netstat -ano -p tcp | grep -E ':15433 |:16379 ' && echo "Порт занят — выберите другие и поменяйте в блоке ниже!" && exit 1

# 1. Временные секреты
export PG_TEST_PASS=$(.venv/Scripts/python.exe -c "import secrets; print(secrets.token_urlsafe(24))")
export APP_TEST_PASS=$(.venv/Scripts/python.exe -c "import secrets; print(secrets.token_urlsafe(24))")

# 2. Временная инфраструктура (label помогает найти свои тестовые контейнеры)
MSYS_NO_PATHCONV=1 docker run -d --name ha-ci-test-pg --label ha.temp-test=1 \
  --tmpfs /var/lib/postgresql/data \
  -e POSTGRES_DB=neuronection_health_test \
  -e POSTGRES_USER=neuronection_health_owner \
  -e POSTGRES_PASSWORD="$PG_TEST_PASS" \
  -e POSTGRES_APP_USER=neuronection_health_app \
  -e POSTGRES_APP_PASSWORD="$APP_TEST_PASS" \
  -e POSTGRES_TEST_DB=neuronection_health_test \
  -p 127.0.0.1:15433:5432 \
  -v "D:/Projects/EMR-Assistant/health-assistant/docker/init-db.sql:/docker-entrypoint-initdb.d/01-init.sql:ro" \
  -v "D:/Projects/EMR-Assistant/health-assistant/docker/init-roles.sh:/docker-entrypoint-initdb.d/02-init-roles.sh:ro" \
  timescale/timescaledb:2.32.0-pg16

docker run -d --name ha-ci-test-redis --label ha.temp-test=1 \
  -p 127.0.0.1:16379:6379 \
  redis:7-alpine redis-server --save "" --appendonly no

sleep 8

# 3. Запуск тестов с перекрытием параметров окружения
(
  cd backend
  POSTGRES_HOST=127.0.0.1 POSTGRES_PORT=15433 \
  POSTGRES_USER=neuronection_health_owner POSTGRES_PASSWORD="$PG_TEST_PASS" \
  POSTGRES_DB=neuronection_health_test \
  REDIS_URL=redis://127.0.0.1:16379/0 \
  PYTHONUTF8=1 \
  ../.venv/Scripts/python.exe -B -m pytest -p _win_loop \
    tests/test_frontend_i18n_keys.py \
    tests/test_coding_system_registry.py \
    tests/test_seed_pack_schema.py -q
)
TEST_RC=$?

# 4. Удаление временных контейнеров (даже если тесты упали)
docker rm -f ha-ci-test-pg ha-ci-test-redis
exit $TEST_RC
```
Фактический результат у нас: **125 passed in 2.93s** (35 ключевых i18n-проверок бэкенда включая `[ru]`, реестр кодовых систем, схема паков).

Не планируйте полный backend-прогон на Windows как «быстрый чек»: в прежнем baseline-логе `_translation/pytest-baseline4.log` полный прогон длился **3 часа 16 минут** (5710 passed, 78 failed, преимущественно инфраструктурные/RLS/хранилищные падения на специфичном окружении). Для локализации достаточно целевых тестов выше + полного Vitest фронтенда.

### 9.3. Команды проверки локализации и фронтенда (быстрые)

Из корня `health-assistant` (Python 3.12 из `.venv`; после нашей правки UTF-8 `PYTHONUTF8` больше не нужен, но не мешает):
```bash
# Полнота словарей и отсутствие мёртвых ключей
.venv/Scripts/python.exe -B scripts/translations/check_translations.py
.venv/Scripts/python.exe -B scripts/translations/inventory.py --check
```
Из `health-assistant/frontend`:
```powershell
# Все тесты i18n (реестр, ключи, плюралы, литералы, даты, политики)
npx vitest run src/tests/

# Полный прогон фронтенд-тестов (у нас: 162 файла, 1182 теста passed, exit 0)
npx vitest run

# Проверка типов и сборка (у нас: exit 0)
npm run build

# Линтер (у нас: 0 errors, 183 прежних warnings)
npm run lint
```
Замечание про `check_translations.py --self-test`: на Windows он выдаёт 3 падения в проверках `--init-env` с правами файла `0600` (POSIX-биты прав на NTFS не работают) — к словарям и вашим правкам это отношения не имеет. Проверяйте гейт через обычный запуск без `--self-test`.

Если нужно **машинно переводить** недостающие ключи менеджером (`--fix --apply`) через Ollama:
```bash
# Пример переменных (обязательно имена TRANSLATION_* — менеджер читает их, а не только OPENAI_*!)
export TRANSLATION_API_KEY=ollama
export TRANSLATION_BASE_URL=http://127.0.0.1:11434/v1
export TRANSLATION_MODEL=granite4.2:8b   # быстрая нек reasoning-модель лучше qwen3.8:latest
.venv/Scripts/python.exe -B scripts/translations/check_translations.py \
  --fix --apply --allow-localhost-http --batch-size 10 --concurrency 2
```
Важные детали:
- Менеджер читает **`TRANSLATION_API_KEY`, `TRANSLATION_BASE_URL`, `TRANSLATION_MODEL`** (строки 113–118 в `check_translations.py`), а не стандартные `OPENAI_API_BASE`/`OPENAI_MODEL` напрямую (в корневом `.env` этих `TRANSLATION_*` ключей может не быть — задайте их явно в среде терминала, секреты из `.env` не печатайте).
- Для `http://127.0.0.1` обязателен флаг `--allow-localhost-http` (валидатор `validate_base_url` пускает plain HTTP только к localhost и только с этим флагом).
- По умолчанию в `translations.toml` стоит `timeout = 60`. Наш прогон на `qwen3.8:latest` (27.3B reasoning) с `--batch-size 24` и `--concurrency 4` провалил все 4 ретрая батча по таймауту — используйте более лёгкую модель, `--batch-size 8–10` и низкий `--concurrency`, и **обязательно проверяйте exit code** (`EXIT=2` означает, что часть батчей не переведена даже после ретраев).

---

## 10. Учебник пользователя: работа в приложении

### 10.1. Первый запуск на новой пустой базе и вход

На новом экземпляре (пустая БД без единого пользователя):
1. Откройте в браузере адрес `APP_URL` — у нас это **`http://localhost:8090`** (или просто `http://localhost:8090`, если порт стандартный). Должно открыться окно **первичной установки (Setup Wizard)** — в коде это `POST /api/v1/auth/setup` и мастер начальной настройки инстанса.
2. Назначаются данные первого администратора и режим аутентификации.
   - **Переменные `HA_AUTH_MODE` и `HA_DEMO_MODE` действуют ТОЛЬКО при инициализации пустой БД** (init-only факты `config.py:107-110`). После инициализации источник истины — таблица `instance_settings` в БД. Если вы поменяете `HA_AUTH_MODE` в `.env` на уже работающем стеке, режим входа не переключится (backend выдаст лишь предупреждение в логах). Для смены режима на существующей БД используются административные механизмы/настройки в БД, а не `.env`.
   - Токены первичной настройки (`SETUP_TOKEN_MODE`, `SETUP_BOOTSTRAP_TOKEN`) защищают удалённую первичную настройку от захвата чужим человеком. Не публикуйте значения из `.env`. При обращении с самого компьютера (`localhost`) мастер локальной первичной настройки обычно пропускает токен (в логах backend выводится подсказка «Localhost / dev access does not need the token» — при обращении по сети токен нужен, найти его можно в логах `backend` или `.env`).
3. После создания администратора **вход администратора `SYSTEM_ADMIN` требует второй фактор (MFA/TOTP)** — проверено вживую. Экран входа пишет: «Настройка двухфакторной аутентификации. Ваша организация требует MFA...».
   - Отсканируйте QR-код приложением (Google Authenticator, Aegis и др.) или введите показанный base32-секрет вручную;
   - **сохраните показанные одноразовые коды восстановления** — они отображаются один раз и служат для входа при потере телефона;
   - введите 6-значный код и нажмите «Подтвердить и войти».

### 10.2. Как выбрать русский язык и почему после входа интерфейс может снова стать английским

Мы проверили это поведение **и в коде, и в живом браузере** — знание этого механизма избавит от главного разочарования новичка:

- **На экране входа** русский язык может включиться автоматически, если браузер русский (детектор i18next `localStorage → navigator` работает до загрузки настроек пользователя). Но **сразу после входа в аккаунт**, если вы ещё не сохраняли язык в профиле (`source === 'default'`), приложение переключает интерфейс на **`en`** — так задан продуктовый дефолт `localization.language` в backend (`settings_definitions.py`). Даже если на экране входа подсвечен английский, а форма русская — после входа ориентир один: сохранённая настройка профиля.
- **Способ 1 (самый быстрый) — переключатель в меню аккаунта в шапке:**
  1. Нажмите кнопку аккаунта в правом верхнем углу шапки (на ней ваш email; в `Header.tsx` компонент меню получает `language` и `onLanguageChange`).
  2. Найдите пункт/селектор выбора языка в открывшемся меню и выберите **«Русский»** (`🇷🇺 Русский`).
  3. Выбор немедленно меняет язык интерфейса, ставит маркер явного выбора в браузере (`ha.language.explicit` и `i18nextLng`) и сохраняется на сервере как пользовательская настройка `localization.language = 'ru'` (`settingsSlice.ts` вызывает `updateUserSetting`). При следующих входах интерфейс останется русским.
- **Способ 2 — через раздел настроек:**
  1. Откройте **«Настройки»** (`Settings`).
  2. Перейдите в категорию **«Локализация»** (описание в интерфейсе: «Язык и единицы измерения.»).
  3. Поле **«Язык»** → выберите «Русский». Здесь же настраивается система единиц измерения (`localization.unit_system`).
- **Способ 3 — на экране входа** через селектор языка вверху формы (`Login.tsx`/`AuthShell` принимает список языков). Это предпросмотр для экрана входа и MFA: сохранение языка для аккаунта всё равно происходит через настройку профиля после входа.
- **Как «вернуть как было / сбросить к настройкам организации»:** сброс пользовательского переопределения в настройках (`resetLanguage` в коде) снимает user override. Если более высоких уровней (тенант/система) тоже нет, язык снова станет английским по умолчанию.
- **Проверка на сервере (для администратора или отладки):**
  - `GET /api/v1/settings/effective` показывает `settings["localization.language"]` и `sources["localization.language"]` (`default`, `user`, `tenant`, `instance`...). При источнике `default` значение `en`.
  - Мы проверили реальным вызовом: `PUT /api/v1/settings/user` с `{"key":"localization.language","value":"ru"}` возвращает `200`, после чего `effective` отдаёт `"ru"` и `"user"`. Неверный код (`"xx-invalid"`) отклоняется с `400`: список допустимых — `['en', 'el', 'es', 'de', 'fr', 'zh-Hans', 'ru']`.
- **Если после обновления интерфейс всё ещё показывает старые формулировки:** в проекте включён service worker PWA (`autoUpdate`) с кэшированием ассетов. Нажмите `Ctrl+F5`, закройте другие открытые вкладки приложения или очистите данные сайта (Application → Storage → Clear site data в DevTools) и войдите заново.

### 10.3. Экскурсия по основным разделам (реальные русские подписи из словаря и `mainNav.ts`)

Слева расположена основная боковая панель навигации («Основная навигация», кнопки «Свернуть боковую панель» / «Развернуть боковую панель»). Подписи ниже взяты напрямую из `frontend/src/locales/ru.json` и маршрутов `frontend/src/config/mainNav.ts`:

| Раздел меню (русский текст в UI) | Адрес (URL-путь) | Что там делает пользователь |
|---|---|---|
| **Дашборд** | `/dashboard` | Сводная панель здоровья выбранного пациента: карточки биомаркеров, календарь, сводки. Если пациент не выбран — видны подсказки «Пациент не выбран», кнопки «Создать нового пациента», «Управление пациентами», «Запустить мастер настройки» |
| **Карта пациента** (группа с подменю) | группа `/patient-*` | Группа работы с выбранным пациентом: «Обзор» (`/patient-info`), «Осмотры» (`/examinations`), «Проводник документов» (`/documents`), «Биомаркеры» (`/biomarkers`), «Корреляционный анализ» (`/analytics/correlative`), «Препараты» (`/medications`), «Вакцинация» (`/vaccinations`), «Аллергии» (`/allergies`), «Клинические события» (`/events`), «Клинический календарь» (`/calendar`) |
| **Уведомления** | `/notifications` | Центр уведомлений и правила уведомлений (также ссылка в меню аккаунта). Push-уведомления могут попросить разрешение браузера — это разрешение необязательно, без него работают уведомления в самом приложении |
| **Каталоги** | `/catalogs` | Просмотр справочного графа каталога (понятия, структуры, препараты/аллергии/биомаркеры в зависимости от роли и прав). **Внимание:** сами названия элементов базового пака сейчас английские — см. раздел 13 |
| **ИИ-ассистент чата** | `/ai-assistant` | Диалог с клиническим ИИ-агентом по данным пациента (работает при настроенной задаче chat в AI-конфигурации). Агент ссылается на источники в формате `[Ref: type=uuid]`, а для потенциально записывающих действий показывает **карточки подтверждения HITL (Human-in-the-Loop)** — решение вносится только после вашего явного подтверждения/корректировки на карточке |
| **Администрирование** (пункты зависят от роли) | `/admin/...` | Административные разделы — см. таблицу 11.1 |

В шапке также находятся:
- кнопка **«Выбрать пациента»** (`PatientSelect`) — многие разделы (осмотры, биомаркеры, препараты, аллергии, события) привязаны к текущему пациенту. Пока пациент не выбран, они показывают «Сначала выберите пациента» / «Пациент не выбран». Выберите существующего пациента или нажмите «Новый пациент»;
- кнопка **«Создать»** (в меню `Create New` — быстрое создание: «Новый осмотр», «Новый препарат», «Новая вакцинация», «Новое клиническое событие», «Новая аллергия», «Новый пациент», «Новый врач», «Новая больница / клиника»);
- глобальный поиск («Поиск по всем записям…», минимум 2 символа), колокольчик уведомлений (счётчик непрочитанных), переключатель темы («Тёмная тема»), меню аккаунта (профиль «Мой профиль», «Выйти»).

### 10.4. Типовые сценарии работы пользователя по шагам

#### Сценарий 1. Завести карту пациента и заполнить профиль

1. В меню **Карта пациента → ...** или через «Создать» → **«Новый пациент»** (`/patients` — для администраторов/сотрудников; обычный пользователь может работать со своей карточкой пациента).
2. Заполните обязательные поля (ФИО, дата рождения). Поле **«№ медкарты»** (в наших ключах `mrn` — внутренний номер медицинской карты) используется для идентификации записи (`urn:healthassistant:mrn` в FHIR).
3. В профиле есть шаги **мастера настройки пациента**: шаги со статусом «необязательно» (ключ `setup.optional`) можно пропустить, обязательные шаги показываются с прогрессом `Выполнено {{percent}}%` — все эти подписи мы перевели/исправили в этой ревизии.
4. Обращайте внимание на блоки мастера с подписью «необязательно» и пояснением автопроверки («Этот шаг проверяется автоматически» для derived-шагов — например, шаг «Установите клинический каталог» определяет факт наличия каталога в БД сам).
5. **Поле расы/этнической принадлежности (US Core):** если мастер или карточка предлагает заполнить «расу и этническую принадлежность» с пояснением «демографические данные US Core» — это американский стандарт OMB/CDC (см. отчёт по НСИ). Для российской клиники пропускайте его, пока не будет введён отдельный российский справочник; **не подставляйте туда национальность** — это другой признак.

#### Сценарий 2. Добавить осмотр и загрузить результаты анализов (PDF/скан)

1. Выберите пациента в шапке → раздел **«Осмотры»** → **«Новый осмотр»**.
2. Укажите дату (формат календаря подчиняется выбранной локали — в `ru` месяцы и дни выводятся по-русски через `date-fns` и паттерны `d MMMM yyyy` / `LLLL yyyy`), категорию, врача («Врачи» — справочник врачей клиники), заметки («Добавьте краткие заметки об этом осмотре...»).
3. Приложите файл результата (PDF или фото/скан). Запустится обработка документа — статусы задач отображаются в индикаторе активной задачи и технических логах («Просмотреть технические логи»).
4. Извлечённые показатели ищутся по стандартизированному **английскому названию + коду LOINC** (по замыслу пайплайна `langchain_structured.py`, чтобы сопоставляться с каталогом). Извлечённые диагнозы попадают в блок «Выявленные диагнозы».
5. **Проверяйте результат ИИ-извлечения вручную:** единицы измерения (`mg/dL` vs `mmol/L`) и референсные интервалы в российских бланках могут отличаться от дефолтных каталожных. Биомаркеры сопоставляйте по коду LOINC и символу единицы.

#### Сценарий 3. Просмотр биомаркеров, динамики и плюралов

- Раздел **«Биомаркеры»** показывает карточки показателей, динамику («Динамика биомаркеров») и статусы («Вне диапазона»). Паттерны дат и недели локализованы (`weekdayShort`/`weekdayLong` с `date-fns` `ru` — например короткие дни недели в российском формате).
- Подписи количества элементов (события, записи, фильтры, файлы, результаты импорта) используют четыре русские плюральные формы: для `1` — «приложение/запись» (`_one`), для `2–4` — «приложения/записи» (`_few`), для `5–20` и `0` — «приложений/записей» (`_many`), для дробных — форма `_other`. Мы проверили, что все 12 групп в словаре имеют все 4 формы и `{{count}}` сохраняется во всех вариантах.

#### Сценарий 4. Работа с AI-чатом и карточками подтверждения (HITL)

1. Откройте **«ИИ-ассистент чата»**. Пишите вопрос по-русски (например, «Как изменилась глюкоза за последние полгода?»). Системный промпт сам на английском и не содержит жёсткого указания языка ответа — в большинстве моделей ответ следует языку вашего сообщения, но при английском ответе повторите просьбу отвечать на русском (см. ограничения п. 13).
2. Ответы содержат ссылки-цитаты `[Ref: ...]` на конкретные записи пациента — нажимайте на цитату, чтобы сверить первоисточник. Не принимайте медицинские решения по ИИ без проверки источника и лечащего врача.
3. Когда агент предлагает изменить данные или вызвать инструмент, выдаётся **карточка HITL**: вы можете отредактировать предложенные значения в таблице и явно подтвердить или отклонить действие. Без вашего подтверждения такое изменение не применяется.
4. Если выбранная в настройках модель не поддерживает инструменты вызова (function calling/tools) — чат покажет локализованную ошибку конфигурации модели (ключ `ai_chat.errors.model_config`). Назначайте для чата модель с поддержкой инструментов.

#### Сценарий 5. Экспорт и импорт данных, безопасность своего аккаунта

- Раздел **«Экспорт и импорт (резервная копия)»** (`export_import.title`): позволяет выгрузить переносимый **FHIR R4B Bundle (`.json`)** для обмена с другими медицинскими системами или **полный бэкап `.zip` в стиле BagIt** (FHIR + телеметрия + документы + конфигурации интеграций) для переноса между инстансами HA.
- Импорт показывает сводку «восстановлено записей» с русскими формами множественного числа (мы проверили и оставили согласованные формы `toast_import_complete`/`toast_import_partial`).
- В **«Настройках» → безопасность / профиль** управляются: смена пароля, TOTP (приложение-аутентификатор), **«Ключи доступа» (passkeys)** — эти разделы мы отредактировали: теперь все кнопки и статусы написаны русским языком («Ключи доступа», «Добавить ключ доступа», «Ключ доступа зарегистрирован.», «Удаление ключа доступа»). Passkey можно зарегистрировать через Windows Hello / Touch ID / аппаратный ключ браузера.

---

## 11. Руководство администратора: справочники, пользователи, ИИ, обслуживание

### 11.1. Карта административных разделов (`mainNav.ts`)

Разделы появляются в меню **«Администрирование»** в зависимости от роли и разрешений (`permissions`):

| Подпись в меню | URL-путь | Минимальные роли (код) | Назначение |
|---|---|---|---|
| **Управление тенантами** | `/admin/system/tenants` | `SYSTEM_ADMIN` (`tenant:read`) | Организации-тенанты, политика MFA по организации, просмотр чужого тенанта с явным переключением («Выход из вида тенанта» / «Переключено на …») |
| **Пользователи и люди** | `/admin/system/users` (и `/admin/tenant/users`) | `SYSTEM_ADMIN` / `ADMIN` | Создание/приглашение пользователей, роли (`Владелец системы`, `Администратор`, `Менеджер`, `Стандартный пользователь`), сброс MFA пользователем |
| **Системные настройки** | `/admin/system/settings` | `SYSTEM_ADMIN` (`settings:read`) | Общие настройки инстанса; переопределение уровней `instance`/`tenant` |
| **Источники данных** | `/admin/system/seed-sources` (и `/admin/tenant/seed-sources`) | `SYSTEM_ADMIN` (`seed_source:read`), для тенанта также `ADMIN` | Управление паками справочников (`seed_sources.nav` = «Источники данных»): просмотр источников, установка/обновление каталога, приоритеты, отзыв версий |
| **Настройки тенанта** | `/admin/tenant/settings` | `SYSTEM_ADMIN`, `ADMIN`, `MANAGER` | Настройки конкретной организации |
| **Политика безопасности** | `/admin/tenant/security` | `SYSTEM_ADMIN`, `ADMIN`, `MANAGER` | Требование MFA для ролей, CIDR/IP-ограничения, SSO-политики |
| **Доступ** | `/admin/tenant/access` | `SYSTEM_ADMIN`, `ADMIN`, `MANAGER` | Гранты доступа картам пациентов (главврачи, сотрудники, guardians, права запросов доступа) |
| **Журнал аудита** | `/admin/audit` | `SYSTEM_ADMIN`, `ADMIN` (`audit:read`) | Просмотр хеш-цепочки аудита действий с фильтрами |
| **Клиенты API** | `/admin/tenant/oauth-clients` | `SYSTEM_ADMIN`, `ADMIN`, `MANAGER` | OAuth-клиенты (подпись `Привязанный пациент:` мы перевели — раньше было `Bound patient:`), секрет клиента показывается только один раз |
| **Пациенты / Врачи / Больницы и клиники** | `/patients`, `/doctors`, `/organizations` | роли с правом `patient:read` и др. | Справочники пациентов, врачей и учреждений |
| **ИИ-конфигурация** | `/settings/ai-config` (в настройках ИИ) | администратор | Провайдеры, модели, назначение моделей на задачи (чат, извлечение, OCR, заголовки) |

### 11.2. Пользователи, роли и рабочая команда создания администратора

**Основной штатный путь на новой системе — Setup Wizard в браузере** (создаёт первого пользователя с корректным системным контекстом).

**Внимание — выявленный нами дефект `create_system_admin.py` в контейнере:**
Запуск простой команды:
`docker exec health-assistant-backend python scripts/create_system_admin.py --email ... --password ...`
на стеке с включённой RLS падает с ошибкой `new row violates row-level security policy for table "users"`. Скрипт ходит под ролью приложения `neuronection_health_app` и не открывает системный контекст `tenant_context.system_scope`, а таблица `users` защищена RLS.

**Проверенная рабочая команда** (мы выполнили её с `exit 0` на живом контейнере — использует ту же функцию скрипта, но внутри официального системного контекста `tenant_context.system_scope`, который использует сам бэкенд):

В Git Bash (замените email; пароль сгенерируйте и сохраните):
```bash
NEW_ADMIN_EMAIL="new-admin@example.local"
NEW_ADMIN_PASS=$(.venv/Scripts/python.exe -c "import secrets,string; a=string.ascii_letters+string.digits; print('Ha'+''.join(secrets.choice(a) for _ in range(18))+'9a')")
echo "Email: $NEW_ADMIN_EMAIL  Pass: $NEW_ADMIN_PASS"   # сохраните у себя, не вставляйте в публичный чат

docker exec health-assistant-backend python -c "
import asyncio
from app.core import tenant_context
from scripts.create_system_admin import create_system_admin
with tenant_context.system_scope('cli:create-system-admin'):
    ok = asyncio.run(create_system_admin('$NEW_ADMIN_EMAIL', '$NEW_ADMIN_PASS', 'System Management'))
raise SystemExit(0 if ok else 1)
"
```
Правила скрипта (проверены в коде):
- Пароль обязателен и должен быть **не короче 10 символов** (проверка в `main()`).
- Если пользователь с таким `email` уже существует и уже `SYSTEM_ADMIN` — скрипт не перезаписывает его пароль, а сообщает, что администратор уже существует (поэтому не используйте его для «сброса забытого пароля» существующему админу!).
- Если пользователь существует с другой ролью — повышает его до `SYSTEM_ADMIN`. Если не существует — создаёт в существующем первом тенанте (`select(TenantModel).limit(1)`) или создаёт тенант, если база пустая.

Для сброса пароля существующего пользователя используйте механизм сброса пароля по email/административный сброс в разделе «Пользователи и люди» или штатные сервисы auth (не правьте хеш пароля SQL вручную, чтобы не рассинхронизировать политики и аудит).

### 11.3. Почему справочники пустые после первого запуска и как установить клинический пак

По архитектуре HA **при старте образ не применяет основной каталог автоматически**:
- `boot.seed_system_vocabularies()` при старте backend заполняет только **системные** словари конфигурации (политики хранения, типы предложений, словарь AI-задач) — это видно в логах нашего запуска (`Seeded ai_task_defs: ...`, `proposal_kinds`). Комментарий в `boot.py` прямо говорит: «The default catalog is an admin-installed source (`default`); boot never applies it».
- Пак `health-core-catalog` v1.0.2 физически **запечён в backend-образ** по пути `/app/seed_bundle` (`ENV HA_SEED_BUNDLE_DIR=/app/seed_bundle` в `Dockerfile`, этап `seedbundle` проверил sha256 по `seed_bundle.lock.json`) — сеть при установке пака не нужна, но его нужно **установить** через администратора.

Как установить (проверенный по коду и документации путь):
1. Войдите под `SYSTEM_ADMIN`.
2. В боковом меню откройте **Администрирование → Источники данных** (`/admin/system/seed-sources`, подпись меню — «Источники данных»).
3. На вкладке/разделе стандартных источников найдите стандартный/официальный источник (`default`) с базовым каталогом и нажмите **«Установить»** (перед установкой UI вызывает предпросмотр плана `plan` и просит явного подтверждения — в проекте тест `CatalogPickerStep.test.tsx` прямо проверяет «previews the plan first and requires an explicit confirm to install»).
4. Дождитесь статуса применения (`running` → `succeeded`/завершено) и проверьте раздел **«Каталоги»** и список категорий/биомаркеров.
5. Если у видите баннер «Доступно обновление каталога по умолчанию» / «Проверить обновления» — не применяйте обновление на боевой базе без бэкапа: проверка новой версии сверяет подписи/дайджесты паков.
6. Ожидайте, что **содержимое установленного пака — на английском** (57 диагнозов `ICD-10-CM`, 10 биомаркеров `LOINC`, 7 препаратов, 18 аллергенов, 7 вакцин `CVX`, категории). Русский интерфейс кнопок и меню при этом сохранится. Как добавить русские синонимы и русские названия через оверлей-пак — раздел 13 и отчёт по НСИ (раздел 6.1).

### 11.4. Настройка ИИ, моделей и OCR (критично для русских документов)

Откройте **Настройки → ИИ-конфигурация** (`/settings/ai-config`). В платформе модели назначаются на конкретные **задачи** (`TaskType`: chat/чат, extraction/извлечение биомаркеров, OCR, title/заголовки и др.), а не берутся просто из одной переменной `OPENAI_MODEL` для всего сразу.

Проверенные нами особенности (`service.py:659-725`, `ocr/__init__.py`, `tesseract.py`):

1. **Чат и извлечение:** укажите OpenAI-совместимого провайдера (`base_url` вашей Ollama, например `http://host.docker.internal:11434/v1` из контейнера или `http://192.168.1.30:11434/v1` и ключ `ollama`, имя модели из вашей Ollama) и назначьте его задачам чата и извлечения. Для чата с инструментами нужна модель с поддержкой function calling/tools.
2. **OCR — назначайте задачу OCR явно в БД, не полагайтесь на env-фолбэк:**
   - В нашем `.env` стоит `OCR_PROVIDER=openai`, `OPENAI_API_BASE=http://192.168.1.30:11434/v1`, `OPENAI_MODEL=lingsante:q4km`.
   - Если в БД задача OCR не назначена, `AIProviderService.get_ocr_processor` падает обратно на `settings.OCR_PROVIDER` и вызывает фабрику **без `api_base` и `model`** (`service.py:714-725`). Внутри фабрики для `openai` подставляются `https://api.openai.com/v1` и `gpt-4-vision-preview`! То есть без назначения в БД локальная Ollama для OCR вообще не будет вызываться — пойдут запросы на внешний OpenAI (с вашим локальным ключом и отказом авторизации). Это серьёзный эксплуатационный нюанс.
   - Модель `lingsante:q4km` — текстовая: для vision-OCR нужна **мультимодальная (vision) модель** (назначьте для задачи OCR отдельную vision-модель, не текстовую `lingsante`).
   - **Tesseract:** язык жёстко равен `"eng"` (не передаётся ни из БД, ни из env) и в backend-образе установлены только пакеты `tesseract-ocr`, `tesseract-ocr-eng`, `tesseract-ocr-osd` (мы видели их список в нашем реальном логе `apt-get install`). Поэтому **русские сканы Tesseract в текущем образе не распознаёт** — только латиница/английский. Чтобы включить русский Tesseract, нужна доработка (включена в методический план раздела 13): установка пакета `tesseract-ocr-rus` в `Dockerfile` и передача `language="rus+eng"` из конфигурации задачи/окружения в `get_ocr_processor`.
3. **Проверка связи с моделью:** перед массовой загрузкой документов отправьте одно тестовое сообщение в ИИ-чат и проверьте логи `worker` и `backend` на предмет реального URL запроса (не `api.openai.com`, если вы настраивали локальную модель). Логи: `docker compose --env-file .env -f docker/docker-compose.standalone.yml logs --tail=200 worker backend`.

### 11.5. Уведомления, push и боковые эффекты браузерных запросов

- При первом входе или открытии центра уведомлений браузер может выбросить системное окно «Сайт просит разрешение отправлять уведомления». Это разрешение нужно только для **push-доставки**, когда вкладка закрыта. Если оно мешает (или в тестовом стенде push не нужен) — ответьте «Блокировать»/закройте его; внутренние уведомления и колокольчик в интерфейсе продолжают работать.
- Push-требования: HTTPS (или localhost), разрешение браузера, регистрация service worker и ключи VAPID (`VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_ADMIN_EMAIL` — у вас уже есть в `.env`).
- Flower (мониторинг задач Celery) выключен по умолчанию и не обязателен для работы: `nginx` настроен так, что при выключенном flower путь `/flower/` просто отдаёт `502`, но весь остальной сайт работает. Чтобы включить Flower локально с доступом по basic-auth:
  ```bash
  docker compose --env-file .env -f docker/docker-compose.standalone.yml --profile flower up -d flower
  ```
  Откройте `http://localhost:8090/flower/` и введите `FLOWER_USER` / `FLOWER_PASSWORD` из `.env`. Flower отображает аргументы задач, где могут быть медицинские данные — не выставляйте его наружу.

### 11.6. Резервное копирование, восстановление и хранение ключей

В приложении есть три уровня копий — выбирайте осознанно:

1. **Встроенный экспорт из UI** («Экспорт и импорт»): FHIR Bundle или полный архив `.zip` (FHIR + телеметрия + документы + конфигурации). Удобно для переноса и выборочного сохранения. При переносе между разными установками секреты интеграций внутри архива зашифрованы ключом `HA_DATA_KEY` исходной установки — при восстановлении на другом сервере с другим `HA_DATA_KEY` зашифрованные секреты не расшифруются (в самом UI есть подсказка про Fernet).
2. **Хостовый скрипт `scripts/backup.sh` (полный бэкап с шифрованием архива и журналом `backup_runs`):**
   - Скрипт работает через `docker compose exec -T postgres pg_dump ...` — он вызывает `pg_dump` **внутри контейнера**, поэтому на хосте не нужен `psql.exe` (помним, что на вашем Windows `psql.exe` в `PATH` отсутствует — это не помешает скрипту!).
   - Скрипт поддерживает переменные `HA_COMPOSE_FILE` и `HA_COMPOSE_PROJECT` (`TOOLING_ENV_NAMES` в `config.py`) — если у вас нестандартный путь к env или override, проверьте как скрипт передаёт `--env-file` (прочитайте шапку скрипта перед использованием: в строках 92–98 `COMPOSE_FILE="${HA_COMPOSE_FILE:-...}"`, авто-добавление `docker/docker-compose.override.yml` проверяется относительно `$ROOT/docker/`).
   - Скрипт **отказывается писать незашифрованный архив**, если не задан ни `BACKUP_ENCRYPTION_KEY` (шифрование `openssl aes-256-cbc pbkdf2`), ни `BACKUP_AGE_RECIPIENT` (`age`), кроме явного локального флага `BACKUP_ALLOW_UNENCRYPTED=1`. Не кладите медицинские данные в незашифрованные архивы.
   - Кроме дампа БД скрипт архивирует том `uploads` (если хранилище объектов локальное).
   - На Windows запускайте через Git Bash и заранее проверяйте на копии (`scripts/test-restore-scratch.sh` есть в репозитории). Штатная проверка бэкапа — раз в неделю автоматическая или ручная проба восстановления во **временную БД**, никогда в рабочую.
3. **Профиль `backup` в `standalone.yml` (`--profile backup`):** делает периодический `pg_dump -Fc` и `tar` папки `uploads` в `./backups` на том же диске. Это «удобная копия», а не защита от смерти диска/компьютера — храните копии и на внешнем носителе.

**Жёсткие правила восстановления и копий:**
- `scripts/restore.sh` **принципиально отказывается восстанавливать в текущую (живую) БД**: требует флаг `--target <новое_имя_БД>` (одноразовая цель) и `--yes` для неинтерактивного режима. Это сделано специально, чтобы случайно не затереть текущие данные. Восстанавливайте сначала в отдельную пустую БД, проверяйте, и только потом планируйте переключение.
- Сохраняйте отдельно от архивов (в менеджере паролей / защищённом хранилище): `POSTGRES_PASSWORD`, `HA_DB_PASSWORD`, `HA_SESSION_KEY`, `HA_REFRESH_KEY` и особенно **`HA_DATA_KEY`** (и `HA_DATA_KEY_PREVIOUS` при ротациях). Без `HA_DATA_KEY` секреты провайдеров и интеграций из бэкапа не восстановить.

### 11.7. Настройка healthcheck воркера на слабом/загруженном хосте (наш `unhealthy` кейс)

Мы столкнулись с тем, что контейнер `health-assistant-worker` отображался как `unhealthy`, хотя его healthcheck реально получал ответ `pong` и `1 node online.`, а `/ready` отдавал `200` с `soft.workers: "online"`. Причина в логе healthcheck (`docker inspect health-assistant-worker --format '{{json .State.Health}}'`): вывод `celery inspect ping` доходил до `OK/pong` примерно к 4–7-й секунде, а Docker убивал процесс ровно на `timeout: 10s`, пока Celery ещё закрывал соединения.

Мы **уже создали на вашем хосте** файл `docker/docker-compose.override.yml` с этой настройкой и применили его — после пересоздания контейнера проверка `docker inspect` перешла из `starting` в **`healthy`**:
```yaml
services:
  worker:
    healthcheck:
      test: ["CMD-SHELL", "celery -A app.workers.celery_app inspect ping -t 10 || exit 1"]
      interval: 60s
      timeout: 30s
      retries: 3
      start_period: 60s
```
Важная деталь (проверена на вашем Docker Compose v5.8.1): файл **`docker/docker-compose.override.yml` при явном `-f docker/docker-compose.standalone.yml` НЕ подхватывается сам** — без явного второго `-f` в отрендеренном `config` оставалось `timeout: 10s`. Поэтому используйте команду с обоими `-f`:

```bash
docker compose --env-file .env \
  -f docker/docker-compose.standalone.yml \
  -f docker/docker-compose.override.yml \
  up -d worker

# Для регулярных команд на этом хосте удобно передавать оба -f сразу:
docker compose --env-file .env -f docker/docker-compose.standalone.yml -f docker/docker-compose.override.yml ps
```
Если выполнить `up -d` только с первым `-f`, воркер пересоздастся со штатным `timeout: 10s` (сам сервис останется рабочим, вернётся только ложная метка `unhealthy`). Чтобы удалить эту настройку совсем — удалите файл `docker/docker-compose.override.yml` и выполните `up -d` с вашими обычными `-f`.

---

## 12. Типовые ошибки и их решения (проверенные случаи)

Ниже собраны как реальные ошибки, которые мы **сами получили и исправили** при этой работе, так и выведенные из кода.

| Симптом / текст ошибки | Причина (проверенная) | Решение |
|---|---|---|
| `docker compose` падает: `required variable HA_DB_PASSWORD / POSTGRES_PASSWORD ... is missing a value` при запуске из корня | Забыт `--env-file .env`. Compose искал `.env` в `docker/`, а не в корне | Добавить `--env-file .env` во все команды `docker compose` (`config`, `up`, `ps`, `logs`, `down`) |
| `failed to set up container networking ... Bind for 127.0.0.1:<PORT> failed: port is already allocated` | Порт уже занят другим процессом или контейнером (у нас `16379` занял ранее поднятый временный тестовый Redis, а на `5432` сидит `doctrag-db`) | Не останавливать чужой сервис. Найти виновника (`docker ps`, `Get-NetTCPConnection`), задать свободный `POSTGRES_PORT`/`REDIS_PORT`/`HTTP_PORT` в `.env`, проверить реальным `bind()` и повторить `up -d` |
| Поднялся стек на `ghcr.io/...:latest`, но весь интерфейс английский (или нет `ru` в списке языков) | В `standalone` без `HA_BACKEND_IMAGE`/`HA_FRONTEND_IMAGE` используются prebuilt-образы реестра без ветки `feat/ru-locale` | Собрать локальные образы, прописать `HA_BACKEND_IMAGE=health-assistant-backend:ru-local` и `HA_FRONTEND_IMAGE=health-assistant-frontend:ru-local` в `.env`, выполнить `up -d` |
| После входа вошли на экран логина — он был русским, а после входа дашборд стал английским | Штатное поведение `settingsSlice.ts`: источник настройки `default` принудительно ставит `en`, игнорируя `navigator.language` | Выбрать «Русский» в меню аккаунта (кнопка с email в шапке) или «Настройки → Локализация → Язык». Проверить `source` в `/settings/effective` — должен стать `user` |
| На экране входа форма по-русски, а селектор языка сверху показывает `🇬🇧 English` | Несинхронизированное начальное значение combobox `AuthShell` с `i18n.language` до выбора (мелкий UI-дефект, описан в аудите) | Просто выбрать в селекторе нужный язык явно или войти и переключить в меню аккаунта; на работу самого словаря не влияет |
| Ошибка `psycopg.InterfaceError: Psycopg cannot use the 'ProactorEventLoop'...` при запуске `uvicorn` на Windows | `uvicorn.Server.run()` в uvicorn 0.54 передаёт `loop_factory` для `ProactorEventLoop` на `win32`, игнорируя `set_event_loop_policy` | Запускать через `asyncio.run(server.serve(), loop_factory=lambda: asyncio.SelectorEventLoop(selectors.SelectSelector()))` (готовая команда в п. 8.4) |
| `GET http://127.0.0.1:18001/health` возвращает `400` при живом uvicorn на Windows | `TrustedHostMiddleware` не пускает хост `127.0.0.1`, потому что `APP_URL` задан с хостом `localhost` | Обращаться по `http://localhost:<порт>` (Host совпадает) или выставить для процесса `APP_URL` с правильным хостом/портом |
| Backend на хосте читает не тот `.env` / не видит значения из `.env` при `HA_APP_ENV=production` | `_resolve_env_file()` не ищет `.env` автоматически вне окружений `development`/`test`/`testing` | Установить переменную среды `HA_ENV_FILE` с полным путём к `.env` или экспортировать переменные в среду процесса |
| `REDIS_URL` не подключается к локальному Redis с паролем (ошибки `NOAUTH`/`AUTH`) при нативном запуске | `Settings.assemble_redis_connection` строит `redis://host:port` **без пароля** из `REDIS_PORT` | Задать полный `REDIS_URL=redis://:<пароль>@127.0.0.1:<порт>/0` явно |
| Изменили `POSTGRES_PORT` в `.env`, а backend продолжает ломиться на старый порт `5432` | В `.env` явно задана `HA_DATABASE_URL` с `@...:5432/...` — она перекрывает `POSTGRES_PORT` (а в Docker `HA_DATABASE_URL` в базовом compose вообще жёстко смотрит на `postgres:5432`) | Убрать/синхронизировать `HA_DATABASE_URL` (для нативного запуска) или использовать override для внешней БД (для Docker) |
| Менеджер переводов падает `UnicodeEncodeError: 'charmap' codec can't encode character '\u2705'` | Консоль Windows в кодировке `cp1251`, скрипт печатает `✅` (до нашей правки) | В этой рабочей копии уже исправлено (`reconfigure` UTF-8). На другой копии без правки ставьте `PYTHONUTF8=1` перед вызовом `python` |
| `npm run ...` / `pnpm` выдаёт `No active Node.js version is configured. Run nvm install...` | На `PATH` стоит shim от nvm без выбранной версии; при этом `node` и `npm` работают (`v26.13.0`) | Использовать `npm` и `npx` напрямую вместо `pnpm` |
| `python` — версия `3.11.9`, ошибки синтаксиса/пакетов backend при запуске | Проект требует Python `>=3.12`; системный Python старее | Использовать `D:\Projects\EMR-Assistant\health-assistant\.venv\Scripts\python.exe` |
| `docker run -v "D:\..."` падает с `invalid mount path: 'C' mount path must be absolute` | Git Bash преобразовал двоеточие/обратные слеши в volume-спецификации | Писать путь прямой косой чертой `D:/...` и ставить перед командой `MSYS_NO_PATHCONV=1` |
| Сборка `docker/Dockerfile` долго стоит на `chown -R` / `unpacking`, `docker images` тоже ждёт | Медленный I/O слоя на Windows Docker Desktop + сканирование антивирусом; запросы списка образов ждут лок хранилища | Это не зависание — CPU процесса Docker растёт. Ждать (полная сборка backend у нас заняла 14 мин). Не дёргать перезапуск Docker Desktop во время `unpacking` |
| Контейнерная сборка frontend в `Dockerfile.frontend` на `tsc && vite build` идёт >12 минут без вывода | GC/нехватка ресурсов VM при тяжёлой проверке TypeScript на сотнях модулей и ~970 пакетах | Собрать `npm run build` на хосте (около минуты) и упаковать `dist` в runtime-образ по проверенной схеме п. 5.2 (всего ~30 с) |
| `health-assistant-worker` в статусе `unhealthy`, хотя в логах healthcheck `pong` / `1 node online.` и `/ready` = 200 | Запуск `celery inspect ping` на VM длится чуть дольше `timeout: 10s` (создаётся новый Python/Celery клиент каждый раз) | Не перезапускать БД/Redis. Применить override из п. 11.7 с `timeout: 30s` для `worker` |
| `docker exec health-assistant-backend python scripts/create_system_admin.py ...` падает: `new row violates row-level security policy for table "users"` | Скрипт пишет в `users` под ролью `neuronection_health_app` без `tenant_context.system_scope` (RLS отклоняет INSERT) | Использовать Setup Wizard (на пустой БД) или проверенный вызов с `tenant_context.system_scope(...)` из п. 11.2 |
| `alembic upgrade head` или миграции падают `password authentication failed for user "neuronection_health_owner"` на существующем томе | Поменяли `POSTGRES_PASSWORD` в `.env` на томе, который уже был инициализирован со старым паролем | Вернуть исходный `POSTGRES_PASSWORD` в `.env` (тот, что при первой инициализации тома). Не удалять том с данными! |
| Менеджер переводов `--fix` или `--review` печатает `timed out`, ретраи 1/4..4/4 и завершается `EXIT=2` | Батч слишком большой/модель reasoning медленная для таймаута 60 с из `translations.toml` | Поставить быструю нек reasoning-модель, `--batch-size 8–10`, `--concurrency 1–2`, увеличить `[llm] timeout`, проверять итоговый exit code (`0`); частичные `--review` не считать полной вычиткой (в прошлых логах `ru` так недопроверили 19 и 60 ключей) |
| Локальные JSON локалей дали в `git diff` «изменены все 3800 строк» на Windows | Python `Path.write_text` записал файл с `\r\n` (CRLF), а репозиторий хранит LF | Записывать JSON через `open(path, 'w', encoding='utf-8', newline='\n')` — тогда diff показывает только изменённые ключи |
| Pytest не стартует: ошибки подключения к `localhost:5434` или `localhost:6380` | Жёсткие порты в `backend/.env.test` | Передать `POSTGRES_PORT`, `POSTGRES_PASSWORD`, `REDIS_URL` через переменные окружения терминала (приоритет выше dotenv-файла) на отдельную временную тестовую БД `*_test`, добавить `-p _win_loop` |
| Списки диагнозов/препаратов/биомаркеров по-русски, а пункты каталога английские; «глюкоза» в поиске не находит `Glucose` | Пак справочников одноязычный (EN), `aliases` на английском — это не словарь `ru.json` | Это ограничение содержимого каталога, а не UI-локали (раздел 6.1 аудита). Нужны RU-оверлей-пак или добавление русских синонимов (план в разделе 13 и отчёте НСИ) |
| В интерфейсе при ошибке всплывает английский текст (`Tenant not found`, `Only system admins...`) | UI показывает `detail` ошибки HTTP от FastAPI напрямую (сотни строк `detail="..."` на сервере на английском) | Известное ограничение бэкенда без серверной локализации ошибок; ручной поиск в коде по английской фразе находит эндпоинт-источник |

---

## 13. Методические рекомендации по приведению к РФ-локализации и НСИ

Краткая выжимка для планирования следующего этапа разработки (подробные таблицы и нормативные ссылки — в двух отчётах аудита):

### 13.1. Локализация содержимого (то, что за пределами `ru.json`)

Порядок действий от дешёвого и безопасного к более глубокому:

1. **Русские синонимы для поиска (`aliases`) и названия категорий через оверлей-пак источника, а не правку lock-пака.**
   - Не редактируйте JSON в `health-assistant-seeds/packs/...` вручную «под установку»: каждый файл проверяется `sha256` в `manifest.json` и `seed_bundle.lock.json`.
   - Создавайте **свой пак-источник** со своим `manifest.json`, своими sha256 и собственной лицензией/атрибуцией (исходный пак под `CC-BY-4.0`, производный пак обязан сохранять атрибуцию исходных кодов LOINC/SNOMED/CDC по `NOTICE`/`THIRD-PARTY-NOTICES` пака).
   - Для перекрытия конкретной записи базового пака в оверлей-файле должны совпадать **`seed_key` и тип айтемов**, а источник должен иметь **более высокий `priority`**, чем базовый (`0`). Проверенные в коде `planner.py` правила: побеждает максимальный `priority`; **равный `priority` при разном контенте = `CONFLICT`, блокирующий применение**; строки, вручную отредактированные пользователем (`user_modified`), оверлей автоматически не перезаписывает; фактический приоритет берётся из `source.priority` в реестре источников, если он задан. Тестируйте оверлей сначала на копии/тестовой БД и проверяйте, что поиск находит «глюкоза» → Glucose.
2. **Язык ответа AI-чата:** добавить в системные промпты `backend/app/ai/agents/prompts.py` явную инструкцию отвечать на языке последнего сообщения пользователя (по умолчанию — язык UI пользователя, для русской локали русский), сохраняя технический формат `[Ref: ...]`, имена инструментов и названия каталожных сущностей. Обновить тесты промптов и проверить, что это не ломает извлечение `aliases`/маппинг на EN-каталог.
3. **Русский OCR (Tesseract и/или vision):**
   - В `docker/Dockerfile` добавить `tesseract-ocr-rus` в список `apt-get install`.
   - Добавить настройку языка OCR (например `OCR_TESSERACT_LANG` или параметр в БД-конфигурации OCR) и передавать `language="rus+eng"` в `TesseractOCRProcessor` через `service.py:get_ocr_processor` (сейчас `language` не передаётся вовсе и всегда `eng`).
   - Починить env-фолбэк `service.py:714-725`: при `settings.OCR_PROVIDER == 'openai'` передавать в `get_ocr_processor` реальные `api_base=settings.OPENAI_API_BASE` и `model=settings.OPENAI_MODEL` (и проверять мультимодальность модели), либо явно требовать назначение задачи OCR в БД с понятной ошибкой вместо молчаливого обращения к `api.openai.com/gpt-4-vision-preview`.
   - Тест: реальный русский лабораторный PDF → текст → извлечение биомаркеров с совпадением по LOINC.
4. **Backend-ошибки на языке пользователя:** не переписывать 418 строк `detail=` на русский в коде (это сломает английский и остальные языки). Правильный путь — ввод `error_code`/i18n-ключей для машинных ошибок и перевод на фронтенде по ключу с fallback на `detail`, либо серверная локализация `detail` по `Accept-Language`/языку профиля.

### 13.2. Классификаторы по НСИ (краткая сводка — фактическая сверка в отчёте НСИ)

- Сейчас в приложении **ни одного OID ФР НСИ** (`1.2.643.5.1.13...`), а словари пака в основном иностранные:
  - 57 диагнозов — **ICD-10-CM (США)**. Мы выгрузили все 15 038 строк официальной российской МКБ-10 НСИ (`OID 1.2.643.5.1.13.13.11.1005`, версия `2.27`) и сравнили: **41 код актуален (`ACTUAL=1`)**, **1 код (`K58.9`) присутствует, но неактуален (`ACTUAL=0`)**, **15 кодов (26,3%) в российской МКБ-10 отсутствуют** (`I26.99`, `J45.909`, `E05.90`, `B19.1`, `B19.2` и др. — см. полный список и ближайшие рубрики-кандидаты в отчёте НСИ).
  - 7 вакцин — **CVX (США)**; раса/этничность — **OMB/CDC (США)** с экспортом в US Core FHIR-расширения; аллергии и препараты в сиде вообще **без кодов**.
- Правила безопасного перехода на НСИ:
  - **Не схлопывать коды правилом «убрать точку/последнюю цифру»:** например `B19.1`/`B19.2` (гепатиты B/C неуточнённые в US CM) не превращаются в одну рубрику российской МКБ-10 — в РФ выбирают острый/хронический гепатит конкретного типа (`B16.9`/`B18.1` для B, `B17.1`/`B18.2` для C) или `B19.9` только по смыслу клинической записи; `I26.99` требует решения по осложнению (`I26.0` vs `I26.9`). Маппинг ведётся в curated-таблице со статусом проверки и версией целевого справочника, а существующие диагнозы пациентов не переписываются пакетно без врачебного решения.
  - При интеграции FHIR с сервисами РФ учитывайте конвенцию терминологических сервисов: `Coding.system` — **OID справочника** (например `1.2.643.5.1.13.13.11.1005`), `Coding.version` — **версия справочника в сервисе терминологии**, `code` — код из `MKB_CODE`, `display` — официальное русское название. Текущее поле `uri` в `coding_systems.py` хранит один статический FHIR URI и не хранит версию словаря — для НСИ нужна либо отдельная строка кодовой системы с OID и преобразованием в FHIR-адаптере, либо расширение модели с `version`.
  - Не смешивать понятия: российское «национальность» ≠ американская «ethnicity (Hispanic/Latino)», «гражданство/страна» — это ОКСМ (`1.2.643.5.1.13.13.99.2.545`). US Core поля расы/этничности в российском профиле следует скрывать или оставлять необязательными для миграционных данных, а не переименовывать в русский признак.
  - Учитывайте, что в самом реестре НСИ есть **архивные/необновлённые версии** отдельных справочников (например снимок `ГРЛС` OID `1.2.643.5.1.13.13.99.2.471` в паспорте v1.0 датирован 2016 г., номенклатура услуг `...11.1070` — v2.10 от 2021 г., часть классификаторов единиц — 2016–2017 гг.). Для медицинского обмена всегда проверяйте актуальную версию в сервисе терминологии и нормативный акт, а не кэшируйте строки без даты снимка.

---

## 14. Приложения: шаблоны `.env`, override-файлы, чек-листы

### 14.1. Файлы, которые мы добавили или настроили (что где лежит)

В репозитории `health-assistant` (рабочее дерево, коммиты не делались):

- **Настроенный локальный `.env`** (не коммитится, содержит ваши секреты): обновлены только несекретные поля (`POSTGRES_PORT=5433`, `REDIS_PORT=16380` — выбрано после проверки свободных портов, `HTTP_PORT=8090`, `HTTP_BIND=127.0.0.1`, `APP_URL=http://localhost:8090`, `HA_BACKEND_IMAGE=health-assistant-backend:ru-local`, `HA_FRONTEND_IMAGE=health-assistant-frontend:ru-local`). Пароли и ключи шифрования остались вашими прежними. Резервная копия исходного `.env` перед нашими правками — в папке бэкапов временной папки сессии.
- **`docker/docker-compose.ru-local-build.example.yml`** — безопасный `.example.yml` (не подхватывается автоматически!). Добавляет секции `build` с правильным контекстом `..` и локальными тегами `ru-local`. Проверен `config --format json`.
- **`docker/docker-compose.override.yml`** — локальный файл (untracked, виден в `git status` как `??`), созданный и применённый нами для исправления ложного `unhealthy` воркера через `healthcheck.timeout: 30s`. При ручных командах `docker compose` передавайте его явно вторым `-f` (см. раздел 11.7).
- **`docker/docker-compose.external-db.example.yml`** — безопасный `.example.yml` для подключения к внешнему PostgreSQL через `EXTERNAL_POSTGRES_*` и `.env` пароли, с исключением встроенного `postgres` и правильными зависимостями `!override`. Проверен как `config`, так и реальным запуском `migrate` с `exit 0` и проверкой схемы/прав роли приложения.
- **Обновлённый `.env.example`** — добавлены поясняющие комментарии о том, что `POSTGRES_PORT` меняет только внешний порт loopback, матрица работы `BACKEND_PORT`/`FRONTEND_PORT` в разных compose-файлах, примеры `EXTERNAL_POSTGRES_*` и `HA_BACKEND_IMAGE`/`HA_FRONTEND_IMAGE` (в закомментированном виде).
- **Изменения локализации и Windows-гейтов** — перечислены по файлам в разделе 4 `LOCALIZATION_AUDIT_RU.md`.

### 14.2. Текущее состояние хоста после нашей работы

- **Запущен и оставлен работающим** стек Health Assistant на русском коде с русским интерфейсом по адресу **`http://localhost:8090`** (`127.0.0.1`).
  - Образы: локальные `health-assistant-backend:ru-local` и `health-assistant-frontend:ru-local` (содержат `ru` словарь с нашими правками, исправленные формы множественного числа и переведённые надписи компонентов).
  - Порты: HTTP `127.0.0.1:8090`, PostgreSQL `127.0.0.1:5433` (ваш прежний том, данные сохранены), Redis `127.0.0.1:16380`.
  - Проверки в конце: `/health` = `200`, `/ready` = `200`, все основные контейнеры в статусе **`healthy`** (включая `worker`, благодаря локальному `docker/docker-compose.override.yml` с таймаутом healthcheck `30s`), HTML от nginx совпадает с локальным `dist`, исправленные русские строки присутствуют в бандле.
- **Другие приложения не тронуты:** `doctrag-mcp`, `doctrag-worker`, `doctrag-logproxy`, `doctrag-hermes`, `doctrag-db` (все `healthy`, порт `5432` прежний) и `firebird15` (`3050`) продолжают работать в исходном состоянии.
- **Временные контейнеры тестов удалены:** наши временные тестовые PostgreSQL/Redis (`15433`/`16379`) и контейнер проверки внешней БД и его сеть удалены после успешной верификации.
- **Учётные записи в вашей БД:**
  - Ваш существующий администратор `asukhonogov@gmail.com` (`SYSTEM_ADMIN`) не менялся (его пароль мы не сбрасывали и не знали).
  - Дополнительно создан проверочный администратор `review-admin@health-assistant.local` с ролью `SYSTEM_ADMIN` (для него прошла регистрация TOTP — секрет остаётся в этой БД; у него уже сохранён язык интерфейса `ru`, поэтому при входе UI откроется сразу по-русски). Пароль к этой учётной записи сохранён локально вне репозитория в `D:\Projects\EMR-Assistant\_translation\cache\review_admin.json` (и передан вам в итоговом сообщении агента). Если он вам не нужен — войдите своим администратором в «Администрирование → Пользователи и люди» и удалите/деактивируйте этот проверочный аккаунт штатным UI-инструментом.

### 14.3. Чек-лист безопасного запуска на этом хосте (10 шагов)

- [ ] 1. Docker Desktop запущен и отвечает; контейнеры `doctrag-*` и `firebird15` не останавливаются.
- [ ] 2. В `.env` заданы нестандартные `POSTGRES_PORT` (не 5432), `REDIS_PORT`, `HTTP_PORT`, а для локальной работы `HTTP_BIND=127.0.0.1` и совпадающий с браузерным адресом `APP_URL`.
- [ ] 3. Секреты сильные, `POSTGRES_PASSWORD` отличается от `HA_DB_PASSWORD`, `POSTGRES_PASSWORD` совпадает с паролем, которым инициализирован ваш текущий том Postgres (если том новый — свободные значения создаются скриптами автоматически). `HA_DATA_KEY` не менялся на старой БД.
- [ ] 4. Указаны `HA_BACKEND_IMAGE`/`HA_FRONTEND_IMAGE` локальных русских сборок (или собраны образы).
- [ ] 5. Выполнена проверка свободных портов через `docker ps` и `bind()` сокета непосредственно перед `up`.
- [ ] 6. `docker compose --env-file .env -f docker/docker-compose.standalone.yml config` проходит без ошибок и показывает только ожидаемые опубликованные порты (`nginx` HTTP, `postgres` 5433, `redis` 16380 — все на `127.0.0.1`).
- [ ] 7. Выполнен `up -d` с `--env-file .env`. Дождались `/health` и `/ready` = HTTP 200 (через `GET`, не `HEAD`).
- [ ] 8. Проверили, что `doctrag-*` остались `healthy` и их порты не изменились.
- [ ] 9. При установке/обновлении каталога сделали бэкап, зашли как `SYSTEM_ADMIN` в «Администрирование → Источники данных» и подтвердили план установки пака.
- [ ] 10. В меню аккаунта или «Настройки → Локализация → Язык» выбрали «Русский» и убедились после перезагрузки страницы, что `source` настройки стал `user` (язык не откатывается на английский).

### 14.4. Чек-лист приёмки русской версии для QA

- [ ] Все 7 потребителей реестра языков согласованы: `i18n.registry.test.ts` и `check_translations.py` проходят с exit 0 (без игнорирования кода возврата через `| tail` без `pipefail`).
- [ ] Переключение в «Русский» сохраняется после перезагрузки и нового входа (`GET /api/v1/settings/effective` → `ru` / `source: user`).
- [ ] `<html lang="ru">` выставляется в DOM.
- [ ] Плюралы проверены на счётчиках с числами **1, 2, 5, 21, 25, 101** (например уведомления/фильтры/элементы) и дробном значении: `_one` (`1 запись`), `_few` (`2 записи`), `_many` (`5 записей`), `_other` для дробей.
- [ ] Даты и время в `ru` идут в русском порядке и форме (`31 декабря 2026`, месяц с годом в именительном падеже, 24-часовой `HH:mm`), смена языка UI меняет локаль дат, а не системную локаль ОС.
- [ ] Экраны настроек безопасности показывают «Ключи доступа» без английских «passkey»; мастер настройки не содержит английских `optional`/`required steps`/`% complete`; экран несуществующего биомаркера по-русски.
- [ ] Полный `npx vitest run` зелёный (базовая отметка этой ревизии: 162 файла, 1182 теста), `npm run build` exit 0, `npm run lint` 0 errors.
- [ ] Целевые backend-тесты i18n и реестра кодов проходят на изолированной БД `*_test` (`-p _win_loop`, порты вне `5432`), и никакой тест не подключался к чужому `doctrag-db`.

## Дополнение: состояние стенда после обновления до upstream 0.18.2

- Локальный стенд пересобран и запущен на коде ветки `feat/ru-locale-upstream-0.18.2` (upstream **0.18.2**). Используются образы `health-assistant-backend:ru-0.18.2` и `health-assistant-frontend:ru-0.18.2` (задаются через `HA_BACKEND_IMAGE` / `HA_FRONTEND_IMAGE` в `.env`).
- Миграции БД применены до версии `0054_seed_source_retired`; `/health` и `/ready` отвечают `200`, все контейнеры стенда в статусе `healthy`.
- Доступ веб-интерфейса: `http://localhost:8090` (перенос портов и переопределение параметров выполняются через `.env` и локальный `docker/docker-compose.override.yml`, поэтому соседний экземпляр PostgreSQL на стандартном порту `5432` и другие приложения хоста не затрагиваются).
- Словари интерфейса: английский — 4671 листовой ключ, русский — 4695 ключей (дополнительные формы множественного числа `_few`/`_many` по CLDR); все гейты `check_translations.py` и `inventory.py --check` проходят.
- Значения переменных окружения и пароли в примерах ниже приведены для базового стенда — актуальные локальные значения берите из вашего `.env`.
