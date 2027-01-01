# Ревизия локализации интерфейса Health Assistant (русская локаль `ru`)

> Актуальность под upstream 0.18.2 и полный реестр переводов: [Ревизия русских документов](DOCUMENTATION_AUDIT_RU.md).

> **Дополнение для ветки `feat/ru-locale-upstream-0.18.2` (слияние с GitHub `upstream/main` 0.18.2, проверка 01.01.2027):**
> Ниже в отчёте приведены числа и статус состояния **до** слияния (`feat/ru-locale` на базе `0.14.0-rc.2`, `en` 3399 / `ru` 3423 листовых ключа). После слияния с апстримом `0.18.2` (`en` = **4671** листовой ключ; апстрим принёс +1303 новых ключа и −20 удалённых) словари 7 локалей повторно синхронизированы:
> - Конфликтные TSX-компоненты, которые апстрим уже сам локализовал в 0.18.x (`AgentSettings`, `SetupLayout`, `DerivedStep`, `OAuthClients` и др.), переключены на **ключи апстрима** (`admin.agent_*`, `setup.progress_complete`, `setup.step_*`, `admin.oauth_bound_patient`) с новой разметкой апстрима — 11 дублирующих наших ключей удалены, как и ссылка на наш дубль `admin.oauth_bound_patient_label`.
> - Из наших ключей оставлены 12 уникальных, которых в апстриме нет (календарные направления и согласие, `Add row`, описание сопряжения Android, привязка пациента, экран `Biomarker Not Found`, пустые визиты учреждения и т.д.) — все переведены во всех 6 целевых локалях.
> - Недостающие и изменившиеся по английскому источнику строки `ru` (1343 базовых ключа) допереведены локальной моделью **`lingsante:q4km`** (нек reasoning-режим, закрепление модели в VRAM, строгая проверка ключей и `{{...}}` плейсхолдеров) с последующим **ручным и модельным терминологическим полиш-проходом**: устранены английские остатки (вроде `Examination Types`), разнобой `persona` («аватар»/«персонаж» → единый термин **«персона»**) и неверное «арендатор» для `tenant` (→ «организация»), плюс явно внесены исправленные формы `consent.delta.pending` («возможность/возможности/возможностей без решения»).
> - Итог по словарям после merge: `en` = 4671, `ru` = **4695** (4671 + 24 формы `_few`/`_many` для 12 плюральных семей), расхождений плейсхолдеров с `en` = **0**. `check_translations.py` и `inventory.py --check` — exit 0; целевые backend-тесты в Linux-контейнере — **125/125 passed**.

- **Дата проверки и исправлений:** 31 декабря 2026 г.
- **Репозиторий:** `health-assistant`, ветка `feat/ru-locale`, исходный коммит `3f22aeaa` («feat(i18n): add Russian (ru) interface language»), базовая ветка локализации по умолчанию — коммит `29f317f7` («English default and saved preference wins»).
- **Связанные документы:** [NSI_CLASSIFIERS_AUDIT_RU.md](NSI_CLASSIFIERS_AUDIT_RU.md) (классификаторы и коды справочников) и [USER_GUIDE_AND_DEPLOYMENT_RU.md](USER_GUIDE_AND_DEPLOYMENT_RU.md) (учебник по запуску, `.env` и работе с приложением).

---

## 1. Резюме

Интерфейсный каркас русской локали **реализован архитектурно правильно** и закоммичен в `3f22aeaa`: `ru` зарегистрирован во всех потребителях единого реестра локалей, подключён `date-fns` locale `ru`, добавлена настройка `localization.language` со значением `ru` на backend, словарь `ru.json` содержит полный набор CLDR-форм множественного числа (`one/few/many/other`), и базовые гейты полноты словарей (`check_translations.py`, `i18n.registry.test.ts`, `i18n.audit.test.ts`) на Linux/CI проходили.

При проверке на этом Windows-хосте и вычитке текста найдены и **исправлены в рабочем дереве** следующие проблемы:

1. Падавший на Windows тест дат (`i18n.dateFormats.test.ts`) из-за сравнения пути с `\` и `/`.
2. Падение `check_translations.py` и `inventory.py` с `UnicodeEncodeError` под консолью Windows `cp1251` (при выводе эмодзи `✅`).
3. Падение `test_coding_system_registry.py` из-за перезаписи временного файла с переводом LF → CRLF (`read_bytes()`).
4. Остатки английского и смешанная терминология в словаре `ru.json` (`health journey` — прямо предписанный английским оставить правилом промпта, `Passkey`/`passkey` в ~20 строках без падежей, `Slug`/`Слаг`, `MRN`, `Push` в пяти вариантах, `Presign TTL`, греческий код телефона `+30 ...` в плейсхолдере, грамматическая ошибка согласования в `consent.delta.pending_many`).
5. Жёстко вписанные английские строки в 12 компонентах TSX (форма связи мобильного приложения, облачные календари, форма конфигурации интеграции, выбор пациента, настройки ИИ-агента, мастер первичной настройки `optional`/`required steps`/`% complete`/`DerivedStep`, OAuth-клиенты, пустое состояние биомаркера, пустое состояние осмотров клиники).

Итоговое состояние проверок после исправлений:

- **Frontend Vitest полный прогон:** `Test Files 162 passed (162)`, `Tests 1182 passed (1182)`, exit code **0** (до исправлений — 1 падавший тест в `i18n.dateFormats.test.ts`; в ещё более раннем логе `_translation/fe-build.log` падал также `i18n.audit.test.ts`, позже исправленный до нашего старта).
- **`npm run build` (tsc + vite build + PWA):** успешно, exit code **0**.
- **`npm run lint`:** **0 errors** (183 предупреждения `react-hooks/exhaustive-deps` / unused-vars в прежних файлах — в изменённых нами файлах ошибок и новых предупреждений нет).
- **Скрипты переводов без `PYTHONUTF8`** (проверка под cp1251): `check_translations.py` → exit **0**, все 6 локалей complete; `inventory.py --check` → exit **0** (`no new unreachable keys (0 known, 3399 reachable)`).
- **Backend целевые pytest** на изолированной временной БД PostgreSQL 16 (порт `15433`, не общий том) и Redis (`16379`), плагин `-p _win_loop`: **125 passed** (`test_frontend_i18n_keys.py` — все 35 параметризованных проверок включая `[ru]`, `test_coding_system_registry.py`, `test_seed_pack_schema.py`).

Главное оставшееся ограничение (не входило в словарь UI и не исправлялось скрытно): **содержимое клинического каталога, большинство текстов ошибок backend, системные AI-промпты и OCR остаются англоязычными**. Пользователь видит русские кнопки, меню и подписи форм, но названия препаратов/диагнозов/единицы измерения из пака и тексты `HTTPException(detail="...")` — на английском. Подробности и варианты доработки — в разделе 7 ниже.

---

## 2. Как устроена локализация в проекте

### 2.1. Реестр локалей и инициализация

| Компонент | Путь | Роль |
|---|---|---|
| Единый список локалей | `frontend/src/lib/locales.ts` | `SHIPPED_LOCALES = ['en','el','es','de','fr','zh-Hans','ru']`, `SOURCE_LOCALE = 'en'` |
| Инициализация i18next | `frontend/src/i18n.ts` | Ресурсы 7 словарей, `supportedLngs: [...SHIPPED_LOCALES]`, `fallbackLng: 'en'`, `escapeValue: false`, детектор `order: ['localStorage','navigator']`, ключ хранилища `i18nextLng`; функция `syncDocumentLanguage` выставляет `document.documentElement.lang` в `resolvedLanguage` |
| Меню выбора языка | `frontend/src/lib/uiLanguages.ts`, `languageOptionLabel.ts` | Опции и подписи из `@neuronection/assistant-ui/languages` (`localeOptions(SHIPPED_LOCALES)`, эндоним русского — «Русский» из общей библиотеки); проверяется тестом `i18n.registry.test.ts` |
| Даты | `frontend/src/lib/dateLocale.ts`, `dateFormats.ts` | `date-fns/locale` `ru` (`dateLocaleKey('ru-...')` тоже корректно сводится к `ru`), паттерны по локалям |
| Настройка языка в БД | `backend/app/core/settings_definitions.py:188-205` | `localization.language`, `default="en"`, `SettingEnumOption(value="ru")`, `label_key="settings.language"` («Язык») |
| Синхронизация языка с настройками | `frontend/src/store/slices/settingsSlice.ts:160-270`, `languagePreference.ts` | Применяет серверное значение к `i18n.changeLanguage` и хранит маркер явного выбора `ha.language.explicit` |
| Менеджер переводов | `scripts/translations/translations.toml`, `check_translations.py`, `inventory.py`, `prompts/instructions/ru.md` | Список целевых локалей `["el","es","de","fr","zh-Hans","ru"]`, правила промпта для `ru`, проверки CLDR |

### 2.2. Точная логика выбора языка после входа (важно для пользователя и администратора)

По коду `settingsSlice.ts` и `CHANGELOG.md` (`English default and saved preference wins`):

1. **Если есть сохранённая настройка** (`localization.language` с источником `source !== 'default'`, то есть на уровне пользователя, организации/тенанта или системы) — она побеждает и применяется к i18next, выставляется флаг `localStorage['ha.language.explicit'] = '1'`. Выбор языка пользователя в настройках пишется как user override (`updateUserSetting('localization.language', value)`).
2. **Если сохранённой настройки нет** (`source === 'default'`, дефолт `en`) — после загрузки настроек код **принудительно ставит `en`** и не выводит язык интерфейса из языка браузера (`i18n.resolvedLanguage` переключается на `en`).
3. **До загрузки настроек** (экран входа, мастер первичной настройки) работает стандартный детектор i18next: `localStorage` (`i18nextLng`), затем `navigator.languages`, затем `fallbackLng: 'en'`. Переключатель языка на форме входа/первичной настройки (`AuthShell`) является предпросмотром — после загрузки профиля побеждает серверная настройка. В `CHANGELOG.md` это прямо зафиксировано: «Browser language is no longer used; a saved user preference, then the tenant/system default, then English wins».
4. **Сброс пользовательского выбора («reset to inherited»)** в `resetLanguage()` удаляет пользовательский override, снимает флаг `ha.language.explicit` и, если унаследованного значения нет (`source === 'default'`), удаляет `i18nextLng` из localStorage и ставит `en`. Примечание по коду: комментарий над `resetLanguage` в `settingsSlice.ts` упоминает «(or, with no saved preference, the browser)», но фактическая ветка ниже явно выбирает `en` — комментарий устарел, поведение кода — английский по умолчанию.
5. При смене языка обновляется `<html lang="ru">` (проверено по коду `i18n.ts:18-24,54-55`; линия `resolvedLanguage` нормализована, поэтому для регионального тега `ru-RU` базовая локаль подхватывается через `supportedLngs`/загрузку `dateLocaleKey`).
6. При неизвестном/непереведённом ключе i18next показывает английский перевод (`fallbackLng: 'en'`), а если ключа нет и в `en.json` — сырой ключ (этого не допускают `i18n.audit.test.ts` и `test_frontend_i18n_keys.py`). В коде есть правило не писать английский `defaultValue` в `t()` — наша правка этих мест не нарушает.

### 2.3. Форматы дат и плюралы — что сделано хорошо

- В `dateFormats.ts:93` для месяца с годом используется паттерн `LLLL yyyy` (самостоятельная именительная форма месяца по CLDR — «январь 2026», а не склонительная «января 2026»), а для даты — `d MMMM yyyy` (родительный падеж дня и месяца — «31 декабря 2026»). Это правильно учитывает русскую грамматику `date-fns`.
- Время выводится 24-часовым `HH:mm`, без английского AM/PM.
- Плюралы `ru` содержат все 4 обязательные для русского категории `_one`, `_few`, `_many`, `_other`. Сравнение словарей в `check_translations.py` и `i18n.audit.test.ts` расширено таблицами CLDR для русского. Для дробных чисел i18next использует `_other` — формы вида `{{count}} приложения`/`{{count}} записи` на дробных значениях в основном приемлемы, проверено вручную.

---

## 3. Гейты и тесты локализации: какие есть и что показали

| Гейт | Файл | Что проверяет | Результат до наших правок на Windows | Результат после правок |
|---|---|---|---|---|
| CLDR-полнота словарей | `scripts/translations/check_translations.py` | Совпадение ключей каждого словаря с `en` с учётом суффиксов CLDR | Падал `UnicodeEncodeError` cp1251 (без `PYTHONUTF8=1`); с `PYTHONUTF8=1` exit 0 | **exit 0 без `PYTHONUTF8`**, все локали complete |
| Достижимость ключей | `scripts/translations/inventory.py --check` | Нет мёртвых ключей в словарях, не рендеримых кодом или сервером | Падал `UnicodeEncodeError` cp1251 (без `PYTHONUTF8=1`); с флагом exit 0 | **exit 0 без `PYTHONUTF8`** |
| Статические/динамические `t()` ключи | `frontend/src/tests/i18n.audit.test.ts` | Ключи вызовов `t()` существуют, плюральный набор локали сходится | Зелёный (21/21) | Зелёный |
| Backend-испускаемые ключи | `backend/tests/test_frontend_i18n_keys.py` | Настройки, опции, шаги мастера настройки, копия событий | Не стартовал: `.env.test` указывает `POSTGRES_PORT=5434` и Redis `6380` (35 errors connection) | **35/35 passed** на изолированной тестовой БД |
| Единый реестр локалей | `frontend/src/tests/i18n.registry.test.ts` | Список локалей синхронизирован в i18n, `uiLanguages`, `translations.toml`, backend enum | Зелёный (5/5) | Зелёный |
| Форматы дат/чисел | `frontend/src/tests/i18n.dateFormats.test.ts` | Нет сырых паттернов `MMM`/`MMMM` вне помощника и `toLocale*String()` без локали | **1 failed из 3** — Windows-путь `lib\dateFormats.ts` не совпал с `'lib/dateFormats.ts'`, и тест поймал строки самого `dateFormats.ts` | **3/3 passed** (нормализация `rel` к `/`) |
| Бюджет хардкода литералов | `frontend/src/tests/i18n.literals.test.ts` | Рост количества английских JSX-литералов сверх `baseline` | Проходил с пустым baseline `{}` (см. ограничение ниже) | Зелёный, путь к POSIX нормализован, baseline не раздут |
| Прочие i18n-политики | `i18n.policyAudit.test.ts`, `i18n.browseCreate.test.ts`, `i18n.enterpriseIdentity.test.ts` | Политики ключей форм/каталога/enterprise identity | Зелёные | Все зелёные |

Дополнительные находки по инструментарию проверок:

- **Почему бюджет литералов слабо ловит Title Case:** в `i18n.literals.test.ts` регулярное выражение `WORD = /\b[a-z]{3,}\b/` требует границу слова **перед строчной** буквой. У слов с заглавной буквы (`Biomarker`, `Passkeys`, `Telemetry`, `Loading`) перед строчной серединой буквы границы слова нет, поэтому фильтр возвращает `false`. Кроме того, закоммиченный `i18n.literals.baseline.json` равен `{}`. В сочетании с Windows-разделителем `\` в ключах `current` это делает тест почти слепым к английским Title-Case надписям (в нашем скане с исправленным `WORD=/[a-z]{3,}/` находилось бы ~127 текстовых узлов и 77 атрибутов в ~65 файлах — вроде `Telemetry`, `Copy`, `Provider`, `Category`, `Max Results`). Мы **не стали** массово переписывать 65 несвязанных компонентов (это раздуло бы правку и сломало бы десятки тестов с локальным моком `t`), но исправили Windows-нормализацию путей в этом тесте и явно фиксируем ограничение здесь. Рекомендация на будущее: при конвертации волны литералов обновлять baseline штатно (`I18N_LITERALS_UPDATE=1`), исправив `WORD` на `/[a-z]{3,}/` и делая это в отдельном PR.
- **`check_translations.py --self-test`** после наших правок проходит **79 из 82** внутренних проверок; 3 падения — только в блоке `--init-env ... mode 0600` (`строки ~2499-2502, 2966`): скрипт проверяет битовую маску POSIX-прав файла `.env` (`0o600`), которую Windows NTFS через Python `chmod` не выставляет. Это прежняя POSIX-специфичность self-test на Windows, к нашим изменениям отношения не имеет.
- **Менеджер переводов и таймауты LLM:** в `_translation/ru-review.log` и `ru-review2.log` прошлые запуски `--review` завершались с `EXIT=2` (таймауты батчей: 19 и 60 ключей не проверены; итоговая доля проверенных 94% и 96%, но применялся результат неполного прохода). В нашей попытке дозаполнить 24 новых ключа штатным `--fix` через локальную Ollama (`qwen3.8:latest`) батч `el` не прошёл 4 попытки из-за таймаута (`[llm] timeout = 60` в `translations.toml`; 27.3B reasoning-модель с большим контекстом при `--batch-size 24` и `--concurrency 4` отвечает дольше 60 с). Задачу остановили, чтобы не тратить часы на ретраи, и 24 ключа заполнены вручную для всех 6 локалей. Рекомендация при массовом переводе: увеличить `[llm] timeout` (например до 300–600 с) либо выбрать более быструю нек reasoning-модель, уменьшить `--batch-size` до 8–10 и `--concurrency` до 1–2, и всегда проверять итоговый exit code (`0`, а не `2`).

---

## 4. Что изменено в коде и словарях этой ревизией

Все правки оставлены **незакоммиченными** в рабочем дереве `health-assistant` (коммиты и `git push` без запроса не выполнялись).

### 4.1. Исправления тестов, скриптов и инструкций

- `frontend/src/tests/i18n.dateFormats.test.ts` и `frontend/src/tests/i18n.literals.test.ts`: `rel = file.slice(SRC.length + 1).replace(/\\/g, '/')` — относительные пути приведены к POSIX-виду, как ключи baseline.
- `scripts/translations/check_translations.py` (`main()`) и `scripts/translations/inventory.py` (`main()`): добавлено безопасное переключение `sys.stdout`/`sys.stderr` через `reconfigure(encoding="utf-8", errors="replace")`, если поток поддерживает `reconfigure`. Скрипты больше не падают под `cp1251`.
- `backend/tests/test_coding_system_registry.py` (`test_committed_contract_matches_the_python_registry`): временный сгенерированный файл записывается через `generated.write_bytes(export_json().encode("utf-8"))`, а не `write_text` — побайтовое сравнение с `contracts/coding-systems.json` теперь работает и на Windows с CRLF-трансляцией.
- `scripts/translations/prompts/instructions/ru.md`:
  - заменено правило `health journey → «health journey» (keep English term)` на `«маршрут здоровья»` (не оставлять английское);
  - добавлены термины `passkey → «ключ доступа»`, `slug → «символьный код»`, `push notifications → «push-уведомления»` (единый стиль через дефис), чтобы следующие запуски менеджера не возвращали смешанные формулировки.
- `AGENTS.md` (строки 63–66): список shipped-локалей в комментарии дополнен `ru` и правилом `ru` добавляет `_few`/`_many`.
- `CHANGELOG.md` (`## [Unreleased]` → `### Fixed`): добавлена запись об исправлениях русской копии и Windows-гейтов.

### 4.2. Вычитка `ru.json` — 40 точечных правок существующих значений

Сохранены все плейсхолдеры `{{...}}` и структура плюралов; расхождений плейсхолдеров с `en` после правок — **0**.

| Ключ / группа | Было в `ru.json` | Стало | Причина |
|---|---|---|---|
| `events.create_new` | `Создать новый health journey` | `Создать маршрут здоровья` | Английский термин в кнопке (следствие правила промпта) |
| 22 ключа `passkey`/`Passkeys` (`settings.*`, `auth.*`, `step_up.*`) | `Passkeys`, `Добавить passkey`, `Passkey зарегистрирован.`, `Зарегистрировано {{count}} passkey...` | `Ключи доступа`, `Добавить ключ доступа`, `Ключ доступа зарегистрирован.`, `Зарегистрировано ключей доступа в качестве фактора: {{count}}.` и т.д. | Англицизм в разных падежах без склонения, смешение регистра |
| `catalogs.field_slug`, `admin.tenants.field_slug`, `anatomy.slug_label`, `anatomy.atlas_slug`, `ai_chat.hitl.generate_anatomy_graph.slug` | `Slug`, `Слаг`, `Слаг (необязательно)`, `Идентификатор` | `Символьный код`, `Символьный код (необязательно)` и т.п. | Жаргон «слаг» и непереведённый `Slug` |
| `admin.tenants.col_email` | `Email` | `Эл. почта` | Непереведённая колонка |
| `account.mrn`, `export_import.mrn` | `MRN`, `MRN:` | `№ медкарты`, `№ медкарты:` | Английская аббревиатура номера медкарты вместо русского термина |
| `storage_status.presign_ttl` | `Presign TTL` | `Срок действия ссылки (TTL)` | Полностью английская подпись |
| `patient_form.contacts_phone_placeholder` | `+30 ...` | `+7 900 ...` | `+30` — телефонный код Греции (остался от греческой локали), для русского интерфейса ожидаем `+7` |
| Push-строки (`settings.notifications_channel_push`, `settings.notifications_push`, `notifications.push_label`, `push_active`, `enable_push`, `push_enable_failed`, `push_init_failed`, `settings.test_local_info`) | Смесь `Push`, `Push-подписка`, `Включить Push`, `Push активен`, `Не удалось включить push` | Единый стиль через дефис: `Push-уведомления`, `Подписка на push-уведомления`, `Push-уведомления активны`, `Включить push-уведомления` и т.д. | Смешение регистра и согласования |
| `consent.delta.pending_one/few/many/other` | `{{count}} возможность ещё не определена` / `...не определены` / `{{count}} возможностей ещё не определены` | `{{count}} возможность без решения` / `{{count}} возможности без решения` / `{{count}} возможностей без решения` / `{{count}} возможности без решения` | Грамматическая ошибка согласования («возможностей не определены») в форме `_many` |

Дополнительно проверен выборочный срез **156 высокорисковых ключей** по префиксам `examinations`, `biomarkers`, `medications`, `allergies`, `vaccinations`, `consent`, `setup`, `ai_chat`, `export_import` (фиксированный seed 42, снимок — `../_translation/cache/ru_spotcheck_sample.json`): основные клинические тексты переведены грамотно, вежливое «вы» выдержано, кальки «экзамен» вместо «осмотр» нет (0 вхождений в `ru.json`). В том числе плейсхолдер `medications.modal.dosage_placeholder` приведён к `напр. 500 мг или 2 таблетки` (было `500mg` без пробела и с латинскими единицами при соседнем варианте `500 мг`); после этой правки `check_translations.py` повторно прошёл (exit 0), а `dist` и образ `ru-local` пересобраны.

### 4.3. Устранение жёстко вписанного английского в TSX (переведено на `t()`)

Для этих строк добавлено **24 новых английских ключа** в `en.json` и **все 24 ключа переведены на каждую из 6 целевых локалей** (`el`, `es`, `de`, `fr`, `zh-Hans`, `ru`) вручную с проверенными значениями (без английского fallback и без машинных таймаутов); часть строк переведена на **уже существующие** ключи (`setup.optional`, `integrations.direction_both`). Добавление ключа проверено на отсутствие коллизий и тестом `inventory.py --check` (все ключи достижимы).

| Компонент | Что было захардкожено по-английски | Чем заменено |
|---|---|---|
| `components/integrations/BridgeConnectCard.tsx` | Описание сканирования QR мобильным приложением | `integrations.bridge_connect_desc` |
| `components/integrations/CloudCalendarsCard.tsx` | `Direction`, `Health → calendar (push)`, `Calendar → health (pull)`, `Two-way`, предупреждение согласия на передачу реального заголовка/заметок/места | `calendar.cloud_direction_*`, `integrations.direction_both`, `calendar.cloud_consent_full_warning` |
| `components/integrations/ConfigFlowModal.tsx` | `Add row` | `integrations.config.addRow` |
| `components/integrations/PatientPickerModal.tsx` | `Currently linked:`, `Selecting a patient links it...` | `integrations.currently_linked_label`, `integrations.patient_picker_footer_hint` |
| `components/settings/AgentSettings.tsx` | Весь блок настроек ИИ-агента: заголовок, описание цикла, лейбл итераций, подсказка, тосты успеха/ошибки, кнопка `Save Settings`/`Saving...` | `settings.agent_*` + существующий `common.saving` (добавлен `useTranslation`) |
| `components/setup/SetupLayout.tsx` | `{...}% complete`, `required steps` | `setup.completion_percent` (с интерполяцией `percent`, а не склейкой строки), `setup.required_steps_label` |
| `components/setup/SetupStepList.tsx` | `optional` | Существующий ключ `setup.optional` (`необязательно` в ru) |
| `components/setup/sections/_shared.tsx` (`SectionHeader`) | `optional` в бейдже | `t('setup.optional')` (компонент переведён на хук `useTranslation`) |
| `components/setup/steps/DerivedStep.tsx` | `optional`, `This step is complete.`, `This step is checked automatically...` | `setup.optional`, `setup.derived_complete`, `setup.derived_auto_hint` |
| `pages/Admin/OAuthClients.tsx` | `Bound patient:` | `admin.oauth_bound_patient_label` |
| `pages/Biomarkers/BiomarkerDetail.tsx` | `Biomarker Not Found`, описание отсутствия, `Back to Metrics` | `biomarkers.not_found_title`, `biomarkers.not_found_desc`, `biomarkers.back_to_metrics` |
| `pages/Organizations/OrganizationDetail.tsx` | `No clinical examinations have been recorded...` | `organizations.no_visits_desc` |

В `SetupStepList.test.tsx` добавлен локальный `vi.mock('react-i18next', ...)` для `setup.optional → 'optional'` (такой же паттерн, как в соседнем `StepRenderer.test.tsx`, потому что этот unit-тест рендерит компонент без инициализированного i18next и ожидает английскую строку).

### 4.4. Итоговые числа словарей (плоские листовые ключи)

| Локаль | Было листовых ключей | Стало листовых ключей | Почему отличается от `en` |
|---|---:|---:|---|
| `en` (источник) | 3375 | 3399 | +24 новых ключа; 12 числовых плюральных баз имеют `_one` и `_other` |
| `ru` | 3399 | 3423 | +24 новых ключа; +24 относительно базового набора суффикса — формы `_few` и `_many` для 12 плюральных баз |
| `el`, `de` | 3375 | 3399 | Полное совпадение набора с `en` |
| `es`, `fr` | 3387 | 3411 | Суффикс `_many` по CLDR для плюралов |
| `zh-Hans` | 3363 | 3387 | Только `_other` (без `_one`) |

---

## 5. Замеры сборки и тестов после исправлений (точный вывод)

- `cd frontend && npx vitest run` (через системный Node `v26.13.0`; локальный шим `pnpm` сломан из-за неактивной версии nvm):
  ```
  Test Files  162 passed (162)
       Tests  1182 passed (1182)
     Duration  259.77s
  ```
- `cd frontend && npm run build` — успешно (`tsc && vite build`, PWA `sw.js` сгенерирован; предупреждение PWA о несовпадении одного `globPattern` с вложенными папками прежнее и на сборку не влияет).
- `cd frontend && npm run lint` — `0 errors, 183 warnings` (предупреждения только в прежних местах: `AIConfig.tsx`, `IntegrationDetail.tsx`, `aiConfigSlice.ts`, `clinicalEventSearch.test.ts` и др.).
- `cd health-assistant && .venv/Scripts/python.exe -B scripts/translations/check_translations.py` (без `PYTHONUTF8`):
  ```
  ✅ el: complete (3399 keys)
  ✅ es: complete (3411 keys)
  ✅ de: complete (3399 keys)
  ✅ fr: complete (3411 keys)
  ✅ zh-Hans: complete (3387 keys)
  ✅ ru: complete (3423 keys)
  ✅ All translations are complete!
  ```
- `inventory.py --check`: `✅ no new unreachable keys (0 known, 3399 reachable)` (exit 0).
- Backend (временная тестовая БД в Docker на `127.0.0.1:15433` с tmpfs и временный Redis на `127.0.0.1:16379`, переменные окружения командной строки перекрывают `backend/.env.test`):
  `pytest -p _win_loop tests/test_frontend_i18n_keys.py tests/test_coding_system_registry.py tests/test_seed_pack_schema.py -q` → **125 passed in 2.93s**.
  - В `Settings` предупреждение о `HA_DB_PASSWORD` при передаче в native-env ожидаемо: в `backend/app/core/config.py` нет поля `HA_DB_PASSWORD` — это переменная Compose для сборки строки `HA_DATABASE_URL`; на хосте для подключения роли приложения надо задавать явный `HA_DATABASE_URL` с пользователем `neuronection_health_app` (см. учебник).

### 5.5. Живая сквозная проверка развёрнутого стека (`ru-local`)

Стек запущен из `docker/docker-compose.standalone.yml` с локальными образами `health-assistant-backend:ru-local` и `health-assistant-frontend:ru-local` и `.env` с нестандартными портами на loopback: HTTP `127.0.0.1:8090`, PostgreSQL `127.0.0.1:5433` (чужой `doctrag-db` продолжает работать на `5432`), Redis `127.0.0.1:16380`. Все контейнеры `doctrag-*` (`healthy`) и `firebird15` остались нетронутыми. Проверки:

1. **HTTP/контейнерные:** `GET /health` → `200`, `GET /ready` → `200` (ревизия миграций `0028_seed_operator_import`, `storage.status=ok`, Redis connected). SHA-256 HTML, отдаваемого `http://localhost:8090/`, **совпадает побайтово** с локальным `frontend/dist/index.html` — nginx точно отдаёт локально собранный русифицированный фронтенд, а не старый образ из реестра. В JS-чанках `/app/dist/assets` контейнера найдены все проверенные новые/исправленные строки: `Ключи доступа`, `Символьный код`, `№ медкарты`, `Создать маршрут здоровья`, `Добавить строку`, `Срок действия ссылки` и `маршрут здоровья`.
2. **Встроенный браузер (реальный DOM):**
   - На экране входа без входа в аккаунт интерфейс сразу отрендерился **на русском** (`Вход в аккаунт`, `Электронная почта`, `Пароль`, и уже исправленный вариант `Войти по ключу доступа`) — детектор взял русский язык браузера (`navigator`).
   - **Мелкий UI-дефект на `AuthShell`:** выпадающий список языка в шапке экрана входа при этом показывает значение `🇬🇧 English` (`value` не синхронизирован с текущим `i18n.language` до явного выбора пользователя или загрузки настроек). Зафиксировано для доработки `AuthShell` (файл библиотеки/компонента входа, в словаре `ru.json` причина не лечится).
   - Вход под проверочным `SYSTEM_ADMIN` прошёл, затем открылся экран обязательной настройки MFA **полностью на русском**: `Настройка двухфакторной аутентификации`, `Коды восстановления`, подпись `Код подтверждения`, кнопка `Подтвердить и войти`. Регистрация TOTP завершена успешно (код RFC 6238 вычислялся стандартно из выданного секрета).
   - После перехода на `http://localhost:8090/dashboard` интерфейс вживую переключился на **английский** (`Dashboard`, `Patient Record`, `No Patient Selected`) — ровно то поведение `settingsSlice.ts` для `source === 'default'`, о котором предупреждает раздел 2.2.
   - Дальнейшие клики в этой вкладке встроенного браузера были заблокированы **нативным запросом разрешения push-уведомлений** от самого сайта (инструмент браузера ждёт ответа пользователя на системный диалог). Чтобы не беспокоить пользователя, созданная проверочная вкладка была закрыта, а проверка сохранения языка продолжена через реальные HTTP API под той же учётной записью. Визуальную проверку внутренних разделов после входа честно ограничиваем этим пунктом (скриншоты внутренних экранов после входа не сделаны).
3. **Реальный HTTP API развёрнутого стека (те же endpoints, что вызывает фронтенд):**
   - `POST /api/v1/auth/login` (`application/x-www-form-urlencoded`, поля `username`, `password`) → `401` с `detail: "mfa_required"` и `mfa_token`; затем `POST /api/v1/auth/mfa/verify` с `{mfa_token, code}` (TOTP) → `200` и `access_token`. `GET /api/v1/auth/me` → `200`.
   - `GET /api/v1/settings/effective` до выбора: `localization.language = "en"`, `sources["localization.language"] = "default"`.
   - `PUT /api/v1/settings/user` с телом `{"key":"localization.language","value":"ru"}` → `200`.
   - Повторный `GET /api/v1/settings/effective` → `localization.language = "ru"`, `source = "user"` — сохранение выбора русского языка на сервере работает. У проверочной учётной записи `ru` оставлено сохранённым: при её входе интерфейс сразу откроется по-русски. Данные входа сохранены локально вне репозитория в `_translation/cache/review_admin.json` (пароль не вписан в документацию).
   - `PUT /api/v1/settings/user` со значением `"xx-invalid"` → `400` с текстом `Setting 'localization.language' must be one of ['en', 'el', 'es', 'de', 'fr', 'zh-Hans', 'ru']` — серверный enum корректно принимает `ru` и отклоняет невалидные коды.
4. **Проверка шаблона внешнего PostgreSQL end-to-end:** с `docker/docker-compose.external-db.example.yml` и `--no-deps` (без встроенных Postgres/Redis) разовый сервис `migrate` против отдельной пустой БД на «внешнем» хосте (через `host.docker.internal` на нестандартный порт `15433`) завершился с **exit 0**: `provision_db.py pre` включил расширения и права роли приложения, Alembic прошёл все миграции до `0028_seed_operator_import` (создано **107 таблиц** в `public` и **4 таблицы checkpoint**), проверка `provision_db.py post` подтвердила DML-only роль `neuronection_health_app`. Прямое TCP-подключение под `neuronection_health_app` показало: `SELECT` на `concepts` выполняется, `CREATE TABLE` отклоняется `InsufficientPrivilege: permission denied for schema public`. Все временные тестовые контейнеры после проверки удалены.

### 5.6. Эксплуатационные баги, выявленные при живом запуске (важно для учебника)

- **`scripts/create_system_admin.py` внутри контейнера не создаёт пользователя** из-за RLS и падает с `InsufficientPrivilegeError: new row violates row-level security policy for table "users"` (`asyncpg`/`psycopg2` оборачивают это в SQLAlchemy `ProgrammingError`). Причина: скрипт использует runtime-подключение `HA_DATABASE_URL` (роль `neuronection_health_app`) и вызывает `session.commit()` **без `tenant_context.system_scope(...)`**. Проверенный рабочий вызов той же функции внутри `with tenant_context.system_scope('cli:create-system-admin'):` завершается с кодом `0` и создаёт `SYSTEM_ADMIN` в существующем тенанте (однострочная команда дана в учебнике). Для новой пустой БД предпочтителен штатный Setup Wizard.
- **Контейнер `health-assistant-worker` получает статус `unhealthy` при живом воркере:** в журнале healthcheck каждый раз видны `OK / pong` и `1 node online.`, однако запуск `celery ... inspect ping` занимает на этой VM чуть больше `timeout: 10s` (холодный импорт Python/Celery ~4–5 с + опрос ~5 с), Docker фиксирует `Health check exceeded timeout (10s)` и ставит `unhealthy`. При этом `/ready` возвращает `200` с `soft.workers: "online"`. Лечится переопределением `healthcheck.timeout` для `worker` на `30s` (готовый блок YAML в учебнике), а не перезапуском Redis или БД.
- **Сборка образов на этом Docker Desktop:** полный `docker/Dockerfile` backend собрался за **14 мин 06 с** (большую часть занимает `chown -R` по тяжёлому `.venv` слою и `exporting/unpacking` при работающем антивирусе Windows). Штатная container-сборка `docker/Dockerfile.frontend` на шаге `tsc && vite build` зависла по памяти/GC более чем на 12 минут без вывода, тогда как `npm run build` на самом хосте (Node `v26.13.0`) занимает около минуты. Поэтому frontend-образ `health-assistant-frontend:ru-local` собран упаковкой уже проверенного `dist/` в идентичный runtime-образ (`serve@14` с теми же параметрами CMD, за ~29 с). Оба способа подробно описаны в учебнике.

---

## 6. Что осталось английским — границы локализации интерфейса

Ниже — реальные источники английского текста, который пользователь ещё может увидеть при русском интерфейсе. Они не закрываются одним `ru.json`.

### 6.1. Содержимое клинического каталога (сиды и паки) — приоритетная видимая проблема

Пак `health-core-catalog` v1.0.2 одноязычный (`name`, `description`, `indications`, `side_effects` — обычные строки, нет поля `name_ru`):

- **Диагнозы (57):** названия, описания, синонимы `aliases` и ссылки `icd10data.com` английские; коды — `icd10cm` (15 из 57 отсутствуют в российской МКБ-10 НСИ — см. отчёт по НСИ).
- **Препараты (7):** `Metformin` и др., описания, показания, побочные эффекты, `dosage_info` («Usually 500mg or 850mg...») — на английском, поля `coding_system`/`code` в сиде пустые.
- **Аллергии (18):** `Penicillin` и др. — английские названия без кодов. Поиск по-русски («пенициллин») по таким названиям **не найдёт** каталожный пункт без русских `aliases` (а поле `aliases` в схеме `allergies` пака не выводится — проверить `AllergyForm`/схему перед добавлением).
- **Биомаркеры (10 в паке), единицы измерения (7), `biomarker_states` (22), анатомия (54):** имена, `display` и `description` английские; единицы вроде `Milligrams per deciliter` (символ `mg/dL` — международный, его менять не нужно).
- **Типы клинических событий (`clinical_event_types`, 9):** названия категорий и подписи внутри `metadata_schema.fields[].label` (`"LMP Date"`, `"EDD Date"`) — английские, и они **рендерятся в форме** события.
- **Категории понятий (`concepts`, 46):** английские названия категорий (`Blood Laboratory` и др.). Русских `aliases` нет (этап 3 `RU_LOCALIZATION_PLAN.md` не выполнен).
- Пак защищён `sha256` в манифесте и `seed_bundle.lock.json`. Штатный способ русификации без взлома хэшей — **отдельный оверлей-пак источника** с совпадающими `seed_key` и более высоким `priority` (строгие правила: высший приоритет побеждает, равный приоритет с разным контентом блокирует apply как `CONFLICT`, строки `user_modified` не перезаписываются — точные номера строк в отчёте по НСИ, раздел 6.1). Учитывайте, что поддержка `aliases` и `metadata_schema` в оверлее зависит от конкретного сидера типа айтемов — тестировать на отдельном стенде.

### 6.2. Тексты ошибок и ответов backend

- В `backend/app/api/` найдено **около 418 литеральных строк** `detail="..."` в 43 файлах эндпоинтов (плюс динамические `detail=f"..."`, сообщения валидации Pydantic и `detail` в `services/`), например: `Tenant not found`, `Only system admins can manage system configuration`, `Chat session not found`, `Cannot switch tenants while already in a switched session`.
- Интерфейс местами показывает `detail` бэкенда напрямую в toast/баннере ошибки (это подтверждается тестом `CreateCatalogItemModal` «error toast shows the backend detail»). Поэтому при отказе запроса пользователь увидит русский заголовок тоста, а текст ошибки — на английском.
- Штатный путь исправления — перевод на frontend по структурированному `error_code` или механизм серверной локализации ответов по `Accept-Language`/локали пользователя; переписывать все 418 строк на русский безусловно нельзя, потому что у приложения есть англоязычная локаль по умолчанию и другие локали.

### 6.3. AI-чат, извлечение данных и OCR

- **Язык ответа чата не закреплён промптом:** в `backend/app/ai/agents/prompts.py` и `backend/app/ai/assistance/form_fillers.py` нет директивы языка ответа (grep по `language` находит только фразу «plain language» в общем тексте). При русском вопросе современные модели обычно отвечают по-русски, но это зависит от выбранной модели и системного промпта на английском. В `langchain_structured.py` извлечение намеренно требует «standardized English medical name» + LOINC, чтобы совпадать с английским каталогом.
- **Названия предметов и HITL:** названия инструментов/каталога и цитаты `[Ref: type=uuid]` остаются техническими (так и задумано), а карточки интерфейса вокруг них используют `ru.json` (`ai_chat.hitl.*` — проверено ключами и нашей вычиткой).
- **spaCy fallback:** `en_core_sci_sm` — англоязычная модель (нормализатор NLP fallback на русском тексте слабый; основной путь — LLM).

### 6.4. OCR — критичные ограничения для русских документов (проверено в коде и логе сборки)

1. **Язык Tesseract жёстко английский:** `backend/app/ai/processors/ocr/tesseract.py:22` `language: str = "eng"`. В фабрике `backend/app/ai/processors/ocr/__init__.py:42` используется `kwargs.get("language", "eng")`, но реальные вызовы из `backend/app/ai/providers/service.py:700-725` **не передают `language` вообще** — ни из настроек БД, ни из env. Настройки `OCR_TESSERACT_LANG` в `Settings` не существует.
2. **В образе нет русской языковой модели Tesseract:** в `docker/Dockerfile` ставится пакет `tesseract-ocr`. В нашем реальном логе сборки видны установленные пакеты: `tesseract-ocr`, `tesseract-ocr-eng`, `tesseract-ocr-osd` — `tesseract-ocr-rus` **отсутствует**. Даже передав `rus` вручную, контейнер упадёт с ошибкой `Failed loading language 'rus'`. Для русского Tesseract нужно добавить пакет `tesseract-ocr-rus` в образ и передавать `language="rus+eng"` из конфигурации (рекомендация этапа 2 `RU_LOCALIZATION_PLAN.md` — пока только рекомендация, в коде не реализована).
3. **Дефект fallback-конфигурации OCR (`service.py:714-725` → `ocr/__init__.py:25-38`):** если в базе не назначена задача OCR (`TaskType.OCR` через UI `/settings/ai-config`), используется `settings.OCR_PROVIDER` (`OCR_PROVIDER` по умолчанию `"openai"`). При вызове fallback `get_ocr_processor(provider=settings.OCR_PROVIDER, api_key=...)` **не передаются `api_base` и `model`**! Внутри фабрики для `openai` подставляются `api_base = "https://api.openai.com/v1"` и `model = "gpt-4-vision-preview"`. Итог: в текущем `.env` (`OCR_PROVIDER=openai`, `OPENAI_API_BASE=http://192.168.1.30:11434/v1`, `OPENAI_MODEL=lingsante:q4km`) если в БД нет назначения задачи OCR, запрос распознавания пойдёт **не на вашу Ollama, а на `api.openai.com`** с моделью `gpt-4-vision-preview` (и, вероятно, получит отказ авторизации или SSL/сеть). Для локальной LLM нужно обязательно настроить провайдера и назначение задачи `OCR` в базе через **Настройки → ИИ-конфигурация** (`/settings/ai-config`), а не полагаться на env-фолбэк.
4. Модель `lingsante:q4km` из текущего `.env` — текстовая (по заметкам `RU_LOCALIZATION_PLAN.md`), для OCR через vision-путь требуется мультимодальная модель.

### 6.5. Оставшийся английский в мелких UI-элементах и PWA

- Title-Case надписи в компонентах, не вошедших в список из 12 исправленных файлов: например `Telemetry` (вкладки/подписи биомаркеров), `Provider`, `Authentication` (в той же карточке облачных календарей часть подписей переведена, а `Provider`/`Authentication` оставлены прежним кодом), `Loading...`, `Copy`, `Close` в ряде viewer-компонентов (`ImageViewer`, `DicomViewer`, `TaskLogViewer` и др.). Их частично можно перевести повторным использованием готовых ключей `common.*` (например `common.close` = «Закрыть»), но это отдельная волна правок с проверкой моков в тестах.
- Всплывающие подсказки кодовых систем в `frontend/src/config/codingSystems.ts` (`HINTS`, 10 английских строк, попадают в `<option title={s.hint}>` в `CodingSystemSelect.tsx:69`) — переводятся через ключи `t()`, но потребуют добавления ключей во все 7 локалей и обновления snapshot/тестов.
- Статический PWA-манифест в `frontend/vite.config.ts:97-139` (`name`, `short_name`, `description`, `shortcuts`: `New Examination`, `Upload Result`) формируется на этапе сборки и не вызывает `i18n` в рантайме — ярлыки установленного веб-приложения останутся английскими (в Dev- и prod-режиме PWA дополнительно кэшируется service worker'ом — см. пункт ниже).
- **Service worker PWA и кэш браузера:** `vite.config.ts` включает `VitePWA` с `registerType: 'autoUpdate'`, `devOptions.enabled: true`. После обновления фронтенда старый JS-бандл может продолжать отдаваться из precache браузера, пока service worker не обновится. Если «словарь обновлён, а в браузере старые строки» — помогает жёсткое обновление (`Ctrl+F5`), закрытие вкладок или очистка site data/service worker в DevTools.

### 6.6. Документация `ru/` — состояние файлов и git-риски

- В рабочем дереве есть 40+ файлов русских документов `ru/**/*_ru.md`, полученных машинным переводом (`_translation/translate_docs.py`), ссылки в которых вручную переписывались скриптом `_translation/fix_ru_links.py`. В них есть непереведённые английские термины/заголовки (например заголовки якорей `#what-is-health-assistant` в `ru/README_ru.md`) и машинные формулировки. **Для реальной установки и работы ориентируйтесь на наши три новых документа в `ru/`**, а не на сырой машинный перевод `INSTALL_ru.md` (где, например, на момент разведки можно было встретить прежнюю логику портов и устаревшее утверждение про обязательность TimescaleDB — см. учебник: в `0001_baseline.py` и `0002_telemetry.py` TimescaleDB проверяется через `_has_timescaledb()` как опциональное расширение, хотя строка `docs/INSTALL.md:462` утверждает обратное).
- Локальные файлы `*_ru.md`, `CONTRIBUTING_GUIDE_RU.md`, `RU_LOCALIZATION_PLAN.md` и `backend/_win_loop.py` **скрыты от `git status` правилами `.git/info/exclude`** (`git check-ignore -v` подтверждает). При этом на отдельной ветке `docs/ru` (коммиты `a71223f4`, `1592913a`) часть таких файлов уже **закоммичена**.
- Опасность: если переключиться на ветку `docs/ru` при наличии незакоммиченных одноимённых untracked-файлов в `ru/`, Git откажет с ошибкой «untracked working tree files would be overwritten by checkout» или смешает версии. Команда `git clean -fdx` уничтожит все локальные русские материалы и `.env`/`_win_loop.py` разом. Перед сменой ветки сделайте архивную копию папки `ru/` вне репозитория. Три новых файла этой ревизии (`LOCALIZATION_AUDIT_RU.md`, `NSI_CLASSIFIERS_AUDIT_RU.md`, `USER_GUIDE_AND_DEPLOYMENT_RU.md`) **тоже попадают под эту локальную маску `*_ru.md` из `.git/info/exclude`** (проверено `git check-ignore -v` и настройкой `core.ignorecase=true`, из-за чего шаблон срабатывает и на заглавные `_RU.md`), поэтому в `git status` они не видны и не попадут в случайный коммит. На диске они есть в `health-assistant/ru/` и связаны ссылками с `ru/README_ru.md`. Если их нужно закоммитить в отдельную ветку — добавляйте принудительно явным путём (`git add -f ru/USER_GUIDE_AND_DEPLOYMENT_RU.md ...`) после проверки, а не массовым `git add -f ru/` (чтобы не затянуть старые 40 машинных переводов).
