> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/notification-system.md`](../../../docs/dev/notification-system.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **требует полной переработки новых фрагментов (оригинал существенно изменён)** (сходство текста оригинала с редакцией базы `a71223f4`: **82,9%**).

### Сверка с английским оригиналом 0.18.2

Тело ниже — перевод прежней редакции. Перед использованием сверяйте перечисленные ниже изменения с английским оригиналом.

- Прежний путь оригинала: `docs/NOTIFICATION_SYSTEM.md` → текущий путь: `docs/dev/notification-system.md`.
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **82,9%**.
- Новые или переименованные заголовки разделов оригинала (2): «Missed-dose escalation, weekly digest and quiet hours»; «Channel ownership (medication reminders)».
- Для точного содержания этих разделов используйте английский оригинал: [`docs/dev/notification-system.md`](../../../docs/dev/notification-system.md).

# Система уведомлений

Единая платформа уведомлений Health Assistant — это многоисточниковая, многополучательная, многоканальная, учитывающая роли система с доставкой в реальном времени. Это единый интерфейс для всех видов уведомлений, которые генерирует приложение: запланированные напоминания, оповещения о биомаркерах, предложения AI/человек в контуре, результаты синхронизации интеграций, жизненный цикл клинических событий и рассылки администраторов.

Система была унифицирована в июле 2026 года (заменяя устаревшую одно-табличную систему напоминаний о приёме лекарств и осмотрах). Устаревший модуль `alerts` был удалён; пороговые значения биомаркеров теперь управляются событиями через `NotificationRule`.

## Архитектура — модель fan-out

Каноническая модель (в стиле GitHub/Slack): разделить **событие** от **состояния входящих** от **доставки по каналу**.

```mermaid
flowchart TD
    E["emit(source, …)"] --> N["Notification<br/><i>1 immutable event row</i>"]
    N -- "resolve_targets() expands target specs → user_ids" --> R & D
    R["NotificationRecipient<br/>N rows, 1 per user (inbox state)"] --> P["Redis pub/sub + Celery push task<br/>per-user channel: user:{id}:notifications"]
    D["NotificationDelivery<br/>N rows per recipient × channel (channel log)"]
```

### Три таблицы (`backend/app/models/notification.py`)

| Таблица | Назначение | Ключевые столбцы |
|---|---|---|
| `notifications` | Неизменяемая строка события (1 на emit) | `source`, `type`, `category`, `severity`, `title`, `body`, `payload`, `patient_id?`, `tenant_id?`, `trigger_id?`, `communication_id?`, `sender_user_id?`, `dedup_key?`, `dedup_expires_at?` |
| `notification_recipients` | Состояние входящих (N строк, 1 на каждого разрешённого пользователя) | `user_id`, `recipient_kind`, `recipient_ref`, `status` (`unread`/`read`/`dismissed`), `read_at`, `dismissed_at`. Индекс `(user_id, status)` |
| `notification_deliveries` | Журнал доставки по каналам (N строк на получателя) | `user_id`, `channel` (`IN_APP`/`PUSH`/`EMAIL`/`SMS` — примечание: на данный момент подключены только `IN_APP` и `PUSH`; `EMAIL`/`SMS` — зарезервированные значения перечисления для будущих каналов), `status` (`pending`/`sent`/`delivered`/`failed`), `attempted_at`, `delivered_at`, `error`, `subscription_id?` |

Две вспомогательные таблицы:
- `notification_triggers` — правила расписания TIME/RECURRING (напоминания о приёме лекарств, напоминания об осмотрах). Без изменений.
- `notification_subscriptions` — удостоверения Web Push (VAPID) на пользователя.
- `notification_rules` (отдельный файл `notification_rule.py`) — заменяет старую таблицу `alerts`. Событийно-управляемые правила пороговых значений биомаркеров, оцениваемые при приёме наблюдений.

## Источники

| Источник (`NotificationSource`) | Что его вызывает | Категория | Хук |
|---|---|---|---|
| `SCHEDULED` | Напоминание о приёме лекарств / об осмотре (`NotificationTrigger` срабатывает через Celery beat) | `reminder` | `NotificationManager.fire_notification` → `emit` |
| `RULE` | Превышение порога биомаркера при приёме наблюдения | `alert` | `notification_rule_service.evaluate_and_fire` ← `fhir_service.create_observation` |
| `AGENT` | Предложение «человек в контуре», созданное ИИ-агентом | `hitl` | хелпер `_notify_hitl_proposal` в `ai/tools/hitl_proposals.py` (вызывается из всех 6 propose-инструментов) |
| `INTEGRATION` | Результат синхронизации носимых устройств / лаборатории (базовый) **+ богатые события, создаваемые провайдером** (оповещения о порогах, запросы «человек в контуре», ежедневные сводки и т. д.) | `integration` / `alert` / `hitl` / `agent` / `system` | `_notify_sync_outcome` (базовый) + `_emit_provider_notifications` (опционально через объявленную возможность `notify`) — оба вызываются из `integration_sync_service.post_sync_notifications` после `run_sync` И после обработки вебхука |
| `CLINICAL` | Создано клиническое событие | `clinical_event` | `POST /clinical-events` → `emit` команде ухода |
| `SYSTEM` | Рассылка администратором (`POST /admin/notifications/broadcast`) **+ оповещения о входе** (`SECURITY_EVENT`, когда вход выполняется с устройства/адреса, которые аккаунт никогда не использовал) | `system` / `security` | эндпоинт администратора → `emit`; `services/auth/login_notifications.py` → `emit` после успешного входа |

## Уведомления, инициированные интеграцией (опционально для провайдера)

Помимо базового уведомления «синхронизировано N записей / синхронизация не удалась», которое срабатывает для каждой интеграции, провайдеры, объявившие возможность `notify`, могут отправлять богатые событийно-ориентированные уведомления, реализовав хуки SDK в `BaseHealthProvider`. Паттерн повторяет `chat-tools` / `get_tools` и `get_custom_actions` / `execute_custom_action` — объявленная возможность, безопасные значения хуков по умолчанию, отсутствие кода, специфичного для домена, в любом эндпоинте.

| Хук | Значение по умолчанию | Когда вызывается |
|---|---|---|
| манифест `capabilities: ["notify"]` | — | Функциональный переключатель: реестр отвечает на `has_capability(domain, "notify")`; метод провайдера не опрашивается. |
| `get_notification_types() → list[NotificationTypeSpec]` | `[]` | Статическое объявление — вызывается платформой для перечисления типов уведомлений интеграции (доступных через `GET /notifications/preferences` и отображаемых на вкладке «Уведомления» в IntegrationDetail + в хабе `/notifications/settings`). |
| `get_notifications(integration, *, observations, context) → list[NotificationSpec]` | `[]` | После каждой успешной pull-синхронизации (`run_sync`) И после каждого успешного вебхука, сохраняющего ≥1 наблюдение. |
| `handle_notification_action(integration, action_id, payload) → ActionResult` | `NotImplementedError` | Когда пользователь нажимает кнопку действия с `type="post"` в одном из уведомлений провайдера. Маршрутизируется через `POST /integrations/{domain}/notification-action/{iid}/{action_id}`. |

Платформа:
- Автоматически подставляет `source_ref.integration_id` + `source_ref.provider`, чтобы админ-центр мог группировать/фильтровать по интеграции.
- По умолчанию `targets` указывает на владельца интеграции (USER); провайдеры могут переопределить по спецификации через `spec.targets([{kind, id}])`, чтобы доставить уведомление команде ухода или тенанту.
- Применяет **трёхуровневый фильтр предпочтений** при вызове `emit()` (см. ниже).

Создавайте спецификации с помощью флюентного `NotificationSpec.builder(...)`:

```python
spec = (
    NotificationSpec.builder(
        title="Elevated heart rate detected",
        body="120 bpm observed (reference 60–100).",
        category="alert",      # any NotificationCategory value
        severity="warning",
    )
    .patient_id(integration.patient_id)
    .digest_key(f"dev_dummy:elevated_heart_rate:patient/{integration.patient_id}")
    .add_link_action("View trend", f"/patients/{pid}/biomarkers/8867-4")
    .add_post_action(
        "Acknowledge",
        endpoint=f"/integrations/{domain}/notification-action/{iid}/ack",
        style="ghost",
    )
    .display_block(kv_block("Reading", {"value": 120, "range": "60–100"}))
    .build()
)
```

Контракт кнопки действия: `{id, label, type: link|post, url|endpoint, method, style: primary|danger|ghost|default}`. Фронтенд `NotificationDetailModal` рендерит и `payload.actions[]`, и `payload.display_blocks[]` (kv/list/table/json/text/code).

### Схлопывание дайджестов (`digest_key`)

Задайте `digest_key` для любой спецификации, которая может срабатывать повторно в пределах окна TTL — чаще всего это пороговое оповещение, срабатывающее при каждой синхронизации. Платформа схлопывает повторные отправки с одинаковым ключом в одну строку Notification, а не засыпает входящие. Рекомендуемый формат: `"{domain}:{type_id}:{scope}"` (напр. `"dev_dummy:elevated_heart_rate:patient/{uuid}"`).

- TTL по умолчанию составляет 6 часов, ограничен диапазоном `[60s, 7d]`, настраивается через `settings.NOTIFICATION_DEFAULT_DIGEST_TTL_SECONDS`.
- При попадании в дайджест `emit()` возвращает существующую строку как есть — **без новой строки, без повторного fan-out, без повторной отправки**. После истечения `dedup_expires_at` следующая отправка создаёт новую строку (такое дневное сводное уведомление может отправляться раз в день, а не один раз навсегда).
- **Нет уникального частичного индекса** (в отличие от всех остальных паттернов дедупликации в кодовой базе). Частичные индексы Postgres не могут ссылаться на `now()` в предикате, а семантика TTL требует нескольких исторических строк на один ключ. Поиск выполняется как SELECT-then-INSERT по неуникальному составному индексу `ix_notification_dedup_lookup` — окно гонки безвредно (худший случай: отправлено два уведомления вместо одного, поведение до введения дайджестов).

**Рабочий пример**: `backend/app/extensions/builtin/dev_dummy/provider.py` объявляет возможность `notify`, объявляет **4 NotificationTypeSpecs** (alert/warning, hitl/warning, system/info, agent/critical), помечает каждую отправляемую спецификацию соответствующим `type_id`, помечает спецификацию повышенного ЧСС `digest_key="dev_dummy:elevated_heart_rate:patient/{uuid}"`, чтобы последовательные синхронизации схлопывались, и реализует `handle_notification_action` для кнопок Acknowledge / Dismiss. Используйте его как готовый шаблон для полного цикла: объявление типа + привязка в рантайме + дайджест + обработчик действия.

### Трёхуровневый фильтр предпочтений

Уведомление срабатывает только если проходит **все три** уровня. Все проверяются на стороне сервера в момент `emit()` / `_emit_provider_notifications`:

| Уровень | Зернистость | Пример переключателя | Хранение |
|---|---|---|---|
| **По источнику** | Глобальный (все интеграции + платформа) | «Отключить все уведомления INTEGRATION» | `notifications.sources.INTEGRATION = false` (USER > TENANT > SYSTEM) |
| **По каналу** | Глобальный (все источники на этом канале) | «Без PUSH, только IN_APP» | `notifications.channels.PUSH = false` (USER > TENANT > SYSTEM) |
| **По типу интеграции-инстанса** | Конкретный (один тип от одного инстанса интеграции) | «Отключить ежедневные сводки инстанса A dev_dummy» | `notifications.integration.{integration_id}.{type_id} = false` (только USER) |

**Per-integration-instance-type** — единственный провайдер-специфичный слой. Он активируется только когда провайдер объявляет `NotificationTypeSpec` и помечает runtime-`NotificationSpec` соответствующим `type_id`. Спецификации без `type_id` всегда проходят без изменений. Настройки ключируются по `(integration_id, type_id)` — **на уровне экземпляра**, а не на уровне домена провайдера, поэтому две интеграции одного провайдера можно отключать независимо.

### Единая модель вида (единый источник истины)

Все три слоя представлены через одну абстракцию — **вид уведомления** — управляемую модулем `backend/app/services/notifications/notification_kind_registry.py`. Каждый вид несёт `kind_id` / `label` / `manage_url` / `mutable` / `default_enabled`:

- `source:{SOURCE}` — 6 переключателей по источникам.
- `channel:{CHANNEL}` — переключатели по каналам (EMAIL имеет `mutable=false` до внедрения SMTP).
- `integration:{integration_id}:{type_id}` — один на каждый объявленный тип для каждого активного экземпляра интеграции.

`emit()` автоматически проставляет разрешённый вид в `payload.preferences` (best-effort, без блокировки), чтобы фронтенд мог отрисовать inline-кнопку «Отключить этот вид» + ссылку «Настройки уведомлений» на каждом уведомлении, не выводя семантику самостоятельно.

**Неизменяемые виды** (критичные для безопасности): типы `SYSTEM_ERROR` и `SECURITY_EVENT`, а также `severity=critical` для источников `SYSTEM`/`CLINICAL`. Кнопка отключения скрыта; ссылка на управление остаётся. Для неизменяемого вида на уровне типа `emit` также **игнорирует отключение на уровне источника** — отключение всего источника `SYSTEM` не должно лишать пользователя возможности увидеть сбой или вход с нового устройства — при этом настройки каналов (например, отключение push) по-прежнему применяются.

**Оповещения о входе** (`SECURITY_EVENT`, категория `security`, severity `warning`): успешный вход — по паролю, завершение MFA или SSO — при котором `(ip, user agent)` не совпадает ни с одной **активной семьёй `auth_sessions`** аккаунта генерирует одно событие для этого пользователя (in-app + push, никогда email) с меткой устройства, адресом и методом; 24-часовой ключ дедупликации на устройство не даёт клиенту в цикле сбоев заспамить входящие. «Известное устройство» — это авторитетная запись семейства, поэтому семейство, сохранённое до миграции `0019_session_metadata` (NULL-факты устройства), считается неизвестным — повторное оповещение лучше, чем пропуск компрометации.

**Единые эндпоинты** (`backend/app/api/v1/endpoints/notifications.py`):
- `GET /notifications/preferences[?integration_id=X]` — все адресуемые виды + их текущее состояние `enabled`. Необязательный `integration_id` ограничивает выборку одним экземпляром (вкладка по экземпляру).
- `PUT /notifications/preferences/{kind_id}` — включение/отключение любого вида. Маршрутизирует запись в нужное хранилище (поуровневые настройки или per-instance JSONB). 404 — неизвестный вид; 400 — при попытке отключить неизменяемый вид.

Они заменяют прежние эндпоинты `GET /integrations/notification-types` + `PUT /integrations/{domain}/notification-types/{type_id}` (удалены).

**Поверхности UI**:
1. Каждое уведомление (модальное окно + колокольчик) содержит встроенную кнопку «Отключить этот тип» + ссылку «Настройки уведомлений» — управляется через `payload.preferences`.
2. `/notifications/settings` (вкладка «Настройки» в Центре уведомлений) — единый центр настроек: общий переключатель, настройка push-уведомлений, все типы источников/каналов, а также типы каждого экземпляра интеграции, сгруппированные по экземплярам, с глубокими ссылками на `/settings/integrations/:id?tab=notifications`.
3. Вкладка «Уведомления» на каждой странице `IntegrationDetail` — читает `/notifications/preferences?integration_id=...` (ограниченный вид тех же данных); см. [notifications](../../../docs/dev/sdk/authoring-and-configuration.md#notifications-event-driven-rich-actionable)).

## Единый API отправки (`notification_service.emit`)

**Единая точка входа, которую вызывает каждый источник.** Расположен в `backend/app/services/notifications/notification_service.py`.

```python
from app.services.notifications.notification_service import emit
from app.models.enums import (
    NotificationSource, NotificationType, NotificationCategory,
    NotificationSeverity, RecipientKind, NotificationChannel,
)

await emit(
    source=NotificationSource.CLINICAL,
    type=NotificationType.CLINICAL_EVENT,
    category=NotificationCategory.CLINICAL_EVENT,
    severity=NotificationSeverity.INFO,
    title="New clinical event",
    body="Dr. Smith created 'Pregnancy' for Jane Doe",
    patient_id=patient_uuid,
    tenant_id=tenant_uuid,
    targets=[
        {"kind": RecipientKind.PATIENT.value, "id": str(patient_uuid)},
        # and/or DOCTOR / USER / TENANT / SYSTEM
    ],
    payload={"actions": [...]},        # optional
    channels=(NotificationChannel.IN_APP, NotificationChannel.PUSH),  # default
    sender_user_id=current_user.user_id,
    link_communication=True,           # write a FHIR Communication for clinical sources
    dedup_key=None,                    # optional — collapse repeated emissions inside the TTL window
    dedup_ttl_seconds=None,            # optional — overrides the default 6h (clamped [60s, 7d])
)
```

`emit` выполняет:
0. **(Если задан `dedup_key`)** Ищет существующую запись `Notification` с тем же `(tenant_id, dedup_key)`, у которой `dedup_expires_at` в будущем. При совпадении возвращает существующую запись как есть — **без создания новой записи, без fan-out, без push**. TTL по умолчанию составляет 6 ч (`settings.NOTIFICATION_DEFAULT_DIGEST_TTL_SECONDS`), ограничен диапазоном `[60s, 7d]`.
1. Создаёт одну неизменяемую запись `Notification` (с заполненными `dedup_key` + `dedup_expires_at`, если заданы).
2. Вызывает `resolve_targets()` для раскрытия спецификаций целей в конкретные `user_id`.
3. Создаёт по одной записи `NotificationRecipient` (состояние входящих) на каждого пользователя.
4. Создаёт записи `NotificationDelivery` для каждого канала (пропускает PUSH, если у пользователя нет активной подписки).
5. При необходимости записывает связанный ресурс FHIR `Communication` (только для клинических источников: `RULE`/`CLINICAL`/`AGENT` с `patient_id`).
6. Публикует сообщение в реальном времени в Redis-канал каждого получателя (`user:{id}:notifications`).
7. Ставит в очередь задачу Celery `deliver_notification` для каналов, отличных от IN_APP.

Обработка сессий: по умолчанию открывает собственную `AsyncSessionLocal()`. Задача Celery beat внедряет свою сессию `NullPool`, привязанную к воркеру, через `session=`, чтобы избежать сбоя из-за привязки asyncpg к event loop.

## Разрешение целей (`notification_targets.py`)

Спецификация цели — это словарь `{"kind": "...", "id": "<uuid>"}`. Правила разрешения:

| Тип | Разрешается в |
|---|---|
| `USER <id>` | Только этот пользователь |
| `PATIENT <id>` | Связанный `user_id` пациента **плюс** все врачи, проводившие осмотр (через `examination_doctors`) |
| `DOCTOR <id>` | Связанный `user_id` врача |
| `TENANT <id>` | Все пользователи данного тенанта |
| `SYSTEM` | Все пользователи `SYSTEM_ADMIN` (рассылка между тенантами) |

Ограничено тенантом: id PATIENT/DOCTOR из другого тенанта не разрешается ни во что. Несвязанные записи (`user_id IS NULL`) тихо отбрасываются.

## Real-time delivery (`/ws/notifications`)

WebSocket на пользователя по адресу `GET /api/v1/ws/notifications` (аутентификация через subprotocol `["bearer", <jwt>]` Sec-WebSocket-Protocol — токен не попадает в логи URL).

- Подписка на канал Redis `user:{user_id}:notifications`.
- Серверный keepalive-пинг каждые 30 с.
- Ограниченный опрос Redis (`timeout=1.0`) с явными уступками event-loop.
- Гигиена соединения повторяет `/ws/tasks`: ошибки логируются перед `close(1011)`, токен отклоняется до `accept` с `close(1008)`.

Фронтенд: хук `useNotificationStream` (монтируется `NotificationBell`) открывает сокет, автоматически переподключается с backoff 5 с и откатывается на опрос непрочитанных каждые 30 с, если сокет не удаётся открыть.

## Push delivery (Web Push / VAPID)

Доставки IN_APP помечаются как `DELIVERED` в момент отправки. Задача Celery `deliver_notification` обрабатывает остальное:

1. Выбирает ожидающие доставки PUSH для данного уведомления.
2. Для каждой находит активные `NotificationSubscription` пользователя.
3. Вызывает `send_web_push(sub_data, payload)` (использует `pywebpush`).
4. При успехе → помечает как `DELIVERED`.
5. При `SubscriptionExpired` (HTTP 410/404) → помечает подписку `is_active=False` (самоочистка мёртвых эндпоинтов согласно RFC 8030).
6. При временном сбое → помечает как `FAILED` с текстом ошибки.

### VAPID setup

Обязательно в production; опционально в dev (тихо пропускается при отсутствии). Генерация ключей:

```bash
npx web-push generate-vapid-keys
# or: python scripts/setup_env.py   (interactive wizard)
```

Добавьте в `.env`:

```env
VAPID_PUBLIC_KEY=...
VAPID_PRIVATE_KEY=...
VAPID_ADMIN_EMAIL=you@example.com   # becomes the VAPID JWT `sub` claim — push services use it to contact you
```

Браузер подписывается через `GET /notifications/vapid-public-key`, регистрируется через `POST /notifications/subscribe` (тело = схема Pydantic `SubscribeRequest` с полями `subscription`/`device_id`/`user_agent` — парсится **всё тело запроса**, а не просто голый dict).

### Subscribe request shape

```json
{
  "subscription": {
    "endpoint": "https://updates.push.services.mozilla.com/wpush/v2/...",
    "keys": { "p256dh": "...", "auth": "..." }
  },
  "device_id": "optional-uuid",
  "user_agent": "Mozilla/5.0 ..."
}
```

Схема Pydantic (`SubscribeRequest`) обязательна — старый код принимал тело в виде голого `dict` с метаданными в query-параметрах, что тихо сохраняло обёрнутый конверт как `subscription_data` и ломало каждую попытку push.

## Admin center

Доступен через **Центр уведомлений → вкладка Админ** (видна только для `ADMIN`/`MANAGER`/`SYSTEM_ADMIN`). Предоставляет:

- **Stat cards**: общее количество уведомлений, уникальные получатели, источники, количество доставленных push-уведомлений.
- **Broadcast composer**: `ADMIN` — рассылка на уровне тенанта; `SYSTEM_ADMIN` может рассылать системно (все тенанты) или нацеливать на конкретный тенант. (`MANAGER` **не** имеет права на рассылку — эндпоинт `/admin/notifications/broadcast` допускает только `ADMIN` + `SYSTEM_ADMIN`.) Вызывает `POST /admin/notifications/broadcast`.
- **System / tenant feed**: кликабельный список всех уведомлений. Клик по элементу открывает модальное окно с отображением:
  - Отправитель (email определяется из `sender_user_id`)
  - Статус входящих для каждого получателя (`unread`/`read`/`dismissed`)
  - Состояние доставки по каналам с цветными индикаторами статуса (`PUSH`/`IN_APP` + `DELIVERED`/`PENDING`/`FAILED` + тултип с ошибкой)

Эндпоинт статистики **сериализует значения enum через `.value`** (напр. `"DELIVERED"`, `"PUSH"`), а не через `str(enum_member)`, который включает префикс класса. Если в ответе вы видите ключи с префиксом, например `"NotificationStatus.DELIVERED"`, сопоставление на фронтенде ломается, и «Delivered (push)» показывает 0.

## Движок правил биомаркеров (`notification_rule_service`)

Заменяет устаревшие API `AlertModel`/`get_alert_history`. Событийная модель, а не опрос.

- `NotificationRule` определяет: `biomarker_id`, `operator` (`>`/`<`/`>=`/и т.д.) + `value` (или «вне нормального диапазона»), `severity`, `cooldown_minutes`, `targets` для нескольких получателей, необязательный шаблон заголовка/текста.
- `evaluate_and_fire(observation, ...)` вызывается из `fhir_service.create_observation` при каждом новом наблюдении.
- Кулдаун принудительно применяется: правило не сработает повторно для того же биомаркера+пациента в течение `cooldown_minutes`.
- `POST /notification-rules/{id}/test` принудительно запускает срабатывание для тестирования.

UI: компонент `NotificationRules` (поисковый выборщик биомаркеров с отображением нормального диапазона, конструктор условий, выборщик нескольких получателей). Подключён как вкладка «Biomarker Rules» в Notification Center.

## Эндпоинты

### Входящие (на пользователя, без контекста пациента)

| Method | Path | Notes |
|---|---|---|
| `GET` | `/notifications/inbox` | Личные входящие. Фильтры: `status`, `category`, `source`, `patient_id`, `limit`, `offset`. |
| `GET` | `/notifications/unread-count` | Счётчик значка колокольчика. |
| `PATCH` | `/notifications/{recipient_id}/read` | Отметить одну запись входящих как прочитанную. |
| `PATCH` | `/notifications/{recipient_id}/dismiss` | Скрыть одну запись входящих. |
| `POST` | `/notifications/read-all` | Отметить все непрочитанные записи как прочитанные для текущего пользователя. |

### Админ / на уровне тенанта (ограничение по ролям: `ADMIN`/`MANAGER`/`SYSTEM_ADMIN`)

| Method | Path | Notes |
|---|---|---|
| `GET` | `/notifications/admin` | Лента на уровне тенанта (`SYSTEM_ADMIN` — межтенантовый доступ; передайте `tenant_id` для нацеливания на другой). |
| `GET` | `/notifications/admin/stats` | Количество по источнику/категории/статусу доставки по каналам + общее число уникальных получателей. |
| `GET` | `/notifications/admin/{notification_id}/delivery` | Детализация доставки по получателям для одного уведомления (email отправителя, статус входящих, статус по каналам + ошибка). Используется в модальном окне детализации в админ-центре. |
| `POST` | `/admin/notifications/broadcast` | `ADMIN` — в рамках тенанта; `SYSTEM_ADMIN` может `scope=system` (все тенанты) или нацелить на конкретный `tenant_id`. **`MANAGER` не имеет права** (эндпоинт допускает только `ADMIN` + `SYSTEM_ADMIN`). Параметры запроса: `title`, `body`, `severity`, `scope`, `tenant_id`. |

### Триггеры (запланированные напоминания — сохранены, упрощены)

| Method | Path | Notes |
|---|---|---|
| `POST` | `/notifications/triggers` | Создание TIME/RECURRING-триггера. Необязательный `patient_id` (проверяется доступ). |
| `GET` | `/notifications/triggers` | Список триггеров. `patient_id` необязательный — без него выводится список по всему тенанту (используется во вкладке «Напоминания» глобального Notification Center). |
| `DELETE` | `/notifications/triggers/{id}` | Ограничено тенантом (межтенантовый запрос = no-op). |
| `POST` | `/notifications/triggers/{id}/test` | Немедленный запуск (обход расписания). |

`TriggerType.EVENT` и устаревший хук события `biomarker_update` были **удалены** — используйте вместо этого движок правил биомаркеров.

### Правила биомаркеров

| Method | Path | Notes |
|---|---|---|
| `GET` | `/notification-rules` | Список (фильтр по `biomarker_id`/`patient_id`/`enabled`). |
| `POST` | `/notification-rules` | Создание (`NotificationRuleCreate`). |
| `PUT` | `/notification-rules/{id}` | Обновление (`NotificationRuleUpdate`). |
| `DELETE` | `/notification-rules/{id}` | Удаление. |
| `POST` | `/notification-rules/{id}/test` | Принудительный запуск для тестирования. |

### Подписка на push и VAPID

| Method | Path | Notes |
|---|---|---|
| `GET` | `/notifications/vapid-public-key` | Возвращает публичный ключ (без аутентификации). |
| `POST` | `/notifications/subscribe` | Регистрация подписки Web Push. Тело запроса = `SubscribeRequest` (`subscription` + необязательные `device_id`/`user_agent`). |

Устаревший PATCH-эндпоинт `/notifications/{id}/delivered` **удалён** — статус доставки теперь отслеживается на стороне сервера воркером push (callback SW не требуется).

## WebSocket в реальном времени

| Method | Path | Notes |
|---|---|---|
| `GET` (WS) | `/ws/notifications` | Поток в реальном времени для каждого пользователя. Аутентификация через сабпротокол `["bearer", <jwt>]`. Если сокет не удаётся открыть, на клиенте используется поллинг непрочитанных с интервалом 30 с. |

## Аутентификация и изоляция тенантов

Все эндпоинты `/notifications/*` требуют аутентификации (Bearer JWT) и **ограничены тенантом** через `current_user.tenant_id`. Межтенантовые запросы возвращают `404` (без утечки информации о существовании записи в другом месте). Маршруты, ограниченные пациентом, дополнительно вызывают `check_patient_access`, поэтому вызывающий с ролью `USER` может работать только с назначенными ему пациентами; `ADMIN`/`MANAGER` видят любого пациента в своём тенанте.

На уровне сервиса хелперы inbox и admin принимают `tenant_id` в качестве параметра и ограничивают каждый SELECT/UPDATE этим значением. Методы отметки статуса возвращают `rowcount > 0`, чтобы эндпоинт мог отличить успешное обновление от no-op межтенантового вызова (который проявляется как `404`).

`SYSTEM_ADMIN` обходит ограничение тенантом на маршрутах admin/stats/delivery-detail (межтенантовая видимость).

## Состояния доставки

| State | Meaning |
|---|---|
| `pending` | Строка доставки создана; воркер ещё не предпринимал попыток. |
| `sent` | Передано каналу (зарезервировано на будущее; в настоящее время не устанавливается). |
| `delivered` | Канал принял сообщение (IN_APP в момент отправки; PUSH после возврата 2xx от Mozilla/Google/Firebase). |
| `failed` | Попытка не удалась (напр. `no active push subscription`, `all push attempts failed`, некорректный payload). |

Состояние inbox получателя независимо: `unread` → `read` (пользователь кликнул) или `dismissed` (пользователь отклонил).

## Чек-лист конфигурации (для операторов)

1. **VAPID keys** — сгенерируйте через `scripts/setup_env.py` или `npx web-push generate-vapid-keys`; задайте в `.env` (`VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_ADMIN_EMAIL`). Обязательны в production; при `HA_APP_ENV != "development"` приложение откажется запускаться без них.
2. **Celery воркер + beat запущены** — `deliver_notification` (push) и `check_notification_triggers` (запланированные) — это задачи Celery. Если воркер не запущен, доставка push-уведомлений будет бесконечно копиться в Redis, а запланированные триггеры никогда не сработают. В dev используйте `scripts/run-dev.sh` (honcho); в prod — отдельные сервисы Compose.
3. **Redis доступен** — нужен для fan-out WebSocket и для брокера Celery. Если недоступен, WS-эндпоинт не может подписаться, а emits не могут поставить задачи доставки в очередь.
4. **Разрешения браузера** — пользователь должен выдать разрешение на уведомления в своём браузере. При первой попытке подписки появится запрос; последующие попытки используют сохранённый выбор (адресная строка → Permissions → Notifications → Allow).
5. **`NOTIFICATION_DEFAULT_DIGEST_TTL_SECONDS`** (необязательная, по умолчанию `21600` = 6 ч) — окно TTL для схлопывания `emit(dedup_key=...)`. Увеличьте для мало срочных сводок (ежедневные дайджесты) или уменьшите для быстро меняющихся оповещений. В любом случае значение ограничено диапазоном `[60s, 7d]`.

## Debugging

| Симптом | Где искать |
|---|---|
| Значок колокольчика пуст, но строка существует | `notification_recipients` для пользователя — есть ли строка? Была ли она автоматически разрешена на правильный `user_id`? |
| Push-уведомление так и не приходит | Проверьте строку в `notification_deliveries`: создана ли строка `PUSH`? Если отсутствует → у пользователя нет активной строки в `notification_subscriptions`. Если `failed` → поле `error` подскажет причину (`no active push subscription`, `all push attempts failed` и т. п.). |
| Push помечен как DELIVERED, но браузер молчит | Mozilla/Google приняли push, но SW его не отобразил. Проверьте `about:debugging` → Service Workers; проверьте режим «Не беспокоить» на уровне ОС; проверьте `Notification.permission === 'granted'`; протестируйте `new Notification('x')` из консоли. |
| В админке «Delivered (push)» показывает 0, несмотря на доставки | Бэкенд должен сериализовать ключи enum через `.value` (напр. `"DELIVERED"`), а не `str(enum)` (что даёт `"NotificationStatus.DELIVERED"` и ломает сопоставление статусов на фронтенде). |
| Счётчик получателей растёт с каждым уведомлением | Это сделано намеренно — строки в `notification_recipients` являются накопительными записями входящих. Отображайте **`unique_recipients`** (`COUNT(DISTINCT user_id)`) для «сколько пользователей», а не `recipients` (всего строк входящих). |
| WebSocket: «can't establish connection» в Firefox | Часто это артефакт React StrictMode в dev — cleanup прерывает незавершённый WS-handshake до того, как сокет при remount откроется. Второе подключение проходит успешно. В production (без двойного монтирования StrictMode) этой проблемы нет. |
| Триггер срабатывает, но уведомление не появляется | Проверьте лог воркера на ошибки `deliver_notification`; убедитесь, что `tenant_id` триггера и разрешённые цели корректны — спецификации PATIENT без связанного `user_id` разрешаются в никого. |
