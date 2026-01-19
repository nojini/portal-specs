# Story 5.7: E2E Align & Confluence Journey Verification

Status: ready-for-dev

---

## Story

As a **developer**,
I want **to verify Align and Confluence flows work end-to-end**,
So that **I'm confident both tools are fully integrated**.

---

## Acceptance Criteria

### AC1: Jira Align No Access Journey

**Given** Jira Align "no access" journey
**When** I complete the flow via API
**Then** diagnostics run and result shows resolution or ticket

### AC2: Jira Align Missing Resource Access Journey

**Given** Jira Align "missing resource access" journey
**When** I navigate the hierarchical selection (resource type → resource → role)
**Then** diagnostics check current role vs expected
**And** result shows auto-fix or ticket creation

### AC3: Confluence No Access Journey

**Given** Confluence "no access" journey
**When** I complete the flow via API
**Then** diagnostics run and result shows resolution or ticket

### AC4: Confluence Space Access Journey

**Given** Confluence "space access" journey
**When** I select space and expected permission
**Then** diagnostics check current permission vs expected
**And** result shows auto-fix or ticket creation

### AC5: All Tool Flows Route Correctly

**Given** all 3 tools (Confluence, Jira, Jira Align)
**When** I test each via the API
**Then** all flows route correctly and produce expected output

---

## Tasks / Subtasks

- [ ] **Task 1: Add Jira Align e2e test fixtures** (AC: #1, #2)
  - [ ] 1.1 Create mock_bedrock_align_no_access fixture
  - [ ] 1.2 Create mock_bedrock_align_missing_resource fixture
  - [ ] 1.3 Create align_no_access_client fixture
  - [ ] 1.4 Create align_missing_resource_client fixture

- [ ] **Task 2: Add Jira Align e2e test classes** (AC: #1, #2)
  - [ ] 2.1 Create TestAlignNoAccessJourney class
  - [ ] 2.2 Create TestAlignMissingResourceAccessJourney class
  - [ ] 2.3 Add tests for tool selection and flow routing

- [ ] **Task 3: Add Confluence e2e test fixtures** (AC: #3, #4)
  - [ ] 3.1 Create mock_bedrock_confluence_no_access fixture
  - [ ] 3.2 Update existing confluence space_access tests

- [ ] **Task 4: Add Confluence e2e test classes** (AC: #3, #4)
  - [ ] 4.1 Create TestConfluenceNoAccessJourney class
  - [ ] 4.2 Update TestMariaJourney to be more explicit about space_access

- [ ] **Task 5: Add all-tools verification test** (AC: #5)
  - [ ] 5.1 Create TestAllToolsFlowRouting class
  - [ ] 5.2 Test each tool routes to correct flow

- [ ] **Task 6: Verify and finalize**
  - [ ] 6.1 Run full test suite
  - [ ] 6.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 4.7)

**From Story 4.7 (Jira E2E Tests):**
- Pattern: Mock BedrockClassifier fixtures
- TestClient with dependency override for get_bedrock_service
- Test classes for each journey type
- Verify progress tracking and flow routing

### Fixture Pattern

```python
@pytest.fixture
def mock_bedrock_align_no_access() -> MagicMock:
    """Mock BedrockClassifier for Jira Align no_access flow."""
    mock = MagicMock(spec=BedrockClassifier)
    mock.classify = AsyncMock(
        return_value=ClassificationResult(
            issue_type="no_align_access",
            confidence=0.90,
            extracted_entities={},
            tool="jira_align",
        )
    )
    return mock

@pytest.fixture
def align_no_access_client(mock_bedrock_align_no_access: MagicMock) -> TestClient:
    """Test client with mocked Bedrock for no_align_access."""
    app.dependency_overrides[get_bedrock_service] = lambda: mock_bedrock_align_no_access
    with TestClient(app) as test_client:
        yield test_client
    app.dependency_overrides.clear()
```

### Test Class Pattern

```python
class TestAlignNoAccessJourney:
    """E2E tests for Jira Align no access journey."""

    def test_select_align_tool(self, align_no_access_client: TestClient):
        """Select Jira Align tool and get describe issue prompt."""
        start_response = align_no_access_client.post("/api/session/start")
        session_id = start_response.json()["sessionId"]

        response = align_no_access_client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "jira_align"},
        )
        assert response.status_code == 200
        data = response.json()

        assert data["input"]["id"] == "issue_description"
        assert "Jira Align" in data["message"]
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Follow existing patterns:** Use same fixture/test class structure as Jira tests
3. **Tool values:** Use "jira_align" for Jira Align tool selection

### Git Commit Pattern

```
[TOOLS-377] test(e2e): add Align and Confluence journey verification
```

### Dependencies

- Story 5.4 (Jira Align Flow Definitions) - COMPLETED
- Story 5.5 (Confluence Flow Expansion) - COMPLETED
- Story 5.6 (AI Classification Expansion) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 5.7]
