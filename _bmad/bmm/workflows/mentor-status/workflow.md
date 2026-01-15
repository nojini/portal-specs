---
name: mentor-status
description: Display mastery tracking status for the current repository
standalone: true
---

# Mentor Status Workflow

**Goal:** Show the developer their mastery state for the current repository — what concepts they've graduated, what's active, what's been skipped.

---

## EXECUTION

### Step 1: Load Mastery State

1. Get repository root: `git rev-parse --show-toplevel`
2. Generate repo hash from the path
3. Look for mastery file at `~/.mentor/<repo-hash>.json`

If no mastery file exists:
```
Mentor not initialized for this repo.

To start tracking mastery, stage some changes and run /mentor review.
```

### Step 2: Display Status

Parse the mastery state and display:

```
📊 Mastery Status for <repo-name>

Sessions: X | Commits: Y

✅ Graduated (won't be asked):
   - pattern:factory
   - practice:error-handling

🔄 Fading (brief acknowledgment):
   - pattern:repository

📚 Active (in rotation):
   - pattern:observer (2/3 successful)
   - idiom:list-comprehension (1/3 successful)

📌 Breadcrumbs (skipped, worth revisiting):
   - pattern:singleton (skipped 2 days ago)
```

If empty categories, omit them.

### Step 3: Offer Actions

```
What would you like to do?
1. Clear a breadcrumb (revisit a skipped concept)
2. Reset a concept (move back to active)
3. Done
```

Wait for user input and handle accordingly.

---

## NOTES

This is a read-only workflow that only displays information. Modifications to mastery state happen through the main `/mentor review` workflow.

Exception: User can explicitly clear breadcrumbs or reset concepts through the actions menu.
