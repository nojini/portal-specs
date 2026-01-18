---
stepsCompleted: [1, 2, 3]
inputDocuments:
  - docs/frontend/index.md
  - docs/frontend/project-overview.md
  - docs/frontend/architecture.md
  - docs/frontend/source-tree-analysis.md
  - docs/frontend/component-inventory.md
  - docs/frontend/api-contracts.md
  - docs/frontend/state-management.md
  - docs/frontend/development-guide.md
date: 2026-01-15
author: Kemie
---

# Product Brief: GTO Agile Tooling Portal

## Origin Story

**Built by support, for support.**

The GTO Agile Tooling Portal was born from a simple request: the support staff who drown in misrouted tickets asked for help. This isn't IT automating away jobs—this is the support team designing their own relief valve.

The people who resolve tickets every day said "please, help us help them faster." That demand-side pull—not supply-side push—is what makes this project different.

---

## Vision Statement

**The GTO Agile Tooling Portal doesn't replace your support team's expertise—it deploys it earlier.**

Every ticket type in ServiceNow represents a lesson learned. A pattern recognized. A resolution path discovered. This portal takes that institutional knowledge and moves it upstream—to the moment the user first encounters the problem.

The AI doesn't know anything your team doesn't already know. It just knows it *faster*.

---

## Value Proposition

The GTO Agile Tooling Portal deploys your support team's expertise at the moment users need it—before tickets are created. Built on real ServiceNow patterns, powered by AI routing, and designed by the people who resolve tickets every day.

### Key Messages

| Audience | Message |
|----------|---------|
| **Employees** | "Just describe your problem. We'll handle the rest." |
| **Support Team** | "Better tickets, correct routing, context included." |
| **Leadership** | "Faster resolution, lower volume, zero new vendors." |

---

## The Problem

### Current State (Before)

```
User confused → Guesses category → Wrong team → Reroute → Reroute → Finally resolved
(3-5 days, frustrated everyone)
```

Users must navigate IT-speak categories they don't understand. "Is my problem 'permissions,' 'access,' or 'licensing'?" They don't know. They guess. They guess wrong. Support teams waste time re-routing tickets and extracting basic context that should have been captured upfront.

### Future State (After)

```
User confused → Describes problem → AI matches to SNOW pattern → Right team, right info, first time
(Hours, everyone happy)
```

The magic isn't AI. The magic is your team's pattern library finally being usable by non-experts.

---

## Key Differentiators

| Generic Framing | What We Actually Built |
|-----------------|------------------------|
| "AI-driven routing" | **Support-designed triage** — built because your own team demanded better |
| "Deterministic reliability" | **Rules your experts wrote** — AI routes to workflows crafted by the people who resolve tickets |
| "Tool-specific expertise" | **Institutional knowledge, codified** — your team's 30+ issue types aren't guesses, they're battle-tested |

### The Real Moat

We're not building a chatbot. We're building a **routing engine with a conversational interface**.

While AI companies race to make everything generative, we're going the opposite direction: **AI as traffic cop, expert-crafted workflows as resolution**. The deterministic flows are our secret weapon.

Competitors would have to:
1. Get access to YOUR ticket data (they can't)
2. Spend years learning YOUR organization's patterns (they won't)
3. Understand YOUR tool stack's quirks (they don't)

We've already done the hard work. The portal just makes it accessible before the ticket exists.

---

## User Experience Design

### Graceful Degradation

The AI doesn't pretend to solve everything. It solves what it can, and prepares what it can't.

| Scenario | What Happens | Outcome |
|----------|--------------|---------|
| **Clear intent** | AI routes directly to flow → collects data → creates ticket | Right team, right info, no human needed |
| **Ambiguous intent** | AI asks clarifying questions → narrows down → routes | User guided to clarity |
| **Truly stuck** | AI exhausts options → escalates with full context | Support gets enriched ticket, not garbage |

There's no dead end. Every path leads to resolution.

Even when the AI escalates, it's not a failure—it's a **warm handoff**. The ticket arrives with:
- Tool already identified
- User's description captured
- Clarifying questions already asked
- Context the support team would've had to extract manually

The AI is the support team's **intake coordinator**, not their replacement.

### "Not Sure / Other" Option

Users don't need to know IT categories. Maria from Marketing can type "I can't see the Marketing space" and the system figures out it's Confluence. The AI meets users where they are.

---

## Scope

### Supported Tools (MVP)

| Tool | Issue Types | Integration |
|------|-------------|-------------|
| Jira Cloud | ~10 types | ServiceNow ticket creation |
| Jira Align | ~8 types | ServiceNow ticket creation |
| Confluence | ~7 types | ServiceNow ticket creation |
| Miro | ~5 types | ServiceNow ticket creation |

### Core Features

1. **Conversational Troubleshooting** — Flow-based chat guides users through diagnosis
2. **AI Intent Classification** — Routes ambiguous requests to correct flows
3. **Knowledge Base Search** — AI-powered search across tool documentation
4. **ServiceNow Integration** — Automatic ticket creation with pre-filled context

---

## Technical Foundation

| Property | Value |
|----------|-------|
| Architecture | Component-Based SPA with Flow State Machine |
| Framework | React 19 + TypeScript (strict mode) |
| Build Tool | Vite 7 |
| State | TanStack Query (server) + Zustand (client) |
| Routing | TanStack Router (file-based, type-safe) |
| UI | Tailwind CSS 4 + Radix UI + Framer Motion |
| Current State | Early Development (MVP with mock data) |

---

## Success Metrics

| Metric | Target |
|--------|--------|
| Ticket routing accuracy | >90% first-time correct |
| Self-service resolution rate | >40% without ticket creation |
| Time to ticket submission | <3 minutes average |
| User satisfaction | >4.0/5.0 rating |
| Support team satisfaction | Qualitative: "Better tickets" |

---

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| AI misclassifies intent | Fallback to human ticket with enriched context |
| Users bypass portal for direct SNOW | Make portal the path of least resistance |
| Flow definitions become stale | Regular review cadence with support team |
| Over-reliance on AI | Deterministic flows ensure consistency even if AI degrades |

---

## Open Questions for PRD Phase

1. Should AI also detect the tool from context, eliminating tool selection step?
2. What feedback loop exists for support staff to improve AI routing?
3. How do we measure "ticket quality" improvements quantitatively?
4. What's the rollout strategy—big bang or phased by tool?
