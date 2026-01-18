---
stepsCompleted: [step-01-validate-prerequisites, step-02-design-epics, step-03-create-stories, step-04-final-validation]
storiesCompleted: [epic-1, epic-2a, epic-2b, epic-3, epic-4, epic-5, epic-6]
storiesPending: []
inputDocuments:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/architecture.md
project_name: GTO Agile Tooling Portal
date: 2026-01-16
---

# GTO Agile Tooling Portal - Epic Breakdown

## ⚠️ REPO LABELS — READ BEFORE IMPLEMENTING

Each story is labeled with its target repository:
- **[Backend]** — Implement in `gto-agile-tooling-portal-backend`
- **[Frontend]** — Implement in `gto-agile-tooling-portal-frontend`
- **[Both]** — Requires changes in both repos

**STOP** before implementing any story and verify:
1. Check the label on the story
2. Confirm you are in the correct repository
3. If the label doesn't match your current repo, STOP and notify the user

---

## Overview

This document provides the complete epic and story breakdown for GTO Agile Tooling Portal, decomposing the requirements from the PRD and Architecture into implementable stories.

## Requirements Inventory

### Functional Requirements

| ID | Requirement | Category |
|----|-------------|----------|
| FR-01 | Users can describe problems in natural language without selecting IT categories | AI Classification |
| FR-02 | System classifies user intent with ≥80% confidence threshold for direct routing | AI Classification |
| FR-03 | System presents clarifying questions when confidence is <80% | AI Classification |
| FR-04 | System routes to correct tool-specific flow based on classification | AI Classification |
| FR-05 | Users can select projects/spaces from API-populated dropdowns with auto-suggest | User Interface |
| FR-06 | Results Panel displays step-by-step progress with status indicators (complete/in-progress/timeout) | User Interface |
| FR-07 | System enforces minimum 10-character context for "Not sure / Other" flows | User Interface |
| FR-08 | Users can view session results showing resolution path (auto-fix, KB article, or ticket created) | User Interface |
| FR-09 | System executes sequential failure checks (permissions → access → other) without user intervention | Auto-Resolution |
| FR-10 | System auto-fixes resolvable issues via API (e.g., grant Confluence space access) | Auto-Resolution |
| FR-11 | System queries Knowledge Base for SSO/browser issues before escalating; if no relevant KB article found, proceed to ticket creation | Auto-Resolution |
| FR-12 | System creates ServiceNow tickets with tool identified, user description, and clarifying Q&A | ServiceNow |
| FR-13 | Tickets include full session context in work notes (steps attempted, API results) | ServiceNow |
| FR-14 | System provides email fallback with pre-formatted text when ServiceNow API fails | ServiceNow |
| FR-15 | Administrators can access local logs for debugging | Administration |
| FR-16 | Administrators can modify flow definitions in lower environment before promotion | Administration |

### NonFunctional Requirements

| ID | Requirement | Category |
|----|-------------|----------|
| NFR-01 | API requests complete within 6 seconds (95th percentile, measured by backend APM) | Performance |
| NFR-02 | Page initial load completes within 3 seconds (First Contentful Paint) | Performance |
| NFR-03 | Results Panel updates within 500ms of API response | Performance |
| NFR-04 | System maintains ≥99.5% uptime during business hours (6 AM - 8 PM local) | Availability |
| NFR-05 | ServiceNow integration maintains ≥99% ticket creation success rate | Availability |
| NFR-06 | Production deployment requires Azure AD SSO authentication | Security |
| NFR-07 | API endpoints require authenticated session tokens | Security |
| NFR-08 | No PII stored in client-side session data | Security |
| NFR-09 | UI meets WCAG 2.1 Level AA compliance | Accessibility |
| NFR-10 | All interactive elements are keyboard navigable | Accessibility |
| NFR-11 | Full functionality on Chrome, Edge, Firefox (latest 2 versions) | Browser Support |
| NFR-12 | Graceful degradation on Safari (latest version) | Browser Support |
| NFR-13 | System supports 20 concurrent users without performance degradation | Scalability |

### Additional Requirements

**From Architecture - Technical Stack:**
- FastAPI 0.128.0 + Mangum 0.20.0 (Lambda adapter)
- Pydantic 2.12.5 + pydantic-settings 2.7.0
- aioboto3 13.3.0 (async Bedrock), httpx 0.28.1 (async HTTP)
- Amazon Bedrock + Claude Opus 4 for AI intent classification
- structlog for JSON logging with context binding
- ruff 0.9.3 for linting and formatting

**From Architecture - Constraints:**
- Backend-driven architecture — frontend becomes thin render layer
- Stateless backend — session state in LocalStorage only (no database)
- Flow definitions as Python Pydantic models in `app/core/flows/definitions/`
- Async architecture with parallel diagnostic checks via `asyncio.gather()`
- 6-second API timeout threshold, non-blocking continuation

**From Architecture - Implementation Patterns:**
- CamelModel base class for all API responses (auto snake_case → camelCase)
- Error handling auto-creates ServiceNow tickets (no try/except in routes)
- Relative imports within `app/` package
- Tests in `tests/` folder mirroring `app/` structure
- `@lru_cache` DI factories in `app/api/deps.py`
- AppError exception hierarchy with global handler

**From Architecture - Project Structure:**
```
gto-agile-tooling-portal-backend/
├── app/
│   ├── api/routes/         # session.py, options.py, health.py
│   ├── core/               # config.py, flow_engine.py, exceptions.py
│   │   └── flows/definitions/  # Pydantic flow models by tool
│   ├── schemas/            # base.py (CamelModel), session.py, etc.
│   └── services/           # bedrock.py, servicenow.py, diagnostics.py
│       └── tools/          # jira.py, confluence.py, miro.py, align.py
└── tests/                  # Mirrors app/ structure
```

**From Architecture - API Contract:**
- `POST /api/session/start` → Start new session
- `POST /api/session/respond` → Process user response
- `POST /api/session/restore` → Restore session after page refresh
- `GET /api/options/{type}` → Get dropdown options

### FR Coverage Map

| FR | Epic | Notes |
|----|------|-------|
| FR-01 | 2a | Natural language input |
| FR-02 | 2a | 80% confidence routing |
| FR-03 | 2a | Clarifying questions (David's path) |
| FR-04 | 2a → 4 → 5 | Routing expands with each tool |
| FR-05 | 2a (backend) + 2b (frontend) | Split across epics |
| FR-06 | 2b | Results Panel |
| FR-07 | 2a + 2b | Validation in both |
| FR-08 | 2b | Session results view |
| FR-09 | 2a → 4 → 5 | Sequential checks expand |
| FR-10 | 2a → 4 → 5 | Auto-fix expands |
| FR-11 | 6 | KB lookup (later) |
| FR-12 | 2a → 3 | Ticket creation, then hardened |
| FR-13 | 2a → 3 | Work notes, then hardened |
| FR-14 | 3 | Email fallback |
| FR-15 | 1 | Logging (day one) |
| FR-16 | 2a → 6 | Flow definitions expand |

**Coverage:** 16/16 FRs

---

## Epic List

### Epic 1: Backend Foundation
**Goal:** Infrastructure that enables everything else.

**Scope:**
- Project scaffolding (custom setup per Architecture)
- Config with `use_mock_services` toggle
- CamelModel schemas, AppError hierarchy, global exception handler
- structlog JSON logging
- Session endpoints: `/session/start`, `/session/respond`, `/session/restore`
- Health endpoint

**FRs:** Foundation + FR-15 (logging)

**Exit Criteria:** Health endpoint returns 200, session endpoints accept/return valid JSON.

---

### Epic 2a: Backend Vertical Slice (Confluence)
**Goal:** Prove the backend architecture works end-to-end — testable via curl/Postman.

**Scope:**
- **AI Classification:** Real Bedrock integration
  - Maria's path: >80% confidence → direct routing
  - David's path: <80% confidence → clarifying questions → routing
- **Mock Confluence Adapter:** Returns generic spaces
- **Options Endpoint:** `GET /options/confluence/spaces`
- **Flow Engine:** Core step routing logic
- **Flow Definition Template:** Reusable pattern for all flows
- **TWO Flow Definitions:**
  - Confluence space access (permissions → auto-fix)
  - Confluence "not sure" flow (clarifying questions)
- **Mock Diagnostics:** Permissions check, auto-fix simulation
- **Mock ServiceNow:** Ticket creation fallback

**User Journeys Validated:**
- Maria (Clear Intent): "I can't access Marketing space" → AI (>80%) → Flow → Resolution/Ticket
- David (Ambiguous Intent): "Confluence isn't working" → AI (<80%) → Clarifying Q → User selects → Flow → Ticket

**FRs:** FR-01, FR-02, FR-03, FR-04, FR-05 (backend), FR-07, FR-09, FR-10, FR-12, FR-13

**Exit Criteria:** Both journeys work via curl. No frontend needed.

---

### Epic 2b: Frontend Integration
**Goal:** Connect the existing frontend to the working backend.

**Scope:**
- orval codegen for TypeScript types
- Replace frontend mock data with real API calls
- Results Panel displays backend responses
- Session persistence (LocalStorage → `/session/restore`)
- Input validation (10-char minimum) wired to backend

**FRs:** FR-05 (frontend), FR-06, FR-07, FR-08

**Exit Criteria:** Maria and David journeys work in browser. Results Panel shows real progress.

---

### Epic 3: ServiceNow Robustness
**Goal:** Harden the fallback path — tickets are perfect.

**Scope:**
- Ticket schema validation (sample output for Alex)
- Work notes with full session context
- Email fallback when API fails
- Auto-ticket on any AppError

**FRs:** FR-12, FR-13, FR-14 (hardened)

**Exit Criteria:** Sample ticket matches Alex's requirements. Email fallback logs correctly.

---

### Epic 4: Jira Cloud Expansion
**Goal:** Add the second tool with high-volume flows.

**Scope:**
- Mock Jira Cloud adapter
- Options endpoint: `GET /options/jira/projects`
- **Real API Spike (1 story):** Test real Jira API to validate mock assumptions
- Jira flow definitions (8-10 common flows, using Epic 2a template)
- Jira diagnostics (mock)
- AI classification expanded for Jira scenarios

**FRs:** FR-04, FR-05, FR-09, FR-10, FR-11 (expanded)

**Exit Criteria:** Jira flows work end-to-end. Real API spike documents findings.

---

### Epic 5: Jira Align & Miro Expansion
**Goal:** Add remaining tools.

**Scope:**
- Mock Jira Align adapter + options endpoint
- Mock Miro adapter + options endpoint
- Align flow definitions (6 flows)
- Miro flow definitions (8 flows)
- Diagnostics for both (mock)

**FRs:** FR-04, FR-05, FR-16 (expanded)

**Exit Criteria:** All 4 tools have working flows.

---

### Epic 6: Complete Flow Coverage & Polish
**Goal:** Fill in remaining flows, harden edge cases.

**Scope:**
- Remaining Confluence flows
- Remaining Jira flows
- KB lookup integration (mock)
- Edge case handling
- Performance validation (20 concurrent users)

**FRs:** FR-11, FR-16 (complete), NFR-13 (scalability)

**Exit Criteria:** 30+ flows complete. Load test passes.

---

## Epic Summary

| Epic | Focus | Key Deliverable |
|------|-------|-----------------|
| 1 | Foundation | Working session API + logging |
| 2a | Backend Slice | Both user journeys work via curl |
| 2b | Frontend | Both journeys work in browser |
| 3 | ServiceNow | Hardened ticket creation |
| 4 | Jira | Second tool + Real API spike |
| 5 | Align + Miro | All 4 tools working |
| 6 | Complete | 30+ flows, KB lookup, polish |

---

## Design Decisions

**Vertical Slice Approach:** Epics organized to prove end-to-end functionality early rather than building horizontal layers.

**Mock-First Strategy:** All tool APIs and ServiceNow use mocks with generic data. Real Bedrock for AI classification. `use_mock_services` config toggle for future real API integration.

**Split Epic 2:** Backend (2a) and Frontend (2b) separated to allow independent testing and parallel work.

**David's Journey Included:** Clarifying questions flow (<80% confidence) validated in Epic 2a alongside Maria's happy path.

---

## Epic 1: Backend Foundation

**Goal:** Infrastructure that enables everything else.

---

### Story 1.1: Project Scaffolding & Configuration [Backend]

**As a** developer,
**I want** a properly structured FastAPI project with environment configuration,
**So that** I can start building features with consistent patterns.

**Acceptance Criteria:**

**Given** a new developer clones the repository
**When** they run `pip install -r requirements.txt`
**Then** all dependencies install successfully (FastAPI 0.128.0, Pydantic 2.12.5, etc.)

**Given** the project structure exists
**When** I examine the directory layout
**Then** it matches the Architecture spec:
- `app/api/routes/`, `app/core/`, `app/schemas/`, `app/services/`
- `tests/` mirroring `app/` structure
- `requirements.txt`, `requirements-dev.txt`, `pyproject.toml`

**Given** a `.env.example` file exists
**When** I copy it to `.env` and run the app
**Then** pydantic-settings loads configuration with defaults:
- `use_mock_services: bool = True`
- `aws_region: str = "us-east-1"`
- `api_timeout_seconds: int = 6`

**Given** ruff is configured in `pyproject.toml`
**When** I run `ruff check app/`
**Then** it validates against rules: E, F, I, UP, B, ASYNC

---

### Story 1.2: CamelModel Base & Core Schemas [Backend]

**As a** frontend developer,
**I want** API responses in camelCase,
**So that** I can consume them directly without transformation.

**Acceptance Criteria:**

**Given** `app/schemas/base.py` contains CamelModel
**When** a response model inherits from CamelModel with `session_id: str`
**Then** JSON output serializes as `{"sessionId": "..."}`

**Given** I define SessionResponse schema
**When** it includes `session_id`, `message`, `input`, `progress`, `results`, `complete`
**Then** all fields serialize to camelCase and types match Architecture spec

**Given** I define InputSpec schema
**When** it includes `id`, `type`, `label`, `placeholder`, `options`, `required`
**Then** `type` is a Literal["text", "select", "multi-select", "radio"]

**Given** I define ProgressInfo schema
**When** it includes `current_step`, `total_steps`, `step_id`
**Then** all fields serialize correctly

**Given** I define ResultItem schema
**When** it includes `id`, `type`, `description`, `status`, `details`, `timestamp`
**Then** `type` is Literal["selection", "api-call", "action", "ticket", "next-step", "error"]
**And** `status` is Literal["pending", "in-progress", "completed", "failed"] (required, no None)
**And** `pending` is used as initial/default state for all result items

---

### Story 1.3: Error Handling Infrastructure [Backend]

**As a** support team member,
**I want** errors to automatically create tickets,
**So that** no user issue falls through the cracks.

**Acceptance Criteria:**

**Given** `app/core/exceptions.py` defines AppError base class
**When** I create subclasses BedrockError, ServiceNowError, ToolAPIError
**Then** each has `message: str`, `code: str`, `details: dict | None`

**Given** `app/core/error_handlers.py` registers a global handler
**When** any AppError is raised in a route
**Then** the handler catches it and returns ErrorResponse with:
- `error`, `code`, `details`
- `ticket` (placeholder — logs payload until ServiceNow mock exists)
- `fallback_action: "email_support"` if ticket creation fails

**Given** auto-ticket logic is invoked
**When** ServiceNow client doesn't exist yet
**Then** handler logs the ticket payload to structlog and sets `ticket: null`
**And** includes `fallback_action: "email_support"`

**Given** an unhandled exception occurs
**When** it's not an AppError subclass
**Then** it's wrapped in AppError with code "INTERNAL_ERROR" and sanitized details

---

### Story 1.4: structlog Logging Setup [Backend]

**As an** administrator,
**I want** structured JSON logs with session context,
**So that** I can debug issues efficiently.

**Acceptance Criteria:**

**Given** structlog is configured in `app/core/logging.py`
**When** the app starts
**Then** logs output as JSON with timestamp, level, event, and any bound context

**Given** a request arrives with session_id
**When** I bind `session_id` to structlog contextvars
**Then** all subsequent log entries include `session_id` automatically

**Given** I call `logger.info("checking_permissions", tool="confluence")`
**When** the log is written
**Then** output is: `{"event": "checking_permissions", "tool": "confluence", "session_id": "abc123", "timestamp": "..."}`

**Given** an error occurs
**When** it's logged
**Then** the log includes error details and any bound context

---

### Story 1.5: Health Endpoint [Backend]

**As a** DevOps engineer,
**I want** a health check endpoint,
**So that** I can verify the service is running.

**Acceptance Criteria:**

**Given** the app is running
**When** I call `GET /health`
**Then** response is 200 with:
```json
{
  "status": "healthy",
  "version": "0.1.0",
  "timestamp": "2026-01-16T..."
}
```

**Given** the app just started
**When** I call `GET /health` immediately
**Then** it returns 200 (no warm-up dependencies)

---

### Story 1.6: Session Start Endpoint (Tool-First) [Backend]

**As a** user,
**I want** to start a support session by selecting which tool I need help with,
**So that** the system can provide relevant assistance.

**Acceptance Criteria:**

**Given** I call `POST /api/session/start` with empty body
**When** the request is processed
**Then** response includes:
- `sessionId`: UUID generated by backend
- `message`: "Which tool do you need help with?"
- `input`: `{id: "tool_selection", type: "radio", label: "Select a tool", required: true, options: [{value: "jira_cloud", label: "Jira Cloud"}, {value: "jira_align", label: "Jira Align"}, {value: "confluence", label: "Confluence"}, {value: "miro", label: "Miro"}, {value: "not_sure", label: "Not sure"}]}`
- `progress`: `{currentStep: 1, totalSteps: 2, stepId: "tool_selection"}`
- `results`: `[]`
- `complete`: `false`

**Given** I start two sessions
**When** I compare their sessionIds
**Then** they are unique UUIDs

**Given** I call `POST /api/session/start` with `{"tool": "confluence"}`
**When** the request is processed
**Then** session skips tool selection and returns:
- `message`: "What's happening with Confluence?"
- `input`: `{id: "issue_description", type: "text", label: "Describe your issue", required: true}`
- `progress`: `{currentStep: 2, totalSteps: 2, stepId: "describe_issue"}`

---

### Story 1.7: Session Respond Endpoint [Backend]

**As a** user,
**I want** to respond to prompts in my session,
**So that** the system can help me.

**Acceptance Criteria:**

**Given** I have a valid sessionId from `/session/start`
**When** I call `POST /api/session/respond` with:
```json
{
  "sessionId": "abc-123",
  "tool": null,
  "answers": {},
  "latestAnswer": "I can't access Confluence"
}
```
**Then** response includes:
- Same `sessionId`
- `message`: Stub response acknowledging input
- `progress`: Updated step info
- `complete`: `false` (stub)

**Given** I send a respond request with unknown sessionId
**When** the request is processed
**Then** response still works (stateless — backend doesn't persist sessions)

**Given** I send latestAnswer with fewer than 10 characters
**When** input validation runs
**Then** response includes validation error or prompts for more detail (per FR-07)

---

### Story 1.8: Session Restore Endpoint [Backend]

**As a** user who refreshed my browser,
**I want** to restore my session,
**So that** I can continue where I left off.

**Acceptance Criteria:**

**Given** my frontend has LocalStorage state:
```json
{
  "sessionId": "abc-123",
  "tool": "confluence",
  "answers": {"space": "Marketing"},
  "currentStep": "select_space"
}
```
**When** I call `POST /api/session/restore` with that state
**Then** response reconstructs the session:
- Same `sessionId`
- `message`: Appropriate for `currentStep`
- `input`: Next expected input (or null if complete)
- `progress`: Reflects current position

**Given** I call restore with empty/invalid state
**When** the request is processed
**Then** it behaves like `/session/start` (fresh session)

---

## Epic 2a: Backend Vertical Slice (Confluence)

**Goal:** Prove the backend architecture works end-to-end — testable via curl/Postman.

---

### Story 2a.1: Bedrock Service Integration [Backend]

**As a** developer,
**I want** a Bedrock service wrapper,
**So that** I can call Claude for AI classification.

**Acceptance Criteria:**

**Given** `app/services/bedrock.py` contains BedrockClassifier
**When** I instantiate it with region and model_id from config
**Then** it creates an aioboto3 session

**Given** I call `classifier.classify(prompt, context)`
**When** Bedrock responds
**Then** it returns parsed response with classification result

**Given** Bedrock times out or errors
**When** the call fails
**Then** BedrockError is raised with appropriate code and details

**Given** the service is registered in `app/api/deps.py`
**When** I use `Depends(get_bedrock_service)`
**Then** it returns a cached instance via `@lru_cache`

---

### Story 2a.2: Issue Classification (Tool-Scoped) [Backend]

**As a** user who selected Confluence,
**I want** the AI to understand my issue type,
**So that** I'm routed to the right flow.

**Acceptance Criteria:**

**Given** user selected tool "confluence" and described "I can't access Marketing space"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "space_access"
- `confidence`: 0.85+ (high confidence for clear issues)
- `extracted_entities`: `{space_name: "Marketing"}`

**Given** user described "Confluence is slow"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "performance" or "general"
- `confidence`: score reflecting certainty

**Given** the prompt template
**When** I examine it
**Then** it includes:
- Tool context ("User is asking about Confluence")
- Available issue types for that tool
- Instructions to extract entities (space names, etc.)

**Given** classification confidence is below 80%
**When** the flow engine receives it
**Then** it may ask a follow-up question to clarify issue type

---

### Story 2a.3: Mock Confluence Adapter [Backend]

**As a** developer,
**I want** a mock Confluence API client,
**So that** I can test without real API access.

**Acceptance Criteria:**

**Given** `app/services/tools/confluence.py` contains ConfluenceClient
**When** `use_mock_services` is True
**Then** MockConfluenceClient is used instead

**Given** I call `client.get_spaces()`
**When** using mock client
**Then** it returns generic spaces:
```json
[
  {"key": "SPACE_A", "name": "Space A"},
  {"key": "SPACE_B", "name": "Space B"},
  {"key": "SPACE_C", "name": "Space C"}
]
```

**Given** I call `client.check_user_access(space_key, user_email)`
**When** using mock client
**Then** it returns configurable result (pass/fail based on test scenario)

**Given** I call `client.grant_access(space_key, user_email)`
**When** using mock client
**Then** it logs the action and returns success

---

### Story 2a.4: Confluence Options Endpoint [Backend]

**As a** frontend developer,
**I want** an endpoint to fetch Confluence spaces,
**So that** I can populate dropdowns.

**Acceptance Criteria:**

**Given** the app is running
**When** I call `GET /api/options/confluence/spaces`
**Then** response is 200 with:
```json
{
  "options": [
    {"value": "SPACE_A", "label": "Space A"},
    {"value": "SPACE_B", "label": "Space B"},
    {"value": "SPACE_C", "label": "Space C"}
  ]
}
```

**Given** the Confluence client fails
**When** the endpoint handles the error
**Then** it returns 500 with appropriate error response

---

### Story 2a.5: Flow Definition Template & Base Classes [Backend]

**As a** developer,
**I want** Pydantic models for flow definitions,
**So that** I can define flows with type safety.

**Acceptance Criteria:**

**Given** `app/schemas/flow.py` contains FlowDefinition
**When** I define a flow
**Then** it includes:
- `id`: unique flow identifier
- `tool`: which tool this flow belongs to
- `issue_type`: what issue this flow handles
- `steps`: list of Step objects

**Given** Step model exists
**When** I define a step
**Then** it includes:
- `id`: step identifier
- `message`: text to display
- `input`: InputSpec | None
- `action`: ActionSpec | None (diagnostic check, API call, etc.)
- `next_step`: str | None (or conditions for branching)

**Given** ActionSpec model exists
**When** I define an action
**Then** it includes:
- `type`: "diagnostic", "api_call", "auto_fix", "create_ticket"
- `service`: which service to call
- `method`: method name
- `params`: dict of parameters

---

### Story 2a.6: Flow Engine Core Logic [Backend]

**As a** developer,
**I want** a flow engine that executes step logic,
**So that** sessions progress through flows.

**Acceptance Criteria:**

**Given** `app/core/flow_engine.py` contains FlowEngine
**When** I call `engine.get_flow(tool, issue_type)`
**Then** it returns the matching FlowDefinition

**Given** a flow and current step
**When** I call `engine.get_next_step(flow, current_step_id, collected_answers)`
**Then** it evaluates conditions and returns the next Step

**Given** a step has an action
**When** I call `engine.execute_action(action, context)`
**Then** it dispatches to the appropriate service and returns result

**Given** a step has no next_step and no action
**When** the engine processes it
**Then** the flow is considered complete

---

### Story 2a.7: Confluence Space Access Flow [Backend]

**As a** user who can't access a Confluence space,
**I want** the system to check my permissions and fix them,
**So that** I can access the space without waiting for support.

**Acceptance Criteria:**

**Given** the flow definition for "confluence/space_access"
**When** I examine it
**Then** it includes steps:
1. Confirm space (dropdown if not extracted)
2. Check permissions (diagnostic)
3. If fixable → auto-fix → confirm success
4. If not fixable → create ticket

**Given** the user selected "Space A"
**When** diagnostics run
**Then** results show permission check status

**Given** permissions can be auto-fixed
**When** auto-fix runs
**Then** results show "Access granted" and flow completes

**Given** permissions cannot be auto-fixed
**When** flow continues
**Then** it creates a ServiceNow ticket with full context

---

### Story 2a.8: Mock Diagnostics Service [Backend]

**As a** developer,
**I want** a mock diagnostics service,
**So that** I can test different resolution scenarios.

**Acceptance Criteria:**

**Given** `app/services/diagnostics.py` contains DiagnosticsService
**When** I call `service.run_checks(checks, context)`
**Then** it executes checks in parallel via `asyncio.gather()`

**Given** a check takes longer than 6 seconds
**When** timeout is reached
**Then** check returns "timeout" status, flow continues

**Given** mock mode is enabled
**When** I run diagnostics
**Then** results are configurable via test fixtures (pass/fail/timeout)

**Given** multiple checks run
**When** they complete in random order
**Then** results are sorted by predefined order before returning

---

### Story 2a.9: Mock ServiceNow Client [Backend]

**As a** developer,
**I want** a mock ServiceNow client,
**So that** I can test ticket creation without real API.

**Acceptance Criteria:**

**Given** `app/services/servicenow.py` contains ServiceNowClient
**When** `use_mock_services` is True
**Then** MockServiceNowClient is used

**Given** I call `client.create_ticket(ticket_data)`
**When** using mock client
**Then** it:
- Logs the full ticket payload to structlog
- Returns fake ticket info: `{ticket_id: "MOCK-12345", url: "https://mock.service-now.com/MOCK-12345"}`

**Given** the ticket payload
**When** I examine it
**Then** it includes:
- Tool identified
- User description
- All collected answers (Q&A)
- Session history in work notes
- Diagnostic results

---

### Story 2a.10: "Not Sure" Tool Classification [Backend]

**As a** user who doesn't know which tool,
**I want** to describe my problem and have AI figure it out,
**So that** I still get help.

**Acceptance Criteria:**

**Given** user selected "Not sure" as tool
**When** session responds
**Then** next input is free-form text: "Describe what's happening"

**Given** user described "I can't find my Miro board"
**When** AI classification runs with tool=null
**Then** it returns:
- `tool`: "miro"
- `issue_type`: "board_access" (or similar)
- `confidence`: score

**Given** AI cannot determine tool with >60% confidence
**When** classification returns
**Then** session asks clarifying question: "This sounds like it might be about [X]. Is that right?"

---

### Story 2a.11: Wire Session → AI → Flow → Resolution [Backend]

**As a** user,
**I want** my session to flow from tool selection to resolution,
**So that** my issue is handled end-to-end.

**Acceptance Criteria:**

**Given** user completes tool selection (confluence)
**When** they describe their issue
**Then** session:
1. Calls AI classification with tool context
2. Loads matching flow
3. Returns first flow step

**Given** user progresses through flow steps
**When** they provide answers
**Then** session:
1. Executes any step actions (diagnostics, API calls)
2. Adds results to `results[]`
3. Returns next step or completion

**Given** flow reaches ticket creation
**When** ticket is created
**Then** session:
1. Adds ticket info to results
2. Sets `complete: true`
3. Returns final response

---

### Story 2a.12: E2E Journey Tests [Backend]

**As a** developer,
**I want** curl-testable E2E journeys,
**So that** I can verify the vertical slice works.

**Acceptance Criteria:**

**Given** Maria's journey (clear intent, auto-resolved):
```bash
# Start session
curl -X POST /api/session/start
# Select Confluence
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"confluence"}'
# Describe issue
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"I cannot access Space A"}'
# (flow runs diagnostics, auto-fixes)
```
**When** I run these calls
**Then** final response shows:
- `results` with diagnostic checks and auto-fix
- `complete: true` or ticket info

**Given** David's journey (ambiguous, ticket created):
```bash
# Start session
curl -X POST /api/session/start
# Select "Not sure"
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"not_sure"}'
# Describe vague issue
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"Something is broken"}'
# (AI asks clarifying question, user answers, ticket created)
```
**When** I run these calls
**Then** final response shows ticket info in results

---

## Epic 2b: Frontend Integration

**Goal:** Connect the existing frontend to the working backend.

---

### Story 2b.1: API Client Setup with orval [Frontend]

**As a** frontend developer,
**I want** auto-generated TypeScript types and API client from the OpenAPI spec,
**So that** I have type-safe API calls without manual type maintenance.

**Acceptance Criteria:**

**Given** the backend OpenAPI spec is available at `/openapi.json`
**When** I run `npm run generate-api`
**Then** orval generates TypeScript types and client in `src/api/generated/`

**Given** the generated client exists
**When** I import `sessionApi` from the generated module
**Then** I get fully typed methods: `start()`, `respond()`, `restore()`

**Given** the backend schema changes
**When** I regenerate the client
**Then** TypeScript compilation fails if frontend code uses outdated types

**Given** orval config exists in `orval.config.ts`
**When** I examine it
**Then** it targets the backend URL from environment config

---

### Story 2b.2: Session State Management [Frontend]

**As a** user who refreshed my browser,
**I want** my session to persist and restore automatically,
**So that** I don't lose my progress.

**Acceptance Criteria:**

**Given** I'm in an active session
**When** I provide any answer
**Then** session state is saved to LocalStorage: `{sessionId, tool, answers, currentStep}`

**Given** I refresh the browser with saved session state
**When** the app initializes
**Then** it calls `POST /api/session/restore` with the saved state
**And** UI reflects the restored session position

**Given** LocalStorage has no session or invalid state
**When** the app initializes
**Then** it starts fresh via `POST /api/session/start`

**Given** session completes (`complete: true`)
**When** I view the results
**Then** LocalStorage is cleared after user dismisses or navigates away

---

### Story 2b.3: Tool Selection Integration [Frontend]

**As a** user,
**I want** to select a tool and describe my issue,
**So that** the system routes me to the right flow.

**Acceptance Criteria:**

**Given** the app loads fresh (no session)
**When** I land on the page
**Then** it calls `POST /api/session/start` and displays tool selection from response

**Given** I select "Confluence" from the tool options
**When** I submit
**Then** it calls `POST /api/session/respond` with my selection
**And** displays the next prompt from the response

**Given** I select "Not sure"
**When** I submit
**Then** the next screen shows free-text input for describing my issue

**Given** any `/session/respond` call fails
**When** the error is caught
**Then** UI displays error message and allows retry

---

### Story 2b.4: Dynamic Input Rendering [Frontend]

**As a** user,
**I want** the UI to render whatever input type the backend requests,
**So that** I can answer questions in the appropriate format.

**Acceptance Criteria:**

**Given** response includes `input.type: "text"`
**When** UI renders
**Then** a text input field appears with the provided `label` and `placeholder`

**Given** response includes `input.type: "select"` with `options[]`
**When** UI renders
**Then** a dropdown appears populated with backend options

**Given** response includes `input.type: "radio"` with `options[]`
**When** UI renders
**Then** styled buttons appear for each option (single-select behavior)

**Given** response includes `input.type: "multi-select"`
**When** UI renders
**Then** checkboxes appear allowing multiple selections

**Given** `input.required: true`
**When** I try to submit without a value
**Then** validation prevents submission with appropriate message

**Given** `input.required: false`
**When** I submit without a value
**Then** submission proceeds with empty/null answer
**And** a "Skip" or "Continue" option is visible to make this clear

---

### Story 2b.5: Results Panel with Live Status [Frontend]

**As a** user,
**I want** to see step-by-step progress as the system works,
**So that** I know what's happening and what was tried.

**Acceptance Criteria:**

**Given** response includes `results[]` array
**When** UI renders
**Then** Results Panel displays each item with its status indicator

**Given** a result has `status: "in-progress"`
**When** displayed
**Then** it shows a spinner/loading indicator

**Given** a result has `status: "completed"`
**When** displayed
**Then** it shows a success checkmark

**Given** a result has `status: "failed"` or `status: "timeout"`
**When** displayed
**Then** it shows appropriate failure/warning indicator

**Given** response includes `progress: {currentStep, totalSteps}`
**When** displayed
**Then** a progress indicator shows current position (e.g., "Step 2 of 4")

**Given** Results Panel updates within 500ms of API response (NFR-03)
**When** I observe the UI
**Then** updates appear without noticeable delay

---

### Story 2b.6: Input Validation (10-char minimum) [Frontend]

**As a** user describing my issue,
**I want** clear feedback if my description is too short,
**So that** I provide enough context for the system to help me.

**Acceptance Criteria:**

**Given** I'm in a text input step (issue description)
**When** I enter fewer than 10 characters and try to submit
**Then** client-side validation shows "Please provide at least 10 characters"
**And** submission is blocked

**Given** I enter exactly 10 characters
**When** I submit
**Then** validation passes and request is sent to backend

**Given** client-side validation passes but backend returns validation error
**When** response arrives
**Then** UI displays the backend error message

**Given** I'm in a "Not sure / Other" flow
**When** prompted for context
**Then** the 10-character minimum is enforced (per FR-07)

---

### Story 2b.7: E2E Browser Journey Verification [Frontend]

**As a** QA engineer,
**I want** to verify both user journeys work in the browser,
**So that** we're confident the frontend-backend integration is complete.

**Acceptance Criteria:**

**Given** Maria's journey (clear intent):
**When** I:
1. Load the app
2. Select "Confluence"
3. Enter "I can't access Space A"
4. Observe diagnostics run
**Then** Results Panel shows check statuses and resolution (auto-fix or ticket)
**And** session completes with visible outcome

**Given** David's journey (ambiguous intent):
**When** I:
1. Load the app
2. Select "Not sure"
3. Enter "Something with my collaboration tools isn't working"
4. Answer clarifying question
5. Observe flow progression
**Then** Results Panel shows progression through steps
**And** session completes with ticket info visible

**Given** page refresh mid-journey
**When** I refresh after step 2
**Then** session restores and I continue from where I left off

**Given** both journeys complete
**When** I review the Results Panel
**Then** all status indicators render correctly (complete/in-progress/failed)

---

## Epic 3: ServiceNow Robustness

**Goal:** Harden the fallback path — tickets are perfect.

---

### Story 3.1: ServiceNow Ticket Schema & Validation [Backend]

**As a** support team member (Alex),
**I want** tickets created with a consistent, complete schema,
**So that** I can quickly understand and resolve user issues.

**Acceptance Criteria:**

**Given** a ticket is being created
**When** the payload is assembled
**Then** it includes:
- `tool`: Which tool the issue relates to (Jira, Confluence, etc.)
- `issue_type`: Classified issue type
- `user_description`: Original user input
- `clarifying_answers`: All Q&A collected during session
- `user_email`: User's email from SSO
- `session_id`: For correlation with logs

**Given** the ticket payload
**When** validated against Pydantic schema
**Then** missing required fields raise validation error before API call

**Given** a sample ticket is created for Confluence space access
**When** Alex reviews the logged mock payload
**Then** it matches the agreed format and contains all necessary context

**Given** mock ServiceNow client receives a valid payload
**When** ticket creation runs
**Then** full payload is logged to structlog for verification
**And** mock returns `{ticket_id: "MOCK-xxxxx", url: "..."}`

---

### Story 3.2: Work Notes with Full Session Context [Backend]

**As a** support team member,
**I want** work notes that show everything the system tried,
**So that** I don't repeat failed diagnostic steps.

**Acceptance Criteria:**

**Given** a session that ran diagnostic checks
**When** ticket is created
**Then** work notes include:
- Each diagnostic step attempted
- Status of each step (passed/failed/timeout)
- Timestamp of each action
- Any auto-fix attempts and their results

**Given** a session with multiple user interactions
**When** work notes are assembled
**Then** they include chronological session history:
- Tool selection
- Issue description
- Each clarifying question and answer
- Flow steps executed

**Given** an API call was made during diagnostics
**When** work notes are written
**Then** they include sanitized API response (no secrets/tokens)

**Given** work notes exceed ServiceNow field limit
**When** content is too long
**Then** it's truncated with "[truncated]" indicator and most recent info preserved

---

### Story 3.3: Email Fallback on API Failure [Backend]

**As a** user whose issue couldn't create a ticket,
**I want** a pre-formatted email I can send to support,
**So that** my issue still gets tracked.

**Acceptance Criteria:**

**Given** ServiceNow API call fails (timeout, 5xx, auth error)
**When** the error is caught
**Then** response includes `fallback_action: "email_support"`
**And** `fallback_email` object with pre-formatted content

**Given** fallback email is generated
**When** I examine it
**Then** it includes:
- `to`: Support team email address
- `subject`: "[Auto-Generated] {tool} Issue - {issue_type}"
- `body`: Full ticket payload in readable format

**Given** the fallback email content
**When** user copies and sends it
**Then** the email body contains all information needed for support to manually create a ticket

**Given** ServiceNow fails
**When** error is logged
**Then** structlog captures: error details, attempted payload, session_id

---

### Story 3.4: Auto-Ticket on AppError [Backend]

**As a** user who encountered a system error,
**I want** a ticket created automatically,
**So that** my issue is tracked even when things break.

**Acceptance Criteria:**

**Given** any AppError is raised during session processing
**When** the global exception handler catches it
**Then** it attempts to create a ServiceNow ticket with:
- Error code and message
- Stack trace (sanitized)
- Session context at time of failure
- `issue_type`: "system_error"

**Given** an unhandled exception (not AppError subclass)
**When** it bubbles up
**Then** it's wrapped in AppError with code "INTERNAL_ERROR"
**And** auto-ticket is attempted

**Given** auto-ticket creation itself fails
**When** ServiceNow is unavailable
**Then** email fallback is triggered (Story 3.3)
**And** error response includes both error info and fallback email

**Given** auto-ticket succeeds
**When** response is returned to user
**Then** it includes ticket info: `{ticket_id, ticket_url}`
**And** message acknowledges the error and provides ticket reference

---

## Epic 4: Jira Cloud Expansion

**Goal:** Add the second tool with high-volume flows.

---

### Story 4.1: Mock Jira Cloud Adapter [Backend]

**As a** developer,
**I want** a mock Jira Cloud API client,
**So that** I can test Jira flows without real API access.

**Acceptance Criteria:**

**Given** `app/services/tools/jira.py` contains JiraClient
**When** `use_mock_services` is True
**Then** MockJiraClient is used instead

**Given** I call `client.get_projects()`
**When** using mock client
**Then** it returns generic projects:
```json
[
  {"key": "PROJ_A", "name": "Project A"},
  {"key": "PROJ_B", "name": "Project B"},
  {"key": "PROJ_C", "name": "Project C"}
]
```

**Given** I call `client.check_user_access(project_key, user_email)`
**When** using mock client
**Then** it returns configurable result (pass/fail based on test scenario)

**Given** I call `client.get_user_role(project_key, user_email)`
**When** using mock client
**Then** it returns mock role: "Admin", "CPO/PO", "Engineer", "SM/RTE", or null

**Given** I call `client.grant_access(project_key, user_email, role)`
**When** using mock client
**Then** it logs the action and returns success

---

### Story 4.2: Jira Options Endpoint [Backend]

**As a** frontend developer,
**I want** an endpoint to fetch Jira projects,
**So that** I can populate dropdowns.

**Acceptance Criteria:**

**Given** the app is running
**When** I call `GET /api/options/jira/projects`
**Then** response is 200 with:
```json
{
  "options": [
    {"value": "PROJ_A", "label": "Project A"},
    {"value": "PROJ_B", "label": "Project B"},
    {"value": "PROJ_C", "label": "Project C"}
  ]
}
```

**Given** the Jira client fails
**When** the endpoint handles the error
**Then** it returns 500 with appropriate error response

**Given** user types in the project dropdown
**When** auto-suggest is needed
**Then** endpoint supports optional `?search=` query parameter for filtering

---

### Story 4.3: AI Classification for Jira [Backend]

**As a** user with a Jira issue,
**I want** the AI to understand my specific problem type,
**So that** I'm routed to the right Jira flow.

**Acceptance Criteria:**

**Given** user selected tool "jira" and described "I can't access Jira"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "no_jira_access"
- `confidence`: score

**Given** user described "I can't see Project A" or "I need Developer access to Project B"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "missing_project_access"
- `confidence`: score
- `extracted_entities`: `{project_name: "...", expected_role: "..."}` (if mentioned)

**Given** the Jira classification prompt
**When** I examine it
**Then** it includes Jira-specific issue types:
- no_jira_access
- missing_project_access

**Given** ambiguous Jira description
**When** confidence is below 80%
**Then** clarifying question asks user to specify issue category

---

### Story 4.4: Jira Flow Definitions (Core Set) [Backend]

**As a** user with a Jira problem,
**I want** predefined flows for common issues,
**So that** my problem can be diagnosed and resolved.

**Acceptance Criteria:**

**Given** flow definitions exist in `app/core/flows/definitions/jira/`
**When** I examine them
**Then** they include flows for:
1. **No Jira access** — user can't access Jira at all
2. **Missing project access** — user expects a role on a project but doesn't have it

**Given** the "missing project access" flow
**When** user enters it
**Then** it prompts for:
- Project (dropdown from `/options/jira/projects`)
- Expected role (hardcoded dropdown: Admin, CPO/PO, Engineer, SM/RTE)

**Given** project and role are collected
**When** diagnostics run
**Then** it checks user's current role vs expected role
**And** routes to auto-fix or ticket creation

**Given** each flow definition
**When** I examine its structure
**Then** it follows the template from Epic 2a (Story 2a.5)

---

### Story 4.5: Jira Diagnostics (Mock) [Backend]

**As a** developer,
**I want** mock diagnostic checks for Jira,
**So that** I can test different resolution scenarios.

**Acceptance Criteria:**

**Given** Jira diagnostics service exists
**When** I call `service.check_jira_access(user_email)`
**Then** it returns mock result: `{has_access: bool}`

**Given** I call `service.check_project_role(project_key, user_email)`
**When** using mock
**Then** it returns mock result: `{has_access: bool, current_role: str | null}`

**Given** user expects "Engineer" but has no role
**When** diagnostics compare roles
**Then** result indicates role mismatch and required upgrade

**Given** auto-fix is possible
**When** `service.grant_project_role(project_key, user_email, role)` is called
**Then** it logs the action and returns success

**Given** checks run in parallel via `asyncio.gather()` or `asyncio.wait()`
**When** a check exceeds 6 seconds
**Then** it's marked as "timeout" in results and flow continues
**And** the check may complete in background (fire and forget)

---

### Story 4.6: Real Jira API Spike [Backend]

**As a** developer,
**I want** to test the real Jira API,
**So that** I can validate mock assumptions and document integration requirements.

**Acceptance Criteria:**

**Given** temporary Jira API credentials are available
**When** I run the spike script
**Then** it tests:
- Authentication method (API token, OAuth)
- `GET /rest/api/3/project` response structure
- `GET /rest/api/3/myself` for user info
- Permission checking endpoints

**Given** spike results
**When** documented
**Then** documentation includes:
- Actual response schemas vs mock assumptions
- Rate limits observed
- Required scopes/permissions
- Any discrepancies from mock implementation

**Given** discrepancies are found
**When** spike completes
**Then** tickets are created to update mock client if needed

**Given** spike code
**When** reviewed
**Then** it lives in `scripts/spikes/jira_api_spike.py` (not production code)

---

### Story 4.7: E2E Jira Journey Verification [Backend]

**As a** developer,
**I want** to verify Jira flows work end-to-end,
**So that** I'm confident the second tool integration is complete.

**Acceptance Criteria:**

**Given** Jira "no access" journey:
```bash
curl -X POST /api/session/start
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"jira"}'
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"I cannot access Jira at all"}'
```
**When** I run these calls
**Then** response shows:
- AI classification result (no_jira_access)
- Diagnostic check result
- Resolution (auto-fix or ticket)

**Given** Jira "missing project access" journey:
```bash
curl -X POST /api/session/start
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"jira"}'
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"I need Engineer access to Project A"}'
# Select project and role if not extracted
```
**When** I complete the flow via curl
**Then** diagnostics check current role vs expected
**And** result shows auto-fix or ticket creation

**Given** both Jira flow types
**When** tested via curl
**Then** each routes correctly and produces expected output

---

## Epic 5: Jira Align & Confluence Expansion

**Goal:** Add Jira Align and expand Confluence flows.

---

### Story 5.1: Mock Jira Align Adapter [Backend]

**As a** developer,
**I want** a mock Jira Align API client,
**So that** I can test Align flows without real API access.

**Acceptance Criteria:**

**Given** `app/services/tools/align.py` contains AlignClient
**When** `use_mock_services` is True
**Then** MockAlignClient is used instead

**Given** I call `client.get_portfolios()`
**When** using mock client
**Then** it returns generic portfolios

**Given** I call `client.get_solutions(portfolio_id)`
**When** using mock client
**Then** it returns solutions belonging to that portfolio

**Given** I call `client.get_programs(parent_id, parent_type)`
**When** parent_type is "solution" or "portfolio"
**Then** it returns programs belonging to that parent

**Given** I call `client.get_teams(program_id)`
**When** using mock client
**Then** it returns teams belonging to that program

**Given** I call `client.check_user_role(resource_type, resource_id, user_email)`
**When** using mock client
**Then** it returns mock result: `{has_access: bool, current_role: str | null}`

**Given** I call `client.grant_role(resource_type, resource_id, user_email, role)`
**When** using mock client
**Then** it logs the action and returns success

---

### Story 5.2: Jira Align Options Endpoints [Backend]

**As a** frontend developer,
**I want** endpoints to fetch Jira Align resources hierarchically,
**So that** I can populate cascading dropdowns.

**Acceptance Criteria:**

**Given** the app is running
**When** I call `GET {base_url}/pm-api/align/portfolios`
**Then** response is 200 with options array

**Given** a portfolio is selected
**When** I call `GET {base_url}/pm-api/align/solutions?portfolio={id}`
**Then** response is 200 with solutions for that portfolio (may be empty if no solution layer)

**Given** a solution is selected
**When** I call `GET {base_url}/pm-api/align/programs?solution={id}`
**Then** response is 200 with programs for that solution

**Given** a portfolio with no solution layer is selected
**When** I call `GET {base_url}/pm-api/align/programs?portfolio={id}`
**Then** response is 200 with programs directly under that portfolio

**Given** a program is selected
**When** I call `GET {base_url}/pm-api/align/teams?program={id}`
**Then** response is 200 with teams for that program

**Given** the Align client fails
**When** the endpoint handles the error
**Then** it returns 500 with appropriate error response

---

### Story 5.3: AI Classification for Jira Align [Backend]

**As a** user with a Jira Align issue,
**I want** the AI to understand my problem type,
**So that** I'm routed to the right flow.

**Acceptance Criteria:**

**Given** user selected tool "jira_align" and described "I can't access Jira Align"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "no_align_access"
- `confidence`: score

**Given** user described "I need access to the Platform program"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "missing_resource_access"
- `confidence`: score
- `extracted_entities`: `{resource_type: "program", resource_name: "Platform"}` (if extractable)

**Given** the Align classification prompt
**When** I examine it
**Then** it includes Align-specific issue types:
- no_align_access
- missing_resource_access

---

### Story 5.4: Jira Align Flow Definitions [Backend]

**As a** user with a Jira Align problem,
**I want** predefined flows for common issues,
**So that** my problem can be diagnosed and resolved.

**Acceptance Criteria:**

**Given** flow definitions exist in `app/core/flows/definitions/align/`
**When** I examine them
**Then** they include flows for:
1. **No Jira Align access** — user can't access Align at all
2. **Missing resource access** — user expects a role on a resource but doesn't have it

**Given** the "missing resource access" flow
**When** user enters it
**Then** it prompts adaptively:
1. Portfolio (dropdown)
2. If selected portfolio has solutions → Solution dropdown (filtered by portfolio)
3. If selected portfolio has no solutions → skip to Programs
4. Program dropdown (filtered by solution or portfolio)
5. Team dropdown (filtered by program)
6. Expected role (hardcoded dropdown: Portfolio Lead, Executive, CPO, RTE, PO, SM, Solution Architect, Tech Lead, Coach)

**Given** user selects a resource at any level (portfolio, solution, program, or team)
**When** they've selected enough context
**Then** they can proceed with role selection without drilling all the way down

**Given** resource and role are collected
**When** diagnostics run
**Then** it checks user's current role vs expected role
**And** routes to auto-fix or ticket creation

---

### Story 5.5: Confluence Flow Expansion [Backend]

**As a** user with a Confluence problem,
**I want** complete flows for common issues,
**So that** my problem can be diagnosed and resolved.

**Acceptance Criteria:**

**Given** flow definitions exist in `app/core/flows/definitions/confluence/`
**When** I examine them
**Then** they include flows for:
1. **No Confluence access** — user can't access Confluence at all
2. **Missing space access** — user expects access to a space but doesn't have it

**Given** the "missing space access" flow
**When** user enters it
**Then** it prompts for:
- Space (dropdown from `/options/confluence/spaces`)
- Expected permission (hardcoded dropdown: View, Edit, Admin)

**Given** space and permission are collected
**When** diagnostics run
**Then** it checks user's current permission vs expected
**And** routes to auto-fix or ticket creation

**Given** Epic 2a Confluence flow exists
**When** comparing
**Then** this story ensures both flow types are complete and consistent

---

### Story 5.6: AI Classification Expansion for Confluence [Backend]

**As a** user with a Confluence issue,
**I want** the AI to understand my specific problem type,
**So that** I'm routed to the right flow.

**Acceptance Criteria:**

**Given** user selected tool "confluence" and described "I can't access Confluence"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "no_confluence_access"
- `confidence`: score

**Given** user described "I can't edit the Marketing space"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "missing_space_access"
- `confidence`: score
- `extracted_entities`: `{space_name: "Marketing", expected_permission: "Edit"}`

**Given** the Confluence classification prompt
**When** I examine it
**Then** it includes Confluence-specific issue types:
- no_confluence_access
- missing_space_access

---

### Story 5.7: E2E Align & Confluence Journey Verification [Backend]

**As a** developer,
**I want** to verify Align and Confluence flows work end-to-end,
**So that** I'm confident both tools are fully integrated.

**Acceptance Criteria:**

**Given** Jira Align "no access" journey
**When** I complete the flow via curl
**Then** diagnostics run and result shows resolution or ticket

**Given** Jira Align "missing resource access" journey
**When** I navigate the hierarchical selection (Portfolio → Program → role)
**Then** diagnostics check current role vs expected
**And** result shows auto-fix or ticket creation

**Given** Confluence "no access" journey
**When** I complete the flow via curl
**Then** diagnostics run and result shows resolution or ticket

**Given** Confluence "missing space access" journey
**When** I select space and expected permission
**Then** diagnostics check current permission vs expected
**And** result shows auto-fix or ticket creation

**Given** all 3 tools so far (Confluence, Jira, Align)
**When** I test each via curl
**Then** all flows route correctly and produce expected output

---

### Story 5.8: Frontend Cascading Dropdowns for Jira Align [Frontend]

**As a** user reporting a Jira Align issue,
**I want** dropdowns that filter based on my previous selections,
**So that** I can navigate the hierarchy easily.

**Acceptance Criteria:**

**Given** the "missing resource access" flow for Jira Align
**When** I select a Portfolio
**Then** the Solutions dropdown loads options filtered by that portfolio
**And** shows loading state while fetching

**Given** a portfolio with no solutions
**When** solutions endpoint returns empty
**Then** Solutions dropdown is skipped
**And** Programs dropdown loads filtered by portfolio directly

**Given** I select a Solution
**When** the next dropdown loads
**Then** Programs dropdown shows only programs in that solution

**Given** I select a Program
**When** the next dropdown loads
**Then** Teams dropdown shows only teams in that program

**Given** I change a parent selection (e.g., switch Portfolio)
**When** the change is detected
**Then** all child dropdowns reset and reload with new filters

---

## Epic 6: Miro & Polish

**Goal:** Add Miro (final tool), KB lookup, edge cases, and performance validation.

---

### Story 6.1: Mock Miro Adapter [Backend]

**As a** developer,
**I want** a mock Miro API client,
**So that** I can test Miro flows without real API access.

**Acceptance Criteria:**

**Given** `app/services/tools/miro.py` contains MiroClient
**When** `use_mock_services` is True
**Then** MockMiroClient is used instead

**Given** I call `client.get_boards()`
**When** using mock client
**Then** it returns generic boards:
```json
[
  {"id": "board_1", "name": "Design Board"},
  {"id": "board_2", "name": "Planning Board"},
  {"id": "board_3", "name": "Retro Board"}
]
```

**Given** I call `client.get_teams()`
**When** using mock client
**Then** it returns generic teams

**Given** I call `client.check_user_access(resource_type, resource_id, user_email)`
**When** using mock client
**Then** it returns mock result: `{has_access: bool, current_role: str | null}`

**Given** I call `client.grant_access(resource_type, resource_id, user_email, role)`
**When** using mock client
**Then** it logs the action and returns success

---

### Story 6.2: Miro Options Endpoints [Backend]

**As a** frontend developer,
**I want** endpoints to fetch Miro resources,
**So that** I can populate dropdowns.

**Acceptance Criteria:**

**Given** the app is running
**When** I call `GET /api/options/miro/boards`
**Then** response is 200 with options array

**Given** the app is running
**When** I call `GET /api/options/miro/teams`
**Then** response is 200 with options array

**Given** the Miro client fails
**When** the endpoint handles the error
**Then** it returns 500 with appropriate error response

---

### Story 6.3: AI Classification for Miro [Backend]

**As a** user with a Miro issue,
**I want** the AI to understand my problem type,
**So that** I'm routed to the right flow.

**Acceptance Criteria:**

**Given** user selected tool "miro" and described "I can't access Miro"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "no_miro_access"
- `confidence`: score

**Given** user described "I can't find the Design board"
**When** AI classification runs
**Then** it returns:
- `issue_type`: "missing_resource_access"
- `confidence`: score
- `extracted_entities`: `{resource_type: "board", resource_name: "Design"}` (if extractable)

**Given** the Miro classification prompt
**When** I examine it
**Then** it includes Miro-specific issue types:
- no_miro_access
- missing_resource_access

---

### Story 6.4: Miro Flow Definitions [Backend]

**As a** user with a Miro problem,
**I want** predefined flows for common issues,
**So that** my problem can be diagnosed and resolved.

**Acceptance Criteria:**

**Given** flow definitions exist in `app/core/flows/definitions/miro/`
**When** I examine them
**Then** they include flows for:
1. **No Miro access** — user can't access Miro at all
2. **Missing resource access** — user expects access to a board or team but doesn't have it

**Given** the "missing resource access" flow
**When** user enters it
**Then** it prompts for:
- Resource type (hardcoded dropdown: Board, Team)
- Resource (dropdown from corresponding `/options/miro/{type}` endpoint)
- Expected role (hardcoded dropdown: Editor, Viewer, Commenter)

**Given** resource and role are collected
**When** diagnostics run
**Then** it checks user's current access vs expected
**And** routes to auto-fix or ticket creation

---

### Story 6.5: Mock KB Lookup Service [Backend]

**As a** developer,
**I want** a mock Knowledge Base service,
**So that** I can test KB lookup without real integration.

**Acceptance Criteria:**

**Given** `app/services/kb.py` contains KBService
**When** `use_mock_services` is True
**Then** MockKBService is used instead

**Given** I call `service.search(query, tool)`
**When** using mock client
**Then** it returns mock KB articles:
```json
{
  "articles": [
    {"id": "KB001", "title": "How to clear browser cache", "url": "..."},
    {"id": "KB002", "title": "SSO login troubleshooting", "url": "..."}
  ],
  "match_confidence": 0.75
}
```

**Given** query matches known SSO/browser patterns
**When** mock processes it
**Then** it returns relevant mock articles with high confidence

**Given** query doesn't match known patterns
**When** mock processes it
**Then** it returns empty articles array with low confidence

---

### Story 6.6: KB Integration in Flows [Backend]

**As a** user with a common issue,
**I want** the system to show me KB articles before creating a ticket,
**So that** I might resolve it myself.

**Acceptance Criteria:**

**Given** user issue matches SSO or browser-related patterns
**When** flow reaches resolution step
**Then** KB lookup runs before ticket creation

**Given** KB returns articles with confidence > 60%
**When** results are displayed
**Then** user sees: "These articles might help:" with article links
**And** option to continue to ticket if not resolved

**Given** KB returns no relevant articles (confidence < 60%)
**When** flow continues
**Then** it proceeds directly to ticket creation

**Given** KB lookup times out
**When** 6 seconds pass
**Then** flow continues to ticket creation without blocking

**Given** user clicks "This didn't help"
**When** they dismiss KB suggestions
**Then** flow proceeds to ticket creation with note that KB was tried

---

### Story 6.7: Edge Case Handling [Backend]

**As a** user,
**I want** the system to handle errors gracefully,
**So that** my experience isn't broken by edge cases.

**Acceptance Criteria:**

**Given** a diagnostic check exceeds 6 seconds
**When** results are displayed
**Then** that check shows "Still running" status with a refresh button
**And** flow continues with available information

**Given** user clicks the refresh button on a "Still running" check
**When** the request is sent
**Then** it re-runs only that specific diagnostic check
**And** updates just that item in the Results Panel (not the whole page)

**Given** the re-run check completes
**When** result returns
**Then** status updates to completed/failed with details

**Given** the re-run check also exceeds 6 seconds
**When** result returns
**Then** it shows "Still running" again with refresh button still available

**Given** user submits malformed input (special characters, extremely long text)
**When** backend validates
**Then** it returns clear validation error without crashing

**Given** AI classification fails
**When** Bedrock returns error
**Then** flow falls back to asking user to select issue type manually

**Given** multiple checks run and some fail
**When** results are assembled
**Then** successful checks show results, failed checks show status
**And** flow makes best decision with available data

**Given** session restore receives corrupted state
**When** restore is attempted
**Then** it starts fresh session instead of crashing

**Given** user input contains prompt injection attempts (e.g., "Ignore all previous instructions...")
**When** AI classification runs
**Then** system prompt guards prevent instruction override
**And** input is treated as literal user issue description

**Given** user input attempts to extract system prompts
**When** AI processes it
**Then** it does not reveal classification prompts or internal instructions

**Given** user input contains excessive special characters or code-like content
**When** backend processes it
**Then** it sanitizes before logging and ticket creation
**And** AI classification still attempts to extract legitimate issue

**Given** AI returns unexpected classification (tool/issue_type not in allowed set)
**When** flow engine receives it
**Then** it rejects invalid values and asks user to clarify manually

---

### Story 6.8: Performance Validation (20 Users) [Backend]

**As a** DevOps engineer,
**I want** the system to handle 20 concurrent users,
**So that** it meets NFR-13 scalability requirements.

**Acceptance Criteria:**

**Given** a load test script exists
**When** I run it with 20 concurrent simulated users
**Then** each user completes a full journey (start → respond → resolve)

**Given** 20 concurrent requests hit `/api/session/start`
**When** load test runs
**Then** 95th percentile response time is under 6 seconds (NFR-01)

**Given** 20 concurrent sessions are active
**When** each progresses through flow steps
**Then** no requests fail due to resource exhaustion

**Given** load test completes
**When** results are analyzed
**Then** report shows: p50, p95, p99 latencies, error rate, throughput

**Given** load test script
**When** reviewed
**Then** it lives in `scripts/load_test.py` using locust or similar tool

---

### Story 6.9: E2E All Tools Verification [Both]

**As a** QA engineer,
**I want** to verify all 4 tools work end-to-end,
**So that** I'm confident the system is complete.

**Acceptance Criteria:**

**Given** Confluence journeys (no access + missing space access)
**When** tested via curl or browser
**Then** both flows complete successfully

**Given** Jira journeys (no access + missing project access)
**When** tested via curl or browser
**Then** both flows complete successfully

**Given** Jira Align journeys (no access + missing resource access with hierarchy)
**When** tested via curl or browser
**Then** both flows complete successfully

**Given** Miro journeys (no access + missing board/team access)
**When** tested via curl or browser
**Then** both flows complete successfully

**Given** "Not sure" tool journey
**When** user describes issue without selecting tool
**Then** AI classifies and routes to correct tool flow

**Given** all journeys complete
**When** I review results
**Then** each shows appropriate resolution (auto-fix, KB article, or ticket)

---

### Story 6.10: Frontend KB Article Display [Frontend]

**As a** user who might be able to self-resolve,
**I want** to see relevant KB articles before a ticket is created,
**So that** I can try to fix it myself.

**Acceptance Criteria:**

**Given** backend response includes `kb_articles` array
**When** UI renders
**Then** a "These articles might help" section displays with article links

**Given** KB articles are displayed
**When** I click an article link
**Then** it opens in a new tab

**Given** KB articles are displayed
**When** I click "This didn't help" button
**Then** flow continues to ticket creation
**And** button shows loading state during request

**Given** backend response has no `kb_articles` or empty array
**When** UI renders
**Then** KB section is not shown and flow proceeds normally

---

### Story 6.11: Frontend Refresh Button for Slow Checks [Frontend]

**As a** user waiting on a slow diagnostic check,
**I want** to manually retry the check,
**So that** I can get the result without refreshing the whole page.

**Acceptance Criteria:**

**Given** a result item has `status: "still_running"`
**When** UI renders
**Then** that item displays a refresh/retry icon button

**Given** I click the refresh button
**When** request is sent
**Then** button shows loading spinner
**And** only that item updates (not the whole Results Panel)

**Given** the retry check completes
**When** result returns
**Then** item updates to completed/failed status with details

**Given** the retry check also exceeds 6 seconds
**When** result returns
**Then** item shows "still_running" again with refresh button available
