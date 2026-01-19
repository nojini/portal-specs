# Story 2a.10: "Not Sure" Tool Classification

Status: review

---

## Story

As a **user who doesn't know which tool**,
I want **to describe my problem and have AI figure it out**,
So that **I still get help**.

---

## Acceptance Criteria

### AC1: Not Sure Prompt Template Exists

**Given** user selected "Not sure" as tool
**When** classification runs
**Then** a special prompt template handles tool + issue_type classification

### AC2: Tool Classification Response

**Given** user described "I can't find my Miro board"
**When** AI classification runs with tool=None
**Then** it returns:
- `tool`: "miro" (or detected tool)
- `issue_type`: "board_access" (or detected type)
- `confidence`: score

### AC3: Available Tools List

**Given** the "not_sure" prompt
**When** sent to AI
**Then** it includes list of available tools with descriptions:
- confluence: Wiki/documentation
- jira: Project tracking
- miro: Whiteboard/diagrams
- jira_align: Portfolio management

### AC4: Low Confidence Handling

**Given** AI cannot determine tool with >=60% confidence
**When** classification returns
**Then** `needs_clarification` flag is True
**And** `clarifying_question` contains suggested question

### AC5: Classify Issue Method Handles Not Sure

**Given** IssueClassifier.classify_issue() is called with tool="not_sure"
**When** it processes the request
**Then** it uses the "not_sure" prompt template
**And** returns both tool and issue_type

### AC6: Confidence Thresholds Defined

**Given** classification result
**When** checking confidence:
- >=80%: High confidence, route directly
- 60-79%: Medium confidence, can proceed but may ask confirmation
- <60%: Low confidence, needs clarification

---

## Tasks / Subtasks

- [ ] **Task 1: Add "not_sure" prompt template** (AC: #1, #3)
  - [ ] 1.1 Create NOT_SURE_CLASSIFICATION_PROMPT_TEMPLATE in prompts.py
  - [ ] 1.2 Include all available tools with descriptions
  - [ ] 1.3 Request both tool and issue_type in response

- [ ] **Task 2: Add tool definitions** (AC: #3)
  - [ ] 2.1 Add AVAILABLE_TOOLS constant in issue_types.py
  - [ ] 2.2 Include descriptions for each tool

- [ ] **Task 3: Update prompts.py** (AC: #1, #2)
  - [ ] 3.1 Add build_not_sure_prompt() function
  - [ ] 3.2 Handle tool=None or tool="not_sure" in build_classification_prompt

- [ ] **Task 4: Update ClassificationResult** (AC: #2, #4)
  - [ ] 4.1 Add needs_clarification: bool field
  - [ ] 4.2 Add clarifying_question: str | None field

- [ ] **Task 5: Update IssueClassifier** (AC: #5)
  - [ ] 5.1 Detect "not_sure" tool in classify_issue
  - [ ] 5.2 Use appropriate prompt template
  - [ ] 5.3 Set needs_clarification based on confidence

- [ ] **Task 6: Add confidence constants** (AC: #6)
  - [ ] 6.1 Add NOT_SURE_CONFIDENCE_THRESHOLD = 0.60 to issue_classifier.py
  - [ ] 6.2 Update is_high_confidence() to work with not_sure

- [ ] **Task 7: Write unit tests** (AC: #1-#6)
  - [ ] 7.1 Test not_sure prompt includes all tools
  - [ ] 7.2 Test classification returns tool and issue_type
  - [ ] 7.3 Test low confidence triggers clarification
  - [ ] 7.4 Test is_high_confidence with different thresholds

- [ ] **Task 8: Verify and finalize** (AC: all)
  - [ ] 8.1 Run full test suite - ensure no regressions
  - [ ] 8.2 Run ruff linter - ensure passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence

**From Story 2a.2 Issue Classification:**
- IssueClassifier exists with classify_issue() method
- Uses BedrockClassifier for AI calls
- CONFIDENCE_THRESHOLD = 0.80 for direct routing

**From existing classification.py:**
- ClassificationResult already has `tool: str | None` field
- Prepared for not_sure case

### Complete Implementation Guide

```python
# Add to app/core/issue_types.py

# Available tools for "not_sure" classification
AVAILABLE_TOOLS: dict[str, str] = {
    "confluence": "Wiki and documentation platform for team collaboration",
    "jira": "Project and issue tracking for software development",
    "jira_align": "Portfolio management and enterprise planning",
    "miro": "Online whiteboard for visual collaboration and diagrams",
}


def format_tools_for_prompt() -> str:
    """Format available tools for inclusion in not_sure prompts.

    Returns:
        Formatted string listing tools and descriptions
    """
    lines = []
    for tool, description in AVAILABLE_TOOLS.items():
        lines.append(f"- {tool}: {description}")
    return "\n".join(lines)
```

```python
# Add to app/services/prompts.py

NOT_SURE_CLASSIFICATION_PROMPT_TEMPLATE = """You are an IT support classification system. \
The user is unsure which tool their issue relates to. Analyze their description to determine \
BOTH the tool and issue type.

AVAILABLE TOOLS:
{tools_description}

USER'S DESCRIPTION:
{user_input}

INSTRUCTIONS:
1. Determine which tool the issue relates to
2. Determine the issue type for that tool
3. Assign a confidence score (0.0 to 1.0):
   - 0.85-0.95: Clear tool and issue type
   - 0.75-0.85: Clear tool, issue type can be inferred
   - 0.60-0.75: Tool can be determined, issue type vague
   - 0.40-0.60: Very ambiguous, best guess
   - <0.40: Cannot determine tool with confidence
4. If confidence < 0.60, suggest a clarifying question

RESPONSE FORMAT (JSON only, no explanation):
{{
  "tool": "<one of: confluence, jira, jira_align, miro, or null if cannot determine>",
  "issue_type": "<issue type for the tool, or 'general' if unclear>",
  "confidence": <0.0 to 1.0>,
  "extracted_entities": {{}},
  "clarifying_question": "<question to ask user if confidence < 0.60, otherwise null>"
}}

Respond with only the JSON object."""


def build_not_sure_prompt(user_input: str) -> str:
    """Build a classification prompt for when user selected 'not_sure'.

    Args:
        user_input: User's natural language description of their issue

    Returns:
        Formatted prompt string for Bedrock classification
    """
    from ..core.issue_types import format_tools_for_prompt

    tools_description = format_tools_for_prompt()

    return NOT_SURE_CLASSIFICATION_PROMPT_TEMPLATE.format(
        tools_description=tools_description,
        user_input=user_input,
    )


# Update build_classification_prompt to handle not_sure
def build_classification_prompt(
    tool: str | None,
    user_input: str,
    context: dict[str, Any],
) -> str:
    """Build a classification prompt for the given tool and user input.

    Args:
        tool: Tool identifier (e.g., "confluence", "jira") or None/"not_sure"
        user_input: User's natural language description of their issue
        context: Additional context (session_id, etc.)

    Returns:
        Formatted prompt string for Bedrock classification
    """
    # Handle "not_sure" case
    if tool is None or tool == "not_sure":
        return build_not_sure_prompt(user_input)

    # Existing tool-specific logic
    issue_types_description = format_issue_types_for_prompt(tool)
    entity_types = get_extractable_entities_for_tool(tool)
    entity_types_str = ", ".join(entity_types) if entity_types else "none"

    return CLASSIFICATION_PROMPT_TEMPLATE.format(
        tool=tool,
        user_input=user_input,
        issue_types_description=issue_types_description,
        entity_types=entity_types_str,
    )
```

```python
# Update app/schemas/classification.py

class ClassificationResult(CamelModel):
    """Result of AI classification for user issue."""

    issue_type: str = Field(
        description="Classified issue type (e.g., 'space_access', 'no_jira_access')"
    )
    confidence: float = Field(
        ge=0.0,
        le=1.0,
        description="Confidence score from 0.0 to 1.0",
    )
    extracted_entities: dict[str, str] = Field(
        default_factory=dict,
        description="Extracted entities from user input",
    )
    tool: str | None = Field(
        default=None,
        description="Classified tool if user selected 'not_sure'",
    )
    needs_clarification: bool = Field(
        default=False,
        description="True if confidence is below threshold and clarification needed",
    )
    clarifying_question: str | None = Field(
        default=None,
        description="Question to ask user when needs_clarification is True",
    )
```

```python
# Update app/services/issue_classifier.py

# Add threshold for not_sure classification
NOT_SURE_CONFIDENCE_THRESHOLD = 0.60

class IssueClassifier:
    """Service for classifying user issues by tool context."""

    def __init__(self, bedrock: BedrockClassifier) -> None:
        self._bedrock = bedrock

    async def classify_issue(
        self,
        tool: str | None,
        user_input: str,
        context: dict[str, Any] | None = None,
    ) -> ClassificationResult:
        """Classify user issue, optionally determining tool if 'not_sure'.

        Args:
            tool: The tool selected by user, or None/"not_sure"
            user_input: User's natural language description
            context: Additional context

        Returns:
            ClassificationResult with issue_type, confidence, and optionally tool
        """
        context = context or {}
        is_not_sure = tool is None or tool == "not_sure"

        logger.info(
            "issue_classification_start",
            tool=tool,
            is_not_sure=is_not_sure,
            input_length=len(user_input),
        )

        prompt = build_classification_prompt(tool, user_input, context)

        result = await self._bedrock.classify(
            prompt=prompt,
            context={"tool": tool, "user_input": user_input, **context},
        )

        # Set needs_clarification for not_sure with low confidence
        if is_not_sure and result.confidence < NOT_SURE_CONFIDENCE_THRESHOLD:
            result.needs_clarification = True
            if not result.clarifying_question:
                result.clarifying_question = (
                    f"This sounds like it might be about {result.tool}. Is that right?"
                )

        logger.info(
            "issue_classification_complete",
            tool=result.tool if is_not_sure else tool,
            issue_type=result.issue_type,
            confidence=result.confidence,
            needs_clarification=result.needs_clarification,
        )

        return result

    def is_high_confidence(
        self, result: ClassificationResult, is_not_sure: bool = False
    ) -> bool:
        """Check if classification confidence meets threshold.

        Args:
            result: ClassificationResult from classify_issue
            is_not_sure: Whether this was a "not_sure" classification

        Returns:
            True if confidence meets appropriate threshold
        """
        threshold = NOT_SURE_CONFIDENCE_THRESHOLD if is_not_sure else CONFIDENCE_THRESHOLD
        return result.confidence >= threshold
```

### Test Implementation

```python
# tests/services/test_prompts.py - Add tests

class TestBuildNotSurePrompt:
    """Tests for build_not_sure_prompt function."""

    def test_includes_all_available_tools(self):
        """Prompt includes all available tools."""
        prompt = build_not_sure_prompt("I need help")

        assert "confluence" in prompt.lower()
        assert "jira" in prompt.lower()
        assert "miro" in prompt.lower()
        assert "jira_align" in prompt.lower()

    def test_includes_user_input(self):
        """Prompt includes user's description."""
        prompt = build_not_sure_prompt("I can't find my board")
        assert "I can't find my board" in prompt


class TestBuildClassificationPromptNotSure:
    """Tests for not_sure handling in build_classification_prompt."""

    def test_none_tool_uses_not_sure_prompt(self):
        """tool=None uses not_sure prompt template."""
        prompt = build_classification_prompt(None, "help me", {})
        assert "AVAILABLE TOOLS" in prompt

    def test_not_sure_tool_uses_not_sure_prompt(self):
        """tool='not_sure' uses not_sure prompt template."""
        prompt = build_classification_prompt("not_sure", "help me", {})
        assert "AVAILABLE TOOLS" in prompt
```

```python
# tests/services/test_issue_classifier.py - Add tests

class TestNotSureClassification:
    """Tests for 'not_sure' tool classification."""

    @pytest.mark.asyncio
    async def test_not_sure_classification_returns_tool(
        self, classifier: IssueClassifier, mock_bedrock: Mock
    ):
        """Not sure classification returns detected tool."""
        mock_bedrock.classify.return_value = ClassificationResult(
            issue_type="board_access",
            confidence=0.85,
            tool="miro",
        )

        result = await classifier.classify_issue(
            tool=None,
            user_input="I can't find my Miro board",
        )

        assert result.tool == "miro"
        assert result.issue_type == "board_access"

    @pytest.mark.asyncio
    async def test_low_confidence_sets_needs_clarification(
        self, classifier: IssueClassifier, mock_bedrock: Mock
    ):
        """Low confidence triggers needs_clarification."""
        mock_bedrock.classify.return_value = ClassificationResult(
            issue_type="general",
            confidence=0.50,
            tool="confluence",
        )

        result = await classifier.classify_issue(
            tool="not_sure",
            user_input="something is broken",
        )

        assert result.needs_clarification is True
        assert result.clarifying_question is not None
        assert "confluence" in result.clarifying_question

    @pytest.mark.asyncio
    async def test_high_confidence_no_clarification(
        self, classifier: IssueClassifier, mock_bedrock: Mock
    ):
        """High confidence does not need clarification."""
        mock_bedrock.classify.return_value = ClassificationResult(
            issue_type="space_access",
            confidence=0.85,
            tool="confluence",
        )

        result = await classifier.classify_issue(
            tool="not_sure",
            user_input="can't access my confluence space",
        )

        assert result.needs_clarification is False
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative
3. **External imports:** Always absolute
4. **Logging:** Use structlog with context binding
5. **Line length:** 100 characters max

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(classification): add not-sure tool classification
```

### Important Notes

1. **Confidence thresholds:** 60% for not_sure, 80% for known tools
2. **Clarifying question:** Generated automatically if AI doesn't provide one
3. **Backward compatible:** Existing tool-specific classification unchanged
4. **Schema extends:** ClassificationResult gets new optional fields

### Dependencies

- Story 2a.2 (Issue Classification) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.10]
- [Source: app/services/issue_classifier.py]
- [Source: app/services/prompts.py]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- Added AVAILABLE_TOOLS constant and format_tools_for_prompt() to issue_types.py
- Created NOT_SURE_CLASSIFICATION_PROMPT_TEMPLATE and build_not_sure_prompt() in prompts.py
- Updated build_classification_prompt() to handle None/"not_sure" tool
- Added needs_clarification and clarifying_question fields to ClassificationResult
- Updated IssueClassifier.classify_issue() to handle not_sure case
- Added NOT_SURE_CONFIDENCE_THRESHOLD = 0.60
- Auto-generates clarifying question when AI doesn't provide one
- All 459 tests pass (15 new tests for not_sure)

### File List

- app/core/issue_types.py (MODIFIED - added AVAILABLE_TOOLS, format_tools_for_prompt)
- app/services/prompts.py (MODIFIED - added not_sure prompt template)
- app/schemas/classification.py (MODIFIED - added new fields)
- app/services/issue_classifier.py (MODIFIED - not_sure handling)
- tests/services/test_prompts.py (MODIFIED - 7 new tests)
- tests/services/test_issue_classifier.py (MODIFIED - 8 new tests)

