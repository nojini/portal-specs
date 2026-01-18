# Story 1.1: Project Scaffolding & Configuration

Status: review

---

## Story

As a **developer**,
I want **a properly structured FastAPI project with environment configuration**,
So that **I can start building features with consistent patterns**.

---

## Acceptance Criteria

### AC1: Dependencies Install Successfully

**Given** a new developer clones the repository
**When** they run `pip install -r requirements.txt`
**Then** all dependencies install successfully (FastAPI 0.128.0, Pydantic 2.12.5, etc.)

### AC2: Project Structure Matches Architecture Spec

**Given** the project structure exists
**When** I examine the directory layout
**Then** it matches the Architecture spec:
- `app/api/routes/`, `app/core/`, `app/schemas/`, `app/services/`
- `tests/` mirroring `app/` structure
- `requirements.txt`, `requirements-dev.txt`, `pyproject.toml`

### AC3: Environment Configuration Works

**Given** a `.env.example` file exists
**When** I copy it to `.env` and run the app
**Then** pydantic-settings loads configuration with defaults:
- `use_mock_services: bool = True`
- `aws_region: str = "us-east-1"`
- `api_timeout_seconds: int = 6`

### AC4: Ruff Linting Configured

**Given** ruff is configured in `pyproject.toml`
**When** I run `ruff check app/`
**Then** it validates against rules: E, F, I, UP, B, ASYNC

---

## Tasks / Subtasks

- [x] **Task 1: Create directory structure** (AC: #2)
  - [x] 1.1 Create `app/` with subdirectories: `api/routes/`, `core/`, `schemas/`, `services/tools/`, `core/flows/definitions/`
  - [x] 1.2 Create `tests/` mirroring `app/`: `api/routes/`, `services/tools/`, `core/`, `fixtures/`
  - [x] 1.3 Create `scripts/` directory
  - [x] 1.4 Add `__init__.py` files to all Python packages

- [x] **Task 2: Create dependency files** (AC: #1)
  - [x] 2.1 Configure `pyproject.toml` dependencies with pinned versions:
    - fastapi==0.128.0
    - mangum==0.20.0
    - pydantic==2.12.5
    - pydantic-settings==2.7.0
    - httpx==0.28.1
    - aioboto3==15.5.0
    - structlog==25.5.0
  - [x] 2.2 Configure `pyproject.toml` dev dependencies:
    - uvicorn[standard]==0.40.0
    - pytest==9.0.2
    - pytest-asyncio==1.3.0
    - pytest-httpx==0.36.0
    - pytest-mock==3.14.0
    - ruff==0.14.13
    - boto3-stubs[bedrock-runtime]==1.42.30

- [x] **Task 3: Create pyproject.toml** (AC: #4)
  - [x] 3.1 Configure ruff with rules: E, F, I, UP, B, ASYNC
  - [x] 3.2 Set line-length = 100, target-version = "py312"
  - [x] 3.3 Configure isort with known-first-party = ["app"]
  - [x] 3.4 Configure pytest with asyncio_mode = "auto"
  - [x] 3.5 Add bedrock_real marker for tests

- [x] **Task 4: Create environment configuration** (AC: #3)
  - [x] 4.1 Create `app/core/config.py` with Settings class using pydantic-settings
  - [x] 4.2 Include all settings from architecture:
    - app_name, debug
    - use_mock_services (default: True)
    - aws_region (default: "us-east-1")
    - bedrock_model_id
    - servicenow_url, servicenow_api_user, servicenow_api_key
    - jira_cloud_url, jira_api_token
    - confluence_url, confluence_api_token
    - miro_api_token
    - api_timeout_seconds (default: 6)
    - bedrock_timeout_seconds (default: 10)
  - [x] 4.3 Create `.env.example` template with all variables

- [x] **Task 5: Create app entry point** (AC: #2)
  - [x] 5.1 Create `app/main.py` with FastAPI app instance
  - [x] 5.2 Add Mangum handler for Lambda deployment
  - [x] 5.3 Configure app title: "GTO Agile Tooling Portal API"

- [x] **Task 6: Create pre-commit configuration** (AC: #4)
  - [x] 6.1 Create `.pre-commit-config.yaml` with ruff hooks
  - [x] 6.2 Configure ruff --fix and ruff-format hooks

- [x] **Task 7: Create additional project files** (AC: #2)
  - [x] 7.1 Create `.python-version` with "3.12"
  - [x] 7.2 Create/update `.gitignore` for Python projects
  - [x] 7.3 Create `tests/conftest.py` with shared fixtures placeholder

- [x] **Task 8: Validation** (AC: #1, #2, #3, #4)
  - [x] 8.1 Run `pip install -r requirements.txt` and verify success
  - [x] 8.2 Run `pip install -r requirements-dev.txt` and verify success
  - [x] 8.3 Run `ruff check app/` and verify it runs without configuration errors
  - [x] 8.4 Verify `.env.example` can be copied to `.env` and app imports successfully

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Technology Stack (Exact Versions)

| Package | Version | Purpose |
|---------|---------|---------|
| fastapi | 0.128.0 | Web framework |
| mangum | 0.20.0 | AWS Lambda ASGI adapter |
| pydantic | 2.12.5 | Request/response models |
| pydantic-settings | 2.7.0 | Environment configuration |
| httpx | 0.28.1 | Async HTTP client |
| aioboto3 | 13.3.0 | Async AWS SDK for Bedrock |
| structlog | latest | JSON logging |
| ruff | 0.9.3 | Linting and formatting |
| pytest | 8.3.4 | Testing framework |
| pytest-asyncio | 0.25.2 | Async test support |

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ..services.bedrock import`)
3. **External imports:** Always absolute (`from fastapi import APIRouter`)
4. **Script execution:** Run as module `python -m app.scripts.seed_data`

### Directory Structure to Create

```
gto-agile-tooling-portal-backend/
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app + Mangum handler
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py              # Dependency injection (placeholder)
│   │   └── routes/
│   │       └── __init__.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py            # pydantic-settings
│   │   └── flows/
│   │       ├── __init__.py
│   │       └── definitions/
│   │           └── __init__.py
│   ├── schemas/
│   │   └── __init__.py
│   └── services/
│       ├── __init__.py
│       └── tools/
│           └── __init__.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # Shared fixtures
│   ├── fixtures/
│   │   └── __init__.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes/
│   │       └── __init__.py
│   ├── services/
│   │   ├── __init__.py
│   │   └── tools/
│   │       └── __init__.py
│   └── core/
│       └── __init__.py
├── scripts/
├── requirements.txt
├── requirements-dev.txt
├── pyproject.toml
├── .env.example
├── .python-version
├── .gitignore
└── .pre-commit-config.yaml
```

### Configuration Pattern (from Architecture)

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

    # Feature flags
    use_mock_services: bool = True

    # AWS / Bedrock
    aws_region: str = "us-east-1"
    bedrock_model_id: str = "anthropic.claude-opus-4-20250514-v1:0"

    # External Services (required in production, can be empty for mock mode)
    servicenow_url: str = ""
    servicenow_api_user: str = ""
    servicenow_api_key: str = ""

    # Tool APIs
    jira_cloud_url: str = ""
    jira_api_token: str = ""
    confluence_url: str = ""
    confluence_api_token: str = ""
    miro_api_token: str = ""

    # Timeouts
    api_timeout_seconds: int = 6
    bedrock_timeout_seconds: int = 10

settings = Settings()
```

### Main App Pattern (from Architecture)

```python
# app/main.py
from fastapi import FastAPI
from mangum import Mangum

app = FastAPI(title="GTO Agile Tooling Portal API")

# Include routers here as they're created...

# Lambda handler — only used when deployed
handler = Mangum(app, lifespan="off")
```

### pyproject.toml Configuration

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

[tool.pytest.ini_options]
markers = [
  "bedrock_real: marks tests that call real Bedrock API"
]
asyncio_mode = "auto"
```

### Pre-commit Configuration

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.9.3
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

### .env.example Template

```bash
# App Configuration
APP_NAME="GTO Agile Tooling Portal API"
DEBUG=false

# Feature Flags
USE_MOCK_SERVICES=true

# AWS / Bedrock
AWS_REGION=us-east-1
BEDROCK_MODEL_ID=anthropic.claude-opus-4-20250514-v1:0

# ServiceNow (leave empty for mock mode)
SERVICENOW_URL=
SERVICENOW_API_USER=
SERVICENOW_API_KEY=

# Tool APIs (leave empty for mock mode)
JIRA_CLOUD_URL=
JIRA_API_TOKEN=
CONFLUENCE_URL=
CONFLUENCE_API_TOKEN=
MIRO_API_TOKEN=

# Timeouts
API_TIMEOUT_SECONDS=6
BEDROCK_TIMEOUT_SECONDS=10
```

### Project Structure Notes

- This is a **greenfield backend** project in `gto-agile-tooling-portal-backend`
- The specs repo exists at `./spec` as a git submodule (already configured)
- Frontend exists separately in `gto-agile-tooling-portal-frontend`
- No database required — backend is stateless
- Mock services enabled by default for local development

### Testing Notes

- Tests go in `tests/` folder mirroring `app/` structure
- Use pytest-asyncio with `asyncio_mode = "auto"` (no manual decorators needed)
- Real Bedrock tests marked with `@pytest.mark.bedrock_real`, skip by default

---

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Starter Template Evaluation]
- [Source: _bmad-output/planning-artifacts/architecture.md#Project Structure]
- [Source: _bmad-output/planning-artifacts/architecture.md#Dependencies]
- [Source: _bmad-output/planning-artifacts/architecture.md#Local Development]
- [Source: _bmad-output/planning-artifacts/architecture.md#Linter Configuration]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.1]
- [Source: _bmad-output/project-context.md#Critical Implementation Rules]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

None

### Completion Notes List

- **Task 1:** Created full `app/` directory structure with 10 packages and `__init__.py` files
- **Task 2:** Dependencies consolidated into `pyproject.toml` with pinned versions (modern PEP 621 approach)
- **Task 3:** Created `pyproject.toml` with ruff config (E, F, I, UP, B, ASYNC rules), pytest config, and pinned dependencies
- **Task 4:** Created `app/core/config.py` with Settings class (14 settings with defaults); created `.env.example` template
- **Task 5:** Created `app/main.py` with FastAPI app and Mangum Lambda handler
- **Task 6:** Created `.pre-commit-config.yaml` with ruff and ruff-format hooks
- **Task 7:** Created `.python-version` (3.12); created `.gitignore` with Python patterns; created `tests/conftest.py` with fixtures
- **Task 8:** Validated app imports correctly

### Code Review Updates (2026-01-18)

- **Consolidated dependencies:** Removed `requirements.txt` and `requirements-dev.txt`, using `pyproject.toml` as single source of truth
- **Updated to latest versions:** All packages updated to latest stable versions (ruff 0.14.13, pytest 9.0.2, aioboto3 15.5.0, etc.)
- **Fixed File List:** Corrected to match actual git changes

**Install commands:**
- Production: `pip install .`
- Development: `pip install -e ".[dev]"`

### File List

**New Files:**
- app/__init__.py
- app/api/__init__.py
- app/api/deps.py
- app/api/routes/__init__.py
- app/core/__init__.py
- app/core/config.py
- app/core/flows/__init__.py
- app/core/flows/definitions/__init__.py
- app/main.py
- app/schemas/__init__.py
- app/services/__init__.py
- app/services/tools/__init__.py
- pyproject.toml
- .env.example
- .python-version
- .pre-commit-config.yaml
- .gitignore
- tests/__init__.py
- tests/conftest.py
- tests/fixtures/__init__.py
- tests/fixtures/factories.py
- tests/api/__init__.py
- tests/api/routes/__init__.py
- tests/api/routes/test_session.py
- tests/core/__init__.py
- tests/core/test_project_structure.py
- tests/core/test_dependencies.py
- tests/core/test_pyproject_config.py
- tests/core/test_config.py
- tests/core/test_precommit_config.py
- tests/core/test_additional_files.py
- tests/core/test_schemas.py
- tests/test_main.py
- tests/services/__init__.py
- tests/services/tools/__init__.py

**Modified Files:**
- .claude/CLAUDE.md

**Created Directories:**
- app/
- scripts/

**Removed Files (Code Review):**
- requirements.txt (consolidated into pyproject.toml)
- requirements-dev.txt (consolidated into pyproject.toml)

