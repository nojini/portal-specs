# Story 4.5: Jira Diagnostics (Mock)

Status: ready-for-dev

---

## Story

As a **developer**,
I want **mock diagnostic checks for Jira**,
So that **I can test different resolution scenarios**.

---

## Acceptance Criteria

### AC1: JiraClient Has check_jira_access Method

**Given** JiraClient exists
**When** I call `client.check_jira_access(user_email)`
**Then** it returns mock result: `{has_access: bool, can_fix: bool}`

### AC2: JiraClient Has check_project_role Method

**Given** I call `client.check_project_role(project_key, user_email)`
**When** using mock
**Then** it returns mock result: `{has_role: bool, current_role: str | None, can_fix: bool}`

### AC3: Role Comparison Logic

**Given** user expects "Engineer" but has no role
**When** diagnostics compare roles
**Then** result indicates role mismatch via `has_role: false`
**And** `can_fix` indicates if auto-fix is possible

### AC4: JiraClient Has provision_access Method

**Given** auto-fix is possible for no Jira access
**When** `client.provision_access(user_email)` is called
**Then** it logs the action and returns `{success: bool}`

### AC5: JiraClient Has grant_project_role Method

**Given** auto-fix is possible for missing role
**When** `client.grant_project_role(project_key, user_email, role)` is called
**Then** it logs the action and returns `{success: bool}`

### AC6: Mock Mode Configurable Scenarios

**Given** mock mode is enabled
**When** diagnostic methods are called
**Then** results can be configured via `configure_mock_scenario()`
**And** different scenarios can be simulated (pass/fail/no_fix)

### AC7: Response Schemas Use CamelModel

**Given** any diagnostic response is returned
**When** serialized to JSON
**Then** all fields use camelCase format (per CamelModel pattern)

---

## Tasks / Subtasks

- [ ] **Task 1: Create diagnostic response schemas** (AC: #1, #2, #7)
  - [ ] 1.1 Add `JiraAccessResult` schema to `app/schemas/jira.py`
  - [ ] 1.2 Add `JiraProjectRoleResult` schema to `app/schemas/jira.py`
  - [ ] 1.3 Add `JiraAutoFixResult` schema to `app/schemas/jira.py`
  - [ ] 1.4 All schemas inherit from CamelModel

- [ ] **Task 2: Add check_jira_access method** (AC: #1, #6)
  - [ ] 2.1 Add method signature to JiraClient
  - [ ] 2.2 Implement mock response based on scenario
  - [ ] 2.3 Default mock returns `{has_access: True, can_fix: True}`

- [ ] **Task 3: Add check_project_role method** (AC: #2, #3, #6)
  - [ ] 3.1 Add method signature to JiraClient
  - [ ] 3.2 Implement mock response based on scenario
  - [ ] 3.3 Default mock returns `{has_role: False, current_role: None, can_fix: True}`

- [ ] **Task 4: Add provision_access method** (AC: #4, #6)
  - [ ] 4.1 Add method signature to JiraClient
  - [ ] 4.2 Implement mock with logging
  - [ ] 4.3 Default mock returns `{success: True}`

- [ ] **Task 5: Add grant_project_role method** (AC: #5, #6)
  - [ ] 5.1 Add method signature to JiraClient
  - [ ] 5.2 Implement mock with logging
  - [ ] 5.3 Default mock returns `{success: True}`

- [ ] **Task 6: Add mock scenario configuration** (AC: #6)
  - [ ] 6.1 Add `_mock_scenario` attribute to JiraClient
  - [ ] 6.2 Add `configure_mock_scenario()` method
  - [ ] 6.3 Scenarios: "default", "no_access", "has_access", "no_fix"

- [ ] **Task 7: Write unit tests** (AC: #1-#7)
  - [ ] 7.1 Create or update `tests/services/tools/test_jira.py`
  - [ ] 7.2 Test check_jira_access returns expected structure
  - [ ] 7.3 Test check_project_role returns expected structure
  - [ ] 7.4 Test provision_access returns success
  - [ ] 7.5 Test grant_project_role returns success
  - [ ] 7.6 Test mock scenario configuration
  - [ ] 7.7 Test response serializes to camelCase

- [ ] **Task 8: Verify and finalize** (AC: all)
  - [ ] 8.1 Run full test suite - ensure no regressions
  - [ ] 8.2 Run ruff linter - ensure passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 4.4, 2a.8)

**From Story 4.4 (Jira Flow Definitions):**
- Flows use diagnostic actions with `service="jira"`, methods:
  - `check_jira_access` - For no_jira_access flow
  - `check_project_role` - For missing_project_access flow
- Auto-fix actions use methods:
  - `provision_access` - For no_jira_access flow
  - `grant_project_role` - For missing_project_access flow

**From Story 2a.8 (Mock Diagnostics Service):**
- DiagnosticsService exists with `run_checks()` method
- Dispatches to tool clients based on `check.service`
- 6-second timeout handling

**From Story 4.1 (Mock Jira Adapter):**
- JiraClient exists in `app/services/tools/jira.py`
- Has `get_projects()` method
- Uses `use_mock=True` pattern

### Response Schema Implementation

```python
# Add to app/schemas/jira.py

class JiraAccessResult(CamelModel):
    """Result of Jira access check.

    Attributes:
        has_access: Whether user has Jira access
        can_fix: Whether auto-fix is possible
        message: Optional description of the result
    """

    has_access: bool
    can_fix: bool
    message: str | None = None


class JiraProjectRoleResult(CamelModel):
    """Result of Jira project role check.

    Attributes:
        has_role: Whether user has the expected role
        current_role: User's current role (if any)
        can_fix: Whether auto-fix is possible
        message: Optional description of the result
    """

    has_role: bool
    current_role: str | None = None
    can_fix: bool
    message: str | None = None


class JiraAutoFixResult(CamelModel):
    """Result of Jira auto-fix operation.

    Attributes:
        success: Whether the operation succeeded
        message: Description of the result
    """

    success: bool
    message: str | None = None
```

### JiraClient Method Implementation

```python
# Add to app/services/tools/jira.py

class JiraClient:
    """Mock Jira client for development and testing."""

    def __init__(self, use_mock: bool = True) -> None:
        self._use_mock = use_mock
        self._mock_scenario = "default"

    def configure_mock_scenario(self, scenario: str) -> None:
        """Configure mock scenario for testing.

        Args:
            scenario: One of "default", "no_access", "has_access", "no_fix"
        """
        self._mock_scenario = scenario

    async def check_jira_access(self, user_email: str) -> JiraAccessResult:
        """Check if user has basic Jira access.

        Args:
            user_email: User's email address

        Returns:
            JiraAccessResult with access status
        """
        logger.info(
            "check_jira_access",
            user_email=user_email,
            mock_mode=self._use_mock,
        )

        if self._use_mock:
            if self._mock_scenario == "no_access":
                return JiraAccessResult(
                    has_access=False,
                    can_fix=True,
                    message="User does not have Jira access",
                )
            if self._mock_scenario == "no_fix":
                return JiraAccessResult(
                    has_access=False,
                    can_fix=False,
                    message="User does not have Jira access (manual intervention required)",
                )
            # Default: user has access
            return JiraAccessResult(
                has_access=True,
                can_fix=True,
                message="User has Jira access",
            )

        # Real API call (future implementation)
        raise NotImplementedError("Real Jira API not yet implemented")

    async def check_project_role(
        self, project_key: str, user_email: str, expected_role: str | None = None
    ) -> JiraProjectRoleResult:
        """Check user's role on a Jira project.

        Args:
            project_key: Jira project key
            user_email: User's email address
            expected_role: Expected role to check against

        Returns:
            JiraProjectRoleResult with role status
        """
        logger.info(
            "check_project_role",
            project_key=project_key,
            user_email=user_email,
            expected_role=expected_role,
            mock_mode=self._use_mock,
        )

        if self._use_mock:
            if self._mock_scenario == "has_access":
                return JiraProjectRoleResult(
                    has_role=True,
                    current_role=expected_role or "Engineer",
                    can_fix=True,
                    message="User already has the requested role",
                )
            if self._mock_scenario == "no_fix":
                return JiraProjectRoleResult(
                    has_role=False,
                    current_role=None,
                    can_fix=False,
                    message="Role cannot be automatically granted (requires approval)",
                )
            # Default: user doesn't have role, can auto-fix
            return JiraProjectRoleResult(
                has_role=False,
                current_role=None,
                can_fix=True,
                message="User does not have the requested role",
            )

        # Real API call (future implementation)
        raise NotImplementedError("Real Jira API not yet implemented")

    async def provision_access(self, user_email: str) -> JiraAutoFixResult:
        """Provision basic Jira access for a user.

        Args:
            user_email: User's email address

        Returns:
            JiraAutoFixResult with operation status
        """
        logger.info(
            "provision_jira_access",
            user_email=user_email,
            mock_mode=self._use_mock,
        )

        if self._use_mock:
            if self._mock_scenario == "no_fix":
                return JiraAutoFixResult(
                    success=False,
                    message="Failed to provision access (manual intervention required)",
                )
            return JiraAutoFixResult(
                success=True,
                message="Jira access provisioned successfully",
            )

        # Real API call (future implementation)
        raise NotImplementedError("Real Jira API not yet implemented")

    async def grant_project_role(
        self, project_key: str, user_email: str, role: str
    ) -> JiraAutoFixResult:
        """Grant a role to a user on a Jira project.

        Args:
            project_key: Jira project key
            user_email: User's email address
            role: Role to grant

        Returns:
            JiraAutoFixResult with operation status
        """
        logger.info(
            "grant_project_role",
            project_key=project_key,
            user_email=user_email,
            role=role,
            mock_mode=self._use_mock,
        )

        if self._use_mock:
            if self._mock_scenario == "no_fix":
                return JiraAutoFixResult(
                    success=False,
                    message=f"Failed to grant {role} role (requires approval)",
                )
            return JiraAutoFixResult(
                success=True,
                message=f"{role} role granted on project {project_key}",
            )

        # Real API call (future implementation)
        raise NotImplementedError("Real Jira API not yet implemented")
```

### Test Implementation

```python
# tests/services/tools/test_jira.py (add these tests)

class TestJiraAccessCheck:
    """Tests for Jira access diagnostic methods."""

    @pytest.fixture
    def mock_jira_client(self):
        """Create mock Jira client."""
        return JiraClient(use_mock=True)

    async def test_check_jira_access_default_has_access(self, mock_jira_client):
        """Default mock returns has_access=True."""
        result = await mock_jira_client.check_jira_access("user@example.com")

        assert result.has_access is True
        assert result.can_fix is True

    async def test_check_jira_access_no_access_scenario(self, mock_jira_client):
        """no_access scenario returns has_access=False."""
        mock_jira_client.configure_mock_scenario("no_access")

        result = await mock_jira_client.check_jira_access("user@example.com")

        assert result.has_access is False
        assert result.can_fix is True

    async def test_check_jira_access_no_fix_scenario(self, mock_jira_client):
        """no_fix scenario returns can_fix=False."""
        mock_jira_client.configure_mock_scenario("no_fix")

        result = await mock_jira_client.check_jira_access("user@example.com")

        assert result.has_access is False
        assert result.can_fix is False


class TestJiraProjectRoleCheck:
    """Tests for Jira project role diagnostic methods."""

    @pytest.fixture
    def mock_jira_client(self):
        """Create mock Jira client."""
        return JiraClient(use_mock=True)

    async def test_check_project_role_default_no_role(self, mock_jira_client):
        """Default mock returns has_role=False, can_fix=True."""
        result = await mock_jira_client.check_project_role(
            "PROJ_A", "user@example.com", "Engineer"
        )

        assert result.has_role is False
        assert result.current_role is None
        assert result.can_fix is True

    async def test_check_project_role_has_access_scenario(self, mock_jira_client):
        """has_access scenario returns has_role=True."""
        mock_jira_client.configure_mock_scenario("has_access")

        result = await mock_jira_client.check_project_role(
            "PROJ_A", "user@example.com", "Engineer"
        )

        assert result.has_role is True
        assert result.current_role == "Engineer"

    async def test_check_project_role_no_fix_scenario(self, mock_jira_client):
        """no_fix scenario returns can_fix=False."""
        mock_jira_client.configure_mock_scenario("no_fix")

        result = await mock_jira_client.check_project_role(
            "PROJ_A", "user@example.com", "Admin"
        )

        assert result.has_role is False
        assert result.can_fix is False


class TestJiraAutoFix:
    """Tests for Jira auto-fix methods."""

    @pytest.fixture
    def mock_jira_client(self):
        """Create mock Jira client."""
        return JiraClient(use_mock=True)

    async def test_provision_access_success(self, mock_jira_client):
        """provision_access returns success=True by default."""
        result = await mock_jira_client.provision_access("user@example.com")

        assert result.success is True

    async def test_provision_access_no_fix_fails(self, mock_jira_client):
        """no_fix scenario fails provision_access."""
        mock_jira_client.configure_mock_scenario("no_fix")

        result = await mock_jira_client.provision_access("user@example.com")

        assert result.success is False

    async def test_grant_project_role_success(self, mock_jira_client):
        """grant_project_role returns success=True by default."""
        result = await mock_jira_client.grant_project_role(
            "PROJ_A", "user@example.com", "Engineer"
        )

        assert result.success is True
        assert "Engineer" in result.message
        assert "PROJ_A" in result.message

    async def test_grant_project_role_no_fix_fails(self, mock_jira_client):
        """no_fix scenario fails grant_project_role."""
        mock_jira_client.configure_mock_scenario("no_fix")

        result = await mock_jira_client.grant_project_role(
            "PROJ_A", "user@example.com", "Admin"
        )

        assert result.success is False


class TestJiraResponseSerialization:
    """Tests for CamelCase response serialization."""

    def test_jira_access_result_serializes_camelcase(self):
        """JiraAccessResult serializes to camelCase."""
        result = JiraAccessResult(
            has_access=True,
            can_fix=True,
            message="Test",
        )
        data = result.model_dump(by_alias=True)

        assert "hasAccess" in data
        assert "canFix" in data

    def test_jira_project_role_result_serializes_camelcase(self):
        """JiraProjectRoleResult serializes to camelCase."""
        result = JiraProjectRoleResult(
            has_role=False,
            current_role="Engineer",
            can_fix=True,
        )
        data = result.model_dump(by_alias=True)

        assert "hasRole" in data
        assert "currentRole" in data
        assert "canFix" in data

    def test_jira_auto_fix_result_serializes_camelcase(self):
        """JiraAutoFixResult serializes to camelCase."""
        result = JiraAutoFixResult(success=True, message="Done")
        data = result.model_dump(by_alias=True)

        assert "success" in data
        assert "message" in data
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ...schemas.jira import`)
3. **External imports:** Always absolute (`import structlog`)
4. **Async:** Use `async def` for methods that will eventually be async
5. **Logging:** Use structlog with context binding
6. **All response models:** Inherit from CamelModel

### Project Structure After Implementation

```
app/
├── schemas/
│   └── jira.py              # UPDATED: Added diagnostic result schemas
└── services/
    └── tools/
        └── jira.py          # UPDATED: Added diagnostic methods

tests/
└── services/
    └── tools/
        └── test_jira.py     # UPDATED: Added diagnostic method tests
```

### Git Commit Pattern

Epic 4 belongs to TOOLS-377:
```
[TOOLS-377] feat(jira): add mock diagnostic methods to JiraClient
```

### Important Notes

1. **Mock scenarios** - Similar pattern to ConfluenceClient for testing different paths
2. **Async methods** - All diagnostic methods are async for future real API calls
3. **Logging** - All operations log their parameters for debugging
4. **Integration with DiagnosticsService** - These methods will be dispatched from DiagnosticsService

### Dependencies

- Story 4.1 (Mock Jira Adapter) - COMPLETED
- Story 4.4 (Jira Flow Definitions) - COMPLETED
- Story 2a.8 (Mock Diagnostics Service) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Async Architecture]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 4.5]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-8-mock-diagnostics-service.md]
- [Source: _bmad-output/implementation-artifacts/epic-4/stories/4-4-jira-flow-definitions-core-set.md]
