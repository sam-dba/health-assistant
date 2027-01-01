# Ревизия русской документации (`/ru`) для upstream 0.18.2

> Ветка `docs/ru` синхронизирована с `feat/ru-locale-upstream-0.18.2` (upstream **0.18.2**, базовый коммит `upstream/main` `e0392bf1`). По правилам проекта вся документация в основной ветке и в PR в upstream пишется на английском, поэтому русские переводы живут только в ветке `docs/ru`.

## Сводка ревизии

- Всего русскоязычных Markdown-файлов до ревизии: **58** (54 перевода английских документов + 4 самостоятельных русских руководства); после ревизии — **59** (добавлен этот отчёт).
- Битых локальных ссылок до ревизии (без учёта блоков кода): **193** → после исправления: **0**.
- Переименовано / перенесено под новую структуру каталогов `docs/` и `ru/`: **27** из 54 переведённых файлов. Все пути переводов теперь зеркалят путь оригинала: `docs/<раздел>/<имя>.md` → `ru/docs/<раздел>/<имя>_ru.md`.
- Исправлено ссылок (пересчитаны относительные пути, разрешены переименования и старые имена каталогов): **208**; удалено битых якорей `#...`: **3**.
- По глубине изменений английского оригинала с базы перевода (`a71223f4`):
  - практически не менялся (сходство ≥ 98%, тело перевода актуально): **26** файлов;
  - частично обновлён (90–97,9%, в файле добавлен блок изменений разделов): **12** файлов;
  - существенно переработан (< 90%, перевод старой редакции + список изменённых/новых разделов оригинала): **16** файлов.

## Что сделано и в чём ограничение контентной сверки

1. Каждый переведённый файл сопоставлен со своим исходным английским документом на коммите `a71223f4` (по ссылке оригинала в шапке) и с актуальным файлом 0.18.2 через карту переименований Git (`git diff -M`) и проверку содержимого.
2. Шапка каждого файла указывает на **существующий** текущий английский оригинал и показывает честный процент сходства оригинала с редакцией на момент перевода.
3. Для всех файлов с изменениями оригинала ≥ 2% добавлен раздел **«Сверка с английским оригиналом 0.18.2»** с точным перечнем новых и удалённых/переименованных заголовков разделов оригинала.
4. Полная повторная вычитка/переперевод тел существенно переработанных оригиналов (например, переписанного корневого `README.md`, `docs/README.md`, `AUTHZ_ROUTE_POLICIES.md`, `AUTHZ_MATRIX.md`, `integrations-framework.md`, `backup-and-migration.md`) автоматически не подменялась: ниже честно отмечены файлы, где тело остаётся переводом прежней редакции, а новые разделы нужно читать по английскому оригиналу.
5. В самостоятельных руководствах обновлены сведения о ветках (`main`/`docs/ru`/PR-ветка), удалённых репозиториях и состоянии локального стенда `0.18.2` на `http://localhost:8090`.

## Реестр переведённых документов

| Русский файл | Текущий английский оригинал | Сходство оригинала с базой | Статус |
|---|---|---:|---|
| [ru/AGENTS_ru.md](./AGENTS_ru.md) | [`AGENTS.md`](../AGENTS.md) | 97,9% | актуален с оговорками (оригинал частично обновлён) |
| [ru/CODE_OF_CONDUCT_ru.md](./CODE_OF_CONDUCT_ru.md) | [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) | 100,0% | актуален по содержанию |
| [ru/CONTRIBUTING_ru.md](./CONTRIBUTING_ru.md) | [`CONTRIBUTING.md`](../CONTRIBUTING.md) | 100,0% | актуален по содержанию |
| [ru/README_ru.md](./README_ru.md) | [`README.md`](../README.md) | 8,2% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/SECURITY_ru.md](./SECURITY_ru.md) | [`SECURITY.md`](../SECURITY.md) | 99,9% | актуален по содержанию |
| [ru/docs/README_ru.md](./docs/README_ru.md) | [`docs/README.md`](../docs/README.md) | 12,9% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/UI_CAPTURE_PIPELINE_ru.md](./docs/UI_CAPTURE_PIPELINE_ru.md) | [`docs/UI_CAPTURE_PIPELINE.md`](../docs/UI_CAPTURE_PIPELINE.md) | 99,0% | актуален по содержанию |
| [ru/docs/dev/AUTHZ_MATRIX_ru.md](./docs/dev/AUTHZ_MATRIX_ru.md) | [`docs/dev/AUTHZ_MATRIX.md`](../docs/dev/AUTHZ_MATRIX.md) | 61,7% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/dev/AUTHZ_ROUTE_POLICIES_ru.md](./docs/dev/AUTHZ_ROUTE_POLICIES_ru.md) | [`docs/dev/AUTHZ_ROUTE_POLICIES.md`](../docs/dev/AUTHZ_ROUTE_POLICIES.md) | 28,9% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/dev/SEED_SOURCES_INTERNAL_ru.md](./docs/dev/SEED_SOURCES_INTERNAL_ru.md) | [`docs/dev/SEED_SOURCES_INTERNAL.md`](../docs/dev/SEED_SOURCES_INTERNAL.md) | 96,8% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/dev/api-layers_ru.md](./docs/dev/api-layers_ru.md) | [`docs/dev/api-layers.md`](../docs/dev/api-layers.md) | 98,1% | актуален по содержанию |
| [ru/docs/dev/api_ru.md](./docs/dev/api_ru.md) | [`docs/dev/api.md`](../docs/dev/api.md) | 83,5% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/dev/architecture_ru.md](./docs/dev/architecture_ru.md) | [`docs/dev/architecture.md`](../docs/dev/architecture.md) | 94,2% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/dev/ci-cd-setup_ru.md](./docs/dev/ci-cd-setup_ru.md) | [`docs/dev/ci-cd-setup.md`](../docs/dev/ci-cd-setup.md) | 95,5% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/dev/clinical-events_ru.md](./docs/dev/clinical-events_ru.md) | [`docs/dev/clinical-events.md`](../docs/dev/clinical-events.md) | 99,0% | актуален по содержанию |
| [ru/docs/dev/cloud-calendars_ru.md](./docs/dev/cloud-calendars_ru.md) | [`docs/dev/cloud-calendars.md`](../docs/dev/cloud-calendars.md) | 100,0% | актуален по содержанию |
| [ru/docs/dev/coding-systems_ru.md](./docs/dev/coding-systems_ru.md) | [`docs/dev/coding-systems.md`](../docs/dev/coding-systems.md) | 100,0% | актуален по содержанию |
| [ru/docs/dev/deployment_ru.md](./docs/dev/deployment_ru.md) | [`docs/dev/deployment.md`](../docs/dev/deployment.md) | 96,2% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/dev/development_ru.md](./docs/dev/development_ru.md) | [`docs/dev/development.md`](../docs/dev/development.md) | 96,1% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/dev/extraction-pipeline_ru.md](./docs/dev/extraction-pipeline_ru.md) | [`docs/dev/extraction-pipeline.md`](../docs/dev/extraction-pipeline.md) | 96,4% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/dev/fhir-r4-facade_ru.md](./docs/dev/fhir-r4-facade_ru.md) | [`docs/dev/fhir-r4-facade.md`](../docs/dev/fhir-r4-facade.md) | 99,3% | актуален по содержанию |
| [ru/docs/dev/integrations-framework_ru.md](./docs/dev/integrations-framework_ru.md) | [`docs/dev/integrations-framework.md`](../docs/dev/integrations-framework.md) | 56,4% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/dev/notification-system_ru.md](./docs/dev/notification-system_ru.md) | [`docs/dev/notification-system.md`](../docs/dev/notification-system.md) | 82,9% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/dev/ontology-catalog_ru.md](./docs/dev/ontology-catalog_ru.md) | [`docs/dev/ontology-catalog.md`](../docs/dev/ontology-catalog.md) | 99,8% | актуален по содержанию |
| [ru/docs/dev/sdk/authoring-and-configuration_ru.md](./docs/dev/sdk/authoring-and-configuration_ru.md) | [`docs/dev/sdk/authoring-and-configuration.md`](../docs/dev/sdk/authoring-and-configuration.md) | 99,6% | актуален по содержанию |
| [ru/docs/dev/sdk/core-concepts_ru.md](./docs/dev/sdk/core-concepts_ru.md) | [`docs/dev/sdk/core-concepts.md`](../docs/dev/sdk/core-concepts.md) | 99,4% | актуален по содержанию |
| [ru/docs/dev/sdk/examples-and-use-cases_ru.md](./docs/dev/sdk/examples-and-use-cases_ru.md) | [`docs/dev/sdk/examples-and-use-cases.md`](../docs/dev/sdk/examples-and-use-cases.md) | 100,0% | актуален по содержанию |
| [ru/docs/dev/sdk/installation-and-modes_ru.md](./docs/dev/sdk/installation-and-modes_ru.md) | [`docs/dev/sdk/installation-and-modes.md`](../docs/dev/sdk/installation-and-modes.md) | 84,9% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/dev/sdk/overview_ru.md](./docs/dev/sdk/overview_ru.md) | [`docs/dev/sdk/overview.md`](../docs/dev/sdk/overview.md) | 74,6% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/dev/sdk/quickstart_ru.md](./docs/dev/sdk/quickstart_ru.md) | [`docs/dev/sdk/quickstart.md`](../docs/dev/sdk/quickstart.md) | 100,0% | актуален по содержанию |
| [ru/docs/dev/sdk/reference_ru.md](./docs/dev/sdk/reference_ru.md) | [`docs/dev/sdk/reference.md`](../docs/dev/sdk/reference.md) | 82,4% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/dev/sdk/security-and-gotchas_ru.md](./docs/dev/sdk/security-and-gotchas_ru.md) | [`docs/dev/sdk/security-and-gotchas.md`](../docs/dev/sdk/security-and-gotchas.md) | 95,9% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/dev/sdk/troubleshooting-and-faq_ru.md](./docs/dev/sdk/troubleshooting-and-faq_ru.md) | [`docs/dev/sdk/troubleshooting-and-faq.md`](../docs/dev/sdk/troubleshooting-and-faq.md) | 100,0% | актуален по содержанию |
| [ru/docs/dev/sdk/versioning-and-migration_ru.md](./docs/dev/sdk/versioning-and-migration_ru.md) | [`docs/dev/sdk/versioning-and-migration.md`](../docs/dev/sdk/versioning-and-migration.md) | 100,0% | актуален по содержанию |
| [ru/docs/dev/seeding-and-demos_ru.md](./docs/dev/seeding-and-demos_ru.md) | [`docs/dev/seeding-and-demos.md`](../docs/dev/seeding-and-demos.md) | 99,4% | актуален по содержанию |
| [ru/docs/dev/state-biomarkers_ru.md](./docs/dev/state-biomarkers_ru.md) | [`docs/dev/state-biomarkers.md`](../docs/dev/state-biomarkers.md) | 99,5% | актуален по содержанию |
| [ru/docs/dev/storage_ru.md](./docs/dev/storage_ru.md) | [`docs/dev/storage.md`](../docs/dev/storage.md) | 100,0% | актуален по содержанию |
| [ru/docs/dev/task-debugging-guide_ru.md](./docs/dev/task-debugging-guide_ru.md) | [`docs/dev/task-debugging-guide.md`](../docs/dev/task-debugging-guide.md) | 98,9% | актуален по содержанию |
| [ru/docs/dev/taxonomy_ru.md](./docs/dev/taxonomy_ru.md) | [`docs/dev/taxonomy.md`](../docs/dev/taxonomy.md) | 99,7% | актуален по содержанию |
| [ru/docs/dev/telemetry-and-aggregation_ru.md](./docs/dev/telemetry-and-aggregation_ru.md) | [`docs/dev/telemetry-and-aggregation.md`](../docs/dev/telemetry-and-aggregation.md) | 100,0% | актуален по содержанию |
| [ru/docs/dev/tenancy-and-user-management_ru.md](./docs/dev/tenancy-and-user-management_ru.md) | [`docs/dev/tenancy-and-user-management.md`](../docs/dev/tenancy-and-user-management.md) | 99,5% | актуален по содержанию |
| [ru/docs/user/ai-system_ru.md](./docs/user/ai-system_ru.md) | [`docs/user/ai-system.md`](../docs/user/ai-system.md) | 80,9% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/user/backup-and-migration_ru.md](./docs/user/backup-and-migration_ru.md) | [`docs/user/backup-and-migration.md`](../docs/user/backup-and-migration.md) | 70,7% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/user/cloud-calendars_ru.md](./docs/user/cloud-calendars_ru.md) | [`docs/user/cloud-calendars.md`](../docs/user/cloud-calendars.md) | 100,0% | актуален по содержанию |
| [ru/docs/user/connect-integrations_ru.md](./docs/user/connect-integrations_ru.md) | [`docs/user/connect-integrations.md`](../docs/user/connect-integrations.md) | 70,3% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/user/export-import_ru.md](./docs/user/export-import_ru.md) | [`docs/user/export-import.md`](../docs/user/export-import.md) | 98,2% | актуален по содержанию |
| [ru/docs/user/getting-started-guide_ru.md](./docs/user/getting-started-guide_ru.md) | [`docs/user/getting-started-guide.md`](../docs/user/getting-started-guide.md) | 96,0% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/user/install_ru.md](./docs/user/install_ru.md) | [`docs/user/install.md`](../docs/user/install.md) | 83,4% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/user/integration-security_ru.md](./docs/user/integration-security_ru.md) | [`docs/user/integration-security.md`](../docs/user/integration-security.md) | 94,2% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/user/integration-troubleshooting_ru.md](./docs/user/integration-troubleshooting_ru.md) | [`docs/user/integration-troubleshooting.md`](../docs/user/integration-troubleshooting.md) | 64,0% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/user/mobile-sync_ru.md](./docs/user/mobile-sync_ru.md) | [`docs/user/mobile-sync.md`](../docs/user/mobile-sync.md) | 79,3% | требует полной переработки новых фрагментов (оригинал существенно изменён) |
| [ru/docs/user/operations_ru.md](./docs/user/operations_ru.md) | [`docs/user/operations.md`](../docs/user/operations.md) | 96,9% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/user/setup-wizard_ru.md](./docs/user/setup-wizard_ru.md) | [`docs/user/setup-wizard.md`](../docs/user/setup-wizard.md) | 95,9% | актуален с оговорками (оригинал частично обновлён) |
| [ru/docs/user/visual-tour_ru.md](./docs/user/visual-tour_ru.md) | [`docs/user/visual-tour.md`](../docs/user/visual-tour.md) | 99,2% | актуален по содержанию |

## Самостоятельные русские документы (не являются переводами конкретного файла)

- [CONTRIBUTING_GUIDE_RU.md](./CONTRIBUTING_GUIDE_RU.md) — руководство по веткам, remotes и правилам ведения русской документации.
- [USER_GUIDE_AND_DEPLOYMENT_RU.md](./USER_GUIDE_AND_DEPLOYMENT_RU.md) — методические рекомендации по установке, запуску с переносом портов через `.env` и совместной работе с соседними сервисами PostgreSQL, аудит интерфейса и классификаторов РФ.
- [NSI_CLASSIFIERS_AUDIT_RU.md](./NSI_CLASSIFIERS_AUDIT_RU.md) — проверка соответствия клинических классификаторов и справочников требованиям НСИ Росздравнадзора/Минздрава (nsi.rosminzdrav.ru).
- [LOCALIZATION_AUDIT_RU.md](./LOCALIZATION_AUDIT_RU.md) — ревизия локализации интерфейса, полноты словарей и проверок перевода.

## Английские документы `docs/` без русского перевода

В ветке `feat/ru-locale-upstream-0.18.2` перечисленные ниже документы из `docs/` (и корневой changelog) не имеют русского перевода — это кандидаты на следующий этап перевода:

- [`docs/dev/README.md`](../docs/dev/README.md)
- [`docs/dev/extraction-gaps.md`](../docs/dev/extraction-gaps.md)
- [`docs/dev/health-connect-type-map.md`](../docs/dev/health-connect-type-map.md)
- [`docs/dev/installation.md`](../docs/dev/installation.md)
- [`docs/dev/security.md`](../docs/dev/security.md)
- [`docs/user/README.md`](../docs/user/README.md)
- [`docs/user/faq.md`](../docs/user/faq.md)
- [`docs/user/glossary.md`](../docs/user/glossary.md)
- [`docs/user/personas.md`](../docs/user/personas.md)
- [`docs/user/troubleshooting.md`](../docs/user/troubleshooting.md)
- `CHANGELOG.md` — ведётся только на английском согласно правилам проекта (Keep a Changelog) и намеренно не переводится.

> Примечание об области ревизии: не переводились также отдельные технические `README.md` внутри `backend/`, `frontend/`, `integrations/` и документация отдельных расширений (`backend/app/extensions/**`), которые не входили в исходный набор перевода `ru/`. Полный список всех английских `.md` файлов репозитория доступен через `git ls-files '*.md'`.

## Контроль ссылок

Все относительные Markdown-ссылки во всех 59 файлах `ru/**/*.md` проверены программно (вне fenced code blocks и inline code): битых локальных ссылок — **0**, целевые файлы существуют в рабочем дереве ветки `docs/ru`.
