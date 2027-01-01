> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/task-debugging-guide.md`](../../../docs/dev/task-debugging-guide.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **98,9%**).

# Health Assistant — руководство по отладке задач

Как диагностировать и восстановить зависшие задачи OCR документов и извлечения данных осмотра.
Охватывает операторский интерфейс `/task-monitor`, базовый конвейер Celery,
анализ структурированных журналов и процесс повторных попыток.

**Страница фронтенда:** `http://localhost:8000/task-monitor` (операторский UI)
**API-поверхность:** [`/api/v1/task-monitor/*`](../../docs/API.md#operations)
**Реализация:** `backend/app/workers/task_logger.py`, `backend/app/workers/ai_tasks.py`

> Конвейер AI/OCR выполняется в воркерах Celery (отдельный процесс от приложения
> FastAPI — см. [DEVELOPMENT.md](../../../docs/dev/development.md)). Зависшая задача — почти всегда
> одно из: воркер упал, внешний провайдер OCR/LLM недоступен, исходный файл
> отсутствует на диске, либо конфигурация AI привязана неверно. В этом руководстве
> разбираются все четыре случая.

---

## Контекст: жизненный цикл задачи

Документы и осмотры имеют **раздельные** наборы статусов — документ
проходит путь `uploaded → processing → completed|failed`, а осмотр
проходит фазы извлечения. Полная машина состояний, со словарём фаз
и значениями прогресса, описана в
[EXTRACTION_PIPELINE.md §8](../../../docs/dev/extraction-pipeline.md#8-status-progress-and-observability).

```mermaid
stateDiagram-v2
    state "Document" as Doc {
        [*] --> uploaded
        uploaded --> processing: OCR queued
        processing --> completed: text stored
        processing --> failed: OCR error
        failed --> processing: retry (UI or API)
        completed --> processing: re-extraction
    }
    state "Examination" as Exam {
        [*] --> processing
        processing --> clinical_analysis: OCR finished
        clinical_analysis --> defining_ontology: unknowns found
        defining_ontology --> persisting_results
        persisting_results --> completed
        clinical_analysis --> failed: LLM error
        persisting_results --> failed: write error
    }
```

Устаревшие записи могут всё ещё содержать `aggregating` / `analyzing_text`;
очистка зависших задач их покрывает, но текущий конвейер не устанавливает ни один из этих статусов.

Два временных порога имеют значение:

| Порог | Значение | Что делает |
|---|---|---|
| Жёсткий `task_time_limit` Celery | **15 минут** | Воркер принудительно завершается посреди задачи. Строка в БД остаётся в текущем статусе. |
| Beat-задача `cleanup_stuck_extractions` | **20 минут** | Beat-задача (`backend/app/workers/ai_tasks.py`) помечает строки, у которых `updated_at < now − 20 мин`, как `failed` для пяти статусов: `aggregating`, `analyzing_text`, `clinical_analysis`, `defining_ontology`, `persisting_results`. Пятиминутный запас предотвращает гонку между задачей, убитой ровно на 15-й минуте, и очисткой. Запускается каждые 5 минут. |
| Очистка при старте приложения (lifespan) | один раз при запуске | Одноразовый проход при старте FastAPI (`backend/app/main.py`), помечающий строки старше 20 минут как `failed` для несколько иного списка: `processing`, `aggregating`, `analyzing_text`, `defining_ontology`, `persisting_results`. Гарантирует, что последовательные перезапуски не оставляют зависшие строки после сбоев. |
| Бейдж «stalled» в UI Task Manager | **10 минут** | Чисто визуальный — старше 10 минут не означает «мёртвая», просто стоит разобраться. |

Если Celery вообще не запущен, поставленные в очередь задачи молча накапливаются в Redis и
никогда не выполняются — документ/осмотр остаётся в `processing` навсегда. Всегда сначала
проверяйте состояние воркеров.

### Поток первичной диагностики

Шесть шагов ниже, в виде дерева решений. Начните с верха и следуйте по первой
ветке, которая соответствует вашему симптому.

```mermaid
flowchart TD
    START([Stuck task detected]) --> S1{Visible in<br/>Task Manager UI?}
    S1 -- No --> S1B[Check API + worker health<br/>Step 2]
    S1 -- Yes --> S2{Worker process<br/>alive?}
    S2 -- No --> S2F[Restart Celery + beat<br/>Step 2]
    S2 -- Yes --> S3{AI config<br/>resolves?}
    S3 -- No --> S3F[Bind provider+model<br/>via /ai-config<br/>Step 3]
    S3 -- Yes --> S4[Read structured logs<br/>Step 4]
    S4 --> S4C{Error category?}
    S4C -- config / api_key --> S3F
    S4C -- file / dicom --> S4F[Restore source file<br/>or re-upload]
    S4C -- upstream 5xx / 429 --> S4W[Provider outage;<br/>wait or upgrade]
    S4C -- timeout / event_loop --> S4R[Restart worker;<br/>verify code is current]
    S4C -- none / unknown --> S5[Retry via UI or API<br/>Step 5]
    S5 --> S5C{Completed?}
    S5C -- Yes --> DONE([Done])
    S5C -- No --> S6[DB inspection +<br/>escalation<br/>Step 6]
    S6 --> DONE

    classDef yes fill:#d4edda,stroke:#28a745;
    classDef no fill:#f8d7da,stroke:#dc3545;
    class DONE yes;
    class S2F,S3F,S4F,S4R no;
```

---

## Шаг 1 — Откройте интерфейс Task Manager

Перейдите на `/task-monitor` (операторский интерфейс; маршрут зарегистрирован в
`frontend/src/App.tsx`).

Что вы увидите:

- **Панель статистики** — агрегированные счётчики документов и осмотров по статусам,
  а также количество зависших задач (>10 мин). В рамках тенанта для `ADMIN`/`MANAGER`;
  глобально для `SYSTEM_ADMIN`.
- Таблица **Обрабатываемые документы** — имя файла, статус, индикатор прогресса, возраст,
  последняя ошибка. Красный бейдж «Stalled» при возрасте > 10 мин.
- Таблица **Обрабатываемые осмотры** — категория, статус, индикатор прогресса, возраст.
- Кнопка **Retry** в каждой строке.

Если в строке прогресс `0%` в течение многих минут без сообщения об ошибке, воркер
либо остановлен, либо завис на вызове внешнего OCR (шаги 2–3).

Если в строке прогресс `100%`, но статус всё ещё `processing`, задача упала при
финальной записи в БД — повторите её.

---

## Шаг 2 — Проверьте, что воркер работает

```bash
# Honcho-managed (dev)
honcho status            # lists running processes; celery + beat must be present

# Systemd (prod)
systemctl status celery
systemctl status celery-beat

# Docker
docker compose ps
docker compose logs --tail=200 celery
```

Если воркер не запущен, перезапустите его (`systemctl restart celery`,
`docker compose up -d celery` или `honcho start` в dev). Зависшие строки будут
перепробованы только если вы также нажмёте **Retry** (шаг 5) — Celery не
автоматически забирает строки, у которых статус уже `processing`.

---

## Шаг 3 — Проверьте, что провайдер AI/OCR настроен

Пайплайн определяет провайдера и модель через цепочку назначений на задачу
(`get_active_assignment_for_task`). Если назначение отсутствует или неактивно,
используется fallback на env-переменные (`OPENAI_*`); если ни то, ни другое
не задано, OCR немедленно завершается с явной ошибкой.

```bash
# What's currently resolved for OCR + NLP?
curl -s http://localhost:8000/api/v1/ai-config/default-for-task/ocr \
  -H "Authorization: Bearer $TOKEN" | jq
curl -s http://localhost:8000/api/v1/ai-config/default-for-task/nlp \
  -H "Authorization: Bearer $TOKEN" | jq
```

Ожидаемый формат:

```json
{
  "provider": {"name": "OpenAI Production", "scope": "system", "is_active": true},
  "model": {"name": "gpt-4o-mini", "is_active": true}
}
```

Если `provider` равен `null` или `is_active: false`, настройте его через
`/ai-config/providers` + `/ai-config/task-assignments` (или админ-страницу
AI Configuration). См. [AI_SYSTEM.md](../../../docs/user/ai-system.md).

---

## Шаг 4 — Прочитайте структурированные логи

Каждая Celery-задача логирует структурированный JSON через `TaskLogger`
(`backend/app/workers/task_logger.py`). Конфиденциальные данные маскируются
(`api_key`/`token`/`secret`/`password`/`credentials` → `[REDACTED]`).

```bash
# Tail Celery output, filter to OCR
journalctl -f -u celery 2>&1 | grep -E '"task_name":\s*"ocr_document"'
# Or, in dev (honcho writes to stdout)
tail -f logging/celery.log | jq 'select(.task_name == "ocr_document")'
```

Те же данные сохраняются в таблицу БД `task_logs` и доступны через:

```bash
curl -s "http://localhost:8000/api/v1/examinations/{exam_id}/logs" \
  -H "Authorization: Bearer $TOKEN" | jq
```

На что обратить внимание:

| Сигнал в логе | Значение | Решение |
|---|---|---|
| Стадия `ocr_start` без лога завершения | Зависание или 5xx у провайдера | Проверьте страницу статуса провайдера; убедитесь в корректности API-ключа |
| `FileNotFoundError` (любая стадия) | Исходный файл перемещён/удалён/проблемы с правами | Проверьте `HA_UPLOAD_DIR`; восстановите файл; повторите |
| Ошибка `pydicom` / сбой обработки DICOM | pydicom не смог прочитать `.dcm` | Файл повреждён; загрузите заново |
| `401 Unauthorized` от провайдера | API-ключ AI-провайдера недействителен | Замените ключ в `/ai-config/providers/{id}` |
| `429 Too Many Requests` от провайдера | Ограничение частоты запросов провайдера | Снизьте параллелизм или обновите тариф |
| `RuntimeError: Event loop is closed` | Баг повторного использования движка между задачами | Убедитесь, что воркеры работают с актуальным кодом (исправлено в аудите A7) |
| Полное отсутствие строк лога для task_id | Воркер не забрал задачу | Шаг 2 (воркер жив? планировщик beat?) |

Категории ошибок, формируемые `TaskLogger._categorize_error` (`backend/app/workers/task_logger.py`):
`file` / `validation` / `system` / `api` / `unknown` (fallback). Примерное
соответствие: file → `FileNotFoundError`/права доступа; validation → ошибки
схемы/pydantic; api → 4xx/5xx от провайдера; system → БД/сеть/`RuntimeError`;
unknown → неквалифицированные исключения.

---

## Шаг 5 — Повторный запуск зависшей задачи

Из интерфейса: нажмите **Retry** на строке.

Через API:

```bash
# Retry OCR for a single document
curl -X POST http://localhost:8000/api/v1/task-monitor/documents/retry/{document_id} \
  -H "Authorization: Bearer $TOKEN"
# → {"message": "Document OCR will be retried", "document_id": "..."}

# Re-trigger extraction for an examination (uses already-OCR'd text)
curl -X POST http://localhost:8000/api/v1/task-monitor/examinations/retry/{examination_id} \
  -H "Authorization: Bearer $TOKEN"
```

Повторный запуск сбрасывает строку в `uploaded` (документ) или очищает статус
извлечения (осмотр) и повторно ставит Celery-задачу в очередь. Повторный запуск
**идемпотентен** для строки БД, но **не** для биллинга провайдера — успешный
повторный запуск снова обращается к провайдеру OCR/LLM и расходует токены.

Ожидаемое время после успешного повторного запуска:

- 0–30 с — задача стартует, прогресс → 10%
- 30–120 с — OCR + извлечение, прогресс → 50% → 100%
- Финал — статус → `completed`

Если повторная задача снова упадёт в течение нескольких секунд, корневая причина
— в конфигурации или файле — прочитайте новую строку структурированного лога.

---

## Шаг 6 — Прямой осмотр БД (крайний случай)

Полезно, когда сами API/интерфейс работают некорректно.

```sql
-- Documents currently processing or stalled
SELECT id, tenant_id, filename, status, progress,
       EXTRACT(EPOCH FROM (now() - updated_at))/60 AS age_minutes,
       error_message
FROM documents
WHERE status IN ('processing', 'uploaded')
ORDER BY updated_at;

-- Examinations currently extracting or stalled
SELECT id, tenant_id, category, extraction_status, extraction_progress,
       EXTRACT(EPOCH FROM (now() - updated_at))/60 AS age_minutes
FROM examinations
WHERE extraction_status IN ('processing', 'aggregating', 'analyzing_text')
ORDER BY updated_at;

-- The last 50 task_log rows for a specific tenant
SELECT created_at, task_name, level, message, data
FROM task_logs
WHERE tenant_id = '<uuid>'
ORDER BY created_at DESC
LIMIT 50;
```

---

## Типичные причины сбоев → решение

| Симптом | Вероятная причина | Решение |
|---|---|---|
| Множество строк застряли на `0%`, ошибок в логах нет | Воркер Celery не запущен | Шаг 2 |
| Ошибка `config_check` в логах | Провайдер ИИ неактивен или назначение отсутствует | Шаг 3 |
| `FileNotFoundError` в логах | Исходный файл отсутствует в `HA_UPLOAD_DIR` | Восстановите файл или удалите строку документа |
| `upstream 401 Unauthorized` | Недействительный API-ключ провайдера ИИ | Обновите ключ в `/ai-config/providers/{id}` |
| `upstream 429 Too Many Requests` | Ограничение частоты запросов провайдера | Уменьшите параллелизм или обновите тариф |
| Ошибка DICOM `pydicom` | Файл не является корректным DICOM | Загрузите повторно; сначала конвертируйте в изображения |
| Строка сразу помечена как `failed` при повторной попытке | Ошибка валидации/параллелизма | Прочитайте структурированное поле `data.error_message` |
| `RuntimeError: Event loop is closed` в логах воркера | Баг повторного использования движка на задачу (был в журнале аудита A7) | Уже исправлено — убедитесь, что воркеры работают с актуальным кодом |
| Задачи встают в очередь, но не выполняются после деплоя | Смещение расписания Beat или устаревший воркер | Перезапустите `celery` + `celery-beat` |

---

## Профилактика

- **Проверка состояния**: `/health` возвращает статус подключения к БД; дополните проверкой жизнеспособности воркера Celery (`celery inspect ping`).
- **Мониторинг**: отправляйте оповещение, когда `task_monitor /stats` сообщает `stalled_count > 0` более 5 минут, или когда глубина очереди по статусам не монотонна.
- **Снимки конфигурации ИИ**: делайте снимок активных назначений OCR + NLP (`/ai-config/summary`) перед каждым деплоем, чтобы быстро обнаружить регрессию.
- **`HA_UPLOAD_DIR` на постоянном томе**: частая причина `FileNotFoundError` после повторного деплоя — `HA_UPLOAD_DIR` не переживает жизненный цикл контейнера.
- **Держите Celery + beat на той же версии образа**, что и API — рассинхронизация схемы/сериализатора между API и воркером приводит к тихим сбоям задач.

---

## См. также

- [API.md → Operations](../../../docs/dev/api.md#operations) — справочник маршрутов `/task-monitor/*`
- [AI_SYSTEM.md](../../../docs/user/ai-system.md) — фабрика провайдеров ИИ + конвейер OCR/NLP
- [DEVELOPMENT.md](../../../docs/dev/development.md) — запуск полного dev-стека (API + воркер + beat)
- [SEEDING_AND_DEMOS.md](../../../docs/dev/seeding-and-demos.md) — детерминированные демо-данные

---

## Приложение: компоненты журналирования (внутреннее устройство)

Компоненты, которые генерируют сигналы, читаемые в руководстве выше.

### TaskLogger (`backend/app/workers/task_logger.py`)

Структурированный логгер для задач Celery, спроектированный с приоритетом безопасности: API-ключи и учётные данные не попадают в логи, структурированный JSON для парсинга, категоризация ошибок для мониторинга и изоляция тенанта в контексте лога.

- Автоматически маскирует чувствительные ключи (`api_key`, `token`, `secret`, …) и обрезает длинные строки (>100 символов).
- Генерирует события `start` / `progress` / `success` / `error`.
- Категоризирует ошибки: `configuration`, `file`, `api`, `validation`, `system`.

**TaskProgressTracker** отражает статус в базе данных в реальном времени (статус документа + осмотра, сообщения об ошибках при сбое). **TaskTimeoutMonitor** обнаруживает зависшие задачи (по умолчанию 5 минут, `max_duration_seconds=300`), предотвращает бесконечные циклы и возвращает оставшиеся секунды до таймаута.

### Формат структурированной строки журнала

```json
{
  "timestamp": "2026-03-17T10:30:00Z",
  "level": "ERROR",
  "task_name": "ocr_document",
  "task_id": "uuid",
  "tenant_id": "uuid",
  "message": "Error in file_check",
  "data": {
    "error_type": "file",
    "error_class": "FileNotFoundError",
    "error_message": "File not found..."
  },
  "duration_seconds": 2.5
}
```

### Метрики мониторинга и пороги оповещений

Индикаторы здоровья: количество обрабатываемых (должно быть низким), количество зависших (должно быть 0), распределение по возрасту (большинство < 5 минут), частота ошибок (< 5%).

| Оповещение | Порог |
|---|---|
| Зависшие задачи | > 0 → расследовать |
| Время обработки | > 10 мин → повторить |
| Частота ошибок | > 10% → проверить конфигурацию |
| Частота таймаутов | > 5% → оптимизировать |
