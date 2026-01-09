# AI Digital Twin - Детальный Конспект

## Tech Summary

```
┌────────────────────────────────────────────────────────────────┐
│  AI DIGITAL TWIN - Serverless Chat Bot на AWS                  │
├────────────────────────────────────────────────────────────────┤
│  Frontend:  Next.js 15 (static) → S3 → CloudFront              │
│  Backend:   FastAPI + Mangum → Lambda (Python 3.12)            │
│  AI:        AWS Bedrock (Nova Lite) - converse API             │
│  Memory:    S3 JSON files (per session)                        │
│  IaC:       Terraform (workspaces: dev/test/prod)              │
│  CI/CD:     GitHub Actions + OIDC → AWS                        │
├────────────────────────────────────────────────────────────────┤
│  Data Flow:                                                    │
│  User → CloudFront → S3/API GW → Lambda → Bedrock + S3 Memory  │
├────────────────────────────────────────────────────────────────┤
│  Персонализация: facts.json + summary.txt + style.txt → prompt │
│  Безопасность:   OIDC (без долгоживущих ключей), CORS          │
│  Масштабируемость: Serverless, pay-per-use                     │
└────────────────────────────────────────────────────────────────┘
```

## Техническая идея простыми словами

**Запрос пользователя проходит такой путь:**

1. Браузер стучится в CloudFront (CDN) → тот отдаёт статику фронтенда из S3
2. Фронтенд (React) шлёт POST на `/chat` → CloudFront проксирует в API Gateway
3. API Gateway триггерит Lambda-функцию
4. Lambda загружает историю чата из S3 (JSON-файл по session_id)
5. Lambda собирает prompt: system message (кто ты) + история + новое сообщение
6. Lambda вызывает Bedrock API (converse) → получает ответ от Nova
7. Lambda сохраняет обновлённую историю в S3
8. Ответ идёт обратно: Lambda → API GW → CloudFront → браузер

**Почему FastAPI + Mangum:**
- FastAPI — удобный Python-фреймворк с автодокументацией
- Mangum — адаптер, который превращает ASGI-приложение в Lambda handler
- Один и тот же код работает локально (uvicorn) и в Lambda

**Почему static export Next.js:**
- Весь фронтенд компилируется в HTML/JS/CSS файлы
- Не нужен Node.js сервер — просто кладём файлы в S3
- CloudFront раздаёт с кэшированием и HTTPS

**Почему Terraform workspaces:**
- Один набор `.tf` файлов → три независимых окружения
- Каждый workspace хранит свой state отдельно
- Ресурсы именуются по паттерну `{project}-{env}-{resource}`

---

## Продуктовая идея простыми словами

Создаём **чат-бота, который притворяется вами** на вашем сайте.

**Как это работает:**
- Вы даёте боту информацию о себе (биографию, факты, стиль общения)
- Посетитель заходит на сайт и пишет в чат
- Бот отвечает так, как ответили бы вы — знает вашу историю, говорит в вашем стиле
- При этом бот помнит всё, что сказал посетитель в рамках сессии

**Почему serverless:**
- Сайт может простаивать днями — вы ничего не платите
- Пришло 1000 посетителей одновременно — система сама масштабируется
- Не нужно администрировать сервера

**Почему Terraform + GitHub Actions:**
- Вся инфраструктура описана кодом — можно восстановить за минуты
- Push в git → автоматический деплой
- Три окружения (dev/test/prod) из одного кода

**Почему Bedrock вместо OpenAI:**
- Всё внутри AWS — меньше точек отказа
- Не нужно хранить API ключи сторонних сервисов
- Проще для enterprise (compliance, billing)

---

## Что это?

**Digital Twin** - AI-ассистент, представляющий конкретного человека на сайте. Посетители общаются с ботом, который "знает" биографию, опыт и стиль общения владельца.

---

## 1. Архитектура

```
┌─────────────────────────────────────────────────────────────────────┐
│                          ПОЛЬЗОВАТЕЛЬ                               │
│                               │                                     │
│                               ▼                                     │
│                     ┌─────────────────┐                            │
│                     │   CloudFront    │  ← HTTPS + CDN + кэш       │
│                     │   (CDN/SSL)     │    404→index.html (SPA)    │
│                     └────────┬────────┘                            │
│                              │                                     │
│           ┌──────────────────┼──────────────────┐                 │
│           ▼                                     ▼                 │
│   ┌───────────────┐                   ┌─────────────────┐         │
│   │ S3 (Frontend) │                   │  API Gateway    │         │
│   │ Next.js SPA   │                   │  HTTP API       │         │
│   │ Static Export │                   │  + Throttling   │         │
│   └───────────────┘                   └────────┬────────┘         │
│                                                │                  │
│                                                ▼                  │
│                                       ┌─────────────────┐         │
│                                       │ Lambda (Python) │         │
│                                       │ FastAPI+Mangum  │         │
│                                       │ timeout: 30-60s │         │
│                                       └────────┬────────┘         │
│                                                │                  │
│                          ┌─────────────────────┼─────────────────┐│
│                          ▼                     ▼                 ││
│                ┌─────────────────┐    ┌─────────────────┐        ││
│                │  AWS Bedrock    │    │  S3 (Memory)    │        ││
│                │  Nova Models    │    │  {session}.json │        ││
│                └─────────────────┘    └─────────────────┘        ││
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Структура проекта

```
twin/
├── backend/
│   ├── server.py           # FastAPI приложение
│   ├── lambda_handler.py   # Mangum wrapper для Lambda
│   ├── context.py          # Генерация system prompt
│   ├── resources.py        # Парсинг PDF, загрузка данных
│   ├── deploy.py           # Скрипт сборки Lambda ZIP
│   ├── requirements.txt
│   ├── .env
│   └── data/
│       ├── facts.json      # Факты о человеке
│       ├── summary.txt     # Биография
│       ├── style.txt       # Стиль общения
│       └── linkedin.pdf    # Профиль (парсится PyPDF)
│
├── frontend/
│   ├── app/
│   │   ├── page.tsx        # Главная страница
│   │   └── globals.css     # Tailwind стили
│   ├── components/
│   │   └── twin.tsx        # Chat компонент
│   ├── next.config.ts      # output: 'export'
│   └── package.json
│
├── terraform/
│   ├── main.tf             # Ресурсы AWS
│   ├── variables.tf        # Входные переменные
│   ├── outputs.tf          # Выходные значения
│   ├── versions.tf         # Provider конфигурация
│   ├── terraform.tfvars    # Значения по умолчанию
│   └── prod.tfvars         # Продакшн значения
│
├── scripts/
│   ├── deploy.sh           # Деплой (bash)
│   ├── deploy.ps1          # Деплой (PowerShell)
│   ├── destroy.sh          # Удаление (bash)
│   └── destroy.ps1         # Удаление (PowerShell)
│
└── .github/workflows/
    ├── deploy.yml          # CI/CD деплой
    └── destroy.yml         # CI/CD удаление
```

---

## 3. Стек технологий

| Слой | Технология | Детали |
|------|------------|--------|
| **Frontend** | Next.js 15 + React + TS | App Router, static export, Tailwind v4 |
| **Backend** | Python + FastAPI | Mangum adapter для Lambda |
| **AI** | AWS Bedrock | Nova Micro/Lite/Pro модели |
| **Compute** | AWS Lambda | Python 3.12, x86_64, 30-60s timeout |
| **API** | API Gateway | HTTP API, throttling, CORS |
| **CDN** | CloudFront | HTTPS, кэширование, SPA routing |
| **Storage** | S3 | Frontend (static) + Memory (JSON) |
| **IaC** | Terraform | Workspaces, S3 backend, DynamoDB locks |
| **CI/CD** | GitHub Actions | OIDC auth, auto-deploy |

---

## 4. API Endpoints

| Endpoint | Method | Описание |
|----------|--------|----------|
| `/` | GET | Health check, метаданные API |
| `/health` | GET | Статус сервиса |
| `/chat` | POST | Основной endpoint чата |
| `/conversation/{id}` | GET | История по session_id |
| `/sessions` | GET | Список всех сессий |

### Request/Response модели:

```python
# Request
class ChatRequest(BaseModel):
    message: str
    session_id: Optional[str] = None

# Response
class ChatResponse(BaseModel):
    response: str
    session_id: str
```

---

## 5. Ключевые компоненты кода

### 5.1 Lambda Handler
```python
# lambda_handler.py
from mangum import Mangum
from server import app

handler = Mangum(app)
```

### 5.2 Bedrock вызов
```python
response = bedrock_client.converse(
    modelId="amazon.nova-lite-v1:0",
    messages=messages,
    inferenceConfig={
        "maxTokens": 2000,
        "temperature": 0.7,
        "topP": 0.9
    }
)
text = response["output"]["message"]["content"][0]["text"]
```

### 5.3 Формат сообщений для Bedrock
```python
{
    "role": "user|assistant",
    "content": [{"text": "message content"}]
}
```

### 5.4 Память разговоров
```python
def load_conversation(session_id: str) -> List[dict]:
    # S3: s3://bucket/{session_id}.json
    # Local: ../memory/{session_id}.json

def save_conversation(session_id: str, messages: List[dict]):
    # Сохраняет с timestamp в ISO формате
```

---

## 6. Environment Variables

### Backend (.env / Lambda):
```bash
# AI Provider
BEDROCK_MODEL_ID=amazon.nova-lite-v1:0
DEFAULT_AWS_REGION=us-east-1

# Storage
USE_S3=true
S3_BUCKET=twin-dev-memory-123456789

# CORS
CORS_ORIGINS=https://d1234abcd.cloudfront.net
```

### Модели Bedrock:
| Model ID | Характеристика |
|----------|----------------|
| `amazon.nova-micro-v1:0` | Быстрый, дешевый |
| `amazon.nova-lite-v1:0` | Баланс (рекомендуется) |
| `amazon.nova-pro-v1:0` | Мощный, дорогой |

---

## 7. Terraform конфигурация

### 7.1 Переменные (variables.tf)
```hcl
variable "project_name" {
  type = string
  validation {
    condition = can(regex("^[a-z0-9-]+$", var.project_name))
  }
}

variable "environment" {
  type = string
  validation {
    condition = contains(["dev", "test", "prod"], var.environment)
  }
}

variable "bedrock_model_id" {
  default = "amazon.nova-micro-v1:0"
}

variable "lambda_timeout" {
  default = 60
}
```

### 7.2 Именование ресурсов
```hcl
locals {
  name_prefix = "${var.project_name}-${var.environment}"
  # Результат: twin-dev, twin-test, twin-prod
}

# Примеры ресурсов:
# twin-dev-api (Lambda)
# twin-dev-frontend-123456789 (S3)
# twin-dev-memory-123456789 (S3)
```

### 7.3 Outputs
```hcl
output "cloudfront_url" {
  value = "https://${aws_cloudfront_distribution.main.domain_name}"
}
output "api_gateway_url" {
  value = aws_apigatewayv2_api.main.api_endpoint
}
output "s3_frontend_bucket" {
  value = aws_s3_bucket.frontend.id
}
```

### 7.4 Workspaces
```bash
terraform workspace new dev      # Создать
terraform workspace select dev   # Переключить
terraform workspace list         # Список
# State: terraform.tfstate.d/{env}/terraform.tfstate
```

---

## 8. CI/CD Pipeline

### 8.1 Архитектура
```
git push main
      │
      ▼
┌─────────────────────────────────────┐
│         GitHub Actions              │
│  ┌─────────────────────────────┐   │
│  │  OIDC Token Request         │   │
│  │  (id-token: write)          │   │
│  └──────────────┬──────────────┘   │
│                 ▼                   │
│  ┌─────────────────────────────┐   │
│  │  AWS STS AssumeRole         │   │
│  │  (временные credentials)    │   │
│  └──────────────┬──────────────┘   │
└─────────────────┼───────────────────┘
                  ▼
┌─────────────────────────────────────┐
│            AWS Account              │
│  ┌─────────────┐  ┌─────────────┐  │
│  │ terraform   │  │ aws s3 sync │  │
│  │ apply       │  │ (frontend)  │  │
│  └──────┬──────┘  └──────┬──────┘  │
│         └────────┬───────┘         │
│                  ▼                  │
│         CloudFront Invalidate      │
└─────────────────────────────────────┘
```

### 8.2 GitHub Secrets
```yaml
AWS_ROLE_ARN: arn:aws:iam::123456789:role/github-actions-twin-deploy
AWS_ACCOUNT_ID: 123456789012
DEFAULT_AWS_REGION: us-east-1
```

### 8.3 OIDC Trust Policy
```json
{
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
    },
    "StringLike": {
      "token.actions.githubusercontent.com:sub": "repo:user/repo:*"
    }
  }
}
```

### 8.4 Workflows

**deploy.yml** - автоматический:
- Триггер: push в main или manual dispatch
- Действия: checkout → OIDC auth → terraform apply → npm build → s3 sync → invalidate CDN

**destroy.yml** - ручной с подтверждением:
- Триггер: только manual dispatch
- Защита: требует ввести имя environment для подтверждения

---

## 9. S3 Backend для Terraform State

```
┌─────────────────────────────────────┐
│  S3: twin-terraform-state-{id}      │
│  ├── dev/terraform.tfstate          │
│  ├── test/terraform.tfstate         │
│  └── prod/terraform.tfstate         │
└─────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  DynamoDB: twin-terraform-locks     │
│  (предотвращает concurrent apply)   │
└─────────────────────────────────────┘
```

### Инициализация:
```bash
terraform init \
  -backend-config="bucket=twin-terraform-state-123456789" \
  -backend-config="key=${ENV}/terraform.tfstate" \
  -backend-config="dynamodb_table=twin-terraform-locks" \
  -backend-config="encrypt=true"
```

---

## 10. IAM Permissions

### Lambda Execution Role:
- `AWSLambdaBasicExecutionRole` (CloudWatch Logs)
- `AmazonBedrockFullAccess`
- `AmazonS3FullAccess`

### GitHub Actions Role:
- `AWSLambda_FullAccess`
- `AmazonS3FullAccess`
- `AmazonAPIGatewayAdministrator`
- `CloudFrontFullAccess`
- `AmazonBedrockFullAccess`
- `AmazonDynamoDBFullAccess`
- `AWSCertificateManagerFullAccess` (для custom domain)
- `AmazonRoute53FullAccess` (для custom domain)

---

## 11. Команды деплоя

### Локальная разработка:
```bash
# Backend
cd backend && uv run uvicorn server:app --reload

# Frontend
cd frontend && npm run dev
```

### Сборка Lambda:
```bash
cd backend && uv run deploy.py
# Создает lambda-deployment.zip через Docker
```

### Деплой через скрипт:
```bash
./scripts/deploy.sh dev   # или test, prod
```

### Деплой через GitHub Actions:
```bash
git add . && git commit -m "Update" && git push
# Автоматически деплоит в dev
```

---

## 12. Эволюция проекта (Day 1→5)

| День | Что делаем | Результат |
|------|------------|-----------|
| **1** | Локальная разработка | FastAPI + Next.js + JSON память + OpenAI |
| **2** | Ручной AWS деплой | Lambda + S3 + API Gateway + CloudFront |
| **3** | Миграция на Bedrock | OpenAI → AWS Nova (всё внутри AWS) |
| **4** | Terraform IaC | Воспроизводимость, multi-env, workspaces |
| **5** | CI/CD автоматизация | GitHub Actions + OIDC + auto-deploy |

---

## 13. Ключевые идеи

1. **Serverless** - Lambda масштабируется автоматически, платим только за использование
2. **IaC** - вся инфраструктура в коде, версионируется в Git, воспроизводима
3. **OIDC** - безопасная аутентификация GitHub→AWS без долгоживущих ключей
4. **Память** - Twin помнит контекст разговора через S3 JSON файлы
5. **Multi-env** - изолированные среды (dev/test/prod) через Terraform workspaces
6. **Персонализация** - facts.json + summary.txt + style.txt → system prompt
