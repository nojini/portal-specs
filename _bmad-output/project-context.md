---
project_name: 'gto-agile-tooling-portal-backend'
date: '2026-01-16'
sections_completed: ['technology_stack', 'python_rules', 'fastapi_rules', 'testing_rules', 'code_quality', 'critical_rules']
---

# Project Context for AI Agents

_Critical rules and patterns for implementing code in this project. Focus on unobvious details._

---

## Technology Stack & Versions

| Package | Version | Notes |
|---------|---------|-------|
| Python | 3.12 | Use `X | None` not `Optional[X]` |
| FastAPI | 0.128.0 | Async-first, Pydantic v2 |
| Pydantic | 2.12.5 | All responses use `CamelModel` |
| pydantic-settings | 2.7.0 | Config via environment variables |
| httpx | 0.28.1 | Async HTTP client |
| aioboto3 | 13.3.0 | Async AWS SDK for Bedrock |
| structlog | latest | JSON logging with context binding |
| ruff | 0.9.3 | Linting and formatting |
| pytest | 8.3.4 | With pytest-asyncio, pytest-httpx |

---

## Critical Implementation Rules

### Python Rules

- **Type hints:** Use `str | None` not `Optional[str]` (Python 3.12 style)
- **Async:** Only use `async def` when function contains `await`
- **Imports within `app/`:** Always relative (`from ..services.bedrock import`)
- **External imports:** Always absolute (`from fastapi import APIRouter`)
- **Script execution:** Run as module `python -m app.scripts.seed_data` (relative imports break otherwise)

### FastAPI Rules

- **All response models** inherit from `CamelModel` (auto snake_case → camelCase)
- **Services:** Register via `Depends()` with `@lru_cache` factories in `app/api/deps.py`
- **Errors:** Raise typed `AppError` subclasses — NEVER return error responses manually
- **Global handler** auto-creates ServiceNow tickets on any `AppError`
- **No try/except in routes** — let global exception handler do its job

### CamelModel Pattern

```python
# app/schemas/base.py
from pydantic import BaseModel, ConfigDict
from pydantic.alias_generators import to_camel

class CamelModel(BaseModel):
    model_config = ConfigDict(
        alias_generator=to_camel,
        populate_by_name=True,
    )

# Usage: All API responses inherit from CamelModel
class SessionResponse(CamelModel):
    session_id: str      # JSON output: "sessionId"
```

### Dependency Injection Pattern

```python
# app/api/deps.py
from functools import lru_cache

@lru_cache
def get_bedrock_service() -> BedrockClassifier:
    return BedrockClassifier(...)

# app/api/routes/session.py
@router.post("/respond")
async def respond(
    bedrock: BedrockClassifier = Depends(get_bedrock_service),
) -> SessionResponse:
    ...
```

### Testing Rules

- **Location:** Separate `tests/` folder mirroring `app/` structure
- **DI overrides:** Use `app.dependency_overrides[get_service] = lambda: mock`
- **Real Bedrock tests:** Mark with `@pytest.mark.bedrock_real`, skip by default
- **Async tests:** Auto-enabled via `asyncio_mode = "auto"` in pyproject.toml

### Code Quality Rules

- **Linter:** ruff with `E`, `F`, `I`, `UP`, `B`, `ASYNC` rules
- **Line length:** 100 characters
- **Pre-commit:** ruff --fix and ruff-format hooks

---

## Critical Don't-Miss Rules

### NEVER Do These

```python
# BAD: snake_case in JSON (missing CamelModel)
class Response(BaseModel):  # Should inherit CamelModel
    session_id: str

# BAD: Absolute imports within app/
from app.services.bedrock import X  # Use: from ..services.bedrock import X

# BAD: Optional instead of union
from typing import Optional
def get() -> Optional[User]:  # Use: User | None

# BAD: async for pure logic
async def _parse(data: dict):  # No await = don't use async

# BAD: Global service instances
bedrock = BedrockClassifier()  # Use Depends() instead

# BAD: Try/except in routes
@router.post("/")
async def create():
    try:
        ...
    except Exception:
        return ErrorResponse(...)  # Let global handler do this
```

### Error Handling Pattern

- Errors auto-escalate to ServiceNow ticket — NO retry prompts
- If ServiceNow fails, response includes `fallback_action: "email_support"`
- All errors inherit from `AppError` in `app/core/exceptions.py`

### Known Limitations (MVP)

- `@lru_cache` resets on Lambda cold starts (acceptable)
- Error handler bypasses DI (test via integration tests)
- Session state in frontend LocalStorage only (no backend persistence)

---

## Project Structure Reference

```
app/
├── api/
│   ├── deps.py              # DI factories with @lru_cache
│   └── routes/              # FastAPI routers
├── core/
│   ├── config.py            # pydantic-settings
│   ├── exceptions.py        # AppError hierarchy
│   ├── error_handlers.py    # Global exception → ticket
│   └── flows/definitions/   # Pydantic flow models
├── schemas/
│   ├── base.py              # CamelModel
│   └── *.py                 # Request/response models
└── services/
    ├── bedrock.py           # AI classification
    ├── servicenow.py        # Ticket creation
    └── tools/               # Jira/Confluence/Miro clients

tests/                       # Mirrors app/ structure
```

---

_Architecture: `_bmad-output/planning-artifacts/architecture.md`_
