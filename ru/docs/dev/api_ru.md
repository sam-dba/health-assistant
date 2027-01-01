> **Неофициальный русский перевод** — ветка `docs/ru` (соответствует коду ветки `feat/ru-locale-upstream-0.18.2`, upstream **0.18.2**).
> Оригинал: [`docs/dev/api.md`](../../../docs/dev/api.md) · Полный реестр ревизии: [Ревизия русских документов](../../DOCUMENTATION_AUDIT_RU.md).
> Статус сверки с оригиналом 0.18.2: **требует полной переработки новых фрагментов (оригинал существенно изменён)** (сходство текста оригинала с редакцией базы `a71223f4`: **83,5%**).

### Сверка с английским оригиналом 0.18.2

Тело ниже — перевод прежней редакции. Перед использованием сверяйте перечисленные ниже изменения с английским оригиналом.

- Прежний путь оригинала: `docs/API.md` → текущий путь: `docs/dev/api.md`.
- Совпадение текста оригинала с версией на момент перевода (`a71223f4`): **83,5%**.
- Новые или переименованные заголовки разделов оригинала (10): «`me/api-tokens` — scoped personal access tokens»; «`integration-principals` — scoped service identities»; «`me` and `users` — identity and user administration»; «Per-tenant SSO config — `/admin/tenants/{tenant_id}/sso`»; «SCIM tokens — `/admin/tenants/{tenant_id}/scim-tokens`»; «`auth/sso` — per-tenant OIDC sign-in»; «`scim/v2` — SCIM 2.0 directory surface»; «CGM analytics»; «`ai` — provider/model/task-assignment CRUD»; «`chat` — chatbot, Magic Fill, HITL, transcription».
- Удалённые или переименованные прежние заголовки оригинала (9): «`me/api-tokens` — scoped personal access tokens (Program Phase 12C2B)»; «`integration-principals` — scoped service identities (Program Phase 13)»; «`users`»; «Per-tenant SSO config (Program Phase 12B) — `/admin/tenants/{tenant_id}/sso`»; «SCIM tokens (Program Phase 12B) — `/admin/tenants/{tenant_id}/scim-tokens`»; «`auth/sso` — per-tenant OIDC sign-in (Program Phase 12B)»; «`scim/v2` — SCIM 2.0 directory surface (Program Phase 12B)»; «`ai-config` — provider/model/task-assignment CRUD»; «`ai-assistance` — chatbot, Magic Fill, HITL, transcription».
- Для точного содержания этих разделов используйте английский оригинал: [`docs/dev/api.md`](../../../docs/dev/api.md).

# Health Assistant — справочник REST API

REST API Health Assistant предоставляет клинический и операционный
интерфейс платформы в формате JSON. Это основной API для **веб-фронтенда
и мобильного приложения-компаньона**. Каждый эндпоинт **привязан к тенанту**
(вы видите только строки, у которых `tenant_id` совпадает с вашим, за
исключением `SYSTEM_ADMIN`), а большинство маршрутов, привязанных к пациенту,
дополнительно проверяют право собственности для роли `USER`.

> **Внешним интеграторам:** этот роутер **не** является публичным API. Он
> возвращает JSON в формате ORM и предназначен только для встроенных клиентов.
> Для интеграции внешней системы используйте [FHIR R4 фасад](../../../docs/dev/fhir-r4-facade.md)
> (`/api/v1/fhir/R4/*`) с OAuth2 client-credentials + SMART-on-FHIR scopes
> — см. [API Access Layers](../../../docs/dev/api-layers.md) для руководства по выбору.

**Base URL:** `http://localhost:8000/api/v1`
**Интерактивная документация (при запуске):** `http://localhost:8000/docs` (Swagger) и `http://localhost:8000/redoc`
**Поверхность взаимодействия FHIR R4:** `/api/v1/fhir/R4/*` — см. [FHIR_R4_FACADE.md](../../../docs/dev/fhir-r4-facade.md)

> В данном справочнике описаны все модули роутеров, смонтированные в
> `backend/app/api/v1/endpoints/`. Каждый раздел соответствует тегу/группировке FastAPI.
> 464 обработчика HTTP/WS в 60 модулях роутеров (включая управление клиентами `oauth`).
> Для актуального рендеринга OpenAPI откройте `http://localhost:8000/docs`,
> пока сервер запущен.

## Содержание

- [Аутентификация и авторизация](#authentication--authorization) — JWT, привязка к тенанту/пациенту, лимиты запросов
- [OAuth2 — аутентификация клиентов FHIR-фасада](#oauth--fhir-facade-client-auth-oauth2--smart) — client-credentials + SMART scopes для внешних систем
- [Быстрый старт — типовые сценарии](#quick-start--common-flows) — вход → список → загрузка → извлечение → подписка
- [Идентичность и доступ](#identity--access) — `users`, `tenants`, `settings`, `admin`, `admin/tenants`, `admin/integrations`
- [Клиническая карта пациента](#patient-clinical-record) — `patients`, `patients/{id}/layouts`, `observations`, `examinations`, `documents`, `clinical-events`
- [Лечения и оповещения](#treatments--alerts) — `medications`, `allergies`, `vaccines`, `notifications`, `notification-rules`
- [Каталоги и справочные данные](#catalogs--reference-data) — `catalogs`, `biomarkers`, `concepts`+`concept-edges`, `anatomy`, `search`+`instances`
- [Аналитика](#analytics) — `analytics` (поверхность чтения), `telemetry` (точка приёма данных)
- [ИИ](#ai) — `ai-config`, `ai-assistance`
- [Интеграции](#integrations) — обнаружение, OAuth, инстансы, входящие вебхуки / API-прокси
- [Операции](#operations) — `task-monitor`, `ws`, `export`, `import`, `doctors`, `organizations`
- [FHIR R4 фасад](#fhir-r4-facade) — каноническая поверхность взаимодействия (20 типов ресурсов)
- [Обработка ошибок](#error-handling) — доменные исключения, таблица кодов состояния
- [См. также](#see-also)

---

## Аутентификация и авторизация

> Модель безопасности по поверхностям (какие эндпоинты публичные,
> семантика cookie/CSRF, классы пользовательских клиентов, включая
> учётные данные устройства/машины для HMAC-интеграций, и известные
> пробелы) зафиксированы в [SECURITY.md](../../../SECURITY.md).

### JWT

**Клиенты браузера (SPA) — режим cookie:** веб-клиент
аутентифицируется с помощью HttpOnly-cookie, устанавливаемых эндпоинтами
аутентификации; **токены никогда не хранятся в `localStorage`/`sessionStorage`**
для браузерных клиентов.

| Cookie | Value | Flags |
|---|---|---|
| `ha_access` (`__Host-ha_access` when `HA_COOKIE_SECURE=true`) | JWT сессии доступа | `HttpOnly; SameSite=Lax; Secure` (при наличии флага); `Path=/` |
| `ha_refresh` | JWT обновления | `HttpOnly; SameSite=Lax; Secure`; `Path=/api/v1/auth` |
| `ha_csrf` | случайный CSRF-секрет | **доступный для JS** (не HttpOnly); `SameSite=Lax`; `Path=/` |

`POST /auth/login`, `/auth/setup`, `/auth/demo-login`, `/auth/refresh`
(а также эндпоинты переключения тенанта) устанавливают тройку; `POST /auth/logout` и
`/auth/logout-all` удаляют её. В этом проходе **токены также продолжают
возвращаться в JSON-теле** — личные API-клиенты (Android-приложение, CLI-скрипты)
используют их; браузерный клиент игнорирует тело и работает через куки.

**CSRF (двойная отправка):** любой не-GET запрос к `/api/*`, несущий
сессионные куки, должен дублировать значение куки `ha_csrf` в заголовке
`X-CSRF-Token` — несоответствие или отсутствие дают `403`. Запросы с заголовком
`Authorization` (Bearer-клиенты) освобождены, как и auth-эндпоинты
инициализации (`login` / `refresh` / `register` / `setup` / `demo-login`) и
health/docs.

**Клиенты пользователей — Bearer:** продолжайте отправлять заголовок:

```
Authorization: Bearer <your-jwt-token>
```

Куки и Bearer принимаются везде (`get_token` сначала проверяет
куку); HMAC-мост Android/интеграций не изменён.

Сессионные JWT — HS256, несут `user_id`, `tenant_id`, `role`, `sub`,
claim `token_kind="session"` и `jti`, зарегистрированный в серверном
хранилище сессий — поэтому `logout`, удаление пользователя и смена роли
вступают в силу немедленно (а не по истечении срока действия токена).
Срок действия по умолчанию — **1 час** (`HA_AUTH_ACCESS_TTL_MINUTES`);
токены обновления типизированы (`token_kind=refresh`), отслеживаются по jti,
ротируются при каждом использовании (ротация также обновляет куки) и
**никогда** не принимаются как bearer-учётные данные. Токены обновления
повторно валидируют строку пользователя из БД (существование + `is_active` +
текущая роль/тенант) при каждом использовании.
Браузеры передают токен обновления через куку `ha_refresh` (тело необязательно);
`get_session_user_ws` — WebSocket-вариант, читает токен из куки
`ha_access` **или** из субпротокола `Sec-WebSocket-Protocol`
`["bearer", <jwt>]` (фолбэк через query-строку `?token=` удалён — query-строки
попадают в логи прокси). WS-handshake дополнительно проверяет `Origin`
браузера по настроенному allow-list (`HA_WS_ALLOWED_ORIGINS`, по умолчанию
same-origin + список CORS) и отклоняет всё остальное с кодом `1008`.

**Ключи подписи (разделение ключей по назначению):** JWT подписываются
ключами по назначению — `HA_SESSION_KEY` подписывает токены семейства
session (session/api/invite/download), а `HA_REFRESH_KEY` — только токены
обновления; верификация привязана к семейству, поэтому токен, подписанный
«неверным» ключом, всегда отклоняется. Fernet-ключ `HA_DATA_KEY` шифрует
секреты на диске и никогда ничего не подписывает. Серверы должны задать
все три через env (слабые/отсутствующие/общие значения не позволяют
запуститься) — см. примечание о разделении ключей в
[INSTALL.md](../../../docs/user/install.md#security-checklist).

### Ограничение по тенанту и пациенту

Каждый аутентифицированный запрос несёт `tenant_id` (из JWT). Все
эндпоинты list/read/write **ограничены по тенанту** — вызывающая сторона видит
только строки, чей `tenant_id` совпадает с её собственным. Межтенантовые
вызовы возвращают `404` (а не `403`), чтобы не раскрывать существование
строки в другом тенанте. Сознательное исключение — роль
**`SYSTEM_ADMIN`**, обходящая фильтр тенанта (операторская
видимость — см. [TENANCY_AND_USER_MANAGEMENT.md](../../../docs/dev/tenancy-and-user-management.md)).

Для эндпоинтов, привязанных к пациенту (всё, что принимает `patient_id`), вызывающая сторона с ролью `USER` должна дополнительно являться связанным пользователем данного пациента (`Patient.user_id == current_user.user_id`) или иметь **активное разрешение care-team** на этого пациента; `ADMIN` и `MANAGER` видят всех пациентов в своём тенанте (тенант с `manager_scope=assigned` ограничивает своих MANAGER только собственными пациентами + выданными разрешениями). Каноническая проверка — `check_patient_access` в `app/services/auth/access.py` — ранги разрешений: `read` < `write` < `admin`, и разрешение `read` никогда не покрывает операцию записи. См. [TENANCY_AND_USER_MANAGEMENT.md §2b](../../../docs/dev/tenancy-and-user-management.md).

### Ограничение частоты запросов

Эндпоинты аутентификации ограничены по IP клиента через счётчики фиксированного окна Redis (`app/core/rate_limit.py`). При недоступности Redis ограничение снимается (degrade open). IP клиента учитывает `X-Forwarded-For` **только** до `HA_TRUSTED_PROXY_COUNT` (по умолчанию `0` = прямое подключение, заголовок игнорируется) — установите значение, равное глубине вашей цепочки прокси, чтобы подделанные заголовки не могли создавать новые окна.

| Endpoint | Cap |
|---|---|
| `POST /auth/login` | 20 / minute |
| `POST /auth/register` | 5 / minute |
| `POST /auth/refresh` | 30 / minute |
| `POST /auth/invite` | 10 / minute |
| `POST /auth/mfa/verify` | 20 / minute |
| `POST /auth/mfa/enroll` | 10 / minute |
| `POST /auth/passkeys/options` | 20 / minute |
| `POST /auth/passkeys/verify` | 20 / minute |
| `POST /auth/step-up/passkeys/options` | 10 / minute |
| `POST /auth/step-up/passkeys/verify` | 10 / minute |

### `auth` — вход, регистрация, приглашение, токены

| Method | Path | Body | Response | Notes |
|---|---|---|---|---|
| `POST` | `/auth/login` | `OAuth2PasswordRequestForm` (`username`, `password`) | `TokenResponse` | Выдаёт access + refresh JWT. |
| `POST` | `/auth/setup` | `SetupRequest` (`email`, `password`, `tenant_name`, `setup_token?`) | `TokenResponse` | Bootstrap первого запуска — создаёт начальный тенант + `SYSTEM_ADMIN`. Доступно только до инициализации (410 после). Защищено одноразовым setup token на всех non-dev инстансах, включая localhost (см. `app/core/setup_token.py`). |
| `POST` | `/auth/register` | `UserRegister` | `UserResponse` | **Присоединение** к существующему тенанту — требуется `tenant_id` + валидный **одноразовый** `invite_token` JWT (потребляется атомарно при первом использовании; TTL ограничен 30 днями). Приглашение валидируется *до* проверки существования email, чтобы неавторизованные вызывающие не могли перечислять email-адреса. Bootstrap находится на `/auth/setup`. |
| `POST` | `/auth/invite` | (none; query: `tenant_id?`, `email?`, `role=user\|manager\|admin`, `expires_days=7`, ограничен 30) | `{invite_token, tenant_id, role, expires_in_days}` | Только `ADMIN` / `MANAGER` / `SYSTEM_ADMIN`. Не-`SYSTEM_ADMIN` может выдавать токены только для собственного тенанта. Токены одноразовые; `SYSTEM_ADMIN` не может быть выдан через приглашение. |
| `GET` | `/auth/validate` | (none) | `{valid: true, user_id}` | Лёгкая проверка, что JWT всё ещё валиден. |
| `GET` | `/auth/setup-status` | (none) | `{initialized: bool, …}` | Выполнен ли setup первого запуска (управляет редиректом страницы логина на мастер настройки). |
| `POST` | `/auth/refresh` | `{refresh_token}` (необязательно для браузеров — используется cookie `ha_refresh`, если в теле запроса его нет) | `TokenResponse` | **Ротация** refresh token (ротация также обновляет тройку cookie) и повторная валидация строки пользователя из БД: удалённые/деактивированные пользователи отклоняются, а новые claims (email/tenant/role) перестраиваются из базы данных — смена роли вступает в силу при следующем refresh. Сессии переключённого SYSTEM_ADMIN сохраняют + повторно валидируют целевой тенант. |
| `POST` | `/auth/logout` | `{refresh_token}` (необязательно для браузеров — cookie fallback) | `{revoked: true}` | Отозывает `jti` представленного refresh token **и** `jti` активного access token вызывающего — сам носитель прекращает работать немедленно. Очищает сессионные cookie. Защищено CSRF для cookie-сессий (double submit). |
| `POST` | `/auth/logout-all` | (none) | `{revoked: <count>}` | Отозывает все refresh **и** сессионные access token для вызывающего пользователя и инкрементирует `token_version` — все носители аккаунта прекращают действовать, включая носитель вызывающего (нужно войти заново). Для «выйти с других устройств, но остаться в сессии» используйте `POST /me/sessions/revoke-others`. |
| `POST` | `/auth/step-up` | `StepUpRequest` (`action`, `password?`, `code?`) | `{action, methods, issued_at, expires_at, expires_in}` | **Step-up re-authentication** (программа 12C1) для пяти чувствительных действий: `role_change`, `export`, `break_glass`, `grant_admin`, `mfa_change`. Факторы — собственные аккаунта: локальный пароль, если он задан, TOTP/реcovery, если MFA зарегистрирован (оба, если оба существуют); аккаунт только с SSO может использовать свежий второй фактор, подтверждённый IdP (`methods: ["federated"]`). Записывает family-bound proof (`stepup:{fid}:{action}`, окно 10 минут, одно действие, одна sign-in family) — см. типизированные отказы ниже. Ограничение частоты (10/мин на IP); аудит (`auth.step_up`). |

**Типизированные отказы step-up.** Защищённое действие без действующего доказательства аутентификации возвращает
`403 {"code": "step_up_required", "action": "<action>", "expires_in": 600}`
(`methods` включается, когда в теле запроса отсутствует фактор); аккаунт
без какого-либо пригодного фактора возвращает
`403 {"code": "step_up_unavailable", "action": …, "reason": "no_factor" |
"no_session_family" | "account_unavailable"}`. Неверные пароли/коды
возвращают `401`. Защищённые поверхности: `PUT /users/{id}` — только когда
роль действительно меняется, `POST /export` (любой scope),
`POST /admin/access-elevations` и его `/approve` (deny/revoke лишь сужают
доступ и остаются незащищёнными), `POST /patients/{id}/access` (+ `PATCH`,
повышающий grant до `admin`), и любое изменение фактора
(`POST /me/mfa/enroll`, `POST /me/mfa/confirm`, маршруты добавления/удаления
`/me/mfa/passkeys` — `mfa_change`). Зарегистрированный passkey может
подтвердить те же действия на `POST /auth/step-up/passkeys/{options,verify}`
(`methods: ["webauthn"]`). Обычные операции чтения никогда не требуют
доказательства.

#### TOTP MFA

Необязательная двухфакторная аутентификация на аккаунт (RFC 6238 TOTP — SHA1,
6 цифр, шаг 30 с, допуск ±1 шаг; любое приложение-аутентификатор работает
через стандартный URI провижининга `otpauth://`). Общий секрет хранится
**в зашифрованном виде в состоянии покоя в рамках семейства `HA_DATA_KEY`**
(Fernet, префикс `enc::` — никогда не в открытом виде); 8 одноразовых кодов
восстановления хешируются bcrypt так же, как пароли, и показываются ровно один
раз при регистрации. MFA защищает **только вход** — действующие сессии и
Bearer-клиенты (Android-приложение, OAuth-фасады) не затрагиваются.

Поток входа при активной MFA: `POST /auth/login` с верными учётными данными
возвращает **401** с машиночитаемым вызовом вместо токенов —
`{"detail": "mfa_required", "mfa_token": "<JWT>", "enrollment_needed": false}`.
`mfa_token` — это выделенный вид JWT `mfa_challenge` (семейство ключей сессии,
TTL 5 минут, одноразовый — потребляется при первой успешной верификации;
взаимоисключаем с токенами сессии и никогда не аутентифицирует API).
`POST /auth/mfa/verify` с `{mfa_token, code}` (TOTP или код восстановления)
выдаёт обычную сессию (тройка cookie + токены в теле). **Неверные коды
учитываются в счётчике блокировки аккаунта** (тот же счётчик, что и для
неверных паролей — 5 попыток ⇒ 423 на 15 мин); счётчик сбрасывается при
успешном пароле и повторно при прохождении вызова.

Принудительная MFA со стороны администратора (`mfa_enforced`, «введена для
использования институтом»): следующий вызов при входе члена содержит
`enrollment_needed: true` только когда у аккаунта нет фактора (TOTP или
passkey); `POST /auth/mfa/enroll` (с токеном вызова) возвращает одноразовый
пакет провижининга, а вызов верификации подтверждает регистрацию и выполняет
вход одним шагом.

Политика безопасности тенанта: тот же поток вызова срабатывает, когда
**политика тенанта** включает роль вызывающего в `mfa_required_roles` — и для
входов `SYSTEM_ADMIN` всегда (эта роль никогда не может отменить MFA;
bootstrap-сессия из `POST /auth/setup` — единственная сессия до регистрации).
Политика также может требовать MFA без какого-либо флага на аккаунте, поэтому
карточка отключения на `/me/mfa` отказывает, пока политика включает роль
вызывающего. См. [tenants](#tenants--tenant-self-service) для поверхности
политики; политика сессий (окна idle/max-age, лимит одновременных сессий,
IP-allowlist) применяется при верификации, обновлении и выдаче с типизированными
отказами `session_idle_expired` / `session_max_age_expired` / `ip_not_allowed`.

| Метод | Путь | Авторизация | Тело | Ответ | Примечания |
|---|---|---|---|---|---|
| `POST` | `/auth/mfa/verify` | нет (challenge token) | `MFAVerifyRequest` (`mfa_token`, `code`) | `TokenResponse` | Отвечает на challenge при входе. Challenge одноразовый; 401 при неверном коде, 423 при срабатывании блокировки аккаунта. Ограничение частоты (20/мин на IP, окно на аккаунт). |
| `POST` | `/auth/mfa/enroll` | нет (challenge token) | `{mfa_token}` | `MFAEnrollResponse` | Принудительное включение MFA — только если challenge при входе содержал `enrollment_needed: true` (иначе 400). |

Самостоятельное управление (настройки → Безопасность), размещено под `/me` рядом с `/me/sessions` (идентификация):

| Метод | Путь | Авторизация | Тело | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/me/mfa` | любой | — | `MFAStatusResponse` | `{enabled, enforced, pending}` — управляет карточкой в настройках. |
| `PATCH` | `/me/password` | любой | `{current_password, new_password}` | `204` | Смена пароля. Неверный текущий пароль учитывается в общей блокировке входа; при успехе увеличивается `token_version` и отзываются все семейства токенов, поэтому вызывающий должен войти заново. Ограничение частоты (5/мин на IP). |
| `GET` | `/me/sessions` | любой | — | список строк сессий | Активные семейства входов: `id`, `client_label`, `ip`, `user_agent`, `last_seen_at` (отметка активности с троттлингом ≥60 с), `created_at`, `expires_at`, `absolute_expires_at`, и `current` для семейства, обслуживающего текущий запрос. |
| `DELETE` | `/me/sessions/{session_id}` | любой | — | `{revoked: true}` | Отзыв семейства одного устройства (его цепочка refresh-токенов прекращается сразу; отзыв собственного семейства также отзывает его bearer). Скрытый 404 для семейства, не принадлежащего вызывающему. |
| `POST` | `/me/sessions/revoke-others` | любой | — | `{revoked: <count>}` | Выход со всех устройств **кроме** текущего — без увеличения `token_version`, поэтому вызывающий продолжает работать (в отличие от `/auth/logout-all`). Записывается в журнал аудита (`session.revoke_others`). |
| `POST` | `/me/mfa/enroll` | любой + step-up `mfa_change` | — | `MFAEnrollResponse` | Одноразовый payload настройки (secret + URI otpauth + коды восстановления); остаётся pending до подтверждения. 409, если уже активно; 403 `step_up_required` (действие `mfa_change`, `methods` с перечислением допустимых факторов) без доказательства — зарегистрированный TOTP secret сам по себе является фактором step-up, поэтому настройка не может быть самовольно авторизована простой сессией. Записывается в журнал аудита как `mfa.enroll`. |
| `POST` | `/me/mfa/confirm` | любой + step-up `mfa_change` | `{code}` | `MFAStatusResponse` | Проверка кода по pending secret ⇒ активно. 403 `step_up_required` без доказательства; 400 при неверном коде. Записывается в журнал аудита как `mfa.confirm`. |
| `DELETE` | `/me/mfa` | любой | `{password}` | `MFAStatusResponse` | Удаление TOTP с подтверждением по паролю. **403, пока `mfa_enforced` или применяется роль из политики тенанта и не остаётся другого фактора** (зарегистрированный passkey сохраняет MFA-условие); требование администратора/политики не может быть отменено самостоятельно. Записывается в журнал аудита как `mfa.disable`. |

Принудительное включение администратором — `PATCH /admin/tenants/{tenant_id}/users/{user_id}/mfa` с
`{"enforced": true|false}` (`ADMIN` в своём тенанте, `SYSTEM_ADMIN`
в любом; `MANAGER`/`USER` получают 403). Записывается в журнал аудита как `user.mfa_enforce`
со старыми/новыми значениями. Снятие требования никогда не удаляет зарегистрированный secret.
`GET /users` и список пользователей тенанта предоставляют булевы `mfa_enabled` / `mfa_enforced`
для админ-интерфейса.

#### Passkeys / WebAuthn (program 12C2)

Passkeys — это учётные данные WebAuthn Level 2 (платформенные аутентификаторы, такие как Touch ID/Windows Hello, или переносные ключи безопасности), хранящиеся в `webauthn_credentials` (только открытый ключ + счётчик подписи — закрытый ключ никогда не покидает аутентификатор). Они являются **вторым фактором и способом входа**: утверждение с подтверждением пользователя удовлетворяет политику MFA тенанта так же, как и TOTP, и при входе по паролю предлагаются оба способа. Каждая церемония требует **подтверждения пользователя** и использует **одноразовый пятиминутный** challenge, хранящийся в горячем слое (потребляется до проверки подписи, поэтому повторное использование не срабатывает даже после некорректной попытки).

**Настройка relying party.** Задайте `HA_WEBAUTHN_RP_ID` (голый регистрируемый домен) и `HA_WEBAUTHN_ORIGIN` (список точных origins страниц через запятую; https вне development/test). В development/test значения по умолчанию — origins из `FRONTEND_URL`/`APP_URL` с `localhost` в качестве RP id; в любой другой среде неконфигурированный экземпляр отвечает `503
{"detail":{"code":"webauthn_not_configured"}}`. Несоответствие RP/origin, отсутствие подтверждения пользователя, неизвестные учётные данные, повторённые/истёкшие challenge и регрессия счётчика подписи — типизированные отказы, описанные ниже.

Регистрация (аутентифицированный запрос; требуется свежее доказательство step-up `mfa_change` — пароль/TOTP или существующий passkey):

| Метод | Путь | Тело | Ответ | Примечания |
|---|---|---|---|---|
| `POST` | `/me/mfa/passkeys/options` | — | `{options, expires_in}` | `options` — объект `PublicKeyCredentialCreationOptions`: передайте его как `navigator.credentials.create({publicKey: options})`. `excludeCredentials` содержит уже зарегистрированные учётные данные; UV обязателен. 403 `step_up_required` (действие `mfa_change`) без доказательства. |
| `POST` | `/me/mfa/passkeys/verify` | `{credential, name}` | `PasskeyResponse` | `credential` — JSON `PublicKeyCredential` (`{id, rawId, type, response:{clientDataJSON, attestationObject, transports?}}`). Проверяет аттестацию по настроенным RP/origins, требует UV, сохраняет учётные данные. `409 webauthn_credential_exists`, если уже зарегистрированы; `400 webauthn_invalid_response` / `webauthn_challenge_expired`. Записано в журнал аудита `mfa.passkey_register`. |
| `GET` | `/me/mfa/passkeys` | — | `{items: PasskeyResponse[]}` | `id`, `name`, `transports`, `aaguid`, `backup_eligible`, `backup_state`, `created_at`, `last_used_at`, `disabled`. Ключевой материал не возвращается. |
| `DELETE` | `/me/mfa/passkeys/{credential_id}` | — | `204` | Требуется доказательство `mfa_change`. Отказ `403`, если действует `mfa_enforced`/роль из политики и это **последний** фактор (сначала зарегистрируйте другой фактор). Записано в журнал аудита `mfa.passkey_delete`. |

Вход по passkey (публичный; браузерная церемония — `navigator.credentials.get`):

| Method | Path | Body | Response | Notes |
|---|---|---|---|---|
| `POST` | `/auth/passkeys/options` | `{email?}` | `{options, expires_in}` | `email` указывает на учётную запись (`allowCredentials` заполняется); опустите его для процедуры без имени пользователя / обнаружимой. Неизвестный или неактивный email получает ту же структуру с пустым `allowCredentials` (без перечисления). Требуется UV. Ограничение: 20/мин. |
| `POST` | `/auth/passkeys/verify` | `{credential}` | `TokenResponse` (+ §10 cookies) | Проверяет ассершн, инкрементирует счётчик, применяет белый список IP тенанта и выдаёт обычную сессию. Passkey удовлетворяет MFA (без вызова `mfa_required`). Сессия несёт `auth_mode="password"` (закрытое значение локальной аутентификации по контракту) плюс `amr:["hwk","user"]` (или `swk` для синхронизированного креденшиала) и `auth_time`. Ненулевой счётчик, который не инкрементируется, возвращает `403 webauthn_clone_detected`, отключает креденшиал и журналирует `auth.passkey_clone_detected`. Ошибки первого фактора (legacy): `401 webauthn_invalid_response` / `webauthn_unknown_credential`, `400 webauthn_challenge_expired`, `423` при активной блокировке учётной записи, `403 ip_not_allowed`. Журналируется `auth.passkey_login` и `auth.login`. |

Step-up с passkey (аутентифицированный; любое закрытое действие —
`role_change | export | break_glass | grant_admin | mfa_change`):

| Method | Path | Body | Response | Notes |
|---|---|---|---|---|
| `POST` | `/auth/step-up/passkeys/options` | `{action}` | `{action, options, expires_in}` | Связано с семейством входа вызывающего **и** с указанным действием. 403 `step_up_unavailable` (`no_session_family`) для токена без семейства; 422 для неизвестного действия. |
| `POST` | `/auth/step-up/passkeys/verify` | `{action, credential}` | `{action, methods:["webauthn"], issued_at, expires_at, expires_in}` | Проверяет ассершн и записывает стандартное доказательство `stepup:{fid}:{action}` (окно 10 минут, одно действие, одно семейство). Те же защищённые эндпоинты (`PUT /users/{id}`, `POST /export`, повышение привилегий, выдача прав администратора) теперь принимают его. Журналируется `auth.step_up`. |

**Политика MFA и восстановление.** `GET /me/mfa` учитывает факторы:
`{enabled, enforced, pending, totp_enabled, passkey_enabled, passkey_count}` —
`enabled` означает TOTP **или** passkey. `POST /auth/login` возвращает
`401 {"detail":"mfa_required","mfa_token","enrollment_needed","methods":["webauthn","totp"]}`
(`methods` перечисляет доступные факторы; любой из них завершает вход).
Учётная запись только с passkey при политике, требующей MFA, получает
`enrollment_needed:false` и `methods:["webauthn"]`. Отключение TOTP или
удаление passkey разрешено, пока остаётся другой фактор; **последний**
фактор нельзя удалить, пока `mfa_enforced` или роль из списка политики
требует MFA. Коды восстановления TOTP остаются путём восстановления TOTP;
если устройство с passkey потеряно, войдите с другим фактором (TOTP/коды
восстановления, или новый вход через SSO для SSO-учётных записей) и
зарегистрируйте замену, либо используйте runbook восстановления хоста в
`SECURITY.md`. Каждая процедура, отказ, сигнал о клонировании и удаление
журналируются (`mfa.passkey_register`, `mfa.passkey_delete`,
`auth.passkey_login`, `auth.passkey_clone_detected`, `auth.step_up`).

#### Примеры регистрации

```json
// Join an existing tenant (single-use invite required; bootstrap uses POST /auth/setup)
{
  "email": "newmember@family.com",
  "password": "securepassword123",
  "tenant_id": "123e4567-e89b-12d3-a456-426614174001",
  "invite_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

Структура ответа при входе:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

Полный процесс приглашения и начальной настройки, а также примеры curl, см. в [TENANCY_AND_USER_MANAGEMENT.md](../../../docs/dev/tenancy-and-user-management.md).

### `oauth` — аутентификация клиентов FHIR-фасада (OAuth2 + SMART)

Внешние системы аутентифицируются в публичном FHIR R4-фасаде
(`/api/v1/fhir/R4/*`) через OAuth2 **client-credentials** grant (RFC 6749
§4.4) с scope SMART-on-FHIR. Администратор регистрирует клиента (UI
«API Clients» в Admin или `POST /oauth/clients`); затем внешняя система
обменивает свои учётные данные на кратковременный access token и передаёт
его как Bearer в адрес фасада. Доменный REST API выше **не** принимает
эти токены — см. [API Access Layers](../../../docs/dev/api-layers.md).

| Method | Path | Auth | Body / Query | Response | Notes |
|---|---|---|---|---|---|
| `POST` | `/oauth/token` | client creds | form или JSON: `grant_type=client_credentials`, `client_id`, `client_secret` (или HTTP Basic); `scope?` | `{access_token, token_type, expires_in, scope, tenant_id}` | RFC 6749 §4.4. `scope` пересечается с зарегистрированными scope клиента; незарегистрированный scope → `400 invalid_scope`. |
| `POST` | `/oauth/revoke` | любой session token | `{token}` | `{revoked: true}` | RFC 7009 (best-effort jti blocklist). Всегда 200. |
| `GET` | `/oauth/clients` | `ADMIN`/`MANAGER`/`SYSTEM_ADMIN` | `search?`, `is_active?` | `List[OAuthClientResponse]` | В рамках тенанта; SYSTEM_ADMIN видит все. Никогда не возвращает секрет. |
| `POST` | `/oauth/clients` | `ADMIN`/`MANAGER`/`SYSTEM_ADMIN` | `OAuthClientCreate` (`display_name`, `scopes[]`, `tenant_id?`, `bound_patient_id?`) | `OAuthClientCreateResponse` (`201`) | Возвращает `client_secret` в открытом виде **ровно один раз**. Scope `patient/` требуют `bound_patient_id`. |
| `POST` | `/oauth/clients/{id}/rotate-secret` | admin | — | `{client_id, client_secret}` | Новый секрет в открытом виде; старый хеш перезаписывается. |
| `PATCH` | `/oauth/clients/{id}` | admin | `OAuthClientUpdate` (`display_name?`, `scopes?`, `is_active?`, `bound_patient_id?`) | `OAuthClientResponse` | Изменения scope применяются при следующем выпуске токена. |
| `DELETE` | `/oauth/clients/{id}` | admin | — | `{message}` | Жёсткое удаление. Действующие токены остаются валидными до истечения срока. |
| `GET` | `/.well-known/smart-configuration` | **none** | — | smart-configuration JSON | Обнаружение SMART: эндпоинт токена, типы grant, поддерживаемые scope. |

**Синтаксис SMART scope:** `<context>/<resource>.<permission>` — `context` ∈
`{system, patient}` (`user/` + `launch` появятся с процессом авторизации
Stage-4); `resource` — любой зарегистрированный тип FHIR или `*`;
`permission` — `read`/`write`/`*`. Примеры: `system/Observation.read`,
`system/*.*`, `patient/Condition.read`. Для чтения/поиска требуется scope
`.read`; для создания/обновления/удаления — `.write`. Полная модель scope
и правила patient-компартамента — см. [FHIR_R4_FACADE.md](../../../docs/dev/fhir-r4-facade.md).

Выпуск токена:

```bash
curl -s -X POST http://localhost:8000/api/v1/oauth/token \
  -d "grant_type=client_credentials" \
  -d "client_id=ci_..." \
  -d "client_secret=..." \
  -d "scope=system/Observation.read" | jq
# → { "access_token": "eyJ...", "token_type": "Bearer",
#     "expires_in": 3600, "scope": "system/Observation.read", "tenant_id": "..." }
```

Затем используйте токен в адрес фасада:

```bash
curl -s http://localhost:8000/api/v1/fhir/R4/Observation?patient=Patient/{id} \
  -H "Authorization: Bearer <access_token>" | jq
```

---

## Быстрый старт — типовые сценарии

Примеры сквозной интеграции, покрывающие наиболее типовые сценарии. Каждый пример
использует `curl`, где `$TOKEN` подставляется вместо значения `Authorization: Bearer <jwt>`,
полученного через `/auth/login`.

### Сценарий 1 — вход, список пациентов, чтение наблюдений

```bash
# 1. Login (obtain access + refresh tokens)
curl -s -X POST http://localhost:8000/api/v1/auth/login \
  -d "username=alice@example.com" \
  -d "password=secret123" | jq
# → { "access_token": "eyJ...", "refresh_token": "eyJ...",
#     "token_type": "Bearer", "expires_in": 3600 }

export TOKEN="<access_token from above>"

# 2. List the caller's patients (USER → own patients; ADMIN → tenant-wide)
curl -s http://localhost:8000/api/v1/patients?limit=10 \
  -H "Authorization: Bearer $TOKEN" | jq
# → [ { "id": "5e0c...", "name": [...], "birth_date": "1985-04-12", ... } ]

# 3. Fetch the latest 50 biomarker readings for one patient
curl -s "http://localhost:8000/api/v1/observations?patient_id=5e0c...&limit=50" \
  -H "Authorization: Bearer $TOKEN" | jq '.[] | {code: .code.coding[0].code,
                                                 value: .value_quantity.value,
                                                 unit: .value_quantity.unit,
                                                 effective_date}'
```

### Сценарий 2 — загрузка документа, запуск извлечения, опрос до завершения

```bash
PATIENT_ID="5e0c..."
EXAM_ID="..."

# 1. Upload a PDF (or image / DICOM / DOCX / TXT). 202 Accepted on success.
curl -s -X POST http://localhost:8000/api/v1/documents \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@lab_report.pdf" \
  -F "patient_id=$PATIENT_ID" \
  -F "examination_id=$EXAM_ID" \
  -F "include_in_extraction=true" | jq
# → { "id": "doc-uuid", "status": "uploaded", "progress": 0, ... }

DOC_ID="<id from above>"

# 2. Trigger OCR + AI extraction explicitly (also auto-fires on upload when
#    include_in_extraction=true; this is the manual re-trigger path)
curl -s -X POST http://localhost:8000/api/v1/documents/$DOC_ID/extract \
  -H "Authorization: Bearer $TOKEN"
# → { "job_id": "...", "message": "Extraction triggered" }

# 3. Poll until status == completed (or use the /ws/tasks WebSocket for push)
until [ "$(curl -s http://localhost:8000/api/v1/documents/$DOC_ID/extract/status \
            -H "Authorization: Bearer $TOKEN" | jq -r .status)" = "completed" ]; do
  sleep 5
done

# 4. Read the biomarker observations the pipeline created
curl -s "http://localhost:8000/api/v1/observations?patient_id=$PATIENT_ID&limit=20" \
  -H "Authorization: Bearer $TOKEN" | jq
```

Для осмотров с несколькими документами конвейер автоматически запускает накопительное
извлечение после того, как все документы с `include_in_extraction=true` пройдут OCR
(защита от гонок через `pg_try_advisory_xact_lock`).

### Сценарий 3 — подписка на push-уведомления + открытие WebSocket-соединения

```bash
# 1. Fetch the VAPID public key (no auth)
curl -s http://localhost:8000/api/v1/notifications/vapid-public-key | jq
# → { "public_key": "BPn..." }

# 2. Register a Web Push subscription (body = SubscribeRequest envelope)
curl -s -X POST http://localhost:8000/api/v1/notifications/subscribe \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "subscription": {
          "endpoint": "https://updates.push.services.mozilla.com/wpush/v2/...",
          "keys": {"p256dh": "...", "auth": "..."}
        },
        "device_id": "laptop-chrome",
        "user_agent": "Mozilla/5.0 ..."
      }' | jq
# → { "status": "subscribed", "id": "..." }
```

Затем в JavaScript откройте живой поток уведомлений через WebSocket с аутентификацией по subprotocol (JWT никогда не попадает в логи URL):

```javascript
const ws = new WebSocket("ws://localhost:8000/api/v1/ws/notifications", [
  "bearer",
  accessToken,
]);
ws.onmessage = (e) => console.log(JSON.parse(e.data));
// server ping every 30 s; reconnect with 5 s backoff on drop
```

### Flow 4 — Создание оповещения по порогу биомаркера

```bash
# Fire a notification whenever the patient's fasting glucose exceeds 7.0 mmol/L
curl -s -X POST http://localhost:8000/api/v1/notification-rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "patient_id": "5e0c...",
        "biomarker_id": "9b1c...",
        "name": "High fasting glucose",
        "condition": { "operator": ">", "value": 7.0 },
        "channels": ["IN_APP", "PUSH"],
        "enabled": true
      }' | jq
```

Правило оценивается при каждом поступлении наблюдения (`fhir_service.create_observation` → `notification_rule_service.evaluate_and_fire`). Принудительно запустите его один раз для проверки связки:

```bash
RULE_ID="<id from above>"
curl -s -X POST http://localhost:8000/api/v1/notification-rules/$RULE_ID/test \
  -H "Authorization: Bearer $TOKEN" | jq
```

### Flow 5 — Включение интеграции и запуск ручной синхронизации

```bash
PATIENT_ID="5e0c..."

# 1. Discover what's available (admin must have enabled it globally first)
curl -s http://localhost:8000/api/v1/integrations/available \
  -H "Authorization: Bearer $TOKEN" | jq '.[] | {domain, name, version}'

# 2. Read the config flow schema for the integration you want
curl -s http://localhost:8000/api/v1/integrations/withings/config-flow \
  -H "Authorization: Bearer $TOKEN" | jq

# 3. Submit config (provider-specific payload) — returns the new instance id
curl -s -X POST "http://localhost:8000/api/v1/integrations/withings/config-flow?patient_id=$PATIENT_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"access_token": "...", "refresh_token": "..."}' | jq
# → { "id": "int-uuid", "status": "ACTIVE", ... }

INTEGRATION_ID="<id from above>"

# 4. Manual sync (also auto-runs every sync_interval via the beat)
curl -s -X POST "http://localhost:8000/api/v1/integrations/instance/$INTEGRATION_ID/sync?patient_id=$PATIENT_ID" \
  -H "Authorization: Bearer $TOKEN" | jq
# → { "message": "Sync completed", "metrics_synced": 12, "pulled": 47,
#     "dropped_invalid": 0, "status": "ACTIVE", "last_synced_at": "..." }
```

Для провайдеров на основе OAuth (Garmin, Withings, Apple Health) замените шаги 3–4 на поток OAuth start/callback — см. [INTEGRATIONS_FRAMEWORK.md](../../../docs/dev/integrations-framework.md).

### Flow 6 — Экспорт полной записи пациента и повторный импорт

```bash
PATIENT_ID="5e0c..."

# 1. Kick off a full-backup export (async — enqueues Celery)
curl -s -X POST http://localhost:8000/api/v1/export \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "scope": "patient",
        "export_type": "full_backup",
        "patient_ids": ["'"$PATIENT_ID"'"]
      }' | jq
# → { "job_id": "...", "status": "pending", ... }

JOB_ID="<id from above>"

# 2. Poll status, then download the resulting .zip
until [ "$(curl -s http://localhost:8000/api/v1/export/jobs/$JOB_ID \
            -H "Authorization: Bearer $TOKEN" | jq -r .status)" = "completed" ]; do
  sleep 5
done
curl -s -o backup.zip http://localhost:8000/api/v1/export/jobs/$JOB_ID/download \
  -H "Authorization: Bearer $TOKEN"

# 3. Restore into another instance (also async — check via GET /import/jobs/{id})
curl -s -X POST http://localhost:8000/api/v1/import/backup \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@backup.zip" | jq
```

См. [EXPORT_IMPORT.md](../../../docs/user/export-import.md) для деталей формата, областей видимости и переназначения id между тенантами.

---

## Идентичность и доступ

### `me/access` — авторизационная идентичность вызывающей стороны

| Method | Path | Auth | Body | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/me/access` | session (auth-only) | — | `{user, roles, permissions, tenant, patient_grants, pending_grants}` | Поверхность доступа, принадлежащая health-домену: список ролей авторизованного вызывающего, эффективный набор разрешений (из каталога кодов), тенант и входящие гранты команды ухода (`patient_grants` = принятые, `pending_grants` = ожидающие принятия; минимальный набор полей с отображаемым именем пациента). Читается при каждом запросе — грант, созданный или отозванный в ходе сессии, учитывается при следующем обращении. Клиент выводит `can(permission)` из этого набора; сервер продолжает применять проверки — полезная нагрузка является зеркалом, а не контрольным механизмом. |
| `GET` | `/me/access/grants` | session (auth-only) | — | `{active: [grant], pending: [grant]}` | Входящие гранты вызывающего для страницы самообслуживания (id гранта, id + имя пациента, разрешение, источник, статус, временные метки). |
| `POST` | `/me/access/grants/{grant_id}/accept` | session (auth-only) | — | `{id, status}` | Приглашённый сотрудник принимает ожидающий шаринг (pending → `active`). Повторная валидация в момент принятия: `403` для любого, кроме получателя гранта, или если получатель утратил роль сотрудника; `409`, если грант больше не в статусе pending или тенант отключил `allow_patient_share`. |
| `POST` | `/me/access/grants/{grant_id}/decline` | session (auth-only) | `{reason?}` | `{id, status}` | Отклонить ожидающий шаринг (pending → `declined`). Те же правила 403/409. |
| `GET` | `/me/elevations` | session (auth-only) | — | `[elevation]` | Собственные break-glass-повышения вызывающего, от новых к старым (pending, live и settled) — представление самообслуживания для запрошенных окон. |

```bash
curl -H "Authorization: Bearer $ACCESS" /api/v1/me/access
# {"user":{"id":"…","email":"…","full_name":"…","role":"ADMIN"},
#  "roles":["ADMIN"],
#  "permissions":["audit:read","catalog:create", …],
#  "tenant":{"id":"…","name":"…"},
#  "patient_grants":[{"id":"…","patient_id":"…","patient_name":"…",
#                     "permission":"read","source":"care_team","status":"active", …}],
#  "pending_grants":[]}
```

### `me/api-tokens` — персональные токены доступа с ограниченной областью (Program Phase 12C2B)

Непрозрачные, привязанные к владельцу учётные данные для клиентов CLI/скриптов/домашней автоматизации
(`pat` token kind). Открытый текст возвращается **один раз**;
шлюз маршрута авторизует по подмножеству разрешений токена (а не по роли
владельца), пересечение с текущей ролью владельца выполняется при каждом запросе,
а область пациентов пересечена с текущей зоной доступа владельца. Токен
никогда не может выпустить другой токен, сессию, refresh-токен или доказательство step-up.

| Method | Path | Auth | Body | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/me/api-tokens` | session (never a PAT) | — | `[ApiToken]` | Токены вызывающего, сначала новые (включая отозванные/истёкшие). Никогда не открытый текст или его хеш. |
| `GET` | `/me/api-tokens/permissions` | session | — | `{permissions: [{permission, scope}], patient_scopes}` | Назначаемый каталог вызывающего (источник истины для компонента выбора); сервер повторно валидирует каждую запись. |
| `POST` | `/me/api-tokens` | session | `{name, permissions[], patient_scope?, patient_ids?, expires_at?}` | `{token, api_token}` (`201`) | Создаёт токен. `token` — одноразовый открытый текст (`ha_pat_<prefix>_<secret>`); `api_token` — проекция без хеша. `permissions` должно быть непустым подмножеством каталога вызывающего. |
| `GET` | `/me/api-tokens/{id}` | session | — | `ApiToken` | Один собственный токен; id другого владельца — скрытый `404`. |
| `PATCH` | `/me/api-tokens/{id}` | session | `{name?, permissions?, patient_scope?, patient_ids?, expires_at?}` | `ApiToken` | Повторно валидирует подмножество и allowlist. Отозванный токен нельзя обновить. |
| `POST` | `/me/api-tokens/{id}/rotate` | session | — | `{token, api_token}` | Выпускает замену и отзывает предшественника в одной транзакции (`rotated_from` в новой строке). |
| `DELETE` | `/me/api-tokens/{id}` | session | — | `204` | Отзывает; токен-носитель перестаёт приниматься немедленно (строка сохраняется как запись в реестре). |

`ApiToken` = `{id, tenant_id, owner_user_id, name, token_prefix,
permissions, patient_scope, patient_ids, expires_at, last_used_at,
revoked_at, rotated_from, created_by, created_at, updated_at}`.

Использование — обычный заголовок bearer — PAT несёт тенант владельца и
ничего больше:

```bash
curl -H "Authorization: Bearer $PAT" /api/v1/patients
```

`patient_scope`: `all` = все пациенты, к которым владелец имеет доступ на момент использования;
`granted` = только те `patient_ids`, к которым владелец всё ещё имеет доступ; `none` = нет
доступа в области пациентов (только неклинические области). Предъявление PAT на
маршруте управления учётными данными (`/auth/*`, пароль, MFA/passkeys, сессии,
управление токенами, step-up) возвращает `403`; действие, защищённое step-up, возвращает
`403 step_up_required`.

### `integration-principals` — ограниченные сервисные идентичности (Program Phase 13)

Интеграции и расширения действуют как ограниченный principal, никогда
не в роли своего владельца. Principal несёт подмножество разрешений (также ограниченное
объявленными возможностями манифеста расширения), область пациентов и
жизненный цикл. Администраторы тенанта (`integration:manage` / `tenant:manage`) управляют
всем тенантом; владелец интеграции управляет principal, привязанным к его
интеграции. Все маршруты доступны только по сессии — ограниченное учётное данные не может управлять
principals.

| Метод | Путь | Аутентификация | Тело запроса | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/integration-principals` | session | — | `[IntegrationPrincipal]` | Администраторы тенанта видят всех principal в тенанте; остальные вызывающие видят только своих. |
| `GET` | `/integration-principals/permissions?integration_id=` | session | — | `{permissions: [{permission, scope}], patient_scopes}` | Назначаемый набор для данной интеграции (owner ∩ manifest) или собственный каталог вызывающего. |
| `POST` | `/integration-principals` | session | `{name, kind?, integration_id?, owner_user_id?, scopes[], patient_scope?, patient_ids?, expires_at?}` | `{secret, integration_principal}` (`201`) | `kind=integration` требует `integration_id` (только owner или администратор тенанта). Секрет имеет вид `ha_int_<prefix>_<secret>` и отображается один раз. |
| `GET` | `/integration-principals/{id}` | session | — | `IntegrationPrincipal` | ID другого owner возвращает скрытый `404`. |
| `POST` | `/integration-principals/{id}/rotate` | session | — | `{secret, integration_principal}` | Выдаёт замену и помечает предшественника как `rotated` в одной транзакции. |
| `DELETE` | `/integration-principals/{id}` | session | — | `204` | Отозывает; secret перестаёт резолвиться немедленно (запись остаётся как реестр). |

`IntegrationPrincipal` = `{id, tenant_id, owner_user_id, name, kind,
integration_id, scopes, patient_scope, patient_ids, status, secret_prefix,
last_used_at, expires_at, revoked_at, rotated_from, created_by, created_at,
updated_at}`. Principal используется точно так же, как personal access token:

```bash
curl -H "Authorization: Bearer $PRINCIPAL_SECRET" /api/v1/patients
```

Контроллер маршрута авторизует по собственным scopes principal (пересечение
с активной ролью owner и manifest пересчитывается при каждом использовании,
ограничено уровнем тенанта); patient scope ограничивает все patient-scoped
операции чтения/записи. Отозванные, ротированные, истёкшие, cross-tenant
и credentials без scopes возвращают `401`.

### `users`

| Метод | Путь | Аутентификация | Тело запроса | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/users/me` | any | — | `UserResponse` | Возвращает текущего пользователя. Обрабатывает переключённого `SYSTEM_ADMIN` через `original_tenant_id`. |
| `GET` | `/users/{user_id}` | self / admin / manager / SYSTEM_ADMIN | — | `UserResponse` | Получение одного пользователя. |
| `GET` | `/users` | `ADMIN` / `MANAGER` | — | `List[UserResponse]` | Список пользователей в тенанте вызывающего. |
| `POST` | `/users` | `ADMIN` / `SYSTEM_ADMIN` | `UserCreate` | `UserResponse` (`201`) | Создание пользователя в тенанте. `tenant_id` по умолчанию — тенант вызывающего. |
| `PUT` | `/users/{user_id}` | self / admin / manager | (query: `email?`, `role?`, `settings?`) | `UserResponse` | Смена роли требует admin. |
| `DELETE` | `/users/me` | any | `{password}` | `{message, erasure_id}` | Самообслуживание: удаление. Требует пароль аккаунта и отклоняется для последнего `SYSTEM_ADMIN`. |
| `POST` | `/users/{user_id}/reset-password` | `ADMIN` / `SYSTEM_ADMIN` | `{new_password}` | `204` | Сброс администратором. Отозывает все семейства токенов для целевого пользователя. Тенантский `ADMIN` не может сбросить `SYSTEM_ADMIN`. |
| `POST` | `/users/{user_id}/force-logout` | `ADMIN` / `SYSTEM_ADMIN` | — | `{revoked: true}` | Увеличивает `token_version` целевого пользователя и отзывает все сессии. |
| `DELETE` | `/users/{user_id}` | `ADMIN` / `SYSTEM_ADMIN` | — | `{message}` | Изолировано по тенанту для не-системных администраторов. |

### `tenants` — самообслуживание тенанта

> Операции **create / list / hard-delete / deactivate / reactivate / switch** для тенанта
> доступны только `SYSTEM_ADMIN` и находятся под `/admin/tenants` (см. [Admin](#admin--admin-tenants)).
> Данный роутер предоставляет только то, что члену тенанта необходимо для просмотра / обновления
> собственного тенанта.

| Method | Path | Auth | Body | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/tenants` | any | — | `TenantResponse` | Возвращает тенант вызывающего пользователя. |
| `GET` | `/tenants/{tenant_id}` | self / SYSTEM_ADMIN | — | `TenantResponse` | Пользователи, не являющиеся `SYSTEM_ADMIN`, могут только читать свой тенант. |
| `PATCH` | `/tenants/{tenant_id}` | `ADMIN` / `SYSTEM_ADMIN` | `TenantUpdate` (name, description, settings) | `TenantResponse` | Только самообслуживание. Для полного набора параметров используйте `PATCH /admin/tenants/{id}`. |
| `GET` | `/tenants/{tenant_id}/security-policy` | `ADMIN` / `MANAGER` / `SYSTEM_ADMIN` (settings:read @ tenant) | — | `TenantSecurityPolicyResponse` | Нормализованная политика безопасности тенанта: значения по умолчанию для незаданных параметров, читается при каждом запросе. Межтенантовый доступ → скрытый `404`. |
| `PATCH` | `/tenants/{tenant_id}/security-policy` | `ADMIN` / `SYSTEM_ADMIN` (settings:write @ tenant) | `TenantSecurityPolicyPatch` (все поля опциональные; `null` сбрасывает nullable-параметры) | `TenantSecurityPolicyResponse` | Частичное обновление полей `mfa_required_roles` / `session_idle_minutes` / `session_max_hours` / `concurrent_session_limit` / `ip_allowlist` / `patient_sharing` / `manager_scope`. Ошибки валидации возвращают `422`. Каждое изменение фиксируется в журнале аудита (`tenant.security_policy`, fail-closed) с диффом изменённых ключей. Точки применения: вход (роли с обязательной MFA, IP-allowlist), выдача токенов (лимит одновременных сессий), верификация + обновление (idle / max-age / IP), сервис грантов (patient sharing, manager scope). |

### `settings` — трёхуровневые настройки (system / tenant / user)

Настройки разрешаются по приоритету: `USER > TENANT > SYSTEM > default`. Чтение
ограничено ролями; запись в `/system` требует `SYSTEM_ADMIN`, запись в `/tenant` требует
`ADMIN`/`MANAGER` (проверяется через `can_manage_level`, иначе 403).

| Method | Path | Auth | Body | Response |
|---|---|---|---|---|
| `GET` | `/settings/definitions` | any | — | `{definitions, categories}` (статические метаданные) |
| `GET` | `/settings/effective` | any | — | `{settings, sources}` (разрешённые значения + источник каждого ключа) |
| `GET` | `/settings/system` | `SYSTEM_ADMIN` | — | `{level: "system", settings}` |
| `PUT` | `/settings/system` | `SYSTEM_ADMIN` | `{key, value}` | `{message}` |
| `GET` | `/settings/tenant` | `ADMIN`/`MANAGER` | — | `{level: "tenant", settings}` |
| `PUT` | `/settings/tenant` | `ADMIN`/`MANAGER` | `{key, value}` | `{message}` |
| `GET` | `/settings/user` | any | — | `{level: "user", settings}` |
| `PUT` | `/settings/user` | any | `{key, value}` | `{message}` |

### `admin` — маршруты системного оператора

| Метод | Путь | Аутентификация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `POST` | `/admin/notifications/broadcast` | `ADMIN` / `SYSTEM_ADMIN` | query: `title` *, `body?`, `severity=info\|warning\|critical`, `scope=tenant\|system`, `tenant_id?` | `{status, notification_id}` | Отправляет `SYSTEM`/`SYSTEM_BROADCAST` каждому пользователю в области действия (`TENANT` target для тенанта, `SYSTEM` target = каждый `SYSTEM_ADMIN` для системы). Записывается в журнал аудита как `admin.broadcast`. |
| `POST` | `/admin/catalogs/import/url` | `SYSTEM_ADMIN` | query: `url` * | `{message}` | Загружает JSON-каталог клинической онтологии и выполняет импорт в фоне. Записывается в журнал аудита как `admin.catalog_import`. |
| `POST` | `/admin/catalogs/import/file` | `SYSTEM_ADMIN` | multipart: `file` | `{message}` | Валидирует и импортирует загруженный JSON-каталог. Записывается в журнал аудита как `admin.catalog_import`. |
| `GET` | `/admin/audit` | `ADMIN` (собственный тенант) / `SYSTEM_ADMIN` (системный уровень) | query: `tenant_id?`, `user_id?` (actor), `resource_type?`, `resource_id?`, `action?`, `outcome=ok\|denied\|error`, `date_from?`, `date_to?` (exclusive), `all=true` (только SYSTEM_ADMIN), `limit=50`, `offset=0` | `AuditListResponse` | Просмотрщик потока журнала аудита. Администраторы тенанта ограничены собственным тенантом: чужой `tenant_id` возвращает скрытый `404`, а `all=true` — `403` (оба случая логируются). SYSTEM_ADMIN видит все тенанты плюс системные строки (NULL-тенант); `tenant_id=` сужает выборку, `all=true` — явная форма. Строки содержат метаданные цепочки (`chain_key`/`seq`/`prev_hash`/`entry_hash`); сначала самые новые. |
| `GET` | `/admin/audit/export` | `ADMIN` (собственный тенант) / `SYSTEM_ADMIN` | query: `format=json\|csv` (по умолчанию `json`), те же фильтры, что и `GET /admin/audit` | `application/x-ndjson` (один JSON-объект на строку) или `text/csv` (вложение) | Потоковый экспорт журнала аудита — те же фильтры и области видимости, сначала самые новые (keyset по `(created_at, id)`, поэтому строки с одинаковым timestamp никогда не пропускаются), до 10000 строк. Каждая строка содержит метаданные цепочки и маскированные diff-данные. Если набор фильтров соответствует большему числу строк, чем лимит, поток обрывается, и ответ это указывает: заголовки `X-Audit-Export-Truncated: true` + `X-Audit-Export-Total: <matched>` (просмотрщик показывает предупреждение). Сам экспорт логируется в журнале аудита (`audit.export`, fail-closed — строка аудита содержит `truncated`/`total_matched`), как и каждая отклонённая попытка. |
| `GET` | `/admin/audit/retention` | `SYSTEM_ADMIN` | — | `AuditRetentionResponse` | Просмотр политики хранения: строки `retention_policies`, управляющие данными аудита (анонимизация actor/diff-данных через 3650 дней; приложение никогда не удаляет строки аудита), плюс `legal_holds: null` — реестр удержаний пока отсутствует. Эндпоинт удаления намеренно не предусмотрен. |
| `POST` | `/admin/access-elevations` | `ADMIN` / `MANAGER` (область тенанта) / `SYSTEM_ADMIN` (системная область) | `{scope=tenant\|system, permissions: [..], duration_minutes: 1–240, reason *, metadata?}` | `ElevationResponse` | Создание break-glass запроса: временное расширение только **уже имеющихся** разрешений (elevation никогда не выдаёт разрешение, которого нет у роли — иначе `403`), один активный elevation на principal на область (`409`), причина обязательна. Стартует в статусе `pending`; уполномоченные аппруверы получают уведомление. | **Step-up gated** (12C1): требуется доказательство `break_glass` из `POST /auth/step-up` (`403 step_up_required`). |

| `GET` | `/admin/access-elevations` | `ADMIN` (свой тенант) / `SYSTEM_ADMIN` (все) | query: `tenant_id?`, `scope=tenant\|system?`, `status=pending\|active\|expired\|revoked\|denied?` | `ElevationListResponse` | Реестр повышений доступа, от новых к старым. Администраторы тенанта ограничены своим тенантом: чужой `tenant_id` возвращает скрытый `404`, а `scope=system` — `403` (оба случая фиксируются в журнале аудита). SYSTEM_ADMIN сужает выборку через `tenant_id=`/`scope=`; опущенные фильтры возвращают всё. |
| `POST` | `/admin/access-elevations/{id}/approve` | второе лицо: `ADMIN` (строки тенанта) / `SYSTEM_ADMIN` (системные строки) | — | `ElevationResponse` | Двухступенчатое одобрение: `pending → active`, окно открывается сейчас и истекает по запрошенному сроку. Сам запрашивающий получает `403`; роль, не принятая скоупом, — `403`; строка чужого тенанта — скрытый `404`; строка, которая больше не в статусе pending, — `409`. Каждый переход фиксируется в журнале аудита (`elevation_request/approve/deny/revoke/expire`), а запросы, выполненные в рамках окна, — как `elevation_use`. | Также защищён step-up-аутентификацией (`break_glass`) — approve является решением, открывающим доступ; deny/revoke остаются без step-up. |
| `POST` | `/admin/access-elevations/{id}/deny` | те же полномочия, что и approve | `{reason?}` | `ElevationResponse` | Отклонить запрос (`pending → denied`); запрашивающий получает уведомление. |
| `POST` | `/admin/access-elevations/{id}/revoke` | запрашивающий, уполномоченный одобритель или SYSTEM_ADMIN | — | `ElevationResponse` | Закрыть окно (pending или active) досрочно (`→ revoked`); отзыв только сокращает доступ. Автоистечение выполняется по расписанию каждые 15 минут, а предикат консультации (`expires_at > now()`) вычисляется в SQL при каждом запросе — кэширование токенов отсутствует. Тенанты с одним администратором не имеют пути одобрения: восстановление — это runbook аварийного восстановления хоста в `SECURITY.md`. |
| `GET` | `/admin/seeds/export.zip` | `SYSTEM_ADMIN` | — | `application/zip` (attachment `health-assistant-seed-pack.zip`) | Потоково отдаёт глобальные данные таксономии / анатомии / каталога работающего экземпляра в виде **канонического сид-пакета** (`manifest.json` + `items/*.json`): каждый зарегистрированный файл элементов, детерминированный (без меток времени, отсортирован, хеширован) и валидный по контракту — повторно регистрируемый через исходный канал с нулевой записью. Только чтение; никогда не выполняет запись в каталог авторинга сервера. |

### `admin/seed-sources` — источники сид-пакетов

Административный интерфейс для канала data-only пакетов. `SYSTEM_ADMIN` управляет системным каналом (источники системного уровня, приоритеты 0–199); тенант `ADMIN` управляет собственными оверлеями тенанта (приоритеты 200–999). Идентификаторы из другого тенанта возвращают скрытый `404` — никогда не `403`. Каждая мутация логируется в журнал аудита (`seed.source.*`, `seed.version.*`); само применение логируется компонентом применения (`seed.apply`). Источник `operator_import` последовательно освобождает от публичного allowlist лицензий пакетов на всех этапах — синхронизация, загрузка и применение; лицензия, объявленная версией, отображается как `pack_license`. Ошибки — типизированные объекты detail: `{"code": "<TYPED_CODE>", "message": "…"}` — коды включают `INVALID_KIND`, `INVALID_PRIORITY`, `FORBIDDEN_SCOPE`, `FORBIDDEN_OPERATOR_IMPORT`, `URI_INVALID`, `REF_INVALID`, `SUBPATH_INVALID`, `PACK_INVALID`, `PACK_NOT_FOUND`, `SCOPE_MISMATCH`, `PRIORITY_MISMATCH`, `DIGEST_DRIFT`, `SECRET_MISSING`, `VERSION_NOT_PENDING`, `VERSION_NOT_APPROVED`, `BUNDLED_IMMUTABLE`, `ARCHIVE_INVALID`, `ARCHIVE_PATH_TRAVERSAL`, `ARCHIVE_ENTRY_FORBIDDEN`, `ARCHIVE_TOO_LARGE`, `FETCH_TOO_LARGE`, `FETCH_TIMEOUT`, `NET_DENIED`, `UNREACHABLE`, `AUTH`, `PROVIDER`.

| Method | Path | Auth | Body / Query | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/admin/seed-sources` | `ADMIN` (own tenant overlays) / `SYSTEM_ADMIN` (all) | — | `[{…source, versions[…]}]` | Источники актора со сводками версий. Каждый источник содержит `operator_import`; каждая версия содержит `is_current`, `pack_id`/`pack_version`/`pack_scope`/`pack_priority`/`pack_license`/`pack_files` и `latest_run {run_id, mode, status, started_at, stats}` — зонд PARTIAL. |
| `POST` | `/admin/seed-sources` | `ADMIN` / `SYSTEM_ADMIN` | `{kind: "file"\|"git"\|"registry", priority, scope?: "system"\|"tenant", uri?, ref_spec?, subpath?, auth_secret_ref?, tenant_id? (SYSTEM_ADMIN, tenant scope), operator_import?: bool (default false)}` | source view (`201`) | Регистрирует источник типа `file`, `git` или `registry`. Источник `default`, встроенный в образ, **не** создаётся здесь — его создаёт `POST /admin/seed-sources/install-default`. Тип `bundled` (выведен из эксплуатации) не может быть создан. URI для git/registry — только https; приоритеты должны находиться в диапазоне своего scope (system 0–199, tenant 200–999). `auth_secret_ref` указывает на **слот** секрета (keyring / `HA_SEED_SOURCE_SECRET_<SLOT>`), а не на токен. `operator_import: true` — исключение, доступное только SYSTEM_ADMIN, в system-scope, отменяющее публичный allowlist лицензий пакета для источника `file`/`git` (для tenant admin, `registry` или `default`-канала запрос отклоняется с `403 FORBIDDEN_OPERATOR_IMPORT`); фиксируется в payload аудита `seed.source.create`. |
| `POST` | `/admin/seed-sources/install-default` | `SYSTEM_ADMIN` (`seed_source:manage`) | `{"apply": false}` (предпросмотр) или `{"apply": true, "version_id"?, "digest"?}` (установка); для однократной установки тело можно опустить | `{status: "preview", sync, version, source, plan}` или `{status: "installed", …}` | Источник `default`, встроенный в образ. `apply: false` регистрирует встроенный digest как **pending**-версию (без сети) и возвращает план только для чтения вместе с целевой версией/источником — ничего не утверждается и не применяется. Подтверждение вызывает повторный запрос с `version_id`/`digest` из предпросмотра; если встроенный пакет изменился за это время — типизированная ошибка `VERSION_MISMATCH`/`DIGEST_DRIFT`. Вызов без тела выполняет sync → approve → apply (CLI/обратная совместимость). Отсутствие встроенного бандла — `PACK_NOT_FOUND`. |
| `POST` | `/admin/seed-sources/{source_id}/sync` | `ADMIN` / `SYSTEM_ADMIN` | — | `{status: "registered"\|"up_to_date", versions[…], note?}` | Немедленный fetch (advisory-лок на источник; при старте fetch не выполняется). Источник `default` регистрирует производный digest встроенного бандла без сети. Новый digest попадает как **pending**-версия со своими pins (git commit sha / registry etag); scope/priority из манифеста фиксируются в строке источника при регистрации (иначе `SCOPE_MISMATCH`/`PRIORITY_MISMATCH`). Ошибки записываются в `last_error`, все pins сохраняются. |
| `POST` | `/admin/seed-sources/{source_id}/check-updates` | `SYSTEM_ADMIN` | — | `{source_id, uri, current_ref, current_version, current_digest, baseline, behind_baseline, behind_baseline_reason, digest_drift, candidates[], errors[], truncated}` | **Обнаружение обновлений без релиза приложения.** Выполняет защищённый `git ls-remote --tags` по сохранённому URL источника (никогда не по URL из тела запроса), оставляет самые новые теги `vYYYY.MM.DD[.N]` на уровне или выше pin (с ограничением), загружает `seed-repo.json` каждого кандидата и выводит список `tag · version · digest`. Tenant admin получает скрытый 404 `SOURCE_NOT_FOUND`. Никогда не выполняется при загрузке; никогда не загружает пакет. Аудит: `seed.source.check`. |

| `POST` | `/admin/seed-sources/{source_id}/pin` | `SYSTEM_ADMIN` | `{ref, digest?, pack_id?}` | `{source, sync, version, digest, commit}` | Фиксирует обнаруженный тег релиза: читает индекс этого тега, сверяет отображаемый дайджест с ним, затем выполняет обычный синхронизационный проход и сверяет зарегистрированный ожидающий дайджест после нормализации. Любое расхождение — `DIGEST_DRIFT`, при этом откатываются и фиксация, и версия. Аудируется `seed.source.pin`. Тенант-админ = скрытый 404. |
| `POST` | `/admin/seed-sources/{source_id}/upload` | `ADMIN` / `SYSTEM_ADMIN` | multipart: `file` (a pack zip — `manifest.json` + `items/*.json` — or a single item-file JSON such as `medications.json`), optional fields `pack_id`, `version`, `license` | version view | Только файловые источники. Тело запроса читается в пределах лимита загрузки до разбора (`UPLOAD_TOO_LARGE`/413 в противном случае); дайджест фиксируется как ожидающая версия; повторная загрузка того же содержимого возвращает существующую запись. Записи с обходом путей, неизвестные типы записей и архивы сверх лимита — типизированные отказы. |
| `GET` | `/admin/seed-sources/{source_id}/versions` | `ADMIN` / `SYSTEM_ADMIN` | — | `[{…version, is_current}]` | Версии источника (сначала новые, ≤50). |
| `GET` | `/admin/seed-sources/{source_id}/runs` | `ADMIN` / `SYSTEM_ADMIN` | `?limit=25` (≤100) | `[{…run, digest}]` | История прогонов источника (сначала новые): режим, статус, время, статистика, ошибка и дайджест версии, применённый каждым прогоном. |
| `GET` | `/admin/seed-sources/{source_id}/runs/{run_id}` | `ADMIN` / `SYSTEM_ADMIN` | — | `{…run, digest, items[]}` | Один прогон целиком: статус/статистика/ошибка, задокументированный план и результаты по каждому элементу (действие + хэш содержимого + полезная нагрузка конфликта — устойчивая запись проигравшего/переопределения). Прогон из другого источника — скрытый 404 (`RUN_NOT_FOUND` для неизвестных идентификаторов). |
| `POST` | `/admin/seed-sources/versions/{version_id}/approve` | `ADMIN` / `SYSTEM_ADMIN` (`seed_source:approve`) | — | version view | `pending → approved` по точному дайджесту. Указатель продвигается только при успешном применении. Отозванный канал `bundled` отказывает (`BUNDLED_IMMUTABLE`); версия `default` использует тот же канал. |
| `POST` | `/admin/seed-sources/versions/{version_id}/reject` | same | `{reason?}` | version view | `pending → rejected` с записью причины. |
| `POST` | `/admin/seed-sources/versions/{version_id}/revoke` | same | — | `{version, restored_version_id}` | `approved → revoked`; предыдущая утверждённая версия **повторно применяется** (восстанавливая элементы, которые отозванная версия вывела из эксплуатации), либо источник остаётся без указателя. |
| `GET` | `/admin/seed-sources/versions/{version_id}/plan` | `ADMIN` / `SYSTEM_ADMIN` | — | plan document | Предпросмотр плана — один задокументированный побочный эффект: сохраняется прогон в режиме `plan` (устойчивая история предпросмотра), ничего другого не записывается. Ожидающие версии тоже планируются — предпросмотр предшествует утверждению. |
| `POST` | `/admin/seed-sources/versions/{version_id}/apply` | `ADMIN` / `SYSTEM_ADMIN` (`seed_source:manage`) | `{"apply": false}` (default) | `{"mode": "plan", "plan": …}` or `{"mode": "apply", runs, statuses, stats}` | **По умолчанию только план**; `{"apply": true}` выполняет применение с проверкой утверждения под advisory-блокировками. Также явный путь повторного применения: повторный запуск версии, чьё последнее применение было PARTIAL, повторяет именно те элементы, которые не удалось применить. Неутверждённые дайджесты отклоняются (`VERSION_NOT_APPROVED`). |

| `POST` | `/admin/seed-sources/{source_id}/adopt` | `ADMIN` / `SYSTEM_ADMIN` | `{"seed_key"?}` | `{cleared, seed_key?}` | Явное принятие доступного обновления: снимает `user_modified` с рядов происхождения источника (опционально для одного `seed_key`) и повторно применяет текущую версию — в итоге побеждает содержимое пакета. Неудачное повторное применение фиксируется в журнале аудита ровно один раз с исходом `error` и проявляется как типизированная ошибка `ADOPT_APPLY_FAILED` (уже зафиксированные freeze-clears сохраняют силу). |
| `POST` | `/admin/seed-sources/{source_id}/disable` | `ADMIN` / `SYSTEM_ADMIN` | — | source view | Отключённый источник не предоставляет ключей (планировщики его пропускают). Отозванный `bundled`-канал отклоняет; `default` может быть отключён. |
| `POST` | `/admin/seed-sources/{source_id}/enable` | `ADMIN` / `SYSTEM_ADMIN` | — | source view | Повторное включение. |
| `POST` | `/admin/seed-sources/{source_id}/retire` | `ADMIN` / `SYSTEM_ADMIN` | — | `{retired, kept, source}` | Озывает источник: его элементы переводятся в `retired` **только там, где их не предоставляет другой активный одобренный источник** (ряды, на которые ссылаются пациенты, сохраняются — отзыв, который не может быть выполнен безопасно, отклоняется с типизированной ошибкой, а не молча пропускает строку); источник отключается. Выполняется под advisory-лок канала применения (параллельное применение этого источника ожидает). Строки никогда не удаляются. |

Удалённые источники синхронизируются по 6-часовому циклу воркера (`sync-seed-sources`, замок на задачу); при запуске сидируются только три обязательных для приложения словаря (`seed_system`) и не записываются строки каталога. Встроенный в образ источник `default` доступен администратору для установки, одобрения и применения; при запуске ничего не загружается. См. `docs/SEEDING_AND_DEMOS.md` — формат пакета, приоритеты, жизненный цикл одобрения и модель угроз.

### `admin/tenants` — консоль оператора тенанта

Все маршруты доступны только `SYSTEM_ADMIN`. Журналируется в журнале аудита.

| Method | Path | Body / Query | Response | Notes |
|---|---|---|---|---|
| `GET` | `/admin/tenants` | query: `search?`, `is_active?`, `limit=50`, `offset=0` | `TenantListResponse` | Постраничный список тенантов. |
| `POST` | `/admin/tenants` | `TenantCreate` | `TenantResponse` (`201`) | Создание тенанта. |
| `GET` | `/admin/tenants/{tenant_id}` | — | `TenantDetailResponse` | Детали одного тенанта, включая статистику использования. |
| `PATCH` | `/admin/tenants/{tenant_id}` | `TenantUpdate` | `TenantResponse` | Частичное обновление. |
| `POST` | `/admin/tenants/{tenant_id}/deactivate` | — | `TenantResponse` | Мягкое удаление (`is_active = false`). |
| `POST` | `/admin/tenants/{tenant_id}/reactivate` | — | `TenantResponse` | Восстановление деактивированного тенанта. |
| `DELETE` | `/admin/tenants/{tenant_id}` | `HardDeleteConfirm` (typed-name) | `{message}` | Жёсткое удаление. Требуется подтверждение вводом имени. |
| `POST` | `/admin/tenants/{tenant_id}/switch` | — | `SwitchTenantResponse` | Выпуск ограниченной JWT для работы внутри другого тенанта; сохраняет `original_tenant_id`. `400`, если уже в сессии переключения. |
| `POST` | `/admin/tenants/exit-switch` | — | `SwitchTenantResponse` | Восстановление исходной сессии `SYSTEM_ADMIN` после переключения. |
| `GET` | `/admin/tenants/{tenant_id}/users` | query: `search?`, `limit=50`, `offset=0` | `TenantUserListResponse` | Постраничный список пользователей тенанта. |
| `PATCH` | `/admin/tenants/{tenant_id}/users/{user_id}` | `UpdateTenantUser` | `TenantUserResponse` | Обновление пользователя тенанта (роль / переключатель активности). |
| `PATCH` | `/admin/tenants/{tenant_id}/users/{user_id}/mfa` | `SetTenantUserMFA` (`{enforced}`) | `TenantUserResponse` | Принудительное включение/отключение TOTP MFA. `ADMIN` может действовать внутри своего тенанта, `SYSTEM_ADMIN` — в любом; единственный маршрут здесь, не ограниченный только `SYSTEM_ADMIN`. Журналируется как `user.mfa_enforce`. |
| `POST` | `/admin/tenants/{tenant_id}/invite` | `CreateInvitePayload` | `InviteResponse` | Выпуск токена приглашения, ограниченного тенантом (журналируется как `tenant.invite`). |
| `GET` | `/admin/tenants/{tenant_id}/audit` | query: `action?`, `outcome?`, `limit=50`, `offset=0` | `AuditListResponse` | Просмотр `audit_events` в рамках тенанта (только `SYSTEM_ADMIN`; администраторы тенанта используют `GET /admin/audit`, ограниченный их собственным тенантом). |
| `GET` | `/admin/audit/verify` | query: `tenant_id?`, `all?` | `AuditChainVerifyResponse` / `AuditChainVerifyAllResponse` | **Верификация цепочки аудита** (только `SYSTEM_ADMIN`): проходит по одной цепочке (по умолчанию — системная цепочка; `tenant_id=` — для тенанта; `all=true` — для всех цепочек) — непрерывность последовательности, хеш-связи, канонический пересчёт и головная запись. Возвращает `{chain: {chain_key, ok, entries, head_seq, first_bad_seq, reason}}`; разрыв или несоответствие — сигнал о несанкционированном изменении (критический лог `AUDIT_CHAIN_ALARM` на стороне сервера, без маркера ресинхронизации). Записи читаются до головной, а несоответствие только в головной записи перечитывается один раз перед срабатыванием оповещения, чтобы конкурентное добавление, зафиксированное во время верификации, не вызывало ложного оповещения (несоответствие, сохраняющееся после перечитывания, является несанкционированным изменением). |

### `admin/tenants` — консоль оператора тенанта

Все маршруты доступны только `SYSTEM_ADMIN`. Действия фиксируются в журнале аудита.

#### Конфигурация SSO для тенанта (Program Phase 12B) — `/admin/tenants/{tenant_id}/sso`

`ADMIN` управляет **собственным** тенантом (чужой id возвращает скрытый `404`,
фиксируется в журнале аудита); `SYSTEM_ADMIN` — в любом. Двери маршрутов: чтение — `settings:read`,
запись — `settings:write` (область TENANT). **Правило секретных слотов:** конфигурация
содержит только *имя* слота — значение секрета отклоняется (`422`); значение
хранится в системном keyring (`health-assistant/tenant-sso`) или в
env-переменной `HA_SSO_CLIENT_SECRET_<SLOT>` на хосте. `SYSTEM_ADMIN`
отклоняется для значений `default_role`/`group_role_map` (SSO никогда не выдаёт его).

| Method | Path | Body / Query | Response | Notes |
|---|---|---|---|---|
| `GET` | `/admin/tenants/{tenant_id}/sso` | — | `SSOConfigListResponse` | Привязки тенанта (секреты отображаются только как ссылки на слоты). |
| `POST` | `/admin/tenants/{tenant_id}/sso` | `SSOConfigCreate` | `SSOConfigResponse` (`201`) | Привязка одного OIDC-провайдера (issuer уникален в пределах тенанта; стартует с `enabled=false`). Фиксируется в журнале аудита (`sso_config_created`). |
| `PATCH` | `/admin/tenants/{tenant_id}/sso/{config_id}` | `SSOConfigUpdate` | `SSOConfigResponse` | Частичное обновление (`enabled` — безопасный переключатель вкл/выкл). Фиксируется в журнале аудита с именами изменённых полей (никогда — значения секретов). |
| `DELETE` | `/admin/tenants/{tenant_id}/sso/{config_id}` | — | `{message}` | Отвязка провайдера (существующие ссылки сохраняют свои записи; поток отключён). Фиксируется в журнале аудита. |
| `POST` | `/admin/tenants/{tenant_id}/sso/{config_id}/test-connection` | — | `SSOTestConnectionResponse` | Discovery + проверка секретного слота — один бит на проверку, текст ошибки без раскрытия; никогда не возвращает секрет или дамп discovery. Фиксируется в журнале аудита. |

#### SCIM-токены (Program Phase 12B) — `/admin/tenants/{tenant_id}/scim-tokens`

Та же граница тенанта; дверь `tenant:manage` (область TENANT).

| Method | Path | Body / Query | Response | Notes |
|---|---|---|---|---|
| `GET` | `/admin/tenants/{tenant_id}/scim-tokens` | — | `SCIMTokenListResponse` | Проекции без хэшей (имя, области, активность, срок действия). |
| `POST` | `/api/v1/admin/tenants/{tenant_id}/scim-tokens` | `SCIMTokenCreate` (`{name, expires_at?}`) | `SCIMTokenCreatedResponse` (`201`) | **Одноразовый токен в открытом виде** (`ha_scim_…`) передаётся только в этом ответе; хранится лишь sha256. Фиксируется в журнале аудита (`scim.token_created`). |
| `DELETE` | `/admin/tenants/{tenant_id}/scim-tokens/{token_id}` | — | `{message}` | Отозвать (`active=false`): bearer перестаёт резолвиться при следующем запросе. Фиксируется в журнале аудита (`scim.token_revoked`). Повторное отозвание возвращает `409`. |

### `auth/sso` — OIDC-вход на уровне тенанта (Program Phase 12B)

`status`/`authorize`/`callback` — маршруты аутентификации без предварительной авторизации
(ограничены по частоте в рамках бюджета логина); `/auth/sso/link` — маршрут сессии.
Типизированные отказы несут стабильный `code` (`sso_*`) — см. `SECURITY.md`
для правил (обязательная верифицированная почта, только привязка, без слияния, JIT ограничен доменом +
картой ролей, сбой IdP никогда не затрагивает локальный путь по паролю).

| Method | Path | Body / Query | Response | Notes |
|---|---|---|---|---|
| `POST` | `/auth/sso/status` | `{email}` | `{sso_available}` | Проверка на странице входа: разрешает ли домен этого e-mail включённую конфигурацию активного тенанта? Один бит — без перечисления тенантов. |
| `POST` | `/auth/sso/authorize` | `{email}` or `{tenant_slug}` | `{authorization_url, issuer}` | Запускает поток (code + PKCE S256 + state/nonce, привязанные на стороне сервера, 10 минут, одноразовое). Неизвестный/отключённый домен → `404 sso_unavailable`; отсутствует секрет хоста → `503 sso_client_secret_missing`; провайдер недоступен → `503 sso_provider_unavailable`. |
| `GET` | `/auth/sso/callback` | query: `code`, `state`; `browser=1` for the redirect flavor | `TokenResponse` (+ §10 cookies) or `302` to the SPA | Проверяет ID-токен (JWKS RS256, `iss`/`aud`/`exp`/`nonce`), устанавливает привязку, выполняет JIT-провижининг или отклоняет: `400 sso_state_invalid` (неизвестное/истёкшее/повторное state), `401 sso_token_invalid` / `sso_nonce_mismatch`, `403 sso_email_unverified` / `sso_domain_not_allowed` / `sso_jit_disabled`, `409 sso_link_required` (в теле — одноразовый `link_token`) / `sso_email_conflict`. Сессия `auth_mode="oidc"`. **Паритет политик тенанта (12C1):** IP-белый список проверяется до провижининга (`403 ip_not_allowed`, фиксируется в журнале аудита); если политика тенанта, зарегистрированный секрет TOTP или `mfa_enforced` требуют MFA, а ID-токен **не** подтверждает второй фактор (значения `amr` по RFC 8176 или многофакторный `acr`), callback отвечает `401 {"detail": "mfa_required", "mfa_token", "enrollment_needed", "origin": "sso"}` вместо токенов — завершите на `/auth/mfa/verify`, который создаёт сессию `auth_mode="oidc"`. Режим редиректа `browser=1` также отвечает на этот вызов в формате JSON (вызов нельзя безопасно передать через редирект) — SPA, поддерживающие MFA-over-SSO, должны использовать JSON-режим (fetch) для callback. |
| `POST` | `/auth/sso/link` | `{link_token}` (session) | `{linked, identity}` | Аутентифицированный поток привязки: локальный пользователь, вошедший в систему, подтверждает, пока намерение ещё актуально (10 минут, одноразовое, исполнитель должен владеть e-mail и тенантом из намерения). Фиксируется в журнале аудита (`auth.sso_link`). |

### `scim/v2` — интерфейс каталога SCIM 2.0 (Программа, фаза 12B)

Принципал с bearer-токеном (класс маршрутов `token_scim`): привязанное к тенанту удостоверение `scim_tokens` — никогда не сессия, никогда не JWT. Неверный/отсутствующий/отозванный/истёкший bearer → `401` по схеме ошибок SCIM (фиксируется в журнале аудита). Идентификаторы из другого тенанта получают скрытый `404`. Депровижининг (DELETE или `active=false`) деактивирует учётную запись и инкрементирует `token_version` — все активные сессии прекращают действие; записи здесь никогда не удаляются жёстко.

| Method | Path | Body / Query | Response | Notes |
|---|---|---|---|---|
| `GET` | `/scim/v2/Users` | `startIndex`, `count≤200`, `filter=userName eq "…"` | ListResponse envelope | Пагинация по RFC 7644 (1-based `startIndex`) + единственный поддерживаемый фильтр. |
| `POST` | `/scim/v2/Users` | SCIM User (`userName` required) | SCIM User (`201` + `Location`) | Провижининг каталога; роль ограничена `default_role` из конфигурации SSO тенанта (иначе `USER`). Дубликат email → `409`. |
| `GET` | `/scim/v2/Users/{id}` | — | SCIM User | Чужой тенант → скрытый `404`. |
| `PATCH` | `/scim/v2/Users/{id}` | PatchOp (`replace` on `active`/`userName`/`name.*`/`displayName`) | SCIM User | `active=false` — депровижининг (аудит `scim.user_deactivated`); неизвестные пути → `400`. |
| `DELETE` | `/scim/v2/Users/{id}` | — | `204` | Депровижининг: деактивация + инкремент `token_version` (аудит `scim.user_deprovisioned`); повторные удаления идемпотентны. |
| `GET` | `/scim/v2/Groups` | `startIndex`, `count`, `filter=displayName eq "…"` | ListResponse envelope | Каждая группа содержит своих участников. |
| `POST` | `/scim/v2/Groups` | SCIM Group (`displayName` required, `members?`) | SCIM Group (`201`) | Уникальное отображаемое имя в рамках тенанта; изменения состава участников фиксируются в журнале аудита. |
| `GET` | `/scim/v2/Groups/{id}` | — | SCIM Group | — |
| `PATCH` | `/scim/v2/Groups/{id}` | PatchOp (`displayName` replace, members add/remove/replace) | SCIM Group | Изменения состава участников пересчитывают роли затронутых участников через `group_role_map` тенанта (аудит `scim.role_change`; никогда не SYSTEM_ADMIN). |
| `DELETE` | `/scim/v2/Groups/{id}` | — | `204` | Участники удаляются каскадно; фиксируется в журнале аудита (`scim.group_deleted`). |

### `admin/integrations` — глобальное включение интеграций

Все маршруты доступны только `SYSTEM_ADMIN`.

| Method | Path | Response | Notes |
|---|---|---|---|
| `GET` | `/admin/integrations` | `List[{domain, name, version, is_enabled, on_filesystem, description, categories, kind, capabilities}]` | Объединяет манифесты на диске (включая поля идентификации) с состоянием БД; устаревшие домены, существующие только в БД, имеют `on_filesystem: false`. |
| `POST` | `/admin/integrations/{domain}/enable` | `{message}` | Глобальное включение; создаёт запись `SystemIntegration` + переинициализирует реестр. |
| `POST` | `/admin/integrations/{domain}/disable` | `{message}` | Глобальное отключение. |

---

## Клиническая запись пациента

### `patients`

> Идентичность пациента и показания биомаркеров управляются через выделенные доменные эндпоинты, возвращающие JSON в формате ORM (snake_case + поля приложения, такие как `biomarker_id`, `normalized_value`). Это основной API-интерфейс фронтенда. Для **канонического взаимодействия FHIR R4** см. фасад [`/fhir/R4/*`](#fhir-r4-facade).

| Метод | Путь | Аутентификация | Тело | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/patients` | session · `patient:read` @ `own` | query: `tenant_id?`, `user_id?`, `limit=10`, `offset=0` | `List[patient]` | Учитывает гранты: роли персонала видят список тенанта; `USER` (и `MANAGER` с назначенным скоупом) видят собственных пациентов + гранты команды ухода. `SYSTEM_ADMIN` может переопределить `tenant_id`. |
| `POST` | `/patients` | any | словарь пациента (форма ORM) | `patient` | `USER` автоматически привязан к собственному `user_id`. |
| `GET` | `/patients/{patient_id}` | `check_patient_access` | — | `patient` | Проверяется принадлежность к тенанту + владение/грант. |
| `PUT` | `/patients/{patient_id}` | `check_patient_access` (write) | словарь пациента | `patient` | Обновление данных пациента. |
| `DELETE` | `/patients/{patient_id}` | `check_patient_access` | — | `{message}` | Удаление пациента + всех связанных клинических данных. Не-админ / не-`SYSTEM_ADMIN` должен быть владельцем пациента. |
| `PUT` | `/patients/{patient_id}/layout` | `check_patient_access` (write) | словарь макета | `patient` | **Устаревший однослотовый** `Patient.dashboard_layout`. Для сохранения нескольких макетов используйте `/patients/{id}/layouts/*`. |

### `patients/{patient_id}/access` — гранты команды ухода

Кто имеет доступ к записи этого пациента. Базовая привилегия `patient:grant`; доступ на уровне строки + уровень повторно проверяются в обработчике (владелец = полное управление, персонал по скоупу тенанта, клиницисты с грантом `read` могут просматривать реестр).

| Метод | Путь | Аутентификация | Тело | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/patients/{patient_id}/access` | session · `patient:grant` @ `grant` | — | `{items: [grant]}` | Реестр грантов (активные, ожидающие и завершённые записи), от новых к старым, с разрешённым `grantee_label`. |
| `POST` | `/patients/{patient_id}/access` | session · `patient:grant` @ `grant` | `{permission, grantee_user_id? , grantee_doctor_id?, source?, expires_at?, reason?}` | `grant` (`201`) | Грант персонала (`admin`/`care_team`) → активен сразу; доля владельца пациента (`patient`) → `pending` до принятия грантом персоналом; `guardian` — только для админа, для пациентов без владельца. **Ограничение step-up** (12C1): требуется подтверждение `grant_admin` (`403 step_up_required`), а `PATCH` гранта с повышением до `admin` требует нового подтверждения. Ошибки: `400` врач без связанного пользователя / оба или ни один получатель, `403` источник не разрешён для этого вызывающего (или доля пациента отключена), `404` неизвестный получатель/пациент, `409` для этой идентичности уже существует активный или ожидающий грант, `422` некорректная форма. |
| `PATCH` | `/patients/{patient_id}/access/{grant_id}` | session · `patient:grant` @ `grant` | `{permission?, expires_at?, reason?}` | `grant` | Обновление со стороны выдавшего (привилегия / срок / причина). Семантика очистки: JSON `null` очищает `expires_at`/`reason`; опущенное поле остаётся без изменений. Без смены статуса — `409` для завершённых записей. |
| `DELETE` | `/patients/{patient_id}/access/{grant_id}` | session · `patient:grant` @ `grant` | — | `grant` | Отозвать (→ `revoked`); получатель немедленно теряет доступ и получает уведомление. Владелец пациента может отозвать доли, которые он инициировал. |

Ответ гранта: `{id, patient_id, grantee_user_id, grantee_doctor_id,
permission, source, status, granted_by, granted_at, accepted_at, expires_at,
reason, grantee_label}`. Break-glass никогда не является грантом — экстренное
повышение — отдельный механизм (`access_elevations`).

### `patients/{patient_id}/layouts` — сохранение макетов панели

Сохранение нескольких макетов панели на пару `(patient_id, user_id)`. Все маршруты
проходят `check_patient_access`.

| Method | Path | Body | Response | Notes |
|---|---|---|---|---|
| `GET` | `/patients/{patient_id}/layouts` | — | `List[PatientLayoutResponse]` | Список сохранённых раскладок вызывающего для данного пациента. |
| `GET` | `/patients/{patient_id}/layouts/active` | — | `PatientLayoutResponse` (`404` if none) | Текущая активная раскладка. |
| `POST` | `/patients/{patient_id}/layouts` | `PatientLayoutCreate` | `PatientLayoutResponse` (`201`) | Сохранить новую раскладку. |
| `PUT` | `/patients/{patient_id}/layouts/{layout_id}` | `PatientLayoutUpdate` | `PatientLayoutResponse` | Обновление. |
| `DELETE` | `/patients/{patient_id}/layouts/{layout_id}` | — | `204` | Удаление. |

### `observations` — измерения биомаркеров

| Method | Path | Auth | Body / Query | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/observations` | any | `patient_id?`, `code?`, `start_date?`, `end_date?`, `limit=100`, `offset=0` | `List[observation]` | `USER` без `patient_id` получает `{items:[], total:0}`. |
| `POST` | `/observations` | `check_patient_access` | observation dict (FHIR-shape `subject.reference` or top-level `patient_id`) | `observation` | Записывает запись в `AuditLog` (происхождение) и передаёт данные в движок правил уведомлений. |
| `GET` | `/observations/{observation_id}` | tenant-scoped | — | `observation` | 404 при межтенантном доступе. |
| `DELETE` | `/observations/{observation_id}` | `USER` patient-access check via `subject.reference` | — | `{message}` | Записывается в журнал аудита. |

### `examinations` — осмотры

Контейнер для осмотров. Содержит документы, наблюдения, препараты, врачей, концепт категории, организацию и ссылки на события. Доступ пациента обеспечивается через `check_examination_access` (цепочка через `check_patient_access`; см. [write hooks](../../../docs/dev/sdk/authoring-and-configuration.md#clinical-events--examinations-write-hooks)).
Ответы включают два необязательных поля происхождения интеграции
(`source_integration_id`, `external_id`), заполняемые только для записей,
созданных синхронизацией интеграции.

| Метод | Путь | Авторизация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/examinations` | any | `patient_id?`, `limit=50`, `offset=0` | `List[ExaminationSummaryResponse]` | Пользователь `USER` без явного `patient_id` ограничен только своими пациентами. |
| `POST` | `/examinations` | `get_current_user` | `ExaminationCreate` | `ExaminationResponse` | Дедупликация по `(patient, date, category, notes)` для клиентов UI, если не задан `auto_extract_metadata`; для интеграционных клиентов — по `(tenant, patient, source_integration_id, external_id)`, если предоставлены оба поля происхождения. |
| `GET` | `/examinations/{examination_id}` | `check_examination_access` | — | `ExaminationResponse` | Детальная информация со связями (врачи, документы, медикаменты, наблюдения, категория, организация, event_links). |
| `PUT` | `/examinations/{examination_id}` | `check_examination_access` | `ExaminationUpdate` | `ExaminationResponse` | Изменение даты каскадно распространяется на связанные Observations (`effective_datetime`) и Medications (`start_date`). |
| `DELETE` | `/examinations/{examination_id}` | `check_examination_access` | — | `{message}` | Удаление + все связанные клинические данные + файлы документов. |
| `POST` | `/examinations/bulk-delete` | `get_current_user` | `ExaminationBulkDeleteRequest` | `{message, deleted_count}` | Пользователь `USER` ограничен своими пациентами. |
| `GET` | `/examinations/categories` | any | — | `List[str]` | Отсортированный список концептов `EXAMINATION_CATEGORY` (тенант + глобальные). |
| `GET` | `/examinations/{examination_id}/status` | `check_examination_access` | — | `ExaminationStatusResponse` | Статус извлечения + статус извлечения по каждому документу. |
| `GET` | `/examinations/{examination_id}/documents` | `check_examination_access` | — | list of doc dicts | Неотредактированные (топовые) документы. |
| `POST` | `/examinations/{examination_id}/extract` | `check_examination_access` | `ExaminationExtractRequest?` (mode: `full` \| `extract_only`) | `{message, job_id, mode}` | Ручной запуск AI-извлечения. |
| `GET` | `/examinations/{examination_id}/logs` | `check_examination_access` | — | `List[TaskLogResponse]` | Журналы задач для осмотра + его документов. |

### `documents`

| Метод | Путь | Авторизация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/documents` | any | `limit=50`, `offset=0` | список словарей документов | Администраторы/менеджеры/`SYSTEM_ADMIN` видят весь тенант; `USER` — только собственные документы. |
| `POST` | `/documents` | `get_current_user` | multipart: `file` *, `patient_id?`, `examination_id?`, `include_in_extraction?` | словарь документа | Загрузка + запуск OCR (Celery или синхронный fallback `BackgroundTasks`) при `include_in_extraction`. Действует белый список форматов загрузки (PDF/изображения/DICOM/текст); 413 при превышении `MAX_UPLOAD_SIZE`. |
| `GET` | `/documents/{document_id}` | владелец / администратор / `SYSTEM_ADMIN` | — | словарь документа |  |
| `PATCH` | `/documents/{document_id}` | владелец / администратор / `SYSTEM_ADMIN` | `DocumentUpdate` | `DocumentResponse` | Повторно запускает кумулятивную экстракцию, если изменён флаг `include_in_extraction` или `extracted_text`. |
| `DELETE` | `/documents/{document_id}` | владелец / администратор / `SYSTEM_ADMIN` | — | `{message}` |  |
| `POST` | `/documents/{document_id}/edit` | владелец / администратор / `SYSTEM_ADMIN` | `DocumentEdit` (обрезка / яркость / контраст) | `DocumentResponse` | Создаёт новый дочерний документ. |
| `GET` | `/documents/{document_id}/presign` | `get_current_user` | — | `{url}` | Выдаёт короткоживущий presigned JWT, привязанный к данному документу — для использования в `<img src>`/`<iframe>`, которые не могут передавать `Authorization`. |
| `GET` | `/documents/{document_id}/download` | presigned `?token=` | — | `FileResponse` | Claims токена повторно проверяются по актуальному документу и пользователю (совпадение тенанта + активный `user_id` — S8); для типов активного контента принудительно `attachment`; `nosniff` всегда установлен (аудит A3). |
| `GET` | `/documents/{document_id}/preview?page=0` | presigned `?token=` ИЛИ `Authorization: Bearer` (проверка тенанта; `SYSTEM_ADMIN` освобождён) | — | изображение (JPEG/PNG) | Кадр DICOM / страницы PDF конвертируются на лету. Заголовки `X-Total-Pages` + `X-Current-Page`. |
| `POST` | `/documents/{document_id}/extract` | владелец / администратор / `SYSTEM_ADMIN` | — | `{job_id, message}` | Запуск экстракции. |
| `GET` | `/documents/{document_id}/extract/status` | владелец / администратор / `SYSTEM_ADMIN` | — | `{status, progress, error_message}` |  |
| `POST` | `/documents/preview-temp?page=0` | `get_current_user` | multipart: `file` | изображение (JPEG) | Временный предпросмотр DICOM/PDF перед сохранением в осмотр. |
| `GET` | `/documents/{document_id}/dicom-metadata` | `get_current_user` | — | `{tag → {label, value}}` | Чтение тегов pydicom; отклоняет файлы, не являющиеся `.dcm`. |

### `clinical-events` — health journey и эпизоды

> См. [CLINICAL_EVENTS.md](../../../docs/dev/clinical-events.md) для схемы типа-шаблона
> (`schedule_kind`, `metadata_schema`, система категорий) и того, как экземпляры событий
> отображаются в календаре.

**Типы событий** (шаблон):

| Method | Path | Auth | Body | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/clinical-events/types` | any | — | `List[ClinicalEventTypeResponse]` | Тенант + глобальные, `category_concept` предзагружено. |
| `POST` | `/clinical-events/types` | `get_current_user` | `ClinicalEventTypeCreate` | `ClinicalEventTypeResponse` | Slug глобально уникален; `tenant_id = caller's`. |
| `GET` | `/clinical-events/types/{type_id}/biomarkers` | any | — | `List[BiomarkerResponse]` | Связанные биомаркеры через `concept_edges` (`MONITORS`, `APPROVED`). |
| `POST` | `/clinical-events/types/{type_id}/biomarkers` | `get_current_user` | `BiomarkerCorrelationCreate` | — | Привязать биомаркер (идемпотентно по паре). |
| `DELETE` | `/clinical-events/types/{type_id}/biomarkers/{biomarker_id}` | `get_current_user` | — | `{message}` | Удалить связь. |

**Экземпляры событий** (health journey); см. [write hooks](../../../docs/dev/sdk/authoring-and-configuration.md#clinical-events--examinations-write-hooks)).
Ответы содержат два необязательных поля происхождения интеграции
(`source_integration_id`, `external_id`), заполняемые только для записей,
созданных синхронизацией интеграции.

| Method | Path | Auth | Body / Query | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/clinical-events` | any | `patient_id?`, `examination_id?`, `status?`, `active_on?`, `onset_on?`, `date_range?`, `limit?`, `offset?` | `List[ClinicalEventResponse]` | В рамках тенанта, с пагинацией, мягкое удаление исключено. |
| `POST` | `/clinical-events` | `get_current_user` | `ClinicalEventCreate` | `ClinicalEventResponse` | Создать экземпляр. Вызовы из UI получают поведение create-always; вызовы из интеграций дедуплицируют по `(tenant, patient, source_integration_id, external_id)`, если оба поля происхождения указаны. |
| `GET` | `/clinical-events/{event_id}` | tenant-scoped | — | `ClinicalEventResponse` |  |
| `PUT` | `/clinical-events/{event_id}` | `get_current_user` | `ClinicalEventUpdate` | `ClinicalEventResponse` |  |
| `DELETE` | `/clinical-events/{event_id}` | `get_current_user` | — | `{message}` | Мягкое удаление (tombstone) + уведомление об удалении. |
| `POST` | `/clinical-events/{event_id}/link-examination` | `get_current_user` | `EventExaminationLinkBase` | `ClinicalEventResponse` | Отклоняет дубликаты. |
| `POST` | `/clinical-events/{event_id}/link-observation` | `get_current_user` | `EventObservationLinkBase` | `ClinicalEventResponse` | Отклоняет дубликаты. |
| `POST` | `/clinical-events/{event_id}/link-anatomy` | `get_current_user` | `EventAnatomyLinkCreate` (`primary_site` / `radiates_to` / `referred_to`) | `ClinicalEventResponse` |  |
| `DELETE` | `/clinical-events/{event_id}/unlink-anatomy/{anatomy_id}` | `get_current_user` | — | `ClinicalEventResponse` |  |
| `POST` | `/clinical-events/{event_id}/occurrences` | `get_current_user` | `ClinicalEventOccurrenceCreate` | `ClinicalEventResponse` | Добавить дискретный эпизод к health journey. |
| `DELETE` | `/clinical-events/{event_id}/occurrences/{occurrence_id}` | `get_current_user` | — | `ClinicalEventResponse` | Удалить одно вхождение. |
| `GET` | `/clinical-events/{event_id}/insights` | `get_current_user` | — | insights dict | Инсайты health journey, основанные на типе: текущая фаза, предстоящие/просроченные вехи, рекомендуемые биомаркеры, флаг просрочки. Вычисляется, не сохраняется. |

---

## Лечение и оповещения

### `medications` — каталог + экземпляры пациента

Записи в каталог используют модель областей видимости Phase-A: любая роль может создавать (USER→user-scope, ADMIN/MANAGER→tenant, SYSTEM_ADMIN→system); обновление/удаление ограничены областью видимости и владением.
Маршруты экземпляров пациента используют `check_patient_access` / `check_medication_access`.

| Method | Path | Auth | Body / Query | Response |
|---|---|---|---|---|
| `GET` | `/medications/catalog` | any | `search?` | `List[MedicationCatalogResponse]` |
| `GET` | `/medications/catalog/{catalog_id}` | any | — | `MedicationCatalogResponse` |
| `POST` | `/medications/catalog` | scope-derived | `MedicationCatalogCreate` | `MedicationCatalogResponse` |
| `PUT` | `/medications/catalog/{catalog_id}` | scope+ownership | `MedicationCatalogUpdate` | `MedicationCatalogResponse` |
| `DELETE` | `/medications/catalog/{catalog_id}` | scope+ownership | — | `{status, message}` |
| `GET` | `/medications/catalog/{catalog_id}/usage` | any | — | usage report |
| `POST` | `/medications/catalog/{catalog_id}/reprocess` | any | — | `MedicationCatalogResponse` (повторный запуск AI-обогащения) |
| `GET` | `/medications/patient/{patient_id}` | `check_patient_access` | — | `List[MedicationRecordResponse]` |
| `POST` | `/medications/patient/{patient_id}` | `check_patient_access` | `MedicationRecordCreate` | `MedicationRecordResponse` |
| `GET` | `/medications/{medication_id}` | `check_medication_access` | — | `MedicationRecordResponse` |
| `PUT` | `/medications/{medication_id}` | `check_medication_access` | `MedicationRecordUpdate` | `MedicationRecordResponse` |
| `DELETE` | `/medications/{medication_id}` | `check_medication_access` | — | `{message}` |

### `allergies` — каталог + экземпляры пациента

Та же модель областей видимости, что и для медикаментов. Дублирует эквивалентный набор эндпоинтов медикаментов
(получение одиночного экземпляра, межпациентское использование, AI-переработка).

| Method | Path | Auth | Body / Query | Response |
|---|---|---|---|---|
| `GET` | `/allergies/catalog` | any | `search?` | `List[AllergyCatalogResponse]` |
| `GET` | `/allergies/catalog/{catalog_id}` | any | — | `AllergyCatalogResponse` |
| `POST` | `/allergies/catalog` | scope-derived | `AllergyCatalogCreate` | `AllergyCatalogResponse` |
| `PUT` | `/allergies/catalog/{catalog_id}` | scope+ownership | `AllergyCatalogUpdate` | `AllergyCatalogResponse` |
| `DELETE` | `/allergies/catalog/{catalog_id}` | scope+ownership | — | `{status, message}` |
| `GET` | `/allergies/catalog/{catalog_id}/usage` | any | — | `List[{allergy, patient}]` | Межпациентские непереносимости, указывающие на этот аллерген из каталога (заполняет вкладку страницы деталей). |
| `POST` | `/allergies/catalog/{catalog_id}/reprocess` | any | — | `AllergyCatalogResponse` | AI-обогащение полей description / typical_reactions записи каталога (best-effort — no-op, если NLP-бэкенд не подключён). |
| `GET` | `/allergies/active` | any | — | `List[AllergyIntoleranceResponse]` | Для `USER` возвращает собственных пациентов; в остальных случаях — активные аллергии всего тенанта. Заполняет карточку `AllergyAlertsCard` на дашборде. |
| `GET` | `/allergies/patient/{patient_id}` | `check_patient_access` | — | `List[AllergyIntoleranceResponse]` |
| `POST` | `/allergies/patient/{patient_id}` | `check_patient_access` | `AllergyIntoleranceCreate` | `AllergyIntoleranceResponse` |
| `GET` | `/allergies/{allergy_id}` | `check_allergy_access` | — | `AllergyIntoleranceResponse` |
| `PUT` | `/allergies/{allergy_id}` | `check_allergy_access` | `AllergyIntoleranceUpdate` | `AllergyIntoleranceResponse` |
| `DELETE` | `/allergies/{allergy_id}` | `check_allergy_access` | — | `{message}` |

### `vaccines` — каталог + иммунизации пациента

Та же модель области доступа. Повторяет паттерн модуля medications: `VaccineCatalog` — это справочная запись с кодом CVX (продукт); `PatientImmunization` — запись о введённой дозе для конкретного пациента. Связи «вакцина → заболевание» — это данные графа знаний: утверждённые строки `concept_edges` с типом `PREVENTS`, сидируемые из читаемых ссылок `target_diseases` в `vaccines.json` (миграция `0012` удалила колонку JSONB). Запрос доступны через `GET /catalogs/{type}/{id}/relations`; это не поле строки (схемы записи/чтения не содержат `target_diseases`; отправка такого поля возвращает 422).

```
# Catalog CRUD (POST/PUT bodies are the typed write schemas, extra="forbid";
# the slug is derived server-side from the name — clients never send it)
GET    /api/v1/vaccines/catalog?search=            → List[VaccineCatalogResponse]
GET    /api/v1/vaccines/catalog/{catalog_id}       → VaccineCatalogResponse
POST   /api/v1/vaccines/catalog                    → VaccineCatalogResponse  (201; scope derived from role)
PUT    /api/v1/vaccines/catalog/{catalog_id}       → VaccineCatalogResponse  (scope + ownership gated)
DELETE /api/v1/vaccines/catalog/{catalog_id}                                  (scope + ownership gated)

# Patient immunization instances (patient-access scoped)
GET    /api/v1/vaccines/patient/{patient_id}       → List[PatientImmunizationResponse]
POST   /api/v1/vaccines/patient/{patient_id}       → PatientImmunizationResponse
GET    /api/v1/vaccines/{immunization_id}          → PatientImmunizationResponse
PUT    /api/v1/vaccines/{immunization_id}          → PatientImmunizationResponse
DELETE /api/v1/vaccines/{immunization_id}
```

FHIR: `GET /api/v1/fhir/R4/Immunization?patient={id}&date=&status=` возвращает Bundle типа searchset (строка `PatientImmunization` проецируется в канонический R4-ресурс `Immunization` через `to_fhir_dict()`). `VaccineCatalog` проецируется в `Medication`. Вакцины также доступны через унифицированные эндпоинты каталога (`/catalogs/vaccine`, `/catalogs/search?q=&types=vaccine`) и в межкалоговом графе знаний.

### `notifications` — унифицированные уведомления из множества источников

> См. [NOTIFICATION_SYSTEM.md](../../../docs/dev/notification-system.md) для полной архитектуры (модель fan-out, разрешение целевых получателей, движок правил, real-time WS).

| Метод | Путь | Аутентификация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/notifications/vapid-public-key` | **нет** | — | `{public_key}` | Регистрация Web Push. |
| `POST` | `/notifications/subscribe` | любая | `SubscribeRequest` | `{status, id}` | Обёртка `{subscription, device_id?, user_agent?}`. |
| `GET` | `/notifications/inbox` | любая | `status?`, `category?`, `source?`, `patient_id?`, `limit=50` (макс. 100), `offset=0` | `InboxResponse` | Личный входящий для пользователя, связанный с событием уведомления. Доступ к `patient_id` проверяется. |
| `GET` | `/notifications/unread-count` | любая | — | `{count}` | Значок колокольчика. |
| `PATCH` | `/notifications/{recipient_id}/read` | любая | — | `{status}` | 404 при межтенантном доступе. |
| `PATCH` | `/notifications/{recipient_id}/dismiss` | любая | — | `{status}` |  |
| `POST` | `/notifications/read-all` | любая | — | `{status, marked_read}` |  |
| `GET` | `/notifications/admin` | `ADMIN`/`MANAGER`/`SYSTEM_ADMIN` | `tenant_id?`, `type?`, `source?`, `category?`, `limit=50`, `offset=0` | `AdminFeedResponse` | В пределах тенанта (или межтенантно для `SYSTEM_ADMIN`). |
| `GET` | `/notifications/admin/stats` | `ADMIN`/`MANAGER`/`SYSTEM_ADMIN` | `tenant_id?` | словарь статистики | `by_source`, `by_category`, `delivery` (канал × статус), `recipients`, `unique_recipients`, `total`. |
| `GET` | `/notifications/admin/{notification_id}/delivery` | `ADMIN`/`MANAGER`/`SYSTEM_ADMIN` | — | детали доставки | Разбивка по получателям (email отправителя разрешён, статус по каналам). |
| `POST` | `/notifications/triggers` | любая | `TriggerCreate` | словарь триггера | `TriggerType`: `TIME` (разовый) или `RECURRING` (по системным часам + необязательные дни недели). Доступ к `patient_id` проверяется. |
| `GET` | `/notifications/triggers` | любая | `patient_id?` | список | Без `patient_id`: в пределах тенанта (для вкладки «Напоминания» в Центре уведомлений). |
| `DELETE` | `/notifications/triggers/{trigger_id}` | любая | — | — | Ограничено тенантом; межтенантный запрос — no-op. |
| `POST` | `/notifications/triggers/{trigger_id}/test` | любая | — | `{status, message}` | Немедленное срабатывание для тестирования. |
| `GET` | `/notifications/preferences` | любая | `integration_id?` | `NotificationPreferencesResponse` | Все доступные виды уведомлений (источники + каналы + типы по экземплярам интеграций) + их текущее состояние `enabled`. Необязательный `integration_id` ограничивает выборку одним экземпляром (вкладка по экземпляру). Каждый вид несёт `manage_url` + `mutable`. |
| `PUT` | `/notifications/preferences/{kind_id}` | любая | `{enabled: bool}` | `{status, kind_id, enabled}` | Включение/отключение любого вида. `kind_id` — это `source:{SOURCE}`, `channel:{CHANNEL}` или `integration:{integration_id}:{type_id}`. Маршрутизация в соответствующее хранилище (иерархические настройки или JSONB по экземпляру). 404 — неизвестный вид; 400 — попытка отключить неизменяемый вид (критичный для безопасности). |

### `notification-rules` — оповещения о порогах биомаркеров

Правила оцениваются при каждом поступлении наблюдения (`fhir_service.create_observation`
→ `notification_rule_service.evaluate_and_fire`).

| Method | Path | Auth | Body / Query | Response |
|---|---|---|---|---|
| `GET` | `/notification-rules` | any | `patient_id?`, `biomarker_id?`, `enabled?`, `limit=100` (max 200), `offset=0` | `NotificationRuleListResponse`. При указании `patient_id` вызывающая сторона должна иметь доступ к данному пациенту. Без него роли на уровне тенанта (SYSTEM_ADMIN/ADMIN, MANAGER с tenant-scope) видят правила тенанта; USER или MANAGER с assigned-scope видит только правила, привязанные к пациентам, к которым у него есть доступ. |
| `POST` | `/notification-rules` | any | `NotificationRuleCreate` | `NotificationRuleRead` |
| `GET` | `/notification-rules/{rule_id}` | any | — | `NotificationRuleRead` |
| `PUT` | `/notification-rules/{rule_id}` | any | `NotificationRuleUpdate` | `NotificationRuleRead` |
| `DELETE` | `/notification-rules/{rule_id}` | any | — | `{status}` |
| `POST` | `/notification-rules/{rule_id}/test` | any | — | `{status, message}` |

---

## Каталоги и справочные данные

Health Assistant объединяет свои справочные словари (анатомия, таксономия/концепты,
биомаркеры, медикаменты, аллергии, вакцины) в единый **Catalog Registry**
(`app/catalogs/`). Каждый каталог соответствует одному контракту CRUD/доступ/поиск/FHIR/edge,
реализованному через мета-слой, управляемый реестром, который **дополняет** (а не
заменяет) доменные эндпоинты (`/biomarkers`, `/medications`, `/anatomy`,
`/concepts`, `/allergies`, `/vaccines`).

Доступ основан на **владении через уровни scope** (фаза A), а не на чистом RBAC: каждый
элемент несёт `scope` — `system` | `tenant` | `user`. Любой аутентифицированный пользователь
может **создавать** — scope определяется из роли (SYSTEM_ADMIN→system, ADMIN/MANAGER→tenant,
USER→user; концепты следуют RBAC курируемой таксономии `ConceptService`). Обновление/удаление:
`system`→SYSTEM_ADMIN, `tenant`→ADMIN/MANAGER, `user`→создатель или ADMIN.
`CatalogPermissionDenied` → 403, конфликты уникальности → `409`
(`{"code": "catalog_conflict", "field": ...}`), неизвестные/только-для-чтения поля тела запроса →
`422`. Каждая запись добавляет строку в `CatalogAuditLog` (фаза B).

**Идентификаторы ссылок проверяются на видимость.** Явный
`class_concept_id`, `parent_id` концепта или идентификатор класса анатомии/биомаркера должен
указывать на строку, которая существует и видна вызывающей стороне — системную строку
(`tenant_id IS NULL`) или строку собственного тенанта актора. Всё остальное — несуществующий
идентификатор или приватный концепт другого тенанта — возвращает типизированный **400**
(`CatalogReferenceError`), сообщение которого не раскрывает скрытую строку, при создании и
обновлении, на обоих входах. Ссылки по slug (`class_concept_slug`, `parent`
концепта) разрешаются в рамках тенанта аналогичным образом: явный slug, который не
разрешается, возвращает **400**, а не молча отбрасывается. Фолбэк по строковому имени
отсутствует: поле **`category`** биомаркера было упразднено в пользу
`class_concept_slug` / `class_concept_id` (тело запроса, которое всё ещё передаёт
`category`, возвращает **422**, как и любое неизвестное поле). Ссылка, которая
проходит пре-проверки и падает на уровне БД, тоже транслируется: нарушения
уникального индекса → `409` (`{"code": "catalog_conflict", "field": ...}` — например,
понижение на конфликтующий `code`, повышение на конфликтующий `seed_key`),
нарушения внешнего ключа → `400`. Ни одна запись в каталог не отвечает
на некорректное значение клиента ошибкой 500.

**Владение определяется полем `scope`.** Строки каталога содержат `scope` (`system` / `tenant` /
`user`), а также `tenant_id` и `created_by`; прежнее булево поле `is_custom`
удалено из всех ответов каталога, схем записи и фильтров (`scope != 'system'`
— предикат кастомных записей). Индексация поиска описательная: каждый каталог
объявляет свою поверхность полнотекстового поиска, и миграция `0024_catalog_cleanup` строит
триграммные/FTS-индексы на основе этого, поэтому искомая колонка и её индекс не могут рассинхронизироваться.

**Отображение ссылок проецируется с учётом видимости.** Сериализаторы разрешают
`class_concept_slug` / `class_concept_name` / `parent_slug` только тогда, когда
ссылаемая концепция видна вызывающей стороне (системная строка или собственный
тенант вызывающей стороны, не удалённая мягким удалением); устаревшая строка, чья сохранённая ссылка указывает на скрытую
концепцию, возвращает `null` для slug/имени, тогда как `class_concept_id` / `parent_id`
сохраняют свои значения. Сохранённый FK никогда не переписывается. Доменные точки
чтения (`GET /medications/catalog[/{id}]`, `GET /allergies/catalog*`,
`GET /vaccines/catalog*`, `GET /anatomy[/{id}]`) сериализуются через тот же
общий сериализатор строк, поэтому проекция покрывает их идентично.

**Приоритет ссылок единый (id побеждает, явный null очищает).** При любом
обновлении каталога переданный `class_concept_id` имеет приоритет над `class_concept_slug`, переданным
вместе с ним, — явный `null` id очищает ссылку, а slug игнорируется
(различие между «не передано» и «явный null» определяется через `model_fields_set` для каждого типа:
биомаркер, медикамент, аллергия, вакцина, анатомия). При создании ненулевой id
имеет приоритет, иначе разрешается slug. Любая неизвестная или
невидимая ссылка остаётся ошибкой `400`.

**Один контракт записи на каталог:** `POST`/`PUT`/`DELETE`
`/catalogs/{type}` и доменные маршруты каталога маршрутизируются в те же сервисные функции по типам
(`app/services/catalog/catalog_write_service.py`). Каждый тип
имеет одну пару схем Pydantic для создания/обновления (`extra="forbid"`) — неизвестные или
системные поля (`scope`, `tenant_id`, `created_by`, `seed_key`, `id`,
timestamps) отклоняются с 422, никогда не удаляются молча. `seed_key` —
только для ответа. Slugs **принадлежат серверу там, где это указано типом**: slug вакцины
всегда выводится из имени (slug, переданный клиентом → 422), а slug
биомаркера может быть опущен — сервис выводит его из имени
(детерминированный, уникальный в рамках тенанта через суффикс `-2`/`-3`…), тогда как
явный slug сохраняется (дубликат → 409). Записи возвращают полную
сериализованную строку (те же ключи, что
возвращают чтения, включая `class_concept_slug`, `preferred_unit_symbol`,
`allowed_states`, codes). Схемы обновления различают «не передано» и «явный
null» (Pydantic `model_fields_set`): у биомаркера `preferred_unit_id: null` /
`class_concept_id: null` очищают ссылку — и тот же приоритет (id побеждает,
явный null очищает) теперь применяется к классовой ссылке каждого
типа (null id имеет приоритет над переданным вместе с ним slug). Удаления отвечают
`{"status": "success", "message": "<type> item deleted"}` на обеих точках
(концепции удаляются/отзываются с 204).

### `catalogs` — единый мета-слой

| Method | Path | Body / Query | Response | Notes |
|---|---|---|---|---|
| `GET` | `/catalogs` | — | `{types: [...]}` | Зарегистрированные типы каталога + метаданные UI + `edge_endpoint_type` + `search_columns` + `write` (поля `create_fields` / `update_fields` / `supports_promote` типа, зеркально скопированные из его схем записи — единый источник истины для списков разрешённых полей клиентских запросов). |
| `GET` | `/catalogs/relation-types` | — | `{items: [...]}` | Справочные метаданные для каждого `ConceptRelationType` (label/group/description/icon). |
| `GET` | `/catalogs/search` | `q` * (min 2), `types?`, `kind?`, `limit?` | `{results: [...]}` | Единый гибридный поиск по каталогам (trigram + FTS через `websearch_to_tsquery` + fallback `ILIKE`, объединение через **Reciprocal Rank Fusion** k=60). `types` — разделённый запятыми подмножество; `kind` сужает каталог концептов по `ConceptKind`. |
| `GET` | `/catalogs/graph` | `types?`, `kind?`, `include_isolated?`, `limit?` | `{nodes, edges, truncated}` | Полный онтологический граф между каталогами (без корня). |
| `GET` | `/catalogs/{type}` | `search?`, `scope?`, `kind?`, `class?` (alias `class_`), `include?=relations`, `limit?`, `offset?` | `{items:[...], total}` | Список элементов одного типа. `?include=relations` добавляет к каждому элементу `relation_count` + `relation_breakdown`. |
| `GET` | `/catalogs/{type}/{item_id}` | — | item dict |  |
| `POST` | `/catalogs/{type}` | typed create schema | item dict (`201`) | Валидация по схеме типа (`extra="forbid"` → 422); маршрутизация в тот же сервис, что и доменная маршрута. |
| `PUT` | `/catalogs/{type}/{item_id}` | typed update schema | item dict | Тот же контракт. |
| `DELETE` | `/catalogs/{type}/{item_id}` | — | `{status, message}` | Концепты отзываются или мягко удаляются через `ConceptService` (жёсткое удаление не выполняется). |
| `POST` | `/catalogs/{type}/{item_id}/promote` | `{scope: "system"\|"tenant"\|"user"}` | item dict | Переход между уровнями видимости. user↔tenant требует `ADMIN`/`MANAGER`; любой переход с участием `system` требует `SYSTEM_ADMIN`. Конфликт slug на целевом уровне → `409`. **`concept` → `405`** (семантика перехода уровней неприменима). |
| `GET` | `/catalogs/{type}/{item_id}/history` | `limit?` | `{items: [...]}` | Журнал аудита (новые записи первыми). Элемент должен быть видим для вызывающего. |
| `GET` | `/catalogs/{type}/{item_id}/relations` | `depth=1..3`, `relation?` (CSV), `include_proposed?` | `{start, nodes, edges}` | Полиморфный обход графа между каталогами. |

`{type}` ∈ `biomarker | medication | allergy | anatomy | vaccine | concept`.

> **Записи концептов маршрутизируются в `ConceptService`** — универсальный слой больше не
> возвращает 405 на `POST`/`PUT`/`DELETE /catalogs/concept`. Одинаковые правила kind-sync,
> retire-on-edges, RBAC для курируемой таксономии (USER — только чтение; глобальные —
> только SYSTEM_ADMIN) и аудита действуют независимо от того, через какой вход вы обращаетесь;
> дубликаты slug → `409`. Только `promote` остаётся `405` для концептов.

### `biomarkers` — определения + единицы + стратифицированные референсные диапазоны

| Метод | Путь | Авторизация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/biomarkers/` | any | — | `List[BiomarkerResponse]` | Глобальные + тенант, область тенанта через `_tenant_scope`. |
| `GET` | `/biomarkers/{biomarker_id}` | any | — | `BiomarkerResponse` |  |
| `GET` | `/biomarkers/slug/{slug}` | any | — | biomarker dict |  |
| `POST` | `/biomarkers/` | scope-derived | `BiomarkerCreate` | `BiomarkerResponse` | `slug` принадлежит серверу: опустите его, и сервис выведет его из имени (детерминированно, уникально в области тенанта через суффикс `-2`/`-3`…); явный slug учитывается (должен соответствовать `^[A-Za-z0-9_-]{1,80}$`, аудит A1), а дубликат → `409`. |
| `PATCH` | `/biomarkers/{biomarker_id}` | scope+ownership | `BiomarkerUpdate` | `BiomarkerResponse` | Если `is_telemetry` изменяется, запускается задача Celery `migrate_biomarker_data`. |
| `DELETE` | `/biomarkers/{biomarker_id}` | scope+ownership | — | `{status, message}` | Для глобальных записей требуется `SYSTEM_ADMIN`. |
| `POST` | `/biomarkers/bulk-delete` | `get_current_user` | `List[UUID]` | `{status, message}` | `SYSTEM_ADMIN`/`ADMIN`/`MANAGER` могут удалять любые записи тенанта; `USER` — только свои записи в области пользователя. Системные записи никогда не удаляются. |
| `POST` | `/biomarkers/{biomarker_id}/retry-migration` | `get_current_user` | — | `BiomarkerResponse` | Повторить зависшую/неудачную миграцию telemetry↔FHIR (только если `meta migration_status` равен `failed`/`in_progress`). |
| `POST` | `/biomarkers/{biomarker_id}/remap` | `get_current_user` | `BiomarkerRemapRequest` `{source_name, patient_id?}` | `{status, biomarker_id, observations_remapped}` | Перевязывает неопознанные наблюдения (те, у которых `biomarker_id = NULL`), у которых сохранённое `code.text` совпадает с `source_name`. |
| `GET` | `/biomarkers/units` | any | — | `List[UnitResponse]` |  |
| `POST` | `/biomarkers/units` | `get_current_user` | `UnitCreate` | `UnitResponse` | Отклоняет дубликат символа с кодом 400. |
| `GET` | `/biomarkers/{biomarker_id}/reference-ranges` | any | — | `List[BiomarkerReferenceRangeResponse]` | Стратифицированные диапазоны (родитель должен быть видим). |
| `POST` | `/biomarkers/{biomarker_id}/reference-ranges` | scope+ownership (inherited from parent) | `BiomarkerReferenceRangeCreate` | `BiomarkerReferenceRangeResponse` (`201`) |
| `PUT` | `/biomarkers/{biomarker_id}/reference-ranges/{range_id}` | scope+ownership | `BiomarkerReferenceRangeUpdate` | `BiomarkerReferenceRangeResponse` |
| `DELETE` | `/biomarkers/{biomarker_id}/reference-ranges/{range_id}` | scope+ownership | — | `{status, message}` |

### `concepts` + `concept-edges` — единая таксономия / граф знаний

> См. [TAXONOMY.md](../../../docs/dev/taxonomy.md) для полной модели таксономии.
> `ConceptService` — единственный автор записи концепций (журнал аудита + восстановление + RBAC +
> инвариант области). Записи концепций направляются к нему через оба интерфейса — доменные
> маршруты `/concepts` и общие маршруты `/catalogs/concept` (маршрут восстановления
> `/concepts/{id}/restore` существует только на доменной поверхности, единственный
> каталог, поддерживающий восстановление).

| Метод | Путь | Аутентификация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/concepts` | any | `kind?`, `parent_id?`, `include_retired?`, `limit?`, `offset?` | `List[ConceptResponse]` |  |
| `GET` | `/concepts/search` | any | `q` * (min 1), `kind?`, `limit?` | `List[ConceptResponse]` | Поиск по ранжированным триграммам и алиасам. |
| `POST` | `/concepts` | `get_current_user` (`SYSTEM_ADMIN` для глобальных) | `ConceptCreate` (`kinds:[...]` или устаревшее `kind:"..."`) | `ConceptResponse` (`201`) |  |
| `GET` | `/concepts/{concept_id}` | any | — | `ConceptResponse` |  |
| `PUT` | `/concepts/{concept_id}` | `get_current_user` | `ConceptUpdate` | `ConceptResponse` |  |
| `DELETE` | `/concepts/{concept_id}` | `get_current_user` | — | `204` | Мягкое удаление (или отзыв, если на концепт ссылаются рёбра). Обратимо через `/restore`. |
| `POST` | `/concepts/{concept_id}/restore` | `get_current_user` | — | `ConceptResponse` | Отменяет отзыв/мягкое удаление. |
| `GET` | `/concepts/{concept_id}/neighbors` | any | `relation?`, `include_proposed?` | `List[NeighborResponse]` | Соседи в один ход. |
| `GET` | `/concept-edges` | any | `src_type?`, `src_id?`, `dst_type?`, `dst_id?`, `relation?`, `include_proposed?`, `limit?` | `List[ConceptEdgeResponse]` |  |
| `GET` | `/concept-edges/schema` | any | `src_type?`, `dst_type?` | срез матрицы (см. ниже) | Открытие схемы связей на уровне метаданных — без обращения к БД. Обеспечивает инструмент LLM `get_link_schema` + выпадающий фильтр `<LinksSection>` во фронтенде. Формы: при обоих аргументах → `{relations: [...]}`; только `src_type` → `{<dst_type>: [...]}`; без аргументов → `[{src_type, dst_type, relations}]`. |
| `POST` | `/concept-edges` | `get_current_user` (`SYSTEM_ADMIN` для глобальных) | `ConceptEdgeCreate` | `ConceptEdgeResponse` (`201`) | Проверяет существование конечных точек концепта. |
| `DELETE` | `/concept-edges/{edge_id}` | `get_current_user` | — | `204` |  |

### `anatomy` — граф анатомии + иллюстрации

Роутер смонтирован с дополнительным префиксом `/api/v1/anatomy`. Большинство операций чтения доступны с ролью `any`; запись/удаление иллюстраций и пакетный импорт — `SYSTEM_ADMIN`.

| Method | Path | Auth | Body / Query | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/anatomy` | any | `class_concept_id?`, `class?` (alias `class_`), `search?`, `limit?`, `offset?` | `AnatomyListResponse` |  |
| `POST` | `/anatomy` | `get_current_user` (`SYSTEM_ADMIN` for global) | `AnatomyStructureCreate` | `AnatomyStructureResponse` | Отклоняет дублирующийся slug. |
| `GET` | `/anatomy/{identifier}` | any | — | `AnatomyGraphNode` | По UUID или slug. |
| `PATCH` | `/anatomy/{identifier}` | `get_current_user` (`SYSTEM_ADMIN` for global) | `AnatomyStructureUpdate` | `AnatomyStructureResponse` |  |
| `DELETE` | `/anatomy/{identifier}` | `get_current_user` (`SYSTEM_ADMIN` for global) | — | `{detail}` |  |
| `POST` | `/anatomy/relations` | `get_current_user` | `AnatomyRelationCreate` | `AnatomyRelationResponse` | Рёбра между двумя структурами. |
| `GET` | `/anatomy/{identifier}/related` | any | `relation_type?`, `direction=both\|outgoing\|incoming` | `AnatomyRelatedResponse` | Непосредственные соседи. |
| `GET` | `/anatomy/{identifier}/graph` | any | `depth=1..3`, `relation_type?`, `direction?` | `AnatomyGraphResponse` | BFS до `depth` шагов. |
| `GET` | `/anatomy/figures` | any | `active_only?` | `List[AnatomyFigureResponse]` | Фигуры тела (только метаданные). |
| `GET` | `/anatomy/figures/{slug}` | any | — | `AnatomyFigureResponse` |  |
| `GET` | `/anatomy/figures/{slug}/image` | any | — | `FileResponse` (WebP/PNG) | Обрезанное изображение. |
| `GET` | `/anatomy/figures/{slug}/source-image` | any | — | `FileResponse` | Оригинальное изображение без обрезки (для повторной обрезки). |
| `POST` | `/anatomy/figures` | `SYSTEM_ADMIN` | multipart: label, figure_key, view_key, image, slug?, source?, sort_order?, is_active? | `AnatomyFigureResponse` |  |
| `PATCH` | `/anatomy/figures/{slug}` | `SYSTEM_ADMIN` | multipart (same + `clear_source?`) | `AnatomyFigureResponse` |  |
| `DELETE` | `/anatomy/figures/{slug}` | `SYSTEM_ADMIN` | — | `{detail}` |  |
| `POST` | `/anatomy/import` | `SYSTEM_ADMIN` | `AnatomyImportPayload` | stats dict | Массовый импорт узлов + рёбер. |

### `search` + `instances` — глобальный и поиск по пациенту

| Method | Path | Auth | Query | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/search` | any | `q` * (min 2) | `{results: [{id, type, title, subtitle}]}` | Глобальный поиск по сущностям: пациенты, осмотры, документы, клинические события + диспетчер каталога. |
| `GET` | `/instances/search` | `check_patient_access` (with `patient_id`) or `ADMIN`/`SYSTEM_ADMIN` (tenant-wide) | `q` * (min 2), `types?`, `patient_id?`, `limit?` | `InstanceSearchResponse` `{results: [{type, id, label, subtitle?, date?}]}` | Поиск по свободному тексту в записях, привязанных к пациенту (осмотры, препараты, наблюдения, документы, события, аллергии, вакцины). `USER` без `patient_id` → 403 (защита в глубину от перечисления). |

---

## Аналитика

### `analytics`

| Метод | Путь | Аутентификация | Запрос | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/analytics/dashboard` | any | `patient_id?`, `period="last-30-days"` | данные дашборда | Пользователь `USER` без `patient_id` → `{items:[], total:0}`. |
| `GET` | `/analytics/summary` | any | `patient_id?`, `period="last-year"` | словарь сводки |  |
| `GET` | `/analytics/trends` | any | `biomarker_codes?`, `period="last-6-months"`, `aggregation?`, `patient_id?` | тренды | `biomarker_codes` расширяется по каталогу определений (названия, алиасы, коды), поэтому включаются как сопоставленные, так и несопоставленные наблюдения. `aggregation` — бакет телеметрии (напр. `15 minutes`, `1 day`, `1 week`). |
| `GET` | `/analytics/anomalies` | any | `biomarker_codes?`, `patient_id?` | `{anomalies}` | Аномалии телеметрии от единственного движка на базе CAgg (скользящий почасовой базовый уровень). События сохраняются в `telemetry_anomalies` и дедуплицируются по `(tenant, patient, device, slug, window_start, kind)`; `kind` — `spike`/`drop`, а разрешённые события содержат `resolved_at`. |
| `GET` | `/analytics/reference-ranges` | any | — | `{slug → {min, max, unit}}` | Читает диапазон ссылок по умолчанию для каждого видимого биомаркера из каталога (не из захардкоженной таблицы). Стратифицированные диапазоны находятся по адресу `/biomarkers/{id}/reference-ranges`. |
| `GET` | `/analytics/available-categories` | any | `patient_id?` | `{categories}` | Категории, для которых есть данные завершённых документов для вызывающего/пациента. |
| `GET` | `/analytics/category/{category_name}` | any | `patient_id?` | данные категории | Сводка по категории. |

### `telemetry` — приём данных высокой частоты с носимых устройств/устройств

Синхронизация мобильных устройств (Health Connect / HealthKit) и интеграционная
телеметрия на уровне экземпляра поступают сюда. Область видимости — тенант через
`current_user.tenant_id`. Этот роутер предназначен **только для приёма**:
чтение доступно через `analytics` (web) и зафиксированный схемой под-API моста.
Разделение телеметрии в TimescaleDB, реестр устройств, канонические единицы +
происхождение и движок аномалий CAgg описаны в
[TELEMETRY_AND_AGGREGATION.md](../../../docs/dev/telemetry-and-aggregation.md).

| Метод | Путь | Аутентификация | Тело / Запрос | Ответ | Примечания |
|---|---|---|---|---|---|
| `POST` | `/telemetry/data` | any | `TelemetrySyncPayload` `{device_id, source?, device_label?, points: [...]}` | `{uploaded, device_id, message}` | Каждый slug должен резолвиться в видимый биомаркер `is_telemetry` (иначе типизированная 400); ссылка на устройство резолвится в строку `telemetry_devices`; `value`/`unit` хранят канонические единицы рядом с `raw_value`/`raw_unit`. |

---

## AI

### `ai-config` — CRUD провайдеров/моделей/назначения задач

> См. [AI_SYSTEM.md](../../../docs/user/ai-system.md) для фабрики, резолвинга моделей и
> конфигурационной модели из 3 таблиц. Проверки области видимости
> (`verify_provider_access` /
> `verify_model_access` / `check_scope_access`) выполняются на каждой точке входа.

| Метод | Путь | Авторизация | Тело / Query | Ответ |
|---|---|---|---|---|
| `POST` | `/ai-config/providers` | `check_scope_access` | `AIProviderCreate` | `AIProviderResponse` (`201`) |
| `GET` | `/ai-config/provider-presets` | any | — | `ProviderPresetsResponse` (поверхность плитки настройки: включённые пресеты + отключённые с указанием причины; только метаданные) |
| `POST` | `/ai-config/providers/{preset_key}/setup` | any (USER scope) | `ProviderSetupRequest` (`api_key`, `name?`, `options{curated_ids, bind_chat, bind_vision, bind_stt}`) | `ProviderSetupResponse` — валидация через предварительный запрос; 404 — неизвестный пресет; 422 `{code, suspected_vendor, message}` при классифицированной ошибке (ничего не сохраняется); 400 — нарушение SSRF-защиты |
| `PUT` | `/ai-config/providers/{provider_id}/set-default` | `verify_provider_access` + USER-scope owner | `ProviderSetDefaultRequest` (`model_name`, `task?="default"`) | `ProviderSetDefaultResponse` — с проверкой возможностей; 409 — модель другого провайдера; 422 — несовместимость возможностей / неизвестная задача |
| `GET` | `/ai-config/providers` | any | `tenant_id?`, `user_id?`, `scope?`, `is_active?=true`, `include_models?=false` | `List[AIProviderResponse]` |
| `GET` | `/ai-config/providers/{provider_id}` | `verify_provider_access` | — | `AIProviderResponse` |
| `GET` | `/ai-config/providers/{provider_id}/with-models` | `verify_provider_access` | — | `AIProviderWithModelsResponse` |
| `PUT` | `/ai-config/providers/{provider_id}` | `check_scope_access` | `AIProviderUpdate` | `AIProviderResponse` |
| `DELETE` | `/ai-config/providers/{provider_id}` | `check_scope_access` | — | `204` |
| `GET` | `/ai-config/providers/{provider_id}/fetch-external-models` | `verify_provider_access` | — | список дескрипторов моделей upstream-провайдера (SSRF-защита; 502 при сбое upstream) |
| `POST` | `/ai-config/providers/{provider_id}/models` | `verify_provider_access` | `AIModelCreate` | `AIModelResponse` (`201`) |
| `GET` | `/ai-config/providers/{provider_id}/models` | `verify_provider_access` | `is_active?=true` | `List[AIModelResponse]` |
| `GET` | `/ai-config/models/{model_id}` | `verify_model_access` | — | `AIModelResponse` |
| `PUT` | `/ai-config/models/{model_id}` | `verify_model_access` | `AIModelUpdate` | `AIModelResponse` |
| `DELETE` | `/ai-config/models/{model_id}` | `verify_model_access` | — | `204` |
| `POST` | `/ai-config/task-assignments` | `check_scope_access` | `AITaskAssignmentCreate` | `AITaskAssignmentResponse` (`201`) |
| `GET` | `/ai-config/task-assignments` | any | `tenant_id?`, `user_id?`, `scope?`, `task_type?`, `include_revoked?=false` | `List[AITaskAssignmentResponse]` |
| `GET` | `/ai-config/task-assignments/{assignment_id}` | `check_scope_access` | — | `AITaskAssignmentResponse` |
| `PUT` | `/ai-config/task-assignments/{assignment_id}` | `check_scope_access` | `AITaskAssignmentUpdate` | `AITaskAssignmentResponse` |
| `DELETE` | `/ai-config/task-assignments/{assignment_id}` | `check_scope_access` | — | `204` — отзывает назначение (`revoked_at`), строка никогда не удаляется |
| `GET` | `/ai-config/task-assignments/active/{task_type}` | any | `tenant_id?`, `user_id?` | `AITaskAssignmentResponse` |
| `GET` | `/ai-config/summary` | any | `tenant_id?`, `user_id?`, `scope?` | `AIConfigSummary` |
| `PUT` | `/ai-config/settings` | `check_scope_access` | `AIConfigUpdate` (query: `tenant_id?`, `user_id?`, `scope?=tenant`) | `204` |
| `GET` | `/ai-config/default-for-task/{task_type}` | any | `tenant_id?`, `user_id?` | `{provider, model?}` |

| `GET` | `/ai-config/usage` | ADMIN / SYSTEM_ADMIN | `window_days?=30`, `tenant_id?` | `AIUsageResponse` | Агрегация по `ai_call_logs` на задачу: число вызовов, ошибки, токены, оплаченные/неоплаченные вызовы, `cost_micros` (null, если ничего не тарифицировано), средняя задержка. |
| `GET` | `/ai/prices` | ADMIN / SYSTEM_ADMIN | `tenant_id?` | `PricesOut` | Строки переопределения тенанта + действующие встроенные/локальные/неизвестные тарифы. |
| `PUT` | `/ai/prices` | ADMIN / SYSTEM_ADMIN | `PriceOverrideIn` | `PriceOverrideOut` | Upsert одного переопределения тенанта; `provider_key` или `provider_ref` привязывает пресет/конкретного провайдера. |
| `DELETE` | `/ai/prices/{override_id}` | ADMIN / SYSTEM_ADMIN | — | `204` | Удаление одного переопределения тенанта. |
| `GET` | `/ai/usage/costs` | ADMIN / SYSTEM_ADMIN | `window_days?=30`, `tenant_id?` | `CostsOut` | Стоимость вызовов по провайдеру/модели с количеством оплаченных/неоплаченных; стоимость остаётся null, если не тарифицировано. |

### `ai-assistance` — чат-бот, Magic Fill, HITL, транскрипция

> Чат-бот работает в агентном режиме с жёстким барьером «человек в контуре»: ИИ предлагает действия через карточки задач, пользователь рассматривает их в модальном окне и явно подтверждает/отменяет/отклоняет. ИИ никогда не записывает клинические данные напрямую. См. [AI_SYSTEM.md](../../../docs/user/ai-system.md).

| Метод | Путь | Авторизация | Тело | Ответ | Примечания |
|---|---|---|---|---|---|
| `POST` | `/ai-assistance/assist` | any | `AIAssistanceRequest` | `AIAssistanceResponse` | Нестриминговая помощь (заполнение форм, иконки, SVG, чат). |
| `POST` | `/ai-assistance/stream` | any | `AIAssistanceRequest` | SSE `text/event-stream` | Стриминговый чат. Отклоняет `task_type != "chat"` с кодом 400. Стабильные коды ошибок SSE: `connection`, `auth`, `rate_limit`, `timeout`, `generic`, `guard`. Одиночный полёт на сессию: второй одновременный ход в той же сессии отклоняется с кодом 409 до начала стрима. |
| `GET` | `/ai-assistance/sessions` | any | query: `patient_id?` | `List[ChatSessionSchema]` | Ограничено тенантом. |
| `GET` | `/ai-assistance/sessions/{session_id}/messages` | any (владение проверяется на уровне сервиса) | — | `List[ChatMessageSchema]` | Обход активного пути, с декорацией вариантов (`parent_id` / `variant_index` / `variant_count` / `sibling_ids`). |
| `POST` | `/ai-assistance/messages/{message_id}/edit` | any | `{content: str, context?}` | SSE `text/event-stream` | Редактирование и повторная отправка как ветка: новый пользовательский sibling под тем же родителем, переключение указателя, новый ход; старое поддерево сохраняется как вариант. 400 для не-пользовательских целей, 404 для чужих. |
| `POST` | `/ai-assistance/messages/{message_id}/regenerate` | any | `{context?}` (необязательное тело) | SSE `text/event-stream` | Новый assistant-sibling под целевым сообщением пользователя — предыдущие ответы остаются переключаемыми вариантами. 400 для не-пользовательских целей. |
| `POST` | `/ai-assistance/messages/{message_id}/select` | any | — | `List[ChatMessageSchema]` | Переключение ровно одного указателя ветки; возвращает повторно обходимый декорированный путь. |
| `GET` | `/ai-assistance/sessions/{session_id}/tree` | any | — | `ChatTreeSchema` | Только чтение: проекция дерева веток `{active_root_id, nodes[]}`. |
| `DELETE` | `/ai-assistance/sessions/{session_id}` | any (владение проверяется на уровне сервиса) | — | `{success: true}` |  |
| `GET` | `/ai-assistance/tools` | any | query: `patient_id` *, `examination_id?` | `List[AIAssistanceToolSchema]` | Встроенные инструменты + агрегированные инструменты интеграций (ошибки логируются, не выбрасываются). |
| `POST` | `/ai-assistance/sessions/{session_id}/tasks/{proposal_id}/resolve` | any | `HitlResolutionRequest` (CONFIRMED/DISMISSED) | `{success, task}` | Разрешение HITL в строку `proposals`. Идемпотентно: повторение зафиксированного результата возвращает сохранённую карточку (200); противоречащее решение по терминальному предложению — 409. НЕ выполняет базовую запись (фронтенд коммитит через канонический REST). |
| `POST` | `/ai-assistance/sessions/{session_id}/resume` | any | `HitlResumeRequest` | SSE `text/event-stream` | Продолжение агента после разрешения одной или нескольких карточек задач HITL. Ограничения: владение сессией, целевое сообщение должно существовать + иметь задачи, все задачи должны быть терминальными. |
| `POST` | `/ai-assistance/transcribe` | any | multipart: `file` | `{text, success}` | Распознавание речи. Белый список MIME (webm/ogg/mp4/mpeg/x-m4a/wav/x-wav/flac) + ограничение размера (`AI_STT_MAX_AUDIO_BYTES`, по умолчанию 20 MiB). Аудио **эфемерное** — никогда не сохраняется. Разрешает назначение задачи `transcription` (модель с поддержкой `audio_input`). Коды ошибок 415 / 400 / 413 / 502. |

---

## Интеграции

Поверхность интеграций доступна по адресу `/api/v1/integrations/*` (см.
[INTEGRATIONS_FRAMEWORK.md](../../../docs/dev/integrations-framework.md) и [интеграционный SDK](../../../docs/dev/sdk/overview.md) для создания
собственных провайдеров). Два **безтокенных** входящих маршрута доступны для внешних
систем, не использующих JWT платформы.

### Обнаружение + поток конфигурации

| Метод | Путь | Аутентификация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/integrations/available` | любая | — | `List[{domain, manifest}]` | Манифесты всех интеграций, включённых `SYSTEM_ADMIN` (`SystemIntegration.is_enabled == True`). |
| `GET` | `/integrations/active?patient_id=*` | любая | `patient_id` * | `List[{id, domain, instance_name, status, last_synced_at}]` | Строки `UserIntegration` пользователя для контекста пациента. |
| `GET` | `/integrations/{domain}/documentation?file=?` | любая | — | markdown dict | Читает markdown-документацию (docs-tree.json → README.md → DOCS.md). Защита от path traversal. |
| `GET` | `/integrations/{domain}/config-flow` | любая | — | schema dict | Схема UI конфигурации. 400, если не включена администратором, 404, если поток конфигурации отсутствует. |
| `POST` | `/integrations/{domain}/config-flow?patient_id=*&integration_id=?` | любая | config payload | result dict | Валидирует и сохраняет конфигурацию пользователя (шифрует секретные поля, ограничивает количество инстансов на пользователя). Обновляет существующую, если указан `integration_id`; иначе создаёт новую (PENDING при OAuth/SMART, ACTIVE в остальных случаях). |

### OAuth (Authorization Code + PKCE)

| Метод | Путь | Аутентификация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `POST` | `/integrations/{domain}/oauth/start?integration_id=*&patient_id=*` | любая | — | `{authorize_url, state}` | Обнаружение + DCR + URL авторизации. Сохраняет PKCE-верификатор + эндпоинты + идентификаторы под непрозрачным state в Redis. |
| `GET` | `/integrations/{domain}/oauth/callback?state=&code=` | одноразовый Redis `state` | — | `302 redirect` | Обменивает код на токены, переводит интеграцию в ACTIVE, перенаправляет на landing-страницу `/connected` SPA. |

### Управление инстансами

| Метод | Путь | Аутентификация | Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/integrations/instance/{integration_id}/details` | любая | `patient_id` * | detail dict | Статус, замаскированный `user_config`, история синхронизации (последние 20), экспортируемые биомаркеры, последние данные (30 obs), синхронизированные осмотры, пользовательские действия. |
| `GET` | `/integrations/instance/{integration_id}/debug-logs` | любая | `patient_id` *, `limit?=200` | list of log dicts | Строки `IntegrationDebugLog`. |
| `POST` | `/integrations/instance/{integration_id}/toggle-debug` | любая | `patient_id` * | `{message, is_debug_enabled}` |  |
| `DELETE` | `/integrations/instance/{integration_id}` | любая | `patient_id` * | `{message}` | Попытка отзыва OAuth-токенов (RFC 7009). |
| `POST` | `/integrations/instance/{integration_id}/action/{action_id}` | любая | `patient_id` * | provider ActionResult | 400, если провайдер не реализует `execute_custom_action`. |
| `POST` | `/integrations/instance/{integration_id}/rotate-secret` | любая | — | `{secret}` | Перегенерирует HMAC `api_secret` (показывается один раз; хранится в Fernet-шифровании); 500 при других сбоях. Выполняет все opt-in хуки, поддерживаемые провайдером (события / осмотры / предложения каталога / HITL-предложения / документы). |

### HITL-предложения (ревью + разрешение)

Метод Approve валидирует payload по контрактной схеме kind, затем делегирует обработку серверному резолверу kind — `catalog_proposal_service.apply_proposal` для каталожных kind или каноническому клиническому сервису для четырёх kind записей пациента (`create_event`, `create_examination`, `add_medication`, `add_biomarker_to_examination`). См. [HITL proposals](../../../docs/dev/sdk/authoring-and-configuration.md#hitl-proposals-human-review).

| Method | Path | Auth | Body / Query | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/integrations/instance/{integration_id}/proposals` | owner | `status?=proposed\|approved\|applied\|rejected\|failed\|expired\|superseded`, `limit?=100`, `offset?=0` | `List[IntegrationProposalResponse]` | Сначала новые; детерминированный тайбрейкер по `(created_at, id)`. |
| `GET` | `/integrations/instance/{integration_id}/proposals/{proposal_id}` | owner | — | `IntegrationProposalResponse` | 404, если предложение не существует или принадлежит другой интеграции. Ответ содержит `kind`, `card_variant`, `payload` (+ `payload_schema_version`), `final_payload`, `resolution_trace`. |
| `POST` | `/integrations/instance/{integration_id}/proposals/{proposal_id}/resolve` | ADMIN+ для `action=approve`; USER может `reject`/`cancel` | `{action: "approve"\|"reject"\|"cancel", payload?: Dict, note?: str}` | `IntegrationProposalResponse` (+ `applied_entity_id`, `error`) | Идемпотентность: повторение зафиксированного результата возвращает 200 с сохранённым значением; противоречивое решение для терминальной записи (или заменённого предложения) возвращает 409. Payload, не проходящий схему kind (или перенаправляющий на другого пациента), отклоняется с 400 до записи. При `approve` значение `applied_entity_id` — UUID записанной строки; ошибка применения фиксирует `failed`. |

### Notifications (actionable push)

Настройки уведомлений для каждого экземпляра интеграции управляются через унифицированные эндпоинты [`/notifications/preferences`](#notifications) — а не через эндпоинты, привязанные к интеграции. Kind каждого экземпляра интеграции адресуются как `integration:{integration_id}:{type_id}`.

| Method | Path | Auth | Body | Response | Notes |
|---|---|---|---|---|---|
| `POST` | `/integrations/{domain}/notification-action/{integration_id}/{action_id}` | any (tenant-scoped; caller must own the integration) | JSON passthrough | provider ActionResult | Передаёт нажатую кнопку действия (`type="post"`) из уведомления, созданного интеграцией, в `provider.handle_notification_action`. 400, если расширение не декларирует возможность `notify`. |

### Inbound machine routes (HMAC — secrets are mandatory)

Каждый экземпляр интеграции с поддержкой вебхуков/API **автоматически получает уникальный HMAC-секрет при создании** (шифрование Fernet с привязкой к строке, показывается **один раз** в ответе потока настройки — сохраните его немедленно). UUID интеграции — это идентификатор, а не учётные данные: экземпляры без секрета отклоняются с 401 (fail-closed). Размер тела ограничен 40 МиБ.

| Метод | Путь | Авторизация | Тело | Ответ | Примечания |
|---|---|---|---|---|---|
| `POST` | `/integrations/{domain}/webhook/{integration_id}` | **Обязательная** HMAC через `webhook_secret` | Исходное тело запроса (≤40 МиБ) | `{message, metrics_synced}` | Заголовки подписи: `X-Webhook-Signature`, `X-Webhook-Signature-256`, `X-Hub-Signature-256` (GitHub; `sha256=<hex>` допустим). **Защита от повторного воспроизведения:** при наличии `X-Webhook-Timestamp` применяется каноническая схема с временной меткой (допуск ±5 мин); MAC только тела дедуплицируются через 10-минутный guard в Redis. Вызывает `provider.handle_webhook`, мапит наблюдения, разделяет телеметрию и FHIR, записывает `IntegrationSyncLog`, отправляет уведомления после синхронизации. |
| `ANY` | `/integrations/{domain}/api/{integration_id}/{path:path}` | **Обязательная** HMAC через `api_secret` | Исходное тело запроса (≤40 МиБ) | определяется провайдером | Двусторонний API-прокси. Требует `X-Api-Signature` = HMAC-SHA256 от `METHOD\n<path>[?query]\n<timestamp>\n<raw_body>` **и** обязательный `X-Api-Timestamp` (допуск ±5 мин; без временной метки → 401). MAC покрывает **строку запроса**, поэтому параметры запроса нельзя подменить в перехваченном запросе. `GET /status` без подписи возвращает только `{status, server_time}` (зонд сопряжения + синхронизация часов); см. [типизированные ошибки](../../../docs/dev/sdk/reference.md#the-bridge-error-vocabulary-bridgeerror)
для контракта действий уведомлений.

---

## Операции

### `task-monitor`

Ограничено тенантом, кроме `SYSTEM_ADMIN` (аудит B1), и **ограничено пациентом**:
ограниченные роли (USER; MANAGER при
`manager_scope=assigned`) видят только строки, к пациенту которых у них есть доступ — собственные
записи или через активный грант. Документы без пациента остаются доступными только загрузчику для этих ролей. Повторные попытки между тенантами/недоступные возвращают 404.

| Метод | Путь | Авторизация | Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/task-monitor/documents/processing` | любая | `patient_id?`, `status?`, `limit?=50` | список словарей документов | Отладочный вид застрявших документов. Только неконфиденциальные метаданные. |
| `GET` | `/task-monitor/examinations/processing` | любая | `patient_id?`, `status?`, `limit?=50` | список словарей осмотров | Отладочный вид застрявших осмотров. |
| `POST` | `/task-monitor/documents/retry/{document_id}` | любая | — | `{message, document_id}` | Сброс в `uploaded` + повторная постановка OCR в очередь. 400, если уже `completed`. |
| `POST` | `/task-monitor/examinations/retry/{examination_id}` | любая | — | `{message, examination_id}` | Сброс статуса извлечения для повторного подбора. |
| `GET` | `/task-monitor/stats` | любая | — | `{documents, examinations, timestamp}` | Агрегированные счётчики по статусам + количество застрявших задач (>10 мин). |

### `ws` — потоки реального времени

Авторизация через сабпротокол `["bearer", <jwt>]` в `Sec-WebSocket-Protocol` (устаревший
фолбэк через query `?token=`). Серверный keepalive ping каждые 30 с. Хук
`useNotificationStream` на фронтенде автоматически переподключается с backoff 5 с и переключается на
опрос непрочитанных каждые 30 с, если сокет не может быть открыт.

| Метод | Путь | Канал подписки | Примечания |
|---|---|---|---|
| `WS` | `/ws/tasks` | `tenant:{tenant_id}:tasks` | Поток прогресса задач в реальном времени (статус документа/осмотра + прогресс). |
| `WS` | `/ws/notifications` | `user:{user_id}:notifications` | Поток уведомлений для пользователя. |

### `export`

См. [EXPORT_IMPORT.md](../../../docs/user/export-import.md) для полной спецификации формата/областей/восстановления.

| Метод | Путь | Аутентификация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `POST` | `/export` | `get_current_user` (SMART-style scope authz) | `BackupRequest` `{scope: patient\|group\|system, export_type: fhir_only\|full_backup\|catalog_only, patient_ids?}` | `ExportJobResponse` | Ставит в очередь задачу Celery `export_backup`. Область `patient` — любая роль (`USER` ограничен одним собственным пациентом); `group` — `MANAGER`+; `system` — `ADMIN`+. `SYSTEM_ADMIN` обходит ограничения. |
| `GET` | `/export/jobs` | any | `limit?=50` | `ExportJobListResponse` | USER видит только собственные задания с областью patient; MANAGER+ — задания тенанта. |
| `GET` | `/export/jobs/{job_id}` | any | — | `ExportJobResponse` | Ограничение по объекту: USER → только собственное задание с областью patient (иначе 404). |
| `GET` | `/export/jobs/{job_id}/download` | any | — | `application/octet-stream` | FHIR Bundle `.fhir.json`, полная резервная копия `.zip` или каталог `.catalog.json`. То же ограничение по объекту, что и для статуса задания. |

### `import`

| Метод | Путь | Аутентификация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `POST` | `/import/backup` | `get_current_user` | multipart: `file` *, `auto_map_biomarkers?`, `use_ai_normalization?` | `ImportJobResponse` | Ставит в очередь Celery. Принимает ZIP или «голый» FHIR Bundle / JSON каталога. |
| `POST` | `/import/fhir` | `get_current_user` | multipart: `file` (`.json`), `patient_id?`, `validate?`, `auto_map_biomarkers?`, `use_ai_normalization?` | dict | Синхронный импорт FHIR Bundle (небольшие бандлы). |
| `POST` | `/import/csv` | `get_current_user` | multipart: `file` (`.csv`), `patient_id?`, `delimiter?`, `has_header?` | dict | Синхронный импорт CSV (устаревший). |
| `POST` | `/import/ocr` | `get_current_user` | multipart: `file`, `patient_id?` | dict | Извлечение текста (OCR). Провайдер/модель/ключ определяются из назначения AI-задачи `ocr` (областное разрешение + ключ BYOK) — конфигурация модели не передаётся в запросе. |
| `GET` | `/import/jobs` | any | `limit?=50` | `ImportJobListResponse` | USER видит только собственные задания; MANAGER+ — задания тенанта, сначала новые. |
| `GET` | `/import/jobs/{job_id}` | any | — | `ImportJobResponse` | Ограничение по объекту: USER → только собственное задание (иначе 404). Статус + `restore_result` (количество созданных/обновлённых, `manifest_verified`, `fhir_validated`). |

### `doctors`

| Метод | Путь | Аутентификация | Тело / Query | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/doctors` | any | `tenant_id?` (`SYSTEM_ADMIN`), `user_id?` (`SYSTEM_ADMIN`) | `List[DoctorResponse]` |  |
| `GET` | `/doctors/{doctor_id}` | any | — | `DoctorResponse` | 404 вне тенанта. |
| `POST` | `/doctors` | any | `DoctorCreate` | `DoctorResponse` (`201`) | Привязано к тенанту вызывающего. |
| `PUT` | `/doctors/{doctor_id}` | any | `DoctorUpdate` | `DoctorResponse` |  |
| `DELETE` | `/doctors/{doctor_id}` | any | — | `204` |  |

### `organizations`

| Метод | Путь | Аутентификация | Тело | Ответ | Примечания |
|---|---|---|---|---|---|
| `GET` | `/organizations` | any | — | `List[Organization]` | В рамках тенанта. |
| `GET` | `/organizations/{organization_id}` | any | — | `OrganizationWithDetails` | Дополнено врачами + подразделениями (отделениями). |
| `POST` | `/organizations` | any | `OrganizationCreate` | `Organization` (`201`) |  |
| `PUT` | `/organizations/{organization_id}` | any | `OrganizationUpdate` | `Organization` |  |
| `DELETE` | `/organizations/{organization_id}` | any | — | `204` |  |

---

## FHIR R4 фасад

> **Только поверхность интероперабельности** — фронтенд использует доменные эндпоинты выше.
> Канонический FHIR R4 для внешних систем, экспорта/импорта и SMART-on-FHIR.
> См. [FHIR_R4_FACADE.md](../../../docs/dev/fhir-r4-facade.md) для руководства разработчика.

| Метод | Путь | Аутентификация | Примечания |
|---|---|---|---|
| `GET` | `/fhir/R4/metadata` | **нет** (спецификация FHIR) | `CapabilityStatement` формируется динамически из `RESOURCE_REGISTRY`. Кэшируется 5 мин. |
| `GET` | `/fhir/R4/{resource_type}` | любая | Взаимодействие типа search → FHIR searchset `Bundle` с ссылками пагинации. Учитывает `_id`, `_lastUpdated`, `_count`, `_sort`, `_format` + параметры для каждого ресурса (`patient`, `code`, `date`, …). OperationOutcome 404 для неизвестных типов. |
| `GET` | `/fhir/R4/{resource_type}/{resource_id}` | любая | Взаимодействие read (ETag). 410 Gone для ресурсов с мягким удалением. |
| `POST` | `/fhir/R4/{resource_type}` | любая | Создание — `201` + `Location` + `ETag` + `Last-Modified`. |
| `PUT` | `/fhir/R4/{resource_type}/{resource_id}` | любая | Обновление (полная замена). `If-Match` учитывается → 412 при несовпадении версий. |
| `DELETE` | `/fhir/R4/{resource_type}/{resource_id}` | любая | Мягкое удаление → последующие чтения возвращают 410 Gone. Возвращает `204`. |

**20 зарегистрированных типов ресурсов:** Patient, Observation, Condition (← ClinicalEvent),
EpisodeOfCare (← ClinicalEvent, вид health journey), Encounter (← ExaminationModel),
AllergyIntolerance, MedicationStatement, MedicationRequest (оба ← Medication
через дискриминатор `intent`), Medication (← MedicationCatalog, только чтение),
Substance (только чтение), Immunization (записи доз пациента; REST CRUD по `/vaccines/*`),
DiagnosticReport, DocumentReference (← DocumentModel), Device, Communication,
Organization, Practitioner, Provenance (неизменяемый), а также два **вычисляемых**
ресурса терминологии — CodeSystem и ValueSet — которые проецируют концепции
видов заболеваний из таблицы `concepts` без выделенной таблицы-основы.

**Provenance при записи:** каждая операция создания/обновления/удаления в фасаде
записывает `Provenance`
(best-effort через `provenance_service.record_provenance()`).

---

## Обработка ошибок

Ошибки обрабатываются одним глобальным обработчиком в `app/main.py`, который
возвращает `{message, detail, correlation_id}` и логирует на стороне сервера. Глобальный
обработчик мапит иерархию доменных исключений (`DomainError`, `NotFoundError`,
`AuthorizationError`, `ValidationError`, `ConflictError`, `ConcurrencyError`) на
соответствующие HTTP-статусы; вспомогательные функции проверки доступа в `app/services/auth/access.py` выбрасывают их.

Пример структуры (HTTP 500, `DEBUG=False`):

```json
{
  "message": "Internal server error",
  "detail": "An internal error occurred. Please try again later.",
  "correlation_id": "7e2cf4b8-9b5d-4e3a-8c1f-2a3b4c5d6e7f"
}
```

В режиме разработки (`DEBUG=True`) поле `detail` содержит подробный текст
исключения для облегчения отладки.

### Коды HTTP-статусов

| Код | Описание |
|------|-------------|
| 200 | Успех |
| 201 | Создано |
| 202 | Принято (асинхронная операция) |
| 204 | Нет содержимого (успешное удаление) |
| 400 | Некорректный запрос / `ValidationError` |
| 401 | Не авторизован (отсутствует/недействительный токен) |
| 403 | Запрещено (отказ по роли/тенанту/доступу к пациенту/области — `AuthorizationError` / `CatalogPermissionDenied`) |
| 404 | Не найдено (также возвращается для межтенантных вызовов — без утечки) |
| 405 | Метод не разрешён (promote для каталогов без перехода области — концепция) |
| 409 | Конфликт (`ConflictError` — напр. отказ в разрешении promote каталога; синхронизация уже выполняется; конфликтующее решение HITL по терминальному предложению) |
| 410 | Удалено (фасад FHIR R4: tombstone мягко удалённого ресурса) |
| 412 | Предусловие не выполнено (фасад FHIR R4: несоответствие версии `If-Match`) |
| 413 | Слишком большой полезный груз (загрузка превышает `MAX_UPLOAD_SIZE`) |
| 415 | Неподдерживаемый тип медиа (напр. MIME аудио-транскрипции вне белого списка) |
| 422 | Ошибка валидации |
| 429 | Слишком много запросов — эндпоинты авторизации (`/auth/login`, `/register`, `/refresh`, `/invite`) ограничены по частоте на основе Redis по IP клиента; `/integrations/instance/{id}/sync` возвращает 429 при ограничении частоты на стороне провайдера. При недоступности Redis ограничение снимается. |
| 500 | Внутренняя ошибка сервера |
| 502 | Ошибка шлюза (сбой провайдера AI/OCR/STT) |

---

## См. также

- [FHIR_R4_FACADE.md](../../../docs/dev/fhir-r4-facade.md) — канонический интерфейс взаимодействия FHIR R4
- [TENANCY_AND_USER_MANAGEMENT.md](../../../docs/dev/tenancy-and-user-management.md) — изоляция тенантов, RBAC, потоки приглашения/сидирования
- [CLINICAL_EVENTS.md](../../../docs/dev/clinical-events.md) — чертёж типов clinical-events + схема health journey
- [NOTIFICATION_SYSTEM.md](../../../docs/dev/notification-system.md) — единая модель рассылки уведомлений
- [TELEMETRY_AND_AGGREGATION.md](../../../docs/dev/telemetry-and-aggregation.md) — разделение телеметрии TimescaleDB + агрегация OHLC
- [TAXONOMY.md](../../../docs/dev/taxonomy.md) — единая таксономия / граф знаний
- [AI_SYSTEM.md](../../../docs/user/ai-system.md) — фабрика провайдеров AI, агентный чат, стена HITL
- [INTEGRATIONS_FRAMEWORK.md](../../../docs/dev/integrations-framework.md) — обнаружение интеграций; [набор документации SDK интеграций](../../../docs/dev/sdk/overview.md) описывает SDK
- [EXPORT_IMPORT.md](../../../docs/user/export-import.md) — формат резервной копии / области / восстановление

При локальном запуске откройте **http://localhost:8000/docs** (Swagger UI) или
**http://localhost:8000/redoc** для актуального рендеринга OpenAPI всех маршрутов,
тел запросов, моделей ответов и параметров запроса.
