# Story 2a.1: Bedrock Service Integration

Status: review

---

## Story

As a **developer**,
I want **a Bedrock service wrapper**,
So that **I can call Claude for AI classification**.

---

## Acceptance Criteria

### AC1: BedrockClassifier Instantiation

**Given** `app/services/bedrock.py` contains BedrockClassifier
**When** I instantiate it with region and model_id from config
**Then** it creates an aioboto3 session

### AC2: Classify Method Returns Parsed Response

**Given** I call `classifier.classify(prompt, context)`
**When** Bedrock responds successfully
**Then** it returns parsed response with classification result

### AC3: BedrockError Raised on Failure

**Given** Bedrock times out or errors
**When** the call fails
**Then** BedrockError is raised with appropriate code and details

### AC4: Dependency Injection Registration

**Given** the service is registered in `app/api/deps.py`
**When** I use `Depends(get_bedrock_service)`
**Then** it returns a cached instance via `@lru_cache`

### AC5: Response Uses CamelCase

**Given** any classification response model
**When** serialized to JSON
**Then** all fields use camelCase format (per CamelModel pattern)

### AC6: Async Implementation

**Given** the classify method
**When** making API calls
**Then** it uses async/await with aioboto3 (non-blocking)

---

## Tasks / Subtasks

- [x] **Task 1: Create classification response schema** (AC: #2, #5)
  - [x] 1.1 Create `app/schemas/classification.py` with ClassificationResult model
  - [x] 1.2 Define `issue_type: str` field (classified issue category)
  - [x] 1.3 Define `confidence: float` field (0.0 to 1.0 confidence score)
  - [x] 1.4 Define `extracted_entities: dict[str, str]` field (optional entities like space_name)
  - [x] 1.5 Define `tool: str | None` field (optional - for "not sure" tool classification)
  - [x] 1.6 Ensure model inherits from `CamelModel` for JSON serialization
  - [x] 1.7 Add export to `app/schemas/__init__.py`

- [x] **Task 2: Create BedrockClassifier service** (AC: #1, #2, #6)
  - [x] 2.1 Create `app/services/bedrock.py`
  - [x] 2.2 Import aioboto3 and structlog
  - [x] 2.3 Create BedrockClassifier class with `__init__(self, region: str, model_id: str)`
  - [x] 2.4 Create aioboto3.Session() in constructor
  - [x] 2.5 Implement `async def classify(self, prompt: str, context: dict) -> ClassificationResult`
  - [x] 2.6 Use client.converse() API with proper message format
  - [x] 2.7 Parse response and extract classification from Claude output
  - [x] 2.8 Add structlog context logging for classification calls

- [x] **Task 3: Implement error handling** (AC: #3)
  - [x] 3.1 Add BedrockError import from `app/core/exceptions.py` (already exists)
  - [x] 3.2 Catch `botocore.exceptions.ClientError` for API errors
  - [x] 3.3 Catch `asyncio.TimeoutError` for timeout scenarios
  - [x] 3.4 Wrap errors in BedrockError with code: "BEDROCK_TIMEOUT" or "BEDROCK_API_ERROR"
  - [x] 3.5 Include sanitized error details (no credentials/secrets)
  - [x] 3.6 Log errors with structlog before raising

- [x] **Task 4: Register dependency injection** (AC: #4)
  - [x] 4.1 Add `get_bedrock_service()` function to `app/api/deps.py`
  - [x] 4.2 Decorate with `@lru_cache` for singleton pattern
  - [x] 4.3 Use settings from `app/core/config.py` for region and model_id
  - [x] 4.4 Verify settings already has `aws_region` and `bedrock_model_id` fields

- [x] **Task 5: Write unit tests for response parsing** (AC: #2, #5)
  - [x] 5.1 Create `tests/services/test_bedrock.py`
  - [x] 5.2 Test ClassificationResult model serialization (camelCase)
  - [x] 5.3 Test response parsing from mock Claude output
  - [x] 5.4 Test confidence score validation (0.0 to 1.0)
  - [x] 5.5 Test extracted_entities parsing

- [x] **Task 6: Write integration tests with mocked aioboto3** (AC: #1, #2, #3, #6)
  - [x] 6.1 Create mock fixtures for aioboto3 client
  - [x] 6.2 Test successful classification returns ClassificationResult
  - [x] 6.3 Test timeout raises BedrockError with BEDROCK_TIMEOUT code
  - [x] 6.4 Test API error raises BedrockError with BEDROCK_API_ERROR code
  - [x] 6.5 Test async nature (uses asyncio.run or pytest-asyncio)
  - [x] 6.6 Test logging includes session context

- [x] **Task 7: Add optional real Bedrock test** (AC: #1, #2)
  - [x] 7.1 Create test marked with `@pytest.mark.bedrock_real`
  - [x] 7.2 Test actual classification with real API (skip by default)
  - [x] 7.3 Document how to run: `RUN_REAL_BEDROCK_TESTS=1 pytest`

- [x] **Task 8: Update package exports and verify integration** (AC: all)
  - [x] 8.1 Update `app/services/__init__.py` with BedrockClassifier export
  - [x] 8.2 Verify deps.py integration works
  - [x] 8.3 Run full test suite to ensure no regressions

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (1.8)

From Epic 1 implementation:

**Infrastructure already in place:**
- `app/core/config.py` - Settings class with pydantic-settings
- `app/core/exceptions.py` - AppError base class with BedrockError, ServiceNowError, ToolAPIError
- `app/core/error_handlers.py` - Global exception handler
- `app/api/deps.py` - Dependency injection patterns established
- `app/schemas/base.py` - CamelModel base class
- structlog configured in `app/core/logging.py`
- 286 tests passing

**Settings fields to verify exist (from architecture):**
```python
# app/core/config.py
aws_region: str = "us-east-1"
bedrock_model_id: str = "anthropic.claude-opus-4-20250514-v1:0"
bedrock_timeout_seconds: int = 10
```

**Patterns from Epic 1:**
- Relative imports within `app/`
- `@lru_cache` on DI factory functions
- structlog context binding with `structlog.contextvars.bind_contextvars()`

### Architecture Requirements

From Architecture document:

**AI Provider:**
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

**Async Architecture Decision:**
- Full async with aioboto3 + httpx
- Doesn't block FastAPI event loop
- Parallel diagnostic checks run simultaneously

### BedrockClassifier Implementation Pattern

```python
# app/services/bedrock.py
import json
from typing import Any

import aioboto3
import structlog
from botocore.exceptions import ClientError

from ..core.config import settings
from ..core.exceptions import BedrockError
from ..schemas.classification import ClassificationResult

logger = structlog.get_logger()


class BedrockClassifier:
    """Service for classifying user issues via Amazon Bedrock + Claude."""

    def __init__(self, region: str, model_id: str) -> None:
        """Initialize Bedrock classifier.

        Args:
            region: AWS region for Bedrock (e.g., "us-east-1")
            model_id: Bedrock model ID (e.g., "anthropic.claude-opus-4-20250514-v1:0")
        """
        self._region = region
        self._model_id = model_id
        self._session = aioboto3.Session()

    async def classify(
        self,
        prompt: str,
        context: dict[str, Any],
    ) -> ClassificationResult:
        """Classify user issue using Claude via Bedrock.

        Args:
            prompt: The classification prompt with instructions
            context: Additional context (tool, user_input, etc.)

        Returns:
            ClassificationResult with issue_type, confidence, and entities

        Raises:
            BedrockError: On API error or timeout
        """
        logger.info(
            "bedrock_classify_start",
            model=self._model_id,
            context_keys=list(context.keys()),
        )

        try:
            async with self._session.client(
                "bedrock-runtime",
                region_name=self._region,
            ) as client:
                response = await client.converse(
                    modelId=self._model_id,
                    messages=[
                        {
                            "role": "user",
                            "content": [{"text": prompt}],
                        }
                    ],
                    inferenceConfig={
                        "maxTokens": 1024,
                        "temperature": 0.3,  # Lower temp for classification
                    },
                )

                result = self._parse_response(response)
                logger.info(
                    "bedrock_classify_success",
                    issue_type=result.issue_type,
                    confidence=result.confidence,
                )
                return result

        except ClientError as e:
            error_code = e.response.get("Error", {}).get("Code", "Unknown")
            logger.error(
                "bedrock_api_error",
                error_code=error_code,
                error_message=str(e),
            )
            raise BedrockError(
                message=f"Bedrock API error: {error_code}",
                code="BEDROCK_API_ERROR",
                details={"error_code": error_code},
            ) from e

        except TimeoutError as e:
            logger.error("bedrock_timeout", timeout_seconds=settings.bedrock_timeout_seconds)
            raise BedrockError(
                message="Bedrock request timed out",
                code="BEDROCK_TIMEOUT",
                details={"timeout_seconds": settings.bedrock_timeout_seconds},
            ) from e

    def _parse_response(self, response: dict[str, Any]) -> ClassificationResult:
        """Parse Bedrock converse response into ClassificationResult.

        Args:
            response: Raw Bedrock API response

        Returns:
            Parsed ClassificationResult
        """
        # Extract text from response
        output = response.get("output", {})
        message = output.get("message", {})
        content = message.get("content", [])

        if not content:
            logger.warning("bedrock_empty_response")
            return ClassificationResult(
                issue_type="unknown",
                confidence=0.0,
                extracted_entities={},
            )

        # Claude returns JSON in the text content
        text = content[0].get("text", "")

        try:
            # Parse JSON response from Claude
            parsed = json.loads(text)
            return ClassificationResult(
                issue_type=parsed.get("issue_type", "unknown"),
                confidence=float(parsed.get("confidence", 0.0)),
                extracted_entities=parsed.get("extracted_entities", {}),
                tool=parsed.get("tool"),
            )
        except (json.JSONDecodeError, ValueError) as e:
            logger.warning("bedrock_parse_error", raw_text=text[:200], error=str(e))
            # Fallback for non-JSON response
            return ClassificationResult(
                issue_type="unknown",
                confidence=0.0,
                extracted_entities={},
            )
```

### ClassificationResult Schema

```python
# app/schemas/classification.py
from pydantic import Field

from .base import CamelModel


class ClassificationResult(CamelModel):
    """Result of AI classification for user issue."""

    issue_type: str = Field(
        description="Classified issue type (e.g., 'space_access', 'no_jira_access')"
    )
    confidence: float = Field(
        ge=0.0,
        le=1.0,
        description="Confidence score from 0.0 to 1.0",
    )
    extracted_entities: dict[str, str] = Field(
        default_factory=dict,
        description="Extracted entities from user input (e.g., space_name, project_name)",
    )
    tool: str | None = Field(
        default=None,
        description="Classified tool if user selected 'not_sure'",
    )
```

### Dependency Injection Pattern

```python
# app/api/deps.py (add to existing)
from functools import lru_cache

from ..core.config import settings
from ..services.bedrock import BedrockClassifier


@lru_cache
def get_bedrock_service() -> BedrockClassifier:
    """Get cached BedrockClassifier instance."""
    return BedrockClassifier(
        region=settings.aws_region,
        model_id=settings.bedrock_model_id,
    )
```

### Testing Pattern

```python
# tests/services/test_bedrock.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch

from app.core.exceptions import BedrockError
from app.services.bedrock import BedrockClassifier
from app.schemas.classification import ClassificationResult


class TestBedrockClassifier:
    """Tests for BedrockClassifier service."""

    @pytest.fixture
    def classifier(self):
        """Create classifier instance."""
        return BedrockClassifier(
            region="us-east-1",
            model_id="anthropic.claude-opus-4-20250514-v1:0",
        )

    @pytest.fixture
    def mock_converse_response(self):
        """Mock successful Bedrock response."""
        return {
            "output": {
                "message": {
                    "content": [
                        {
                            "text": '{"issue_type": "space_access", "confidence": 0.92, "extracted_entities": {"space_name": "Marketing"}}'
                        }
                    ]
                }
            }
        }

    async def test_classify_returns_classification_result(
        self, classifier, mock_converse_response
    ):
        """Successful classification returns ClassificationResult."""
        with patch.object(classifier, "_session") as mock_session:
            mock_client = AsyncMock()
            mock_client.converse.return_value = mock_converse_response
            mock_session.client.return_value.__aenter__.return_value = mock_client

            result = await classifier.classify(
                prompt="Classify this issue",
                context={"tool": "confluence"},
            )

            assert isinstance(result, ClassificationResult)
            assert result.issue_type == "space_access"
            assert result.confidence == 0.92
            assert result.extracted_entities == {"space_name": "Marketing"}

    async def test_classify_timeout_raises_bedrock_error(self, classifier):
        """Timeout should raise BedrockError with BEDROCK_TIMEOUT code."""
        with patch.object(classifier, "_session") as mock_session:
            mock_client = AsyncMock()
            mock_client.converse.side_effect = TimeoutError("Request timed out")
            mock_session.client.return_value.__aenter__.return_value = mock_client

            with pytest.raises(BedrockError) as exc_info:
                await classifier.classify(
                    prompt="Classify this issue",
                    context={},
                )

            assert exc_info.value.code == "BEDROCK_TIMEOUT"

    async def test_classify_api_error_raises_bedrock_error(self, classifier):
        """API error should raise BedrockError with BEDROCK_API_ERROR code."""
        from botocore.exceptions import ClientError

        error_response = {"Error": {"Code": "ThrottlingException"}}

        with patch.object(classifier, "_session") as mock_session:
            mock_client = AsyncMock()
            mock_client.converse.side_effect = ClientError(
                error_response, "Converse"
            )
            mock_session.client.return_value.__aenter__.return_value = mock_client

            with pytest.raises(BedrockError) as exc_info:
                await classifier.classify(
                    prompt="Classify this issue",
                    context={},
                )

            assert exc_info.value.code == "BEDROCK_API_ERROR"
            assert "ThrottlingException" in exc_info.value.details.get("error_code", "")


class TestClassificationResultSchema:
    """Tests for ClassificationResult schema."""

    def test_camel_case_serialization(self):
        """Response fields should serialize to camelCase."""
        result = ClassificationResult(
            issue_type="space_access",
            confidence=0.85,
            extracted_entities={"space_name": "Marketing"},
            tool=None,
        )
        data = result.model_dump(by_alias=True)

        assert "issueType" in data
        assert "extractedEntities" in data
        assert "issue_type" not in data

    def test_confidence_validation(self):
        """Confidence must be between 0.0 and 1.0."""
        from pydantic import ValidationError

        with pytest.raises(ValidationError):
            ClassificationResult(
                issue_type="test",
                confidence=1.5,  # Invalid: > 1.0
                extracted_entities={},
            )

    def test_tool_optional(self):
        """Tool field should be optional."""
        result = ClassificationResult(
            issue_type="space_access",
            confidence=0.9,
            extracted_entities={},
        )
        assert result.tool is None


@pytest.mark.bedrock_real
class TestBedrockRealAPI:
    """Real Bedrock API tests - skipped by default."""

    async def test_real_classification(self):
        """Test with real Bedrock API (requires AWS credentials)."""
        import os

        if not os.getenv("RUN_REAL_BEDROCK_TESTS"):
            pytest.skip("Skipping real Bedrock test")

        classifier = BedrockClassifier(
            region="us-east-1",
            model_id="anthropic.claude-opus-4-20250514-v1:0",
        )

        result = await classifier.classify(
            prompt='Classify this user issue: "I cannot access the Marketing space in Confluence". Return JSON with issue_type, confidence (0-1), and extracted_entities.',
            context={"tool": "confluence"},
        )

        assert result.issue_type != "unknown"
        assert result.confidence > 0.0
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ..core.config import settings`)
3. **External imports:** Always absolute (`from fastapi import Depends`)
4. **Async:** Only use `async def` when function contains `await`
5. **Services:** Register via `Depends()` with `@lru_cache` factories
6. **Errors:** Raise typed `AppError` subclasses - NEVER return error responses manually
7. **Logging:** Use structlog with context binding

### Project Structure After Implementation

```
app/
├── api/
│   ├── __init__.py
│   ├── deps.py               # UPDATED: Added get_bedrock_service
│   └── routes/
│       ├── health.py
│       └── session.py
├── core/
│   ├── config.py            # Verify: aws_region, bedrock_model_id fields
│   ├── exceptions.py        # Already has: BedrockError
│   ├── error_handlers.py
│   └── logging.py
├── schemas/
│   ├── __init__.py          # UPDATED: Added ClassificationResult export
│   ├── base.py
│   ├── classification.py    # NEW: ClassificationResult schema
│   └── session.py
├── services/
│   ├── __init__.py          # UPDATED: Added BedrockClassifier export
│   └── bedrock.py           # NEW: BedrockClassifier service
└── main.py

tests/
├── services/
│   ├── __init__.py
│   └── test_bedrock.py      # NEW: Bedrock service tests
├── schemas/
│   └── test_classification.py  # NEW: Optional schema tests
```

### Dependencies

Verify these are in `requirements.txt`:
- `aioboto3==13.3.0` - Async AWS SDK
- `boto3-stubs[bedrock-runtime]==1.42.28` - Type stubs (dev only)

No new dependencies required - aioboto3 should already be present.

### Settings Verification

Confirm `app/core/config.py` has:
```python
# AWS / Bedrock
aws_region: str = "us-east-1"
bedrock_model_id: str = "anthropic.claude-opus-4-20250514-v1:0"
bedrock_timeout_seconds: int = 10
```

If missing, add these fields.

### Git Commit Pattern

Epic 2a belongs to TOOLS-377 (same ticket as Epic 1):
```
[TOOLS-377] feat(bedrock): add BedrockClassifier service for AI classification
```

### Important Notes

1. **This story enables all AI classification for the portal** - Maria and David journeys depend on this
2. **Response parsing assumes Claude returns JSON** - prompt engineering in later stories will ensure this
3. **Temperature 0.3** is used for classification (more deterministic than creative tasks)
4. **The `@lru_cache` pattern** creates singleton per Lambda cold start - acceptable tradeoff

### Web Research Notes

**aioboto3 Converse API (2025/2026):**
- The `converse()` method is the recommended way to call Claude models on Bedrock
- Supports structured messages with role and content
- Response structure: `response["output"]["message"]["content"][0]["text"]`
- inferenceConfig supports: maxTokens, temperature, topP, stopSequences

**Claude Opus 4 Model ID (2026):**
- Model ID: `anthropic.claude-opus-4-20250514-v1:0`
- Supports tool use, but we're using simple text classification initially
- Max output tokens: up to 4096 for classification is overkill, 1024 is plenty

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#AI Provider]
- [Source: _bmad-output/planning-artifacts/architecture.md#Async Architecture Decision]
- [Source: _bmad-output/planning-artifacts/architecture.md#Dependency Injection Patterns]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.1]
- [Source: _bmad-output/project-context.md#Python Rules]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-1/stories/1-8-session-restore-endpoint.md]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A - Implementation proceeded without blocking issues

### Completion Notes List

- ✅ Created `ClassificationResult` schema with camelCase serialization, confidence validation (0.0-1.0), and optional tool field
- ✅ Created `BedrockClassifier` service with aioboto3 async client, converse API integration, and JSON response parsing
- ✅ Implemented error handling for `ClientError` (BEDROCK_API_ERROR) and `TimeoutError` (BEDROCK_TIMEOUT) with structlog logging
- ✅ Registered `get_bedrock_service()` dependency injection with `@lru_cache` singleton pattern
- ✅ Added comprehensive unit tests (21 tests in test_bedrock.py, 9 tests in test_classification.py)
- ✅ Added optional real Bedrock API test marked with `@pytest.mark.bedrock_real`
- ✅ Updated package exports in `app/services/__init__.py` and `app/schemas/__init__.py`
- ✅ All 312 tests pass, ruff lint checks pass

### File List

**New Files:**
- `app/schemas/classification.py` - ClassificationResult schema
- `app/services/bedrock.py` - BedrockClassifier service
- `tests/schemas/test_classification.py` - Classification schema tests (9 tests)
- `tests/services/test_bedrock.py` - Bedrock service tests (15 tests)
- `tests/api/test_deps.py` - Dependency injection tests (3 tests)

**Modified Files:**
- `app/schemas/__init__.py` - Added ClassificationResult export
- `app/services/__init__.py` - Added BedrockClassifier export
- `app/api/deps.py` - Added get_bedrock_service() DI factory

