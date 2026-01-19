# Story 6.10: Frontend KB Article Display [Frontend]

Status: ready-for-dev

---

## Story

**As a** user who might be able to self-resolve,
**I want** to see relevant KB articles before a ticket is created,
**So that** I can try to fix it myself.

---

## Acceptance Criteria

### AC1: KB Articles Section Displays

**Given** backend response includes `kb_articles` array
**When** UI renders
**Then** a "These articles might help" section displays with article links

### AC2: Article Links Open in New Tab

**Given** KB articles are displayed
**When** I click an article link
**Then** it opens in a new tab

### AC3: "This Didn't Help" Button

**Given** KB articles are displayed
**When** I click "This didn't help" button
**Then** flow continues to ticket creation
**And** button shows loading state during request

### AC4: Empty KB Array Skips Section

**Given** backend response has no `kb_articles` or empty array
**When** UI renders
**Then** KB section is not shown and flow proceeds normally

---

## Tasks / Subtasks

- [ ] **Task 1: Add "kb-suggestion" input type** (AC: #1, #4)
  - [ ] 1.1 Update `src/types/flow.ts` - Add "kb-suggestion" to InputType
  - [ ] 1.2 Add `kbArticles` field to FlowInput interface

- [ ] **Task 2: Create KbArticleDisplay component** (AC: #1-3)
  - [ ] 2.1 Create `src/components/input/KbArticleDisplay/KbArticleDisplay.tsx`
  - [ ] 2.2 Create `src/components/input/KbArticleDisplay/KbArticleDisplay.styles.ts`
  - [ ] 2.3 Implement article card with title and tool icon
  - [ ] 2.4 Add external link icon and target="_blank" rel="noopener"
  - [ ] 2.5 Add "This didn't help" button with loading state

- [ ] **Task 3: Update InputRenderer** (AC: #1-4)
  - [ ] 3.1 Import KbArticleDisplay component
  - [ ] 3.2 Add case for "kb-suggestion" type
  - [ ] 3.3 Pass kbArticles from input to component
  - [ ] 3.4 Handle empty/undefined articles (skip render)

- [ ] **Task 4: Wire KB display in flow definitions** (AC: #1-4)
  - [ ] 4.1 Update flow definitions to include kb-suggestion step
  - [ ] 4.2 Add conditional logic to skip if no articles

- [ ] **Task 5: Add mock KB article data** (AC: #1)
  - [ ] 5.1 Ensure mock knowledge.ts has articles per tool/issueType
  - [ ] 5.2 Add function to get articles by tool and issue type

- [ ] **Task 6: Write tests** (AC: #1-4)
  - [ ] 6.1 Unit tests for KbArticleDisplay component
  - [ ] 6.2 Test empty articles renders nothing
  - [ ] 6.3 Test "This didn't help" button callback
  - [ ] 6.4 Test links have target="_blank"

- [ ] **Task 7: Verify and finalize**
  - [ ] 7.1 Run `bun run lint`
  - [ ] 7.2 Run `bun run test`
  - [ ] 7.3 Run `bun run build`

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the specs repo.

### Existing Type Definition

From `src/types/api.ts`:
```typescript
export interface KnowledgeArticle {
    id: string;
    title: string;
    tool: Tool;
    issueType?: IssueType;
    content: string;
    lastUpdated: Date;
}
```

### Type Updates

```typescript
// In src/types/flow.ts

// Add to InputType union:
export type InputType =
    | "buttons"
    | "select"
    | "cascading-select"
    | "kb-suggestion"  // NEW
    | "text"
    | "email"
    | "textarea"
    | "user-search"
    | "ai-generated";

// Update FlowInput:
export interface FlowInput {
    // ... existing fields ...
    // For kb-suggestion: articles to display
    kbArticles?: KnowledgeArticle[];
}
```

### KbArticleDisplay Component

```typescript
// src/components/input/KbArticleDisplay/KbArticleDisplay.tsx

import type { KnowledgeArticle } from "@/types/api";

interface KbArticleDisplayProps {
    articles: KnowledgeArticle[];
    onDismiss: () => void;
    disabled?: boolean;
}

export default function KbArticleDisplay({
    articles,
    onDismiss,
    disabled = false
}: KbArticleDisplayProps) {
    const [isLoading, setIsLoading] = useState(false);

    // Don't render if no articles
    if (!articles || articles.length === 0) return null;

    const handleDismiss = () => {
        setIsLoading(true);
        onDismiss();
    };

    return (
        <motion.div className={styles.container()}>
            <div className={styles.header()}>
                <BookOpen className={styles.icon()} />
                <h4 className={styles.title()}>These articles might help</h4>
            </div>

            <div className={styles.articleList()}>
                {articles.map((article) => (
                    <a
                        key={article.id}
                        href={`/kb/${article.id}`}  // Or construct actual URL
                        target="_blank"
                        rel="noopener noreferrer"
                        className={styles.articleCard()}
                    >
                        <span className={styles.articleTitle()}>{article.title}</span>
                        <ExternalLink className={styles.externalIcon()} />
                    </a>
                ))}
            </div>

            <div className={styles.actions()}>
                <Button
                    onClick={handleDismiss}
                    variant="outline"
                    disabled={disabled || isLoading}
                >
                    {isLoading ? (
                        <>
                            <Loader2 className="h-4 w-4 animate-spin mr-2" />
                            Creating ticket...
                        </>
                    ) : (
                        "This didn't help, create a ticket"
                    )}
                </Button>
            </div>
        </motion.div>
    );
}
```

### Styles Pattern

```typescript
// src/components/input/KbArticleDisplay/KbArticleDisplay.styles.ts

import { tv } from "tailwind-variants";

export const kbArticleDisplayStyles = tv({
    slots: {
        container: "mt-4 p-4 bg-amber-50 border border-amber-200 rounded-lg",
        header: "flex items-center gap-2 mb-3",
        icon: "h-5 w-5 text-amber-600",
        title: "text-sm font-medium text-amber-900",
        articleList: "space-y-2 mb-4",
        articleCard: [
            "flex items-center justify-between",
            "p-3 bg-white rounded-md border border-amber-100",
            "hover:border-amber-300 hover:bg-amber-50",
            "transition-colors cursor-pointer"
        ],
        articleTitle: "text-sm font-medium text-gray-900",
        externalIcon: "h-4 w-4 text-gray-400",
        actions: "flex justify-end"
    }
});
```

### Integration in InputRenderer

```typescript
// In InputRenderer.tsx

// Add import
import KbArticleDisplay from "@/components/input/KbArticleDisplay/KbArticleDisplay.tsx";

// Add case in render logic:
if (input.type === "kb-suggestion") {
    if (!input.kbArticles || input.kbArticles.length === 0) {
        // Skip KB section, auto-proceed to next step
        onSubmit("no-articles", "No KB articles found");
        return null;
    }

    return (
        <KbArticleDisplay
            articles={input.kbArticles}
            onDismiss={() => onSubmit("dismissed", "User dismissed KB articles")}
            disabled={disabled}
        />
    );
}
```

### Flow Definition Example

```typescript
// In a flow definition (e.g., confluenceDefinitions.ts)

{
    id: "show-kb-articles",
    message: "Before creating a ticket, check if these articles help:",
    input: {
        id: "kbHelped",
        type: "kb-suggestion",
        label: "Knowledge Base Articles",
        // Articles would be populated dynamically from API response
        // or from a lookup based on tool/issueType
    },
    nextStep: "create-ticket"
}
```

### Article URL Pattern

For the article links, use one of these patterns:
1. Internal KB route: `/kb/${article.id}`
2. Confluence URL: `https://powerfulfinancial.atlassian.net/wiki/spaces/KB/pages/${article.id}`
3. External URL field in article data (if available)

For MVP, use a mock URL pattern like:
```typescript
const articleUrl = `https://powerfulfinancial.atlassian.net/wiki/spaces/KB/pages/${article.id}`;
```

### Critical Implementation Rules

1. **Accessibility:** All links must have proper ARIA labels
2. **Security:** All external links must have `rel="noopener noreferrer"`
3. **Loading States:** Show spinner on "This didn't help" button
4. **Conditional Render:** Component returns `null` when no articles

### Git Commit Pattern

```
[TOOLS-377] feat(kb): add KB article display component for self-service
```

### Dependencies

- Story 6.5 (Mock KB Lookup Service) - Backend provides articles
- Story 6.6 (KB Integration in Flows) - Backend returns articles in response
- Story 2b.4 (Dynamic Input Rendering) - InputRenderer pattern

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 6.10]
- [Source: src/types/api.ts - KnowledgeArticle interface]
- [Source: src/data/mock/knowledge.ts - Mock articles]
- [Source: src/components/input/InputRenderer/InputRenderer.tsx]
