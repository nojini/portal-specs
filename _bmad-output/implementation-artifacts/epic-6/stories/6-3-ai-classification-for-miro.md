# Story 6.3: AI Classification for Miro

Status: ready-for-dev

---

## Story

As a **user with a Miro issue**,
I want **the AI to understand my problem type**,
So that **I'm routed to the right flow**.

---

## Acceptance Criteria

### AC1: No Miro Access Classification

**Given** user selected tool "miro" and described "I can't access Miro"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "no_miro_access"
- `confidence`: score

### AC2: Missing Resource Access Classification

**Given** user described "I can't find the Design board"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "missing_resource_access"
- `confidence`: score
- `extracted_entities`: `{resource_type: "board", resource_name: "Design"}`

### AC3: Issue Types Include Required Entities

**Given** the MIRO_ISSUE_TYPES definition
**When** I examine missing_resource_access issue type
**Then** entities include: resource_type, resource_name

### AC4: Mock Default Returns No Access Type

**Given** mock mode is enabled
**When** classifying a Miro issue
**Then** default mock returns "no_miro_access" (consistent with other tools)

---

## Tasks / Subtasks

- [ ] **Task 1: Add MIRO_ISSUE_TYPES** (AC: #1, #2, #3)
  - [ ] 1.1 Define no_miro_access issue type
  - [ ] 1.2 Define missing_resource_access with entities
  - [ ] 1.3 Define general issue type
  - [ ] 1.4 Register miro in tool_issue_types mapping

- [ ] **Task 2: Update mock default** (AC: #4)
  - [ ] 2.1 Change MOCK_ISSUE_TYPES["miro"] to "no_miro_access"

- [ ] **Task 3: Write unit tests**
  - [ ] 3.1 Test get_issue_types_for_tool returns Miro types
  - [ ] 3.2 Test missing_resource_access has correct entities
  - [ ] 3.3 Test mock returns no_miro_access for Miro

- [ ] **Task 4: Verify and finalize**
  - [ ] 4.1 Run full test suite
  - [ ] 4.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 5.3)

**From Story 5.3 (AI Classification for Jira Align):**
- Pattern: Define XXX_ISSUE_TYPES dictionary with IssueTypeConfig
- Register in tool_issue_types mapping in get_issue_types_for_tool
- Update MOCK_ISSUE_TYPES for mock mode

### Issue Type Pattern

```python
MIRO_ISSUE_TYPES: dict[str, IssueTypeConfig] = {
    "no_miro_access": {
        "description": "User cannot access Miro at all (login/SSO issues)",
        "entities": [],
        "keywords": ["can't access miro", "can't login to miro", "no miro access"],
    },
    "missing_resource_access": {
        "description": "User expects access to a Miro resource (board, team) but doesn't have it",
        "entities": ["resource_type", "resource_name"],
        "keywords": [
            "can't find board",
            "can't access board",
            "need board access",
            "can't find team",
            "can't access team",
            "missing board",
        ],
    },
    "general": {
        "description": "Other Miro issues not matching specific categories",
        "entities": [],
        "keywords": [],
    },
}
```

### Registration Pattern

```python
# In get_issue_types_for_tool
tool_issue_types: dict[str, dict[str, IssueTypeConfig]] = {
    "confluence": CONFLUENCE_ISSUE_TYPES,
    "jira": JIRA_ISSUE_TYPES,
    "jira_cloud": JIRA_ISSUE_TYPES,
    "jira_align": JIRA_ALIGN_ISSUE_TYPES,
    "miro": MIRO_ISSUE_TYPES,  # ADD THIS
}
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Keep entity names consistent:** Use resource_type and resource_name (matches Jira Align)

### Git Commit Pattern

```
[TOOLS-377] feat(classification): add Miro AI classification
```

### Dependencies

- Story 6.2 (Miro Options Endpoints) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 6.3]
