# Epic 1: Backend Foundation — Test Design Document

**Generated**: 2026-01-17
**Epic**: 1 — Backend Foundation
**Stories**: 8
**Total Test Scenarios**: 53
**Test Architect**: Murat (TEA)

---

## Executive Summary

Epic 1 establishes the foundational backend infrastructure for the GTO Agile Tooling Portal. This test design identifies **53 test scenarios** across 8 stories, with particular focus on:

- **1 Blocker (Score 9)**: Story 1.7 Session Respond — AI classification is the core functionality
- **5 High-Risk Scenarios (Score 6-8)**: CamelModel serialization, error handling, session endpoints
- **Comprehensive API contract testing**: Ensures frontend compatibility via camelCase JSON

### Risk Distribution

| Priority | Count | Percentage |
|----------|-------|------------|
| P0 (Critical) | 21 | 39.6% |
| P1 (High) | 22 | 41.5% |
| P2 (Medium) | 9 | 17.0% |
| P3 (Low) | 1 | 1.9% |

### Test Level Distribution

| Level | Count | Percentage |
|-------|-------|------------|
| Unit | 26 | 49.1% |
| Integration | 21 | 39.6% |
| API | 6 | 11.3% |

---

## Risk Matrix Reference

| Impact \ Probability | Unlikely (1) | Possible (2) | Likely (3) |
|----------------------|--------------|--------------|------------|
| **Critical (3)**     | 3 MONITOR | 6 MITIGATE | 9 BLOCK |
| **Degraded (2)**     | 2 DOCUMENT | 4 MONITOR | 6 MITIGATE |
| **Minor (1)**        | 1 DOCUMENT | 2 DOCUMENT | 3 MONITOR |

**Threshold Actions:**
- **Score 9 (BLOCK)**: Automatic gate FAIL — must resolve before release
- **Score 6-8 (MITIGATE)**: CONCERNS at gate — requires mitigation plan
- **Score 4-5 (MONITOR)**: Watch closely during implementation
- **Score 1-3 (DOCUMENT)**: Awareness only

---

## Story Risk Assessment

| Story | Title | Prob | Impact | Score | Action |
|-------|-------|------|--------|-------|--------|
| 1.1 | Project Scaffolding & Configuration | 1 | 2 | 2 | DOCUMENT |
| 1.2 | CamelModel Base & Core Schemas | 2 | 3 | 6 | MITIGATE |
| 1.3 | Error Handling Infrastructure | 2 | 3 | 6 | MITIGATE |
| 1.4 | structlog Logging Setup | 1 | 2 | 2 | DOCUMENT |
| 1.5 | Health Endpoint | 1 | 1 | 1 | DOCUMENT |
| 1.6 | Session Start Endpoint | 2 | 3 | 6 | MITIGATE |
| 1.7 | Session Respond Endpoint | 3 | 3 | **9** | **BLOCK** |
| 1.8 | Session Restore Endpoint | 2 | 2 | 4 | MONITOR |

---

## Test Scenarios

### Story 1.1: Project Scaffolding & Configuration

**Risk Score**: 2 (DOCUMENT)
**Test Focus**: Config validation, startup smoke test

| ID | Scenario | Level | Priority | Risk |
|----|----------|-------|----------|------|
| 1.1-UNIT-001 | Settings loads from environment variables | Unit | P2 | 2 |
| 1.1-UNIT-002 | Settings validates required fields (servicenow_url, etc.) | Unit | P1 | 4 |
| 1.1-UNIT-003 | Settings provides sensible defaults | Unit | P3 | 1 |
| 1.1-INT-001 | App starts with valid .env file | Integration | P1 | 4 |

**Test Implementation Notes:**
- Use `pydantic-settings` validation errors for required field tests
- Mock environment variables in unit tests
- Integration test should verify FastAPI app instantiation

---

### Story 1.2: CamelModel Base & Core Schemas

**Risk Score**: 6 (MITIGATE)
**Test Focus**: JSON serialization contract with frontend

| ID | Scenario | Level | Priority | Risk |
|----|----------|-------|----------|------|
| 1.2-UNIT-001 | CamelModel serializes snake_case to camelCase | Unit | P0 | 6 |
| 1.2-UNIT-002 | CamelModel deserializes camelCase to snake_case | Unit | P0 | 6 |
| 1.2-UNIT-003 | SessionResponse includes all required fields | Unit | P1 | 4 |
| 1.2-UNIT-004 | InputSpec validates type enum (text, select, etc.) | Unit | P1 | 4 |
| 1.2-UNIT-005 | ResultItem status enum validates correctly | Unit | P1 | 4 |
| 1.2-UNIT-006 | ProgressInfo calculates correct step numbers | Unit | P2 | 2 |

**Test Implementation Notes:**
```python
# Example: 1.2-UNIT-001
def test_camel_model_serializes_to_camel_case():
    class TestModel(CamelModel):
        session_id: str
        current_step: int

    model = TestModel(session_id="abc123", current_step=1)
    json_data = model.model_dump(by_alias=True)

    assert "sessionId" in json_data
    assert "currentStep" in json_data
    assert "session_id" not in json_data
```

**Mitigation Required**: Frontend team must validate generated types match expected camelCase format

---

### Story 1.3: Error Handling Infrastructure

**Risk Score**: 6 (MITIGATE)
**Test Focus**: Error response format, auto-ticket creation, email fallback

| ID | Scenario | Level | Priority | Risk |
|----|----------|-------|----------|------|
| 1.3-UNIT-001 | AppError initializes with message, code, details | Unit | P1 | 4 |
| 1.3-UNIT-002 | BedrockError inherits from AppError | Unit | P2 | 2 |
| 1.3-UNIT-003 | ServiceNowError inherits from AppError | Unit | P2 | 2 |
| 1.3-UNIT-004 | ToolAPIError inherits from AppError | Unit | P2 | 2 |
| 1.3-INT-001 | Global handler catches AppError and returns JSON | Integration | P0 | 6 |
| 1.3-INT-002 | Global handler triggers auto-ticket on AppError | Integration | P0 | 6 |
| 1.3-INT-003 | Global handler falls back to email on ServiceNowError | Integration | P0 | 6 |
| 1.3-INT-004 | ErrorResponse includes ticket info when created | Integration | P1 | 4 |
| 1.3-INT-005 | ErrorResponse includes fallback_action when ticket fails | Integration | P1 | 4 |

**Test Implementation Notes:**
```python
# Example: 1.3-INT-002
@pytest.mark.asyncio
async def test_global_handler_creates_ticket_on_app_error(
    test_client: AsyncClient,
    mock_servicenow_client: Mock,
):
    mock_servicenow_client.create_ticket.return_value = TicketInfo(
        ticket_id="INC001234",
        url="https://servicenow/INC001234"
    )

    # Trigger endpoint that raises AppError
    response = await test_client.post("/test/trigger-error")

    assert response.status_code == 500
    data = response.json()
    assert data["ticket"]["ticketId"] == "INC001234"
    mock_servicenow_client.create_ticket.assert_called_once()
```

**Mitigation Required**: ServiceNow API credentials must be available for integration tests (mock in unit tests, real in staging)

---

### Story 1.4: structlog Logging Setup

**Risk Score**: 2 (DOCUMENT)
**Test Focus**: Log format, context binding

| ID | Scenario | Level | Priority | Risk |
|----|----------|-------|----------|------|
| 1.4-UNIT-001 | Logger outputs JSON format | Unit | P1 | 4 |
| 1.4-UNIT-002 | Logger includes timestamp in ISO format | Unit | P2 | 2 |
| 1.4-UNIT-003 | contextvars.bind_contextvars adds session_id | Unit | P1 | 4 |
| 1.4-UNIT-004 | Log levels (info, warning, error) work correctly | Unit | P2 | 2 |

**Test Implementation Notes:**
- Capture log output in tests using `structlog.testing.capture_logs()`
- Verify JSON structure is CloudWatch-compatible

---

### Story 1.5: Health Endpoint

**Risk Score**: 1 (DOCUMENT)
**Test Focus**: Liveness probe for monitoring

| ID | Scenario | Level | Priority | Risk |
|----|----------|-------|----------|------|
| 1.5-API-001 | GET /health returns 200 OK | API | P1 | 2 |
| 1.5-API-002 | GET /health returns status: "healthy" | API | P2 | 1 |
| 1.5-API-003 | GET /health responds under 100ms | API | P2 | 2 |

**Test Implementation Notes:**
- Simple endpoint, minimal testing overhead
- Include performance assertion for baseline

---

### Story 1.6: Session Start Endpoint (Tool-First)

**Risk Score**: 6 (MITIGATE)
**Test Focus**: Session initialization, tool dropdown, progress tracking

| ID | Scenario | Level | Priority | Risk |
|----|----------|-------|----------|------|
| 1.6-UNIT-001 | SessionStartRequest validates optional tool field | Unit | P1 | 4 |
| 1.6-UNIT-002 | Session ID is UUID format | Unit | P2 | 2 |
| 1.6-INT-001 | POST /session/start returns sessionId | Integration | P0 | 6 |
| 1.6-INT-002 | POST /session/start returns message prompting tool selection | Integration | P0 | 6 |
| 1.6-INT-003 | POST /session/start returns input spec for tool dropdown | Integration | P0 | 6 |
| 1.6-INT-004 | POST /session/start with tool param skips tool selection | Integration | P1 | 4 |
| 1.6-INT-005 | POST /session/start returns progress (step 1 of N) | Integration | P1 | 4 |
| 1.6-API-001 | POST /session/start returns camelCase JSON | API | P0 | 6 |
| 1.6-API-002 | POST /session/start responds under 500ms | API | P1 | 4 |

**Test Implementation Notes:**
```python
# Example: 1.6-INT-003
@pytest.mark.asyncio
async def test_session_start_returns_tool_dropdown(test_client: AsyncClient):
    response = await test_client.post("/api/session/start", json={})

    assert response.status_code == 200
    data = response.json()

    # Verify input spec for tool selection
    assert data["input"]["id"] == "tool"
    assert data["input"]["type"] == "select"
    assert len(data["input"]["options"]) >= 4  # Jira, Confluence, Miro, Jira Align
```

**Mitigation Required**: Ensure tool options are loaded correctly from configuration

---

### Story 1.7: Session Respond Endpoint

**Risk Score**: 9 (BLOCK) — CRITICAL
**Test Focus**: AI classification, confidence routing, error resilience

| ID | Scenario | Level | Priority | Risk |
|----|----------|-------|----------|------|
| 1.7-UNIT-001 | SessionRespondRequest validates sessionId required | Unit | P0 | 6 |
| 1.7-UNIT-002 | SessionRespondRequest validates tool required | Unit | P0 | 6 |
| 1.7-UNIT-003 | SessionRespondRequest validates latestAnswer required | Unit | P0 | 6 |
| 1.7-UNIT-004 | SessionRespondRequest validates 10-char minimum context | Unit | P0 | 6 |
| 1.7-INT-001 | POST /session/respond classifies intent via Bedrock | Integration | P0 | 9 |
| 1.7-INT-002 | POST /session/respond routes to correct flow on ≥80% confidence | Integration | P0 | 9 |
| 1.7-INT-003 | POST /session/respond returns clarifying question on <80% confidence | Integration | P0 | 9 |
| 1.7-INT-004 | POST /session/respond returns next step input spec | Integration | P0 | 6 |
| 1.7-INT-005 | POST /session/respond updates progress correctly | Integration | P1 | 4 |
| 1.7-INT-006 | POST /session/respond handles Bedrock timeout gracefully | Integration | P0 | 9 |
| 1.7-INT-007 | POST /session/respond raises BedrockError on AI failure | Integration | P0 | 9 |
| 1.7-API-001 | POST /session/respond returns camelCase JSON | API | P0 | 6 |
| 1.7-API-002 | POST /session/respond completes under 6s | API | P0 | 6 |
| 1.7-API-003 | POST /session/respond with invalid sessionId returns 400 | API | P1 | 4 |

**Test Implementation Notes:**
```python
# Example: 1.7-INT-002 (Mock Bedrock for deterministic testing)
@pytest.mark.asyncio
async def test_session_respond_routes_high_confidence(
    test_client: AsyncClient,
    mock_bedrock_service: Mock,
):
    mock_bedrock_service.classify_intent.return_value = Classification(
        issue_type="jira_access",
        confidence=0.92,  # Above 80% threshold
        reasoning="User mentions Jira access issues"
    )

    response = await test_client.post("/api/session/respond", json={
        "sessionId": "test-session-123",
        "tool": "jira",
        "answers": {},
        "latestAnswer": "I cannot access my Jira project"
    })

    assert response.status_code == 200
    data = response.json()

    # Verify routing to correct flow
    assert "jira_access" in data["message"].lower() or data["progress"]["stepId"] == "jira_access_step_1"
```

```python
# Example: 1.7-INT-006 (Timeout handling)
@pytest.mark.asyncio
async def test_session_respond_handles_bedrock_timeout(
    test_client: AsyncClient,
    mock_bedrock_service: Mock,
):
    mock_bedrock_service.classify_intent.side_effect = asyncio.TimeoutError()

    response = await test_client.post("/api/session/respond", json={
        "sessionId": "test-session-123",
        "tool": "jira",
        "answers": {},
        "latestAnswer": "I need help with Jira"
    })

    assert response.status_code == 500
    data = response.json()
    assert data["code"] == "BEDROCK_ERROR"
    assert data["ticket"] is not None  # Auto-ticket created
```

**CRITICAL MITIGATION REQUIRED:**
1. Mock Bedrock responses for unit/integration tests
2. Use `pytest.mark.bedrock_real` marker for optional real API tests
3. Set timeout handling at service layer (10s Bedrock timeout per architecture)
4. Ensure global error handler creates tickets on Bedrock failures

---

### Story 1.8: Session Restore Endpoint

**Risk Score**: 4 (MONITOR)
**Test Focus**: Page refresh recovery, state continuity

| ID | Scenario | Level | Priority | Risk |
|----|----------|-------|----------|------|
| 1.8-UNIT-001 | SessionRestoreRequest validates sessionId required | Unit | P1 | 4 |
| 1.8-UNIT-002 | SessionRestoreRequest validates tool required | Unit | P1 | 4 |
| 1.8-UNIT-003 | SessionRestoreRequest validates currentStep required | Unit | P1 | 4 |
| 1.8-INT-001 | POST /session/restore returns correct message for step | Integration | P0 | 6 |
| 1.8-INT-002 | POST /session/restore returns input spec for current step | Integration | P0 | 6 |
| 1.8-INT-003 | POST /session/restore preserves collected answers | Integration | P1 | 4 |
| 1.8-INT-004 | POST /session/restore returns previous results | Integration | P1 | 4 |
| 1.8-API-001 | POST /session/restore returns camelCase JSON | API | P0 | 6 |
| 1.8-API-002 | POST /session/restore responds under 500ms | API | P1 | 4 |

**Test Implementation Notes:**
```python
# Example: 1.8-INT-001
@pytest.mark.asyncio
async def test_session_restore_returns_correct_step(test_client: AsyncClient):
    response = await test_client.post("/api/session/restore", json={
        "sessionId": "test-session-123",
        "tool": "jira",
        "answers": {"issue_type": "access"},
        "currentStep": "step_2"
    })

    assert response.status_code == 200
    data = response.json()

    # Verify correct step is returned
    assert data["progress"]["stepId"] == "step_2"
    assert data["input"] is not None  # Input spec for current step
```

---

## Test Coverage Targets

| Category | Target | Rationale |
|----------|--------|-----------|
| P0 Scenarios | 100% | Critical paths — blocks release |
| P1 Scenarios | 100% | High priority — must complete |
| P2 Scenarios | 80% | Medium priority — best effort |
| P3 Scenarios | 50% | Low priority — document gaps |
| Unit Tests | >90% line coverage | Foundation code must be robust |
| Integration Tests | All endpoints | API contracts validated |

---

## Test Infrastructure Requirements

### pytest Configuration

```toml
# pyproject.toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
markers = [
    "bedrock_real: marks tests that call real Bedrock API (opt-in)",
    "servicenow_real: marks tests that call real ServiceNow API (opt-in)",
]
testpaths = ["tests"]
```

### Test Fixtures Required

1. **`test_client`**: AsyncClient for FastAPI app
2. **`mock_bedrock_service`**: Mocked Bedrock classifier
3. **`mock_servicenow_client`**: Mocked ServiceNow ticket creation
4. **`sample_session_data`**: Pre-built session request/response fixtures

### Mock Strategy

| Service | Unit Tests | Integration Tests | Real API Tests |
|---------|------------|-------------------|----------------|
| Bedrock | Mock | Mock | Opt-in (`@pytest.mark.bedrock_real`) |
| ServiceNow | Mock | Mock | Opt-in (`@pytest.mark.servicenow_real`) |
| Tool APIs | Mock | Mock | Deferred to Epic 2 |

---

## Test Execution Order

1. **P0 Unit Tests First** — Fast feedback on critical paths
2. **P0 Integration Tests** — Validate API contracts
3. **P1 Unit Tests** — Secondary priority
4. **P1 Integration Tests** — Secondary API tests
5. **P2/P3 Tests** — If time permits

**Run Commands:**
```bash
# Fast tests (P0 + P1, mocked)
pytest tests/ -m "not bedrock_real and not servicenow_real" -v

# P0 only (smoke)
pytest tests/ -k "P0" -v

# Full suite with real APIs
RUN_REAL_BEDROCK_TESTS=1 pytest tests/ -v
```

---

## Acceptance Criteria Traceability

| AC ID | Story | Test ID(s) |
|-------|-------|------------|
| FR-01: Natural language input | 1.7 | 1.7-INT-001, 1.7-UNIT-004 |
| FR-02: 80% confidence routing | 1.7 | 1.7-INT-002 |
| FR-03: Clarifying questions | 1.7 | 1.7-INT-003 |
| FR-05: API-populated dropdowns | 1.6 | 1.6-INT-003 |
| FR-07: 10-char minimum | 1.7 | 1.7-UNIT-004 |
| FR-12: Auto-ticket creation | 1.3 | 1.3-INT-002 |
| FR-14: Email fallback | 1.3 | 1.3-INT-003 |
| NFR-01: 6s timeout | 1.7 | 1.7-API-002 |
| NFR-03: 500ms UI response | 1.6, 1.8 | 1.6-API-002, 1.8-API-002 |

---

## Gate Decision Criteria

**Epic 1 Release Gate:**

| Criteria | Threshold | Status |
|----------|-----------|--------|
| P0 tests passing | 100% | Required |
| P1 tests passing | 100% | Required |
| Unit test coverage | >90% | Required |
| Integration tests passing | 100% | Required |
| No open BLOCK risks | 0 | Required |
| Mitigations documented for MITIGATE risks | All | Required |

**Expected Gate Decision**: CONCERNS (Score 6-8 risks require mitigation plans)

---

## Next Steps

1. **Create test stubs** during Story 1.1 implementation
2. **Implement fixtures** in `tests/conftest.py`
3. **Write tests alongside code** (TDD where practical)
4. **Run full suite** after each story completion
5. **Update traceability** as acceptance criteria evolve

---

_Generated by Murat (TEA) — Test Architect Agent_
_BMAD Test Design Workflow v1.0_
