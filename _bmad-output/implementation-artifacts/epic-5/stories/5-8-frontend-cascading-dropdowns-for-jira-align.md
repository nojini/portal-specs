# Story 5.8: Frontend Cascading Dropdowns for Jira Align [Frontend]

Status: ready-for-dev

---

## Story

**As a** user reporting a Jira Align issue,
**I want** dropdowns that filter based on my previous selections,
**So that** I can navigate the hierarchy easily.

---

## Acceptance Criteria

### AC1: Portfolio Selection Triggers Solutions Load

**Given** the "missing resource access" flow for Jira Align
**When** I select a Portfolio
**Then** the Solutions dropdown loads options filtered by that portfolio
**And** shows loading state while fetching

### AC2: Empty Solutions Skips to Programs

**Given** a portfolio with no solutions
**When** solutions endpoint returns empty
**Then** Solutions dropdown is skipped
**And** Programs dropdown loads filtered by portfolio directly

### AC3: Solution Selection Triggers Programs Load

**Given** I select a Solution
**When** the next dropdown loads
**Then** Programs dropdown shows only programs in that solution

### AC4: Program Selection Triggers Teams Load

**Given** I select a Program
**When** the next dropdown loads
**Then** Teams dropdown shows only teams in that program

### AC5: Parent Change Resets Children

**Given** I change a parent selection (e.g., switch Portfolio)
**When** the change is detected
**Then** all child dropdowns reset and reload with new filters

---

## Tasks / Subtasks

- [ ] **Task 1: Add "cascading-select" input type** (AC: #1-5)
  - [ ] 1.1 Update `src/types/flow.ts` - Add "cascading-select" to InputType
  - [ ] 1.2 Add `CascadingSelectConfig` interface with parent/child relationships
  - [ ] 1.3 Update `FlowInput` interface with cascading configuration

- [ ] **Task 2: Add Jira Align options hooks** (AC: #1-4)
  - [ ] 2.1 Add queryKeys for align resources (portfolios, solutions, programs, teams)
  - [ ] 2.2 Create `useAlignPortfolios()` hook
  - [ ] 2.3 Create `useAlignSolutions(portfolioId)` hook with dependent query
  - [ ] 2.4 Create `useAlignPrograms(solutionId | portfolioId)` hook with dependent query
  - [ ] 2.5 Create `useAlignTeams(programId)` hook with dependent query
  - [ ] 2.6 Add endpoint type detection for align endpoints in `endpoint-utils.ts`

- [ ] **Task 3: Create CascadingDropdown component** (AC: #1-5)
  - [ ] 3.1 Create `src/components/input/CascadingDropdown/CascadingDropdown.tsx`
  - [ ] 3.2 Create `src/components/input/CascadingDropdown/CascadingDropdown.styles.ts`
  - [ ] 3.3 Implement loading states for each level
  - [ ] 3.4 Implement reset logic when parent changes
  - [ ] 3.5 Implement skip logic when intermediate level is empty

- [ ] **Task 4: Update InputRenderer** (AC: #1-5)
  - [ ] 4.1 Import CascadingDropdown component
  - [ ] 4.2 Add case for "cascading-select" type
  - [ ] 4.3 Pass cascading configuration to component

- [ ] **Task 5: Update Jira Align flow definitions** (AC: #1-5)
  - [ ] 5.1 Update `src/data/align/alignDefinitions.ts`
  - [ ] 5.2 Add "missing-resource-access" flow with cascading dropdowns
  - [ ] 5.3 Configure hierarchy: Portfolio → Solution → Program → Team → Role

- [ ] **Task 6: Add mock data for Align hierarchy** (AC: #1-4)
  - [ ] 6.1 Create `src/data/mock/align.ts` with mock portfolios, solutions, programs, teams
  - [ ] 6.2 Implement filtering logic for parent-child relationships
  - [ ] 6.3 Include edge case: portfolio with no solutions

- [ ] **Task 7: Write tests** (AC: #1-5)
  - [ ] 7.1 Unit tests for CascadingDropdown component
  - [ ] 7.2 Unit tests for align hooks with dependent queries
  - [ ] 7.3 E2E test for full cascading flow

- [ ] **Task 8: Verify and finalize**
  - [ ] 8.1 Run `bun run lint`
  - [ ] 8.2 Run `bun run test`
  - [ ] 8.3 Run `bun run build`

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the specs repo.

### Previous Story Intelligence (Story 2b.4)

**From Story 2b.4 (Dynamic Input Rendering):**
- InputRenderer handles all input types via type switch
- Dropdown uses Radix Select component
- API options fetched via `useApiOptionsQuery` hook
- SuspenseDropdown wraps async loading with Suspense boundary

### Type Definitions to Add

```typescript
// In src/types/flow.ts

// Add to InputType union:
export type InputType =
    | "buttons"
    | "select"
    | "cascading-select"  // NEW
    | "text"
    | "email"
    | "textarea"
    | "user-search"
    | "ai-generated";

// NEW: Cascading select configuration
export interface CascadingLevel {
    id: string;
    label: string;
    placeholder: string;
    apiEndpoint: string;
    // Which parent's value to use for filtering
    parentId?: string;
    // If true, skip this level when options are empty
    skipWhenEmpty?: boolean;
}

// Update FlowInput:
export interface FlowInput {
    // ... existing fields ...
    // For cascading-select
    cascadingLevels?: CascadingLevel[];
    // Final value after cascading selection
    cascadingValueField?: string;
}
```

### Hook Pattern for Dependent Queries

```typescript
// In src/lib/api/hooks.ts

// Query keys for Align
export const queryKeys = {
    // ... existing keys ...
    align: {
        all: ["align"] as const,
        portfolios: () => ["align", "portfolios"] as const,
        solutions: (portfolioId: string) => ["align", "solutions", portfolioId] as const,
        programs: (parentId: string, parentType: "solution" | "portfolio") =>
            ["align", "programs", parentType, parentId] as const,
        teams: (programId: string) => ["align", "teams", programId] as const,
    },
};

// Dependent query example:
export function useAlignSolutions(portfolioId: string | null) {
    return useQuery({
        queryKey: queryKeys.align.solutions(portfolioId ?? ""),
        queryFn: () => getAlignSolutions(portfolioId!),
        enabled: !!portfolioId,  // Only fetch when portfolioId is selected
        staleTime: STALE_TIMES.dynamic,
    });
}
```

### CascadingDropdown Component Pattern

```typescript
// src/components/input/CascadingDropdown/CascadingDropdown.tsx

interface CascadingDropdownProps {
    levels: CascadingLevel[];
    onComplete: (values: Record<string, string>, labels: Record<string, string>) => void;
    disabled?: boolean;
}

export default function CascadingDropdown({
    levels,
    onComplete,
    disabled
}: CascadingDropdownProps) {
    // Track selected value at each level
    const [selections, setSelections] = useState<Record<string, string>>({});
    const [labels, setLabels] = useState<Record<string, string>>({});

    // Determine which level to show based on selections
    const getCurrentLevel = () => {
        for (const level of levels) {
            if (!selections[level.id]) {
                // Check if parent is selected (if required)
                if (level.parentId && !selections[level.parentId]) {
                    return null; // Parent not yet selected
                }
                return level;
            }
        }
        return null; // All levels complete
    };

    const handleSelect = (levelId: string, value: string, label: string) => {
        // Reset all children when parent changes
        const levelIndex = levels.findIndex(l => l.id === levelId);
        const newSelections = { ...selections };
        const newLabels = { ...labels };

        // Clear all levels after this one
        levels.slice(levelIndex + 1).forEach(l => {
            delete newSelections[l.id];
            delete newLabels[l.id];
        });

        newSelections[levelId] = value;
        newLabels[levelId] = label;

        setSelections(newSelections);
        setLabels(newLabels);

        // Check if all levels are complete
        if (Object.keys(newSelections).length === levels.length) {
            onComplete(newSelections, newLabels);
        }
    };

    // ... render logic
}
```

### Flow Definition with Cascading

```typescript
// In src/data/align/alignDefinitions.ts

const missingResourceAccess: FlowDefinition = {
    id: "align-missing-resource",
    tool: "align",
    issueType: "align-permissions",
    name: "Missing Resource Access",
    description: "Request access to a Jira Align resource",
    steps: [
        {
            id: "confirm-issue",
            message: "I'll help you request access to a Jira Align resource.",
            nextStep: "user-email"
        },
        {
            id: "user-email",
            message: "Please provide the email address of the affected user.",
            input: {
                id: "userEmail",
                type: "user-search",
                label: "Email address",
                required: true,
                apiEndpoint: "/api/users/search"
            },
            nextStep: "resource-selection"
        },
        {
            id: "resource-selection",
            message: "Select the resource you need access to:",
            input: {
                id: "resource",
                type: "cascading-select",
                label: "Resource",
                cascadingLevels: [
                    {
                        id: "portfolio",
                        label: "Portfolio",
                        placeholder: "Select a portfolio...",
                        apiEndpoint: "/api/align/portfolios"
                    },
                    {
                        id: "solution",
                        label: "Solution",
                        placeholder: "Select a solution...",
                        apiEndpoint: "/api/align/solutions",
                        parentId: "portfolio",
                        skipWhenEmpty: true
                    },
                    {
                        id: "program",
                        label: "Program",
                        placeholder: "Select a program...",
                        apiEndpoint: "/api/align/programs",
                        parentId: "solution"  // Falls back to portfolio if solution skipped
                    },
                    {
                        id: "team",
                        label: "Team",
                        placeholder: "Select a team...",
                        apiEndpoint: "/api/align/teams",
                        parentId: "program"
                    }
                ],
                cascadingValueField: "team"  // Final selection goes here
            },
            nextStep: "expected-role"
        },
        {
            id: "expected-role",
            message: "What role do you need?",
            input: {
                id: "expectedRole",
                type: "select",
                label: "Role",
                options: [
                    { value: "portfolio-lead", label: "Portfolio Lead" },
                    { value: "executive", label: "Executive" },
                    { value: "cpo", label: "CPO" },
                    { value: "rte", label: "RTE" },
                    { value: "po", label: "Product Owner" },
                    { value: "sm", label: "Scrum Master" },
                    { value: "solution-architect", label: "Solution Architect" },
                    { value: "tech-lead", label: "Tech Lead" },
                    { value: "coach", label: "Agile Coach" }
                ]
            },
            action: {
                type: "api-troubleshoot",
                endpoint: "/api/troubleshoot/align/permissions"
            }
        }
    ],
    ticketTemplate: {
        configurationItem: "Jira Align",
        assignmentGroup: "IT-JiraAlign-Support",
        priority: "3",
        summaryTemplate: "Jira Align Access Request - {team}",
        descriptionTemplate:
            "Access request for Jira Align resource:\n\n" +
            "User: {userEmail}\n" +
            "Portfolio: {portfolio}\n" +
            "Solution: {solution}\n" +
            "Program: {program}\n" +
            "Team: {team}\n" +
            "Requested Role: {expectedRole}"
    }
};
```

### Mock Data Structure

```typescript
// src/data/mock/align.ts

export interface AlignPortfolio {
    id: string;
    name: string;
    hasSolutions: boolean;
}

export interface AlignSolution {
    id: string;
    name: string;
    portfolioId: string;
}

export interface AlignProgram {
    id: string;
    name: string;
    solutionId?: string;
    portfolioId: string;
}

export interface AlignTeam {
    id: string;
    name: string;
    programId: string;
}

export const mockAlignPortfolios: AlignPortfolio[] = [
    { id: "p1", name: "Digital Transformation", hasSolutions: true },
    { id: "p2", name: "Platform Engineering", hasSolutions: false },  // No solutions - direct to programs
    { id: "p3", name: "Customer Experience", hasSolutions: true },
];

export const mockAlignSolutions: AlignSolution[] = [
    { id: "s1", name: "Mobile Solutions", portfolioId: "p1" },
    { id: "s2", name: "Web Solutions", portfolioId: "p1" },
    { id: "s3", name: "CX Platform", portfolioId: "p3" },
];

export const mockAlignPrograms: AlignProgram[] = [
    { id: "prog1", name: "Mobile App", solutionId: "s1", portfolioId: "p1" },
    { id: "prog2", name: "Mobile API", solutionId: "s1", portfolioId: "p1" },
    { id: "prog3", name: "Core Services", portfolioId: "p2" },  // Direct under portfolio
    { id: "prog4", name: "Infrastructure", portfolioId: "p2" },
];

export const mockAlignTeams: AlignTeam[] = [
    { id: "t1", name: "iOS Team", programId: "prog1" },
    { id: "t2", name: "Android Team", programId: "prog1" },
    { id: "t3", name: "API Team", programId: "prog2" },
    { id: "t4", name: "Platform Team", programId: "prog3" },
];

// Filter functions
export function getSolutionsByPortfolio(portfolioId: string) {
    return mockAlignSolutions.filter(s => s.portfolioId === portfolioId);
}

export function getProgramsBySolution(solutionId: string) {
    return mockAlignPrograms.filter(p => p.solutionId === solutionId);
}

export function getProgramsByPortfolio(portfolioId: string) {
    return mockAlignPrograms.filter(p => p.portfolioId === portfolioId && !p.solutionId);
}

export function getTeamsByProgram(programId: string) {
    return mockAlignTeams.filter(t => t.programId === programId);
}
```

### Critical Implementation Rules

1. **TypeScript:** Use strict types, no `any`
2. **React Query:** Use dependent queries with `enabled` for parent-child fetching
3. **Loading States:** Show skeleton/spinner for each cascading level
4. **Reset Logic:** Clear all child selections when parent changes
5. **Skip Empty:** If solutions are empty for a portfolio, skip directly to programs

### Git Commit Pattern

```
[TOOLS-377] feat(input): add cascading dropdown for Jira Align hierarchy
```

### Dependencies

- Story 5.2 (Jira Align Options Endpoints) - Backend endpoints must exist
- Story 2b.4 (Dynamic Input Rendering) - InputRenderer pattern

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 5.8]
- [Source: src/components/input/InputRenderer/InputRenderer.tsx]
- [Source: src/lib/api/hooks.ts]
- [Source: src/data/align/alignDefinitions.ts]
