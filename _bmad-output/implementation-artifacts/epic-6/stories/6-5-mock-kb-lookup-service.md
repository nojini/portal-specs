# Story 6.5: Mock KB Lookup Service

Status: ready-for-dev

---

## Story

As a **developer**,
I want **a mock Knowledge Base service**,
So that **I can test KB lookup without real integration**.

---

## Acceptance Criteria

### AC1: KBService Class Exists

**Given** `app/services/kb.py` contains KBService
**When** `use_mock_services` is True
**Then** MockKBService behavior is used

### AC2: Search Returns Mock Articles

**Given** I call `service.search(query, tool)`
**When** using mock client
**Then** it returns mock KB articles with id, title, url

### AC3: Pattern Matching for SSO/Browser

**Given** query matches known SSO/browser patterns
**When** mock processes it
**Then** it returns relevant mock articles with high confidence

### AC4: Unknown Patterns Return Low Confidence

**Given** query doesn't match known patterns
**When** mock processes it
**Then** it returns empty articles array with low confidence

---

## Tasks / Subtasks

- [ ] **Task 1: Create KB schemas** (AC: #2)
  - [ ] 1.1 Create `app/schemas/kb.py` with KBArticle, KBSearchResult

- [ ] **Task 2: Create KBService** (AC: #1, #2, #3, #4)
  - [ ] 2.1 Create `app/services/kb.py`
  - [ ] 2.2 Implement mock search with pattern matching
  - [ ] 2.3 Return high confidence for SSO/browser patterns
  - [ ] 2.4 Return low confidence for unknown patterns

- [ ] **Task 3: Write unit tests**
  - [ ] 3.1 Test search returns articles for SSO queries
  - [ ] 3.2 Test search returns articles for browser queries
  - [ ] 3.3 Test search returns low confidence for unknown queries

- [ ] **Task 4: Verify and finalize**
  - [ ] 4.1 Run full test suite
  - [ ] 4.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Schema Pattern

```python
class KBArticle(CamelModel):
    id: str
    title: str
    url: str

class KBSearchResult(CamelModel):
    articles: list[KBArticle]
    match_confidence: float
```

### Service Pattern

```python
# Mock patterns for pattern matching
SSO_PATTERNS = ["sso", "login", "sign in", "authentication", "single sign"]
BROWSER_PATTERNS = ["cache", "browser", "cookie", "refresh", "clear"]

MOCK_ARTICLES = {
    "sso": [
        KBArticle(id="KB001", title="SSO login troubleshooting", url="..."),
    ],
    "browser": [
        KBArticle(id="KB002", title="How to clear browser cache", url="..."),
    ],
}

class KBService:
    def __init__(self, use_mock: bool | None = None):
        self._use_mock = use_mock if use_mock is not None else settings.use_mock_services

    async def search(self, query: str, tool: str) -> KBSearchResult:
        if self._use_mock:
            return self._mock_search(query, tool)
        raise NotImplementedError("Real KB lookup not yet implemented")

    def _mock_search(self, query: str, tool: str) -> KBSearchResult:
        # Pattern matching logic
        ...
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **CamelModel:** Use for all schemas
3. **Pattern matching:** Case-insensitive search

### Git Commit Pattern

```
[TOOLS-377] feat(kb): add mock KB lookup service
```

### Dependencies

- Story 6.4 (Miro Flow Definitions) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 6.5]
