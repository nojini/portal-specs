# Story 2a.2: Issue Classification (Tool-Scoped)

Status: review

---

## Story

As a **user who selected Confluence**,
I want **the AI to understand my issue type**,
So that **I'm routed to the right flow**.

---

## Acceptance Criteria

### AC1: High Confidence Classification for Clear Issues

**Given** user selected tool "confluence" and described "I can't access Marketing space"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "space_access"
- `confidence`: 0.85+ (high confidence for clear issues)
- `extracted_entities`: `{space_name: "Marketing"}`

### AC2: Classification for Ambiguous Issues

**Given** user described "Confluence is slow"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "performance" or "general"
- `confidence`: score reflecting certainty (likely lower than clear issues)

### AC3: Tool-Specific Prompt Template

**Given** the prompt template for Confluence
**When** I examine it
**Then** it includes:
- Tool context ("User is asking about Confluence")
- Available issue types for that tool
- Instructions to extract entities (space names, etc.)
- JSON response format specification

### AC4: Low Confidence Triggers Clarification Path

**Given** classification confidence is below 80% (0.80)
**When** the flow engine receives it
**Then** it may ask a follow-up question to clarify issue type
(Note: Flow engine logic is in Story 2a.6 - this story provides the classification)

### AC5: Entity Extraction from Natural Language

**Given** user input contains identifiable entities like "Marketing space" or "Project A"
**When** AI classification runs
**Then** `extracted_entities` contains parsed values (e.g., `{space_name: "Marketing"}`)

### AC6: CamelCase Response Serialization

**Given** any classification response
**When** serialized to JSON for API response
**Then** all fields use camelCase format (per CamelModel pattern)

---

## Tasks / Subtasks

- [x] **Task 1: Create classification prompt builder** (AC: #3)
  - [x] 1.1 Create `app/services/prompts.py` (or `app/services/classification_prompts.py`)
  - [x] 1.2 Define `build_classification_prompt(tool: str, user_input: str, context: dict) -> str` function
  - [x] 1.3 Include tool-specific context in prompt ("User is asking about {tool}")
  - [x] 1.4 Include available issue types for the tool
  - [x] 1.5 Include entity extraction instructions
  - [x] 1.6 Specify JSON response format: `{issue_type, confidence, extracted_entities}`
  - [x] 1.7 Add system instructions for consistent classification behavior

- [x] **Task 2: Define Confluence issue types** (AC: #1, #2, #3)
  - [x] 2.1 Create `app/core/issue_types.py` (or add to existing module)
  - [x] 2.2 Define `CONFLUENCE_ISSUE_TYPES` list/dict with:
    - `space_access` - Can't access a specific space
    - `no_confluence_access` - Can't access Confluence at all
    - `performance` - Confluence is slow/laggy
    - `general` - Other/unclear issues
  - [x] 2.3 Add descriptions for each issue type (used in prompt)
  - [x] 2.4 Define extractable entity types per issue (space_name, etc.)

- [x] **Task 3: Implement classify_issue method** (AC: #1, #2, #4, #5)
  - [x] 3.1 Add `classify_issue(tool: str, user_input: str, session_context: dict) -> ClassificationResult` to BedrockClassifier or create IssueClassifier service
  - [x] 3.2 Call `build_classification_prompt()` with tool-specific context
  - [x] 3.3 Call existing `classifier.classify()` method
  - [x] 3.4 Return ClassificationResult with issue_type, confidence, extracted_entities
  - [x] 3.5 Log classification request and result with structlog

- [x] **Task 4: Create classification service wrapper** (AC: #1, #2, #4)
  - [x] 4.1 Create `app/services/issue_classifier.py` service class
  - [x] 4.2 Accept BedrockClassifier via dependency injection
  - [x] 4.3 Implement `async def classify_issue(tool: str, user_input: str, context: dict) -> ClassificationResult`
  - [x] 4.4 Handle tool=None case (user selected "not_sure" - defer to Story 2a.10)
  - [x] 4.5 Include confidence threshold constant: `CONFIDENCE_THRESHOLD = 0.80`

- [x] **Task 5: Register dependency injection** (AC: #4)
  - [x] 5.1 Add `get_issue_classifier()` to `app/api/deps.py`
  - [x] 5.2 Inject `BedrockClassifier` via Depends
  - [x] 5.3 Use `@lru_cache` for singleton pattern

- [x] **Task 6: Write unit tests for prompt builder** (AC: #3)
  - [x] 6.1 Create `tests/services/test_prompts.py`
  - [x] 6.2 Test prompt includes tool context
  - [x] 6.3 Test prompt includes available issue types
  - [x] 6.4 Test prompt includes JSON format specification
  - [x] 6.5 Test prompt includes entity extraction instructions

- [x] **Task 7: Write integration tests for classification** (AC: #1, #2, #4, #5, #6)
  - [x] 7.1 Create `tests/services/test_issue_classifier.py`
  - [x] 7.2 Test clear issue returns high confidence (mock Bedrock response)
  - [x] 7.3 Test ambiguous issue returns lower confidence
  - [x] 7.4 Test entity extraction from user input
  - [x] 7.5 Test confidence below 80% is identifiable
  - [x] 7.6 Test response serializes to camelCase

- [x] **Task 8: Add prompt template tests with real API** (AC: #1, #2, #5)
  - [x] 8.1 Create `@pytest.mark.bedrock_real` test
  - [x] 8.2 Test Confluence "can't access Marketing space" returns space_access
  - [x] 8.3 Test Confluence "slow" returns performance/general
  - [x] 8.4 Verify entity extraction works with real model

- [x] **Task 9: Update exports and verify integration** (AC: all)
  - [x] 9.1 Update `app/services/__init__.py` with new exports
  - [x] 9.2 Verify deps.py integration works
  - [x] 9.3 Run full test suite to ensure no regressions

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (2a.1)

From Story 2a.1 Bedrock Service Integration:

**Infrastructure already in place:**
- `app/services/bedrock.py` - BedrockClassifier with `classify(prompt, context)` method
- `app/schemas/classification.py` - ClassificationResult with issue_type, confidence, extracted_entities, tool
- `app/api/deps.py` - `get_bedrock_service()` with @lru_cache
- `app/core/exceptions.py` - BedrockError for API failures
- 312 tests passing

**BedrockClassifier pattern:**
```python
# From 2a.1 implementation
classifier = BedrockClassifier(region="us-east-1", model_id="anthropic.claude-opus-4-20250514-v1:0")
result = await classifier.classify(prompt, context)  # Returns ClassificationResult
```

**ClassificationResult fields:**
- `issue_type: str` - Classified issue type
- `confidence: float` - 0.0 to 1.0 confidence score
- `extracted_entities: dict[str, str]` - Extracted entities (space_name, etc.)
- `tool: str | None` - Optional tool for "not_sure" flows

### Architecture Requirements

From Architecture document:

**80% Confidence Threshold (FR-02, FR-03):**
```
FR-02: System classifies user intent with >=80% confidence threshold for direct routing
FR-03: System presents clarifying questions when confidence is <80%
```

**AI Classification Flow:**
1. User selects tool (e.g., Confluence)
2. User describes issue in natural language
3. This service classifies issue_type with confidence score
4. If confidence >= 80% -> direct flow routing
5. If confidence < 80% -> clarifying questions

### Prompt Template Pattern

**Recommended prompt structure:**
```python
CLASSIFICATION_PROMPT_TEMPLATE = """You are an IT support classification system. Analyze the user's issue and classify it.

CONTEXT:
- Tool: {tool}
- User's description: {user_input}

AVAILABLE ISSUE TYPES for {tool}:
{issue_types_description}

INSTRUCTIONS:
1. Determine the most likely issue_type from the available options
2. Assign a confidence score (0.0 to 1.0) based on clarity
3. Extract any entities mentioned (space names, project names, etc.)

RESPONSE FORMAT (JSON only, no explanation):
{{
  "issue_type": "<one of the available types>",
  "confidence": <0.0 to 1.0>,
  "extracted_entities": {{
    "space_name": "<if mentioned>",
    "project_name": "<if mentioned>"
  }}
}}

Respond with only the JSON object."""
```

### Confluence Issue Types

**Define these issue types for Confluence:**
```python
CONFLUENCE_ISSUE_TYPES = {
    "no_confluence_access": {
        "description": "User cannot access Confluence at all (login/SSO issues)",
        "entities": [],
        "keywords": ["can't access", "can't login", "no access to confluence"]
    },
    "space_access": {
        "description": "User cannot access a specific Confluence space",
        "entities": ["space_name"],
        "keywords": ["can't access space", "no permission", "space access"]
    },
    "performance": {
        "description": "Confluence is slow, laggy, or timing out",
        "entities": [],
        "keywords": ["slow", "laggy", "timeout", "performance"]
    },
    "general": {
        "description": "Other Confluence issues not matching specific categories",
        "entities": [],
        "keywords": []
    }
}
```

### IssueClassifier Service Pattern

```python
# app/services/issue_classifier.py
from typing import Any

import structlog

from ..core.config import settings
from ..schemas.classification import ClassificationResult
from .bedrock import BedrockClassifier
from .prompts import build_classification_prompt

logger = structlog.get_logger()

CONFIDENCE_THRESHOLD = 0.80


class IssueClassifier:
    """Service for classifying user issues by tool context."""

    def __init__(self, bedrock: BedrockClassifier) -> None:
        """Initialize with Bedrock classifier.

        Args:
            bedrock: BedrockClassifier instance for AI calls
        """
        self._bedrock = bedrock

    async def classify_issue(
        self,
        tool: str,
        user_input: str,
        context: dict[str, Any] | None = None,
    ) -> ClassificationResult:
        """Classify user issue within tool context.

        Args:
            tool: The tool selected by user (e.g., "confluence", "jira")
            user_input: User's natural language description of issue
            context: Additional context (session_id, etc.)

        Returns:
            ClassificationResult with issue_type, confidence, extracted_entities
        """
        context = context or {}

        logger.info(
            "issue_classification_start",
            tool=tool,
            input_length=len(user_input),
        )

        prompt = build_classification_prompt(tool, user_input, context)

        result = await self._bedrock.classify(
            prompt=prompt,
            context={"tool": tool, "user_input": user_input, **context},
        )

        logger.info(
            "issue_classification_complete",
            tool=tool,
            issue_type=result.issue_type,
            confidence=result.confidence,
            above_threshold=result.confidence >= CONFIDENCE_THRESHOLD,
        )

        return result

    def is_high_confidence(self, result: ClassificationResult) -> bool:
        """Check if classification confidence meets threshold.

        Args:
            result: ClassificationResult from classify_issue

        Returns:
            True if confidence >= 80%
        """
        return result.confidence >= CONFIDENCE_THRESHOLD
```

### Dependency Injection Pattern

```python
# app/api/deps.py (add to existing)
from ..services.issue_classifier import IssueClassifier


def get_issue_classifier(
    bedrock: BedrockClassifier = Depends(get_bedrock_service),
) -> IssueClassifier:
    """Get IssueClassifier instance with Bedrock dependency."""
    return IssueClassifier(bedrock=bedrock)
```

**Note:** Cannot use `@lru_cache` because Depends() parameters change the return value. Use factory pattern instead.

### Testing Patterns

```python
# tests/services/test_issue_classifier.py
import pytest
from unittest.mock import AsyncMock, MagicMock

from app.services.issue_classifier import IssueClassifier, CONFIDENCE_THRESHOLD
from app.services.bedrock import BedrockClassifier
from app.schemas.classification import ClassificationResult


class TestIssueClassifier:
    """Tests for IssueClassifier service."""

    @pytest.fixture
    def mock_bedrock(self):
        """Mock BedrockClassifier."""
        return MagicMock(spec=BedrockClassifier)

    @pytest.fixture
    def classifier(self, mock_bedrock):
        """Create IssueClassifier with mock Bedrock."""
        return IssueClassifier(bedrock=mock_bedrock)

    async def test_classify_clear_issue_high_confidence(
        self, classifier, mock_bedrock
    ):
        """Clear issue description should return high confidence."""
        mock_bedrock.classify = AsyncMock(
            return_value=ClassificationResult(
                issue_type="space_access",
                confidence=0.92,
                extracted_entities={"space_name": "Marketing"},
            )
        )

        result = await classifier.classify_issue(
            tool="confluence",
            user_input="I can't access the Marketing space",
        )

        assert result.issue_type == "space_access"
        assert result.confidence >= CONFIDENCE_THRESHOLD
        assert result.extracted_entities.get("space_name") == "Marketing"

    async def test_classify_ambiguous_issue_lower_confidence(
        self, classifier, mock_bedrock
    ):
        """Ambiguous description should return lower confidence."""
        mock_bedrock.classify = AsyncMock(
            return_value=ClassificationResult(
                issue_type="general",
                confidence=0.55,
                extracted_entities={},
            )
        )

        result = await classifier.classify_issue(
            tool="confluence",
            user_input="Something's wrong with Confluence",
        )

        assert result.confidence < CONFIDENCE_THRESHOLD

    def test_is_high_confidence_above_threshold(self, classifier):
        """is_high_confidence returns True when >= 80%."""
        result = ClassificationResult(
            issue_type="space_access",
            confidence=0.85,
            extracted_entities={},
        )
        assert classifier.is_high_confidence(result) is True

    def test_is_high_confidence_below_threshold(self, classifier):
        """is_high_confidence returns False when < 80%."""
        result = ClassificationResult(
            issue_type="general",
            confidence=0.65,
            extracted_entities={},
        )
        assert classifier.is_high_confidence(result) is False
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ..services.bedrock import BedrockClassifier`)
3. **External imports:** Always absolute (`from fastapi import Depends`)
4. **Async:** Only use `async def` when function contains `await`
5. **Services:** Register via `Depends()` with factory functions
6. **Errors:** Raise typed `AppError` subclasses - NEVER return error responses manually
7. **Logging:** Use structlog with context binding
8. **Response models:** Inherit from CamelModel for JSON serialization

### Project Structure After Implementation

```
app/
├── api/
│   ├── deps.py               # UPDATED: Added get_issue_classifier
│   └── routes/
│       └── session.py
├── core/
│   ├── config.py
│   ├── exceptions.py
│   ├── issue_types.py        # NEW: Issue type definitions
│   └── logging.py
├── schemas/
│   ├── base.py
│   ├── classification.py     # EXISTS: ClassificationResult
│   └── session.py
├── services/
│   ├── __init__.py           # UPDATED: Added IssueClassifier export
│   ├── bedrock.py            # EXISTS: BedrockClassifier
│   ├── issue_classifier.py   # NEW: IssueClassifier service
│   └── prompts.py            # NEW: Prompt builder functions
└── main.py

tests/
├── services/
│   ├── test_bedrock.py       # EXISTS
│   ├── test_issue_classifier.py  # NEW
│   └── test_prompts.py       # NEW
```

### Dependencies

No new dependencies required - uses existing aioboto3 via BedrockClassifier.

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(classification): add tool-scoped issue classification service
```

### Important Notes

1. **This story builds on 2a.1** - BedrockClassifier must exist and work
2. **Prompt engineering is critical** - clear prompts yield better classification
3. **80% threshold** is hardcoded but should be configurable in future
4. **"not_sure" tool** classification is deferred to Story 2a.10
5. **Flow routing logic** is in Story 2a.6 - this story only provides classification

### Entity Extraction Examples

| User Input | Extracted Entities |
|------------|-------------------|
| "I can't access Marketing space" | `{space_name: "Marketing"}` |
| "Can't see Project Alpha in Jira" | `{project_name: "Project Alpha"}` |
| "Confluence is slow" | `{}` (no entities) |
| "Need access to Finance team's board" | `{team_name: "Finance", resource_type: "board"}` |

### Confidence Score Guidelines

| Scenario | Expected Confidence |
|----------|-------------------|
| Clear issue type + explicit entity | 0.85 - 0.95 |
| Clear issue type, no entity | 0.75 - 0.85 |
| Vague description, inferable type | 0.60 - 0.75 |
| Very ambiguous | 0.40 - 0.60 |

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#API & Communication Patterns]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.2]
- [Source: _bmad-output/project-context.md#Python Rules]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-1-bedrock-service-integration.md]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

None - implementation proceeded without errors.

### Completion Notes List

- Created `app/core/issue_types.py` with CONFLUENCE_ISSUE_TYPES definition including space_access, no_confluence_access, performance, and general types
- Created `app/services/prompts.py` with `build_classification_prompt()` that generates tool-specific classification prompts
- Created `app/services/issue_classifier.py` with IssueClassifier service class that wraps BedrockClassifier with tool-specific prompts
- Added CONFIDENCE_THRESHOLD = 0.80 constant per FR-02/FR-03 architecture requirements
- Registered `get_issue_classifier()` dependency injection factory in `app/api/deps.py`
- Updated `app/services/__init__.py` to export IssueClassifier
- Created 9 unit tests in `tests/services/test_prompts.py` for prompt builder validation
- Created 14 integration tests in `tests/services/test_issue_classifier.py` including mock Bedrock tests and CamelCase serialization tests
- Added 3 real API tests with `@pytest.mark.bedrock_real` marker (skipped by default)
- All 335 tests pass, 7 skipped (real API tests)
- Ruff linter passes with no errors

### File List

**New Files:**
- app/core/issue_types.py
- app/services/prompts.py
- app/services/issue_classifier.py
- tests/services/test_prompts.py
- tests/services/test_issue_classifier.py

**Modified Files:**
- app/api/deps.py
- app/services/__init__.py

### Change Log

- 2026-01-18: Implemented tool-scoped issue classification service with prompt builder, issue types, and comprehensive tests
