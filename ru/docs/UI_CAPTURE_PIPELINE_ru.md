> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/UI_CAPTURE_PIPELINE.md`](../../docs/UI_CAPTURE_PIPELINE.md) · Полный реестр ревизии: [Ревизия русских документов](../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **актуален по содержанию** (сходство текста оригинала с редакцией базы `a71223f4`: **99,0%**).

# Конвейер захвата UI и скриншотов

Проект Health Assistant использует автоматизированный конвейер на базе Playwright для захвата и поддержки визуальной документации (`docs/SCREENSHOTS.md`). Это гарантирует, что обзор интерфейса остаётся актуальным при изменениях в кодовой базе и служит сетью безопасности для визуальной регрессии.

## 1. Быстрый старт

### Системные зависимости

Хотя Playwright управляет браузером, конвейер использует нативные инструменты для существенной оптимизации итоговых скриншотов и генерации анимированного GIF-тура. Настоятельно рекомендуем их установить:

**Debian/Ubuntu:**
```bash
sudo apt-get install pngquant gifsicle ffmpeg
```

**macOS (Homebrew):**
```bash
brew install pngquant gifsicle ffmpeg
```

*(Примечание: если эти инструменты отсутствуют, скрипт всё равно выполнится и захватит скриншоты, но файлы будут значительно крупнее, а анимированный GIF не будет сгенерирован.)*

### Запуск конвейера

Чтобы захватить все сцены и пересобрать галерею `SCREENSHOTS.md`, убедитесь, что ваш стек запущен, и просто выполните обёрточный скрипт из корня проекта:

```bash
# Starts the stack (if not already running)
./scripts/run-dev.sh

# Seeds the data and runs the Playwright pipeline
./scripts/capture_ui.sh
```

По умолчанию выполняется следующее:
1. Сидирование базы данных (`backend/scripts/seed_demo.py`) богатыми детерминированными клиническими данными. **Защитные механизмы демо-режима:** скрипт сидирования работает только с базой PostgreSQL, имя которой заканчивается на `*_demo` и у которой `instance_settings.demo_mode` равно true — направьте стек захвата на разовую демо-инстанцию (например, `POSTGRES_DB=health_capture_demo` + `HA_DEMO_MODE=true` при первом запуске); обычная dev-база будет отклонена, код выхода 2.
2. Установка chromium для Playwright (если отсутствует).
3. Аутентификация на фронтенде.
4. Захват скриншотов в режиме `desktop` для всех определённых сцен в каталог `docs/images/`.
5. Автоматическая генерация файла галереи `docs/SCREENSHOTS.md`.

### Полезные флаги

```bash
# Capture only a specific scene
./scripts/capture_ui.sh --scene dashboard

# Capture only the mobile viewport (will create docs/SCREENSHOTS.MOBILE.md)
./scripts/capture_ui.sh --viewport mobile

# Fail immediately if a page throws an error (useful in CI)
./scripts/capture_ui.sh --strict

# Regenerate the markdown gallery without taking new screenshots
./scripts/capture_ui.sh --gallery-only
```

## 2. Добавление или редактирование сцены

«Сцены» (страницы для фотосъёмки) определяются декларативно в `scripts/ui-capture/scenes.mjs` (управляется репозиторием). Сам раннер захвата (`scripts/ui-capture/capture.mjs` + `gallery.mjs`) — это вендорный стандартный скрипт; всё проектно-специфичное поведение (URL, учётные данные, вьюпорт, порядок GIF, сидирование) описано в `scripts/ui-capture/ui-capture.config.json`; **редактируйте конфигурацию и сцены, а не вендорные скрипты**.

Чтобы добавить новый скриншот в галерею, просто добавьте объект в массив `scenes` в этом файле.

```javascript
export const scenes = [
  {
    name: "my-new-feature",             // kebab-case identifier, used for the filename
    group: "Overview",                  // The section in the markdown gallery
    caption: "A short description of this feature.",
    path: "/my-feature-route",          // The frontend route
    viewports: ["desktop"],             // "desktop", "mobile", or both
    waitForSelector: ".main-content",   // Optional CSS selector to wait for before capture
    interactions: [                     // Optional clicks/typing before capturing
      { action: "click", selector: "button.expand-details" },
      { action: "wait", ms: 500 }
    ]
  }
];
```

### Расширенная маршрутизация (`{patientId}`, `{examinationId}`)
Если вашему маршруту требуется идентификатор (например, `/patients/{patientId}`), используйте токен как есть в поле `path`. Скрипт захвата разрешает токены через карту `pathTokens` в `ui-capture.config.json` (каждый токен = запрос к API + путь `pick`); пути запросов могут ссылаться на токены, разрешённые ранее в том же маршруте (например, запрос для `{examinationId}` использует `{patientId}`).

## 3. Шаги взаимодействия
Массив `interactions` позволяет манипулировать страницей перед снятием снимка.
Поддерживаемые действия:
- `{ action: "click", selector: ".my-btn" }`
- `{ action: "fill", selector: "#input-id", value: "hello" }`
- `{ action: "press", key: "Enter" }`
- `{ action: "waitFor", selector: ".modal-open", timeout: 5000 }`
- `{ action: "wait", ms: 1000 }` (Жёсткая пауза, используйте с осторожностью)

## 4. Детерминированные данные и заморозка времени

Чтобы скриншоты были полезны для Visual Regression Testing, они должны быть идеально воспроизводимы побайтово, пока код не изменён.
Для этого:
1. **Идемпотентные данные:** `backend/scripts/seed_demo.py` создаёт фиксированного пациента (Maria Papadopoulou) с точными, неслучайными наблюдениями.
2. **Замороженные часы:** Playwright замораживает часы браузера на точное значение `2026-06-15T10:00:00Z` (`capture.fixedNow` в `ui-capture.config.json`).
3. **Mock AI:** сидирование также создаёт чат-провайдера типа `mock` (скриптовая модель, управляющая реальным графом + инструментами БД), поэтому сцена `ai-chat` генерирует полный детерминированный ответ ассистента — ключ API не требуется. Пропустите его с помощью `HA_AI_MOCK=0`, если хотите снимать против реального провайдера, настроенного в UI. Вы можете общаться с ним из терминала: `uv run --directory backend python backend/scripts/mock_chat.py`.

**Важно:** если вы добавляете новые данные в `seed_demo.py`, привязывайте даты к `2026-06-15`, чтобы компоненты UI вроде «2 дня назад» или графики трендов рендерились идентично на машине каждого разработчика!

## 5. Устранение неполадок

- **Пустые страницы («Пациент не выбран»):** Скрипт захвата инжектит `window.__HA_SCREENSHOT_CAPTURE__ = true` и предзаполняет Zustand `patient-storage`, чтобы принудительно выбрать пациента. Оба значения берутся из конфигурации (`session.windowFlag` + `session.apiEntries`) — если ваша новая страница использует другой стор, добавьте запись туда, а не изменяйте вендорный раннер.
- **Ошибки навигации:** используйте `./scripts/capture_ui.sh --strict`, чтобы увидеть точные трассировки стека, если страница не загружается или селектор не найден.
- **Конфликты портов:** раннер берёт `FRONTEND_PORT` и `BACKEND_PORT` из `.env`. Если вы работаете с нестандартными портами, убедитесь, что ваш `.env` корректен.
