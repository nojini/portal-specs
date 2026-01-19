# Story 5.6: AI Classification Expansion for Confluence

Status: ready-for-dev

---

## Story

As a **user with a Confluence issue**,
I want **the AI to understand my specific problem type**,
So that **I'm routed to the right flow**.

---

## Acceptance Criteria

### AC1: No Confluence Access Classification

**Given** user selected tool "confluence" and described "I can't access Confluence"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "no_confluence_access"
- `confidence`: score

### AC2: Space Access Classification with Entity Extraction

**Given** user described "I can't edit the Marketing space"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "space_access"
- `confidence`: score
- `extracted_entities`: `{space_name: "Marketing", expected_permission: "Edit"}`

### AC3: Issue Types Include Expected Permission Entity

**Given** the CONFLUENCE_ISSUE_TYPES definition
**When** I examine space_access issue type
**Then** entities include: space_name, expected_permission

### AC4: Mock Default Returns No Access Type

**Given** mock mode is enabled
**When** classifying a Confluence issue
**Then** default mock returns "no_confluence_access" (consistent with other tools)

---

## Tasks / Subtasks

- [ ] **Task 1: Update CONFLUENCE_ISSUE_TYPES** (AC: #3)
  - [ ] 1.1 Add `expected_permission` to space_access entities
  - [ ] 1.2 Add more keywords for no_confluence_access
  - [ ] 1.3 Add more keywords for space_access

- [ ] **Task 2: Update mock default** (AC: #4)
  - [ ] 2.1 Change MOCK_ISSUE_TYPES["confluence"] to "no_confluence_access"

- [ ] **Task 3: Write unit tests**
  - [ ] 3.1 Test space_access has expected_permission entity
  - [ ] 3.2 Test format_issue_types_for_prompt includes expected_permission
  - [ ] 3.3 Test mock returns no_confluence_access for Confluence

- [ ] **Task 4: Verify and finalize**
  - [ ] 4.1 Run full test suite
  - [ ] 4.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 5.5)

**From Story 5.5 (Confluence Flow Expansion):**
- Flows use issue_type="no_confluence_access" and issue_type="space_access"
- Permission selection step added to space_access flow

### Current Issue Type Definition

```python
# Needs update to add expected_permission entity
CONFLUENCE_ISSUE_TYPES: dict[str, IssueTypeConfig] = {
    "no_confluence_access": {
        "description": "User cannot access Confluence at all (login/SSO issues)",
        "entities": [],
        "keywords": ["can't access", "can't login", "no access to confluence"],
    },
    "space_access": {
        "description": "User cannot access a specific Confluence space",
        "entities": ["space_name"],  # ADD: expected_permission
        "keywords": ["can't access space", "no permission", "space access"],
    },
    ...
}
```

### Updated Definition

```python
CONFLUENCE_ISSUE_TYPES: dict[str, IssueTypeConfig] = {
    "no_confluence_access": {
        "description": "User cannot access Confluence at all (login/SSO issues)",
        "entities": [],
        "keywords": [
            "can't access confluence",
            "can't login to confluence",
            "no confluence access",
            "confluence login",
        ],
    },
    "space_access": {
        "description": "User cannot access or has wrong permission for a Confluence space",
        "entities": ["space_name", "expected_permission"],
        "keywords": [
            "can't access space",
            "no permission",
            "space access",
            "can't edit",
            "can't view",
            "need edit access",
            "need admin access",
        ],
    },
    ...
}
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Keep existing issue type names:** Don't rename space_access to missing_space_access (flows depend on current name)

### Git Commit Pattern

```
[TOOLS-377] feat(classification): expand Confluence AI classification
```

### Dependencies

- Story 5.5 (Confluence Flow Expansion) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 5.6]
