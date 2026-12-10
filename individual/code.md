# TimeCapsule: изменения в коде после внедрения Amazon Cognito

Отчёт о том, какие части приложения изменены, как устроен вход и как связаны Cognito, Google, PostgreSQL и PHP-сессии.

## 1. Общая схема

```text
Браузер
  │ HTTPS
  ▼
CloudFront (TLS, query strings и cookies проксируются, кеш выключен)
  │ HTTP :80
  ▼
nginx + PHP-FPM
  │
  ├── /login ──────────────► Cognito Hosted UI
  │                          (email/пароль или Google)
  │                                 │
  │                                 ▼
  ├── /login/callback?code&state ◄──┘
  │        │
  │        ├── POST /oauth2/token (code + PKCE verifier + client secret)
  │        ├── проверка ID token по JWKS
  │        └── users: поиск/создание по cognito_sub
  │
  ├── PHP-сессия: $_SESSION['user_id']
  │
  ├── PostgreSQL: users, capsules, notifications
  └── S3: вложения капсул
```

Ключевая идея: **Cognito подтверждает личность**, приложение хранит только локальный `users.id` в PHP-сессии. JWT-токены после входа не сохраняются.

## 2. Изменённые файлы

| Файл | Что изменилось |
|---|---|
| `src/cognito.php` | Новый модуль: authorize URL, PKCE, обмен кода, проверка ID token, JWK→PEM, синхронизация пользователя |
| `src/controllers/auth.php` | `/login` → Cognito, новый `/login/callback`, `/logout`; старые парольные формы убраны |
| `src/auth.php` | Вход по локальной сессии; `login_user()`/`logout_user()`; парольные функции удалены |
| `public/index.php` | Новые маршруты `GET /login/callback`, `GET /register`; POST `/login` и `/register` удалены |
| `database/schema.sql` | `users.cognito_sub`, `password_hash` стал nullable, уникальный индекс по `cognito_sub` |
| `src/bootstrap.php` | Подключён `cognito.php`; cookie сессии `Secure` при HTTPS |
| `src/storage.php` | S3-клиент создаётся лениво (не влияет на Cognito, но важно для загрузок) |
| `.env.example`, `docker-compose.yml`, `README.md` | Переменные Cognito, порядок настройки, callback URL |

## 3. Основные функции

### `src/cognito.php`

| Функция | Что делает |
|---|---|
| `cognito_authorize_url(bool $forceLogin)` | Генерирует `state`, PKCE verifier/challenge и `nonce`, сохраняет их в `$_SESSION['cognito_oauth'][$state]` (несколько попыток, TTL 10 минут) и строит URL `/oauth2/authorize` |
| `cognito_exchange_code($code, $state)` | Берёт verifier по `state`, отправляет `POST /oauth2/token` с `client_id`, `client_secret`, `code`, `redirect_uri`, `code_verifier`; возвращает claims ID token |
| `cognito_verify_id_token($jwt, $nonce)` | Делит JWT, проверяет `alg=RS256`, подпись по JWKS, `iss`, `aud`, `token_use=id`, `exp/nbf/iat` (запас 60 с), `nonce`, наличие валидного `email` |
| `cognito_rsa_jwk_to_pem($jwk)` | Преобразует RSA-ключ из JWKS (`n`, `e`) в PEM через ASN.1, чтобы передать его в `openssl_verify()` |
| `cognito_asn1_*` | Вспомогательные функции DER/ASN.1 для JWK→PEM |
| `cognito_sync_user($claims)` | Ищет `users` по `cognito_sub`; если нет — вставляет по email; при конфликте email привязывает `sub`; возвращает локальную строку |
| `cognito_logout_url()` | Строит `/logout` Cognito, только если задан `COGNITO_LOGOUT_URI` |
| `cognito_http_request($url, $form)` | HTTP-клиент на cURL или `file_get_contents` с проверкой TLS |

### `src/controllers/auth.php`

| Функция | Что делает |
|---|---|
| `auth_login_form()` | Если гость — редирект на Cognito authorize; после logout добавляет `prompt=login` |
| `auth_register_form()` | Редирект на `/login`; регистрация происходит на странице Cognito |
| `auth_callback()` | Проверяет `state` из сессии, обрабатывает `error`, меняет `code` на токены, синхронизирует пользователя, вызывает `login_user()` |
| `auth_logout()` | Чистит локальную сессию; при `COGNITO_LOGOUT_URI` уводит на Cognito logout, иначе ставит `force_login` |

### `src/auth.php`

| Функция | Что делает |
|---|---|
| `current_user()` | Берёт `$_SESSION['user_id']` (или гостя id=1 при `AUTH_ENABLED=false`) и загружает строку из `users` |
| `require_user()` | Если пользователя нет — редирект на `/login` |
| `require_guest()` | Если уже вошёл — редирект на `/` |
| `login_user($id)` | `session_regenerate_id(true)`, сохраняет только `user_id` |
| `logout_user()` | Удаляет `user_id` и OAuth-состояния, меняет ID сессии |
| `find_user_by_id($id)` | `SELECT id, email, password_hash, cognito_sub FROM users` |

### Фрагменты реализации

Ниже — сокращённые фрагменты; полные версии находятся в `src/cognito.php`, `src/controllers/auth.php`, `src/auth.php`, `database/schema.sql`.

#### 1. Формирование запроса к Cognito (state + PKCE + nonce)

```php
// src/cognito.php
$state    = cognito_base64url_encode(random_bytes(32));
$verifier = cognito_base64url_encode(random_bytes(64));
$nonce    = cognito_base64url_encode(random_bytes(32));

// Храним попытки по state: повторный /login не затирает старый callback.
$_SESSION['cognito_oauth'][$state] = [
    'state'      => $state,
    'verifier'   => $verifier,
    'nonce'      => $nonce,
    'created_at' => time(),
];

$params = [
    'client_id'             => cognito_client_id(),
    'response_type'         => 'code',
    'scope'                 => cognito_scopes(),          // "openid email"
    'redirect_uri'          => cognito_redirect_uri(),    // .../login/callback
    'state'                 => $state,
    'nonce'                 => $nonce,
    'code_challenge'        => cognito_base64url_encode(hash('sha256', $verifier, true)),
    'code_challenge_method' => 'S256',
];

return cognito_domain() . '/oauth2/authorize?' . http_build_query($params, '', '&', PHP_QUERY_RFC3986);
```

#### 2. Обмен кода на токены

```php
// src/cognito.php
$oauth = $_SESSION['cognito_oauth'][$state] ?? null;
unset($_SESSION['cognito_oauth'][$state]); // одноразовый state

if (!is_array($oauth) || time() - (int) $oauth['created_at'] > 600) {
    throw new RuntimeException('The sign-in request has no valid PKCE verifier.');
}

$form = [
    'grant_type'    => 'authorization_code',
    'client_id'     => cognito_client_id(),
    'code'          => $code,
    'redirect_uri'  => cognito_redirect_uri(),
    'code_verifier' => $oauth['verifier'],
];
if (cognito_client_secret() !== null) {
    $form['client_secret'] = cognito_client_secret();
}

[$status, $body] = cognito_http_request(cognito_domain() . '/oauth2/token', $form);
$tokens = json_decode($body, true);

if ($status !== 200 || !is_array($tokens) || !isset($tokens['id_token'])) {
    throw new RuntimeException('Cognito token exchange failed: ' . mb_substr((string) $body, 0, 300));
}

return cognito_verify_id_token((string) $tokens['id_token'], (string) $oauth['nonce']);
```

#### 3. Проверка JWT (ID token)

```php
// src/cognito.php
[$encodedHeader, $encodedPayload, $encodedSignature] = explode('.', $idToken);

$header = json_decode(cognito_base64url_decode($encodedHeader), true);
$claims = json_decode(cognito_base64url_decode($encodedPayload), true);

if (($header['alg'] ?? '') !== 'RS256') {
    throw new RuntimeException('The ID token is not signed with RS256.');
}

// Ключ Cognito: ищем по kid в JWKS пула.
[$status, $body] = cognito_http_request(cognito_issuer() . '/.well-known/jwks.json');
$jwks = json_decode($body, true);

$kid = (string) ($header['kid'] ?? '');
$publicKey = null;
foreach ($jwks['keys'] as $jwk) {
    if (($jwk['kty'] ?? '') === 'RSA' && (string) ($jwk['kid'] ?? '') === $kid) {
        $publicKey = cognito_rsa_jwk_to_pem($jwk);
        break;
    }
}

if ($publicKey === null) {
    throw new RuntimeException('Unknown signing key.');
}
if (openssl_verify($encodedHeader . '.' . $encodedPayload,
                   cognito_base64url_decode($encodedSignature),
                   $publicKey, OPENSSL_ALGO_SHA256) !== 1) {
    throw new RuntimeException('Invalid ID token signature.');
}

// Claims: токен должен принадлежать этому пулу, клиенту и этому входу.
if (($claims['iss'] ?? '') !== cognito_issuer()) {
    throw new RuntimeException('Unexpected issuer.');
}
$audience = $claims['aud'] ?? '';
if (is_array($audience)) {
    $audience = (string) reset($audience);
}
if ((string) $audience !== cognito_client_id()) {
    throw new RuntimeException('Token is for another app client.');
}
if (($claims['token_use'] ?? '') !== 'id') {
    throw new RuntimeException('Not an ID token.');
}
if (!isset($claims['exp']) || (int) $claims['exp'] < time() - 60) {
    throw new RuntimeException('ID token expired.');
}
if (!hash_equals($expectedNonce, (string) ($claims['nonce'] ?? ''))) {
    throw new RuntimeException('Nonce mismatch.');
}
if (!filter_var((string) ($claims['email'] ?? ''), FILTER_VALIDATE_EMAIL)) {
    throw new RuntimeException('No valid email in the ID token.');
}
```

#### 4. JWK → PEM для `openssl_verify`

```php
// src/cognito.php
$modulus  = ltrim(cognito_base64url_decode((string) $jwk['n']), "\0");
$exponent = ltrim(cognito_base64url_decode((string) $jwk['e']), "\0");

$rsaKey = cognito_asn1_sequence(
    cognito_asn1_integer($modulus),
    cognito_asn1_integer($exponent)
);
$algorithm = cognito_asn1_sequence(
    cognito_asn1_tlv(0x06, "\x2a\x86\x48\x86\xf7\x0d\x01\x01\x01"), // OID rsaEncryption
    "\x05\x00" // NULL
);
$spki = cognito_asn1_sequence($algorithm, cognito_asn1_tlv(0x03, "\0" . $rsaKey));

return "-----BEGIN PUBLIC KEY-----\n"
    . chunk_split(base64_encode($spki), 64, "\n")
    . "-----END PUBLIC KEY-----\n";
```

#### 5. Синхронизация с локальной таблицей `users`

```php
// src/cognito.php
$sub   = (string) $claims['sub'];
$email = strtolower(trim((string) $claims['email']));

$user = db_query(
    'SELECT id, email, cognito_sub FROM users WHERE cognito_sub = ?',
    [$sub]
)->fetch();

if ($user) {
    // Email мог измениться в Cognito — обновляем локальную строку.
    if (strcasecmp((string) $user['email'], $email) !== 0) {
        try {
            db_query('UPDATE users SET email = ? WHERE id = ?', [$email, (int) $user['id']]);
        } catch (PDOException $e) {
            // Другой локальный пользователь уже занял этот email.
        }
    }
    return find_user_by_id((int) $user['id']);
}

$row = db_query(
    'INSERT INTO users (email, password_hash, cognito_sub)
     VALUES (?, NULL, ?)
     ON CONFLICT (email) DO UPDATE
        SET cognito_sub = COALESCE(users.cognito_sub, EXCLUDED.cognito_sub)
     RETURNING id',
    [$email, $sub]
)->fetch();

return find_user_by_id((int) $row['id']);
```

#### 6. Callback: проверка state и вход

```php
// src/controllers/auth.php
$state   = $_GET['state'] ?? null;
$code    = $_GET['code'] ?? null;
$pending = $_SESSION['cognito_oauth'] ?? [];
$oauth   = is_string($state) && isset($pending[$state]) ? $pending[$state] : null;

if (!is_array($oauth) || !hash_equals((string) ($oauth['state'] ?? ''), $state)) {
    abort(400, 'Your sign-in session expired. Please start the sign-in again.');
}

try {
    $claims = cognito_exchange_code($code, $state);
    $user   = cognito_sync_user($claims);
    login_user((int) $user['id']);
} catch (Throwable $e) {
    error_log('Cognito sign-in failed: ' . $e->getMessage());
    abort(500, 'Could not sign you in. Please try again.',
          config_bool('APP_DEBUG') ? $e->getMessage() : null);
}

redirect('/');
```

#### 7. Сессия: локальный `user_id`, без токенов

```php
// src/auth.php
function current_user(): ?array
{
    static $user = false;
    if ($user === false) {
        $id = auth_enabled() ? ($_SESSION['user_id'] ?? null) : GUEST_USER_ID;
        $user = $id === null ? null : find_user_by_id((int) $id);
    }
    return $user;
}

function login_user(int $userId): void
{
    session_regenerate_id(true);       // защита от session fixation
    $_SESSION['user_id'] = $userId;   // только локальный id
    unset($_SESSION['cognito_oauth'], $_SESSION['force_login']);
}

function logout_user(): void
{
    unset($_SESSION['user_id'], $_SESSION['cognito_oauth']);
    session_regenerate_id(true);
}
```

#### 8. Схема БД

```sql
CREATE TABLE users (
    id            SERIAL PRIMARY KEY,
    email         VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255),          -- NULL для Cognito-пользователей
    cognito_sub   VARCHAR(255),          -- стабильный ID в Cognito
    created_at    TIMESTAMP NOT NULL DEFAULT (NOW() AT TIME ZONE 'UTC')
);

ALTER TABLE users ADD COLUMN IF NOT EXISTS cognito_sub VARCHAR(255);
ALTER TABLE users ALTER COLUMN password_hash DROP NOT NULL;

CREATE UNIQUE INDEX users_cognito_sub_idx ON users (cognito_sub);
```

#### 9. Маршруты и cookie сессии

```php
// public/index.php
if (auth_enabled()) {
    array_push(
        $routes,
        ['GET',  '#^/login$#',          'auth_login_form'],
        ['GET',  '#^/login/callback$#', 'auth_callback'],
        ['GET',  '#^/register$#',       'auth_register_form'],
        ['POST', '#^/logout$#',         'auth_logout'],
    );
}
```

```php
// src/bootstrap.php
session_set_cookie_params([
    'path'     => '/',
    'httponly' => true,
    'samesite' => 'Lax',
    'secure'   => str_starts_with((string) config('APP_URL', ''), 'https://'),
]);
```

## 4. Как проходит вход

1. `GET /login` → приложение генерирует `state`, PKCE и `nonce`, кладёт в сессию, редиректит на Cognito.
2. Пользователь входит на Cognito (email/пароль или Google); Cognito проверяет email.
3. Cognito возвращает браузер на `https://<cloudfront>/login/callback?code=...&state=...`.
4. Приложение сверяет `state` с сохранённым, отправляет `code` + `code_verifier` + `client_secret` на `/oauth2/token`.
5. Получает `id_token` (JWT), проверяет подпись RS256 по JWKS и claims.
6. `cognito_sync_user()` находит или создаёт строку в `users` по `cognito_sub`; email используется для привязки старых аккаунтов.
7. `login_user()` кладёт локальный `users.id` в PHP-сессию и редиректит на `/`.
8. Дальше `current_user()` читает только сессию и PostgreSQL — **Cognito на каждый запрос не вызывается**.

## 5. JWT и сессии

- Cognito выдаёт JWT: `id_token`, `access_token`, `refresh_token`.
- Приложение использует **только `id_token`** в момент callback. Access/refresh не сохраняются: приложению не нужны API-вызовы от имени пользователя.
- ID token проверяется вручную на `openssl` (без сторонней JWT-библиотеки):
  - подпись RS256 по ключу из `https://cognito-idp.<region>.amazonaws.com/<pool>/.well-known/jwks.json`;
  - `iss` — свой pool, `aud` — свой client_id, `token_use=id`;
  - `exp/nbf/iat` с запасом 60 секунд;
  - `nonce` — защита от повторного использования;
  - `email` — обязателен и валиден.
- **Сессия** — это PHP-сессия (`timecapsule_session`), в ней только `user_id`:
  - cookie `HttpOnly`, `SameSite=Lax`, `Secure` при `APP_URL=https://...`;
  - `session_regenerate_id(true)` после входа и выхода — защита от fixation;
  - срок жизни определяется PHP-сессией, а не JWT; когда сессия истекла, пользователь снова проходит Cognito.
- **CSRF** для POST-форм остаётся отдельным (`csrf.php`); OAuth `state` — отдельная защита callback.

## 6. Cognito и Google

- Google — **identity provider внутри Cognito**, а не отдельная интеграция в PHP.
- В Google Cloud создан OAuth client с redirect URI:
  `https://<cognito-domain>/oauth2/idpresponse`.
- В Cognito добавлен Google IdP (Client ID/Secret, scopes `profile email openid`, mapping `email → email`).
- В app client включён `SupportedIdentityProviders = ["COGNITO", "Google"]`; Google Client Secret в приложении не хранится.
- После Google-входа Cognito возвращает **свой** ID token: `sub` — пользователь Cognito, `email` — из Google.
- `cognito_sync_user()` обрабатывает Google так же, как email/пароль. Если email уже есть в `users`, строка привязывается по email; дубликата нет.
- Нюанс: для Google Cognito может вернуть `email_verified=false`; приложение требует только валидный email, потому что Google уже проверил адрес.

## 7. Пользователи в БД

```sql
users (
  id            SERIAL PRIMARY KEY,
  email         VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255),          -- NULL для Cognito-пользователей
  cognito_sub   VARCHAR(255),          -- стабильный ID пользователя в Cognito
  created_at    TIMESTAMP
)
```

- `users.id` — внутренний ключ для `capsules.user_id` и `notifications.user_id`.
- `users.cognito_sub` — внешний ключ на Cognito, уникальный индекс.
- `id` и `sub` не совпадают и не обязаны: их связывает строка таблицы.
- Старые аккаунты при первом входе через Cognito привязываются по подтверждённому email; старый `password_hash` больше не используется.
- При `AUTH_ENABLED=false` приложение работает как гость (`id=1`), Cognito не участвует.

## 8. Конфигурация

```dotenv
APP_URL=https://<cloudfront-domain>
AUTH_ENABLED=true

COGNITO_REGION=eu-central-1
COGNITO_USER_POOL_ID=eu-central-1_XXXXXXXXX
COGNITO_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxxx
COGNITO_CLIENT_SECRET=...          # только сервер, не в браузер
COGNITO_DOMAIN=https://<prefix>.auth.eu-central-1.amazoncognito.com
COGNITO_REDIRECT_URI=https://<cloudfront-domain>/login/callback
COGNITO_SCOPES="openid email"      # кавычки обязательны: значение с пробелом
COGNITO_LOGOUT_URI=                # опционально
```

CloudFront: HTTPS, `CachingDisabled`, origin request policy должна передавать **query strings и cookies**, иначе callback теряет `code`/`state`.

## 9. Ошибки и безопасность

- Неверный `state`/просроченная попытка → страница 400, без бесконечного редиректа.
- Ошибка Cognito (`error=...`) → страница 400 с текстом ошибки.
- Ошибка обмена кода/проверки JWT/БД → страница 500; технические детали только при `APP_DEBUG=true`, полный текст — в `php-fpm/www-error.log`.
- В БД не хранятся пароли Cognito и токены; в сессии — только `user_id`.
- Проверка подписи ID token обязательна: без неё нельзя доверять `sub`/`email`.

## 10. Что работает без Cognito

При недоступном Cognito или неверном callback URL:

- `/health` продолжает отдавать 200 (проверяет приложение и PostgreSQL);
- `/wall` (публичная стена) и статические файлы работают;
- уже вошедшие пользователи продолжают работу: сессия локальная, Cognito не вызывается;
- новый вход, регистрация, сброс пароля и Google-вход не работают — это ожидаемое поведение «fail closed».
