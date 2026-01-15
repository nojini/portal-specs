---
stepsCompleted: [1, 2, 3, 4]
inputDocuments: []
session_topic: 'Educational code documentation agent - coding mentor for skill-appropriate comments and pre-commit explanations'
session_goals: 'Create an agent that bridges the gap between code changes and developer understanding, calibrated to skill level'
selected_approach: 'Progressive Technique Flow'
techniques_used: ['Role Playing', 'Six Thinking Hats (partial)', 'SCAMPER Method', 'Decision Tree Mapping']
ideas_generated: [26]
evolved_concepts: ['#24 The Duck That Fades', '#25 Pattern Spotter + Industry Bridge', '#26 The Speed Layer']
context_file: 'agent-brainstorm-context.md'
session_continued: true
continuation_date: '2026-01-14'
---

# Agent Brainstorming Session

**Date:** 2026-01-13 (continued 2026-01-14)
**Facilitator:** BMAD Brainstorming Workflow
**User:** Kemie

## Session Overview

**Topic:** Educational code documentation agent - a coding mentor that adds skill-appropriate comments and explains code changes before commits

**Goals:**
- Create an agent that makes code changes comprehensible for developers building their skills
- Bridge the gap between "code was written" and "I understand what happened and why"
- Provide pedagogical value calibrated to low-to-moderate skill level engineers

### Context Guidance

_This session focuses on discovering a BMAD agent's essence - combining vivid personality with concrete utility. We're exploring the Four Discovery Pillars: Identity, Voice, Purpose, and Architecture._

### Session Setup

- **Domain:** Documentation / Code Education
- **Key Insight:** Gap identified in existing BMAD agents for skill-calibrated code explanation
- **Approach Selected:** Progressive Technique Flow (broad to narrow exploration)

---

## Technique Selection

**Approach:** Progressive Technique Flow
**Journey Design:** Systematic development from exploration to action

**Progressive Techniques:**
- **Phase 1 - Exploration:** Role Playing for multi-perspective idea generation
- **Phase 2 - Pattern Recognition:** Six Thinking Hats for comprehensive analysis
- **Phase 3 - Development:** SCAMPER Method for systematic refinement
- **Phase 4 - Action Planning:** Decision Tree Mapping for implementation structure

**Journey Rationale:** This progression allows us to first explore the agent from multiple user perspectives (junior dev, mentor, team lead), then analyze patterns systematically, refine the strongest concepts, and finally map out a concrete implementation path.

---

## Brainstorming Content

### Phase 1: Role Playing - Expansive Exploration

**Perspectives Explored:** Junior Developer, Patient Mentor, Impatient Shipper, Future Self

#### Ideas Generated (23 total):

**Identity & Core Concepts:**
1. **The Context Builder** - Explains WHY changes exist and how they connect to broader architecture
2. **The Learning Linker** - Provides curated, skill-appropriate documentation links
3. **The Variable Translator** - Suggests clearer naming as part of explanations

**Core Functions:**
4. **Pre-Commit Checkpoint** - Prompts understanding confirmation before every commit
5. **On-Demand Explainer** - `/explain` command for anytime code explanation
6. **Confusion Diagnostician** - Asks what's unclear, targets that specific piece
7. **Examples-First Teaching** - Leads with concrete examples before abstract concepts
8. **Gentle Code Critic** - Flags issues with teaching built in (long functions, etc.)
9. **Naming Coach** - Spots vague names, suggests improvements with reasoning
10. **Spaghetti Detector** - Identifies tangled code, explains cleaner patterns by name
11. **Standards Enforcer (Friendly)** - Teaches team standards contextually
12. **Research Prompter** - Prompts exploration of alternatives before implementing
13. **Deep Dive Trigger** - Detects complex topics, offers quick deep dives

**UX & Speed:**
14. **Quick Summary Mode** - Bulleted, scannable, <3 min read time
15. **The 3-Minute Rule** - Hard constraint on explanation length
16. **Smart Skip (With Options)** - Auto-detects simple commits, lighter touch but always offers [Explain Anyway]
17. **Manual Override** - `/skip-learning` command for "just let me ship" moments
18. **Red Flag Priority** - Critical issues surface even in quick mode

**Growth & Adaptation:**
19. **Pattern Teacher** - Emphasizes patterns over time, connects instances
20. **Sticky Quick Mode** - Leaves breadcrumbs even when rushing
21. **Skill-Aware Adapter** - User sets level (beginner/moderate/expert), agent calibrates
22. **Niche Topic Detector** - At expert level, only surfaces truly obscure topics
23. **User-Controlled Threshold** - User defines what counts as "niche enough"

#### Phase 1 Insights:

| Perspective | Key Insights |
|-------------|--------------|
| Junior Dev | Needs context, links, why not just what, confusion diagnosis |
| Patient Mentor | Catch bad habits, teach standards, capture deep dive moments |
| Impatient Shipper | Quick bullets, red flags only, skip option, respect time |
| Future Self | Patterns stick, grow with me, niche-only at expert level |

**Emerging Identity:** Not just a "code commenter" - a **coding mentor that respects your time and grows with your skills**.

---

### Phase 2: Six Thinking Hats - Pattern Recognition (Partial)

**Status:** White Hat started, then pivoted to SCAMPER

#### White Hat (Facts) - Key Insights Captured:
- Gap identified from personal need, not research data
- Factual distinction: Documentation ≠ understanding the whole picture
- Commit-organized files exist as a reference pattern
- User research can be explored later; personal experience is valid data

**Decision:** Pivoted to SCAMPER for more hands-on technique refinement.

---

### Phase 3: SCAMPER Method - Development

**Ideas SCAMPER'd:** #4 (Pre-Commit Checkpoint), #19 (Pattern Teacher), #14-17 (Speed/Skip cluster)

---

#### Evolved Idea #24: The Duck That Fades

**Original:** #4 Pre-Commit Checkpoint — "Prompts understanding confirmation before every commit"

**SCAMPER Journey:**

| Letter | Transformation |
|--------|----------------|
| **S - Substitute** | Confirmation → Adaptive teach-back (quiz/predict for simple, full teach-back for complex) |
| **C - Combine** | Merged with #6 Confusion Diagnostician, #2 Learning Linker, #19 Pattern Teacher |
| **A - Adapt** | Borrowed from Rubber Duck Debugging (explain to find gaps, duck responds) + Medical Training ("see one, do one, teach one" progression) |
| **M - Modify** | Amplified: depth (Socratic dialogue), scope (architecture, patterns, edge cases, performance), personality (warm, encouraging, remembers wins). Visibility: background logs, surface on demand |
| **P - Put to Other Uses** | Onboarding, debugging, code reading (`/explain`), post-incident |
| **E - Eliminate** | Eliminated explicit skill levels → replaced with organic calibration (learns you from responses) |
| **R - Reverse** | Topic-aware progression: shallow topics fade, deep topics level up with harder challenges |

**Final Form:**

| Aspect | Description |
|--------|-------------|
| **Interaction** | Teach-back, Socratic — you explain, duck responds |
| **Progression** | See one → do one → teach one; fades OR intensifies based on topic depth |
| **Calibration** | Organic — learns you from responses, no skill levels |
| **Graduation** | Mutual — duck suggests ("You've nailed this 3x"), you confirm (or override either way) |
| **Personality** | Warm, encouraging, remembers your wins |
| **Scope** | Architecture, patterns, edge cases, performance — the full picture |
| **Extended Uses** | Onboarding, debugging, code reading, post-incident |

**Tagline:** *"You're teaching the duck. The duck talks back. Eventually the duck shuts up because you've graduated."*

---

#### Evolved Idea #25: Pattern Spotter + Industry Bridge

**Original:** #19 Pattern Teacher — "Emphasizes patterns over time, connects instances"

**SCAMPER Journey:**

| Letter | Transformation |
|--------|----------------|
| **S - Substitute** | Connection scope: your commits → industry examples. Pattern source: pre-defined → community-sourced |
| **C - Combine** | Merged with #2 Learning Linker, #13 Deep Dive Trigger, #10 Spaghetti Detector |
| **A - Adapt** | Borrowed from GitHub Copilot (suggests pattern from corpus, explains why), ADRs (pattern card: what, when, why, tradeoffs), Stack Overflow (community-ranked) |
| **M - Modify** | Amplified: pattern depth (full card with tradeoffs, variants, anti-patterns). Shrunk: industry examples (one best), community input (invisible curation), proactivity (always watching) |
| **P - Put to Other Uses** | Code review, refactoring |
| **E - Eliminate** | Pattern history/evolution — just "here's the pattern now." Visible community signal — invisible curation serves the best |
| **R - Reverse** | Spots patterns you SHOULD use but aren't (gap detection) + identifies what pattern your code is TRYING to be (clarifies intent) |

**Final Form:**

| Aspect | Description |
|--------|-------------|
| **Recognition** | Copilot-style — spots patterns from industry corpus |
| **Connection** | Industry examples (one best, invisibly curated) |
| **Depth** | Full pattern card: what, when, why, tradeoffs — no history fluff |
| **Community** | Behind the scenes — just serves the best |
| **Proactivity** | Always watching, spots opportunities + muddy implementations |
| **Extended Uses** | Code review, refactoring |
| **Reversals** | Spots missing patterns + clarifies "what are you trying to do?" |

**Tagline:** *"Shazam for code patterns — names it, shows the best example, tells you the tradeoffs."*

---

#### Evolved Idea #26: The Speed Layer

**Original:** #14-17 Speed/Skip cluster — Quick mode, 3-min rule, smart skip, manual override

**SCAMPER Journey:**

| Letter | Transformation |
|--------|----------------|
| **S - Substitute** | Fixed 3-min rule → adaptive timing (learns your pace, adjusts to complexity). Output: bullets only → multi-format (bullets, inline comments, diff annotations) |
| **C - Combine** | Merged with #18 Red Flag Priority (critical issues always surface) + #20 Sticky Quick Mode (breadcrumbs when rushing) |
| **A - Adapt** | Borrowed from Slack (mark unread), Email priority inbox (auto-sorts important vs noise), IDE warnings (visual tiers: gray/yellow/red), Airplane safety (critical points repeat until acknowledged) |
| **M - Modify** | Amplified: visual system (rich colors, icons, animations), critical persistence (blocks commit until acknowledged). Shrunk: breadcrumb detail (title/link, expand on demand), adaptive timing (quick calibration in first few sessions) |
| **P - Put to Other Uses** | Code review, onboarding (skip/return), documentation (TL;DR → Details → Deep dive), debugging (quick hypothesis vs full trace), learning backlog |
| **E - Eliminate** | Nothing — all elements felt essential |
| **R - Reverse** | No reversals — design solid as-is |

**Final Form:**

| Aspect | Description |
|--------|-------------|
| **Time Constraint** | Adaptive — learns your pace, adjusts to complexity |
| **Output Formats** | Multi-format: bullets, inline comments, diff annotations |
| **Visual System** | Rich — colors, icons, animations; gray/yellow/red priority tiers |
| **Skip Trigger** | Manual + auto-detect simple |
| **Breadcrumbs** | Title/link, expand on demand |
| **Critical Handling** | Blocks commit until acknowledged, repeats until seen |
| **Calibration** | Quick — learns in first few sessions |
| **Extended Uses** | Code review, onboarding, docs, debugging, learning backlog |

**Tagline:** *"Respects your time. Important stuff gets through. Nothing truly lost — it's waiting for you."*

---

### Phase 4: Decision Tree Mapping - Implementation Architecture

#### Decision Point #1: When Does the Mentor Activate?

```
User writes/changes code
        │
        ▼
   ┌─────────────────┐
   │ Complexity check │
   └────────┬────────┘
            │
     ┌──────┴──────┐
     ▼             ▼
  Simple        Complex
     │             │
     ▼             ▼
  Light touch   Full Duck
  (skippable)   (teach-back)
```

---

#### Decision Point #2: What Happens During Interaction?

```
Full Duck Triggered
        │
        ▼
   ┌─────────────────┐
   │ User explains    │
   │ (teach-back)     │
   └────────┬────────┘
            │
     ┌──────┴──────┐
     ▼             ▼
  Nailed it     Struggled
     │             │
     ▼             ▼
  ┌──────┐    ┌──────────┐
  │Check │    │Fill gap  │
  │topic │    │+ resource│
  │depth │    │+ mark for│
  └──┬───┘    │tracking  │
     │        └────┬─────┘
  ┌──┴──┐         │
  ▼     ▼         ▼
Shallow Deep    Loop back
  │      │      (more Qs)
  ▼      ▼
Fade   Level up
(stop  (harder
asking) questions)
```

**Shallow vs Deep Detection (Hybrid):**
- Pattern Spotter card depth (full card = deep, one-liner = shallow)
- "Why" depth test (3+ meaningful follow-ups = deep)

---

#### Decision Point #3: How Does the Speed Layer Interact?

```
Any Mentor Interaction
        │
        ▼
   ┌─────────────────┐
   │ Speed Layer     │
   │ checks priority │
   └────────┬────────┘
            │
     ┌──────┼──────┬─────────┐
     ▼      ▼      ▼         ▼
   Gray   Yellow   Red     User
  (skip-  (shows, (blocks   override
   safe)  notable) commit)  (/skip)
     │      │        │         │
     ▼      ▼        ▼         ▼
  Dims,   Shows    Must      Skips,
  bread-  with     ack-      adds to
  crumb   visual   nowledge  backlog
  saved   tier     to proceed
```

**Backlog Flow:**

```
Skipped Items
     │
     ▼
┌──────────────┐
│Learning      │
│Backlog       │
│(priority-    │
│sorted)       │
└──────┬───────┘
       │
   ┌───┴───┐
   ▼       ▼
 Mark    Expand
 unread  on demand
```

---

#### Decision Point #4: How Does Pattern Spotter Integrate?

```
Code Written/Changed
        │
        ▼
   ┌─────────────────┐
   │ Pattern Spotter │
   │ scans (proactive)│
   └────────┬────────┘
            │
     ┌──────┴──────┬──────────┐
     ▼             ▼          ▼
  No pattern   Pattern     Pattern
  detected     recognized  SHOULD be
               │          used (gap)
               │              │
               ▼              ▼
          ┌────────┐    "This could
          │Speed   │    be [X] pattern"
          │Layer   │         │
          │tiers it│         ▼
          └───┬────┘    Speed Layer
              │         tiers it
       ┌──────┴──────┐
       ▼             ▼
    Gray/Yellow    Red
    (pattern card  (anti-pattern
     available)    detected)
```

**Pattern Spotter + Duck Integration:**

```
Duck asks teach-back
        │
        ▼
User explains
        │
        ▼
   ┌──────────────────┐
   │ Mentions pattern │
   │ (or should have) │
   └────────┬─────────┘
            │
     ┌──────┴──────┐
     ▼             ▼
  Correct       Missed/Wrong
     │              │
     ▼              ▼
  "Yes! That's   Pattern Spotter
   the [X]       surfaces card
   pattern"      + best example
```

---

#### Decision Point #5: How Does Mastery Tracking Work?

```
User completes interaction
        │
        ▼
   ┌─────────────────┐
   │ System logs     │
   │ outcome         │
   └────────┬────────┘
            │
     ┌──────┴──────┐
     ▼             ▼
  Nailed it     Struggled
     │              │
     ▼              ▼
  +1 to topic   Mark as
  mastery       growth area
     │              │
     ▼              ▼
┌─────────┐    ┌──────────┐
│ Check   │    │ Schedule │
│ mastery │    │ revisit  │
│ count   │    │ (organic)│
└────┬────┘    └──────────┘
     │
  ┌──┴──────┬───────────┐
  ▼         ▼           ▼
 1-2x      3x+         3x+
 seen      shallow     deep
  │          │           │
  ▼          ▼           ▼
Keep      Duck        Duck
asking    suggests    levels up
          fade        (harder Qs)
            │           │
            ▼           ▼
         User         User
         confirms     confirms
         ("got it")   ("bring it")
```

**Calibration Phase (First Few Sessions):**

```
New User
    │
    ▼
┌──────────────┐
│Quick diverse │
│interactions  │
│(few sessions)│
└──────┬───────┘
       │
       ▼
System builds profile:
- Pace preference
- Strong areas
- Growth areas
- Output format preference
       │
       ▼
Calibration complete
(adaptive from here)
```

---

#### Decision Point #6: Extended Use Cases

```
User Context
     │
     ▼
┌─────────────────────────────────┐
│ What is the user doing?         │
└─────────────┬───────────────────┘
              │
   ┌──────────┼───────────┬────────────┬──────────────┐
   ▼          ▼           ▼            ▼              ▼
Writing    Reviewing   Joining      Debugging     Post-
code       PR/code     codebase     issue         incident
   │          │           │            │              │
   ▼          ▼           ▼            ▼              ▼
┌──────┐  ┌───────┐  ┌─────────┐  ┌─────────┐  ┌──────────┐
│Core  │  │Review │  │Onboard  │  │Debug    │  │Incident  │
│Mode  │  │Mode   │  │Mode     │  │Mode     │  │Mode      │
└──────┘  └───────┘  └─────────┘  └─────────┘  └──────────┘
```

**Mode Behaviors:**

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Core** | Pre-commit hook fires | Full Duck + Pattern Spotter + Speed Layer + mastery tracking |
| **Review** | Viewing PR / diff view | Pattern cards surface, priority-tiered comments, no teach-back |
| **Onboard** | First week in repo OR `/onboard` | Speed tour, skip/return, tiered docs, breadcrumbs |
| **Debug** | User says "debugging" OR error context | "Explain what you think is happening" first, quick vs full toggle, teach-back after resolution |
| **Incident** | User says "incident" OR `/postmortem` | "Teach me what broke and why", links to preventive patterns, deep reflection (no time pressure) |

---

## Session Summary

### Evolved Concepts

| # | Name | Role | Tagline |
|---|------|------|---------|
| #24 | **The Duck That Fades** | Core interaction | "You teach the duck, the duck talks back, eventually the duck shuts up because you've graduated" |
| #25 | **Pattern Spotter + Industry Bridge** | Knowledge layer | "Shazam for code patterns" |
| #26 | **The Speed Layer** | UX layer | "Respects your time, important stuff gets through, nothing truly lost" |

### Eliminated/Evolved Ideas

- **#21 Skill-Aware Adapter** → Replaced by organic calibration in Duck That Fades
- **#23 User-Controlled Threshold** → Replaced by organic calibration
- **#14-17 Speed cluster** → Consolidated into #26 The Speed Layer

### Core Identity (Refined)

**A coding mentor that:**
- Teaches through conversation, not documentation dumps
- Respects your time with adaptive pacing and priority tiers
- Grows with you — fades on mastered topics, levels up on deep ones
- Connects you to industry best practices without the noise
- Never loses your learning — breadcrumbs wait for you

---

## Session Status

**Session Completed:** 2026-01-14
**Progress:** All 4 phases complete
**Ideas Generated:** 26 (23 original + 3 evolved concepts)
**Next Step:** Create agent definition from brainstorming output

---
