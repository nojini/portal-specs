# Story 5.3: AI Classification for Jira Align

Status: ready-for-dev

---

## Story

As a **user with a Jira Align issue**,
I want **the AI to understand my problem type**,
So that **I'm routed to the right flow**.

---

## Acceptance Criteria

### AC1: Classify "no_align_access" Issue

**Given** user selected tool "jira_align" and described "I can't access Jira Align"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "no_align_access"
- `confidence`: score

### AC2: Classify "missing_resource_access" Issue

**Given** user described "I need access to the Platform program"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "missing_resource_access"
- `confidence`: score
- `extracted_entities`: `{resource_type: "program", resource_name: "Platform"}` (if extractable)

### AC3: Align Classification Prompt Includes Correct Issue Types

**Given** the Align classification prompt
**When** I examine it
**Then** it includes Align-specific issue types:
- no_align_access
- missing_resource_access
- general

### AC4: Mock Mode Returns Sensible Default

**Given** mock mode is enabled
**When** classifying a jira_align issue
**Then** it returns `issue_type: "no_align_access"` with high confidence

---

## Tasks / Subtasks

- [ ] **Task 1: Add Jira Align issue types** (AC: #3)
  - [ ] 1.1 Add `JIRA_ALIGN_ISSUE_TYPES` to `app/core/issue_types.py`
  - [ ] 1.2 Define "no_align_access" issue type with description and keywords
  - [ ] 1.3 Define "missing_resource_access" issue type with entity extraction
  - [ ] 1.4 Define "general" fallback issue type

- [ ] **Task 2: Register Jira Align in get_issue_types_for_tool** (AC: #3)
  - [ ] 2.1 Add "jira_align" to the tool_issue_types mapping

- [ ] **Task 3: Update mock default for jira_align** (AC: #4)
  - [ ] 3.1 Update `MOCK_ISSUE_TYPES` in issue_classifier.py to return "no_align_access"

- [ ] **Task 4: Write unit tests**
  - [ ] 4.1 Test issue types are defined for jira_align
  - [ ] 4.2 Test format_issue_types_for_prompt includes align types
  - [ ] 4.3 Test extractable entities include resource_type, resource_name
  - [ ] 4.4 Test mock classification returns no_align_access

- [ ] **Task 5: Verify and finalize**
  - [ ] 5.1 Run full test suite
  - [ ] 5.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 4.3)

**From Story 4.3 (AI Classification for Jira):**
- Pattern: Add issue types dict to `issue_types.py`
- Update `get_issue_types_for_tool()` mapping
- Update `MOCK_ISSUE_TYPES` in `issue_classifier.py`
- Entity extraction for specific issue types

### Jira Align Issue Types Definition

```python
# app/core/issue_types.py

JIRA_ALIGN_ISSUE_TYPES: dict[str, IssueTypeConfig] = {
    "no_align_access": {
        "description": "User cannot access Jira Align at all (login/SSO issues)",
        "entities": [],
        "keywords": ["can't access", "can't login", "no access to align", "jira align login"],
    },
    "missing_resource_access": {
        "description": "User expects a role on a Jira Align resource (portfolio, solution, program, team)",
        "entities": ["resource_type", "resource_name", "expected_role"],
        "keywords": [
            "need access to",
            "can't see",
            "missing role",
            "portfolio access",
            "program access",
            "team access",
            "solution access",
        ],
    },
    "general": {
        "description": "Other Jira Align issues not matching specific categories",
        "entities": [],
        "keywords": [],
    },
}
```

### Update get_issue_types_for_tool

```python
def get_issue_types_for_tool(tool: str) -> dict[str, IssueTypeConfig]:
    tool_issue_types: dict[str, dict[str, IssueTypeConfig]] = {
        "confluence": CONFLUENCE_ISSUE_TYPES,
        "jira": JIRA_ISSUE_TYPES,
        "jira_cloud": JIRA_ISSUE_TYPES,
        "jira_align": JIRA_ALIGN_ISSUE_TYPES,  # ADD THIS
    }
    return tool_issue_types.get(tool, {})
```

### Update Mock Issue Types

```python
# app/services/issue_classifier.py

MOCK_ISSUE_TYPES = {
    "jira": "no_jira_access",
    "jira_cloud": "no_jira_access",
    "jira_align": "no_align_access",  # UPDATE THIS
    "confluence": "space_access",
    "miro": "general",
    "not_sure": "general",
}
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Imports within `app/`:** Always relative
3. **Keywords:** Include common variations of how users describe issues

### Git Commit Pattern

```
[TOOLS-377] feat(classification): add Jira Align AI classification
```

### Dependencies

- Story 4.3 (AI Classification for Jira) - COMPLETED (pattern reference)
- Story 5.1 (Mock Jira Align Adapter) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 5.3]
