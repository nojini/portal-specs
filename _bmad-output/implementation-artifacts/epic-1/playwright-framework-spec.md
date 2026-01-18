# Playwright Framework Specification

**Project**: GTO Agile Tooling Portal Frontend
**Generated**: 2026-01-17
**Test Architect**: Murat (TEA)
**Target Repository**: `gto-agile-tooling-portal-frontend`

---

## Overview

This specification defines the Playwright E2E test infrastructure for the React 19 frontend. It focuses on testing user journeys through the help desk wizard, validating API integration, and ensuring accessibility compliance.

---

## Technology Stack

| Component | Package | Version | Purpose |
|-----------|---------|---------|---------|
| E2E Framework | @playwright/test | 1.48+ | E2E test runner |
| Browser Engines | chromium, firefox, webkit | Latest | Cross-browser testing |
| Accessibility | @axe-core/playwright | 4.10+ | Accessibility testing |
| Faker | @faker-js/faker | 9.0+ | Test data generation |

---

## Directory Structure

```
gto-agile-tooling-portal-frontend/
├── playwright.config.ts              # Main config (environment router)
├── playwright/
│   ├── config/
│   │   ├── base.config.ts            # Shared config
│   │   ├── local.config.ts           # Local environment
│   │   └── staging.config.ts         # Staging environment
│   ├── support/
│   │   ├── fixtures/
│   │   │   ├── index.ts              # Merged fixtures export
│   │   │   ├── api-fixture.ts        # API request helpers
│   │   │   ├── session-fixture.ts    # Session management
│   │   │   └── accessibility-fixture.ts
│   │   ├── helpers/
│   │   │   ├── api-request.ts        # Pure HTTP functions
│   │   │   ├── session-helpers.ts    # Session state helpers
│   │   │   └── test-data.ts          # Factory functions
│   │   └── global-setup.ts           # Global setup (if needed)
│   └── tests/
│       ├── e2e/
│       │   ├── wizard-flow.spec.ts   # Main user journey tests
│       │   ├── tool-selection.spec.ts
│       │   ├── error-handling.spec.ts
│       │   └── accessibility.spec.ts
│       └── smoke/
│           └── health-check.spec.ts
├── .env.example                       # Environment template
└── .nvmrc                             # Node version
```

---

## Configuration

### playwright.config.ts (Environment Router)

```typescript
// playwright.config.ts
import { config as dotenvConfig } from 'dotenv';
import path from 'path';

// Load .env
dotenvConfig({ path: path.resolve(__dirname, '.env') });

// Environment configuration map
const envConfigMap = {
  local: require('./playwright/config/local.config').default,
  staging: require('./playwright/config/staging.config').default,
};

const environment = process.env.TEST_ENV || 'local';

// Fail fast if environment not supported
if (!Object.keys(envConfigMap).includes(environment)) {
  console.error(`❌ No configuration found for environment: ${environment}`);
  console.error(`   Available environments: ${Object.keys(envConfigMap).join(', ')}`);
  process.exit(1);
}

console.log(`✅ Running tests against: ${environment.toUpperCase()}`);

export default envConfigMap[environment as keyof typeof envConfigMap];
```

### base.config.ts (Shared Settings)

```typescript
// playwright/config/base.config.ts
import { defineConfig, devices } from '@playwright/test';
import path from 'path';

export const baseConfig = defineConfig({
  testDir: path.resolve(__dirname, '../tests'),
  outputDir: path.resolve(__dirname, '../../test-results'),

  // Parallel execution
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,

  // Timeouts (standardized)
  timeout: 60_000,        // Test timeout: 60s
  expect: {
    timeout: 10_000,      // Assertion timeout: 10s
  },

  use: {
    actionTimeout: 15_000,     // Action timeout: 15s
    navigationTimeout: 30_000, // Navigation timeout: 30s

    // Artifact capture
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',

    // Default headers
    extraHTTPHeaders: {
      'Accept': 'application/json',
    },
  },

  // Reporters
  reporter: [
    ['html', { outputFolder: 'playwright-report', open: 'never' }],
    ['junit', { outputFile: 'test-results/results.xml' }],
    ['list'],
  ],

  // Browser projects
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    // Mobile viewport
    {
      name: 'mobile-chrome',
      use: { ...devices['Pixel 5'] },
    },
  ],
});
```

### local.config.ts

```typescript
// playwright/config/local.config.ts
import { defineConfig } from '@playwright/test';
import { baseConfig } from './base.config';

export default defineConfig({
  ...baseConfig,
  use: {
    ...baseConfig.use,
    baseURL: 'http://localhost:5173', // Vite default port
    video: 'off', // No video locally for speed
  },
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
    timeout: 120_000,
  },
});
```

### staging.config.ts

```typescript
// playwright/config/staging.config.ts
import { defineConfig } from '@playwright/test';
import { baseConfig } from './base.config';

export default defineConfig({
  ...baseConfig,
  use: {
    ...baseConfig.use,
    baseURL: process.env.STAGING_URL || 'https://staging.gto-portal.example.com',
    ignoreHTTPSErrors: true,
  },
});
```

---

## Environment Configuration

### .env.example

```bash
# Test Environment
TEST_ENV=local

# Application URLs
APP_URL=http://localhost:5173
API_URL=http://localhost:8000/api

# Staging URLs (for TEST_ENV=staging)
STAGING_URL=https://staging.gto-portal.example.com
STAGING_API_URL=https://staging-api.gto-portal.example.com/api

# Test Data
TEST_SESSION_ID=test-session-123
```

### .nvmrc

```
20.11.0
```

---

## Fixture Architecture

### Merged Fixtures (index.ts)

```typescript
// playwright/support/fixtures/index.ts
import { test as base, mergeTests } from '@playwright/test';
import { test as apiFixture } from './api-fixture';
import { test as sessionFixture } from './session-fixture';
import { test as accessibilityFixture } from './accessibility-fixture';

// Merge all fixtures into single export
export const test = mergeTests(
  base,
  apiFixture,
  sessionFixture,
  accessibilityFixture
);

export { expect } from '@playwright/test';
```

### API Fixture

```typescript
// playwright/support/fixtures/api-fixture.ts
import { test as base, APIRequestContext } from '@playwright/test';
import { makeApiRequest, ApiRequestParams } from '../helpers/api-request';

type ApiFixture = {
  api: {
    request: (params: Omit<ApiRequestParams, 'baseUrl'>) => Promise<unknown>;
    startSession: (tool?: string) => Promise<SessionResponse>;
    sendResponse: (params: SessionRespondParams) => Promise<SessionResponse>;
  };
};

export const test = base.extend<ApiFixture>({
  api: async ({ request }, use) => {
    const baseUrl = process.env.API_URL || 'http://localhost:8000/api';

    const apiHelper = {
      request: (params: Omit<ApiRequestParams, 'baseUrl'>) =>
        makeApiRequest({ baseUrl, ...params }),

      startSession: async (tool?: string) => {
        const response = await request.post(`${baseUrl}/session/start`, {
          data: tool ? { tool } : {},
        });
        return response.json();
      },

      sendResponse: async (params: SessionRespondParams) => {
        const response = await request.post(`${baseUrl}/session/respond`, {
          data: params,
        });
        return response.json();
      },
    };

    await use(apiHelper);
  },
});

// Types
interface SessionResponse {
  sessionId: string;
  message: string;
  input: InputSpec | null;
  progress: ProgressInfo;
  results: ResultItem[];
  complete: boolean;
  ticket: TicketInfo | null;
}

interface SessionRespondParams {
  sessionId: string;
  tool: string;
  answers: Record<string, unknown>;
  latestAnswer: string;
}

interface InputSpec {
  id: string;
  type: 'text' | 'select' | 'multi-select' | 'user-search' | 'radio';
  label: string;
  options?: Array<{ value: string; label: string }>;
  required?: boolean;
}

interface ProgressInfo {
  currentStep: number;
  totalSteps: number;
  stepId: string;
}

interface ResultItem {
  id: string;
  label: string;
  status: 'success' | 'warning' | 'error' | 'pending';
  message?: string;
}

interface TicketInfo {
  ticketId: string;
  url: string;
}
```

### Session Fixture

```typescript
// playwright/support/fixtures/session-fixture.ts
import { test as base, Page } from '@playwright/test';

type SessionFixture = {
  session: {
    /**
     * Start a new session and navigate to the wizard.
     * Returns the session ID.
     */
    start: () => Promise<string>;

    /**
     * Select a tool from the dropdown.
     */
    selectTool: (tool: 'jira' | 'confluence' | 'miro' | 'jira_align') => Promise<void>;

    /**
     * Enter text in the current input field.
     */
    enterText: (text: string) => Promise<void>;

    /**
     * Click the submit/next button.
     */
    submit: () => Promise<void>;

    /**
     * Wait for the next step to load.
     */
    waitForNextStep: () => Promise<void>;

    /**
     * Get the current progress info.
     */
    getProgress: () => Promise<{ current: number; total: number }>;
  };
};

export const test = base.extend<SessionFixture>({
  session: async ({ page }, use) => {
    let sessionId: string | null = null;

    const sessionHelper = {
      start: async () => {
        await page.goto('/');
        // Wait for session initialization
        await page.waitForSelector('[data-testid="wizard-container"]');
        // Extract session ID from page state or response
        sessionId = await page.evaluate(() => {
          return (window as any).__SESSION_ID__ || 'session-from-page';
        });
        return sessionId!;
      },

      selectTool: async (tool: string) => {
        await page.selectOption('[data-testid="tool-select"]', tool);
      },

      enterText: async (text: string) => {
        await page.fill('[data-testid="text-input"]', text);
      },

      submit: async () => {
        await page.click('[data-testid="submit-button"]');
      },

      waitForNextStep: async () => {
        // Wait for loading to complete
        await page.waitForSelector('[data-testid="loading"]', { state: 'hidden' });
        // Wait for next input to appear
        await page.waitForSelector('[data-testid="input-container"]');
      },

      getProgress: async () => {
        const progressText = await page.textContent('[data-testid="progress-indicator"]');
        const match = progressText?.match(/Step (\d+) of (\d+)/);
        if (!match) return { current: 0, total: 0 };
        return {
          current: parseInt(match[1], 10),
          total: parseInt(match[2], 10),
        };
      },
    };

    await use(sessionHelper);
  },
});
```

### Accessibility Fixture

```typescript
// playwright/support/fixtures/accessibility-fixture.ts
import { test as base, Page } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

type AccessibilityFixture = {
  a11y: {
    /**
     * Run accessibility scan on current page.
     * Returns violations array.
     */
    scan: () => Promise<AxeViolation[]>;

    /**
     * Assert no critical accessibility violations.
     */
    assertNoCriticalViolations: () => Promise<void>;
  };
};

interface AxeViolation {
  id: string;
  impact: 'minor' | 'moderate' | 'serious' | 'critical';
  description: string;
  nodes: Array<{ html: string; failureSummary: string }>;
}

export const test = base.extend<AccessibilityFixture>({
  a11y: async ({ page }, use) => {
    const a11yHelper = {
      scan: async () => {
        const results = await new AxeBuilder({ page })
          .withTags(['wcag2a', 'wcag2aa', 'wcag21aa'])
          .analyze();
        return results.violations;
      },

      assertNoCriticalViolations: async () => {
        const violations = await a11yHelper.scan();
        const critical = violations.filter(
          (v) => v.impact === 'critical' || v.impact === 'serious'
        );

        if (critical.length > 0) {
          const summary = critical
            .map((v) => `${v.impact}: ${v.id} - ${v.description}`)
            .join('\n');
          throw new Error(`Accessibility violations found:\n${summary}`);
        }
      },
    };

    await use(a11yHelper);
  },
});
```

---

## Helper Functions (Pure Functions)

### api-request.ts

```typescript
// playwright/support/helpers/api-request.ts
export interface ApiRequestParams {
  baseUrl: string;
  endpoint: string;
  method: 'GET' | 'POST' | 'PUT' | 'DELETE';
  body?: unknown;
  headers?: Record<string, string>;
}

/**
 * Pure HTTP request function (framework-agnostic).
 */
export async function makeApiRequest({
  baseUrl,
  endpoint,
  method,
  body,
  headers = {},
}: ApiRequestParams): Promise<unknown> {
  const url = `${baseUrl}${endpoint}`;

  const response = await fetch(url, {
    method,
    headers: {
      'Content-Type': 'application/json',
      ...headers,
    },
    body: body ? JSON.stringify(body) : undefined,
  });

  if (!response.ok) {
    const errorText = await response.text();
    throw new Error(`API ${method} ${endpoint} failed: ${response.status} - ${errorText}`);
  }

  return response.json();
}
```

### test-data.ts (Factories)

```typescript
// playwright/support/helpers/test-data.ts
import { faker } from '@faker-js/faker';

/**
 * Create a unique session ID.
 */
export function createSessionId(): string {
  return faker.string.uuid();
}

/**
 * Create sample user input text (min 10 chars per FR-07).
 */
export function createUserInput(overrides: Partial<{ tool: string; issue: string }> = {}): string {
  const tool = overrides.tool || 'Jira';
  const issue = overrides.issue || faker.lorem.sentence({ min: 3, max: 6 });
  return `I need help with ${tool}: ${issue}`;
}

/**
 * Create Jira access issue input.
 */
export function createJiraAccessInput(): string {
  return `I cannot access my Jira project ${faker.string.alpha({ length: 4, casing: 'upper' })}. I get a permission denied error when trying to view issues.`;
}

/**
 * Create Confluence space access input.
 */
export function createConfluenceAccessInput(): string {
  return `I need access to the ${faker.company.name()} Confluence space. I can't view or edit any pages in the space.`;
}

/**
 * Create Miro board access input.
 */
export function createMiroAccessInput(): string {
  return `I need to be added to a Miro board for the ${faker.company.buzzPhrase()} project. The board owner said they shared it but I can't see it.`;
}

/**
 * Create mock session response.
 */
export function createSessionResponse(overrides: Partial<SessionResponse> = {}): SessionResponse {
  return {
    sessionId: createSessionId(),
    message: 'Welcome! Which tool do you need help with?',
    input: {
      id: 'tool',
      type: 'select',
      label: 'Select a tool',
      options: [
        { value: 'jira', label: 'Jira Cloud' },
        { value: 'confluence', label: 'Confluence' },
        { value: 'miro', label: 'Miro' },
        { value: 'jira_align', label: 'Jira Align' },
      ],
      required: true,
    },
    progress: {
      currentStep: 1,
      totalSteps: 5,
      stepId: 'tool_selection',
    },
    results: [],
    complete: false,
    ticket: null,
    ...overrides,
  };
}

// Types
interface SessionResponse {
  sessionId: string;
  message: string;
  input: InputSpec | null;
  progress: ProgressInfo;
  results: ResultItem[];
  complete: boolean;
  ticket: TicketInfo | null;
}

interface InputSpec {
  id: string;
  type: string;
  label: string;
  options?: Array<{ value: string; label: string }>;
  required?: boolean;
}

interface ProgressInfo {
  currentStep: number;
  totalSteps: number;
  stepId: string;
}

interface ResultItem {
  id: string;
  label: string;
  status: string;
  message?: string;
}

interface TicketInfo {
  ticketId: string;
  url: string;
}
```

---

## Sample Test Files

### Wizard Flow Tests (E2E)

```typescript
// playwright/tests/e2e/wizard-flow.spec.ts
import { test, expect } from '../../support/fixtures';
import { createJiraAccessInput } from '../../support/helpers/test-data';

test.describe('Help Desk Wizard Flow', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/');
  });

  test('user can start new session and see tool selection', async ({ page }) => {
    // Wizard container should be visible
    await expect(page.getByTestId('wizard-container')).toBeVisible();

    // Tool selection dropdown should be present
    await expect(page.getByTestId('tool-select')).toBeVisible();

    // All tool options should be available
    const options = page.getByTestId('tool-select').locator('option');
    await expect(options).toHaveCount(5); // 4 tools + placeholder
  });

  test('user can complete Jira access flow', async ({ page, session }) => {
    // Step 1: Start session
    await session.start();

    // Step 2: Select Jira
    await session.selectTool('jira');
    await session.submit();
    await session.waitForNextStep();

    // Step 3: Describe issue (min 10 chars - FR-07)
    const userInput = createJiraAccessInput();
    await session.enterText(userInput);
    await session.submit();
    await session.waitForNextStep();

    // Verify progress
    const progress = await session.getProgress();
    expect(progress.current).toBeGreaterThan(1);

    // Should show classification result or next question
    await expect(
      page.getByTestId('message-container').or(page.getByTestId('input-container'))
    ).toBeVisible();
  });

  test('user sees error message when API fails', async ({ page }) => {
    // Intercept API to simulate failure
    await page.route('**/api/session/start', (route) => {
      route.fulfill({
        status: 500,
        body: JSON.stringify({
          error: 'Internal server error',
          code: 'INTERNAL_ERROR',
          ticket: {
            ticketId: 'INC0012345',
            url: 'https://servicenow.example.com/INC0012345',
          },
        }),
      });
    });

    await page.goto('/');

    // Error message should be displayed
    await expect(page.getByTestId('error-message')).toBeVisible();

    // Ticket link should be shown
    await expect(page.getByText('INC0012345')).toBeVisible();
  });

  test('10-char minimum validation works', async ({ page, session }) => {
    await session.start();
    await session.selectTool('jira');
    await session.submit();
    await session.waitForNextStep();

    // Try to submit with less than 10 chars
    await session.enterText('short');
    await session.submit();

    // Validation error should appear
    await expect(page.getByTestId('validation-error')).toBeVisible();
    await expect(page.getByTestId('validation-error')).toContainText('10');
  });
});
```

### Tool Selection Tests

```typescript
// playwright/tests/e2e/tool-selection.spec.ts
import { test, expect } from '../../support/fixtures';

test.describe('Tool Selection', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/');
  });

  test('displays all available tools', async ({ page }) => {
    const toolSelect = page.getByTestId('tool-select');
    await expect(toolSelect).toBeVisible();

    // Verify tool options (FR-05: API-populated dropdowns)
    await expect(toolSelect.locator('option[value="jira"]')).toHaveText('Jira Cloud');
    await expect(toolSelect.locator('option[value="confluence"]')).toHaveText('Confluence');
    await expect(toolSelect.locator('option[value="miro"]')).toHaveText('Miro');
    await expect(toolSelect.locator('option[value="jira_align"]')).toHaveText('Jira Align');
  });

  test('tool selection updates UI', async ({ page }) => {
    await page.selectOption('[data-testid="tool-select"]', 'jira');

    // Selected tool should be reflected
    await expect(page.getByTestId('tool-select')).toHaveValue('jira');

    // Submit button should be enabled
    await expect(page.getByTestId('submit-button')).toBeEnabled();
  });

  test.each([
    { tool: 'jira', expected: 'Jira' },
    { tool: 'confluence', expected: 'Confluence' },
    { tool: 'miro', expected: 'Miro' },
    { tool: 'jira_align', expected: 'Jira Align' },
  ])('selecting $tool shows correct context', async ({ page }, { tool, expected }) => {
    await page.selectOption('[data-testid="tool-select"]', tool);
    await page.click('[data-testid="submit-button"]');

    // Wait for next step
    await page.waitForSelector('[data-testid="loading"]', { state: 'hidden' });

    // Message should mention selected tool
    const message = await page.textContent('[data-testid="message-container"]');
    expect(message?.toLowerCase()).toContain(expected.toLowerCase());
  });
});
```

### Accessibility Tests

```typescript
// playwright/tests/e2e/accessibility.spec.ts
import { test, expect } from '../../support/fixtures';

test.describe('Accessibility', () => {
  test('wizard page has no critical accessibility violations', async ({ page, a11y }) => {
    await page.goto('/');

    // Wait for wizard to load
    await page.waitForSelector('[data-testid="wizard-container"]');

    // Run accessibility scan
    await a11y.assertNoCriticalViolations();
  });

  test('form inputs have proper labels', async ({ page }) => {
    await page.goto('/');

    // Tool select should have label
    const toolSelect = page.getByTestId('tool-select');
    const toolLabel = await toolSelect.getAttribute('aria-label') ||
                      await page.locator(`label[for="${await toolSelect.getAttribute('id')}"]`).textContent();
    expect(toolLabel).toBeTruthy();
  });

  test('error messages are announced to screen readers', async ({ page }) => {
    await page.goto('/');

    // Select tool and try to submit without input
    await page.selectOption('[data-testid="tool-select"]', 'jira');
    await page.click('[data-testid="submit-button"]');

    // Wait for next step
    await page.waitForSelector('[data-testid="loading"]', { state: 'hidden' });

    // Submit empty form to trigger validation
    await page.click('[data-testid="submit-button"]');

    // Error should have proper ARIA role
    const error = page.getByTestId('validation-error');
    if (await error.isVisible()) {
      await expect(error).toHaveAttribute('role', 'alert');
    }
  });

  test('focus management works correctly', async ({ page }) => {
    await page.goto('/');

    // First focusable element should be tool select
    await page.keyboard.press('Tab');
    const focusedElement = await page.evaluate(() => document.activeElement?.getAttribute('data-testid'));
    expect(focusedElement).toBe('tool-select');
  });
});
```

### Smoke Test

```typescript
// playwright/tests/smoke/health-check.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Smoke Tests', () => {
  test('homepage loads', async ({ page }) => {
    const response = await page.goto('/');
    expect(response?.status()).toBe(200);
  });

  test('API health endpoint responds', async ({ request }) => {
    const response = await request.get(`${process.env.API_URL || 'http://localhost:8000/api'}/health`);
    expect(response.status()).toBe(200);

    const data = await response.json();
    expect(data.status).toBe('healthy');
  });

  test('wizard container renders', async ({ page }) => {
    await page.goto('/');
    await expect(page.getByTestId('wizard-container')).toBeVisible({ timeout: 10000 });
  });
});
```

---

## Package.json Scripts

```json
{
  "scripts": {
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:headed": "playwright test --headed",
    "test:e2e:debug": "playwright test --debug",
    "test:e2e:smoke": "playwright test --grep @smoke",
    "test:e2e:chromium": "playwright test --project=chromium",
    "test:e2e:report": "playwright show-report"
  },
  "devDependencies": {
    "@playwright/test": "^1.48.0",
    "@axe-core/playwright": "^4.10.0",
    "@faker-js/faker": "^9.0.0"
  }
}
```

---

## Test Execution Commands

```bash
# Run all tests
npm run test:e2e

# Run with UI mode (interactive)
npm run test:e2e:ui

# Run headed (see browser)
npm run test:e2e:headed

# Run debug mode (step through)
npm run test:e2e:debug

# Run specific project/browser
npm run test:e2e:chromium

# Run smoke tests only
npm run test:e2e:smoke

# Run against staging
TEST_ENV=staging npm run test:e2e

# Run with sharding (CI)
SHARD_INDEX=1 SHARD_TOTAL=4 npm run test:e2e

# View HTML report
npm run test:e2e:report
```

---

## Selector Strategy

**Required**: Use `data-testid` attributes for all interactive elements.

| Component | Selector |
|-----------|----------|
| Wizard Container | `[data-testid="wizard-container"]` |
| Tool Select | `[data-testid="tool-select"]` |
| Text Input | `[data-testid="text-input"]` |
| Submit Button | `[data-testid="submit-button"]` |
| Progress Indicator | `[data-testid="progress-indicator"]` |
| Message Container | `[data-testid="message-container"]` |
| Error Message | `[data-testid="error-message"]` |
| Validation Error | `[data-testid="validation-error"]` |
| Results Container | `[data-testid="results-container"]` |
| Result Item | `[data-testid="result-item"]` |
| Loading Indicator | `[data-testid="loading"]` |
| Ticket Link | `[data-testid="ticket-link"]` |

---

## CI Integration (GitHub Actions)

```yaml
# .github/workflows/e2e.yml
name: E2E Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 30

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version-file: '.nvmrc'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Run E2E tests
        run: npm run test:e2e
        env:
          TEST_ENV: staging
          STAGING_URL: ${{ secrets.STAGING_URL }}
          API_URL: ${{ secrets.STAGING_API_URL }}

      - name: Upload test results
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: test-results/
          retention-days: 30

      - name: Upload Playwright report
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

---

## Best Practices Checklist

- [ ] Use `data-testid` attributes for all interactive elements
- [ ] Use fixtures for shared setup (session, API, a11y)
- [ ] Use factories for unique, parallel-safe test data
- [ ] Use pure functions for reusable logic (api-request, helpers)
- [ ] Network intercept BEFORE navigation (network-first pattern)
- [ ] Artifacts only on failure (screenshots, videos, traces)
- [ ] Run accessibility scans on key pages
- [ ] Follow Given-When-Then structure in tests
- [ ] Maintain >80% coverage of Epic 2b user stories

---

## Implementation Handoff

**For Dev Agent:**

1. Create directory structure as specified
2. Install Playwright: `npm init playwright@latest`
3. Add `@axe-core/playwright` and `@faker-js/faker`
4. Create config files (base, local, staging)
5. Create fixtures and helpers
6. Add `data-testid` attributes to React components
7. Write tests alongside Epic 2b implementation
8. Run tests in CI pipeline

---

_Generated by Murat (TEA) — Test Architect Agent_
_BMAD Test Framework Workflow v1.0_
