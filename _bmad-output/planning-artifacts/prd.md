---
stepsCompleted: [step-01-init, step-02-discovery, step-03-success, step-04-journeys, step-05-decisions]
classification:
  projectType: web_app
  domain: enterprise_it_internal_tools
  complexity: medium
  projectContext: brownfield
inputDocuments:
  - _bmad-output/planning-artifacts/product-brief-gto-agile-tooling-portal-specs-2026-01-15.md
  - docs/frontend/index.md
  - docs/frontend/project-overview.md
  - docs/frontend/architecture.md
  - docs/frontend/source-tree-analysis.md
  - docs/frontend/component-inventory.md
  - docs/frontend/api-contracts.md
  - docs/frontend/state-management.md
  - docs/frontend/development-guide.md
documentCounts:
  briefs: 1
  research: 0
  brainstorming: 0
  projectDocs: 8
workflowType: 'prd'
date: 2026-01-15
lastEdited: 2026-01-16
editHistory:
  - date: 2026-01-16
    changes: 'Added Executive Summary, Functional Requirements (16 FRs), Non-Functional Requirements (13 NFRs), Risks & Mitigations, Open Questions (Resolved); Fixed 3 implementation leakage issues'
---

# Product Requirements Document - GTO Agile Tooling Portal

**Author:** Kemie
**Date:** 2026-01-15

---

## Executive Summary

### Vision

The GTO Agile Tooling Portal deploys your support team's expertise at the moment users need it—before tickets are created. Built on real ServiceNow patterns, powered by AI routing, and designed by the people who resolve tickets every day.

### Problem Statement

Users must navigate IT-speak categories they don't understand. "Is my problem 'permissions,' 'access,' or 'licensing'?" They don't know. They guess wrong. Support teams waste time re-routing tickets and extracting basic context that should have been captured upfront.

**Current State:** User confused → Guesses category → Wrong team → Reroute → Reroute → Finally resolved (3-5 days)

**Future State:** User confused → Describes problem → AI matches to SNOW pattern → Right team, right info, first time (hours)

### Target Users

| User Type | Need |
|-----------|------|
| Employees | Self-service resolution without IT jargon |
| Support Team | Better tickets with correct routing and pre-gathered context |
| Administrators | Flow maintenance and monitoring |

### Key Differentiators

| Differentiator | Description |
|----------------|-------------|
| Support-designed triage | Built because the support team demanded better, not IT automation |
| Expert-crafted workflows | AI routes to deterministic flows written by ticket resolvers |
| Institutional knowledge codified | 30+ issue types are battle-tested patterns, not guesses |

The portal is a **routing engine with a conversational interface**—AI as traffic cop, expert-crafted workflows as resolution.

---

## Success Criteria

### User Success

| Metric | Target | Measurement |
|--------|--------|-------------|
| Session completion rate | >85% | Users reach "Session Complete" state |
| Results panel engagement | >70% | Users view results panel after session |
| Time to resolution (no human) | <5 minutes | From session start to auto-resolution |
| User satisfaction | >4.0/5.0 | Post-session rating |

**The "Aha!" Moment:** User sees "Session Complete" and reviews the Results Panel showing exactly what happened - whether it was an auto-fix, a KB article that solved their problem, or a well-formed ticket routed to the right team.

### Business Success

| Metric | Target | Timeline |
|--------|--------|----------|
| Ticket volume reduction | 25% | 3 months post-launch |
| Resolution time (human needed) | <24 hours | Down from 48-hour baseline |
| Resolution time (no human) | <5 minutes | Auto-fix or KB deflection |
| Portal adoption | >60% of support requests | 6 months post-launch |

**Leadership Win:** "We reduced ticket volume by 25% and cut resolution time in half - without adding headcount or buying new tools."

### Technical Success

| Metric | Target |
|--------|--------|
| AI classification accuracy | >85% confidence routing |
| Flow completion rate | >90% (users don't abandon mid-flow) |
| ServiceNow integration reliability | >99% ticket creation success |
| System availability | >99.5% uptime |

### Support Team Success

| Metric | Target | Measurement |
|--------|--------|-------------|
| Ticket info completeness | >80% | % of tickets requiring zero follow-up for basic info |
| First-response time | -30% | Reduction due to pre-gathered context |
| Routing accuracy | >90% | Tickets land with correct team first time |

**Support Team Win:** "Tickets arrive ready to work - no more chasing users for basic info."

---

## Product Scope

### MVP 1 - Local Proof of Concept

**Goal:** Prove the AI routing + deterministic workflow model works.

**In Scope:**
- Backend API replacing mock data
- ServiceNow integration (real ticket creation)
- AI intent classification ("Not sure / Other" flow)
- All 4 tools: Jira Cloud, Jira Align, Confluence, Miro
- 30+ existing flow definitions
- Running locally (no production auth)

**Out of Scope:**
- Production authentication (Azure AD)
- Production deployment
- Analytics/reporting dashboard

### Growth Features (Post-MVP)

- Real authentication (Azure AD SSO)
- Production deployment
- AI-enhanced troubleshooting (beyond routing)
- Support team feedback loop (improve AI routing)
- Analytics dashboard for ticket patterns
- Mobile-responsive optimization

### Vision (Future)

- Proactive issue detection (before users report)
- Cross-tool correlation ("your Jira issue might be related to this Confluence permission")
- Self-learning flows that adapt based on resolution patterns
- Integration with additional enterprise tools
- Natural language ticket status queries

---

## User Journeys

### Journey 1: Maria (Employee - Clear Intent)

**Persona:** Marketing employee who can't access a Confluence space

**Scenario:** Maria types "I can't see the Marketing space in Confluence" and the system auto-resolves her issue.

**Flow:**
1. Maria describes her problem in natural language
2. AI classifies intent → Confluence permissions issue (>80% confidence)
3. System presents dropdown of Confluence spaces (API-powered)
4. Maria selects "Marketing" from dropdown
5. Results Panel shows step-by-step progress:
   ```
   Check 1: Azure AD        → Complete (200ms)     ✓
   Check 2: Confluence License → Complete (150ms)  ✓
   Check 3: Space Permissions  → TIMEOUT (3s)      ⚠️
            └─→ Continue to next, show "Still checking..."
   Check 4: Grant Access       → Complete (500ms)  ✓

   Meanwhile, Check 3 completes in background → Update UI
   ```
6. Auto-fix API grants access
7. Session Complete → Maria can access the space

**Key Capabilities:** AI classification, dropdown from API, step-by-step results panel, auto-fix API, sequential failure checks

---

### Journey 2: David (Employee - Ambiguous Intent)

**Persona:** Employee with unclear issue description

**Scenario:** David types "Jira isn't working" — too vague for direct routing.

**Flow:**
1. David submits vague description
2. AI confidence <80% → triggers clarifying flow
3. System asks: "What specifically isn't working?"
   - Can't log in
   - Can't see a project
   - Something else
4. David selects "Can't log in"
5. AI checks KB for SSO/browser issues first (no separate flow needed)
6. If KB doesn't resolve → creates enriched ServiceNow ticket
7. If ServiceNow API fails → email fallback with pre-formatted text

**Key Capabilities:** Clarifying questions, KB queries for browser/SSO, confidence threshold (80%), ServiceNow fallback email

---

### Journey 3: Alex (Support Team)

**Persona:** Support team member receiving tickets from portal

**Scenario:** Alex receives a ticket that couldn't be auto-resolved.

**Flow:**
1. Ticket arrives in ServiceNow queue
2. Ticket contains:
   - Tool already identified
   - User's original description
   - Clarifying questions asked + answers
   - Steps already attempted
   - Full session context in work notes
3. Alex can resolve without follow-up questions

**Key Capabilities:** Structured ticket format, detailed work notes, preserved context

---

### Journey 4: Kemie (Admin)

**Persona:** Portal administrator maintaining flows

**Scenario:** Kemie needs to update a flow definition or troubleshoot.

**Flow:**
1. Kemie accesses local logs for debugging
2. Makes flow changes in lower environment
3. Manual testing validates changes
4. Promotes to production

**Key Capabilities:** Local logs, flow editing, manual testing workflow

---

## Functional Requirements

### AI Classification & Routing

| ID | Requirement | Source |
|----|-------------|--------|
| FR-01 | Users can describe problems in natural language without selecting IT categories | Journey 1, 2 |
| FR-02 | System classifies user intent with ≥80% confidence threshold for direct routing | Journey 1 |
| FR-03 | System presents clarifying questions when confidence is <80% | Journey 2 |
| FR-04 | System routes to correct tool-specific flow based on classification | Journey 1, 2 |

### User Interface

| ID | Requirement | Source |
|----|-------------|--------|
| FR-05 | Users can select projects/spaces from API-populated dropdowns with auto-suggest | Journey 1 |
| FR-06 | Results Panel displays step-by-step progress with status indicators (complete/in-progress/timeout) | Journey 1 |
| FR-07 | System enforces minimum 10-character context for "Not sure / Other" flows | Journey 2 |
| FR-08 | Users can view session results showing resolution path (auto-fix, KB article, or ticket created) | Journey 1 |

### Auto-Resolution

| ID | Requirement | Source |
|----|-------------|--------|
| FR-09 | System executes sequential failure checks (permissions → access → other) without user intervention | Journey 1 |
| FR-10 | System auto-fixes resolvable issues via API (e.g., grant Confluence space access) | Journey 1 |
| FR-11 | System queries Knowledge Base for SSO/browser issues before escalating; if no relevant KB article found, proceed to ticket creation | Journey 2 |

### ServiceNow Integration

| ID | Requirement | Source |
|----|-------------|--------|
| FR-12 | System creates ServiceNow tickets with tool identified, user description, and clarifying Q&A | Journey 2, 3 |
| FR-13 | Tickets include full session context in work notes (steps attempted, API results) | Journey 3 |
| FR-14 | System provides email fallback with pre-formatted text when ServiceNow API fails | Journey 2 |

### Administration

| ID | Requirement | Source |
|----|-------------|--------|
| FR-15 | Administrators can access local logs for debugging | Journey 4 |
| FR-16 | Administrators can modify flow definitions in lower environment before promotion | Journey 4 |

---

## Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Results Panel updates | Step-by-step with amber for "in progress" | User sees system is working, not frozen |
| Space/Project selection | Dropdown with auto-suggest from API | Prevents typos and invalid entries |
| AI failure mode checking | Check permissions → access → other (sequential) | Easier than asking clarifying questions |
| AI confidence threshold | 80% | Balance between auto-routing and accuracy |
| Minimum context | Prompt if <10 characters | Prevents garbage-in requests |
| Session persistence | Client-side session storage | No server-side persistence needed |
| ServiceNow fallback | Email + pre-formatted text | User can still get help if API down |
| Duplicate tickets | Allow | Support team handles, don't block users |
| SSO/browser issues | AI queries KB | No separate flow needed |
| Flow versioning | Manual testing in lower env | Sufficient for MVP |
| Alerts | None for MVP | Users can use old system |
| API timeout threshold | 6 seconds | Non-blocking, continue to next check |

---

## Technical Specifications

### API Timeout Handling

| Property | Value |
|----------|-------|
| API timeout threshold | 6 seconds |
| Timeout behavior | Non-blocking, continue to next check |
| Timeout display | ⚠️ "Couldn't verify - continuing anyway" |
| Background completion | Silent UI update, no notification |

**Behavior:** Checks execute concurrently; system does not block waiting for all to complete sequentially.

### Technical Enhancements

| Enhancement | Where It Applies |
|-------------|------------------|
| Progress indicators in Results Panel | All journeys |
| Project/Space dropdowns from API | All tool flows |
| Minimum context enforcement | "Not sure" flows - prompt if <10 chars |
| AI confidence threshold | 80% (up from 75%) |
| AI queries KB for SSO/browser issues | No separate flow needed |

---

## Journey Requirements Summary

| Journey | User | Key Capabilities Needed |
|---------|------|------------------------|
| Journey 1 | Maria (Employee - Clear Intent) | AI classification, dropdown from API, step-by-step results panel, auto-fix API, sequential failure checks |
| Journey 2 | David (Employee - Ambiguous) | Clarifying questions, KB queries for browser/SSO, confidence threshold (80%), ServiceNow fallback email |
| Journey 3 | Alex (Support Team) | Enriched tickets with full context in work notes |
| Journey 4 | Kemie (Admin) | Local monitoring, flow maintenance via lower environments |

---

## Non-Functional Requirements

### Performance

| ID | Requirement | Measurement |
|----|-------------|-------------|
| NFR-01 | API requests complete within 6 seconds | 95th percentile, measured by backend APM |
| NFR-02 | Page initial load completes within 3 seconds | First Contentful Paint on standard connection |
| NFR-03 | Results Panel updates within 500ms of API response | UI responsiveness measurement |

### Availability

| ID | Requirement | Measurement |
|----|-------------|-------------|
| NFR-04 | System maintains ≥99.5% uptime during business hours (6 AM - 8 PM local) | Monthly availability report |
| NFR-05 | ServiceNow integration maintains ≥99% ticket creation success rate | Integration success logs |

### Security

| ID | Requirement | Measurement |
|----|-------------|-------------|
| NFR-06 | Production deployment requires Azure AD SSO authentication | Auth audit logs |
| NFR-07 | API endpoints require authenticated session tokens | Security testing |
| NFR-08 | No PII stored in client-side session data | Security review |

### Accessibility

| ID | Requirement | Measurement |
|----|-------------|-------------|
| NFR-09 | UI meets WCAG 2.1 Level AA compliance | Automated + manual accessibility audit |
| NFR-10 | All interactive elements are keyboard navigable | Manual testing |

### Browser Support

| ID | Requirement | Measurement |
|----|-------------|-------------|
| NFR-11 | Full functionality on Chrome, Edge, Firefox (latest 2 versions) | Cross-browser testing |
| NFR-12 | Graceful degradation on Safari (latest version) | Cross-browser testing |

### Scalability

| ID | Requirement | Measurement |
|----|-------------|-------------|
| NFR-13 | System supports 20 concurrent users without performance degradation | Load testing |

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| AI misclassifies intent | Medium | Medium | Fallback to human ticket with enriched context; deterministic flows ensure consistency even if AI degrades |
| Users bypass portal for direct SNOW | Medium | Low | Make portal the path of least resistance; better UX than current alternatives |
| Flow definitions become stale | Medium | Medium | Regular review cadence with support team; track resolution success rates |
| Over-reliance on AI | Low | High | Deterministic flows are the core; AI only routes to them |
| ServiceNow API unavailable | Low | High | Email fallback with pre-formatted text ensures users can still get help |

---

## Open Questions (Resolved)

### 1. Should AI detect the tool from context, eliminating tool selection step?

**Decision:** Yes, for MVP.

The AI should attempt tool detection from the user's natural language description. If confidence ≥80%, skip tool selection. If <80%, present clarifying questions including tool identification. This reduces friction for clear-intent users while preserving accuracy for ambiguous cases.

### 2. What feedback loop exists for support staff to improve AI routing?

**Decision:** Manual review cadence for MVP; automated feedback for Growth.

**MVP:** Support team reviews misrouted tickets monthly and updates flow definitions or AI training data manually.

**Growth:** Add "Was this ticket routed correctly?" field in ServiceNow. Aggregate data to identify classification improvements.

### 3. How do we measure "ticket quality" improvements quantitatively?

**Decision:** Track three metrics:

| Metric | Baseline | Target |
|--------|----------|--------|
| Follow-up questions required | Track current avg | -50% |
| Time from ticket to first meaningful action | Track current avg | -30% |
| Tickets with complete context (no missing tool/description) | Track % | >80% |

### 4. What's the rollout strategy—big bang or phased by tool?

**Decision:** Phased rollout by tool.

**Phase 1:** Confluence (most common, clearest patterns)
**Phase 2:** Jira Cloud (high volume)
**Phase 3:** Jira Align + Miro (lower volume, can learn from earlier phases)

Each phase: 2-week pilot with select users → full rollout → retrospective before next phase.
