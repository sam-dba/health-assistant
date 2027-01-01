> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/sdk/authoring-and-configuration.md`](../../../../docs/dev/sdk/authoring-and-configuration.md) · Полный реестр ревизии: [Ревизия русских документов](../../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **99,6%**).

# Создание и настройка

Полная поверхность создания: каталог + манифест, два класса реализации, все хуки возможностей и построение наблюдений FHIR. Всё здесь переупорядочено по смыслу из ранее объединённого руководства по расширениям; в [Core Concepts](../../../../docs/dev/sdk/core-concepts.md) — основные понятия.

## Содержание

[Каталог и файлы](#the-directory-one-builtin-folder) ·
[manifest.json](#1-manifestjson-the-charter-envelope) ·
[config_flow.py](#2-configflowpy) · [provider.py](#3-providerpy) ·
[Получение данных + курсоры](#pull-data-and-cursors) ·
[Обработчики вебхуков](#webhook-handlers-opt-in-push) ·
[Двусторонний API-прокси](#two-way-api-proxy-opt-in-bridge-kind) ·
[OAuth / SMART](#oauth--smart-on-fhir-cloud-integrations) ·
[Уведомления](#notifications-event-driven-rich-actionable) ·
[Экспозиция инструментов](#tool-exposure-for-the-chat-assistant) ·
[Пользовательские действия](#custom-actions-services) ·
[Типизированные ошибки](#typed-errors-the-charter-model) ·
[Секреты](#secret-encryption-at-rest) ·
[Отладка полезной нагрузки](#payload-debugging) ·
[Хуки записи](#clinical-events--examinations-write-hooks) ·
[Предложения каталога](#catalog-proposals-auto-applied) ·
[HITL-предложения](#hitl-proposals-human-review) ·
[Получение документов](#document-pull) ·
[Ресурсы лечения](#medications-allergies-immunizations) ·
[Подписи вебхуков](#webhook-signature-verification-reusable-helpers) ·
[Построение наблюдений FHIR](#building-fhir-observations) ·
[Включение](#enabling-your-integration)

## Каталог: одна папка `builtin/`

Чтобы создать новое встроенное расширение, создайте папку под
`backend/app/extensions/builtin/{domain}` (в форме с подчёркиванием, напр.
`smartwatch_sync`). Поле `id` в обёртке манифеста — это дефисная форма
(`smartwatch-sync`); домен с подчёркиванием сохраняется как псевдоним продукта
везде, где он используется (пути REST, хранимые значения `provider`, имя пакета),
и выводится механически.

Ваша интеграция должна содержать три основных файла:
1. `manifest.json`
2. `config_flow.py`
3. `provider.py`

### Стандарт документации

Для простых интеграций достаточно одного `README.md` в корне интеграции. Для сложных интеграций (таких как мосты SDK или внешние API) создайте папку `docs/` с файлом `docs-tree.json` — это список категорий, который фронтенд парсит для генерации поднавигации в диалоге «Документация» интеграции:

```json
[
  {
    "category": "Introduction",
    "items": [
      { "id": "overview", "file": "overview.md", "title": "Overview" },
      { "id": "setup", "file": "setup-guide.md", "title": "Setup & Configuration" }
    ]
  },
  {
    "category": "Advanced",
    "items": [
      { "id": "api-reference", "file": "api.md", "title": "API Reference" }
    ]
  }
]
```

- `category`: заголовок группы меню.
- `id`: уникальный идентификатор маршрута/страницы.
- `file`: относительный путь к файлу Markdown внутри папки `docs/`.
- `title`: отображаемое имя в меню.

Эти деревья на каждое расширение — это **устаревшая форма списка категорий** контракта docs-tree семейства — главуемая форма (та, которую объявляет этот набор документов) требует обновления читателя и не является тем, что потребляет в-приложении диалог сегодня. См. [Versioning & Migration](../../../../docs/dev/sdk/versioning-and-migration.md) для примечания о миграции.

## 1. `manifest.json` — обёртка хартии

Манифест валидируется **на этапе регистрации** по встроенному семейному шаблону (`contracts/extension-manifest.schema.json`, в собранном виде); некорректный манифест никогда не загружается. Обязательные поля: `apiVersion` (`"extension/v1"`), `kindVersion`, `kind` (`connector` для исходящих потоков данных, `bridge` при объявлении `inbound-webhook`/`inbound-api`), `id`, `version`, `capabilities` (закрытая таксономия хартии), `author`, `license`, `i18n`. Для вида `connector` дополнительно требуются `itemSchema` + `supportsIncremental`; объявление `net` требует статических `domains`; `chat-tools` требует список `tools` с классом риска для каждого вклада (три класса: `read-only` / `state-changing` / `destructive`); поля учётных данных в `configSchema` несут `x-secret: true` (значения хранятся только в закрытом хранилище; секрет в открытом виде в сохранённой конфигурации — это ошибка на этапе регистрации).

Минимальный конверт (см. любой файл под `builtin/*/manifest.json`):

```json
{
  "apiVersion": "extension/v1",
  "kindVersion": 1,
  "id": "smartwatch-sync",
  "kind": "connector",
  "version": "1.0.0",
  "description": "…",
  "author": "You",
  "license": "Apache-2.0",
  "categories": ["data"],
  "capabilities": ["sync", "secrets"],
  "itemSchema": {
    "type": "object",
    "properties": {"observation": {"type": "string", "title": "Biomarker observation"}}
  },
  "supportsIncremental": true,
  "configSchema": {
    "type": "object",
    "properties": {
      "api_key": {"type": "string", "x-secret": true}
    }
  },
  "i18n": {"defaultLocale": "en", "locales": {"en": {"title": "Smartwatch Sync", "summary": "…"}}}
}
```

Старые плоские манифесты (`domain`/`name`/`integration_type`/`icon`…) были переписаны на конверт — никогда не конвертировались (окно без пользователей).

## 2. `config_flow.py`

Определяет динамический интерфейс для настройки интеграции. Должен наследоваться от `BaseConfigFlow`:

```python
from app.extensions.sdk import BaseConfigFlow

class NotifyConfigFlow(BaseConfigFlow):
    domain = "notify"

    async def get_schema(self) -> dict:
        return {
            "step_id": "user_config",
            "title": "Configure Notify",
            "description": "Select the metrics you want to track.",
            "data_schema": {
                "type": "object",
                "properties": {
                    "track_heart_rate": {"type": "boolean", "default": True},
                    "track_steps": {"type": "boolean", "default": True}
                }
            }
        }

    async def validate_input(self, user_input: dict) -> dict:
        # Perform any validation. Raise ValueError if invalid.
        return user_input
```

Объявления базового класса (читаются движком, без отдельных эндпоинтов на домен):

- **`max_instances_per_user: Optional[int]`** — лимит экземпляров на пользователя, принудительно применяется при создании. `None` = без ограничений (по умолчанию).
- **`get_secret_fields() -> List[str]`** — имена полей, являющихся секретами. Платформа шифрует их перед сохранением (Fernet) и маскирует как `"***"` при чтении. По умолчанию: `[]`.

```python
class McpClientConfigFlow(BaseConfigFlow):
    domain = "mcp_client"
    max_instances_per_user = 5  # read from settings in practice

    def get_secret_fields(self):
        return ["env", "headers", "auth_token"]
```

## 3. `provider.py`

Основная логика. Должен наследоваться от `BaseHealthProvider`:

```python
from typing import List, Any
from app.extensions.sdk import BaseHealthProvider
from app.schemas.fhir.observation import ObservationCreate
from app.models.user_integration import UserIntegration

class NotifyProvider(BaseHealthProvider):
    domain = "notify"

    # ... See below for implementation details (Pull vs Push) ...
```

Одноразовая инициализация: реестр вызывает `setup(config)` при запуске приложения с JSONB-объектом `SystemIntegration.global_config` (если он присутствует). Используйте его для прогрева пула HTTP, обнаружения OAuth, предзагрузки ключей подписи; ошибки пробрасываются вверх и исключают интеграцию из активного набора.

## Получение данных и курсоры

Для REST API, требующих периодического опроса, реализуйте `pull_data`. Фоновый Celery beat срабатывает каждые 60 секунд и вызывает `sync_active_integrations`; `sync_interval` (по умолчанию 15 мин) каждой строки `UserIntegration` определяет, вызывает ли beat `pull_data` для данной интеграции на конкретном тике.

```python
    async def pull_data(self, integration: UserIntegration) -> List[ObservationCreate]:
        last_sync = self.get_cursor(
            integration, "observations", default="2024-01-01"
        )

        # Use the shared SDK HTTP helper (token-aware, full-jitter retry/backoff).
        from app.extensions.sdk import http_request
        data = await http_request(
            self._http_client,
            "GET",
            f"https://api.example.com/data?since={last_sync}",
        )

        observations = []
        builder = self.create_observation_builder(integration)

        # ... parse data and build observations ...

        self.set_cursor(integration, "observations", "2024-02-01")
        return observations
```

Курсоры — это **строки**, а не JSONB: `get_cursor` / `set_cursor` / `clear_cursor` читают и буферизируют записи в `integration_sync_state`. Движок заполняет буфер экземпляра перед запуском и сбрасывает его в той же транзакции. Первый аргумент после интеграции — это замкнутый словарь потоков — `observations`, `documents`, `appointments`, `labs`, `telemetry` — а `key` задаёт под-курсор в области видимости провайдера, когда один поток несёт несколько upstream-ресурсов:

```python
stream = "observations"
key = "Condition"  # per-resource sub-cursor; omit for the stream's primary cursor
last_timestamp = self.get_cursor(integration, stream, key=key, default=0)
self.set_cursor(integration, stream, new_timestamp, key=key)  # kind="timestamp"
# Opaque tokens: kind="page_token" | "etag" | "commit" (commit JSON-encodes
# lists/dicts, so a "seen ids" set round-trips exactly).
```

## Обработчики вебхуков (опциональный push)

Для платформ, которые отправляют данные в Health Assistant, реализуйте `handle_webhook` и объявите возможность `inbound-webhook` (тип bridge). Система выделяет уникальный эндпоинт для каждого экземпляра пользователя:

`POST /api/v1/integrations/{domain}/webhook/{integration_id}`

HMAC-шлюз работает на **уровне маршрута**, и machine secrets обязательны; внутри обработчика вы формируете observations:

```python
    async def handle_webhook(self, integration: UserIntegration, payload: Any, request: Any = None) -> List[ObservationCreate]:

        await self.log_debug_payload(integration, "Incoming Webhook", payload)

        observations = []
        builder = self.create_observation_builder(integration)
        config = integration.user_config or {}

        if payload.get("type") == "heart_rate" and config.get("track_heart_rate"):
            obs = (
                builder
                .set_biomarker("8867-4", "Heart rate")
                .set_value(float(payload["value"]), "bpm", "{beats}/min")
                .build()
            )
            observations.append(obs)

        return observations
```

## Двусторонний API-прокси (opt-in, тип bridge)

Для интеграций, выступающих в роли моста для headless-клиентов (браузерное расширение, мобильное приложение), предоставьте полноценный двусторонний REST API вместо однонаправленного вебхука. Система создаёт wildcard-маршрут:

`[GET/POST/PUT] /api/v1/integrations/{domain}/api/{integration_id}/{path}`

Реализуйте `handle_api_request`:

```python
    async def handle_api_request(self, integration: UserIntegration, path: str, method: str, request: Any) -> Dict[str, Any]:

        if path == "status" and method == "GET":
            return {
                "status": "connected",
                "cursor": self.get_cursor(integration, "telemetry")
            }

        if path == "sync" and method == "POST":
            payload = await request.json()
            # ... process payload ...
            return {"success": True, "message": "Synced"}

        raise NotImplementedError("Path not supported")
```

**Схема-первый подход:** когда bridge API перерастает пару маршрутов, формализуйте его так, как это делает `health_assistant_bridge` — таблица маршрутов провайдера извлекается в машиночитаемую схему под-API (`backend/scripts/export_bridge_schema.py`, публикуется по адресу `GET /api/v1/integrations/{domain}/schema`), слои моделей клиентского SDK регенерируются из неё за CI-гейтом `--check` на дрейф, а один набор фикстур между SDK (сгенерированный из схемы) служит стеной соответствия. Таблица маршрутов, написанная вручную без схемы, — это баг дрейфа, а не упрощение.

## OAuth / SMART on FHIR (облачные интеграции)

Для интеграций, подключающихся через поток OAuth2 Authorization Code (серверы FHIR, Fitbit, Withings, Apple Health cloud и т. д.), SDK поставляется с переиспользуемым модулем аутентификации в `app/extensions/sdk/auth.py`:

- **PKCE** (`generate_pkce`, `generate_state`) — на основе stdlib, без дополнительных зависимостей.
- **SMART discovery** (`discover_smart`) — читает `/.well-known/smart-configuration`.
- **Dynamic Client Registration** (`register_client`, RFC 7591) — пользователь вводит *только URL сервера*; SDK автоматически регистрирует публичный клиент.
- **Обмен токеном + обновление** (`exchange_code`, `refresh_token`).
- **`OAuthTokenStore`** — хранит токены в `user_config["_oauth"]` с шифрованием Fernet; сохраняет метаданные подключения (`token_endpoint`, `revocation_endpoint`, `client_id`, `scope`, `patient`, `fhir_base_url`, `expires_at`), чтобы обновление и отзыв работали впоследствии.
- **`OAuthStateStore`** — кратковременный `state` + верификатор PKCE на базе Redis, одноразовое **атомарное** потребление через `GETDEL` (Redis ≥ 6.2) — без окна TOCTOU для дублирующихся колбэков.
- **`SmartOAuth`** — объединяет discovery → DCR → authorize → exchange, с обновлением при использовании (`get_live_token`), принудительным обновлением при гонке 401 (`force_refresh`) и отзывом токена при отключении на основе best-effort (`revoke`, RFC 7009). Если DCR объявлен, но не возвращает `client_id`, генерируется типизированная ошибка `auth` с указанием действия, вместо формирования некорректного URL авторизации.

Для провайдеров OAuth, не поддерживающих SMART, коннектор переопределяет `begin_oauth` / `complete_oauth` (маршруты платформы `/{domain}/oauth/start` + `/{domain}/oauth/callback`) и использует собственный клиент для токенового эндпоинта поверх защищённого транспорта — **коннектор Withings** (`app/extensions/builtin/withings/`) служит эталонным примером: запечатанный слот учётных данных `oauth2` содержит секрет клиента + пару токенов с поддерживаемыми колонками истечения срока, а провайдер обновляет их перед каждым pull, повторно запечатывая на месте (см. `INTEGRATIONS_FRAMEWORK.md` § Adding a data source).

Процесс подключения **отделён от модального окна конфигурации** — конфигурация создаёт экземпляр со статусом `PENDING`, затем отдельное действие Authorize выполняет полный цикл OAuth:

1. Поток конфигурации устанавливает `is_oauth = True`. `submit_config_flow` создаёт экземпляр со статусом `PENDING` **только если его `auth_mode` равен `smart`** — экземпляр без токена (`auth_mode == "none"`) пропускает OAuth и сразу переходит в `ACTIVE`.
2. Провайдер реализует `begin_oauth(integration, redirect_uri, extra_state=)` и `complete_oauth(integration, pending, code)`. Для SMART делегируйте в `SmartOAuth`.
3. Два универсальных маршрута (без кода для каждого домена):
   - `POST /{domain}/oauth/start` → discovery + DCR + URL авторизации.
   - `GET /{domain}/oauth/callback?state=&code=` (без аутентификации, защищён одноразовым `state`) → обмен + шифрование токенов → `ACTIVE` → 302 на landing SPA.
4. Фронтенд отображает баннер "Authorize" для экземпляров в статусе `PENDING`.

Для **входящих данных FHIR** (pull) используйте `sdk/fhir.py` — `fhir_search(http_client, base_url, resource_type, params, *, access_token=None)` (без токена, если `access_token` равен `None`) и `fhir_observation_to_create(fhir_obs, tenant_id=, patient_id=)` → `ObservationCreate`, привязанный к локальному пациенту. Мультикомпонентные наблюдения (артериальное давление, панели) и `note[]` сохраняются; множественные диапазоны в `referenceRange[]` сохраняются как канонический список FHIR.

Для **исходящих FHIR-данных** (push) используйте
`fhir_conditional_update(http_client, base_url, resource_type, body, *, search_params=, access_token=)`
— условное обновление FHIR через PUT. Возвращает `(status, response_body)`;
`412` возвращается (не выбрасывается), чтобы вызывающая сторона могла трактовать его как «пропущено».
Выбрасывает типизированную иерархию (`auth` / `rate-limited` / `protocol`) с
**диагностикой, распарсенной из OperationOutcome**, в сообщении
(`parse_operation_outcome(response_json)` извлекает первый
`issue[].diagnostics`). Используйте `fhir_create(...)` для простого POST (например,
удалённый Provenance после push).

```python
from app.extensions.sdk import BaseHealthProvider, SmartOAuth

class MyProvider(BaseHealthProvider):
    domain = "my_oauth_integration"

    async def setup(self, config: dict | None = None) -> None:
        await super().setup(config)
        self._smart = SmartOAuth(self._http_client)

    async def begin_oauth(self, integration, redirect_uri, *, extra_state=None):
        return await self._smart.begin_connect(
            integration.user_config["server_url"], redirect_uri,
            "Health Assistant", extra_state=extra_state,
        )

    async def complete_oauth(self, integration, pending, code):
        return await self._smart.complete_connect(integration, pending, code)
```

При использовании — обновление при обращении: `await provider.get_live_token(integration)`
возвращает действующий токен, предварительно обновив его, если срок истёк. Требуется `HA_DATA_KEY`
+ Redis. Референсная реализация:
`builtin/fhir_server/provider.py`.

## Уведомления (событийно-ориентированные, насыщенные, с действиями)

Провайдеры могут генерировать насыщенные событийно-ориентированные уведомления — оповещения о превышении пороговых значений,
промпты в стиле «человек в контуре», флаги аномалий, ежедневные сводки — переопределяя опциональные
хуки в `BaseHealthProvider` (объявите capability `notify`). Платформа
всегда генерирует **базовое** уведомление («синхронизировано N записей» / «ошибка
синхронизации»); события, создаваемые провайдером, поступают из `get_notifications`, который вызывается
после pull-синхронизации или вебхука, в результате которого сохранено ≥ 1 наблюдение (никогда при
пропущенных синхронизациях).

```python
    async def get_notifications(
        self,
        integration: UserIntegration,
        *,
        observations: List[ObservationCreate],
        context: Dict[str, Any],
    ) -> List[NotificationSpec]:
        """Inspect the just-persisted observations and return specs to emit.

        ``context`` carries ``sync_result``, ``patient_id``,
        ``integration_id`` / ``domain``. Default ``[]``. Never raise —
        swallow errors so one bad notification doesn't break the sync.
        """
        return []

    async def handle_notification_action(
        self,
        integration: UserIntegration,
        action_id: str,
        payload: Dict[str, Any],
    ) -> Dict[str, Any]:
        """Handle a clicked action button of ``type='post'``.
        Default: ``NotImplementedError``. Return an ``action_result(...)``
        dict; the frontend renders it like custom-action results."""
        raise NotImplementedError(...)
```

Конструктор `NotificationSpec`:

```python
from app.extensions.sdk import NotificationSpec
from app.extensions.sdk.display import kv_block, table_block

spec = (
    NotificationSpec.builder(
        title="Elevated heart rate detected",
        body="120 bpm observed (reference 60–100).",
        category="alert",        # any NotificationCategory value
        severity="warning",      # info | warning | critical
        type="INTEGRATION_EVENT",
    )
    .patient_id(integration.patient_id)
    .source_ref("biomarker_code", "8867-4")
    .add_link_action(
        "View trend",                       # navigate (relative URL → router)
        f"/patients/{pid}",                 # ← patient dashboard; see the deep-link gotcha
    )
    .add_post_action(
        "Acknowledge",                      # POST → handle_notification_action
        endpoint=f"/integrations/{self.domain}/notification-action/{iid}/ack",
        style="ghost",
    )
    .display_block(
        kv_block("Reading", {"value": 120, "unit": "bpm", "range": "60–100"})
    )
    .build()
)
```

| Метод билдера | Назначение |
|---|---|
| `body_text(s)` | Заменить текст тела |
| `patient_id(pid)` | Привязать контекст пациента (FHIR Communication автоматически создаётся для клинических категорий) |
| `payload_field(k, v)` / `source_ref(k, v)` | Добавить ключи в `payload` / `source_ref` (платформа автоматически подставляет `integration_id` + `provider`) |
| `add_link_action(label, url, *, style)` | Кнопка для перехода по URL приложения |
| `add_post_action(label, *, endpoint, style)` | Кнопка, отправляющая POST-запрос на `.../notification-action/{iid}/{action_id}` |
| `add_action(NotificationAction)` | Универсальный механизм |
| `display_block(block)` | Привязать блок `kv_block` / `list_block` / `table_block` / `json_block` / `text_block` / `code_block` |
| `targets([{kind, id}])` | Заменить целевую аудиторию по умолчанию «только владелец интеграции» (`PATIENT` / `DOCTOR` / `TENANT`) |
| `digest_key(key)` | Сгруппировать повторные события с одинаковым ключом в одно оповещение в пределах окна TTL (по умолчанию 6 ч, диапазон `[60s, 7d]`). Рекомендуется для всего, что может срабатывать при каждой синхронизации; формат `"{domain}:{type_id}:{scope}"` |

**Договорённость для кнопок действий** (фронтенд рендерит `payload.actions[]`):

| Поле | Тип | Примечания |
|---|---|---|
| `id` | string | Уникальный в рамках оповещения |
| `label` | string | Текст кнопки |
| `type` | `"link"` \| `"post"` | `link` → переход; `post` → POST на `endpoint` |
| `url` | string? | Обязателен для `type="link"`; относительный → react-router, абсолютный → новая вкладка |
| `endpoint` | string? | Обязателен для `type="post"`, всегда в формате `/integrations/{domain}/notification-action/{iid}/{action_id}` |
| `method` | string | По умолчанию `"POST"` |
| `style` | `"primary"` \| `"danger"` \| `"ghost"` \| `"default"` | Визуальный стиль |

**Подвох с deep-link:** маршрут детального просмотра биомаркера —
**`/biomarkers/details/<definition-UUID>`** — не привязан к пациенту, а
сегмент пути — это *идентификатор определения* биомаркера (UUID), а не код
LOINC. URL вида `/patients/{pid}/biomarkers/details/8867-4` вернёт 404, а
провайдеры не знают UUID определения на момент отправки. Ссылкайте на
**дашборд пациента** (`/patients/{pid}`) — `dev_dummy`
демонстрирует этот паттерн.

**Пользовательские настройки по типам (отключение).** Заявите типы
оповещений, которые вы отправляете, чтобы пользователи могли включать/выключать
их по отдельности (аналог каналов Android / категорий iOS):

```python
from app.extensions.sdk import NotificationTypeSpec

class MyProvider(BaseHealthProvider):
    def get_notification_types(self) -> list[NotificationTypeSpec]:
        return [
            NotificationTypeSpec(
                id="elevated_heart_rate",
                label="Elevated heart-rate alerts",
                description="Fires when a synced heart-rate reading exceeds 100 bpm.",
                category="alert",
                severity="warning",
                default_enabled=True,
                channels=("IN_APP", "PUSH"),  # advisory
            ),
        ]
```

Применяйте к рантайм-спецификациям `.type_id("elevated_heart_rate")`, чтобы связать их с объявлением. Фильтрация выполняется на стороне сервера в момент отправки; настройки хранятся в `user.settings["notifications.integration.{integration_id}.{type_id}"]` — ключируются по **инстансу**, а не по домену (два аккаунта Fitbit можно отключить по отдельности). Спецификации без `type_id` всегда проходят.

**Соглашение по умолчанию:** устанавливайте `default_enabled=True` для каждого типа. Пользователи отключают (opt OUT), а не включают (opt IN) — базовый уровень платформы уже является opt-in (capability gate), поэтому объявленный тип, отключённый по умолчанию, будет невидим. Оставляйте `default_enabled=False` только для действительно шумных типов.

Три слоя фильтрации комбинируются (все на стороне сервера): по источнику (`notifications.sources.INTEGRATION`), по каналу (`notifications.channels.PUSH`), по типу инстанса (`notifications.integration.{iid}.{type_id}`). Уведомление срабатывает только если проходит **все три**. Конвейер `emit()` автоматически проставляет подсказку `payload.preferences`, чтобы UI отображал встроенную кнопку «Отключить этот тип».

**Ограничение:** фильтр по типу опирается на настройки владельца интеграции. Получатели за пределами владельца (через `targets`) фильтруются только слоями по источнику + по каналу.

Рабочий пример: `builtin/dev_dummy/provider.py` объявляет **4 NotificationTypeSpec**, покрывающих все комбинации категории/серьёзности, помечает каждую отправляемую спецификацию её `type_id` и реализует `handle_notification_action`.

## Экспозиция инструментов (для чат-ассистента)

Объявите `chat-tools` + список `tools` (каждая запись с классом риска), затем реализуйте два метода:

```python
class MyProvider(BaseHealthProvider):
    domain = "my_integration"

    async def get_tools(self, integration: UserIntegration) -> List[Any]:
        # Return LangChain StructuredTool / @tool objects.
        # Swallow per-instance errors and return [] on failure.
        return [my_tool_1, my_tool_2]
```

Агрегатор инструментов платформы (`app/ai/tools/aggregator.py`) перебирает все активные расширения, чей манифест объявляет `chat-tools`, и объединяет результаты `get_tools()` со встроенными перед `llm.bind_tools()` — код платформы не ссылается на конкретную доменную область расширения. `INTEGRATION_MAX_TOOLS_PER_SESSION` (по умолчанию 20) ограничивает количество инструментов на ход чата. Классы риска и воронка подтверждения деструктивных действий описаны в материалах [Security](../../../../docs/dev/sdk/security-and-gotchas.md) + [Reference](../../../../docs/dev/sdk/reference.md).

## Пользовательские действия (сервисы)

Отображайте интерактивные кнопки на странице деталей инстанса:

```python
    def get_custom_actions(self) -> List[Dict[str, str]]:
        return [
            {"id": "reset_cursor", "label": "Reset Sync Cursor", "style": "warning"}
        ]

    async def execute_custom_action(self, integration: UserIntegration, action_id: str, **kwargs) -> Dict[str, Any]:
        if action_id == "reset_cursor":
            self.clear_cursor(integration, "observations")
            return {"message": "Cursor reset successfully!"} # Returns a Toast to the UI

        raise NotImplementedError(f"Action not supported.")
```

**Структурированные результаты (блоки отображения):** возвращайте `action_result(...)`
с массивом `results` из типизированных блоков — фронтенд рендерит их в
модальном окне; одиночный `{"message": "..."}` по-прежнему показывает только тост.

```python
from app.extensions.sdk import kv_block, list_block, table_block, code_block, action_result

async def execute_custom_action(self, integration, action_id, **kwargs):
    if action_id == "list_tools":
        tools = await self._list_tools(integration)
        return action_result(
            message=f"Discovered {len(tools)} tool(s).",
            results=[
                kv_block("Summary", {"Total": len(tools), "Transport": "stdio"}),
                table_block("Tools", ["Name", "Description"],
                            [[t.name, t.description] for t in tools]),
            ],
        )
```

Доступные конструкторы (из `app.extensions.sdk`, полный API в
`app/extensions/sdk/display.py`): `kv_block`, `list_block`, `table_block`,
`json_block`, `text_block`, `code_block`, `action_result`.

**Входные данные:** эндпоинт действия принимает необязательное JSON-тело,
которое раскладывается в kwargs для `execute_custom_action` (напр. `{"query": "smith"}` →
`kwargs.get("query")`). Действия без входных данных не отправляют тело. **Модальные окна:**
запись действия может объявлять `"modal": "<kind>"` — текущий встроенный вид
— `"patient_picker"` (поток **Find Patient** в `fhir_server`, чьё действие
предоставляет под-действия `find_patient` / `select_patient`).

## Типизированные ошибки (модель хартии)

Ошибки — это `ExtensionError` — один закрытый enum из 15 кодов + ограниченный detail
(500 символов) + закрытый под-словарь `retryable`. Движок маршрутизирует:

- `auth` — переключает инстанс в ERROR (подсказка о переподключении). Автоматически
  возникает в HTTP-хелперах SDK при 401/403 и при OAuth-подобных 4xx
  (поле `error` по RFC 6749 §5.2).
- `rate-limited` — корректно пропускает текущий цикл синхронизации; исчерпание
  повторов 429 автоматически порождает его. Несёт `retry_after_seconds`
  (из последнего увиденного `Retry-After`, как в формате целых секунд, так и в формате
  HTTP-date по RFC 7231); при установке воркер записывает ключ Redis cooldown
  `sync_cooldown:{integration_id}` с TTL, ограниченным `[60s, 1h]`, чтобы
  60-секундный тик не повторил наплыв на закрытое окно. Корректно
  деградирует при недоступности Redis.
- `invalid` — конфигурация некорректна, и пользователю необходимо
  **перенастроить** (некорректное SMART-открытие, отказ DCR, секретный
  ключ, не способный расшифровать сохранённое значение) — отличается от `auth`
  (переподключение) и `protocol` (некорректный payload от upstream).
- `net-denied` — защита от SSRF; невоспроизводимый класс конфигурации: логируется,
  инстанс остаётся ACTIVE (историческая семантика SSRFBlock, сохранена).

Явно порождайте, когда нужно дать движку инструкцию:

```python
from app.extensions.sdk import ExtensionError

raise ExtensionError(
    "rate-limited",
    "Upstream throttled us",
    retry_after_seconds=120,
)
```

## Шифрование секретов (при хранении)

Интеграции с полями секретных конфигураций объявляют их через
`get_secret_fields()` + метки `x-secret`. SDK обрабатывает остальное:

- **При сохранении:** `submit_config_flow` → `config_flow.prepare_for_storage()`
  → шифрует секретные поля с помощью Fernet (`HA_DATA_KEY`) и id
  владелицы-инстанса как `context` шифра — та же привязка к строке,
  которую используют платформенные machine secrets, поэтому шифртекст,
  скопированный в другой инстанс, не расшифровывается (аудит 2026-10-18 F21).
- **При чтении:** `get_integration_details` → `prepare_for_read()` → маскирует
  секретные поля как `"***"`; ни один путь чтения не расшифровывает секрет.
- **При использовании:** провайдер вызывает
  `config_flow.decrypt_for_use(..., context=str(integration.id))` или
  `decrypt_fields(..., context=str(integration.id))` для получения открытого текста.

Шифр не является локальным для SDK: `app.extensions.sdk.secrets` реэкспортирует
`SecretCipher` из общего пакета `neuronection-auth-kit`
(`nx_auth.atrest`) — та же проверенная реализация at-rest для всех
ассистентов Neuronection, закреплённая по git SHA. Формат шифртекста
(обёртки `{"_encrypted": ..., "_kid": ...}`, кольцо ротации, привязка
context) не изменён.

Нет кода, специфичного для домена, в эндпоинте. Задайте `HA_DATA_KEY` в `.env`
(ключ Fernet, base64, 32 байта):

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Если ключ отсутствует, сохранение конфигурации с секретными полями завершается
ошибкой 400 — открытые тексты секретов никогда не сохраняются.

**Платформенные machine secrets:** когда провайдер реализует
`handle_webhook` / `handle_api_request`, создание инстанса автоматически
генерирует `webhook_secret` / `api_secret` (`secrets.token_urlsafe(32)`),
сохраняет их как привязанные к context зашифрованные обёртки внутри
`user_config` и возвращает открытые тексты **один раз** в ответе config-flow.
Отправители и клиенты должны подписывать ими; неподписанный machine-трафик
отклоняется.

**Ротация ключей** (безотказная): задайте `HA_DATA_KEY` — новый ключ, а
`HA_DATA_KEY_PREVIOUS` — старый (через запятую для нескольких). Новые значения
шифруются новым ключом; существующий шифртекст расшифровывается любым из них.
Каждое зашифрованное значение несёт короткий отпечаток `_kid`, чтобы миграция
ротации могла найти строки, требующие повторного шифрования. Аргумент `context`
(обычно id интеграции) привязывает шифртекст к его строке, чтобы его нельзя
было скопировать в другое место в multi-тенант JSONB. Полный runbook —
включая шлюз потери данных (удаляйте ключ из
`HA_DATA_KEY_PREVIOUS` только после того, как перепись по `_kid` покажет
нулевое количество оставшихся значений, запечатанных под ним) — находится в
`docs/atrest.md` кита.

## Отладка payload

Расшифруйте недокументированный сторонний API или вебхук, сбрасывая сырые
payload в выделенную отладочную БД, доступную в Debug Console UI интеграции.
Платформа предоставляет переключатель **Debug Mode OFF/ON** для каждого
подключённого инстанса — код настроек не требуется:

```python
# Automatically checks integration.is_debug_enabled before saving
await self.log_debug_payload(integration, "API Response", raw_json_data)
```

## Клинические события и осмотры (write hooks)

Провайдеры, синхронизирующие лонгитюдные данные — госпитализации, хронические заболевания, беременности (клинические события) или лабораторные визиты, назначения на визуализацию, визиты в больницу (осмотры) — забирают эти записи вместе с наблюдениями через два опциональных хука. Движок разрешает актёра в контексте сервиса от имени владельца интеграции, валидирует и записывает каждую запись через канонический сервис (`clinical_event_service.create_event` / `examination_service.create_examination`) и дедуплицирует между синхронизациями, когда провайдер задаёт стабильный id upstream.

```python
class MyProvider(BaseHealthProvider):
    domain = "my_ehr"

    # --- Clinical events (FHIR Condition / EpisodeOfCare) ---

    async def pull_clinical_events(
        self, integration: UserIntegration
    ) -> List[ClinicalEventCreate]:
        # Set external_id on each payload to the upstream's stable
        # encounter/episode id so the engine dedups across syncs.
        ...

    # --- Examinations (FHIR Encounter) ---

    async def pull_examinations(
        self, integration: UserIntegration
    ) -> List[ExaminationCreate]:
        ...
```

Оба `ClinicalEventCreate` и `ExaminationCreate` реэкспортируются из `app.extensions.sdk`.

**Контракт дедупликации (задайте `external_id`):** движок ищет существующую запись по `(tenant_id, patient_id, source_integration_id, external_id)` и возвращает её как есть при совпадении; частичный уникальный индекс на уровне БД перехватывает гонку SELECT→INSERT, чтобы параллельные синхронизации не могли дважды вставить запись. `external_id` — ответственность провайдера (стабильный id upstream); `source_integration_id` **не** входит в схему payload — движок всегда подставляет его сам, поэтому провайдеры не могут подделать источник.

Для осмотров сервис также выполняет эвристическую дедупликацию UI (дата + категория + заметки) для интерактивных пользователей, но этот путь полностью обходится для записей, пришедших из интеграции — осмотр, созданный через интеграцию, не может случайно совпасть с нерелевантной строкой UI.

**Что делает движок для каждой записи:**

1. Разрешает `TokenData` в контексте сервиса от имени владельца интеграции (`app/services/integration/integration_actor.py`) — интеграция наследует тенант, роль и user_id своего владельца: тот же RBAC, тот же источник аудита, то же ограничение по тенанту, что и у интерактивного запроса UI. Служебная учётная запись «integration user» не создаётся.
2. Вызывает канонический сервис записи (валидация пациента, разрешение текста категории → концепт, дедупликация, построение ORM, связывание врача/категории, колонки аудита, commit).
3. Логирует ошибки по каждой записи без прерывания синхронизации.

`records_synced` в `IntegrationSyncLog` включает наблюдения плюс полученные события/осмотры.

| Сценарий | Хук |
|---|---|
| Лабораторная интеграция, группирующая результаты биомаркеров под одной лабораторной панелью | `pull_examinations` |
| Госпитальная EHR, синхронизирующая записи о госпитализации / выписке / визите | `pull_examinations` |
| Отслеживание хронических состояний (текущая беременность, хроническая боль) | `pull_clinical_events` |
| Госпитальная EHR, синхронизирующая problem list (Conditions) | `pull_clinical_events` |
| Носимые устройства, получающие телеметрию ЧСС / шагов | ни один — возвращайте `ObservationCreate` из `pull_data` |

Два хука независимы. Референсная реализация: `_process_and_save_sync_data` bridge-провайдера собирает payload'ы `ExaminationCreate` и вызывает `examination_service.create_examination` напрямую из своего two-way API-хендлера; та же форма вызова применяется внутри `run_sync`.

## Предложения каталога (автоприменение)

Провайдеры, обнаруживающие новые записи каталога на стороне источника — интеграция с носимыми устройствами, добавляющая метрику «Sleep Quality Score», интеграция с больницей, знающая сопоставление disease↔biomarker — передают их через хук catalog-proposal. Движок **автоматически применяет** каждое предложение через канонический путь записи в каталог (`catalog_proposal_service.apply_proposal`).

```python
from app.extensions.sdk import (
    BaseHealthProvider, CatalogProposal,
    biomarker_proposal, medication_proposal,
    concept_proposal, edge_proposal,
)

class MyProvider(BaseHealthProvider):
    domain = "wearable_sync"

    async def pull_catalog_proposals(
        self, integration: UserIntegration
    ) -> List[CatalogProposal]:
        # Inspect what was just pulled (or re-derive from your own state),
        # return one CatalogProposal per catalog entry to contribute.
        return [
            biomarker_proposal(
                name="Sleep Quality Score",
                slug="sleep-quality-score",
                category="Sleep",
                coding_system="custom",
                code="HKSleepQualityScore",
                is_telemetry=False,
                reference_range_min=0.0,
                reference_range_max=100.0,
                confidence=0.8,
                rationale="Observed recurring HKSleepQuality codes upstream",
            ),
        ]
```

`CatalogProposal` — это спецификация Pydantic с дискриминатором `kind` (`"biomarker"` / `"medication"` / `"concept"` / `"edge"`) и словарём `payload`; четыре типизированных конструктора формируют его без ручного написания словаря.

| `kind` | Поля payload |
|---|---|
| `biomarker` | `name`, `slug` (необязательное — выводится из name), `category`, `coding_system`, `code`, `preferred_unit_symbol`, `reference_range_min/max`, `aliases`, `info`, `is_telemetry` |
| `medication` | `name`, `description`, `indications`, `dosage_info`, `contraindications`, `side_effects` |
| `concept` | `slug`, `name`, `kind` (значение `ConceptKind`, например `"disease"` / `"body_system"`), `description`, `coding_system`, `code`, `aliases` |
| `edge` | `src_type`/`src_id`/`dst_type`/`dst_id`/`relation` (значения enum), необязательные `properties` + `evidence` |

**Provenance**, проставляемое движком: `created_by` = пользователь-владелец; `scope` / `tenant_id` из роли актора (USER → scope USER, ADMIN → TENANT, SYSTEM_ADMIN → SYSTEM); `ConceptProvenance.INTEGRATION` в `ConceptEdge.source`; `meta_data["_provenance"] = "integration"` в `BiomarkerDefinition` (без выделенной колонки).

**Идемпотентность** — повторное применение является no-op: `biomarker` по `slug` (глобально уникален), `medication` по `(tenant_id, name)`, `concept` по `slug`, `edge` по `(src_type, src_id, dst_type, dst_id, relation)`. Просто продолжайте отправлять; движок дедуплицирует.

**Лимит на синхронизацию** — `INTEGRATION_MAX_PROPOSALS_PER_SYNC = 50`; избыток отбрасывается с предупреждением (на уровне модуля на текущий момент; вынос в env-переменную в планах). **Порядок важен для рёбер** — `create_edge` проверяет, что концепции-источник и концепция-назначение существуют, поэтому концепция, которую вы предлагаете, должна идти **до** рёбер, ссылающихся на неё, в возвращаемом списке. **Ограничение по роли** — запись concept/edge требует роли ADMIN или выше; владелец с ролью USER всё ещё может вносить биомаркеры и препараты, но предложения concept/edge будут отклонены (движок логирует и пропускает).

## Предложения HITL (человек в контуре)

Очередь инфраструктурных предложений — это аналог автоприменяемого хука с участием человека в контуре: те же формы payload, тот же путь записи — но вместо автоприменения платформа **ставит в очередь на проверку человеком**, и только одобрение запускает каноническую запись. Используйте автоприменение для записей, в которых вы уверены (известный код LOINC, которого нет в локальном каталоге); используйте этот механизм для записей, требующих человеческого суждения (новый биомаркер, сопоставленный с существующим классом, типизированное ребро концепции, выведенное из данных upstream).

```python
from app.extensions.sdk import (
    BaseHealthProvider,
    biomarker_hitl_proposal, medication_hitl_proposal,
    concept_hitl_proposal, edge_hitl_proposal,
    ProposalOutcome,
)

class MyProvider(BaseHealthProvider):
    domain = "hospital_ehr"

    async def pull_hitl_proposals(
        self, integration: UserIntegration
    ) -> List[IntegrationProposalSpec]:
        # Inspect upstream, propose mappings the user should review.
        return [
            biomarker_hitl_proposal(
                title="Define Biomarker: Apo-B",
                name="Apolipoprotein B",
                slug="apo-b",
                category="Lipids",
                confidence=0.7,
                rationale="Upstream lab reports Apo-B but local catalog lacks it",
            ),
        ]

    async def handle_proposal_resolution(
        self,
        integration: UserIntegration,
        proposal_id: UUID,
        outcome: ProposalOutcome,
    ) -> None:
        # Optional: react when the user resolves a proposal. Advance a
        # cursor so you don't re-propose, log audit, suppress duplicates.
        # Default is a no-op; safe to leave unimplemented.
        if outcome.error is None:
            self.set_cursor(
                integration, "observations", str(proposal_id),
                key="last_approved_proposal", kind="commit",
            )
```

`IntegrationProposalSpec` использует дискриминатор `proposal_type` — **kind id** из контракта типов предложений семейства (`contracts/hitl-proposal-kinds.json`):

| Kind | Writes | Server-side resolver |
|---|---|---|
| `create_event` | клиническое событие пациента | `clinical_event_service.create_event` |
| `create_examination` | осмотр пациента | `examination_service.create_examination` |
| `add_medication` | назначение препарата пациенту | `medication_service.add_patient_medication` |
| `add_biomarker_to_examination` | Observation пациента | `fhir_service.create_observation` |
| `create_biomarker_definition` | биомаркер каталога | `catalog_proposal_service.apply_proposal` |
| `create_medication_definition` | препарат каталога | `catalog_proposal_service.apply_proposal` |
| `create_concept` | концепция каталога | `catalog_proposal_service.apply_proposal` |
| `create_edge` | ребро каталога | `catalog_proposal_service.apply_proposal` |

Только чат-типы (`add_allergy`, `create_allergy_definition`,
`generate_anatomy_graph`, `ask_user`) имеют статус `client_committed` / `record_only`:
UI уже выполнил запись через канонический эндпоинт, поэтому серверного
пути применения для расширения, чтобы вызвать их, не существует.

Спецификация записи пациента должна содержать область видимости пациента — передайте `patient_id=` в спецификации (строке предложения) или `patient_id` внутри `proposed_payload`. Payload, указывающий *другого* пациента, чем строка предложения, отклоняется до любой записи.

**Одна таблица, версионируемые payload'ы.** Каждая спецификация сохраняется как строка в `proposals` (`source='extension'`, `source_ref` = идентификатор вашей инстанции) — та же таблица, которую используют карточки чата. Документ карточки — это `payload` (`{title, context, proposed_payload}`) с `payload_schema_version`; `kind_id` указывает на сидированный справочник `proposal_kinds` (сидируется при запуске из контракта, поэтому новый kind — это запись в контракте плюс строка, а не миграция); `dedup_key` уникален в рамках **тенанта**.

**Машина состояний.** Закрытый жизненный цикл:
`proposed | approved | rejected | applied | failed | expired | superseded`:

```
proposed ──approve──▶ approved ──apply ok──▶ applied
   │                      └────apply error──▶ failed
   ├──reject/cancel──▶ rejected
   ├──expiry sweep───▶ expired
   └──superseded─────▶ superseded
```

`approve` валидирует (возможно, отредактированный пользователем) payload по контрактной схеме kind **до любой записи** (вывод модели/пользователя считается ненадёжным), затем запускает резолвер. Статус `failed` сохраняет строку для повторного рассмотрения. Резолвинг **идемпотентен**: повторное выполнение зафиксированного результата возвращает сохранённый результат (200) — повторное одобрение применённого предложения никогда не пишет дважды. *Другое* решение для терминальной строки (или superseded) — `409`. Обход по истечению срока закрывает устаревшие ожидающие предложения каждые 15 минут.

**Дедупликация:** `dedup_key = sha256(canonical_json({"kind": proposal_type, "payload": proposed_payload}))` в рамках тенанта. Повторная отправка той же спецификации — no-op — даже после принятия решения движок не спамит входящие повторно. Провайдеры, желающие более строгую семантику «не предлагать повторно», продвигают собственный курсор в `handle_proposal_resolution`.

**Эндпоинты резолвера:**

| Route | Auth | Назначение |
|---|---|---|
| `GET /api/v1/integrations/instance/{id}/proposals?status=&limit=&offset=` | user (владелец) | Список предложений |
| `GET /api/v1/integrations/instance/{id}/proposals/{proposal_id}` | user (владелец) | Получить одно |
| `POST /api/v1/integrations/instance/{id}/proposals/{proposal_id}/resolve` | ADMIN+ для `approve`; USER может `reject`/`cancel` | Резолвинг |

Тело запроса резолвинга:
`{action: "approve"|"reject"|"cancel", payload?: Dict, note?: str}` — необязательный `payload` переопределяет объявленный `proposed_payload` при approve.
Ответ: `status`, `payload`, `final_payload`, `resolution_trace`,
`applied_entity_id` (при успешном approve), `error` (при `failed`).

**Лимит на синхронизацию + уведомление:**
`INTEGRATION_MAX_HITL_PROPOSALS_PER_SYNC = 20`. Для каждой *нововставленной*
строки движок отправляет уведомление `INTEGRATION / HITL_TASK / hitl / warning`
с кнопкой действия для перехода к представлению предложений.
**Роль USER может просматривать список и детали, но не одобрять** (запись в каталог требует
ADMIN+) — 403, чтобы UI мог скрыть кнопки.

## Получение документов

Провайдеры, способные доставлять байты документов из upstream — отсканированные
лабораторные отчёты, PDF по факсу в email, распечатки ЭКГ — передают их в
конвейер извлечения OCR + LLM через documents hook (объявите data class
`document`):

```python
from app.extensions.sdk import BaseHealthProvider, DocumentPull

class MyProvider(BaseHealthProvider):
    domain = "hospital_portal"

    async def pull_documents(
        self, integration: UserIntegration
    ) -> List[DocumentPull]:
        # Fetch the bytes yourself (HTTP download, base64 decode, ...).
        # The platform ingests whatever bytes you return.
        reports = await self._fetch_recent_reports(integration)
        return [
            DocumentPull(
                filename=report.filename,
                content=report.pdf_bytes,
                content_type="application/pdf",
                examination_external_id=report.encounter_id,
                category_concept_slug="lab-report",
                external_id=report.accession_number,  # upstream stable id — enables DB-layer dedup
                include_in_extraction=True,
            )
            for report in reports
        ]
```

Поля `DocumentPull`: `filename` (белый список медицинских типов — PDF, изображения, DICOM, обычный текст), `content` (сырые байты), `content_type` (справочное), `examination_external_id` (связь с осмотром, полученным в *том же* цикле синхронизации — при отсутствии связь не создаётся, документ создаётся без привязки), `category_concept_slug` (решается в концепт каталога; при отсутствии — не критично), `external_id` (стабильный идентификатор источника — дедупликация на уровне БД) и `include_in_extraction` (по умолчанию `True` — запускает задачу Celery для OCR + LLM).

**Что делает движок:** проверка лимитов (`INTEGRATION_MAX_DOCS_PER_SYNC = 20` элементов, `INTEGRATION_MAX_DOC_BYTES_PER_SYNC = 50 MiB` суммарно — отброшенные элементы логируют предупреждение), разрешение осмотра и категории, затем `document_service.ingest_document_bytes` — **тот же канонический путь приёма, что и эндпоинт загрузки в UI** (`HA_UPLOAD_DIR/<tenant_id>/`, `owner_id` = пользователь, которому принадлежит интеграция, диспетчеризация OCR по возможности). Документ, полученный через интеграцию, в UI неотличим от загруженного пользователем; происхождение сохраняется в записи (`source_integration_id` + `external_id`, отображается в FHIR-проекции через `meta.tag[]`, система `urn:health-assistant:document-provenance`).

**Идемпотентность:** `DocumentModel` содержит колонки происхождения + частичный уникальный индекс `uq_document_integration_dedup` — при установленном `external_id` повторное получение является no-op (нет дублирующей записи файла, нет повторного OCR). При отсутствии стабильного идентификатора источника используйте дедупликацию по курсору:

```python
async def pull_documents(self, integration):
    last_pull = self.get_cursor(integration, "documents")
    new_docs = await self._fetch_docs_since(last_pull)
    if new_docs:
        self.set_cursor(
            integration, "documents", new_docs[-1].fetched_at.isoformat()
        )
    return new_docs
```

**Хранение и размер:** только локальный диск (`HA_UPLOAD_DIR`); провайдер, возвращающий 100 МБ PDF в одной партии, удерживает их все в памяти — лимит 50 MiB на синхронизацию смягчает худший случай; разбивайте крупные документы на несколько синхронизаций. Белый список расширений: `.pdf`, PNG/JPG/BMP/WebP/TIFF/GIF, `.dcm`, `.txt`, `.md` — остальные вызывают `HTTPException(400)`.

## Медикаменты, аллергии и иммунизации

Аналогично write-хукам для ресурсов лечения на уровне пациента. Провайдер, способный получить `MedicationStatement` / `MedicationRequest`, `AllergyIntolerance` или `Immunization`, переопределяет соответствующие pull-хуки; движок записывает через канонические сервисы (`medication_service.add_patient_medication`, `allergy_service.add_patient_allergy`, `vaccine_service.add_patient_immunization`).

```python
from app.extensions.sdk import (
    BaseHealthProvider, MedicationRecordCreate, AllergyIntoleranceCreate,
    PatientImmunizationCreate,
)

class MyEhrProvider(BaseHealthProvider):
    domain = "my_ehr"

    async def pull_medications(self, integration) -> List[MedicationRecordCreate]: ...

    async def pull_allergies(self, integration) -> List[AllergyIntoleranceCreate]: ...

    async def pull_immunizations(self, integration) -> List[PatientImmunizationCreate]: ...
```

**Дедупликация:** аналогично контракту событий/осмотров — установите `external_id` в стабильный идентификатор источника; движжок проставляет `source_integration_id`; частичный уникальный индекс перехватывает гонки, а повторная синхронизация является no-op.

**Назначение препарата:** `MedicationRecordCreate.intent` различает единственную строку `fhir_medications`: `statement` (значение по умолчанию, из `MedicationStatement`) или `order` (из `MedicationRequest`) — каждое значение проецируется обратно в соответствующий FHIR-ресурс на R4-фасаде. Укажите его явно при импорте запроса.

## Проверка подписи вебхука (переиспользуемые помощники)

Платформа выделяет два машинных маршрута на инстанс — приёмник вебхука и wildcard-прокси двунаправленного API. **Секреты HMAC обязательны**: каждый инстанс с поддержкой вебхука/API автоматически получает уникальный секрет при создании (зашифрован Fernet с привязкой контекста к идентификатору инстанса, отображается **один раз** в ответе потока конфигурации — аналогично OAuth client secret). UUID интеграции — это идентификатор, а не учётные данные; инстансы без секрета отклоняются с кодом 401 на обоих маршрутах. Размер тела запроса ограничен 40 МиБ.

Алгоритм вынесен в один переиспользуемый модуль SDK —
`app.extensions.sdk.webhook_security` (три чистые функции, только stdlib,
без импортов `app.*` — SDK не должен зависеть от бэкенда):

```python
from app.extensions.sdk import (
    verify_hmac_signature,
    verify_canonical_signature,
    verify_stripe_signature,
    get_signature_header,
    DEFAULT_WEBHOOK_SIGNATURE_HEADERS,
    STRIPE_SIGNATURE_HEADERS,
)
```

| Функция | Назначение |
|---|---|
| `verify_hmac_signature(secret, raw_body, provided_signature, *, accepted_prefixes=("sha256=", "sha256:"))` | HMAC-SHA256 от `raw_body` в постоянном времени. Удаляет стандартные префиксы GitHub/Slack. Возвращает `False` для пустых или не-ASCII входных данных. **Нет защиты от повторного воспроизведения**. |
| `verify_stripe_signature(secret, payload, header_value, *, tolerance=300)` | Разбирает заголовок Stripe `t=<epoch>,v1=<hex>`, включает метку времени в MAC, проверяет окно допустимого рассогласования ±`tolerance` — вариант с защитой от повторного воспроизведения. |
| `verify_canonical_signature(secret, method, path, raw_body, provided_signature, *, provided_timestamp=None, max_skew_seconds=300)` | HMAC-SHA256 в постоянном времени от `METHOD\n<path>\n[<timestamp>\n]<raw_body>`. Если `provided_timestamp` задан, метка времени включается в подписываемый payload (защита от повторного воспроизведения), а рассогласование сверх `max_skew_seconds` отклоняется. Используется двунаправленным API-прокси (`api_secret`) и маршрутом вебхука, когда отправитель передаёт `X-Webhook-Timestamp`. **Принудительное применение на уровне маршрута:** API-прокси требует `X-Api-Timestamp` (401 без него) и подписывает полный `path?query`, чтобы параметры запроса были защищены от подмены. |
| `get_signature_header(headers, *, names=...)` | Поиск без учёта регистра по стандартным именам (`X-Webhook-Signature`, `X-Webhook-Signature-256`, `X-Hub-Signature-256`); провайдеры со своим соглашением (например, `X-DevDummy-Signature` у dev_dummy) передают `names=` явно. |

Пример на стороне провайдера:

```python
from app.extensions.sdk import verify_hmac_signature, get_signature_header
from app.extensions.sdk import ExtensionError

async def handle_webhook(self, integration, payload, request=None):
    secret = self._resolve_webhook_secret(integration)  # decrypt user_config["webhook_secret"]
    if secret:
        signature = get_signature_header(
            request.headers, names=("X-MyService-Signature",),
        )
        if not signature:
            raise ExtensionError("protocol", "Missing signature header.")
        body = await request.body()
        if not verify_hmac_signature(secret, body, signature):
            raise ExtensionError("protocol", "Invalid signature.")
    # ... build observations from payload ...
```

Верификаторы на уровне эндпоинтов платформы — это тонкие обёртки над теми же функциями SDK: провайдеры, маршрут вебхука и маршрут API-прокси используют одну каноническую реализацию.

**Другие схемы:** `accepted_prefixes` покрывает префиксный HMAC в стиле GitHub/Slack/Stripe. AWS SigV4 (канонизация на уровне запроса) и асимметричные схемы (JWS) не предоставляются — реализуйте их inline в вашем провайдере, если ваш upstream этого требует.

## Формирование FHIR-наблюдений

Используйте `ObservationBuilder` для преобразования сырых данных сторонних источников в объекты, соответствующие FHIR.

### Поддерживаемые системы кодирования

`set_biomarker()` по умолчанию использует LOINC; при необходимости укажите явно:

* **`CodingSystem.LOINC`** (по умолчанию) — стандартные лабораторные клинические измерения и стандартные показатели жизненных функций.
* **`CodingSystem.SNOMED`** — клинические термины и находки.
* **`CodingSystem.CUSTOM`** — **критически важно для носимых устройств/IoT**: проприетарные идентификаторы upstream (например, `HKQuantityTypeIdentifierStepCount` от Apple, внутренние ключи метрик Garmin), чтобы они никогда не конфликтовали с реальным клиническим кодом.

```python
builder = self.create_observation_builder(integration)

obs = (
    builder
    .set_biomarker("8867-4", "Heart rate") # Defaults to LOINC code
    .set_value(72.0, "bpm", "{beats}/min")
    .set_reference_range(low=60, high=100)
    .set_effective_date(timestamp_obj) # Defaults to now() if omitted
    .build()
)

# For proprietary codes (e.g., Apple HealthKit keys):
from app.models.enums import CodingSystem

obs_custom = (
    builder
    .set_biomarker("HKQuantityTypeIdentifierStepCount", "Step Count", coding_system=CodingSystem.CUSTOM)
    .set_value(5000, "steps", "{steps}")
    .build()
)
```

> **Вы не взаимодействуете с TimescaleDB.** Возвращайте объекты `ObservationCreate` для всех данных. Ядро синхронизации проверяет флаг `is_telemetry` в соответствующем Biomarker Definition — `true` направляет наблюдение в гипертаблицу `telemetry_data`, всё остальное сохраняется как стандартное FHIR-наблюдение.

### Категориальные / строковые значения (`set_value_string`)

FHIR R4 §3.1.1 допускает ровно одно `value[x]` на наблюдение, поэтому `set_value` (числовое → `valueQuantity`) и `set_value_string` (категориальное → `valueString`) являются **взаимоисключающими**: последний вызванный сеттер побеждает, другой слот очищается. Для категориальных наблюдений билдер оставляет `raw_value` / `normalized_value` / `relative_score` не заданными — downstream-аналитика не должна строить строковое значение на числовой оси.

```python
obs_categorical = (
    builder
    .set_biomarker("94500-6", "SARS-CoV-2 PCR", coding_system=CodingSystem.LOINC)
    .set_value_string("POSITIVE")    # emits valueString, omits valueQuantity
    .set_effective_date(timestamp_obj)
    .build()
)
```

> **STATE-биомаркеры:** если у сопоставленного биомаркера `value_type=state`,
> используйте `set_value_codeable_concept(code, system, display?)` —
> жёсткий валидатор отклоняет `value_string` для STATE-биомаркеров; принимается
> только `valueCodeableConcept` с coding из набора `allowed_states`
> данного биомаркера. См. `docs/STATE_BIOMARKERS.md`.

```python
obs_state = (
    builder
    .set_biomarker("94500-6", "SARS-CoV-2 PCR", coding_system=CodingSystem.LOINC)
    .set_value_codeable_concept(
        code="POS",
        system="http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
        display="Positive",
    )
    .set_effective_date(timestamp_obj)
    .build()
)
```

## Включение вашей интеграции

Новые интеграции включены по умолчанию (профиль хоста, курируемый администратором),
но SYSTEM_ADMIN может явно отключить/включить их. Через административные эндпоинты
(`POST /api/v1/integrations/admin/{domain}/enable|disable`) — или, исторически,
напрямую через SQL на деплое:

```sql
INSERT INTO system_integrations (domain, is_enabled)
VALUES ('notify', true)
ON CONFLICT (domain) DO UPDATE SET is_enabled = true;
```
