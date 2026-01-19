# Story 6.9: E2E All Tools Verification [Backend]

## Story

**As a** QA engineer,
**I want** to verify all 4 tools work end-to-end,
**So that** I'm confident the system is complete.

## Status

- **Epic:** 6 - Miro & Polish
- **Sprint:** Implementation Phase
- **Points:** 5
- **Repo:** `gto-agile-tooling-portal-backend`

## Acceptance Criteria

### AC1: Confluence Journeys

**Given** Confluence journeys (no access + missing space access)
**When** tested via pytest
**Then** both flows complete successfully with ticket creation

### AC2: Jira Journeys

**Given** Jira journeys (no access + missing project access)
**When** tested via pytest
**Then** both flows complete successfully with ticket creation

### AC3: Jira Align Journeys

**Given** Jira Align journeys (no access + missing resource access with hierarchy)
**When** tested via pytest
**Then** both flows complete successfully with ticket creation

### AC4: Miro Journeys

**Given** Miro journeys (no access + missing board/team access)
**When** tested via pytest
**Then** both flows complete successfully with ticket creation

### AC5: Not Sure Tool Journey

**Given** "Not sure" tool journey
**When** user describes issue without selecting tool
**Then** AI classifies tool and routes appropriately

### AC6: KB Integration Verification

**Given** KB lookup is triggered during flow
**When** high-confidence articles are found
**Then** articles are shown to user before ticket creation

## Technical Details

### Files to Create

1. **`tests/e2e/test_all_tools_e2e.py`** - Comprehensive E2E tests for all tools

### Implementation Notes

1. **Test Structure:**
   - Each tool has its own test class
   - Tests cover complete journeys from start to ticket creation
   - Verify step progression, inputs, and outputs

2. **Confluence Tests:**
   - No access flow with auto-fix attempt
   - Space access flow with space selection

3. **Jira Tests:**
   - No access flow
   - Missing project access with role selection

4. **Jira Align Tests:**
   - No access flow
   - Missing resource access with hierarchy (portfolio/program/team)

5. **Miro Tests:**
   - No access flow
   - Missing resource access (board/team)

6. **Not Sure Tests:**
   - AI routes to correct tool
   - Clarifying questions when needed

### Pattern Reference

Follow existing journey test patterns:
- `tests/api/routes/test_journeys.py`
- Use async client for API calls
- Mock services provide deterministic responses

## Dependencies

- All tool flows implemented (Epics 2a, 4, 5, 6)
- KB integration complete (Story 6.6)
- Mock services operational

## Test Plan

1. **E2E Test Suite:**
   - Run pytest against all E2E tests
   - Verify all tools complete full journeys
   - Check ticket creation and work notes

2. **Coverage Targets:**
   - All 4 tools tested
   - Both flow types per tool (no access + resource access)
   - KB integration verified
   - "Not sure" classification tested
