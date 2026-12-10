# Индивидуальная работа

## Цель работы
Самостоятельно разобраться в сервисе AWS, которого не было в курсе, и применить его на практике. На продвинутом уровне нужно встроить такой сервис в приложение `TimeCapsule` и доказать, что он стоит своей цены.

# Вариант B. Продвинутый уровень - AWS Cognito

AWS Cognito — это облачный сервис аутентификации, авторизации и управления пользователями от Amazon Web Services для веб-, мобильных приложений, микросервисов и ИИ-агентов.


## Сколько это стоит 

Для AWS Cognito основная статья расходов при увеличении нагрузки — количество активных пользователей в месяц (MAU, Monthly Active Users), а не общее количество зарегистрированных аккаунтов.

Основным преимуществом сервиса является наличие бесплатного
лимита в 10 000 активных пользователей в месяц для тарифов
Lite и Essentials.

При увеличении нагрузки стоимость зависит от количества
уникальных пользователей, выполнявших операции аутентификации
в течение месяца.

На начальном этапе разработки и тестирования расходы на
Amazon Cognito могут составлять 0 €, если количество активных
пользователей не превышает бесплатный лимит.

При росте до `100 000 активных пользователей` ежемесячная
стоимость тарифа Essentials составит приблизительно 1 332,27 €.

Дополнительные расходы могут возникнуть при использовании
SMS-подтверждений, электронной почты и расширенных функций
безопасности.


| Количество активных пользователей | Бесплатные MAU | Платные MAU | Стоимость в месяц |
| :--- | :--- | :--- | :--- |
| 100 | 100 | 0 | €0 |
| 500 | 500 | 0 | €0 |
| 1 000 | 1 000 | 0 | €0 |
| 5 000 | 5 000 | 0 | €0 |
| 10 000 | 10 000 | 0 | €0 |
| 20 000 | 10 000 | 10 000 | €148,03 |
| 50 000 | 10 000 | 40 000 | €592,12 |
| 100 000 | 10 000 | 90 000 | €1 332,27 |
| 250 000 | 10 000 | 240 000 | €3 552,72 |
| 500 000 | 10 000 | 490 000 | €7 253,47 |
| 1 000 000 | 10 000 | 990 000 | €14 655,00 |

### Из чего состоит

- Пулы пользователей (User Pools) — каталог пользователей с регистрацией, входом, хранением профилей, поддержкой MFA, входа без пароля (WebAuthn, SMS, email) и интеграцией с соцсетями или корпоративными провайдерами (SAML, OIDC). Выдаёт токены OAuth 2.0 / OIDC (JWT) для доступа к приложениям и API.
- Пулы идентификационных данных (Identity Pools) — выдают временные учётные данные AWS для прямого доступа к сервисам вроде S3 или DynamoDB по ролям и атрибутам.
- Управляемый вход (Managed login) — готовые страницы входа и регистрации с визуальной настройкой оформления без написания кода.

**Примеры использования**

- Веб- и мобильные приложения: регистрация, вход через Google/Apple/соцсети, сброс пароля и двухфакторная проверка в React, мобильных SDK или бессерверных приложениях (API Gateway + Lambda + DynamoDB). 
- Доступ к ресурсам AWS: выдача временных прав пользователю, чтобы он мог, например, загрузить файл напрямую в бакет S3.
- B2B, микросервисы и ИИ-агенты: федерация с корпоративными каталогами, межсервисная авторизация по OAuth 2.0 и управление доступом для агентов.

## Задание B1. Проблема

### Проблема

В текущей версии веб-приложения `TimeCapsule` система аутентификации пользователей реализована непосредственно на стороне PHP с использованием PHP Sessions. Такой подход позволяет выполнять базовую регистрацию, авторизацию и управление пользовательскими сессиями, однако требует самостоятельно реализовывать и поддерживать дополнительные механизмы безопасности.

В частности, приложение должно самостоятельно обеспечивать подтверждение адреса электронной почты, восстановление пароля, защиту от попыток подбора учётных данных и управление жизненным циклом авторизации пользователей.

По мере увеличения количества пользователей поддержка этих механизмов усложняет разработку и увеличивает объём кода, за который отвечает разработчик. Кроме того, отсутствие централизованного сервиса управления идентификацией пользователей усложняет дальнейшее расширение приложения.

**Воспроизводимый сценарий проблемы:**

При регистрации нового пользователя приложение создаёт учётную запись и использует `PHP Sessions` для управления авторизацией. Если пользователь забывает пароль, приложение должно самостоятельно реализовать процесс восстановления доступа, включая отправку письма, проверку запроса и безопасное изменение пароля. Аналогично подтверждение электронной почты требует отдельной реализации.

**Выбранная метрика:**

В качестве основной метрики выбрано количество компонентов и операций, которые необходимо самостоятельно реализовать и поддерживать для обеспечения полного жизненного цикла пользовательской учётной записи.

До интеграции `Amazon Cognito` необходимо самостоятельно реализовывать регистрацию, подтверждение электронной почты, авторизацию, восстановление пароля и управление пользовательскими сессиями.

**Цель работы** — передать управление идентификацией пользователей Amazon Cognito, сократить объём собственной логики аутентификации и обеспечить централизованное управление пользовательскими учётными записями.

Данная метрика выбрана потому, что она непосредственно отражает объём ответственности приложения за безопасность и обслуживание пользовательских аккаунтов. После интеграции можно сравнить количество самостоятельно реализуемых компонентов до и после внедрения Cognito.

# Задание B2. Внедрение

Краткое описание изменений в коде и схемы работы: [code.md](code.md).

## 2.1 CloudFront

В лабораторной работе CloudFront используется как HTTPS-точка входа для приложения TimeCapsule, размещённого на EC2: 
- distribution принимает запросы по адресу `https://<id>.cloudfront.net`, 
- завершает TLS(протокол защиты транспортного уровня) и передаёт их на app-сервер по HTTP. 

Это требуется потому, что Amazon Cognito принимает callback-URL только по HTTPS, а у EC2-инстанса нет собственного домена и сертификата.

Кеширование динамических страниц отключено, а cookies, POST-параметры и заголовки проксируются на origin, поэтому сессии, CSRF-защита и формы работают без изменений. Бастион, PostgreSQL и S3 в схему CloudFront не входят.

![alt text](images/image.png)

1. Создал Distribution
2. Other -> custom Origin Domain `ec2-63-183-131-219.eu-central-1.compute.amazonaws.com` это dns ipv4 моего app server-а
3. Https only -> меняем на http only порт 80

`SQL protections` можно включить по своему усмотрению, если готовы на дополнительные траты WAF:

|Запросов в месяц|Примерная стоимость|
|---|---|
|10 000|€5,98|
|100 000|€5,98|
|500 000|€6,22|
|1 000 000|€6,51|
|5 000 000|€8,87|
|10 000 000|€11,82|

![alt text](images/image-1.png)

Теперь наше приложение доступно по https протоколу.

## 2.2 AWS Cognito

1. открываем сервис
2. `Get started for free in less than five minutes` (10k free users)

3. traditional web application для php functional

4. имя - timecasule-dev-web-application
|Тип|Когда использовать|
|---|---|
|Traditional web application|Laravel, PHP, Node.js с серверным рендерингом|
|SPA|React, Angular, Vue|
|Mobile app|Android / iOS|
|Machine-to-machine|Связь между серверами без пользователей|

### 1. Options for sign-in identifiers

- ☑ Email
- ☐ Phone number
- ☐ Username

**Почему:**
- Пользователь регистрируется через email.
- Email используется для входа.
- Не нужно придумывать отдельный логин.
- Упрощается восстановление пароля.

### 2. Social, SAML, or OIDC sign-in
Пока не добавляем

### 3. Включить self-registration

Это позволит пользователям самостоятельно создавать аккаунты в TimeCapsule.

Если отключить, регистрацию придётся выполнять административно через AWS

### 4. Required attributes for sign-up

|Атрибут|Настройка|
|---|---|
|Email|Required|
|Name|Optional|
|Phone number|Не требуется|


Для начала достаточно `email` и `пароля`.

Social login: пока не подключаем.

### add a return url

```bash
#будущий коллбэк на главную страницу или на профиль после успешной регистрации
https://d2me60zfj82nhq.cloudfront.net/login/callback
```

![alt text](images/image-2.png)

после обновления кода программы поддятгиваем изменения как в ЛР-2:

```bash
cd /var/www/timecapsule
git pull
composer install --no-dev --optimize-autoloader
php bin/init-db.php          # применит cognito_sub и DROP NOT NULL
sudo chown -R www-data:www-data storage
sudo systemctl restart php8.2-fpm 
```

Для получения ключа приложения исполняем в CloudShell:

```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id eu-central-1_OWJ5RPtHX \
  --client-id 5rpepckm8anralevefunhmca4k \
  --region eu-central-1 \
  --query 'UserPoolClient.ClientSecret' --output text
```

Изменяем default * политики чтобы пофиксить вечную переадресацию и потерю части url изза Cloudfront

![alt text](images/image-3.png)

![alt text](images/image-4.png)

![alt text](images/image-5.png)

![alt text](images/image-6.png)

![alt text](images/image-7.png)

## 2.3. google cloud console

google auth platform
![alt text](images/image-8.png)

![alt text](images/image-9.png)

Privacy page:

![alt text](images/image-10.png)

![alt text](images/image-11.png)

![alt text](images/image-12.png)

![alt text](images/image-13.png)


Команда привязки Google к Cognito

```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id eu-central-1_OWJ5RPtHX \
  --client-id 5rpepckm8anralevefunhmca4k \
  --region eu-central-1 --output json \
| jq '.UserPoolClient
      | del(.ClientSecret, .LastModifiedDate, .CreationDate, .ClientType)
      | .SupportedIdentityProviders = ["COGNITO", "Google"]' \
  > /tmp/cognito-client.json

aws cognito-idp update-user-pool-client \
  --cli-input-json file:///tmp/cognito-client.json \
  --region eu-central-1
```

![alt text](images/image-15.png)

![alt text](images/image-14.png)

## Задание B4. Сбой сервиса

|Способ|Что произойдёт|Обратимость|
|---|---|---|
|Убрать callback URL из app client|Cognito на `/oauth2/authorize` вернёт `redirect_mismatch`; форма входа даже не откроется|добавить URL обратно, сразу|
|Отключить Google IdP|Google-вход пропадёт/сломается, email+пароль продолжит работать|включить обратно|
|Удалить Cognito domain|`/login` уйдёт на несуществующий адрес, браузер покажет ошибку|создать домен заново, долго|
|Сменить/сломать client secret|форма входа откроется, но обмен кода упадёт; приложение покажет свою ошибку|обновить `.env`/создать клиент|


Сохраняем рабочую конфигурацию:

```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id eu-central-1_OWJ5RPtHX \
  --client-id 5rpepckm8anralevefunhmca4k \
  --region eu-central-1 --output json \
| jq '.UserPoolClient
      | del(.ClientSecret, .LastModifiedDate, .CreationDate, .ClientType)' \
  > /tmp/cognito-client-good.json
```

Делаем нарочно неверный ресурc:

```bash
jq '.CallbackURLs = ["https://d2me60zfj82nhq.cloudfront.net/login/wrong"]' \
  /tmp/cognito-client-good.json > /tmp/cognito-client-broken.json

aws cognito-idp update-user-pool-client \
  --cli-input-json file:///tmp/cognito-client-broken.json \
  --region eu-central-1
```

![alt text](images/image-16.png)

Страницы, не зависящие от сервиса, и в том числе база даннных работают и health дает 200. можно до-сих-пор просматривать стену, однако нельзя ничего добавлять, все таки этот сервис слишком важен для безопасности приложения.

https://d2me60zfj82nhq.cloudfront.net/health

![alt text](images/image-17.png)

![alt text](images/image-18.png)


# Как узнать о сбое раньше пользователя

Для лабораторной это формулируется так: нужен **проактивный мониторинг**, который проверяет не только «жив ли сервер», но и **весь путь входа** — от редиректа на Cognito до обмена кода на токены. Пользователь не должен быть первым, кто обнаружит отказ.

## 1. Принцип

Мониторинг строится по слоям:

| Слой | Что проверяем | Инструмент |
|---|---|---|
| Инфраструктура | EC2, nginx, PHP-FPM | EC2 status checks, CloudWatch agent, логи |
| Приложение | `/health`, 5xx, время ответа | CloudWatch Synthetics, CloudFront/ALB метрики |
| Зависимости | PostgreSQL, Cognito, S3 | синтетические проверки, метрики сервисов |
| Конфигурация | callback URL, client secret, IdP, IAM-политика | CloudTrail + EventBridge |
| Внешние сбои | региональные проблемы AWS | AWS Health Dashboard |

Главная идея: **синтетический пользователь** проходит критичный сценарий чаще, чем реальный, и **события изменения конфигурации** ловятся мгновенно.

## 2. Синтетическая проверка login-flow

CloudWatch Synthetics Canary, запуск **каждую минуту**. Сценарий:

1. `GET https://d2me60zfj82nhq.cloudfront.net/health`
   - ожидаем `200` и `"db":"ok"`.
2. `GET /login` без follow redirect
   - ожидаем `302`;
   - `Location` начинается с `https://eu-central-1owj5rpthx.auth.eu-central-1.amazoncognito.com/oauth2/authorize`;
   - в query есть `client_id`, `redirect_uri=https://d2me.../login/callback`, `state`.
3. `GET` этот `Location` без follow
   - ожидаем `200` или `302` на Cognito `/login`;
   - **не** `400` и не страницу `redirect_mismatch`.
4. `GET https://cognito-idp.eu-central-1.amazonaws.com/eu-central-1_OWJ5RPtHX/.well-known/jwks.json`
   - ожидаем `200` и непустой `keys`.
5. `POST` на `/oauth2/token` с заведомо неверным кодом:
   - ожидаем `400 invalid_grant`;
   - если пришло `invalid_client` — сломан client secret/client ID.
6. Дополнительно: `GET /wall` → `200` (публичная часть не зависит от Cognito).

Alarm: **2 неудачных запуска подряд** (EvaluationPeriods = 2, Period = 60 s) → SNS → email/Telegram/Slack. Обнаружение — примерно **2 минуты**, обычно раньше первого пользователя.

## 3. Метрики и логи

- **CloudFront**: `5xxErrorRate` > 1% за 5 минут → alarm. Показывает, что origin или приложение отдаёт ошибки.
- **EC2**: `StatusCheckFailed` → alarm.
- **PHP-FPM/Nginx** → CloudWatch Logs. Metric filter по строкам:
  - `Health check failed`
  - `Cognito sign-in failed`
  - `Cognito callback rejected`
  - `SQLSTATE`
  - ` 500 ` в access log
  → alarm при появлении N событий за 5 минут.
- **Cognito** (метрики User Pool):
  - `SignInThrottles`;
  - `SignInSuccesses` (резкое падение);
  - `FederationSuccesses` (падение Google-входов);
  - `TokenRefreshThrottles`.
- **S3** (если ломаем S3):
  - `4xxErrors` по бакету (AccessDenied);
  - log metric filter по `AccessDenied`.
- **PostgreSQL**:
  - `/health` уже проверяет БД;
  - дополнительно можно снимать метрики подключений/CPU через CloudWatch agent.

## 4. Обнаружение изменения конфигурации

Это самый быстрый способ узнать о сбое **до пользователя**: если кто-то убрал callback URL или действие из политики, CloudTrail фиксирует событие сразу.

EventBridge rule на события CloudTrail:

- `UpdateUserPoolClient`
- `DeleteUserPoolDomain`
- `DeleteIdentityProvider`
- `DeleteUserPoolClient`
- `PutRolePolicy`, `DeleteRolePolicy`, `AttachRolePolicy`, `DetachRolePolicy`

→ SNS-уведомление. Обнаружение — **секунды/минуты**, без ожидания, пока кто-то попробует войти.

Дополнительно: AWS Config rule на «Cognito app client имеет ожидаемый callback URL» и «IAM-роль имеет s3:PutObject».

## 5. Оповещение и runbook

- SNS-топик `timecapsule-alerts` → email и/или AWS Chatbot (Slack/Teams).
- В сообщении: имя alarm, регион, ссылка на canary-артефакт (скриншот/лог).
- Runbook:
  1. Открыть CloudWatch Synthetics → последний запуск, посмотреть, на каком шаге упало.
  2. Проверить CloudTrail на изменения за последние 15 минут.
  3. Проверить `/health` и `/wall` — что именно деградировало.
  4. Восстановить callback URL / secret / IAM-действие.
  5. Дождаться зелёного canary.

## 6. Ограничения

- Canary не проходит полный вход с реальным паролем (не храним пароли в мониторинге). Поэтому проверяются authorize-редирект, JWKS и client credentials через `invalid_grant`.
- Частота 1 минута — компромисс между скоростью и стоимостью.
- CloudFront-метрики агрегируются с задержкой; для «мгновенно» нужны CloudTrail/EventBridge и логи.
- Синтетика с одного региона не поймает региональный сбой Cognito у части пользователей; помогает AWS Health и мультирегиональная проверка (по желанию).


Сбой обнаруживается **раньше пользователя** за счёт комбинации:

1. синтетического login-flow каждую минуту;
2. alarm на 5xx и ошибки в логах;
3. CloudTrail/EventBridge на изменения конфигурации;
4. метрик Cognito/S3/EC2.

### возвращаем на место!:
```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id eu-central-1_OWJ5RPtHX \
  --client-id 5rpepckm8anralevefunhmca4k \
  --region eu-central-1 --output json \
| jq '.UserPoolClient
      | del(.ClientSecret, .LastModifiedDate, .CreationDate, .ClientType)
      | .CallbackURLs = ["https://d2me60zfj82nhq.cloudfront.net/login/callback"]
      | .LogoutURLs = ["https://d2me60zfj82nhq.cloudfront.net/"]
      | .SupportedIdentityProviders = ["COGNITO", "Google"]
      | .AllowedOAuthFlows = ["code"]
      | .AllowedOAuthScopes = ["openid", "email"]
      | .AllowedOAuthFlowsUserPoolClient = true' \
  > /tmp/cognito-client-fixed.json

aws cognito-idp update-user-pool-client \
  --cli-input-json file:///tmp/cognito-client-fixed.json \
  --region eu-central-1

```


это можно проверить экспериментом: убрать callback URL → canary падает и alarm срабатывает через 1–2 минуты, при этом `/health` и `/wall` остаются зелёными, а уже вошедшие пользователи продолжают работу.



## Задание B5. Обоснование: плюсы и минусы

Решение и сравнение вариантов: [ADR-0008](../docs/adr/0008-cognito-authentication.md).

Я бы оставил AWS Cognito в TimeCapsule, пока количество активных пользователей не превышает 10 000 в месяц. На начальном этапе это позволяет получить готовую и безопасную систему авторизации практически без дополнительных расходов.

Моё решение изменилось бы, если бы стоимость Cognito стала заметно превышать затраты на самостоятельную реализацию и обслуживание авторизации. При этом я бы учитывал не только количество пользователей, но и расходы на разработку, безопасность и поддержку собственного решения.

# Контрольные вопросы

**1. Какую проблему TimeCapsule решил сервис и чем это подтверждается?**

AWS Cognito решил проблему самостоятельной реализации системы регистрации, авторизации и управления пользователями. Это подтверждается тем, что регистрация, вход, подтверждение электронной почты и восстановление пароля выполняются средствами готового сервиса без необходимости разрабатывать собственную систему аутентификации.

**2. Какие обязанности перешли к AWS, а какие добавились вам?**

AWS взял на себя хранение учётных записей, проверку паролей, управление токенами авторизации и обработку основных процессов аутентификации. Разработчику необходимо настраивать User Pool, интегрировать Cognito с приложением, управлять правами доступа, хранить конфигурацию и обрабатывать ошибки авторизации.

**3. Что придётся переделать, если отказаться от сервиса или перейти к другому провайдеру?**

Потребуется заменить интеграцию AWS Cognito на другую систему аутентификации, изменить обработку входа, регистрации и обновления токенов. Также придётся перенести пользовательские данные, перенастроить проверку прав доступа и обновить конфигурацию приложения, поскольку API и форматы токенов у разных провайдеров могут отличаться.


![alt text](images/image-19.png)