> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/ci-cd-setup.md`](../../../docs/dev/ci-cd-setup.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален с оговорками (оригинал частично обновлён)** (сходство текста оригинала с редакцией базы `a71223f4`: **95,5%**).

### Сверка с английским оригиналом 0.18.2

Тело перевода соответствует прежней редакции; ниже перечислены изменения разделов оригинала в 0.18.2.

- Прежний путь оригинала: `docs/CI_CD_SETUP.md` → текущий путь: `docs/dev/ci-cd-setup.md`.
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **95,5%**.
- Для точного содержания этих разделов используйте английский оригинал: [`docs/dev/ci-cd-setup.md`](../../../docs/dev/ci-cd-setup.md).

# Health Assistant — настройка CI/CD-конвейера

Как работает непрерывная интеграция и доставка проекта: что выполняется на публичном зеркале GitHub и эталонный self-hosted-конвейер Gitea, разворачивающий реальную инстанцию.

---

## 1. GitHub workflows (публичное зеркало)

Каждый push в `main` на GitHub запускает воркфлоу в `.github/workflows/`:

| Воркфлоу | Что делает |
|---|---|
| **Test suite** (`test.yml`, reusable) | Backend pytest (Python 3.12, сервисные контейнеры Postgres + Redis) + frontend vitest, линтинг и сборка. |
| **Docker Build and Publish** (`docker-publish.yml`) | Сборка образов backend + frontend и публикация в `ghcr.io` на `main` и semver-тегах. Две publish-задачи экспонируют свои pushed digests как артефакт `image-digests`. |
| **Create GitHub Release** (`release.yml`) | На тегах `vX.Y.Z`: создаёт GitHub Release с заметками, извлечёнными из соответствующего раздела `CHANGELOG.md`, с гейтом на собственном image publish pipeline тега (`CI gate (same SHA)` — надёжное ожидание 60 минут в пределах 75-минутного лимита задачи, чтобы медленные, но зелёные backend/contract-запуски никогда не могли случайно провалить релиз), затем прикладывает deploy-бандл без исходников (`health-compose-v<version>.tar.gz` из `scripts/build-deploy-bundle.sh`), `manifest.json` (продукт/версия/коммит + оба image digests + SHA бандла + SHA256SUMS) и `SHA256SUMS`. |
| **Security Scan** (`security-scan.yml`) | Сканирование уязвимостей зависимостей на `main` и в PR. |
| **BYOK setup contract** / **AI architecture alignment** / **Cross-repo conventions** | Контрактные гейты (`byok-contract.yml`, `ai-alignment.yml`, `family-convergence.yml`): контракт одношаговой настройки AI-провайдера, правила AI-архитектуры и общие конвенции. `family-convergence.yml` также запускает repo-specific no-legacy гейт (`scripts/check-no-legacy.sh` + его self-test): компоненты без импортеров, один pnpm lockfile, задокументированные счётчики, отозванные формы, удалённые поверхности, одна регистрация service-worker и настоящий 404, и отозванный словарь проб `supports_*`. |

Релизы вырезаются с помощью `scripts/version_manager.py` — см. changelog-first flow в `CHANGELOG.md`; образы и GitHub Releases публикуются только когда релиз явно вырезан.

### Политика пиннинга Action

Каждая внешняя ссылка на action закреплена за **полным 40-символьным commit SHA** с целевой версией в завершающем комментарии:

```yaml
uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
```

Теги изменяемы: скомпрометированный или переназначенный `v4` выполнит другой код внутри CI с токеном репозитория, секретами и checkout. Commit SHA не может быть перемещён. Локальные composite actions (`uses: ./.github/actions/...`) остаются path-ссылками, потому что они являются частью закоммиченного коммита.

- **Кто что обновляет:** Dependabot уже отслеживает экосистему `github-actions` (`.github/dependabot.yml`, еженедельно) и открывает PR, обновляющие и SHA, и комментарий с версией. Просматривайте diff так же, как bump зависимости; не авто-мерджите обновления action.
- **Gitea:** `.gitea/workflows/deploy.yml` вне GitHub Dependabot, поэтому его пины обновляются вручную — особенно `appleboy/ssh-action` / `appleboy/scp-action`, которые получают `SSH_PRIVATE_KEY`.
- **Не «упрощайте» их обратно до тегов.** История — это supply-chain fix (аудит 2026-11); `actionlint` / `zizmor` — рекомендуемые линтеры воркфлоу, если набор воркфлоу вырастет.

---

## 2. Self-hosted Gitea deploy pipeline (эталонная топология)

Тот же репозиторий зеркалируется на self-hosted-инстанс Gitea, где `.gitea/workflows/deploy.yml` собирает и разворачивает боевой инстанс при каждом пуше в `main` (отдельная ветка `test` разворачивает полностью изолированный стек на том же хосте). Пять стадий:

```mermaid
flowchart TD
    A[test-backend] --> C[build-and-push]
    B[test-frontend] --> C
    C --> D[deploy]
```

1. **`test-backend`** — запускает Postgres (TimescaleDB) и Redis через `docker run` в собственной сети джоба (DNS-алиасы `services:` раннера ненадёжны, поэтому соседние контейнеры запускаются явно с `--network-alias`), устанавливает зависимости через **uv** (`uv sync --frozen`) и запускает тестовый набор pytest. Зафиксированное рабочее пространство включает общий [`neuronection-auth-kit`](https://github.com/neuronection/auth-kit) как зависимость с фиксацией по git-SHA, поэтому шаги установки (CI и сборка образов Docker) требуют сетевого доступа к `github.com`.
2. **`test-frontend`** — `pnpm install --frozen-lockfile` (единственный lockfile — `frontend/pnpm-lock.yaml`), тестовый набор vitest (`pnpm exec vitest run`), линтинг и проверка продакшен-сборки. Джоб `test-backend` дополнительно запускает специфичный для репозитория гейт no-legacy.
3. **`build-and-push`** — собирает оба образа через Docker-демон хоста и пушит их в контейнерный реестр Gitea (плавающий тег `latest`/`test` + SHA коммита).
4. **`deploy`** — подключается по SSH к целевому серверу, записывает `.env` из секретов репозитория (права 0600 при `umask 077`, предыдущий файл сохраняется как `.env.prev` для отката при сбое и ручного восстановления), копирует `docker-compose.standalone.yml` + скрипты инициализации БД, выполняет pre-flight проверку учётных данных БД приложения (`HA_DB_PASSWORD`: непустое значение, отличается от `POSTGRES_PASSWORD`, URL-safe) и мажорной версии PG на существующем томе данных **до** того, как стек будет затронут, поднимает стек и выполняет `alembic upgrade head`. При сбое восстанавливаются `.env.prev` и предыдущие дайджесты образов. Джоб нельзя отменить в процессе деплоя (`cancel-in-progress: false`), а его время ограничено `timeout-minutes`.
5. Стек standalone публикует единственный порт — встроенный nginx-гейтвей (`${HTTP_PORT:-80}`) — который также маршрутизирует Flower на `/flower/` за basic auth. Порты backend/frontend/Flower привязаны только к loopback.

### Обязательные секреты репозитория Gitea

| Secret | Description |
| :--- | :--- |
| **`REGISTRY_HOST`** | Домен реестра без протокола и завершающего слеша. |
| **`REGISTRY_TOKEN`** | PAT с `write:packages` / `read:packages`. |
| **`VM_HOST`** / **`VM_PORT`** | Хост целевого развёртывания + порт SSH. |
| **`SSH_PRIVATE_KEY`** | SSH-ключ, авторизованный для пользователя `deploy`. |
| **`APP_URL`** | Канонический публичный origin (определяет CORS, TrustedHost, issuer OAuth). Необязательно: `FRONTEND_URL`, `HTTP_PORT` для топологий с фронт-прокси. |
| **`HA_SESSION_KEY`** / **`HA_REFRESH_KEY`** / **`HA_DATA_KEY`** | Ключи подписи и шифрования данных в состоянии покоя (независимые значения; см. чек-лист безопасности при установке). Необязательно: `HA_DATA_KEY_PREVIOUS` для ротации. |
| **`POSTGRES_DB`** / **`POSTGRES_USER`** / **`POSTGRES_PASSWORD`** | Имя базы данных, роль владельца (DDL) и её пароль. |
| **`HA_DB_PASSWORD`** | Пароль роли приложения (DML) для двухролевого разделения (владелец vs приложение) — **обязательно** (compose отказывается запускаться без него). Выберите сильное, уникальное, URL-безопасное значение: только `[A-Za-z0-9._~-]`, поскольку оно подставляется без кодирования в `HA_DATABASE_URL`; оно должно отличаться от `POSTGRES_PASSWORD`. Оно **не** обязано совпадать с текущим паролем роли: `provision_db pre` синхронизирует роль приложения с этим значением при каждом развёртывании, а на новом томе роль создаётся из него (`POSTGRES_APP_PASSWORD`). Для ротации измените секрет и повторно запустите развёртывание. |
| **`REDIS_PASSWORD`** | Обязательно — Redis работает с `requirepass`. |
| **`FLOWER_USER`** / **`FLOWER_PASSWORD`** | Basic auth для Flower. |
| **`VAPID_PUBLIC_KEY`** / **`VAPID_PRIVATE_KEY`** / **`VAPID_ADMIN_EMAIL`** | Web Push (обязательно в production). |
| **`HA_TRUSTED_PROXY_COUNT`** | Число хопов обратного прокси для идентификации rate-limit (по умолчанию `1`). |
| **`OPENAI_API_KEY`** *(optional)* + `OPENAI_API_BASE` / `OPENAI_MODEL` / `OCR_PROVIDER` | AI-провайдер по умолчанию для OCR/извлечения. |
| **`SMTP_*`** *(optional)* | Исходящая почта. |
| **`TEST_*`** *(optional)* | Переопределения по веткам для изолированного тестового стека (путь развёртывания, порты). |

---

## 3. Настройка self-hosted раннера (`config.yaml`)

### A. Привязка образа раннера к Docker Hub и включение конкурентности

По умолчанию раннер тянет контейнеры задач из `docker.gitea.com/runner-images`, что приводит к таймаутам из некоторых сетей. Привяжите метки `runs-on` к идентичному образу, зеркалированному на Docker Hub, и задайте ёмкость задач:

```yaml
runner:
  capacity: 2  # lets test-backend and test-frontend run at the same time
  labels:
    - "ubuntu-latest:docker://gitea/runner-images:ubuntu-latest"
    - "ubuntu-22.04:docker://gitea/runner-images:ubuntu-latest"
    - "ubuntu-24.04:docker://gitea/runner-images:ubuntu-latest"
```

Отредактируйте `config.yaml`, смонтированный в контейнер раннера, перезапустите его и выполните предварительный pull один раз, чтобы первая задача не зависела от реестра. Workflow развёртывания также фиксирует образ для каждой задачи через блоки `container:`, поэтому он продолжает работать даже до внесения этого изменения на стороне раннера (защита в глубину).

### B. Сеть и DNS-разрешение для соседних контейнеров

Чтобы созданные контейнеры задач разрешали ваши локальные доменные имена без ошибок таймаута:

```yaml
container:
  network: "gitea-runner_default"  # the Docker network of your runner container
  options: "--add-host=gitea.example.com:host-gateway"  # your Gitea domain
```

### C. Включение кэширования actions (шаги setup сокращаются с минут до секунд)

```yaml
cache:
  enabled: true
  host: "runner"  # matches the service name in the runner's docker-compose
```

---

## 4. Требования к reverse proxy (nginx) для загрузки крупных образов

Если Gitea работает за nginx, отключите буферизацию запросов и увеличьте тайм-ауты, иначе крупные слои Docker не будут загружены:

```nginx
location / {
    client_max_body_size 512M;
    proxy_request_buffering off;
    proxy_buffering off;
    proxy_read_timeout 600s;
    proxy_connect_timeout 600s;
    proxy_send_timeout 600s;
}
```

Перезагрузите nginx после сохранения: `docker compose exec nginx nginx -s reload`.

---

## См. также

- [Installation Guide](../../../docs/user/install.md) — варианты развёртывания (standalone vs. собственный прокси), чек-лист безопасности, сидирование при первом запуске и обновления.
- [Development Guide](../../../docs/dev/development.md) — запуск тестового набора локально.
