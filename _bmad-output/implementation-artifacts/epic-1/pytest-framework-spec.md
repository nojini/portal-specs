# Pytest Framework Specification

**Project**: GTO Agile Tooling Portal Backend
**Generated**: 2026-01-17
**Test Architect**: Murat (TEA)
**Target Repository**: `gto-agile-tooling-portal-backend`

---

## Overview

This specification defines the pytest infrastructure for testing the FastAPI backend. It aligns with the architecture document and Epic 1 test design.

---

## Technology Stack

| Component | Package | Version | Purpose |
|-----------|---------|---------|---------|
| Test Framework | pytest | 8.3.4 | Test runner |
| Async Support | pytest-asyncio | 0.25.2 | Async test support |
| HTTP Mocking | pytest-httpx | 0.35.0 | Mock httpx calls |
| General Mocking | pytest-mock | 3.14.0 | pytest-native mocking |
| Coverage | pytest-cov | 4.1.0 | Code coverage |
| Faker | faker | 22.0.0 | Test data generation |

---

## Directory Structure

```
gto-agile-tooling-portal-backend/
├── tests/
│   ├── __init__.py
│   ├── conftest.py                  # Global fixtures
│   ├── fixtures/                    # Test data fixtures
│   │   ├── __init__.py
│   │   ├── bedrock_responses.py     # Mock AI responses
│   │   ├── servicenow_responses.py  # Mock ticket responses
│   │   ├── tool_responses.py        # Mock Jira/Confluence/Miro
│   │   └── factories.py             # Data factories (faker-based)
│   ├── api/                         # API route tests
│   │   ├── __init__.py
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── test_session.py      # Session endpoint tests
│   │       ├── test_options.py      # Options endpoint tests
│   │       └── test_health.py       # Health endpoint tests
│   ├── services/                    # Service layer tests
│   │   ├── __init__.py
│   │   ├── test_bedrock.py          # Bedrock classifier tests
│   │   ├── test_servicenow.py       # ServiceNow client tests
│   │   ├── test_diagnostics.py      # Diagnostics service tests
│   │   └── tools/
│   │       ├── __init__.py
│   │       ├── test_jira.py
│   │       ├── test_confluence.py
│   │       ├── test_miro.py
│   │       └── test_align.py
│   └── core/                        # Core logic tests
│       ├── __init__.py
│       ├── test_flow_engine.py      # Flow routing tests
│       ├── test_config.py           # Configuration tests
│       └── test_schemas.py          # Pydantic schema tests
```

---

## Configuration

### pyproject.toml

```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
testpaths = ["tests"]
python_files = ["test_*.py"]
python_functions = ["test_*"]
addopts = [
    "-v",
    "--strict-markers",
    "--tb=short",
    "-ra",
]
markers = [
    "bedrock_real: marks tests that call real Bedrock API (opt-in)",
    "servicenow_real: marks tests that call real ServiceNow API (opt-in)",
    "slow: marks tests as slow (deselect with '-m \"not slow\"')",
    "integration: marks integration tests",
]
filterwarnings = [
    "ignore::DeprecationWarning",
]

[tool.coverage.run]
source = ["app"]
branch = true
omit = [
    "app/__init__.py",
    "app/main.py",
]

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "def __repr__",
    "raise NotImplementedError",
    "if TYPE_CHECKING:",
]
fail_under = 80
show_missing = true
```

---

## Global Fixtures (conftest.py)

```python
# tests/conftest.py
"""Global pytest fixtures for GTO Agile Tooling Portal Backend."""

import asyncio
from collections.abc import AsyncGenerator, Generator
from typing import Any
from unittest.mock import AsyncMock, Mock

import pytest
from fastapi import FastAPI
from httpx import ASGITransport, AsyncClient

from app.main import app as fastapi_app
from app.api.deps import get_bedrock_service, get_servicenow_client
from app.core.config import Settings, settings
from app.services.bedrock import BedrockClassifier
from app.services.servicenow import ServiceNowClient


# ============================================================================
# App and Client Fixtures
# ============================================================================

@pytest.fixture
def app() -> FastAPI:
    """Return the FastAPI application instance."""
    return fastapi_app


@pytest.fixture
async def async_client(app: FastAPI) -> AsyncGenerator[AsyncClient, None]:
    """Async HTTP client for testing API endpoints."""
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        yield client


# ============================================================================
# Settings Fixtures
# ============================================================================

@pytest.fixture
def test_settings() -> Settings:
    """Test settings with safe defaults."""
    return Settings(
        app_name="GTO Test",
        debug=True,
        aws_region="us-east-1",
        bedrock_model_id="anthropic.claude-opus-4-20250514-v1:0",
        servicenow_url="https://test.service-now.com",
        servicenow_api_user="test_user",
        servicenow_api_key="test_key",
        jira_cloud_url="https://test.atlassian.net",
        jira_api_token="test_token",
        confluence_url="https://test.atlassian.net/wiki",
        confluence_api_token="test_token",
        miro_api_token="test_token",
        api_timeout_seconds=6,
        bedrock_timeout_seconds=10,
    )


# ============================================================================
# Mock Service Fixtures
# ============================================================================

@pytest.fixture
def mock_bedrock_service() -> Mock:
    """Mock BedrockClassifier for testing without real AI calls."""
    mock = AsyncMock(spec=BedrockClassifier)
    mock.classify_intent.return_value = {
        "issue_type": "jira_access",
        "confidence": 0.92,
        "reasoning": "User mentions Jira access issues",
    }
    return mock


@pytest.fixture
def mock_servicenow_client() -> Mock:
    """Mock ServiceNowClient for testing without real API calls."""
    mock = AsyncMock(spec=ServiceNowClient)
    mock.create_ticket.return_value = {
        "ticket_id": "INC0012345",
        "url": "https://test.service-now.com/nav_to.do?uri=incident.do?sys_id=abc123",
    }
    return mock


@pytest.fixture
def app_with_mocks(
    app: FastAPI,
    mock_bedrock_service: Mock,
    mock_servicenow_client: Mock,
) -> FastAPI:
    """FastAPI app with dependency overrides for mocked services."""
    app.dependency_overrides[get_bedrock_service] = lambda: mock_bedrock_service
    app.dependency_overrides[get_servicenow_client] = lambda: mock_servicenow_client
    yield app
    app.dependency_overrides.clear()


@pytest.fixture
async def client_with_mocks(
    app_with_mocks: FastAPI,
) -> AsyncGenerator[AsyncClient, None]:
    """Async client with mocked dependencies."""
    transport = ASGITransport(app=app_with_mocks)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        yield client


# ============================================================================
# Test Data Fixtures
# ============================================================================

@pytest.fixture
def sample_session_start_request() -> dict[str, Any]:
    """Sample request for POST /session/start."""
    return {}


@pytest.fixture
def sample_session_start_with_tool() -> dict[str, Any]:
    """Sample request for POST /session/start with tool pre-selected."""
    return {"tool": "jira"}


@pytest.fixture
def sample_session_respond_request() -> dict[str, Any]:
    """Sample request for POST /session/respond."""
    return {
        "sessionId": "test-session-123",
        "tool": "jira",
        "answers": {},
        "latestAnswer": "I cannot access my Jira project MYPROJ",
    }


@pytest.fixture
def sample_session_restore_request() -> dict[str, Any]:
    """Sample request for POST /session/restore."""
    return {
        "sessionId": "test-session-123",
        "tool": "jira",
        "answers": {"issue_type": "access"},
        "currentStep": "step_2",
    }


# ============================================================================
# Bedrock Response Fixtures
# ============================================================================

@pytest.fixture
def high_confidence_classification() -> dict[str, Any]:
    """Classification result with high confidence (>=80%)."""
    return {
        "issue_type": "jira_access",
        "confidence": 0.92,
        "reasoning": "User explicitly mentions Jira access issues",
    }


@pytest.fixture
def low_confidence_classification() -> dict[str, Any]:
    """Classification result with low confidence (<80%)."""
    return {
        "issue_type": "jira_access",
        "confidence": 0.65,
        "reasoning": "User mentions Jira but unclear specific issue",
    }


# ============================================================================
# Error Simulation Fixtures
# ============================================================================

@pytest.fixture
def mock_bedrock_timeout(mock_bedrock_service: Mock) -> Mock:
    """Mock BedrockClassifier that times out."""
    mock_bedrock_service.classify_intent.side_effect = asyncio.TimeoutError()
    return mock_bedrock_service


@pytest.fixture
def mock_bedrock_error(mock_bedrock_service: Mock) -> Mock:
    """Mock BedrockClassifier that raises an error."""
    from app.core.exceptions import BedrockError
    mock_bedrock_service.classify_intent.side_effect = BedrockError(
        message="Bedrock service unavailable",
        code="BEDROCK_ERROR",
        details={"model_id": "anthropic.claude-opus-4-20250514-v1:0"},
    )
    return mock_bedrock_service


@pytest.fixture
def mock_servicenow_error(mock_servicenow_client: Mock) -> Mock:
    """Mock ServiceNowClient that fails."""
    from app.core.exceptions import ServiceNowError
    mock_servicenow_client.create_ticket.side_effect = ServiceNowError(
        message="ServiceNow API unavailable",
        code="SERVICENOW_ERROR",
        details={},
    )
    return mock_servicenow_client
```

---

## Data Factories

```python
# tests/fixtures/factories.py
"""Test data factories using faker for realistic, unique data."""

from datetime import datetime
from typing import Any
from uuid import uuid4

from faker import Faker

fake = Faker()


# ============================================================================
# User Factories
# ============================================================================

def create_user(overrides: dict[str, Any] | None = None) -> dict[str, Any]:
    """Create a test user with sensible defaults."""
    defaults = {
        "id": str(uuid4()),
        "email": fake.email(),
        "name": fake.name(),
        "role": "user",
        "created_at": datetime.now().isoformat(),
    }
    return {**defaults, **(overrides or {})}


def create_admin_user(overrides: dict[str, Any] | None = None) -> dict[str, Any]:
    """Create a test admin user."""
    return create_user({"role": "admin", **(overrides or {})})


# ============================================================================
# Session Factories
# ============================================================================

def create_session_id() -> str:
    """Generate a unique session ID."""
    return str(uuid4())


def create_session_start_response(overrides: dict[str, Any] | None = None) -> dict[str, Any]:
    """Create a mock session start response."""
    defaults = {
        "sessionId": create_session_id(),
        "message": "Welcome! Which tool do you need help with?",
        "input": {
            "id": "tool",
            "type": "select",
            "label": "Select a tool",
            "options": [
                {"value": "jira", "label": "Jira Cloud"},
                {"value": "confluence", "label": "Confluence"},
                {"value": "miro", "label": "Miro"},
                {"value": "jira_align", "label": "Jira Align"},
            ],
            "required": True,
        },
        "progress": {
            "currentStep": 1,
            "totalSteps": 5,
            "stepId": "tool_selection",
        },
        "results": [],
        "complete": False,
        "ticket": None,
    }
    return {**defaults, **(overrides or {})}


def create_session_respond_response(overrides: dict[str, Any] | None = None) -> dict[str, Any]:
    """Create a mock session respond response."""
    defaults = {
        "sessionId": create_session_id(),
        "message": "I understand you're having Jira access issues. Let me check a few things.",
        "input": {
            "id": "project_key",
            "type": "text",
            "label": "What is the project key?",
            "placeholder": "e.g., MYPROJ",
            "required": True,
        },
        "progress": {
            "currentStep": 2,
            "totalSteps": 5,
            "stepId": "jira_access_step_1",
        },
        "results": [],
        "complete": False,
        "ticket": None,
    }
    return {**defaults, **(overrides or {})}


# ============================================================================
# Classification Factories
# ============================================================================

def create_classification(overrides: dict[str, Any] | None = None) -> dict[str, Any]:
    """Create a mock AI classification result."""
    defaults = {
        "issue_type": "jira_access",
        "confidence": 0.85,
        "reasoning": "User describes Jira access issues",
    }
    return {**defaults, **(overrides or {})}


def create_high_confidence_classification() -> dict[str, Any]:
    """Classification with >=80% confidence."""
    return create_classification({"confidence": 0.92})


def create_low_confidence_classification() -> dict[str, Any]:
    """Classification with <80% confidence."""
    return create_classification({"confidence": 0.65})


# ============================================================================
# Error Response Factories
# ============================================================================

def create_error_response(overrides: dict[str, Any] | None = None) -> dict[str, Any]:
    """Create a mock error response."""
    defaults = {
        "error": "An error occurred",
        "code": "INTERNAL_ERROR",
        "details": None,
        "ticket": None,
        "fallbackAction": None,
    }
    return {**defaults, **(overrides or {})}


def create_error_with_ticket(overrides: dict[str, Any] | None = None) -> dict[str, Any]:
    """Create an error response with auto-created ticket."""
    defaults = {
        "error": "Bedrock service unavailable",
        "code": "BEDROCK_ERROR",
        "details": {"model_id": "anthropic.claude-opus-4-20250514-v1:0"},
        "ticket": {
            "ticketId": "INC0012345",
            "url": "https://test.service-now.com/nav_to.do?uri=incident.do?sys_id=abc123",
        },
        "fallbackAction": None,
    }
    return {**defaults, **(overrides or {})}


def create_error_with_fallback() -> dict[str, Any]:
    """Create an error response with email fallback (ticket creation failed)."""
    return create_error_response({
        "error": "Multiple services unavailable",
        "code": "INTERNAL_ERROR",
        "ticket": None,
        "fallbackAction": "email_support",
    })


# ============================================================================
# Ticket Factories
# ============================================================================

def create_ticket_info(overrides: dict[str, Any] | None = None) -> dict[str, Any]:
    """Create a mock ticket info object."""
    ticket_number = fake.random_number(digits=7)
    defaults = {
        "ticketId": f"INC{ticket_number}",
        "url": f"https://test.service-now.com/nav_to.do?uri=incident.do?sys_id={uuid4()}",
    }
    return {**defaults, **(overrides or {})}
```

---

## Sample Test Files

### Schema Tests (Unit Level)

```python
# tests/core/test_schemas.py
"""Unit tests for Pydantic schemas."""

import pytest
from pydantic import ValidationError

from app.schemas.base import CamelModel
from app.schemas.session import SessionResponse, InputSpec, ProgressInfo


class TestCamelModel:
    """Tests for CamelModel base class."""

    def test_serializes_snake_case_to_camel_case(self):
        """1.2-UNIT-001: CamelModel serializes snake_case to camelCase."""
        class TestModel(CamelModel):
            session_id: str
            current_step: int

        model = TestModel(session_id="abc123", current_step=1)
        json_data = model.model_dump(by_alias=True)

        assert "sessionId" in json_data
        assert "currentStep" in json_data
        assert "session_id" not in json_data
        assert "current_step" not in json_data

    def test_deserializes_camel_case_to_snake_case(self):
        """1.2-UNIT-002: CamelModel deserializes camelCase to snake_case."""
        class TestModel(CamelModel):
            session_id: str
            current_step: int

        model = TestModel.model_validate({"sessionId": "abc123", "currentStep": 1})

        assert model.session_id == "abc123"
        assert model.current_step == 1


class TestInputSpec:
    """Tests for InputSpec schema."""

    def test_validates_type_enum(self):
        """1.2-UNIT-004: InputSpec validates type enum."""
        # Valid type
        spec = InputSpec(
            id="test",
            type="select",
            label="Test",
        )
        assert spec.type == "select"

        # Invalid type should raise
        with pytest.raises(ValidationError):
            InputSpec(
                id="test",
                type="invalid_type",
                label="Test",
            )

    def test_accepts_all_valid_types(self):
        """InputSpec accepts all valid input types."""
        valid_types = ["text", "select", "multi-select", "user-search", "radio"]

        for input_type in valid_types:
            spec = InputSpec(id="test", type=input_type, label="Test")
            assert spec.type == input_type
```

### API Route Tests (Integration Level)

```python
# tests/api/routes/test_session.py
"""Integration tests for session endpoints."""

import pytest
from httpx import AsyncClient

from tests.fixtures.factories import (
    create_session_start_response,
    create_high_confidence_classification,
    create_low_confidence_classification,
)


class TestSessionStart:
    """Tests for POST /api/session/start."""

    @pytest.mark.asyncio
    async def test_returns_session_id(self, client_with_mocks: AsyncClient):
        """1.6-INT-001: POST /session/start returns sessionId."""
        response = await client_with_mocks.post("/api/session/start", json={})

        assert response.status_code == 200
        data = response.json()
        assert "sessionId" in data
        assert len(data["sessionId"]) > 0

    @pytest.mark.asyncio
    async def test_returns_tool_selection_message(self, client_with_mocks: AsyncClient):
        """1.6-INT-002: POST /session/start returns message prompting tool selection."""
        response = await client_with_mocks.post("/api/session/start", json={})

        assert response.status_code == 200
        data = response.json()
        assert "message" in data
        assert "tool" in data["message"].lower() or "help" in data["message"].lower()

    @pytest.mark.asyncio
    async def test_returns_tool_dropdown_input(self, client_with_mocks: AsyncClient):
        """1.6-INT-003: POST /session/start returns input spec for tool dropdown."""
        response = await client_with_mocks.post("/api/session/start", json={})

        assert response.status_code == 200
        data = response.json()
        assert "input" in data
        assert data["input"]["id"] == "tool"
        assert data["input"]["type"] == "select"
        assert len(data["input"]["options"]) >= 4  # Jira, Confluence, Miro, Align

    @pytest.mark.asyncio
    async def test_with_tool_param_skips_selection(self, client_with_mocks: AsyncClient):
        """1.6-INT-004: POST /session/start with tool param skips tool selection."""
        response = await client_with_mocks.post(
            "/api/session/start",
            json={"tool": "jira"},
        )

        assert response.status_code == 200
        data = response.json()
        # Should not ask for tool selection
        assert data["input"]["id"] != "tool"

    @pytest.mark.asyncio
    async def test_returns_camel_case_json(self, client_with_mocks: AsyncClient):
        """1.6-API-001: POST /session/start returns camelCase JSON."""
        response = await client_with_mocks.post("/api/session/start", json={})

        assert response.status_code == 200
        data = response.json()
        # Check for camelCase keys
        assert "sessionId" in data
        assert "session_id" not in data
        if "progress" in data:
            assert "currentStep" in data["progress"]
            assert "current_step" not in data["progress"]


class TestSessionRespond:
    """Tests for POST /api/session/respond."""

    @pytest.mark.asyncio
    async def test_validates_minimum_context_length(
        self,
        client_with_mocks: AsyncClient,
    ):
        """1.7-UNIT-004: SessionRespondRequest validates 10-char minimum context."""
        response = await client_with_mocks.post(
            "/api/session/respond",
            json={
                "sessionId": "test-123",
                "tool": "jira",
                "answers": {},
                "latestAnswer": "short",  # Only 5 chars
            },
        )

        assert response.status_code == 422  # Validation error

    @pytest.mark.asyncio
    async def test_routes_high_confidence_to_flow(
        self,
        client_with_mocks: AsyncClient,
        mock_bedrock_service,
    ):
        """1.7-INT-002: Routes to correct flow on >=80% confidence."""
        mock_bedrock_service.classify_intent.return_value = (
            create_high_confidence_classification()
        )

        response = await client_with_mocks.post(
            "/api/session/respond",
            json={
                "sessionId": "test-123",
                "tool": "jira",
                "answers": {},
                "latestAnswer": "I cannot access my Jira project MYPROJ",
            },
        )

        assert response.status_code == 200
        data = response.json()
        # Should route to flow, not ask clarifying question
        assert "progress" in data
        mock_bedrock_service.classify_intent.assert_called_once()

    @pytest.mark.asyncio
    async def test_returns_clarifying_question_low_confidence(
        self,
        client_with_mocks: AsyncClient,
        mock_bedrock_service,
    ):
        """1.7-INT-003: Returns clarifying question on <80% confidence."""
        mock_bedrock_service.classify_intent.return_value = (
            create_low_confidence_classification()
        )

        response = await client_with_mocks.post(
            "/api/session/respond",
            json={
                "sessionId": "test-123",
                "tool": "jira",
                "answers": {},
                "latestAnswer": "I have a problem with Jira",
            },
        )

        assert response.status_code == 200
        data = response.json()
        # Should ask for clarification
        assert "input" in data
        # Message should indicate clarification needed
        assert data["message"]  # Should have clarifying message


class TestSessionRestore:
    """Tests for POST /api/session/restore."""

    @pytest.mark.asyncio
    async def test_returns_correct_step(self, client_with_mocks: AsyncClient):
        """1.8-INT-001: POST /session/restore returns correct message for step."""
        response = await client_with_mocks.post(
            "/api/session/restore",
            json={
                "sessionId": "test-123",
                "tool": "jira",
                "answers": {"issue_type": "access"},
                "currentStep": "step_2",
            },
        )

        assert response.status_code == 200
        data = response.json()
        assert data["progress"]["stepId"] == "step_2"

    @pytest.mark.asyncio
    async def test_returns_camel_case_json(self, client_with_mocks: AsyncClient):
        """1.8-API-001: POST /session/restore returns camelCase JSON."""
        response = await client_with_mocks.post(
            "/api/session/restore",
            json={
                "sessionId": "test-123",
                "tool": "jira",
                "answers": {},
                "currentStep": "step_1",
            },
        )

        assert response.status_code == 200
        data = response.json()
        assert "sessionId" in data or "session_id" not in data
```

### Service Tests (Unit Level)

```python
# tests/services/test_bedrock.py
"""Unit tests for Bedrock classifier service."""

import pytest
from unittest.mock import AsyncMock, patch, MagicMock

from app.services.bedrock import BedrockClassifier
from app.core.exceptions import BedrockError


class TestBedrockClassifier:
    """Tests for BedrockClassifier service."""

    @pytest.fixture
    def mock_aioboto3_client(self):
        """Mock aioboto3 Bedrock client."""
        client = AsyncMock()
        client.converse.return_value = {
            "output": {
                "message": {
                    "content": [
                        {"text": '{"issue_type": "jira_access", "confidence": 0.92}'}
                    ]
                }
            }
        }
        return client

    @pytest.mark.asyncio
    async def test_classify_intent_returns_classification(
        self,
        mock_aioboto3_client,
    ):
        """Bedrock classifier returns structured classification."""
        with patch("aioboto3.Session") as mock_session:
            mock_session.return_value.client.return_value.__aenter__.return_value = (
                mock_aioboto3_client
            )

            classifier = BedrockClassifier(
                region="us-east-1",
                model_id="anthropic.claude-opus-4-20250514-v1:0",
            )

            result = await classifier.classify_intent(
                "I cannot access my Jira project"
            )

            assert result["issue_type"] == "jira_access"
            assert result["confidence"] == 0.92

    @pytest.mark.asyncio
    async def test_classify_intent_handles_timeout(self):
        """Bedrock classifier raises BedrockError on timeout."""
        with patch("aioboto3.Session") as mock_session:
            mock_client = AsyncMock()
            mock_client.converse.side_effect = TimeoutError("Request timed out")
            mock_session.return_value.client.return_value.__aenter__.return_value = (
                mock_client
            )

            classifier = BedrockClassifier(
                region="us-east-1",
                model_id="anthropic.claude-opus-4-20250514-v1:0",
            )

            with pytest.raises(BedrockError) as exc_info:
                await classifier.classify_intent("test input")

            assert exc_info.value.code == "BEDROCK_ERROR"


class TestBedrockPromptConstruction:
    """Tests for prompt construction (no mocks needed)."""

    def test_builds_classification_prompt(self):
        """Prompt includes tool context and user input."""
        classifier = BedrockClassifier(
            region="us-east-1",
            model_id="test-model",
        )

        prompt = classifier._build_prompt(
            user_input="I cannot access my Jira project",
            tool="jira",
        )

        assert "jira" in prompt.lower()
        assert "cannot access" in prompt.lower()
        assert "classify" in prompt.lower() or "intent" in prompt.lower()
```

---

## Test Execution Commands

```bash
# Run all tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=app --cov-report=html --cov-report=term-missing

# Run specific test file
pytest tests/api/routes/test_session.py -v

# Run specific test class
pytest tests/api/routes/test_session.py::TestSessionStart -v

# Run specific test
pytest tests/api/routes/test_session.py::TestSessionStart::test_returns_session_id -v

# Run tests by marker
pytest tests/ -m "not bedrock_real" -v  # Skip real Bedrock tests
pytest tests/ -m "integration" -v        # Only integration tests
pytest tests/ -m "not slow" -v           # Skip slow tests

# Run with real Bedrock (opt-in)
RUN_REAL_BEDROCK_TESTS=1 pytest tests/ -m "bedrock_real" -v

# Run in parallel (requires pytest-xdist)
pytest tests/ -n auto -v
```

---

## Mock Strategy Summary

| Service | Unit Tests | Integration Tests | Real API Tests |
|---------|------------|-------------------|----------------|
| Bedrock | Mock `aioboto3` | Mock via DI override | `@pytest.mark.bedrock_real` |
| ServiceNow | Mock `httpx` | Mock via DI override | `@pytest.mark.servicenow_real` |
| Tool APIs | Mock `httpx` | Mock via DI override | Deferred to Epic 2 |
| Flow Engine | No mocks needed | No mocks needed | N/A |
| Schemas | No mocks needed | No mocks needed | N/A |

---

## Best Practices Checklist

- [ ] Use `pytest-asyncio` with `asyncio_mode = "auto"`
- [ ] Mock external services (Bedrock, ServiceNow) in unit/integration tests
- [ ] Use DI overrides for mocking in FastAPI tests
- [ ] Use factories with faker for unique, parallel-safe test data
- [ ] Follow test naming: `test_{scenario}` with descriptive names
- [ ] Reference test IDs from test design (e.g., `1.7-INT-002`)
- [ ] Keep tests isolated (no shared state between tests)
- [ ] Clean up any created resources in teardown
- [ ] Use markers for test categorization
- [ ] Maintain >80% code coverage

---

## Implementation Handoff

**For Dev Agent:**

1. Create directory structure as specified
2. Install test dependencies from `requirements-dev.txt`
3. Create `conftest.py` with global fixtures
4. Create `factories.py` for test data generation
5. Implement tests alongside feature code (TDD where practical)
6. Run tests after each story completion
7. Update this spec if patterns evolve

---

_Generated by Murat (TEA) — Test Architect Agent_
_BMAD Test Framework Workflow v1.0_
