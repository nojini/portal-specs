# Story 4.6: Real Jira API Spike

Status: ready-for-dev

---

## Story

As a **developer**,
I want **to test the real Jira API**,
So that **I can validate mock assumptions and document integration requirements**.

---

## Acceptance Criteria

### AC1: Spike Script Tests Authentication

**Given** temporary Jira API credentials are available
**When** I run the spike script
**Then** it tests authentication method (API token, OAuth)

### AC2: Spike Script Tests Project Endpoint

**Given** spike script runs
**When** it calls `GET /rest/api/3/project`
**Then** response structure is captured and documented

### AC3: Spike Script Tests User Info

**Given** spike script runs
**When** it calls `GET /rest/api/3/myself`
**Then** user info response is captured and documented

### AC4: Spike Script Tests Permission Endpoints

**Given** spike script runs
**When** it tests permission checking endpoints
**Then** endpoint behavior is documented

### AC5: Documentation Created

**Given** spike results
**When** documented
**Then** documentation includes:
- Actual response schemas vs mock assumptions
- Rate limits observed
- Required scopes/permissions
- Any discrepancies from mock implementation

### AC6: Spike Code Location

**Given** spike code
**When** reviewed
**Then** it lives in `scripts/spikes/jira_api_spike.py` (not production code)

### AC7: Documentation Location

**Given** spike documentation
**When** created
**Then** it lives in `docs/spikes/jira-api-spike.md`

---

## Tasks / Subtasks

- [ ] **Task 1: Create spike script directory structure** (AC: #6)
  - [ ] 1.1 Create `scripts/spikes/` directory if not exists
  - [ ] 1.2 Create `docs/spikes/` directory for documentation

- [ ] **Task 2: Implement spike script** (AC: #1, #2, #3, #4)
  - [ ] 2.1 Create `scripts/spikes/jira_api_spike.py`
  - [ ] 2.2 Add authentication handling (API token from env)
  - [ ] 2.3 Test `GET /rest/api/3/project` endpoint
  - [ ] 2.4 Test `GET /rest/api/3/myself` endpoint
  - [ ] 2.5 Test permission checking endpoints if available
  - [ ] 2.6 Capture response schemas

- [ ] **Task 3: Create documentation** (AC: #5, #7)
  - [ ] 3.1 Create `docs/spikes/jira-api-spike.md`
  - [ ] 3.2 Document actual response schemas
  - [ ] 3.3 Compare with mock assumptions
  - [ ] 3.4 Document rate limits if observed
  - [ ] 3.5 Document required scopes/permissions
  - [ ] 3.6 List discrepancies and recommendations

- [ ] **Task 4: Finalize**
  - [ ] 4.1 Run ruff linter on spike script
  - [ ] 4.2 Ensure spike script has clear usage instructions

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Spike Nature

This is a **research spike**, not a feature implementation. The goals are:

1. **Validate mock assumptions** - Ensure our mock Jira client matches real API behavior
2. **Document integration requirements** - Capture what's needed for future real API integration
3. **Identify discrepancies** - Note any differences between mock and real API

### Environment Setup

The spike script should use environment variables:
```bash
JIRA_BASE_URL=https://your-instance.atlassian.net
JIRA_API_TOKEN=your-api-token
JIRA_USER_EMAIL=your-email@example.com
```

### Spike Script Template

```python
#!/usr/bin/env python
"""Jira API spike - validates mock assumptions against real API.

Usage:
    export JIRA_BASE_URL=https://your-instance.atlassian.net
    export JIRA_API_TOKEN=your-api-token
    export JIRA_USER_EMAIL=your-email@example.com
    python scripts/spikes/jira_api_spike.py

This script is NOT production code. It's for research/validation only.
"""

import asyncio
import os
import json

import httpx


async def test_authentication() -> dict:
    """Test authentication and capture response."""
    ...


async def test_projects() -> dict:
    """Test GET /rest/api/3/project endpoint."""
    ...


async def test_myself() -> dict:
    """Test GET /rest/api/3/myself endpoint."""
    ...


async def test_permissions() -> dict:
    """Test permission checking endpoints."""
    ...


async def main():
    """Run all spike tests and output results."""
    ...


if __name__ == "__main__":
    asyncio.run(main())
```

### Documentation Template

The documentation should include:

```markdown
# Jira API Spike Results

## Date
[Date of spike]

## Summary
[Brief summary of findings]

## Authentication
[Method used, token type, etc.]

## Endpoints Tested

### GET /rest/api/3/project
**Expected (Mock):**
```json
[{"key": "PROJ_A", "name": "Project A"}, ...]
```

**Actual:**
```json
[Actual response structure]
```

**Discrepancies:**
- [List any differences]

### GET /rest/api/3/myself
[Same format]

### Permission Endpoints
[Same format]

## Rate Limits
[Observed rate limits, if any]

## Required Scopes/Permissions
[List of required API scopes]

## Recommendations
[Any changes needed to mock implementation]
```

### Critical Notes

1. **No credentials in code** - All credentials via environment variables
2. **Output to stdout** - No file writes in spike (docs written separately)
3. **Error handling** - Graceful handling of API errors
4. **No production impact** - Spike script is isolated research code

### Git Commit Pattern

```
[TOOLS-377] spike(jira): validate real Jira API against mock assumptions
```

### Dependencies

- Story 4.1 (Mock Jira Adapter) - COMPLETED (provides comparison baseline)
- Story 4.2 (Jira Options Endpoint) - COMPLETED
- Story 4.3 (AI Classification for Jira) - COMPLETED
- Story 4.4 (Jira Flow Definitions) - COMPLETED
- Story 4.5 (Jira Diagnostics Mock) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 4.6]
- [Jira REST API Documentation](https://developer.atlassian.com/cloud/jira/platform/rest/v3/)
