# Story 4.3: AI Classification for Jira

Status: completed

---

## Story

As a **user with a Jira issue**,
I want **the AI to understand my specific problem type**,
So that **I'm routed to the right Jira flow**.

---

## Acceptance Criteria

### AC1: No Jira Access Classification

**Given** user selected tool "jira" and described "I can't access Jira"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "no_jira_access"
- `confidence`: 0.85+ (high confidence for clear issues)

### AC2: Missing Project Access Classification with Entity Extraction

**Given** user described "I can't see Project A" or "I need Developer access to Project B"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "missing_project_access"
- `confidence`: score
- `extracted_entities`: `{project_name: "...", expected_role: "..."}` (if mentioned)

### AC3: Jira-Specific Prompt Template

**Given** the prompt template for Jira
**When** I examine it
**Then** it includes:
- Tool context ("User is asking about Jira")
- Available issue types for Jira: no_jira_access, missing_project_access, general
- Instructions to extract entities (project names, roles, etc.)
- JSON response format specification

### AC4: Low Confidence Triggers Clarification Path

**Given** classification confidence is below 80% (0.80)
**When** the flow engine receives it
**Then** it may ask a follow-up question to clarify issue type
(Note: Flow engine logic is in Story 2a.6 - this story provides the classification)

### AC5: Entity Extraction for Jira

**Given** user input contains identifiable entities like "Project Alpha" or "Developer role"
**When** AI classification runs
**Then** `extracted_entities` contains parsed values (e.g., `{project_name: "Project Alpha", expected_role: "Developer"}`)

### AC6: CamelCase Response Serialization

**Given** any classification response
**When** serialized to JSON for API response
**Then** all fields use camelCase format (per CamelModel pattern)

---

## Tasks / Subtasks

- [ ] **Task 1: Add Jira issue types** (AC: #1, #2, #3)
  - [ ] 1.1 Open `app/core/issue_types.py`
  - [ ] 1.2 Add `JIRA_ISSUE_TYPES` dictionary with:
    - `no_jira_access` - User cannot access Jira at all
    - `missing_project_access` - User expects a role on a project but doesn't have it
    - `general` - Other Jira issues
  - [ ] 1.3 Add descriptions and extractable entities per type
  - [ ] 1.4 Add keywords for each issue type

- [ ] **Task 2: Update prompt builder for Jira** (AC: #3, #5)
  - [ ] 2.1 Open `app/services/prompts.py`
  - [ ] 2.2 Update `build_classification_prompt()` to handle tool="jira"
  - [ ] 2.3 Include Jira-specific entity types (project_name, expected_role)
  - [ ] 2.4 Ensure prompt includes Jira issue type descriptions

- [ ] **Task 3: Write unit tests for Jira issue types** (AC: #1, #2, #3)
  - [ ] 3.1 Add tests in `tests/core/test_issue_types.py`
  - [ ] 3.2 Test JIRA_ISSUE_TYPES has required keys
  - [ ] 3.3 Test each type has description and entities

- [ ] **Task 4: Write unit tests for Jira prompt** (AC: #3, #5)
  - [ ] 4.1 Add tests in `tests/services/test_prompts.py`
  - [ ] 4.2 Test prompt includes Jira tool context
  - [ ] 4.3 Test prompt includes Jira issue types
  - [ ] 4.4 Test prompt includes Jira entity extraction instructions

- [ ] **Task 5: Write integration tests for Jira classification** (AC: #1, #2, #4, #5, #6)
  - [ ] 5.1 Add tests in `tests/services/test_issue_classifier.py`
  - [ ] 5.2 Test "can't access Jira" returns no_jira_access with high confidence
  - [ ] 5.3 Test "need access to Project A" returns missing_project_access
  - [ ] 5.4 Test entity extraction for project name
  - [ ] 5.5 Test entity extraction for expected role
  - [ ] 5.6 Test ambiguous Jira description returns lower confidence
  - [ ] 5.7 Test response serializes to camelCase

- [ ] **Task 6: Add real API tests (optional, skipped by default)** (AC: #1, #2, #5)
  - [ ] 6.1 Add `@pytest.mark.bedrock_real` tests
  - [ ] 6.2 Test Jira "can't access Jira" returns no_jira_access
  - [ ] 6.3 Test Jira "need Developer access to Project A" extracts entities

- [ ] **Task 7: Verify integration** (AC: all)
  - [ ] 7.1 Run full test suite to ensure no regressions
  - [ ] 7.2 Verify ruff linter passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 4.2)

From Story 4.2 (Jira Options Endpoint):

**Infrastructure already in place:**
- `app/services/tools/jira.py` - JiraClient with `get_projects()` method
- `app/api/deps.py` - `get_jira_client()` DI factory
- `app/schemas/jira.py` - JiraProject schema
- Mock projects: PROJ_A, PROJ_B, PROJ_C

### Story 2a.2 Pattern (Confluence Classification)

From Story 2a.2 (Issue Classification Tool-Scoped) - use as pattern:

**Existing infrastructure:**
- `app/core/issue_types.py` - Contains CONFLUENCE_ISSUE_TYPES
- `app/services/prompts.py` - Contains `build_classification_prompt()`
- `app/services/issue_classifier.py` - IssueClassifier service
- `app/api/deps.py` - `get_issue_classifier()` DI factory
- CONFIDENCE_THRESHOLD = 0.80

**CONFLUENCE_ISSUE_TYPES pattern:**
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

### Recommended Jira Issue Types

**Add to `app/core/issue_types.py`:**
```python
JIRA_ISSUE_TYPES = {
    "no_jira_access": {
        "description": "User cannot access Jira at all (login/SSO issues)",
        "entities": [],
        "keywords": ["can't access jira", "can't login to jira", "no jira access", "jira login"]
    },
    "missing_project_access": {
        "description": "User expects a role on a Jira project but doesn't have it",
        "entities": ["project_name", "expected_role"],
        "keywords": ["can't see project", "need access to project", "missing role", "project access", "developer access", "admin access"]
    },
    "general": {
        "description": "Other Jira issues not matching specific categories",
        "entities": [],
        "keywords": []
    }
}
```

### Prompt Builder Update

**Update `app/services/prompts.py` to handle Jira:**
```python
from ..core.issue_types import CONFLUENCE_ISSUE_TYPES, JIRA_ISSUE_TYPES

TOOL_ISSUE_TYPES = {
    "confluence": CONFLUENCE_ISSUE_TYPES,
    "jira": JIRA_ISSUE_TYPES,
    "jira_cloud": JIRA_ISSUE_TYPES,  # Alias
}


def build_classification_prompt(
    tool: str,
    user_input: str,
    context: dict[str, Any] | None = None,
) -> str:
    """Build classification prompt for tool-specific issue classification."""
    issue_types = TOOL_ISSUE_TYPES.get(tool, TOOL_ISSUE_TYPES.get("confluence"))
    # ... rest of function
```

### Testing Pattern

**Add to `tests/services/test_issue_classifier.py`:**
```python
class TestJiraClassification:
    """Tests for Jira issue classification."""

    async def test_classify_no_jira_access(self, classifier, mock_bedrock):
        """Clear 'no access' description returns high confidence."""
        mock_bedrock.classify = AsyncMock(
            return_value=ClassificationResult(
                issue_type="no_jira_access",
                confidence=0.92,
                extracted_entities={},
            )
        )

        result = await classifier.classify_issue(
            tool="jira",
            user_input="I can't access Jira at all",
        )

        assert result.issue_type == "no_jira_access"
        assert result.confidence >= CONFIDENCE_THRESHOLD

    async def test_classify_missing_project_access_with_entities(
        self, classifier, mock_bedrock
    ):
        """Project access issue extracts project name and role."""
        mock_bedrock.classify = AsyncMock(
            return_value=ClassificationResult(
                issue_type="missing_project_access",
                confidence=0.88,
                extracted_entities={
                    "project_name": "Project Alpha",
                    "expected_role": "Developer"
                },
            )
        )

        result = await classifier.classify_issue(
            tool="jira",
            user_input="I need Developer access to Project Alpha",
        )

        assert result.issue_type == "missing_project_access"
        assert result.extracted_entities.get("project_name") == "Project Alpha"
        assert result.extracted_entities.get("expected_role") == "Developer"
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ..core.issue_types import JIRA_ISSUE_TYPES`)
3. **External imports:** Always absolute (`from typing import Any`)
4. **Async:** Only use `async def` when function contains `await`
5. **Services:** Register via `Depends()` with factory functions
6. **Errors:** Raise typed `AppError` subclasses - NEVER return error responses manually
7. **Logging:** Use structlog with context binding
8. **Response models:** Inherit from CamelModel for JSON serialization

### Project Structure After Implementation

```
app/
├── core/
│   └── issue_types.py        # UPDATED: Added JIRA_ISSUE_TYPES
└── services/
    └── prompts.py            # UPDATED: Added Jira support to TOOL_ISSUE_TYPES

tests/
├── core/
│   └── test_issue_types.py   # UPDATED or NEW: Tests for JIRA_ISSUE_TYPES
└── services/
    ├── test_prompts.py       # UPDATED: Added Jira prompt tests
    └── test_issue_classifier.py  # UPDATED: Added Jira classification tests
```

### Dependencies

No new dependencies required - uses existing IssueClassifier and BedrockClassifier infrastructure.

### Git Commit Pattern

Epic 4 belongs to TOOLS-377:
```
[TOOLS-377] feat(classification): add Jira issue types and classification support
```

### Important Notes

1. **Follows 2a.2 pattern** - Mirrors Confluence classification structure
2. **Minimal changes** - Only add JIRA_ISSUE_TYPES and update prompt builder
3. **Entity extraction** - Focus on project_name and expected_role
4. **Used by Story 4.4** - Jira flow definitions will route based on this classification

### Entity Extraction Examples for Jira

| User Input | Expected Classification | Extracted Entities |
|------------|------------------------|-------------------|
| "I can't access Jira" | no_jira_access | `{}` |
| "I can't log in to Jira" | no_jira_access | `{}` |
| "I need access to Project A" | missing_project_access | `{project_name: "Project A"}` |
| "I need Developer access to Project Alpha" | missing_project_access | `{project_name: "Project Alpha", expected_role: "Developer"}` |
| "Can't see Project B in Jira" | missing_project_access | `{project_name: "Project B"}` |
| "Jira is not working" | general | `{}` |

### Confidence Score Guidelines for Jira

| Scenario | Expected Confidence |
|----------|-------------------|
| Clear "no access" statement | 0.85 - 0.95 |
| Clear project + role mention | 0.85 - 0.95 |
| Project mention without role | 0.75 - 0.85 |
| Vague Jira complaint | 0.50 - 0.70 |

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#API Contract]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 4.3]
- [Source: _bmad-output/project-context.md#Python Rules]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-2-issue-classification-tool-scoped.md]
- [Source: _bmad-output/implementation-artifacts/epic-4/stories/4-2-jira-options-endpoint.md]

---

## Dev Agent Record

### Agent Model Used

claude-opus-4-5-20251101

### Debug Log References

None - implementation proceeded without errors.

### Completion Notes List

1. **Added JIRA_ISSUE_TYPES** to `app/core/issue_types.py` with:
   - `no_jira_access` - User cannot access Jira at all
   - `missing_project_access` - User expects a role on a project but doesn't have it (extracts project_name, expected_role)
   - `general` - Other Jira issues
2. **Updated `get_issue_types_for_tool()`** to include "jira" and "jira_cloud" aliases
3. **Updated MOCK_ISSUE_TYPES** in issue_classifier.py to return proper Jira issue types
4. **Created 22 new tests** in `tests/core/test_issue_types.py` for issue type definitions
5. **Added 5 Jira prompt tests** in `tests/services/test_prompts.py`
6. **Added 6 Jira classification tests** in `tests/services/test_issue_classifier.py`
7. **Fixed test isolation** by patching settings.use_mock_services = False to use injected mock Bedrock
8. **All 71 related tests pass** (3 skipped for real API)
9. **Ruff linter passes** with no errors

### File List

**Modified Files:**
- `app/core/issue_types.py` - Added JIRA_ISSUE_TYPES and updated get_issue_types_for_tool
- `app/services/issue_classifier.py` - Updated MOCK_ISSUE_TYPES for Jira
- `tests/services/test_prompts.py` - Added Jira prompt tests
- `tests/services/test_issue_classifier.py` - Added Jira classification tests and patch fixture

**New Files:**
- `tests/core/test_issue_types.py` - Comprehensive tests for issue type definitions

### Change Log

- 2026-01-19: Implemented Jira issue types and classification support per Story 4.3
