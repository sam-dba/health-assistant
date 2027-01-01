> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/sdk/examples-and-use-cases.md`](../../../../docs/dev/sdk/examples-and-use-cases.md) · Полный реестр ревизии: [Ревизия русских документов](../../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **100,0%**).

# Примеры и сценарии использования

Пять рецептов, каждый с четырёхчастной структурой: **когда использовать**, **когда НЕ использовать**, **полный код** (запускается как есть), **на что обратить внимание**.
Референсные реализации — это встроенные расширения; транскрипт
[Quickstart](../../../../docs/dev/sdk/quickstart.md) демонстрирует поверхность dev-dummy вживую.

## Рецепт 1 — dev-dummy: полный обход поверхности

### Когда использовать

Вы изучаете SDK или собираетесь включить семейство возможностей
(уведомления, write hooks, документы, инструменты) и хотите увидеть все
движущиеся части, связанные вместе, прежде чем писать собственный провайдер.

### Когда НЕ использовать

Любая реальная интеграция: dev-dummy синтезирует данные (случайные
значения, фейковое настроение, шаблонный демо-отчёт) и существует
исключительно как полигон контрактного тестирования. Форкайте его ради
*структуры*, но никогда не запускайте в production. Не копируйте его
переключатели «id возвращает `[]` до `X`» как модель разрешений.

### Полный код

Кода писать не нужно — он уже поставляется. Обход (всё запускается):

```bash
# 1. Connect (the quickstart §5 does this over curl; here's the UI path):
#    Patients → <patient> → Integrations → Developer Dummy Data.
#    Pick a name, sync interval, and the capability toggles:

{
  "generate_heart_rate": true,     # telemetry observations
  "generate_blood_pressure": true, # FHIR observations (two-component)
  "generate_weight": true,         # FHIR observation
  "generate_mood": true,           # categorical observation (set_value_string)
  "enable_clinical_events": true,  # one flu-episode demo event, dedup-keyed
  "enable_examinations": true,     # one annual-checkup demo exam
  "enable_catalog_proposals": true,# auto-applies the sleep-quality biomarker
  "enable_hitl_proposals": true,   # queues the stress-index concept for review
  "enable_documents": true         # one text "lab report" once per instance
}

# 2. Hit "Sync now" (POST /api/v1/integrations/instance/{id}/sync).
#    Observed unit transcript (§ quickstart): 5 pulled → 5 synced:
#    4 FHIR observations + 1 telemetry row (heart rate), the exam,
#    the clinical event, the document, the auto-applied biomarker
#    proposal, and one queued HITL concept proposal. Notifications fire
#    whenever thresholds breach (HR > 100, BP ≥ 130/85, glitch > 200).

# 3. "Show Status" custom action prints the live cursor + capability list;
#    "Reset Sync Cursor" clears the sync-state cursor row so history repeats.
```

Цикл уведомлений, который он демонстрирует: четыре
объявления `NotificationTypeSpec`, покрывающие все комбинации
категории/серьёзности, каждое выпущенное spec помечено своим `type_id`,
кнопки POST-действий маршрутизируются через `handle_notification_action`,
и deep-link на дашборд пациента (никогда не маршрут детализации
биомаркера —
[подводный камень](../../../../docs/dev/sdk/authoring-and-configuration.md#notifications-event-driven-rich-actionable)).

### На что обратить внимание

- Переключатели — это демо-переключатели на уровне инстанса — в движке
  нет ветвлений по доменам; всё определяется объявленной capability +
  переопределением hook.
- Отправители вебхуков должны подписывать (`X-DevDummy-Signature`, когда
  задан `webhook_secret`); одноразовые секреты из ответа config-flow —
  единственная копия в открытом виде.
- Для экспозиции инструментов требуется установленный `langchain-core`
  (иначе они no-op).

## Рецепт 2 — приёмник вебхуков с верификацией HMAC

### Когда использовать

Приём server-to-server пушей (компаньон носимых устройств, tasker,
сервис оповещений) в Health Assistant.

### Когда НЕ использовать

Если вам нужно, чтобы *клиент* также читал данные обратно, это двунаправленный API
([recipe 5](#recipe-5--the-bridge-as-the-mobile-headless-transport)). Если
вы отправляете стандартный FHIR с сервера SMART, используйте
[recipe 3](#recipe-3--a-smart-on-fhir-sync-pull-and-push).

### Полный код

```
backend/app/extensions/builtin/hbpulse/
├── manifest.json
├── config_flow.py
└── provider.py
```

`manifest.json`:

```json
{
  "apiVersion": "extension/v1",
  "kindVersion": 1,
  "kind": "bridge",
  "id": "hbpulse",
  "version": "1.0.0",
  "description": "Receives signed heart-rate webhooks from the HBPulse companion service.",
  "author": "You",
  "license": "Apache-2.0",
  "categories": ["data"],
  "capabilities": ["inbound-webhook", "secrets", "state"],
  "configSchema": {
    "type": "object",
    "properties": {
      "webhook_secret": {"type": "string", "x-secret": true}
    }
  },
  "i18n": {"defaultLocale": "en",
           "locales": {"en": {"title": "HBPulse", "summary": "Signed heart-rate webhooks."}}}
}
```

`config_flow.py`:

```python
from typing import Any, Dict

from app.extensions.sdk import BaseConfigFlow


class HBPulseConfigFlow(BaseConfigFlow):
    domain = "hbpulse"

    async def get_schema(self) -> dict:
        return {
            "step_id": "user_config",
            "title": "Connect HBPulse",
            "data_schema": {
                "type": "object",
                "properties": {
                    "instance_name": {"type": "string", "title": "Instance Name"},
                },
            },
        }

    async def validate_input(self, user_input: dict) -> dict:
        if not user_input.get("instance_name"):
            raise ValueError("Instance name is required.")
        return user_input
```

(Эндпоинт автоматически генерирует и запечатывает `webhook_secret` при создании —
вам не нужно добавлять его в схему вручную.)

`provider.py`:

```python
from typing import Any, Dict, List

from app.extensions.sdk import (
    BaseHealthProvider,
    ObservationCreate,
    get_signature_header,
    verify_hmac_signature,
)
from app.extensions.sdk import ExtensionError
from app.models.user_integration import UserIntegration


class HBPulseProvider(BaseHealthProvider):
    domain = "hbpulse"

    async def handle_webhook(
        self, integration: UserIntegration, payload: Any, request: Any = None
    ) -> List[ObservationCreate]:
        config = integration.user_config or {}
        secret = _decrypt_webhook_secret(self, integration, config.get("webhook_secret"))
        if not secret:
            raise ExtensionError("invalid", "No webhook secret configured.")

        signature = get_signature_header(
            request.headers, names=("X-HBPulse-Signature",)
        )
        if not signature:
            raise ExtensionError("protocol", "Missing signature header.")
        body = await request.body()
        if not verify_hmac_signature(secret, body, signature):
            raise ExtensionError("protocol", "Invalid signature.")

        builder = self.create_observation_builder(integration)
        return [
            builder
            .set_biomarker("8867-4", "Heart rate")
            .set_value(float(item["value"]), "bpm", "{beats}/min")
            .build()
            for item in payload["readings"]
        ]
```

Для хелпера `_decrypt_webhook_secret` скопируйте `_resolve_webhook_secret` из dev-dummy
(расшифровка Fernet контекстно-связанной обёртки; `config_flow.decrypt_for_use()`
делает то же самое для объявленных секретных полей).

### На что обратить внимание

- `verify_hmac_signature` **не имеет защиты от повторного воспроизведения** — если перехваченный payload может быть воспроизведён, потребуйте от отправителя ставить временную метку и использовать `verify_canonical_signature(..., provided_timestamp=..., max_skew_seconds=300)` (формат API-прокси) или подписи в стиле Stripe.
- Заголовки потребителя: имя заголовка вашего upstream-сервера указывается в `get_signature_header(names=...)`.
- Маршрут содержит uuid, уникальный для каждой инстанции; аутентификацию обеспечивает секрет HMAC.
- Ограничение размера тела — 40 MiB; крупные пакетные payload'ы отклоняются на входе.

## Рецепт 3 — синхронизация SMART on FHIR (pull и push)

### Когда использовать

Синхронизация с больничной EHR или исследовательским FHIR-эндпоинтом, поддерживающим SMART App Launch (authorization code + PKCE с динамической регистрацией клиента), включая локальные серверы без токенов (например, vanilla HAPI без модуля SMART).

### Когда НЕ использовать

Устройства только с push-доставкой без FHIR (вебхуки: [рецепт 2](#recipe-2--a-webhook-receiver-with-hmac-verification)); headless push-уведомления для мобильных (рецепт 5). Если вам нужна готовая реализация, просто включите встроенный `fhir_server` — этот рецепт описывает каркас, которому он следует.

### Полный код

Каркасный провайдер (полный референс — `backend/app/extensions/builtin/fhir_server/provider.py`):

```python
from typing import Any, Dict, List

from app.extensions.sdk import (
    BaseHealthProvider, ObservationCreate,
    SmartOAuth,
    fhir_conditional_update, fhir_create, fhir_observation_to_create, fhir_search,
)
from app.extensions.sdk.fhir import parse_operation_outcome
from app.models.user_integration import UserIntegration


class MySmartProvider(BaseHealthProvider):
    domain = "hospital_fhir"

    async def setup(self, config: dict | None = None) -> None:
        await super().setup(config)
        self._smart = SmartOAuth(self._http_client)

    async def begin_oauth(self, integration: UserIntegration, redirect_uri: str, *, extra_state=None):
        return await self._smart.begin_connect(
            integration.user_config["server_url"], redirect_uri,
            "Health Assistant", extra_state=extra_state,
        )

    async def complete_oauth(self, integration: UserIntegration, pending, code: str):
        return await self._smart.complete_connect(integration, pending, code)

    async def pull_data(self, integration: UserIntegration) -> List[ObservationCreate]:
        token = await self.get_live_token(integration)  # refresh-on-expiry
        search = await fhir_search(
            self._http_client,
            integration.user_config["server_url"],
            "Observation",
            params={"code": "http://loinc.org|2951-2", "_sort": "-date", "_count": "100"},
            access_token=token,
        ) if token else await fhir_search(
            self._http_client,
            integration.user_config["server_url"],
            "Observation",
            params={"code": "http://loinc.org|2951-2", "_sort": "-date", "_count": "100"},
        )
        return [
            fhir_observation_to_create(
                entry["resource"],
                tenant_id=integration.tenant_id,
                patient_id=integration.patient_id,
            )
            for entry in search.get("entry", [])
        ]

    async def push_data(self, integration: UserIntegration, data: Any) -> None:
        """The engine's push leg: push LOCAL observations out to the
        FHIR server as conditional updates (the tokenless case signs
        nothing and sends access_token=None)."""
        token = await self.get_live_token(integration)
        for obs in await self._load_push_candidates(integration):
            body = _observation_to_fhir(obs)  # your FHIR-shaping mapper
            status, out = await fhir_conditional_update(
                self._http_client,
                integration.user_config["server_url"],
                "Observation",
                body,
                search_params={"identifier": obs.id},
                access_token=token,
            )
            if status == 412:
                continue  # precondition-failed = "skipped", not an error
```

Укажите в манифесте: `capabilities: ["sync", "push", "secrets"]`,
`itemSchema: {"observation": ...}`, а также `configSchema` с
`server_url` и перечислением `auth_mode` (`smart` / `none`) — эндпоинт
создаёт запись со статусом `PENDING` для `smart` и `ACTIVE` для `none`
(режим без токена).
Требуется `HA_DATA_KEY` + Redis (`REDIS_URL`) для хранилища состояния.

### На что обратить внимание

- OAuth-обмен **развязан** с сохранением конфигурации: экземпляр
  стартует в состоянии `PENDING` и переходит в `ACTIVE` только после
  того, как `GET /{domain}/oauth/callback` потребляет одноразовый `state`.
- Мультикомпонентные наблюдения (панели артериального давления) должны
  отображаться в корректно сформированные payload'ы — скопируйте маппинг
  из `builtin/fhir_server/mappers.py`, а не пишите его вручную.
- `fhir_conditional_update` возвращает `412`, а не бросает исключение —
  предусмотрите ветку «пропущено», не позволяйте 412 помечать
  синхронизацию как неудачную.
- Refresh-токены хранятся в запечатанном виде в `user_config["_oauth"]` —
  относитесь к конфигурации как к содержащей секреты (никогда не
  логируйте конфигурации провайдеров в сыром виде).

## Recipe 4 — подключение MCP-клиента

### Когда использовать

Вам нужны инструменты внешнего сервера инструментов, вызываемые из
чат-ассистента Health Assistant — модели, калькуляторы, базы знаний,
управление устройствами. Пользователь подключается на экземпляр; вызовы
инструментов идут через *chat*-эндпоинт.

### Когда НЕ использовать

Интеграция данных: MCP Client **не** создаёт FHIR-наблюдения и никогда
не синхронизируется по расписанию (подключения ленивые + с таймаутом
простоя). Если цель — данные → используйте рецепты 2/3/5.

### Полный код

Расширение поставляется в комплекте — рецепт сводится к конфигурации.
Ключи конфигурации экземпляра (`builtin/mcp_client/provider.py::get_schema`):

```json
{
  "config": {
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "/data"],
    "request_timeout": 30,
    "verify_ssl": true,
    "env": {"FS_TOKEN": "x"},
    "enabled_tools": [], "disabled_tools": [],
    "include_tags": [],  "exclude_tags": []
  }
}
```

Выбор транспорта (из документации самого расширения):

| Транспорт | Сценарий | Примечания |
|---|---|---|
| `stdio` | Локальный подпроцесс | Команда должна быть в `MCP_STDIO_ALLOWED_COMMANDS`. |
| `http` | Удалённый Streamable HTTP (рекомендуемый удалённый) | `https://` обязателен, если не задано `MCP_ALLOW_INSECURE_HTTP=True`. |
| `sse` | Устаревший удалённый SSE | Аналогично HTTP. |

Инструменты получают именованное пространство `mcp__<instance>__<tool>`;
чат-ассистент вызывает их через аутентифицированный chat-эндпоинт (все
вызовы инструментов проходят через аутентифицированный chat-эндпоинт —
прокси без токена отклоняет `handle_api_request`). Кастомное действие
**Test Connection** отображает состояние подключения.

### На что обратить внимание

- Секретные env-поля запечатаны как `x-secret` (`env`, `headers`,
  `auth_token`) — должен быть задан `HA_DATA_KEY`, иначе сохранение
  быстро завершится ошибкой 400.
- Ограничения: `MCP_MAX_SERVERS_PER_USER=5`, `MCP_MAX_TOTAL_STDIO=20`,
  `MCP_REQUEST_TIMEOUT=30`, `MCP_TOOL_RESULT_MAX_BYTES=65536`.
- Доверие оценивается по периметру T3 для *удалённых* серверов:
  инструменты удалённого сервера — это его собственный код — описания и
  результаты могут нести промпт-инъекцию, которую ограничения +
  санитизация ограничивают, но не проверяют.

## Recipe 5 — мост как транспорт для мобильных/headless-клиентов

### Когда использовать

Мобильное приложение, расширение браузера или backend-скрейпер
нуждаются в *двустороннем* подключении: отправлять записи/осмотры/
документы вверх и читать клинические данные привязанного пациента —
ровно то, что делает официальный Android-компаньон.

### Когда НЕ использовать

Однонаправленные сигналы платформа→устройство (чистые вебхуки:
[recipe 2](#recipe-2--a-webhook-receiver-with-hmac-verification));
синхронизация FHIR-сервера (рецепт 3). Не добавляйте вторую прокси в
стиле bridge на проект — вместо этого форкайте/расширяйте поверхность
bridge, schema-first.

### Полный код

Включите встроенный `health_assistant_bridge`, создайте экземпляр (одноразовый `api_secret`), затем используйте официальный клиентский SDK — Python (`pip install -e integrations/health-assistant-bridge/python-sdk`):

```python
from health_assistant_bridge import HealthAssistantBridgeClient

client = HealthAssistantBridgeClient(
    base_url="https://ha.example",
    integration_id="<instance uuid>",
    api_secret="<shown once at instance creation>",
)

status = client.get_status()
print(status.cursor, status.bridge_features)
```

Отправьте одно измерение, затем прочитайте его обратно:

```python
from datetime import datetime, timezone
from health_assistant_bridge import SyncPayload, ClientRecord

resp = client.sync_data(SyncPayload(
    client_version="1.4.0",
    source_system="python_quickstart",
    records=[ClientRecord(
        type="quantitative", code="8867-4", coding_system="loinc",
        name="Heart Rate", value=64.0, unit="bpm",
        timestamp=datetime.now(timezone.utc).isoformat(),
        performer="Demo Watch",
    )],
))

from health_assistant_bridge import AsyncHealthAssistantBridgeClient  # pooled httpx twin
```

Один стриминговый ход чата по подписанному raw-пути (в Python SDK нет типизированных хелперов для чата — в TS есть; оба подписывают идентично):

```python
import httpx, json
from health_assistant_bridge import sign_request

body = json.dumps({"message": "Summarize my latest lab results."}).encode()
headers = {"Content-Type": "application/json", **sign_request(
    client.api_secret, "POST", "/ai/chat/stream", body,
)}
with httpx.Client(timeout=None) as sse:
    with sse.stream("POST", f"{client.api_url}/ai/chat/stream",
                    headers=headers, content=body) as response:
        for line in response.iter_lines():
            if line.startswith("data: "):
                frame = json.loads(line[6:])
                if frame.get("event") == "delta":
                    print(frame.get("text", ""), end="")
```

Подписанный роутинг: каждый запрос подписывается по схеме
`METHOD\n<path>\n<timestamp>\n<raw_body>`, где `path` — часть
*после* id интеграции (`/sync`, `/observations/latest` — включая
query string); допустимое отклонение таймстампов ±5 мин; SDK никогда
не ресериализуют подписанные байты.

Аналоги для TypeScript и Kotlin: `npm install @health-assistant/bridge-client`
(предоставляет типизированные `chat` / `chatStream` / `resumeChatStream` /
`requestLines`) и Kotlin composite build (`io.healthassistant:kotlin-sdk`,
`requestText` / типизированные readers); Kotlin `SigningParityTest`
проверяет, что его заголовки побайтово совпадают с Python.

### На что обратить внимание

- **Актор — владелец интеграции**; каждое чтение/запись фильтруется по
  привязанному пациенту — изоляция пациентов — это явный per-path фильтр
  (`_bound_*` loaders), а не свойство учётных данных.
- Все пути `/ai/*` разделяют бюджет на интеграцию (30 запросов / 5 мин,
  `HA_RATELIMIT_AI`); ответ 429 содержит `Retry-After` и доходит до вас.
- POST-запросы AI-ходов (`/ai/chat`, `/ai/chat/stream`,
  `/ai/sessions/{id}/resume`) **никогда не повторяются автоматически**
  SDK — восстановление после неудачного хода — это новый ход, а не повтор.
- Дедупликация — на вас: `examinations[].id` должен быть стабильным id
  upstream-источника, иначе каждый sync дублирует осмотр.
