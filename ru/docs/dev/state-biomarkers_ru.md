> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/state-biomarkers.md`](../../../docs/dev/state-biomarkers.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **99,5%**).

# Биомаркеры состояния (качественные значения)

Не каждый биомаркер — это число. Некоторые результаты — это категориальные состояния: *Positive / Negative / Detected / Susceptible / Within Limits / Indeterminate*. Health Assistant моделирует их как **биомаркеры состояния** — первоклассный тип значения наряду с числовым (quantity) значением по умолчанию — с нативным хранением в FHIR, контролируемым словарём и таким же отслеживанием истории, как у числовых биомаркеров.

В этом документе описано, когда использовать биомаркеры состояния, как их объявлять, как значения проходят через систему, и семантика поиска в FHIR R4.

## Карта кода

Каждое утверждение, называющее конкретное поведение, должно быть прослеживаемо до символа, который его реализует. Якорями служат символы, а не номера строк: символы переживают рефакторинг, строки — нет. Таблица проверяется тестом `backend/tests/test_docs_anchors.py`.

Инварианты на уровне БД не имеют символа, на который можно указать, — это CHECK-ограничения с именами `ck_biomarker_definitions_state_not_telemetry` и `ck_biomarker_definitions_state_no_unit` в миграциях, и они являются механизмом принуждения последней инстанции за слоями схемы/эндпоинтов, перечисленными ниже.

| Этап | Входной символ | Модуль |
|---|---|---|
| Жёсткий контракт формы значения | `validate_observation_value` | `backend/app/services/biomarkers/observation_value_validator.py` |
| Ошибка нарушения контракта | `InvalidObservationValue` | `backend/app/services/biomarkers/observation_value_validator.py` |
| Бейдж статуса (нормальный набор) | `_get_observation_status` | `backend/app/services/analytics/status.py` |
| Таймлайн одного состояния | `get_biomarker_state_history` | `backend/app/services/analytics/state_history.py` |
| Таймлайны панели нескольких состояний | `get_multi_state_history` | `backend/app/services/analytics/state_history.py` |
| Защитная миграция телеметрии | `migrate_biomarker_data` | `backend/app/workers/tasks.py` |
| Сеттер категориальных значений SDK | `set_value_codeable_concept` | `backend/app/extensions/sdk/observation_builder.py` |
| Параметры поиска FHIR (`value-concept`, `component-code`) | `_build_resource_filter` | `backend/app/facade/crud.py` |
| Схема извлечения (связанные поля состояния) | `KnownBiomarkerExtract` | `backend/app/ai/schemas/nlp.py` |
| Соглашение о состоянии на первом проходе | `LangChainStructuredExtractor.parse_document_pass_1` | `backend/app/ai/processors/nlp/langchain_structured.py` |

## Когда использовать STATE вместо QUANTITY

Каждый `BiomarkerDefinition` несёт дискриминатор `value_type`:

| value_type | Хранится как | Применяется для | Примеры биомаркеров |
|---|---|---|---|
| `quantity` (по умолчанию) | `Observation.value_quantity` (JSONB `{value, unit}`) | Числовые измерения с единицами и референсными диапазонами | Глюкоза, холестерин, частота сердечных сокращений, артериальное давление |
| `state` | `Observation.value_codeableConcept` (FHIR R4 CodeableConcept) | Категориальные результаты из контролируемого словаря | ПЦР SARS-CoV-2, микробиологические посевы, чувствительность к антибиотикам, результаты тест-полосок |

Биомаркер STATE **не имеет ни единицы измерения, ни числового референсного диапазона**. Вместо этого он объявляет множество `allowed_states`, где одно или несколько состояний помечены как `is_normal=True` («нормальный набор», заменяющий числовые референсные диапазоны).

## Каталог состояний

Коды состояний берутся из стандартных систем кодирования, поэтому взаимодействие через FHIR работает сразу — без изобретения проприетарного словаря. Каталог является **универсальным** (без переопределения на уровне тенанта): код состояния означает одно и то же в каждой установке.

| Кодовая система | URL | Используется для |
|---|---|---|
| HL7 v3-ObservationInterpretation | `http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation` | POS, NEG, IND, S/R/I (чувствительность), H/L/N (интерпретация), E (двусмысленный), WR (слабоположительный) |
| SNOMED CT | `http://snomed.info/sct` | 260373001 Обнаружено, 260415000 Не обнаружено, 52101004 Присутствует, 272519000 Отсутствует |
| FHIR DataAbsentReason | `http://terminology.hl7.org/CodeSystem/data-absent-reason` | unknown, not-performed, inconclusive, not-applicable |
| Custom | `urn:uuid:health-assistant:custom-state` | WITHIN_LIMITS / ABOVE_LIMIT / BELOW_LIMIT / TRACE / STRONGLY_REACTIVE |

Каталог сидируется из пакета репозитория сидов `items/biomarker_states/biomarker_states.json` (22 кода, покрывающих микробиологию, серологию, чувствительность, качественное присутствие, нормативные пределы и отсутствие данных). Отредактируйте пакет и повторно примените для расширения; сидирование идемпотентно.

## Объявление биомаркера STATE

Биомаркер STATE — это обычный `BiomarkerDefinition` с `value_type=state` и списком `allowed_states`. Каждая запись ссылается на состояние по slug и указывает, принадлежит ли оно нормальному набору:

```json
POST /api/v1/biomarkers/
{
  "slug": "sars-cov-2-pcr",
  "name": "SARS-CoV-2 PCR",
  "value_type": "state",
  "allowed_states": [
    {"state_slug": "positive", "is_normal": false},
    {"state_slug": "negative", "is_normal": true},
    {"state_slug": "indeterminate", "is_normal": false}
  ]
}
```

**Межполевые инварианты** (принудительно выполняются на уровнях схемы, эндпоинта и ограничения CHECK в БД):

- Биомаркеры STATE не могут быть телеметрией — значения телеметрии хранятся в гипертаблице TimescaleDB с типом Float NOT NULL. Ограничение CHECK в БД `ck_biomarker_definitions_state_not_telemetry` отклоняет любую строку с `value_type='state' AND is_telemetry=TRUE`.
- У биомаркеров STATE нет `preferred_unit_id` — категориальные значения безразмерны. Принудительно выполняется ограничением `ck_biomarker_definitions_state_no_unit`.
- Биомаркеры STATE должны объявлять хотя бы одно `allowed_state`.
- `value_type` нельзя изменить через PATCH — это оставило бы существующие наблюдения без определения. Вместо этого удалите и пересоздайте определение.

## Панели с несколькими состояниями (component[])

Некоторые категориальные результаты несут множество состояний одновременно — микробиологическая культура сообщает одно состояние на каждый организм, антибиотикограмма — чувствительность/резистентность по каждому препарату. FHIR R4 моделирует это как `Observation.component[]`.

Биомаркер STATE с `supports_multi_state=True` принимает наблюдения в формате панели:

```json
POST /api/v1/observations
{
  "biomarker_id": "<wound-culture-panel-id>",
  "code": {"text": "Wound culture"},
  "subject": {"reference": "Patient/<id>"},
  "component": [
    {
      "code": {"coding": [{"code": "staph-aureus"}]},
      "valueCodeableConcept": {"coding": [{"code": "POS", "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation"}]}
    },
    {
      "code": {"coding": [{"code": "e-coli"}]},
      "valueCodeableConcept": {"coding": [{"code": "NEG", "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation"}]}
    }
  ]
}
```

Каждая запись компонента несёт собственный `code` (подконтекст — например, название организма) и `valueCodeableConcept`, выбранный из `allowed_states` родительского биомаркера. Контракт с одним состоянием (один верхнеуровневый `valueCodeableConcept`) отклоняется, когда `supports_multi_state=True`; соответственно, `component[]` отклоняется, когда `supports_multi_state=False`.

## Жёсткий контракт формы значения

Каждый путь записи Observation — REST create, конвейер OCR, интеграционный синк, импорт FHIR — проходит через единый валидатор (`app/services/biomarkers/observation_value_validator.py`) до сохранения строки. Несовпадения вызывают `InvalidObservationValue` → HTTP 422.

| Тип значения биомаркера `value_type` | `supports_multi_state` | Требуемая форма значения |
|---|---|---|
| `quantity` | н/д | Присутствует `value_quantity`; верхнеуровневого `valueCodeableConcept` нет |
| `state` | `false` (по умолчанию) | Ровно один верхнеуровневый `valueCodeableConcept`, у которого `coding[0].{code, system}` входит в `allowed_states` биомаркера |
| `state` | `true` | `component[]` с ≥2 записями; каждая запись содержит `code` + `valueCodeableConcept`, валидируемые по `allowed_states` |

Биомаркер типа STATE категорически отклоняет `value_quantity` и `value_string`. Биомаркер типа QUANTITY отклоняет верхнеуровневый `valueCodeableConcept`. Валидатор не выполняет действий (no-op), когда `biomarker_id` не задан (путь авто-создания не может применить контракт, который ещё не объявлен).

## Отслеживание истории

Наблюдения типа STATE получают временную метку, как и любое другое Observation (`effective_datetime`). Две вспомогательные аналитические функции обеспечивают хронологическую последовательность:

- **`get_biomarker_state_history(tenant_id, patient_id, slug)`** — хронологический список `{timestamp, state_code, state_system, display, is_normal, observation_id}`. Обеспечивает ступенчатую временную шкалу категориальных результатов.
- **`get_multi_state_history(tenant_id, patient_id, slug)`** — маппинг `{component_code: [...]}`, одна временная шкала на подконтекст. Обеспечивает многодорожечную swimlane-диаграмму для панелей.

Статусный бейдж для наблюдения типа STATE (`_get_observation_status` в `app/services/analytics/status.py`) возвращает `"Normal"`, если coding значения входит в нормальный набор биомаркера, и `"Abnormal"` в противном случае. Для многокомпонентных панелей бейдж равен `"Abnormal"`, если **хотя бы один** компонент ненормален — консервативный выбор для единого сводного бейджа.

## Фасад FHIR R4

Биомаркеры типа STATE работают сквозным образом через фасад FHIR R4 на `/api/v1/fhir/R4/Observation`:

| Параметр поиска | Поведение |
|---|---|
| `value-concept` | Токен-поиск по `valueCodeableConcept.coding[].code`. Поддерживает сужение `system\|code`. Также совпадает с `component[].valueCodeableConcept`, чтобы многокомпонентные панели отображались так же, как наблюдения с одним состоянием. |
| `value-string` | Поиск подстроки без учёта регистра в `value_string` (свободный текст). |
| `component-code` | Сужает многокомпонентные панели по коду подконтекста (напр., организм в панели микробиологии). |

`GET /fhir/R4/Observation?value-concept=POS&patient=<id>` возвращает все Positive-наблюдения для пациента независимо от того, какой STATE-биомаркер их сгенерировал.

## Извлечение ИИ

Конвейер OCR/NLP извлекает значения состояния через соседние поля, а не ослабляя числовое поле `value`:

- `KnownBiomarkerExtract.value_state_code` + `value_state_system` + `value_state_display` несут категориальный результат.
- `value` остаётся `Optional[float]` (ранее было обязательным). Валидатор Pydantic обеспечивает ровно-одно-из (`value`, `value_state_code`) — это предотвращает ловушку, при которой ослабление `value: float` до `Union[float, str]` молча активирует все downstream-числовые кодовые пути.
- Промпт Pass 1 получает список `allowed_states` биомаркера и выбирает код из него; неизвестный код откатывается к `unknown` (DataAbsentReason), а не к догадкам.

STATE-биомаркеры — это явное решение администратора на уровне определения; неизвестные биомаркеры, извлечённые из документов, по умолчанию получают `value_type=quantity` (автоматическое определение типа не входит в область применения).

## Исключение из телеметрии

STATE-биомаркеры жёстко блокируются от телеметрии на трёх уровнях:

1. **Ограничение DB CHECK** на `biomarker_definitions` отклоняет `value_type='state' AND is_telemetry=TRUE`.
2. **Защита на уровне эндпоинта** на `PATCH /biomarkers/{id}` возвращает HTTP 400, если вы попытаетесь установить `is_telemetry=true` для STATE-биомаркера.
3. **Страховочный механизм миграционной задачи** — `migrate_biomarker_data` завершается досрочно с `status=failed`, если вызвана для STATE-биомаркера, хотя уровни 1 и 2 должны не допускать постановки задачи в очередь.

Гипертаблица телеметрии (`telemetry_data.value`) имеет тип `Float NOT NULL` — категориальным значениям просто некуда записываться. Непрерывные агрегаты только для числовых данных (`AVG`/`MIN`/`MAX`/`SUM` на бакет) корректны в текущем виде.

## SDK / создание интеграций

`ObservationBuilder` в Integrations SDK предоставляет корректный категориальный сеттер для STATE-биомаркеров:

```python
ObservationBuilder(tenant_id, patient_id)
    .set_biomarker("94500-6", "SARS-CoV-2 PCR")
    .set_value_codeable_concept(
        code="POS",
        system="http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
        display="Positive",
    )
    .set_effective_date(timestamp)
    .build()
```

`set_value_string` зарезервирован для действительно свободного текста (без контролируемого словаря). Валидатор отклоняет `value_string` для STATE-биомаркеров — для любого кодированного категориального значения используйте `set_value_codeable_concept`.

## См. также

- [Architecture](../../../docs/dev/architecture.md) — раздел Biomarker Engine.
- [Ontology & Catalog](../../../docs/dev/ontology-catalog.md) — формат JSON-каталога (добавлены необязательные `value_type` + `allowed_states` для каждого биомаркера).
- [Telemetry & TimescaleDB](../../../docs/dev/telemetry-and-aggregation.md) — почему STATE-биомаркеры исключены из телеметрии.
- [FHIR R4 Facade](../../../docs/dev/fhir-r4-facade.md) — параметры поиска и внешний API-интерфейс.
