# Гайд по контрибуции в Health Assistant (RU)

> **Правило веток для документации (обновлено под 0.18.2).**
> В проекте вся документация в `main` и в PR в upstream ведётся на английском. Русские переводы документации хранятся отдельно в ветке `docs/ru` (реестр: [DOCUMENTATION_AUDIT_RU.md](./DOCUMENTATION_AUDIT_RU.md)). Код локализации и английские правки документации готовятся в `feat/ru-locale-upstream-0.18.2` и отдельной чистой PR-ветке от `upstream/main`. Удалённые репозитории: `gitlab` — Gitea `http://192.168.1.27:3000/ai.lab/health-assistant`, `origin` — форк GitHub `sam-dba/health-assistant`, `upstream` — `health-assistant-io/health-assistant`.


> Актуальность под upstream 0.18.2 и полный реестр переводов: [Ревизия русских документов](DOCUMENTATION_AUDIT_RU.md).

Практическая инструкция: как участвовать в разработке
[health-assistant-io/health-assistant](https://github.com/health-assistant-io/health-assistant),
как оформить Pull Request и когда контрибуция действительно имеет смысл.

Составлено по материалам репозитория: `CONTRIBUTING.md`, `AGENTS.md`,
`.github/PULL_REQUEST_TEMPLATE.md`, `docs/DEVELOPMENT.md`, а также по правилам
защиты ветки `main` (ruleset `ruleset_v1`). Это локальный неофициальный документ —
в апстрим он не отправляется.

---

## 1. Когда контрибуция имеет смысл

Проект в статусе **Beta (0.8.x)**, API и схемы БД могут меняться до 1.0.
Мейнтейнер один (Ilias Chatzopoulos), ревью идёт через обязательные CI-проверки.

**Имеет смысл:**

- **Багфиксы** — особенно с воспроизводимым сценарием и регрессионным тестом.
- **Фичи из опубликованного roadmap** (см. README → Highlights):
  first-party мобильное приложение, углубление биомаркер-аналитики,
  FHIR R4 conformance (`_format=xml`, transaction/batch Bundle, `POST /_search`),
  end-to-end тесты (Playwright/Cypress) пайплайна «документ → извлечение → биомаркеры».
- **Тесты и инфраструктура** — покрытие backend/frontend, улучшение dev-experience.
- **Документация** — исправления и уточнения в `docs/` (на английском!).
- **Интеграции** — новые провайдеры через Integrations SDK (`BaseHealthProvider`,
  `BaseConfigFlow`, `ObservationBuilder`) — лучше сначала обсудить в issue.
- **Переводы интерфейса** — новые локали в `frontend/src/locales/` (только полным
  комплектом, см. §5 «i18n»).

**Не имеет смысла (или сначала обсудите в issue):**

- **Крупные изменения API / схемы БД / архитектуры без предварительного issue** —
  pre-1.0 API нестабилен, мейнтейнер может уже вести такую работу локально
  («Plans, internal process docs… are maintained locally, outside this repository»).
- **Переводы md-документации** — публичные доки ведутся только на английском;
  наши `*_ru.md` собраны в каталоге `ru/` (зеркало структуры `docs/`) и живут
  на форк-локальной ветке `docs/ru`, в PR они не включаются.
- **Изменения общих UI-примитивов** — они живут в отдельной first-party библиотеке
  [`@neuronection/assistant-ui`](https://github.com/neuronection/assistant-ui);
  расширять её нужно в её репозитории, а не форкать в этом.
- **Косметические правки** (переформатирование чужого кода, «стайл-фиксы») —
  стиль фиксируется `ruff format` и линтером, ручные перестилки создают шум.
- **Всё, что нарушает ground rules** (§3): код без тестов, секреты в репо,
  комментарии в коде без запроса.

> Практическое правило: изменение больше пары файлов или затрагивающее API/схему —
> сначала откройте issue (или прокомментируйте существующий) и дождитесь реакции
> мейнтейнера. Мелкие багфиксы и тесты можно сразу оформлять PR.

---

## 2. Подготовка: форк и окружение

### 2.1. Форк и remotes

1. На GitHub нажмите **Fork** в репозитории `health-assistant-io/health-assistant`.
2. Перенастройте локальный клон (клонировали апстрим — сделайте его `upstream`,
   а своим `origin` назначьте форк):

```bash
cd health-assistant
git remote rename origin upstream
git remote add origin git@github.com:<ваш-логин>/health-assistant.git
git fetch origin
```

3. Поддерживайте `main` синхронизированным с апстримом:

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

> В репозитории мейнтейнера remote `origin` — это его **приватное зеркало**;
> в публичный репозиторий он пушит через remote `github`. На ваш форк это не
> влияет: работайте со своим `origin` + `upstream` по схеме выше.

### 2.2. Dev-окружение

Требования: Python 3.12+, Node 26+, Docker (для dev-БД), PostgreSQL с TimescaleDB
(даёт `docker/docker-compose.dev-db.yml`).

```bash
# Поднять dev-БД (TimescaleDB) — нужна и для тестов backend
docker compose -f docker/docker-compose.dev-db.yml up -d

# Вариант А: весь dev-стек одной командой (honcho: backend + worker + beat +
# flower + frontend). Создаст venv, поставит зависимости, накатит миграции.
./scripts/run-dev.sh
# Frontend: http://localhost:3000 · API docs: http://localhost:8000/docs

# Вариант Б: вручную по частям
cd backend && uv sync && uv run pytest && uv run ruff check .
cd frontend && npm ci && npm run build && npm run lint
```

---

## 3. Ground rules (обязательные правила проекта)

Из `CONTRIBUTING.md` и `AGENTS.md` — нарушение этих правил = отклонённый PR:

1. **Никогда не коммитьте непроверенный код.** Перед каждым коммитом — локальный
   «verification gate» (§5); тесты на новое поведение идут **в том же коммите**.
2. **Документация поставляется вместе с кодом.** Изменения поведения/схемы/API
   обновляют `docs/` и `CHANGELOG.md` (секция `## [Unreleased]`) в том же коммите.
   Поставляемая фича также обновляет `docs/capabilities.json`.
3. **Без комментариев в коде**, если не запрошено; стиль — как в окружающем коде;
   Google-style docstrings на публичных API.
4. **Секреты не коммитятся.** `.env` в gitignore; никаких ключей/токенов/личных
   данных в коде, тестах и доках (CI-гейт `gitleaks` проверяет всю историю).
5. **Tenant-изоляция — жёсткая**: каждый запрос фильтрует `tenant_id`; роль `USER`
   дополнительно ограничена своими записями. Мутации JSONB — через
   `flag_modified(obj, "field")` до commit.
6. **Общие UI-примитивы** — только из `@neuronection/assistant-ui`, стилизация
   через токены `--as-*`.
7. **AI-изменения** следуют AI/architecture-докам репо: структурированные выходы,
   аудируемые вызовы, валидация вывода модели по схеме. AI никогда не пишет в
   клиническую запись напрямую (human-in-the-loop).

---

## 4. Цикл изменения (рабочий процесс)

```bash
# 1. Свежая ветка от main
git switch main && git pull --ff-only upstream main
git switch -c fix/short-description        # или feat/..., docs/...

# 2. Код + тесты (+ docs + CHANGELOG) — одним логическим изменением

# 3. Локальные проверки (§5) — все зелёные

# 4. Коммит(ы) и push в СВОЙ форк
git push -u origin fix/short-description

# 5. Открыть PR в main апстрима (§6)
```

- **Одна ветка = одно логическое изменение = один PR.** Не смешивайте рефакторинг
  с фичей, не включайте «заодно поправил».
- **Никогда не пушьте в `main`**: прямые пуши отклоняются ruleset'ом (`GH013`),
  изменения попадают в `main` только через PR. Auto-merge выключен.
- Коммиты — атомарные, с понятными сообщениями; changelog-запись — в `## [Unreleased]`.

---

## 5. Локальный verification gate (перед каждым PR)

| Область | Команды |
|---|---|
| Backend lint/format | `cd backend && ruff check && ruff format` |
| Backend тесты | `cd backend && ./run-tests.sh` (нужна мигрированная тестовая БД из `docker-compose.dev-db.yml`; `conftest.py` сам накатывает `alembic upgrade head`) |
| Frontend сборка+линт | `cd frontend && npm run build && npm run lint` (build = `tsc` strict + `vite build`) |
| Frontend тесты | `cd frontend && npm run test` (vitest, 100+ co-located файлов) |
| i18n (если трогали строки UI) | `python3 scripts/translations/check_translations.py` + `scripts/translations/inventory.py --check`; все локали (`el`, `es`, `de`, `fr`, `zh-Hans`) должны быть CLDR-полными относительно `en.json` |
| Install-путь (если трогали install/docker) | `bash scripts/install.selftest.sh` (офлайн, без Docker daemon) |

**i18n — четыре стены защиты:** гейт словарей, `frontend/src/tests/i18n.audit.test.ts`,
`backend/tests/test_frontend_i18n_keys.py`, `inventory.py --check`. Никогда не
оставляйте английский `defaultValue` вместо ключа — пользователю отрендерится
сырой ключ.

---

## 6. Оформление Pull Request

### 6.1. Шаблон (`.github/PULL_REQUEST_TEMPLATE.md`)

PR должен содержать три секции:

```markdown
## What changed
<!-- Один абзац: проблема и изменение. -->

## Verification
- [ ] Verification gate репозитория зелёный (укажите команду/результат)
- [ ] Доки обновлены в том же коммите (`docs/`, `CHANGELOG.md` `[Unreleased]`)
- [ ] Нет секретов, внутренних путей, приватных хостов, персональных данных
- [ ] Публичные тексты/доки проверены на границу публичности

## Notes for reviewers
<!-- Риски, follow-ups, решения. Никогда не включайте креды. -->
```

### 6.2. Обязательные проверки CI (ruleset `ruleset_v1`)

Ветка `main` защищена: PR мержится только когда **все 6 проверок зелёные** и
ветка **up-to-date** с `main`:

1. `Run Test Suite / Run Backend Pytest Suite`
2. `Run Test Suite / Run Frontend Lint & Build Test`
3. `Run Test Suite / Run Frontend Vitest Suite`
4. `pip-audit (backend)`
5. `pnpm audit (frontend)`
6. `gitleaks (repo history)`

Дополнительно: обязательных approve не требуется (zero required approvals),
bypass-акторов нет, merge/squash/rebase разрешены, auto-merge выключен —
мержит мейнтейнер после ревью.

### 6.3. Если CI упал или main ушёл вперёд

```bash
git fetch upstream
git rebase upstream/main      # или merge upstream/main — по вкусу
# ... исправления ...
git push --force-with-lease origin <ветка>
```

### 6.4. Чек-лист перед отправкой PR

- [ ] Одно логическое изменение; ветка от свежего `upstream/main`.
- [ ] Тесты на новое поведение добавлены в том же коммите.
- [ ] `ruff check && ruff format` чисто; `./run-tests.sh` зелёный.
- [ ] `npm run build && npm run lint` зелёные (+ vitest).
- [ ] `CHANGELOG.md` → `## [Unreleased]` обновлён (для user-visible изменений).
- [ ] `docs/` и `docs/capabilities.json` обновлены, если менялось поведение.
- [ ] i18n-гейты пройдены, если менялись строки UI.
- [ ] Нет секретов/внутренних путей/персональных данных; нет `*_ru.md` и `.env`
      в коммите (они исключены локально через `.git/info/exclude`).
- [ ] PR-шаблон заполнен полностью.

---

## 7. Полезные ссылки

- Репозиторий: https://github.com/health-assistant-io/health-assistant
- Правила: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` (уязвимости —
  только через GitHub private vulnerability reporting, не публичными issue!)
- Разработка: `docs/DEVELOPMENT.md` (RU: `ru/docs/DEVELOPMENT_ru.md`),
  `docs/ARCHITECTURE.md` (RU: `ru/docs/ARCHITECTURE_ru.md`)
- Установка: `docs/INSTALL.md` (RU: `ru/docs/INSTALL_ru.md`)
- Библиотека UI: https://github.com/neuronection/assistant-ui
- Поддержка автора: https://buymeacoffee.com/neuronection