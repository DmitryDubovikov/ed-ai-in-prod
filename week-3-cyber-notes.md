# Cybersecurity Analyzer - Детальный Конспект

## Tech Summary

```
┌────────────────────────────────────────────────────────────────┐
│  CYBERSECURITY ANALYZER - AI Code Security Scanner             │
├────────────────────────────────────────────────────────────────┤
│  Frontend:  Next.js + React → Docker Container                 │
│  Backend:   FastAPI + MCP Server → Docker Container            │
│  AI:        OpenAI GPT-4 Mini (Security Researcher Agent)      │
│  Security:  Semgrep via MCP (Model Context Protocol)           │
│  Deploy:    Azure Container Apps / GCP Cloud Run               │
│  IaC:       Terraform + Docker                                 │
├────────────────────────────────────────────────────────────────┤
│  Data Flow:                                                    │
│  User → Upload Python code → FastAPI → Agent + Semgrep MCP →   │
│  → SecurityReport (vulnerabilities, fixes, CVSS scores)        │
├────────────────────────────────────────────────────────────────┤
│  MCP:       semgrep-mcp==0.8.1 (tool: semgrep_scan)            │
│  Clouds:    Azure Container Apps, GCP Cloud Run (выбор)        │
│  Cost:      GCP: 2M requests/month free, Azure: pay-per-use    │
└────────────────────────────────────────────────────────────────┘
```

## Техническая идея простыми словами

**Запрос пользователя проходит такой путь:**

1. Пользователь загружает Python-код через веб-интерфейс (Next.js)
2. Фронтенд отправляет POST `/api/analyze` на FastAPI бэкенд
3. FastAPI создаёт AI-агента "Security Researcher" (GPT-4 Mini)
4. Агент подключает MCP-сервер Semgrep как инструмент
5. Semgrep сканирует код статически, находит уязвимости (OWASP, CWE)
6. AI анализирует результаты, добавляет объяснения и рекомендации по исправлению
7. Возвращается структурированный SecurityReport с CVSS-оценками

**Почему MCP (Model Context Protocol):**
- Стандартизированный способ подключения инструментов к AI-агентам
- Semgrep работает как внешний сервис через stdio
- Агент вызывает `semgrep_scan` tool, получает результаты
- Изоляция — Semgrep не знает про AI, AI использует его как инструмент

**Почему Docker + Container Apps/Cloud Run:**
- Один образ работает везде (локально, Azure, GCP)
- Semgrep требует много памяти (≥512MB) — контейнеры это обеспечивают
- Scale-to-zero — платим только за реальные запросы
- Terraform управляет инфраструктурой одинаково для обоих облаков

---

## Продуктовая идея простыми словами

Создаём **AI-инструмент для проверки безопасности кода**.

**Как это работает:**
- Разработчик загружает Python-файл или вставляет код
- Система анализирует код на известные уязвимости (SQL injection, XSS, etc.)
- AI объясняет каждую проблему человеческим языком
- Предлагает конкретные исправления с примерами кода

**Почему это ценно:**
- Semgrep находит паттерны уязвимостей (статический анализ)
- AI добавляет контекст и объяснения (понятно джуниорам)
- CVSS-оценки помогают приоритизировать исправления
- Интегрируется в CI/CD (Docker-образ)

**Почему два облака (Azure + GCP):**
- Учебный проект — показывает, что Terraform + Docker = портируемость
- GCP Cloud Run: щедрый free tier (2M requests/month)
- Azure Container Apps: enterprise-ready, интеграция с Azure AD
- Один код, разные провайдеры

---

## Что это?

**Cybersecurity Analyzer** — веб-приложение, которое использует AI + Semgrep для анализа Python-кода на уязвимости. Возвращает отчёт с описанием проблем, их severity и рекомендациями по исправлению.

---

## 1. Архитектура

```
┌─────────────────────────────────────────────────────────────────────┐
│                          ПОЛЬЗОВАТЕЛЬ                               │
│                               │                                     │
│                               ▼                                     │
│                     ┌─────────────────┐                            │
│                     │   Web Browser   │  ← Upload Python code      │
│                     └────────┬────────┘                            │
│                              │                                     │
│           ┌──────────────────┼──────────────────┐                 │
│           ▼                                     ▼                 │
│   ┌───────────────┐                   ┌─────────────────┐         │
│   │   Frontend    │                   │    Backend      │         │
│   │   Next.js     │  ───POST /api───▶ │    FastAPI      │         │
│   │   Container   │                   │    Container    │         │
│   └───────────────┘                   └────────┬────────┘         │
│                                                │                  │
│                          ┌─────────────────────┼─────────────────┐│
│                          ▼                     ▼                 ││
│                ┌─────────────────┐    ┌─────────────────┐        ││
│                │  OpenAI API     │    │  MCP Server     │        ││
│                │  GPT-4 Mini     │    │  Semgrep        │        ││
│                │  (Agent)        │◀──▶│  (stdio)        │        ││
│                └─────────────────┘    └─────────────────┘        ││
│                          │                                       ││
│                          ▼                                       ││
│                ┌─────────────────┐                               ││
│                │ SecurityReport  │                               ││
│                │ - vulnerabilities│                              ││
│                │ - fixes         │                               ││
│                │ - CVSS scores   │                               ││
│                └─────────────────┘                               ││
└─────────────────────────────────────────────────────────────────────┘

                    DEPLOYMENT OPTIONS:
    ┌─────────────────────┐    ┌─────────────────────┐
    │  Azure Container    │    │  GCP Cloud Run      │
    │  Apps               │    │                     │
    │  - Terraform        │    │  - Terraform        │
    │  - Container Reg.   │    │  - Container Reg.   │
    │  - Auto-scale       │    │  - Scale to zero    │
    └─────────────────────┘    └─────────────────────┘
```

---

## 2. Структура проекта

```
cyber/
├── backend/
│   ├── server.py           # FastAPI приложение + /api/analyze
│   ├── mcp_servers.py      # Конфигурация Semgrep MCP сервера
│   ├── context.py          # Управление контекстом
│   ├── pyproject.toml      # UV зависимости
│   └── .python-version     # Python версия
│
├── frontend/
│   ├── app/                # Next.js App Router
│   ├── components/         # React компоненты
│   └── package.json
│
├── terraform/
│   ├── azure/              # Azure Container Apps конфиг
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── gcp/                # GCP Cloud Run конфиг
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── week3/                  # Учебные материалы
│   ├── day1.part0.md       # Обзор проекта
│   ├── day1.part1.md       # Azure setup
│   ├── day1.part2.md       # Azure deployment
│   ├── day2.part1.md       # GCP setup
│   └── day2.part2.md       # GCP deployment
│
├── Dockerfile              # Multi-stage build
├── .dockerignore
└── .gitignore
```

---

## 3. Стек технологий

| Слой | Технология | Детали |
|------|------------|--------|
| **Frontend** | Next.js + React + TS | Загрузка файлов, отображение отчёта |
| **Backend** | Python + FastAPI | REST API, оркестрация агента |
| **AI Agent** | OpenAI GPT-4 Mini | "Security Researcher" с инструкциями |
| **Security Scan** | Semgrep via MCP | Статический анализ, паттерны уязвимостей |
| **MCP** | semgrep-mcp 0.8.1 | Протокол подключения инструментов |
| **Container** | Docker | Multi-stage build, Linux runtime |
| **Azure** | Container Apps | Managed containers, auto-scale |
| **GCP** | Cloud Run | Serverless containers, scale-to-zero |
| **IaC** | Terraform | Идентичная структура для обоих облаков |
| **Package Mgr** | uv (Python), npm | Современные быстрые менеджеры |

---

## 4. API Endpoints

| Endpoint | Method | Описание |
|----------|--------|----------|
| `/api/analyze` | POST | Анализ кода на уязвимости |
| `/health` | GET | Health check |
| `/network-test` | GET | Проверка связи с Semgrep API |
| `/semgrep-test` | GET | Проверка Semgrep CLI |

### Request/Response модели:

```python
# Request
class AnalyzeRequest(BaseModel):
    code: str  # Python код для анализа

# Response
class SecurityIssue(BaseModel):
    title: str
    description: str
    vulnerable_code: str
    fix: str
    cvss_score: float
    severity: str  # critical, high, medium, low

class SecurityReport(BaseModel):
    summary: str
    issues: List[SecurityIssue]
```

---

## 5. Ключевые компоненты кода

### 5.1 MCP Server конфигурация
```python
# mcp_servers.py
def get_semgrep_server_params():
    return {
        "command": "uvx",
        "args": ["--with", "mcp==1.12.2",
                 "--with", "semgrep-mcp==0.8.1",
                 "semgrep-mcp"],
        "env": {
            "SEMGREP_APP_TOKEN": os.environ.get("SEMGREP_APP_TOKEN"),
            "PYTHONUNBUFFERED": "1"
        }
    }

def create_semgrep_server():
    return MCPServerStdio(
        params=get_semgrep_server_params(),
        client_session_timeout_seconds=120
    )
    # Tool filter: только semgrep_scan
```

### 5.2 AI Agent для анализа
```python
# server.py
@app.post("/api/analyze")
async def analyze(request: AnalyzeRequest):
    # 1. Создаём агента
    agent = Agent(
        name="Security Researcher",
        model="gpt-4o-mini",
        instructions="""You are a security researcher analyzing Python code.
        Use the semgrep_scan tool to find vulnerabilities.
        Explain each issue and provide fixes."""
    )

    # 2. Подключаем Semgrep MCP
    semgrep = create_semgrep_server()

    # 3. Запускаем анализ
    with semgrep:
        result = await Runner.run(
            agent,
            messages=[{"role": "user", "content": request.code}]
        )

    # 4. Форматируем в SecurityReport
    return SecurityReport(
        summary=result.summary,
        issues=parse_issues(result.output)
    )
```

### 5.3 Docker multi-stage build
```dockerfile
# Dockerfile
FROM python:3.12-slim AS builder
RUN pip install uv
COPY backend/ /app/
RUN uv sync

FROM python:3.12-slim AS runtime
COPY --from=builder /app /app
# Semgrep требует много памяти!
ENV SEMGREP_MEMORY_LIMIT=512
EXPOSE 8000
CMD ["uvicorn", "server:app", "--host", "0.0.0.0"]
```

---

## 6. Environment Variables

### Backend:
```bash
# AI Provider
OPENAI_API_KEY=sk-...

# Semgrep (опционально, для private rules)
SEMGREP_APP_TOKEN=...

# Server
HOST=0.0.0.0
PORT=8000
```

### Terraform (Azure):
```bash
# Azure CLI auth
az login

# Variables
ARM_SUBSCRIPTION_ID=...
TF_VAR_resource_group_name=cyber-rg
TF_VAR_location=eastus
```

### Terraform (GCP):
```bash
# GCP CLI auth
gcloud auth login
gcloud config set project PROJECT_ID

# Variables
TF_VAR_project_id=cyber-analyzer
TF_VAR_region=us-central1
```

---

## 7. Terraform конфигурация

### 7.1 Azure Container Apps
```hcl
# terraform/azure/main.tf
resource "azurerm_container_app" "cyber" {
  name                = "cyber-analyzer"
  resource_group_name = var.resource_group_name

  template {
    container {
      name   = "backend"
      image  = "${azurerm_container_registry.acr.login_server}/cyber:latest"
      cpu    = 0.5
      memory = "1Gi"  # Semgrep требует памяти!

      env {
        name  = "OPENAI_API_KEY"
        value = var.openai_api_key
      }
    }
  }

  ingress {
    external_enabled = true
    target_port      = 8000
  }
}
```

### 7.2 GCP Cloud Run
```hcl
# terraform/gcp/main.tf
resource "google_cloud_run_service" "cyber" {
  name     = "cyber-analyzer"
  location = var.region

  template {
    spec {
      containers {
        image = "gcr.io/${var.project_id}/cyber:latest"

        resources {
          limits = {
            cpu    = "1"
            memory = "1Gi"
          }
        }

        env {
          name  = "OPENAI_API_KEY"
          value = var.openai_api_key
        }
      }
    }

    metadata {
      annotations = {
        "autoscaling.knative.dev/minScale" = "0"  # Scale to zero
        "autoscaling.knative.dev/maxScale" = "10"
      }
    }
  }

  traffic {
    percent         = 100
    latest_revision = true
  }
}
```

---

## 8. Команды деплоя

### Локальная разработка:
```bash
# Backend
cd backend && uv run uvicorn server:app --reload

# Frontend
cd frontend && npm run dev

# Docker (полный стек)
docker compose up --build
```

### Azure деплой:
```bash
# 1. Login
az login

# 2. Terraform
cd terraform/azure
terraform init
terraform plan
terraform apply

# 3. Build & Push
az acr build --registry myacr --image cyber:latest .

# 4. Cleanup
terraform destroy
```

### GCP деплой:
```bash
# 1. Login
gcloud auth login
gcloud config set project PROJECT_ID

# 2. Enable APIs
gcloud services enable run.googleapis.com
gcloud services enable containerregistry.googleapis.com

# 3. Terraform
cd terraform/gcp
terraform init
terraform plan
terraform apply  # ~5-10 min

# 4. Get URL
terraform output service_url

# 5. Cleanup
terraform destroy
```

---

## 9. Эволюция проекта (Day 1→2)

| День | Что делаем | Результат |
|------|------------|-----------|
| **1 (part 0)** | Обзор архитектуры | Понимание MCP + Semgrep |
| **1 (part 1)** | Azure setup | Resource group, CLI, budget |
| **1 (part 2)** | Azure deploy | Container Apps, Terraform |
| **2 (part 1)** | GCP setup | Project, billing, APIs |
| **2 (part 2)** | GCP deploy | Cloud Run, scale-to-zero |

---

## 10. Сравнение Azure vs GCP

| Аспект | Azure Container Apps | GCP Cloud Run |
|--------|---------------------|---------------|
| **Free tier** | 180K vCPU-sec/month | 2M requests/month |
| **Scale to zero** | Да | Да |
| **Min instances** | 0 | 0 |
| **Cold start** | ~2-5 sec | ~1-3 sec |
| **Memory** | До 4 GB | До 32 GB |
| **Terraform** | azurerm provider | google provider |
| **Registry** | ACR | GCR |
| **Auth** | Azure AD, managed identity | IAM, service accounts |

---

## 11. Ключевые идеи

1. **MCP (Model Context Protocol)** — стандарт подключения инструментов к AI, Semgrep работает как MCP-сервер через stdio
2. **Container portability** — один Docker-образ работает на Azure, GCP, локально
3. **Scale-to-zero** — Cloud Run/Container Apps не потребляют ресурсы в простое
4. **Terraform IaC** — одинаковая структура для разных облаков, воспроизводимость
5. **AI + Static Analysis** — Semgrep находит паттерны, AI объясняет и предлагает фиксы
6. **CVSS scoring** — стандартные оценки severity для приоритизации
7. **Memory requirements** — Semgrep требует ≥512MB RAM, важно для контейнеров
