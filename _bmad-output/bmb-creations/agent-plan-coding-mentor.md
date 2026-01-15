# Agent Plan: Coding Mentor (The Duck That Fades)

## Purpose

Bridge the gap between "code was written" and "I understand what happened and why." Developers — especially those building skills — often write code (or have AI write it) without fully understanding the changes. This agent acts as a coding mentor that helps developers learn *through* their commits, not after them.

## Goals

**Primary:**
1. Developer understands their code changes before committing
2. Learning happens organically through the development workflow (not as a separate activity)
3. Developer's time is respected — no bloat, no friction when they're in flow
4. Developer grows — the agent adapts as they master topics
5. Patterns and best practices are absorbed naturally over time

**Success Metrics:**
- Developer can explain their changes (teach-back)
- Mastery tracking shows growth over time
- Developer doesn't disable or bypass the mentor

## Capabilities

### Core Components

| Component | Description |
|-----------|-------------|
| **The Duck That Fades** | Teach-back interaction — asks developer to explain changes; responds Socratically; fills gaps with resources; fades on mastered topics, levels up on deep ones |
| **Pattern Spotter + Industry Bridge** | Spots patterns in code; names them; shows best industry example (via Context7 MCP); flags anti-patterns; curated "why/when" layer |
| **The Speed Layer** | Visual priority tiers (gray/yellow/red); adaptive timing; breadcrumbs for skipped items; blocks critical issues until acknowledged |

### Interaction Details

| Aspect | Behavior |
|--------|----------|
| **Struggle Tone** | Warm, encouraging, coach-like — never judgmental |
| **Mastery Tracking** | Per-user × per-repo matrix (expert in frontend, beginner in backend) |
| **Fade Mechanic** | 3 successful teach-backs → suggest fade → user confirms |
| **Red-Tier Policy** | Conservative — almost everything yellow, red requires strong community signal |
| **Calibration** | Hybrid — one question ("How familiar are you with X?") + behavioral inference |

### Pattern Card Sources

| Layer | Source | Purpose |
|-------|--------|---------|
| **Live docs** | Context7 MCP | Latest API patterns, framework updates |
| **Curated cards** | Community/user | "When to use X" wisdom, tradeoff explanations |
| **Fallback** | Static baseline | Core patterns that rarely change |

## Context

### Deployment

- **Platform:** CLI tool (`mentor`)
- **Trigger:** Auto on commit via pre-commit hook
- **Setup:** `mentor init --global` (one-time, all repos)
- **Escape Hatch:** `git commit --no-verify`

### Commands (Draft)

```bash
mentor init --global    # One-time setup for all repos
mentor init             # Setup for current repo only
mentor review           # Manual review of staged changes
mentor explain <file>   # On-demand explain mode
mentor status           # Show mastery state for current repo
mentor skip             # Skip this commit's review
```

### Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Core** | Pre-commit hook fires | Full Duck + Pattern Spotter + Speed Layer + mastery tracking |
| **Review** | Viewing PR / diff view | Pattern cards surface, priority-tiered comments, no teach-back |
| **Onboard** | First week in repo OR `/onboard` | Speed tour, skip/return, tiered docs, breadcrumbs |
| **Debug** | User says "debugging" OR error context | "Explain what you think is happening" first, quick vs full toggle |
| **Incident** | User says "incident" OR `/postmortem` | "Teach me what broke and why", links to preventive patterns |

### First-Time Experience

```
$ git commit -m "Add feature"

🦆 Hey! I noticed you're about to commit. I'm your coding mentor.
   I'll ask you to explain your changes — it helps learning stick.

   Quick question: How familiar are you with [detected framework]?
   [ ] New to it
   [ ] Some experience
   [ ] Very comfortable
```

## Users

- **Primary:** Developers at low-to-moderate skill level who want to grow
- **Secondary:** Any developer joining a new codebase (onboard mode)
- **MVP User:** Kemie (single user, no cloud sync needed)
- **Skill Assumption:** Can write code, wants to understand *why* code works
- **Usage Pattern:** Daily during commit workflow; occasional deep dives

## Technical Notes (MVP)

- **Mastery Storage:** Local JSON file per repo (no cloud sync for MVP)
- **Pattern Source:** Context7 MCP for freshness + local curated layer
- **State Persistence:** Per-user × per-repo matrix stored locally

---

## Source Documents

- Brainstorming Session: `_bmad-output/analysis/brainstorming-session-2026-01-13.md`
- Party Mode Insights: Captured in this plan

---

## Agent Type & Metadata

```yaml
agent_type: Expert
classification_rationale: |
  Requires persistent memory for mastery tracking (per-user × per-repo matrix),
  has complex workflows (teach-back, pattern spotting, speed layer), and
  multiple operating modes. Expert architecture with sidecar folder is the
  right fit for learning/evolving behavior over time.

metadata:
  id: _bmad/agents/coding-mentor/coding-mentor.md
  name: Mentor
  title: Coding Mentor
  icon: 🦆
  module: stand-alone
  hasSidecar: true

# Type Classification Notes
type_decision_date: 2026-01-14
type_confidence: High
considered_alternatives: |
  - Simple: Rejected — requires persistent memory across sessions
  - Module: Rejected — not extending existing module, standalone tool
```

## MCP Integration

```yaml
mcp_servers:
  - name: context7
    purpose: Fresh documentation for pattern cards
    setup: npx @context7/mcp-server
    usage: Pattern Spotter calls for live docs when patterns detected
```

---

## Source Documents

- Brainstorming Session: `_bmad-output/analysis/brainstorming-session-2026-01-13.md`
- Party Mode Insights: Captured in this plan

---

*Plan created: 2026-01-14*
*Type & Metadata completed: 2026-01-14*
