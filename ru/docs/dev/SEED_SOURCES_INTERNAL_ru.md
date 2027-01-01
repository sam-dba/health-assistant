> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/SEED_SOURCES_INTERNAL.md`](../../../docs/dev/SEED_SOURCES_INTERNAL.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален с оговорками (оригинал частично обновлён)** (сходство текста оригинала с редакцией базы `a71223f4`: **96,8%**).

### Сверка с английским оригиналом 0.18.2

Тело перевода соответствует прежней редакции; ниже перечислены изменения разделов оригинала в 0.18.2.

- Путь оригинала: `docs/dev/SEED_SOURCES_INTERNAL.md` (не менялся).
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **96,8%**.
- Для точного содержания этих разделов используйте английский оригинал: [`docs/dev/SEED_SOURCES_INTERNAL.md`](../../../docs/dev/SEED_SOURCES_INTERNAL.md).

# Источники сидирования — внутренние примечания по реализации (программа Phase 10A)

Примечания для мейнтейнеров по дорожке источников сидирования.
Публичная документация находится в `docs/SEEDING_AND_DEMOS.md` (§4, "The source
lane") и `docs/API.md` (§`admin/seed-sources`); этот файл содержит структуры
и решения, которые нужны контрибьютору (в частности, для Sources UI).

## Карта модулей

| Путь | Роль |
|---|---|
| `backend/app/services/seed/transport.py` | Общий транспорт получения данных: `fetch_pack(source)` → `FetchedPack` (dict `manifest` + map `files` + pins). `SeedTransportError(code, message)` — закрытый набор кодов. |
| `backend/app/services/seed/secrets.py` | Разрешение секрет-слотов через `nx_auth.secrets` (auth-kit 0.6.0; keyring `health-assistant/seed-sources`, фолбэк через env `HA_SEED_SOURCE_SECRET_<SLOT>`). `redact_secret` импортируется из `nx_auth.secrets` — больше не определяется локально. |
| `backend/app/services/seed/sources_service.py` | Регистрация, синхронизация, загрузка, жизненный цикл, plan/apply/adopt/retire, кэш контента, обнаружение обновлений + pin (`check_updates` / `pin_source`). `SeedSourceError(code, message)`. |
| `backend/app/services/seed/discovery.py` | Чистое сравнение для обнаружения обновлений: парсинг release-тегов, сортировка semver/тегов, ограничение числа кандидатов и сигнал *behind baseline*. |
| `backend/app/services/seed/official_index.py` | Парсер индекса репозитория, хелперы валидации/записи официального снапшота, поставляемого с приложением, и синтетический фолбэк-тайл **available**. |
| `backend/app/api/v1/endpoints/admin_seed_sources.py` | Админ-роутер (`/api/v1/admin/seed-sources`, префикс задан в `app/api/v1/__init__.py`). |
| `backend/app/services/seed/planner.py` / `applier.py` | Движок Phase-9B, теперь с учётом тенанта. |
| `backend/app/workers/tasks.py` (`sync_seed_sources`) + beat в `celery_app.py` | Цикл синхронизации каждые 6 ч (мягкое 1500 с / жёсткое 1800 с — лимиты на задачу). |

**Грамматика** источника не является прикладной: `backend/app/extensions/extension_sources.py`
(включена побайтово идентично из контракта семейного расширения) — единственный
парсер для URL только https, ограниченного ref / pin коммита 40–64 hex,
subpath и allowlist записей pack-архива + `MAX_ARCHIVE_ENTRIES`.
`transport.py` маппит свой `SourceRefError.code` на `SeedTransportError` 1:1
и не содержит собственных regex; ридер архива и SSRF-защита остаются
здесь (`polite_http`).

## Секрет-слоты (auth-kit 0.6.0)

Разрешение идёт через `nx_auth.secrets` (`service="health-assistant/seed-sources"`,
`store_path=None`, запечатано `SecretCipher`): проверка keyring → фолбэк
через env `HA_SEED_SOURCE_SECRET_<SLOT>`. SSO использует тот же модуль с
`service="health-assistant/tenant-sso"` и `HA_SSO_CLIENT_SECRET_<SLOT>`.

Примечания для оператора:

- **Обеспечьте доступный для записи keyring.** Kit выбирает OS keyring только после успешного цикла записи (запись, чтение, удаление). Keyring, доступный только для чтения (read-only mount, заблокированный Secret Service, `keyring.backends.null`), **не** выбирается, и разрешение откатывается на env-слот — хранение учётных данных там приведёт к их безмолвному отбрасыванию. Docker-развёртывание Health использует только env и возвращает `backend_name() == "none"`; это ожидаемое поведение, а не ошибка.
- **Оформление префикса env.** Префиксы — `HA_SEED_SOURCE_SECRET` и `HA_SSO_CLIENT_SECRET`, **без завершающего подчёркивания** — kit сам вставляет разделитель, поэтому `HA_SEED_SOURCE_SECRET_` создаёт двойной разделитель, который ничего не находит.
- **Маскирование — функция kit.** `redact_secret` берётся из `nx_auth.secrets`; не вводите локальную копию.

## Реестр маршрутов / authz

18 маршрутов, владелец `admin_seed_sources`, все класса `session`. Центральные правила
(`backend/app/core/authz/route_policy.py`): approve/reject/revoke требуют
`seed_source:approve@tenant`; всё остальное — `seed_source:read` /
`seed_source:manage@tenant` (ADMIN обладает всеми тремя на уровне TENANT;
SYSTEM_ADMIN — на уровне SYSTEM). Область видимости на уровне строк — задача
эндпоинта: актор, не являющийся SYSTEM_ADMIN, при обращении к источнику вне
своего тенанта получает скрытый 404 (`SOURCE_NOT_FOUND`; эндпоинты runs скрывают
runs других источников аналогичным образом, `RUN_NOT_FOUND` для неизвестных id).
Действия discovery/pin дополнительно доступны только SYSTEM_ADMIN на уровне
сервиса (тот же скрытый 404 для tenant admin), даже для строки, которая в
противном случае была бы видна.
Перегенерируйте реестр/матрицу с помощью:

```bash
cd backend && HA_ENV_FILE=.env.test uv run python scripts/authz_inventory.py check
HA_ENV_FILE=.env.test uv run python scripts/authz_inventory.py matrix
HA_ENV_FILE=.env.test uv run python scripts/authz_inventory.py policies
```

## Форматы данных (контракт UI Sources)

Представление источника (записи `GET /admin/seed-sources`):

```json
{
  "id": "…", "tenant_id": null, "kind": "default|file|git|registry|bundled",
  "uri": "…", "ref_spec": "v1.2.3", "subpath": "packs/core",
  "priority": 100, "scope": "system|tenant", "enabled": true,
  "auth_secret_ref": "github-read",
  "current_version_id": "…", "last_check_at": "…", "last_error": null,
  "created_at": "…", "updated_at": "…",
  "versions": [
    { "id": "…", "digest": "<64 hex>", "commit_sha": "…", "etag": "…",
      "status": "pending|approved|rejected|revoked", "reason": null,
      "approved_by": "…", "approved_at": "…", "contract_version": "1.0",
      "created_at": "…", "updated_at": "…",
      "pack_id": "acme-catalog", "pack_version": "1.2.0",
      "pack_scope": "system", "pack_priority": 100,
      "pack_files": 12,
      "is_current": true,
      "latest_run": { "run_id": "…", "mode": "plan|apply",
                       "status": "ok|partial|failed|conflicted|running",
                       "started_at": "…", "stats": { "…": 0 } } }
  ]
}
```

Документ плана (`GET /versions/{id}/plan`, или `POST …/apply` с телом по умолчанию): детерминированный `PackPlan.to_doc()` — `{pack: {id, version, digest, scope, priority}, source: {id, kind}, stages: {<stage>: [{stage, entity_type, seed_key, entity_id, action, content_hash, update_available, conflict, warnings}]}, retire: [...], warnings: [...], errors: [], summary: {create: n, update: n, noop: n, skip: n, conflict: n, retire: n, warnings: n, errors: n}}`. Запись с `update_available: true` + `action: "skip"` + `conflict.reason == "user_modified_freeze"` — это строка «доступно обновление» — точка принятия (`POST /{source_id}/adopt` с `{"seed_key": …}`) снимает её.

Ответ применения (`POST /versions/{id}/apply {"apply": true}`): `{"mode": "apply", "runs": {"<version_id>": "<run_id>"}, "statuses": {"<version_id>": "ok|partial|failed|conflicted"}, "stats": {...}}`. Статус `partial` сохраняет указатель и перечисляет ошибки элементов в `stats.errors` / элементах запуска — точка повторного применения повторяет именно те элементы, которые завершились с ошибкой.

История запусков (история по источнику в UI Sources; фаза 10B): `GET /{source_id}/runs?limit=` (≤100, сначала новые) возвращает `{…run.to_dict(), digest}` для каждого запуска — `run.to_dict()` несёт `stats`/`plan` JSONB начиная с 10B; `GET /{source_id}/runs/{run_id}` добавляет результаты по элементам из `seed_import_run_items` (`entity_type`, `seed_key`, `action`, `content_hash`, `conflict`).

Ошибки: каждая ошибка имеет вид `{"detail": {"code": "<TYPED_CODE>", "message": "…"}}` с кодами, перечисленными в `docs/API.md`; транспортные коды маппятся на 409, за исключением `PACK_INVALID` (422), грамматических/`INVALID_*` (400) и `SOURCE_NOT_FOUND` (404).

Обнаружение обновлений (`POST /{source_id}/check-updates`):

```json
{
  "source_id": "…", "uri": "https://…", "current_ref": "v2026.12.01",
  "current_version": "2026.12.01", "current_digest": "<64 hex>",
  "baseline": {"version": "…", "digest": "<64 hex>", "tag": "v…", "commit": "…"},
  "behind_baseline": true,
  "behind_baseline_reason": "newer_version|same_version_digest_change",
  "digest_drift": false,
  "candidates": [
    {"tag": "v2026.12.03", "commit": "<40 hex>", "version": "2026.12.03",
     "pack_id": "…", "pack_path": "packs/…", "digest": "<64 hex>",
     "published_digest": "sha256:<64 hex>", "role": "catalog",
     "same_version": false, "digest_changed": true}
  ],
  "errors": [{"tag": "…", "code": "…", "message": "…"}],
  "truncated": false
}
```

Фиксация (`POST /{source_id}/pin` с `{ref, digest?, pack_id?}`) возвращает `{source, sync, version, digest, commit}`; версия становится `pending`, а `ref_spec`/`subpath` источника изменяются атомарно вместе с ней. `DIGEST_DRIFT` откатывает оба.

## Решения, которые стоит запомнить

- **Согласованность приоритетов (пункт 5 программы):** при регистрации манифест привязывается к строке источника (иначе — `SCOPE_MISMATCH`/`PRIORITY_MISMATCH`); планировщик/применитель читают только `source.priority`. Встроенный источник фиксирует 0.
- **Кэш контента:** полученные/загруженные пакеты сохраняются в `HA_UPLOAD_DIR/seed-packs/<source_id>/<digest>.zip` (zip, без сжатия). Планирование и применение читают кэш; при отсутствии записи выполняется **однократное** повторное получение и повторная проверка дайджеста (`DIGEST_DRIFT`, если upstream изменился). Удаление источника оставляет его кэш-каталог сиротой — безвредные остатки, их можно безопасно удалить вручную.
- **Идентичность тенанта:** строки оверлея выводят `uuid5(NS, "<tenant>/<type>:<key>")` (`identity_id(..., tenant_id=...)` / `scoped_seed_uuid`) — правило детерминированных идентификаторов распространяется на каждую область, поэтому оверлей может переиспользовать системный `seed_key`. Заявки провайдера и проверки «всё ещё предоставляется» сопоставляются по идентификатору сущности (который кодирует область), поэтому тенанты и системный канал никогда не видят друг друга.
- **Отложенные повторы привязаны к области:** применитель повторяет только ссылки источников в своей области (система повторяет системные ссылки; тенант — ссылки своего тенанта) — сидирование между областями попадёт не в тот канал.
- **Принятие делает коммит перед повторным применением:** применитель планирует на собственном подключении с удержанием блокировки, поэтому очистка `user_modified` должна быть закоммичена первой (канал уже делает коммит по стадиям).
- **Канал по умолчанию:** `default` — это каталог, встроенный в образ (только для системы, приоритет 0, канонический URI `app://default/seed-bundle`). Синхронизация читает встроенный бандл (без сети) и регистрирует его выведенный дайджест как `pending`; approve/reject/revoke/disable/retire используют обычный канал; загрузка отклоняется (`INVALID_KIND`). При запуске он никогда не создаётся и не применяется.
- **Охрана встроенных (отозвано):** устаревший вид `bundled` нельзя создать, синхронизировать, отключить, отозвать, утвердить или аннулировать (`BUNDLED_IMMUTABLE`); ни один путь запуска его не использует.
- **Аутентификация Git:** токен слота передаётся через переменные окружения `GIT_CONFIG_*` (`http.extraHeader`), никогда через argv/URL; редиректы git отключены (`http.followRedirects=false`), поэтому проверяемый хост — это подключённый хост. Остаточный риск (описан в `polite_http`) — собственное DNS-разрешение git — предварительная проверка фиксирует, что может.

## Параметры конфигурации (`backend/app/core/config.py`)

`HA_SEED_SOURCE_ALLOWED_HOSTS` (список через запятую, "" = все публичные хосты),
`HA_SEED_SOURCE_BLOCK_PRIVATE_RANGES` (по умолчанию true),
`HA_SEED_SOURCE_ALLOW_PRIVATE` (по умолчанию false),
`HA_SEED_FETCH_TIMEOUT_SECONDS` (300), `HA_SEED_FETCH_MAX_BYTES` (64 МиБ).

## Карта тестов

`tests/test_seed_transport.py` (охрана/грамматика/архивы/привязки/секреты),
`tests/test_seed_sources.py` (жизненный цикл сервиса),
`tests/test_seed_sources_api.py` (HTTP-шов + разрешения + скрытый 404),
`tests/test_seed_tenant_packs.py` (оверлеи/изоляция/краевые случаи/отложенные),
`tests/test_seed_update_discovery.py` (теги реального фикстурного репозитория:
проверка/привязка, дрейф перемещённого тега, та же версия/разный дайджест, скрытый 404
для тенанта, отсутствие fetch при запуске), `tests/test_seed_official_snapshot.py` (валидность
снапшота, синтетическая плитка без строки, запись/проверка `sync_official_index.py`),
`tests/test_seed_sync_job.py` (вход beat + цикл), а также наборы Phase-9B
(`test_seed_planner/applier/identity/user_modified`), которые теперь покрывают и строки тенантов.
