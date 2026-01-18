---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
status: 'complete'
completedAt: '2026-01-16'
inputDocuments:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/product-brief-gto-agile-tooling-portal-specs-2026-01-15.md
  - _bmad-output/planning-artifacts/prd-validation-report.md
  - _bmad-output/planning-artifacI already went through create-architecturets/prd-validation-report-2026-01-16.md
  - docs/frontend/index.md
  - docs/frontend/project-overview.md
  - docs/frontend/architecture.md
  - docs/frontend/source-tree-analysis.md
  - docs/frontend/component-inventory.md
  - docs/frontend/state-management.md
  - docs/frontend/api-contracts.md
  - docs/frontend/development-guide.md
workflowType: 'architecture'
project_name: 'gto-agile-tooling-portal-specs'
user_name: 'Kemie'
date: '2026-01-16'
architecturalDirection: 'backend-driven'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

---

## Project Context Analysis

### Requirements Overview

**Functional Requirements (16 FRs):**

| Category | Count | Architectural Implication |
|----------|-------|---------------------------|
| AI Classification & Routing | 4 | Backend AI endpoint with confidence thresholds, fallback to clarifying questions |
| User Interface | 4 | API-populated dropdowns, real-time Results Panel updates, input validation |
| Auto-Resolution | 3 | Sequential diagnostic checks with timeout handling, KB search integration |
| ServiceNow Integration | 3 | Ticket creation with enriched context, email fallback on failure |
| Administration | 2 | Local logging, flow definition management |

**Non-Functional Requirements (13 NFRs):**

| Category | Key Constraints |
|----------|-----------------|
| Performance | 6s API timeout, 3s page load, 500ms UI response |
| Availability | 99.5% uptime, 99% ServiceNow success rate |
| Security | Azure AD SSO (post-MVP), session tokens, no PII in client storage |
| Accessibility | WCAG 2.1 Level AA |
| Browser Support | Chrome and Edge only |
| Scalability | 20 concurrent users |

**Scale & Complexity:**

- Primary domain: Full-stack web (React frontend + Python backend + integrations)
- Complexity level: Medium
- Estimated architectural components: 6-8 (API gateway, AI service, tool adapters, ServiceNow adapter, auth, frontend)

### Technical Constraints & Dependencies

**Hard Constraints:**
- ServiceNow is the ticket system — no alternatives
- Tool APIs (Jira Cloud, Jira Align, Confluence, Miro) are fixed external dependencies
- Azure AD is the enterprise identity provider
- LocalStorage only — no database, no server-side sessions
- Chrome and Edge browsers only

**Decisions Made:**
- Full Backend-Driven architecture from Day 1
- Backend stateless — frontend persists session state in LocalStorage
- Flow logic lives entirely in backend
- Frontend becomes thin render layer

### Cross-Cutting Concerns Identified

| Concern | Scope | Notes |
|---------|-------|-------|
| Error Handling | All layers | Graceful degradation, email fallback, retry with backoff |
| Timeout Management | Backend | 6s per check, non-blocking continuation |
| Session Context | Frontend (LocalStorage) | Backend stateless — receives context with each request |
| Authentication | Post-MVP | Azure AD SSO integration |
| AI Confidence Routing | Backend | 80% threshold, clarification flows below threshold |
| Observability | Backend | Local logging for MVP, structured for future monitoring |

### First Principles Analysis

**Assumptions Stripped Away:**

| Assumption | Fundamental Truth |
|------------|-------------------|
| Frontend needs Flow State Machine | Frontend only needs to render what backend returns |
| Zod must validate on frontend | Backend is authoritative; frontend can trust typed responses |
| 30+ flow definitions in frontend | Flow logic can live entirely in backend |
| Frontend orchestrates conversation | Backend drives conversation; frontend is render engine |

**Architectural Direction: Backend-Driven**

| Aspect | Decision |
|--------|----------|
| Flow logic location | Backend only — frontend has zero flow definitions |
| Validation | Backend only — types via OpenAPI codegen |
| State machine | None — backend determines next step from context |
| Frontend role | Thin render layer — displays what backend returns |
| Session persistence | LocalStorage — backend is stateless |

### State Management Model

| Layer | Responsibility | Stores |
|-------|----------------|--------|
| **Frontend (LocalStorage)** | Persists session state | sessionId, tool, collectedAnswers, currentStep |
| **Backend (Stateless)** | Owns flow logic, returns next step | Nothing — receives context with each request |

### API Contract (Core Session Endpoints)

| Endpoint | Request | Response |
|----------|---------|----------|
| `POST /api/session/start` | `{ tool? }` | `{ sessionId, message, input, progress }` |
| `POST /api/session/respond` | `{ sessionId, tool, answers, latestAnswer }` | `{ message, input?, progress, results[], complete? }` |
| `POST /api/session/restore` | `{ sessionId, tool, answers, currentStep }` | `{ message, input?, progress, results[] }` |
| `GET /api/options/{type}` | query params | Dropdown options |

### Frontend Impact

**What Gets Deleted:**
- `src/data/jira/`, `src/data/align/`, `src/data/confluence/`, `src/data/miro/` (all flow definitions)
- `src/data/flows.ts` (flow aggregator)
- `src/lib/validators.ts` (Zod schemas — replaced by codegen)
- Flow traversal logic in `conversationStore`
- `useChatActions` flow execution logic

**What Stays:**
- All React components (ChatPanel, MessageBubble, ResultsPanel, etc.)
- TanStack Query hooks (modified to call real endpoints)
- TanStack Router
- Tailwind + Radix UI styling
- Zustand (simplified to session state only)

**Simplified Frontend Flow:**
```
1. Call /session/start → render message + input
2. User answers → POST /session/{id}/respond
3. Render response → repeat until complete=true
4. Display results panel from response.results[]
```

### Page Refresh Recovery

```
1. User refreshes page
2. Frontend reads LocalStorage → { sessionId, tool, answers, currentStep }
3. POST /api/session/restore with that state
4. Backend returns correct message + input for currentStep
5. Frontend renders — user continues where they left off
```

---

## Starter Template Evaluation

### Primary Technology Domain

**Backend API** — Python FastAPI deployed on AWS Lambda (local development for MVP)

### Existing Infrastructure

| Component | Status |
|-----------|--------|
| Frontend | Exists — React 19 + TypeScript + Vite (brownfield) |
| Backend | Greenfield — to be scaffolded |
| Specs repo | Exists — git submodule in backend repo |

**Backend repo location:** `/home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-backend`

### Starter Options Considered

| Option | Description | Verdict |
|--------|-------------|---------|
| Official Full Stack Template | PostgreSQL, SQLModel, JWT, Docker | Rejected — database infrastructure not needed |
| fastapi-microservice-template | Serverless Framework + Mangum | Rejected — includes unnecessary complexity |
| **Minimal Custom Setup** | FastAPI + Mangum + Pydantic + aioboto3 | **Selected** — exactly what's needed |

### Selected Approach: Minimal Custom Setup

**Rationale:**
- Stateless backend requires no database tooling
- Local development for MVP — deployment handled separately by existing team process
- Async-first approach enables parallel diagnostic checks
- Simpler codebase = easier to maintain and understand

### Core Stack (January 2026 Versions)

| Component | Package | Version | Purpose |
|-----------|---------|---------|---------|
| Framework | fastapi | 0.128.0 | Web framework |
| Lambda Adapter | mangum | 0.20.0 | AWS Lambda ASGI adapter |
| Validation | pydantic | 2.12.5 | Request/response models |
| Config | pydantic-settings | 2.7.0 | Environment configuration |
| HTTP Client | httpx | 0.28.1 | Async HTTP for Tool APIs + ServiceNow |
| AWS SDK | aioboto3 | 13.3.0 | Async Bedrock calls |

### AI Provider

**Amazon Bedrock + Claude Opus 4**

```python
import aioboto3

session = aioboto3.Session()
async with session.client('bedrock-runtime', region_name='us-east-1') as client:
    response = await client.converse(
        modelId='anthropic.claude-opus-4-20250514-v1:0',
        messages=[{'role': 'user', 'content': [{'text': prompt}]}],
        inferenceConfig={'maxTokens': 1024, 'temperature': 0.7}
    )
```

### Async Architecture Decision

**Decision: Full async with `aioboto3` + `httpx`**

| Consideration | Decision | Rationale |
|---------------|----------|-----------|
| AWS SDK | `aioboto3` (async) | Doesn't block FastAPI event loop |
| HTTP calls | `httpx` (async) | Already async, matches FastAPI nature |
| Diagnostic checks | `asyncio.gather()` | Parallel execution = faster response |

**Why async over sync:**
1. Parallel diagnostic checks (permissions, access, license) run simultaneously instead of sequentially
2. FastAPI is async-native — sync calls block the event loop
3. With 6s timeout per check, parallel = 6s max vs sequential = 18s max

### Project Structure

```
gto-agile-tooling-portal-backend/
├── spec/                        # Git submodule (existing)
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app + Mangum handler
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py              # Dependency injection
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── session.py       # /session/start, /respond, /restore
│   │       └── options.py       # /options/{type}
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py            # Settings from env vars
│   │   ├── flow_engine.py       # Flow state logic (core, not service)
│   │   └── flows/
│   │       └── definitions/     # Flow definitions (Python dataclasses)
│   ├── schemas/                 # Pydantic request/response models
│   │   ├── __init__.py
│   │   ├── session.py
│   │   └── options.py
│   └── services/
│       ├── __init__.py
│       ├── bedrock.py           # AI classification (aioboto3)
│       ├── servicenow.py        # Ticket creation (httpx)
│       ├── diagnostics.py       # Parallel diagnostic checks
│       └── tools/               # Tool API adapters (httpx)
│           ├── __init__.py
│           ├── jira.py
│           ├── jira_align.py
│           ├── confluence.py
│           └── miro.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # Async fixtures, Bedrock mocks
│   ├── fixtures/                # Sample API responses
│   └── test_session.py
├── requirements.txt
├── requirements-dev.txt
├── pyproject.toml
└── .python-version              # 3.12
```

### Dependencies

**requirements.txt:**
```
fastapi==0.128.0
mangum==0.20.0
pydantic==2.12.5
pydantic-settings==2.7.0
httpx==0.28.1
aioboto3==13.3.0
```

**requirements-dev.txt:**
```
-r requirements.txt
uvicorn[standard]==0.34.0
pytest==8.3.4
pytest-asyncio==0.25.2
pytest-httpx==0.35.0
pytest-mock==3.14.0
ruff==0.9.3
boto3-stubs[bedrock-runtime]==1.42.28
```

### Local Development

```bash
# Run locally (no Lambda wrapper needed for dev)
uvicorn app.main:app --reload --port 8000
```

**app/main.py pattern:**
```python
from fastapi import FastAPI
from mangum import Mangum

app = FastAPI(title="GTO Agile Tooling Portal API")

# Include routers...

# Lambda handler — only used when deployed
handler = Mangum(app, lifespan="off")
```

### Testing Strategy

**Test pyramid for Bedrock:**
- Unit tests: Prompt construction, response parsing (no mocks needed)
- Integration tests: Mocked `aioboto3` client
- Smoke tests: Real Bedrock calls (opt-in, expensive)

**Pytest markers:**
```python
# pyproject.toml
[tool.pytest.ini_options]
markers = [
    "bedrock_real: marks tests that call real Bedrock API"
]
asyncio_mode = "auto"
```

**Run commands:**
```bash
# Fast tests (mocked) — default
pytest -m "not bedrock_real"

# Include real Bedrock tests
RUN_REAL_BEDROCK_TESTS=1 pytest
```

---

## Core Architectural Decisions

### Decision Priority Summary

**Critical Decisions (Made):**
- Flow definitions format → Pydantic models
- API response contract → SessionResponse, InputSpec, ResultItem
- Error handling → Auto-escalate to ticket, no retry prompts
- Progress pattern → Client-side progressive display (MVP), Lambda streaming (future)

**Important Decisions (Made):**
- OpenAPI codegen → orval (spike before committing)
- Logging → structlog
- Environment config → pydantic-settings
- Results ordering → Sort by predefined order, not completion order

**Deferred (Post-MVP):**
- Rate limiting
- Azure AD integration details
- Monitoring/observability infrastructure
- Lambda response streaming
- Silent retry for transient errors

---

### Data Architecture

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Database | None | Backend stateless, session state in LocalStorage |
| Flow definitions | Pydantic models | Type safety, IDE support, validation at load time |
| Caching | TanStack Query (frontend) | Dropdown options cached client-side per existing pattern |

**Flow definition structure:**
```python
# app/core/flows/definitions/base.py
from pydantic import BaseModel
from typing import Literal

class InputSpec(BaseModel):
    id: str
    type: Literal["text", "select", "multi-select", "user-search", "radio"]
    label: str
    placeholder: str | None = None
    options: list[OptionItem] | None = None
    required: bool = True

class Step(BaseModel):
    id: str
    message: str
    input: InputSpec | None = None
    next_step: str | None = None
    action: ActionSpec | None = None
    conditions: list[Condition] | None = None

class FlowDefinition(BaseModel):
    id: str
    tool: str
    issue_type: str
    steps: list[Step]
    ticket_template: TicketTemplate
```

---

### API & Communication Patterns

**Response Contract:**

```python
class SessionResponse(BaseModel):
    session_id: str
    message: str
    input: InputSpec | None
    progress: ProgressInfo
    results: list[ResultItem]
    complete: bool
    ticket: TicketInfo | None

class ProgressInfo(BaseModel):
    current_step: int
    total_steps: int
    step_id: str

class ResultItem(BaseModel):
    id: str
    type: Literal["selection", "api-call", "action", "ticket", "next-step", "error"]
    description: str
    status: Literal["pending", "in-progress", "completed", "failed"] | None
    details: str | None = None
    timestamp: datetime
```

**Results Ordering:**

Parallel checks complete in unpredictable order. Sort before returning:

```python
CHECK_ORDER = ["permissions", "license", "access", "project"]

results = await asyncio.gather(*checks, return_exceptions=True)
results_sorted = sorted(
    [r for r in results if not isinstance(r, Exception)],
    key=lambda r: CHECK_ORDER.index(r.id) if r.id in CHECK_ORDER else 999
)
```

**Progress Pattern:**

| Scope | Pattern |
|-------|---------|
| MVP (Local) | Client-side progressive display — backend returns all results, frontend animates sequentially |
| Future (Lambda) | Lambda response streaming — results stream as they complete |

**Error Handling:**

```python
class ErrorResponse(BaseModel):
    error: str
    code: str
    details: dict | None = None
    ticket: TicketInfo | None      # Auto-created on error
    fallback_action: str | None    # "email_support" if ticket creation failed
```

| Error Code | Trigger | Action |
|------------|---------|--------|
| `BEDROCK_ERROR` | AI classification failed | Auto-create ticket with error context |
| `SERVICENOW_ERROR` | Ticket creation failed | Email fallback (FR-14) |
| `TOOL_API_ERROR` | Jira/Confluence/Miro failed | Auto-create ticket |
| `INTERNAL_ERROR` | Unexpected error | Auto-create ticket with sanitized stack trace |

**No retry prompts** — errors escalate directly to support ticket. If infrastructure is down, that's a larger operational issue.

---

### Frontend Architecture

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Type generation | orval | Generates TypeScript types + TanStack Query hooks from OpenAPI |
| State management | Zustand (simplified) | Session state only — no flow logic |
| API client | Generated by orval | Typed, consistent with backend contract |

**Codegen command:**
```bash
npx orval --input http://localhost:8000/openapi.json --output src/api/generated
```

**Action Item:** Spike orval with existing frontend before fully committing. Verify generated hooks integrate with existing Zustand stores and don't conflict with current patterns.

---

### Infrastructure & Observability

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Logging | structlog | Structured JSON, context binding, CloudWatch-ready |
| Configuration | pydantic-settings | Type-safe, .env support, environment variables |
| Local dev server | uvicorn | FastAPI standard, hot reload |

**Logging pattern:**
```python
import structlog

logger = structlog.get_logger()

# Bind session context at request start
structlog.contextvars.bind_contextvars(session_id=session_id)

# All subsequent logs include session_id
logger.info("checking_permissions", tool="jira", user="john@...")
# Output: {"event": "checking_permissions", "tool": "jira", "session_id": "abc123", ...}
```

**Configuration pattern:**
```python
# app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
    )

    # App
    app_name: str = "GTO Agile Tooling Portal API"
    debug: bool = False

    # AWS / Bedrock
    aws_region: str = "us-east-1"
    bedrock_model_id: str = "anthropic.claude-opus-4-20250514-v1:0"

    # External Services
    servicenow_url: str
    servicenow_api_user: str
    servicenow_api_key: str

    # Tool APIs
    jira_cloud_url: str
    jira_api_token: str
    confluence_url: str
    confluence_api_token: str
    miro_api_token: str

    # Timeouts
    api_timeout_seconds: int = 6
    bedrock_timeout_seconds: int = 10

settings = Settings()
```

---

### Accepted Constraints

Decisions reviewed via Critical Perspective challenge:

| Constraint | Accepted? | Rationale |
|------------|-----------|-----------|
| Backend flow rebuild effort | Yes | Cleaner long-term architecture |
| LocalStorage browser-switch limitation | Yes | Reasonable constraint for internal tool |
| No silent retry on errors | Yes | Infrastructure down = bigger problems, future MVP |
| orval integration | Spike first | Verify compatibility before committing |

---

### Decision Impact Analysis

**Implementation Sequence:**
1. Environment config (`app/core/config.py`)
2. Pydantic schemas (`app/schemas/`)
3. Flow definitions (`app/core/flows/definitions/`)
4. Core session endpoints (`app/api/routes/session.py`)
5. Service integrations (Bedrock, ServiceNow, Tools)
6. Error handling with auto-ticket creation
7. Frontend orval spike and integration

**Cross-Component Dependencies:**

| Decision | Affects |
|----------|---------|
| Pydantic response schemas | Frontend codegen, all endpoints |
| Error → auto-ticket | ServiceNow service must be available for any error path |
| structlog context | All services bind session_id at request start |
| orval codegen | Frontend build process, CI pipeline |
| Results ordering | Diagnostics service, response serialization |

---

## Implementation Patterns & Consistency Rules

### Pattern Summary

| Category | Decision |
|----------|----------|
| API field naming | Auto-convert `snake_case` → `camelCase` via Pydantic `alias_generator` |
| Test location | Separate `tests/` folder mirroring `app/` structure |
| Import style | Relative imports within `app/` package |
| Type hints | Explicit `| None` for nullable types (Python 3.12 style) |
| Async usage | `async def` only when function contains `await` |
| Service instantiation | FastAPI Dependency Injection with `@lru_cache` |
| Error handling | FastAPI Exception Handlers with auto-ticket creation |

---

### Naming Patterns

**Python Code (Backend):**
```python
# Variables, functions, methods: snake_case
user_id = "abc123"
def get_user_by_email(email: str) -> User | None:

# Classes: PascalCase
class BedrockClassifier:
class SessionResponse:

# Constants: UPPER_SNAKE_CASE
API_TIMEOUT_SECONDS = 6
CHECK_ORDER = ["permissions", "license", "access"]

# Private methods/attributes: leading underscore
def _parse_response(self, data: dict) -> Classification:
```

**API JSON Serialization (Auto-converted via Base Class):**
```python
# app/schemas/base.py
from pydantic import BaseModel, ConfigDict
from pydantic.alias_generators import to_camel

class CamelModel(BaseModel):
    """Base model for all API responses — auto-converts to camelCase."""
    model_config = ConfigDict(
        alias_generator=to_camel,
        populate_by_name=True,
    )

# All response models inherit from CamelModel
class SessionResponse(CamelModel):
    session_id: str      # Python: snake_case
    current_step: int    # JSON output: "sessionId", "currentStep"

class ErrorResponse(CamelModel):
    error: str
    code: str
    # ...
```

**File Naming:**
```
app/services/bedrock.py          # lowercase, snake_case
app/services/service_now.py      # multi-word: snake_case
app/api/routes/session.py        # feature name
tests/services/test_bedrock.py   # test_ prefix
```

---

### Structure Patterns

**Test Organization:**
```
tests/
├── __init__.py
├── conftest.py                  # Shared fixtures
├── fixtures/                    # Sample response data
│   ├── bedrock_responses.py
│   └── servicenow_responses.py
├── api/
│   └── routes/
│       ├── test_session.py      # Mirrors app/api/routes/session.py
│       └── test_options.py
├── services/
│   ├── test_bedrock.py
│   ├── test_servicenow.py
│   └── test_diagnostics.py
└── core/
    └── test_flow_engine.py
```

**Import Style:**
```python
# Within app/ package: relative imports
from ..services.bedrock import BedrockClassifier
from ..core.config import settings
from .deps import get_bedrock_service

# External packages: absolute imports
from fastapi import APIRouter, Depends
from pydantic import BaseModel
```

**Relative Import Gotcha:**
When running scripts directly, relative imports break. Always use module syntax:
```bash
# WRONG: Relative imports will fail
python app/scripts/seed_data.py

# CORRECT: Run as module
python -m app.scripts.seed_data
```

---

### Async Patterns

```python
# YES: Function awaits something
async def classify_intent(self, text: str) -> Classification:
    response = await self.client.converse(...)  # I/O operation
    return self._parse(response)

# YES: Route handler (FastAPI convention)
@router.post("/session/start")
async def start_session(request: SessionStartRequest) -> SessionResponse:
    ...

# NO: Pure logic, no I/O
def _parse(self, response: dict) -> Classification:
    return Classification(
        issue_type=response["output"]["message"]["content"][0]["text"]
    )

# NO: Pydantic validators
@field_validator("email")
@classmethod
def validate_email(cls, v: str) -> str:
    if "@" not in v:
        raise ValueError("Invalid email")
    return v
```

---

### Dependency Injection Patterns

**Service Registration:**
```python
# app/api/deps.py
from functools import lru_cache
from ..services.bedrock import BedrockClassifier
from ..services.servicenow import ServiceNowClient
from ..services.diagnostics import DiagnosticsService
from ..core.config import settings

@lru_cache
def get_bedrock_service() -> BedrockClassifier:
    return BedrockClassifier(
        region=settings.aws_region,
        model_id=settings.bedrock_model_id,
    )

@lru_cache
def get_servicenow_client() -> ServiceNowClient:
    return ServiceNowClient(
        url=settings.servicenow_url,
        user=settings.servicenow_api_user,
        key=settings.servicenow_api_key,
    )

def get_diagnostics_service(
    bedrock: BedrockClassifier = Depends(get_bedrock_service),
) -> DiagnosticsService:
    return DiagnosticsService(bedrock=bedrock)
```

**Usage in Routes:**
```python
# app/api/routes/session.py
from fastapi import APIRouter, Depends
from ..deps import get_bedrock_service, get_diagnostics_service

router = APIRouter(prefix="/session", tags=["session"])

@router.post("/respond")
async def respond(
    request: SessionRespondRequest,
    bedrock: BedrockClassifier = Depends(get_bedrock_service),
    diagnostics: DiagnosticsService = Depends(get_diagnostics_service),
) -> SessionResponse:
    ...
```

**Testing with DI Overrides:**
```python
# tests/api/routes/test_session.py
from fastapi.testclient import TestClient
from app.main import app
from app.api.deps import get_bedrock_service

def test_respond_classifies_intent(mock_bedrock_service):
    app.dependency_overrides[get_bedrock_service] = lambda: mock_bedrock_service

    client = TestClient(app)
    response = client.post("/session/respond", json={...})

    assert response.status_code == 200
    app.dependency_overrides.clear()
```

---

### Error Handling Patterns

**Exception Hierarchy:**
```python
# app/core/exceptions.py
class AppError(Exception):
    """Base exception for all application errors."""
    def __init__(self, message: str, code: str, details: dict | None = None):
        self.message = message
        self.code = code
        self.details = details or {}
        super().__init__(message)

class BedrockError(AppError):
    """AI classification failures."""
    pass

class ServiceNowError(AppError):
    """Ticket creation failures."""
    pass

class ToolAPIError(AppError):
    """Jira/Confluence/Miro API failures."""
    pass
```

**Global Exception Handler:**
```python
# app/core/error_handlers.py
from fastapi import Request
from fastapi.responses import JSONResponse
from .exceptions import AppError, ServiceNowError
from ..api.deps import get_servicenow_client
from ..schemas.errors import ErrorResponse

async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    """Global handler for all AppError subclasses — auto-creates tickets."""
    servicenow = get_servicenow_client()

    try:
        ticket = await servicenow.create_ticket(
            summary=f"Error: {exc.code}",
            description=f"{exc.message}\n\nDetails: {exc.details}",
            context=getattr(request.state, "session_context", {}),
        )
        return JSONResponse(
            status_code=500,
            content=ErrorResponse(
                error=exc.message,
                code=exc.code,
                details=exc.details,
                ticket=ticket,
                fallback_action=None,
            ).model_dump(by_alias=True),
        )
    except ServiceNowError:
        return JSONResponse(
            status_code=500,
            content=ErrorResponse(
                error=exc.message,
                code=exc.code,
                details=exc.details,
                ticket=None,
                fallback_action="email_support",
            ).model_dump(by_alias=True),
        )
```

**Registration:**
```python
# app/main.py
from fastapi import FastAPI
from .core.exceptions import AppError
from .core.error_handlers import app_error_handler

app = FastAPI(title="GTO Agile Tooling Portal API")

# Register global exception handler
app.add_exception_handler(AppError, app_error_handler)
```

**Clean Routes (No Try/Except):**
```python
# app/api/routes/session.py
@router.post("/respond")
async def respond(
    request: SessionRespondRequest,
    bedrock: BedrockClassifier = Depends(get_bedrock_service),
    diagnostics: DiagnosticsService = Depends(get_diagnostics_service),
) -> SessionResponse:
    # Just raise exceptions — global handler does the rest
    classification = await bedrock.classify_intent(request.user_input)
    results = await diagnostics.run_checks(classification)
    return build_response(classification, results)
```

---

### Enforcement Guidelines

**All AI Agents MUST:**

1. Use Pydantic `alias_generator=to_camel` on all API response models
2. Place tests in `tests/` folder mirroring `app/` structure
3. Use relative imports within `app/` package
4. Use `X | None` syntax (not `Optional[X]`) for nullable types
5. Only use `async def` when function contains `await`
6. Register services via FastAPI `Depends()` with `@lru_cache`
7. Raise typed `AppError` subclasses — never return error responses manually
8. Let global exception handler create tickets

**Anti-Patterns to Avoid:**

```python
# BAD: snake_case in JSON output (missing alias_generator)
class SessionResponse(BaseModel):
    session_id: str  # JSON will have "session_id" instead of "sessionId"

# BAD: Absolute imports within app/
from app.services.bedrock import BedrockClassifier  # Use relative

# BAD: Optional instead of | None
from typing import Optional
def get_user() -> Optional[User]:  # Use User | None

# BAD: async for pure logic
async def _parse(self, data: dict) -> Result:  # No await = don't use async

# BAD: Global service instances
bedrock_service = BedrockClassifier()  # Use Depends() instead

# BAD: Try/except in routes for error handling
@router.post("/respond")
async def respond(...):
    try:
        ...
    except Exception as e:
        return ErrorResponse(...)  # Let global handler do this
```

---

### Linter Configuration (ruff)

Enforce patterns automatically via `pyproject.toml`:

```toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = [
    "E",     # pycodestyle errors
    "F",     # pyflakes
    "I",     # isort (import sorting)
    "UP",    # pyupgrade (Python 3.12 syntax)
    "B",     # flake8-bugbear
    "ASYNC", # flake8-async (catches sync/async misuse)
]

[tool.ruff.lint.isort]
known-first-party = ["app"]
```

**Pre-commit hook:**
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.6
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

---

### Known Limitations (MVP)

Accepted trade-offs for MVP simplicity:

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| Error handler bypasses DI | `app_error_handler` calls `get_servicenow_client()` directly instead of receiving via `Depends()` | Test via integration tests; refactor if unit test isolation needed later |
| `@lru_cache` in Lambda | Each cold start creates new service instances (cache is per-process) | Acceptable — instances are lightweight; true connection pooling needs Lambda extensions |
| LocalStorage browser-switch | Session lost if user switches browsers | Document limitation; acceptable for internal tool |

**Error Handler DI Rationale:**

Exception handlers in FastAPI run outside the normal dependency injection flow. Options:
1. **Accept it (MVP):** Call service factory directly, test via integration tests
2. **Future refactor:** Store service in `request.state` via middleware, access in handler

Chose option 1 — keeps error handling simple, integration tests provide coverage.

---

## Project Structure & Boundaries

### Requirements Mapping

**FR Categories → Backend Components:**

| FR Category | Component Location | Files |
|-------------|-------------------|-------|
| **FR-01 to FR-04: AI Classification & Routing** | `app/services/bedrock.py`, `app/core/flow_engine.py` | Bedrock classifier, flow router |
| **FR-05 to FR-08: User Interface Support** | `app/api/routes/options.py`, `app/schemas/session.py` | Dropdown endpoints, response models |
| **FR-09 to FR-11: Auto-Resolution** | `app/services/diagnostics.py`, `app/services/tools/` | Parallel checks, tool APIs |
| **FR-12 to FR-14: ServiceNow Integration** | `app/services/servicenow.py`, `app/schemas/ticket.py` | Ticket creation, fallback handling |
| **FR-15 to FR-16: Administration** | `app/core/config.py`, logging via structlog | Config management, debugging |

**Cross-Cutting Concerns:**

| Concern | Location | Notes |
|---------|----------|-------|
| Error handling | `app/core/exceptions.py`, `app/core/error_handlers.py` | Auto-ticket on error |
| Configuration | `app/core/config.py` | pydantic-settings |
| Logging | All services via `structlog.get_logger()` | JSON structured logs |
| Response serialization | `app/schemas/base.py` | CamelModel base class |

---

### Complete Project Directory Structure

**Backend Repository (`gto-agile-tooling-portal-backend`):**

```
gto-agile-tooling-portal-backend/
├── README.md
├── pyproject.toml                    # ruff, pytest config
├── requirements.txt                  # Production dependencies
├── requirements-dev.txt              # Test/dev dependencies
├── .env.example                      # Template for local setup
├── .gitignore
├── .gitmodules                       # spec submodule reference
├── .pre-commit-config.yaml           # ruff hooks
│
├── spec/                             # Git submodule (specs repo)
│   └── ...                           # PRD, architecture, etc.
│
├── app/
│   ├── __init__.py
│   ├── main.py                       # FastAPI app + Mangum handler
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py                   # Dependency injection factories
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── session.py            # POST /session/start, /session/respond
│   │       ├── options.py            # GET /options/jira/projects, etc.
│   │       └── health.py             # GET /health
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py                 # pydantic-settings Settings class
│   │   ├── flow_engine.py            # Flow state machine, step routing
│   │   ├── exceptions.py             # AppError, BedrockError, etc.
│   │   ├── error_handlers.py         # Global exception → ticket handler
│   │   └── flows/
│   │       ├── __init__.py
│   │       ├── loader.py             # Load definitions from JSON/YAML
│   │       └── definitions/
│   │           ├── __init__.py
│   │           ├── jira/
│   │           │   ├── access.py
│   │           │   ├── permissions.py
│   │           │   ├── new_project.py
│   │           │   └── ...           # ~8 Jira flows
│   │           ├── align/
│   │           │   ├── access.py
│   │           │   ├── add_update_user.py
│   │           │   └── ...           # ~6 Align flows
│   │           ├── confluence/
│   │           │   ├── access.py
│   │           │   ├── permissions.py
│   │           │   └── ...           # ~8 Confluence flows
│   │           └── miro/
│   │               ├── access.py
│   │               ├── team_permissions.py
│   │               └── ...           # ~8 Miro flows
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── base.py                   # CamelModel base class
│   │   ├── session.py                # SessionResponse, SessionStartRequest
│   │   ├── flow.py                   # FlowDefinition, Step, InputSpec
│   │   ├── options.py                # Project, Team, Space models
│   │   ├── ticket.py                 # TicketInfo, TicketTemplate
│   │   ├── result.py                 # ResultItem, ProgressInfo
│   │   └── errors.py                 # ErrorResponse
│   │
│   └── services/
│       ├── __init__.py
│       ├── bedrock.py                # BedrockClassifier (Converse API)
│       ├── servicenow.py             # ServiceNowClient (ticket creation)
│       ├── diagnostics.py            # DiagnosticsService (parallel checks)
│       ├── knowledge.py              # KnowledgeSearchService (KB lookup)
│       └── tools/
│           ├── __init__.py
│           ├── base.py               # BaseToolClient (httpx async)
│           ├── jira.py               # JiraClient (projects, permissions)
│           ├── confluence.py         # ConfluenceClient (spaces, access)
│           ├── miro.py               # MiroClient (teams, boards)
│           └── align.py              # AlignClient (users, programs)
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py                   # Shared fixtures, test client
│   ├── fixtures/
│   │   ├── __init__.py
│   │   ├── bedrock_responses.py      # Mock AI responses
│   │   ├── servicenow_responses.py   # Mock ticket responses
│   │   └── tool_responses.py         # Mock Jira/Confluence/Miro
│   ├── api/
│   │   └── routes/
│   │       ├── test_session.py
│   │       ├── test_options.py
│   │       └── test_health.py
│   ├── services/
│   │   ├── test_bedrock.py
│   │   ├── test_servicenow.py
│   │   ├── test_diagnostics.py
│   │   └── tools/
│   │       ├── test_jira.py
│   │       ├── test_confluence.py
│   │       ├── test_miro.py
│   │       └── test_align.py
│   └── core/
│       ├── test_flow_engine.py
│       └── test_config.py
│
└── scripts/
    ├── run_dev.py                    # Local uvicorn server
    └── sync_flows.py                 # Validate flow definitions
```

---

### Integration Boundaries

**System Architecture:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Frontend (React 19)                            │
│    LocalStorage ←→ Zustand Stores ←→ orval-generated TanStack hooks    │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │ HTTP/JSON (camelCase)
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        FastAPI Backend                                   │
├─────────────────────────────────────────────────────────────────────────┤
│  app/api/routes/                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                  │
│  │ session.py   │  │ options.py   │  │ health.py    │                  │
│  │ POST /start  │  │ GET /jira/*  │  │ GET /health  │                  │
│  │ POST /respond│  │ GET /conf/*  │  └──────────────┘                  │
│  └──────┬───────┘  └──────┬───────┘                                    │
│         │                 │                                             │
│         ▼                 ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │              app/services/ (injected via Depends)                │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────────┐             │   │
│  │  │ bedrock.py │  │diagnostics │  │ servicenow.py  │             │   │
│  │  │ (classify) │  │ (checks)   │  │ (tickets)      │             │   │
│  │  └──────┬─────┘  └─────┬──────┘  └───────┬────────┘             │   │
│  └─────────┼──────────────┼─────────────────┼──────────────────────┘   │
│            │              │                 │                           │
└────────────┼──────────────┼─────────────────┼───────────────────────────┘
             │              │                 │
             ▼              ▼                 ▼
    ┌────────────┐  ┌───────────────┐  ┌─────────────┐
    │  Amazon    │  │ Jira/Conf/    │  │ ServiceNow  │
    │  Bedrock   │  │ Miro/Align    │  │ API         │
    │  (aioboto3)│  │ (httpx)       │  │ (httpx)     │
    └────────────┘  └───────────────┘  └─────────────┘
```

**Component Boundaries:**

| Boundary | Owner | Interface |
|----------|-------|-----------|
| Route → Service | `deps.py` | `Depends(get_bedrock_service)` |
| Service → External | Each service | `httpx.AsyncClient`, `aioboto3.client()` |
| Error → Ticket | `error_handlers.py` | `app.add_exception_handler(AppError, ...)` |
| Flow → Step | `flow_engine.py` | `FlowDefinition.get_next_step(step_id, collected_data)` |

**Data Boundaries:**

| Data | Storage | Access Pattern |
|------|---------|----------------|
| Session state | Frontend LocalStorage | Persists via Zustand |
| Flow definitions | Backend Python files | Loaded at startup |
| User selections | Request body → Response | Stateless round-trip |
| Diagnostic results | Response `results[]` | Computed per request |

---

### Requirements to Structure Mapping

**AI Classification (FR-01 to FR-04):**

| Requirement | File(s) | Function |
|-------------|---------|----------|
| FR-01: Natural language input | `app/api/routes/session.py` | `respond()` endpoint |
| FR-02: 80% confidence routing | `app/services/bedrock.py` | `classify_intent()` |
| FR-03: Clarifying questions | `app/core/flow_engine.py` | `get_clarifying_flow()` |
| FR-04: Tool-specific routing | `app/core/flows/definitions/` | Per-tool flow files |

**Auto-Resolution (FR-09 to FR-11):**

| Requirement | File(s) | Function |
|-------------|---------|----------|
| FR-09: Sequential checks | `app/services/diagnostics.py` | `run_checks()` |
| FR-10: Auto-fix APIs | `app/services/tools/*.py` | `grant_access()`, etc. |
| FR-11: KB lookup | `app/services/knowledge.py` | `search()` |

**ServiceNow (FR-12 to FR-14):**

| Requirement | File(s) | Function |
|-------------|---------|----------|
| FR-12: Ticket creation | `app/services/servicenow.py` | `create_ticket()` |
| FR-13: Work notes | `app/schemas/ticket.py` | `TicketTemplate.work_notes` |
| FR-14: Email fallback | `app/core/error_handlers.py` | `fallback_action="email_support"` |

---

### Development Workflow

**Local Development:**

```bash
# Start backend
cd gto-agile-tooling-portal-backend
python -m app.scripts.run_dev

# Start frontend (separate terminal)
cd gto-agile-tooling-portal-frontend
pnpm dev

# Regenerate TypeScript types after backend changes
cd gto-agile-tooling-portal-frontend
npx orval --input http://localhost:8000/openapi.json --output src/api/generated
```

**Testing:**

```bash
# Backend tests
cd gto-agile-tooling-portal-backend
pytest tests/ -v

# With coverage
pytest tests/ --cov=app --cov-report=html

# Single file
pytest tests/services/test_bedrock.py -v
```

---

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:**

| Decision A | Decision B | Compatible? | Notes |
|------------|------------|-------------|-------|
| FastAPI 0.128.0 | Pydantic 2.12.5 | ✅ Yes | FastAPI ships with Pydantic v2 support |
| aioboto3 13.3.0 | FastAPI async | ✅ Yes | Both async-native, no event loop blocking |
| httpx 0.28.1 | FastAPI async | ✅ Yes | httpx is async-first HTTP client |
| CamelModel (alias_generator) | orval codegen | ✅ Yes | Both expect camelCase JSON |
| structlog | FastAPI | ✅ Yes | structlog's contextvars integrates with async |
| pydantic-settings | FastAPI Depends() | ✅ Yes | Settings can be injected or imported |

No version conflicts detected. All packages are current stable versions with mutual compatibility.

**Pattern Consistency:**

| Pattern | Consistent Across? |
|---------|-------------------|
| snake_case in Python | ✅ All files, variables, functions |
| camelCase in JSON | ✅ All responses via CamelModel |
| Relative imports in app/ | ✅ Documented with gotcha |
| Explicit `| None` | ✅ Required by enforcement rules |
| async def when awaiting | ✅ Clearly documented |
| DI via Depends() | ✅ All services registered in deps.py |

**Structure Alignment:**

The project structure supports all patterns:
- `app/schemas/base.py` provides CamelModel
- `app/api/deps.py` centralizes DI factories
- `app/core/error_handlers.py` registers global handlers
- `tests/` mirrors `app/` structure per pattern

---

### Requirements Coverage Validation ✅

**Functional Requirements:**

| FR ID | Requirement | Architecture Support | Location |
|-------|-------------|---------------------|----------|
| FR-01 | Natural language input | ✅ | `app/api/routes/session.py` POST /respond |
| FR-02 | 80% confidence threshold | ✅ | `app/services/bedrock.py` classify_intent() |
| FR-03 | Clarifying questions | ✅ | `app/core/flow_engine.py` get_clarifying_flow() |
| FR-04 | Tool-specific routing | ✅ | `app/core/flows/definitions/` |
| FR-05 | API-populated dropdowns | ✅ | `app/api/routes/options.py` |
| FR-06 | Step-by-step Results Panel | ✅ | `SessionResponse.results[]` with status |
| FR-07 | 10-char minimum context | ✅ | Pydantic schema validation |
| FR-08 | Session results view | ✅ | `SessionResponse.complete`, `ticket` |
| FR-09 | Sequential failure checks | ✅ | `app/services/diagnostics.py` run_checks() |
| FR-10 | Auto-fix APIs | ✅ | `app/services/tools/*.py` |
| FR-11 | KB lookup | ✅ | `app/services/knowledge.py` |
| FR-12 | ServiceNow ticket creation | ✅ | `app/services/servicenow.py` |
| FR-13 | Full context in work notes | ✅ | `TicketTemplate.work_notes` |
| FR-14 | Email fallback | ✅ | `error_handlers.py` fallback_action |
| FR-15 | Local logs | ✅ | structlog JSON to stdout |
| FR-16 | Flow modification | ✅ | Python files in definitions/ |

**Non-Functional Requirements:**

| NFR ID | Requirement | Architecture Support | Notes |
|--------|-------------|---------------------|-------|
| NFR-01 | 6s API timeout | ✅ | `api_timeout_seconds: int = 6` in Settings |
| NFR-02 | 3s page load | ✅ | Frontend existing (no backend change) |
| NFR-03 | 500ms UI update | ✅ | Frontend existing (no backend change) |
| NFR-04 | 99.5% uptime | ⏸️ | MVP is local — production deployment deferred |
| NFR-05 | 99% ServiceNow success | ✅ | Error handler + email fallback |
| NFR-06 | Azure AD SSO | ⏸️ | Deferred post-MVP |
| NFR-07 | Auth tokens | ⏸️ | Deferred post-MVP |
| NFR-08 | No PII in LocalStorage | ✅ | Backend stateless, no session storage |
| NFR-09 | WCAG 2.1 AA | ✅ | Frontend existing (no backend change) |
| NFR-10 | Keyboard navigation | ✅ | Frontend existing (no backend change) |
| NFR-11-12 | Browser support | ✅ | Chrome/Edge only (simplified) |
| NFR-13 | 20 concurrent users | ✅ | Async architecture handles concurrent requests |

---

### Implementation Readiness Validation ✅

**Decision Completeness:**

| Area | Complete? | Evidence |
|------|-----------|----------|
| Technology versions | ✅ | All packages versioned in requirements.txt |
| Patterns with examples | ✅ | Code examples for CamelModel, DI, error handlers |
| Consistency rules | ✅ | Enforcement guidelines with anti-patterns |
| Project structure | ✅ | Complete directory tree with all files |

**Structure Completeness:**

| Element | Defined? |
|---------|----------|
| All directories | ✅ app/, tests/, scripts/ |
| All key files | ✅ main.py, deps.py, config.py, etc. |
| Integration points | ✅ Bedrock, ServiceNow, tool APIs |
| Boundaries | ✅ Route → Service → External |

**Pattern Completeness:**

| Pattern | Specified? |
|---------|------------|
| Naming conventions | ✅ Python, JSON, files |
| Import style | ✅ Relative within app/ |
| Async usage | ✅ Only when awaiting |
| Error handling | ✅ Exception hierarchy + global handler |
| Testing | ✅ DI overrides, markers for real API |

---

### Gap Analysis Results

**Critical Gaps:** None identified.

**Important Gaps (Non-blocking):**

| Gap | Priority | Mitigation |
|-----|----------|------------|
| Knowledge service details | Medium | FR-11 references it; add implementation during story execution |
| structlog configuration example | Low | Pattern shown; full config can be added at implementation |

**Nice-to-Have (Deferred):**

| Enhancement | When |
|-------------|------|
| Lambda response streaming | Post-MVP |
| Rate limiting | Post-MVP |
| Azure AD integration details | Post-MVP |
| Monitoring/observability | Post-MVP |

---

### Architecture Completeness Checklist

**✅ Requirements Analysis**
- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed (20 concurrent users MVP)
- [x] Technical constraints identified (no database, LocalStorage only)
- [x] Cross-cutting concerns mapped (error handling, logging, config)

**✅ Architectural Decisions**
- [x] Critical decisions documented with versions
- [x] Technology stack fully specified (FastAPI, aioboto3, httpx, Pydantic)
- [x] Integration patterns defined (Bedrock, ServiceNow, tool APIs)
- [x] Performance considerations addressed (async parallel checks, 6s timeout)

**✅ Implementation Patterns**
- [x] Naming conventions established (snake_case Python, camelCase JSON)
- [x] Structure patterns defined (relative imports, tests/ mirroring app/)
- [x] Communication patterns specified (DI, exception handlers)
- [x] Process patterns documented (error → auto-ticket)

**✅ Project Structure**
- [x] Complete directory structure defined
- [x] Component boundaries established (Route → Service → External)
- [x] Integration points mapped (Bedrock, ServiceNow, Jira/Confluence/Miro/Align)
- [x] Requirements to structure mapping complete

---

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** HIGH

**Key Strengths:**

1. **Backend-Driven simplicity** — Frontend becomes thin render layer, reducing coordination complexity
2. **Async-first** — Parallel diagnostic checks deliver faster user experience
3. **Auto-ticket on error** — No user friction, support team always notified
4. **Type safety** — Pydantic throughout catches errors at development time
5. **orval codegen** — Frontend types stay in sync with backend automatically

**Areas for Future Enhancement:**

| Area | When to Address |
|------|-----------------|
| Lambda streaming for real-time progress | When Lambda deployment begins |
| Silent retry for transient errors | After observing failure patterns |
| Azure AD integration | When production auth required |
| Observability infrastructure | When monitoring becomes priority |

---

### Implementation Handoff

**AI Agent Guidelines:**

1. Follow all architectural decisions exactly as documented
2. Use implementation patterns consistently across all components
3. Respect project structure and boundaries
4. Raise typed `AppError` subclasses — never return error responses manually
5. Use `CamelModel` for all API response schemas
6. Run `python -m app.scripts.X` for any scripts (relative import gotcha)

**First Implementation Priority:**

```bash
# 1. Create project scaffolding
cd gto-agile-tooling-portal-backend
mkdir -p app/{api/routes,core/flows/definitions,schemas,services/tools} tests/{api/routes,services/tools,core,fixtures} scripts

# 2. Create core files
touch app/__init__.py app/main.py
touch app/api/__init__.py app/api/deps.py
touch app/core/__init__.py app/core/config.py app/core/exceptions.py app/core/error_handlers.py
touch app/schemas/__init__.py app/schemas/base.py
touch requirements.txt requirements-dev.txt pyproject.toml .env.example
```

---

## Architecture Completion Summary

### Workflow Completion

**Architecture Decision Workflow:** COMPLETED ✅
**Total Steps Completed:** 8
**Date Completed:** 2026-01-16
**Document Location:** `_bmad-output/planning-artifacts/architecture.md`

### Final Architecture Deliverables

**Complete Architecture Document**

- All architectural decisions documented with specific versions
- Implementation patterns ensuring AI agent consistency
- Complete project structure with all files and directories
- Requirements to architecture mapping
- Validation confirming coherence and completeness

**Implementation Ready Foundation**

- 25+ architectural decisions made
- 8 implementation patterns defined
- 6 architectural components specified (API routes, core, schemas, services, tools, tests)
- 16 functional requirements + 13 non-functional requirements supported

**AI Agent Implementation Guide**

- Technology stack with verified versions
- Consistency rules that prevent implementation conflicts
- Project structure with clear boundaries
- Integration patterns and communication standards

### Quality Assurance Checklist

**✅ Architecture Coherence**

- [x] All decisions work together without conflicts
- [x] Technology choices are compatible
- [x] Patterns support the architectural decisions
- [x] Structure aligns with all choices

**✅ Requirements Coverage**

- [x] All functional requirements are supported
- [x] All non-functional requirements are addressed
- [x] Cross-cutting concerns are handled
- [x] Integration points are defined

**✅ Implementation Readiness**

- [x] Decisions are specific and actionable
- [x] Patterns prevent agent conflicts
- [x] Structure is complete and unambiguous
- [x] Examples are provided for clarity

### Project Success Factors

**Clear Decision Framework**
Every technology choice was made collaboratively with clear rationale, ensuring all stakeholders understand the architectural direction.

**Consistency Guarantee**
Implementation patterns and rules ensure that multiple AI agents will produce compatible, consistent code that works together seamlessly.

**Complete Coverage**
All project requirements are architecturally supported, with clear mapping from business needs to technical implementation.

**Solid Foundation**
The chosen FastAPI + aioboto3 + Pydantic stack provides a production-ready foundation following current best practices.

---

**Architecture Status:** READY FOR IMPLEMENTATION ✅

**Next Phase:** Begin implementation using the architectural decisions and patterns documented herein.

**Document Maintenance:** Update this architecture when major technical decisions are made during implementation.

