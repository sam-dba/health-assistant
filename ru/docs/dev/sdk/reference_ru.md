> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/sdk/reference.md`](../../../../docs/dev/sdk/reference.md) · Полный реестр ревизии: [Ревизия русских документов](../../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **требует полной переработки новых фрагментов (оригинал существенно изменён)** (сходство текста оригинала с редакцией базы `a71223f4`: **82,4%**).

### Сверка с английским оригиналом 0.18.2

Тело ниже — перевод прежней редакции. Перед использованием сверяйте перечисленные ниже изменения с английским оригиналом.

- Путь оригинала: `docs/dev/sdk/reference.md` (не менялся).
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **82,4%**.
- Для точного содержания этих разделов используйте английский оригинал: [`docs/dev/sdk/reference.md`](../../../../docs/dev/sdk/reference.md).

# Справочник

Таблицы, а не проза. Всё здесь извлечено из кода (вендорные модули контрактов хартии, движок, эндпоинты) — если какая-то из этих таблиц неверна, сверяйтесь с кодом, а не с таблицей.

## 15 кодов ошибок расширений

`ExtensionError` (`app/extensions/errors.py`) — замкнутый enum, `detail` ограничен 500 символами, `retryable` — замкнутый подсловарь (`yes | no | after-delay | after-config-change`); значения по умолчанию ниже — закон семейства (единый источник: `app/extensions/polite_http.py`).

| Код | Retryable по умолчанию | Значение |
|---|---|---|
| `not-ready` | after-config-change | Движок/модель/задача не назначены, расширение отключено или отсутствуют предпосылки поверхности. |
| `needs-secret` | after-config-change | Объявленный слот секрета отсутствует или не разрешён — пользователь должен его предоставить. |
| `invalid` | no | Некорректные аргументы возможности на границе (валидатор на этапе установки должен был поймать это раньше). Также: конфигурация недействительна — пользователь должен **перенастроить**. |
| `unsupported` | no | Хост не поддерживает эту возможность/тип/уровень/поверхность. |
| `io` | no | Сбой на уровне ОС на разрешённом пути. |
| `not-found` | no | Неизвестный id или артефакт за пределами срока хранения. |
| `path-denied` | no | Вне корневого allowlist / path traversal. Повторная попытка с теми же аргументами не выполняется. |
| `net-denied` | no | SSRF-защита заблокировала запрос (зарезервированный диапазон, запрещённая схема, недопустимый хост-хоп). Неповторяемый класс конфигурации: логируется, инстанс остаётся в состоянии ACTIVE (историческая семантика SSRFBlock). |
| `auth` | after-config-change | Верхневой сервис отклонил учётные данные (класс 401/403) → инстанс переходит в состояние **ERROR** (запрос на переподключение). Повторная попытка с теми же учётными данными не выполняется. |
| `rate-limited` | after-delay | Сработал 429; `retry_after_seconds`/`retry_after_ms` передают полезную нагрузку `Retry-After` → воркер записывает ключ охлаждения в Redis (`sync_cooldown:{integration_id}`, TTL ограничен `[60s, 1h]`). |
| `unreachable` | yes | Сбой на уровне транспорта до HTTP-вердикта. |
| `protocol` | after-config-change | Нарушение формата на уровне провода от эндпоинта (некорректная полезная нагрузка, неожиданный content type). |
| `provider` | yes | Сбой верхнего сервера (5xx после повторных попыток). |
| `budget` | after-config-change | Бюджет запуска/вызова исчерпан; работа останавливается корректно и остаётся возобновляемой. |
| `canceled` | no | Сигнал прерывания или пользователь отменил. |

## Словарь ошибок моста (`BridgeError`)

Типизированные ошибки, ориентированные на клиента, входящего API моста (замкнутый набор; добавление кода требует регенерации схемы + этой таблицы в том же коммите — `errors.codes` опубликованной схемы извлекается из живого кода):

| Код | HTTP | Возникает, когда |
|---|---|---|
| `not_found` | 404 | Чужая или отсутствующая строка session/exam/document/и т. д. — изоляция на уровне пациента означает, что «чужое» и «не существует» неразличимы по замыслу. |
| `turn_conflict` | 409 | Удерживается single-flight блокировка хода сессии (повтор с НОВЫМ ходом, а не повторная отправка). |
| `hitl_conflict` | 409 | Предложение HITL фиксирует иной результат (повтор того же решения идемпотентен, 200). |
| `validation` | 400 | Некорректный ввод или сработавшая защита. |
| `stt_failed` | 502 | Верхневой провайдер speech-to-text не справился на `/ai/transcribe`. |

Формат на уровне провода: `{"detail": {"code": ..., "message": ...}}`; устаревшие серверы отвечают строкой `{"detail": "..."}` (SDK декодируют оба формата — `code` равен `null`/`undefined` для строкового формата).

## Словари статусов

**Статус экземпляра** (`UserIntegration.status`): `ACTIVE` · `PENDING`
(ожидает OAuth) · `ERROR` (ошибка аутентификации; запрос на переподключение).

**Статус синхронизации** (`sync_status` в представлениях + `IntegrationSyncLog`):
`ok` → последняя синхронизация успешна · `error` → сбой (с
`consecutive_failures`) · статусы по каждому запуску `success` / `partial`
(`dropped_invalid > 0`) / `skipped` (другая синхронизация удерживает блокировку, или
действует cooldown rate-limit) / `failed`.

**Флаги `bridge_features` моста (закрытый набор, только добавление):** `exam_enrichment` ·
`ai_assistant` · `ai_streaming`. Отсутствие флага = функция
недоступна — клиенты деградируют корректно, никогда не возвращают ошибку.

**`frontend_base_url` / `latest_sdks` / `cursor`:** поля payload
обнаружения подписанного статуса (см. таблицу api-reference моста).

## Эндпоинты (префикс `/api/v1/integrations/`)

| Маршрут | Аутентификация | Назначение |
|---|---|---|
| `GET /available` | user | Каталог расширений (встроенный, профиль с включёнными по умолчанию) |
| `GET /active?patient_id=` | user | Экземпляры вызывающего |
| `GET /{domain}/config-flow` | user | Схема UI конфигурации |
| `POST /{domain}/config-flow?patient_id=&integration_id=` | user | Создание/обновление экземпляра (machine-секреты, показываются один раз) |
| `GET /instance/{id}/details?patient_id=` | user | Детали экземпляра (`user_config` с замаскированными секретами) |
| `POST /instance/{id}/sync?patient_id=` | user | Ручная синхронизация (409 при блокировке/охлаждении) |
| `DELETE /instance/{id}` | user | Удаление экземпляра |
| `POST /instance/{id}/action/{action_id}` | user | Пользовательское действие (опциональное JSON-тело → kwargs) |
| `POST /instance/{id}/rotate-secret` | owner | Ротация machine-секрета (показывается один раз) |
| `POST /{domain}/webhook/{integration_id}` | HMAC | Входящий вебхук (machine-тело ≤ 40 MiB) |
| `[ANY] /{domain}/api/{integration_id}/{path}` | HMAC | Двусторонний API-прокси |
| `POST /{domain}/oauth/start` · `GET /{domain}/oauth/callback` | user / state | OAuth-обмен (SMART DCR + PKCE), провайдер должен поддерживать OAuth |
| `GET /{domain}/documentation` | user | Встроенная документация (списки категорий `docs/docs-tree.json`) |
| `GET /{domain}/schema` | user | Опубликованная схема под-API (мосты с поддержкой схемы; на данный момент `health_assistant_bridge`) — без секретов |
| `GET/POST /instance/{id}/proposals[...]` | owner / ADMIN+ | Список/детали/решение HITL-предложений |
| `POST /{domain}/notification-action/{iid}/{action_id}` | owner | Диспетчеризация POST-действия уведомления |
| `POST /admin/integrations/{domain}/enable|disable` | SYSTEM_ADMIN | Административное управление доступом |
| `GET /admin/integrations` | SYSTEM_ADMIN | Админ-каталог со строками включённых |

## Стадии конвейера синхронизации (в порядке, на каждый запуск экземпляра)

`pull` (декларированный `sync`) → **валидация FHIR при записи + маппинг биомаркеров**
(`validate_and_filter_observations` +
`map_observations_to_biomarkers`, авто-создание отсутствующих определений) →
**разделение telemetry/FHIR** (по `BiomarkerDefinition.is_telemetry`) →
`pull_clinical_events` → `pull_examinations` → `pull_catalog_proposals`
(авто-применение, лимит 50/синхронизация; концепции перед рёбрами) → `pull_hitl_proposals`
(лимит 20/синхронизация, дедупликация + уведомление в inbox) → `pull_documents` (лимиты 20
документов / 50 MiB/синхронизация) → `pull_medications` / `pull_allergies` /
`pull_immunizations` → `get_notifications` (≥1 сохранённое наблюдение) →
`push_data` (декларированный `push`) → `IntegrationSyncLog` + штамп `last_synced_at`
→ commit. Блокировки Redis: `sync_lock:{iid}` вокруг запусков,
`sync_cooldown:{iid}` после rate-limit.

## Параметры настройки (env)

| Имя | Значение по умолчанию | Управляет |
|---|---|---|
| `HA_DATA_KEY` (+ `_PREVIOUS` ring) | — (dev: ephemeral) | Fernet-ключ шифрования данных в покое для каждого слота секретов |
| `INTEGRATION_MAX_TOOLS_PER_SESSION` | 20 | Инструменты интеграций, объединяемые за один ход чата |
| `INTEGRATION_ALLOWED_HOSTS` | `""` | Обход SSRF (дополнительные разрешённые хосты) |
| `INTEGRATION_BLOCK_PRIVATE_RANGES` | `true` | Политика SSRF для частных диапазонов |
| `INTEGRATION_ALLOW_PRIVATE` | `false` | SSRF-разрешение частных адресов (доверенные цели в локальной сети) |
| `INTEGRATION_MAX_PROPOSALS_PER_SYNC` | 50 (константа модуля) | Лимит предложений каталога на один цикл синхронизации |
| `INTEGRATION_MAX_HITL_PROPOSALS_PER_SYNC` | 20 (константа модуля) | Лимит HITL на один цикл синхронизации |
| `INTEGRATION_MAX_DOCS_PER_SYNC` | 20 (константа модуля) | Лимит документов на один цикл синхронизации |
| `INTEGRATION_MAX_DOC_BYTES_PER_SYNC` | 50 MiB (константа модуля) | Лимит размера документов (в байтах) на один цикл синхронизации |
| `HA_RATELIMIT_AI` | 30/5min | Бюджет AI для веб-интерфейса и моста (0 = отключено) |
| `MCP_*` | см. таблицу MCP | Лимиты/ошибки/allowlist MCP Client (документация mcp_client) |
| `INTEGRATION_RATE_LIMIT_*` | — | Константы окна охлаждения rate-limit (сервис синхронизации) |

## Частота запуска драйвера (воркеры)

- Celery **beat** срабатывает каждые 60 с (`sync_active_integrations`) —
  `sync_interval` каждого ACTIVE-инстанса (по умолчанию 15 мин)
  определяет, запускается ли он на данном тике.
- Виды без `pull` (мосты, приёмники вебхуков) ничего не декларируют
  в beat — их приём данных по дизайну push-ориентирован.
- Ручной «Sync Now» и beat используют общий `run_sync`; блокировка Redis
  обеспечивает безопасность конкурентного доступа, а не двойную запись.

## Где читать код

| Слой | Модуль |
|---|---|
| коды ошибок + формат на проводе | `backend/app/extensions/errors.py`, `backend/app/extensions/polite_http.py` |
| конвейер | `backend/app/services/integration_sync_service.py` |
| эндпоинты | `backend/app/api/v1/endpoints/integrations.py`, `admin_integrations.py`, `instances.py` |
| экспортер схемы | `backend/scripts/export_bridge_schema.py` |
