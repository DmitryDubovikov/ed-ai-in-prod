# Alex Multi-Agent Financial Planner - Детальный Конспект

## Tech Summary

```
┌────────────────────────────────────────────────────────────────┐
│  ALEX - Enterprise Multi-Agent SaaS Financial Planner          │
├────────────────────────────────────────────────────────────────┤
│  Frontend:  Next.js + Clerk Auth → App Runner                  │
│  Backend:   5 Lambda Agents (Python) → SQS orchestration       │
│  AI:        AWS Bedrock Nova Pro (us-west-2)                   │
│  Embeddings: SageMaker Serverless (all-MiniLM-L6-v2, 384-dim)  │
│  Vectors:   S3 Native Vectors (~$30/month)                     │
│  Research:  App Runner + EventBridge (every 2h)                │
│  IaC:       Terraform                                          │
├────────────────────────────────────────────────────────────────┤
│  Agent Flow:                                                   │
│  User → API Gateway → Planner → [Tagger|Reporter|Charter|      │
│  Retirement] (parallel via SQS) → Database → Response          │
├────────────────────────────────────────────────────────────────┤
│  Orchestration: Hub-and-spoke, Planner = coordinator           │
│  Cost:         ~$42-47/month (90% cheaper than alternatives)   │
│  Knowledge:    Researcher autonomously updates S3 Vectors      │
└────────────────────────────────────────────────────────────────┘
```

## Техническая идея простыми словами

**Запрос пользователя проходит такой путь:**

1. Пользователь авторизуется через Clerk (frontend на Next.js)
2. Отправляет запрос на анализ портфеля → API Gateway
3. API Gateway кладёт задачу в SQS очередь
4. **Planner** (Lambda, 300s timeout) — главный оркестратор:
   - Получает задачу из очереди
   - Решает, какие агенты нужны
   - Запускает их параллельно через SQS
5. Специализированные агенты работают параллельно:
   - **Tagger** — классифицирует финансовые инструменты
   - **Reporter** — генерирует текстовый анализ портфеля
   - **Charter** — создаёт графики и визуализации
   - **Retirement** — рассчитывает пенсионные проекции
6. Каждый агент использует AWS Bedrock (Nova Pro) для AI
7. Результаты сохраняются в PostgreSQL
8. Planner собирает всё и возвращает пользователю

**Автономный Researcher (фоновый процесс):**
- EventBridge запускает каждые 2 часа
- App Runner с Researcher-агентом ходит по финансовым сайтам
- Генерирует embeddings через SageMaker (all-MiniLM-L6-v2)
- Сохраняет в S3 Native Vectors
- Другие агенты используют эту knowledge base для контекста

**Почему Hub-and-Spoke:**
- Planner — единственный, кто знает полную картину
- Специализированные агенты сфокусированы на одной задаче
- Параллельное выполнение ускоряет ответ
- SQS обеспечивает надёжную доставку и retry

---

## Продуктовая идея простыми словами

Создаём **AI-помощника для управления инвестиционным портфелем**.

**Что умеет Alex:**
- Анализирует ваш портфель акций/ETF/облигаций
- Классифицирует инструменты (growth vs value, sectors, риск)
- Генерирует отчёты с рекомендациями
- Строит графики распределения
- Рассчитывает, хватит ли на пенсию

**Почему multi-agent:**
- Каждый агент — эксперт в своей области
- Работают параллельно (быстрее)
- Легко добавлять новых агентов
- Изоляция ошибок — сбой одного не ломает всё

**Почему S3 Vectors вместо Pinecone/Weaviate:**
- ~$30/month vs ~$250+/month (90% экономия)
- Native AWS — меньше точек отказа
- Sub-second similarity search
- Простота — это просто S3 + умный формат

**Почему SageMaker Serverless:**
- Embeddings по требованию
- Scale-to-zero (платим только за вычисления)
- ~$1-2/month при 1000 requests/day
- HuggingFace модель без ручной загрузки

---

## Что это?

**Alex (Agentic Learning Equities Explainer)** — enterprise-grade SaaS приложение с multi-agent архитектурой для анализа инвестиционных портфелей. Использует 5 специализированных AI-агентов, работающих параллельно.

---

## 1. Архитектура

```
┌─────────────────────────────────────────────────────────────────────┐
│                          ПОЛЬЗОВАТЕЛЬ                               │
│                               │                                     │
│                               ▼                                     │
│                     ┌─────────────────┐                            │
│                     │   Frontend      │  ← Next.js + Clerk Auth    │
│                     │   (App Runner)  │                            │
│                     └────────┬────────┘                            │
│                              │                                     │
│                              ▼                                     │
│                     ┌─────────────────┐                            │
│                     │  API Gateway    │  ← REST + API Key          │
│                     └────────┬────────┘                            │
│                              │                                     │
│                              ▼                                     │
│                     ┌─────────────────┐                            │
│                     │      SQS        │  ← Job Queue               │
│                     └────────┬────────┘                            │
│                              │                                     │
│                              ▼                                     │
│                     ┌─────────────────┐                            │
│                     │    PLANNER      │  ← Orchestrator (300s)     │
│                     │    Lambda       │                            │
│                     └────────┬────────┘                            │
│                              │                                     │
│         ┌────────────────────┼────────────────────┐               │
│         ▼                    ▼                    ▼               │
│   ┌───────────┐       ┌───────────┐       ┌───────────┐          │
│   │  TAGGER   │       │ REPORTER  │       │  CHARTER  │          │
│   │  Lambda   │       │  Lambda   │       │  Lambda   │          │
│   │  (60s)    │       │  (60s)    │       │  (60s)    │          │
│   └─────┬─────┘       └─────┬─────┘       └─────┬─────┘          │
│         │                   │                   │                 │
│         └───────────────────┼───────────────────┘                 │
│                             ▼                    ┌───────────┐    │
│                     ┌─────────────────┐         │RETIREMENT │    │
│                     │   PostgreSQL    │         │  Lambda   │    │
│                     │   (Database)    │◀────────│  (60s)    │    │
│                     └─────────────────┘         └───────────┘    │
│                                                                   │
│  ════════════════════ BACKGROUND ════════════════════            │
│                                                                   │
│   ┌───────────────┐     ┌───────────────┐     ┌───────────────┐  │
│   │ EventBridge   │────▶│  RESEARCHER   │────▶│   SageMaker   │  │
│   │ (every 2h)    │     │  (App Runner) │     │  Embeddings   │  │
│   └───────────────┘     └───────┬───────┘     └───────────────┘  │
│                                 │                                 │
│                                 ▼                                 │
│                     ┌─────────────────┐     ┌─────────────────┐  │
│                     │   S3 Vectors    │     │  AWS Bedrock    │  │
│                     │  (Knowledge)    │◀───▶│  Nova Pro       │  │
│                     └─────────────────┘     └─────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Структура проекта

```
alex/
├── backend/
│   ├── planner/             # Orchestrator agent
│   │   ├── agent.py
│   │   ├── lambda_handler.py
│   │   └── templates.py
│   ├── tagger/              # Instrument classification
│   │   ├── agent.py
│   │   ├── lambda_handler.py
│   │   └── templates.py
│   ├── reporter/            # Portfolio analysis
│   │   ├── agent.py
│   │   ├── lambda_handler.py
│   │   └── templates.py
│   ├── charter/             # Visualizations
│   │   ├── agent.py
│   │   ├── lambda_handler.py
│   │   └── templates.py
│   ├── retirement/          # Retirement projections
│   │   ├── agent.py
│   │   ├── lambda_handler.py
│   │   └── templates.py
│   ├── researcher/          # Background knowledge updater
│   │   ├── agent.py
│   │   └── ...
│   ├── ingest/              # Data ingestion Lambda
│   ├── scheduler/           # EventBridge trigger Lambda
│   ├── database/            # DB operations
│   ├── api/                 # API handlers
│   ├── deploy_all_lambdas.py
│   ├── watch_agents.py      # Monitoring
│   ├── check_db.py
│   ├── pyproject.toml
│   └── uv.lock
│
├── frontend/
│   ├── pages/               # Next.js pages
│   ├── components/          # React components
│   ├── lib/                 # Utilities
│   ├── styles/
│   ├── next.config.ts
│   └── package.json
│
├── terraform/
│   ├── main.tf              # Core infrastructure
│   ├── lambdas.tf           # Agent Lambdas
│   ├── sagemaker.tf         # Embedding endpoint
│   ├── s3.tf                # Vector storage
│   ├── sqs.tf               # Queues
│   ├── eventbridge.tf       # Scheduler
│   ├── variables.tf
│   └── outputs.tf
│
├── guides/                  # Step-by-step deployment
│   ├── 1_permissions.md
│   ├── 2_sagemaker.md
│   ├── 3_ingest.md
│   ├── 4_researcher.md
│   ├── 5_database.md
│   ├── 6_agents.md
│   ├── 7_frontend.md
│   ├── 8_enterprise.md
│   ├── architecture.md
│   └── agent_architecture.md
│
├── scripts/                 # Deployment automation
├── AGENTS.md               # Agent specifications
├── CLAUDE.md               # Claude integration
├── gameplan.md             # Project plan
├── .env.example
└── test_payload.json
```

---

## 3. Стек технологий

| Слой | Технология | Детали |
|------|------------|--------|
| **Frontend** | Next.js + TypeScript | App Router, Clerk Auth |
| **Auth** | Clerk | Enterprise SSO, user management |
| **API** | API Gateway | REST, API key auth |
| **Orchestration** | SQS + Lambda | Async job processing |
| **Agents** | Python Lambda | 5 специализированных агентов |
| **AI** | AWS Bedrock Nova Pro | `us.amazon.nova-pro-v1:0`, tool calling |
| **Embeddings** | SageMaker Serverless | all-MiniLM-L6-v2, 384-dim |
| **Vectors** | S3 Native Vectors | ~$30/month, sub-second search |
| **Database** | PostgreSQL | User data, cached results |
| **Scheduler** | EventBridge | Research every 2 hours |
| **Research** | App Runner | Long-running Researcher agent |
| **IaC** | Terraform | Full infrastructure |

---

## 4. Агенты

| Agent | Lambda | Timeout | Роль | Tools/Output |
|-------|--------|---------|------|--------------|
| **Planner** | `alex-planner` | 300s | Оркестратор, координирует всех | SQS invoke |
| **Tagger** | `alex-tagger` | 60s | Классификация инструментов | Structured output only |
| **Reporter** | `alex-reporter` | 60s | Генерация текстовых отчётов | DB write tool |
| **Charter** | `alex-charter` | 60s | Создание визуализаций | DB write tool |
| **Retirement** | `alex-retirement` | 60s | Пенсионные расчёты | DB write tool |
| **Researcher** | App Runner | N/A | Сбор market data (2h schedule) | Vector write |

### Agent Communication Flow:
```
User Request → SQS → Planner
                      ├─→ Tagger (structured output)
                      ├─→ Reporter ───┐
                      ├─→ Charter  ───┼─→ Database
                      └─→ Retirement ─┘
```

---

## 5. Ключевые компоненты кода

### 5.1 Agent базовая структура
```python
# backend/reporter/agent.py
from agents import Agent, Runner
from litellm import LiteLLM

agent = Agent(
    name="Portfolio Reporter",
    model="bedrock/us.amazon.nova-pro-v1:0",
    instructions="""You are a financial analyst.
    Generate comprehensive portfolio reports.
    Use the database tool to save results.""",
    tools=[write_to_database]
)

# backend/reporter/lambda_handler.py
def handler(event, context):
    job = json.loads(event["Records"][0]["body"])
    user_id = job["user_id"]
    portfolio = job["portfolio"]

    result = Runner.run(
        agent,
        context=UserContext(user_id=user_id),
        messages=[{"role": "user", "content": portfolio}]
    )

    return {"statusCode": 200, "body": result.output}
```

### 5.2 Planner orchestration
```python
# backend/planner/agent.py
def invoke_agents(job):
    # Параллельный запуск через SQS
    sqs = boto3.client("sqs")

    agents_to_invoke = ["tagger", "reporter", "charter", "retirement"]

    for agent_name in agents_to_invoke:
        sqs.send_message(
            QueueUrl=f"https://sqs.../alex-{agent_name}-queue",
            MessageBody=json.dumps(job)
        )

    # Planner ждёт результаты (polling DB)
    return wait_for_completion(job["job_id"])
```

### 5.3 SageMaker Embeddings
```python
# backend/ingest/embeddings.py
import boto3

def get_embeddings(texts: list[str]) -> list[list[float]]:
    runtime = boto3.client("sagemaker-runtime")

    response = runtime.invoke_endpoint(
        EndpointName="alex-embedding-endpoint",
        ContentType="application/json",
        Body=json.dumps({"inputs": texts})
    )

    # Returns 384-dimensional vectors
    return json.loads(response["Body"].read())
```

### 5.4 S3 Vectors search
```python
# backend/database/vectors.py
def similarity_search(query_embedding: list[float], top_k: int = 5):
    s3 = boto3.client("s3")

    # S3 Native Vectors format
    response = s3.select_object_content(
        Bucket="alex-vectors",
        Key="research/index.parquet",
        Expression=f"""
            SELECT * FROM s3object
            ORDER BY cosine_similarity(embedding, {query_embedding})
            LIMIT {top_k}
        """,
        ...
    )
    return parse_results(response)
```

### 5.5 Tagger (structured output only)
```python
# backend/tagger/agent.py
from pydantic import BaseModel

class InstrumentClassification(BaseModel):
    ticker: str
    asset_class: str  # equity, bond, etf, crypto
    sector: str
    risk_level: str  # low, medium, high
    style: str  # growth, value, blend

# Tagger не использует tools — только structured output
agent = Agent(
    name="Instrument Tagger",
    model="bedrock/us.amazon.nova-pro-v1:0",
    instructions="Classify financial instruments.",
    response_format=InstrumentClassification  # No tools!
)
```

---

## 6. Environment Variables

### Backend (.env):
```bash
# AWS
AWS_REGION=us-east-1
BEDROCK_REGION=us-west-2  # Nova Pro available here

# SageMaker
SAGEMAKER_ENDPOINT=alex-embedding-endpoint

# Database
DATABASE_URL=postgresql://user:pass@host:5432/alex

# SQS
PLANNER_QUEUE_URL=https://sqs.../alex-planner-queue
TAGGER_QUEUE_URL=https://sqs.../alex-tagger-queue
# ... other queues

# S3
VECTORS_BUCKET=alex-vectors
```

### Terraform:
```bash
TF_VAR_aws_region=us-east-1
TF_VAR_bedrock_region=us-west-2
TF_VAR_db_password=...
```

---

## 7. Terraform конфигурация

### 7.1 Lambda Agents
```hcl
# terraform/lambdas.tf
resource "aws_lambda_function" "planner" {
  function_name = "alex-planner"
  role          = aws_iam_role.lambda_exec.arn
  handler       = "lambda_handler.handler"
  runtime       = "python3.12"
  timeout       = 300  # 5 min for orchestrator
  memory_size   = 512

  environment {
    variables = {
      BEDROCK_REGION = "us-west-2"
      DATABASE_URL   = var.database_url
    }
  }
}

resource "aws_lambda_function" "reporter" {
  function_name = "alex-reporter"
  role          = aws_iam_role.lambda_exec.arn
  handler       = "lambda_handler.handler"
  runtime       = "python3.12"
  timeout       = 60  # 1 min for specialized agents
  memory_size   = 256
  # ...
}
```

### 7.2 SageMaker Serverless Embedding
```hcl
# terraform/sagemaker.tf
resource "aws_sagemaker_model" "embedding" {
  name               = "alex-embedding-model"
  execution_role_arn = aws_iam_role.sagemaker.arn

  primary_container {
    image          = "763104351884.dkr.ecr.us-east-1.amazonaws.com/huggingface-pytorch-inference:2.0.0-transformers4.28.1-cpu-py310"
    model_data_url = null  # Downloaded from HuggingFace
    environment = {
      HF_MODEL_ID = "sentence-transformers/all-MiniLM-L6-v2"
    }
  }
}

resource "aws_sagemaker_endpoint_configuration" "embedding" {
  name = "alex-embedding-config"

  production_variants {
    variant_name           = "default"
    model_name             = aws_sagemaker_model.embedding.name
    serverless_config {
      memory_size_in_mb = 3072
      max_concurrency   = 5
    }
  }
}
```

### 7.3 S3 Vectors
```hcl
# terraform/s3.tf
resource "aws_s3_bucket" "vectors" {
  bucket = "alex-vectors-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket_versioning" "vectors" {
  bucket = aws_s3_bucket.vectors.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

### 7.4 EventBridge Scheduler
```hcl
# terraform/eventbridge.tf
resource "aws_scheduler_schedule" "researcher" {
  name       = "alex-researcher-schedule"
  group_name = "default"

  schedule_expression = "rate(2 hours)"

  target {
    arn      = aws_lambda_function.scheduler.arn
    role_arn = aws_iam_role.scheduler.arn
  }

  flexible_time_window {
    mode = "OFF"
  }
}
```

---

## 8. Команды деплоя

### Последовательность из guides/:
```bash
# 1. Permissions (IAM roles)
cd terraform && terraform apply -target=module.iam

# 2. SageMaker (embeddings)
terraform apply -target=aws_sagemaker_endpoint.embedding
# Wait 5-10 min for cold start

# 3. Ingest Lambda (data pipeline)
cd backend/ingest && uv run deploy.py

# 4. Researcher (App Runner)
cd terraform && terraform apply -target=aws_apprunner_service.researcher

# 5. Database (PostgreSQL)
terraform apply -target=aws_rds_instance.main

# 6. Agents (all Lambdas)
cd backend && python deploy_all_lambdas.py
# Packages: 52-72 MB each

# 7. Frontend (App Runner)
cd frontend && npm run build
cd terraform && terraform apply -target=aws_apprunner_service.frontend

# 8. Enterprise (optional: custom domain, monitoring)
terraform apply
```

### Мониторинг:
```bash
# Watch agent execution
cd backend && python watch_agents.py

# Check database
python check_db.py

# View job details
python check_job_details.py --job-id JOB_ID
```

---

## 9. Стоимость инфраструктуры

| Компонент | Стоимость/месяц | Примечания |
|-----------|-----------------|------------|
| S3 Vectors | ~$30 | vs $250+ Pinecone |
| SageMaker Serverless | ~$1-2 | 1000 req/day |
| Lambda (5 agents) | ~$5-10 | Pay per invocation |
| App Runner (Frontend) | ~$5 | Auto-scale |
| EventBridge | ~$0.10 | 12 invocations/day |
| **Total** | **~$42-47** | **90% cheaper** |

---

## 10. Design Decisions

### Почему не OpenAI SDK с tools + structured outputs?
> "This design avoids the tools + structured outputs conflict in the OpenAI Agents SDK."

- LiteLLM (обёртка над Bedrock) имеет ограничение: один агент не может использовать И tools, И structured outputs
- **Решение**: Tagger использует только structured outputs, остальные — только tools

### Почему Planner timeout = 300s?
- Оркестратор ждёт завершения всех агентов
- Polling database каждые несколько секунд
- Worst case: 5 агентов × 60s = 300s

### Почему S3 вместо vector DB?
- Native AWS — меньше зависимостей
- Parquet формат с embeddings
- Sub-second cosine similarity через S3 Select
- Драматическое снижение стоимости (90%)

---

## 11. Ключевые идеи

1. **Hub-and-spoke orchestration** — Planner координирует, агенты специализированы
2. **Parallel execution** — SQS позволяет запускать агентов одновременно
3. **Separation of concerns** — каждый агент делает одну вещь хорошо
4. **S3 Native Vectors** — 90% экономия vs managed vector DBs
5. **SageMaker Serverless** — embeddings on-demand, scale-to-zero
6. **EventBridge + Researcher** — автономное обновление knowledge base
7. **Structured outputs vs Tools** — разделение из-за ограничений LiteLLM
8. **Typed context** — передача user context между агентами через Runner
9. **Graceful degradation** — сбой одного агента не ломает весь pipeline
10. **AWS Bedrock Nova Pro** — высокие rate limits, отличный tool calling
