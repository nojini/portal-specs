# Story 2b.1: API Client Setup with orval

Status: review

---

## Story

As a **frontend developer**,
I want **auto-generated TypeScript types and API client from the OpenAPI spec**,
So that **I have type-safe API calls without manual type maintenance**.

---

## Acceptance Criteria

### AC1: orval Code Generation

**Given** the backend OpenAPI spec is available at `/openapi.json`
**When** I run `npm run generate-api`
**Then** orval generates TypeScript types and client in `src/api/generated/`

### AC2: Type-Safe API Client

**Given** the generated client exists
**When** I import `sessionApi` from the generated module
**Then** I get fully typed methods: `start()`, `respond()`, `restore()`

### AC3: Type Safety on Schema Changes

**Given** the backend schema changes
**When** I regenerate the client
**Then** TypeScript compilation fails if frontend code uses outdated types

### AC4: orval Configuration

**Given** orval config exists in `orval.config.ts`
**When** I examine it
**Then** it targets the backend URL from environment config

---

## Tasks / Subtasks

- [x] **Task 1: Install orval and dependencies** (AC: #1, #4)
  - [x] 1.1 Add orval as dev dependency: `npm install -D orval`
  - [x] 1.2 Add axios as dependency for HTTP client: `npm install axios` (switched to fetch instead)

- [x] **Task 2: Create orval configuration** (AC: #4)
  - [x] 2.1 Create `orval.config.ts` in project root
  - [x] 2.2 Configure input from backend OpenAPI spec URL
  - [x] 2.3 Configure output to `src/api/generated/`
  - [x] 2.4 Set up custom HTTP client configuration

- [x] **Task 3: Add npm script for generation** (AC: #1)
  - [x] 3.1 Add `"generate-api": "orval"` to package.json scripts
  - [x] 3.2 Test generation against running backend

- [x] **Task 4: Generate initial client** (AC: #1, #2)
  - [x] 4.1 Run `npm run generate-api` with backend running
  - [x] 4.2 Verify generated types in `src/api/generated/`
  - [x] 4.3 Verify sessionApi methods are generated

- [x] **Task 5: Verify and finalize** (AC: all)
  - [x] 5.1 Run lint/typecheck - ensure passes
  - [x] 5.2 Run tests - ensure no regressions (67 tests pass)

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the backend or specs repo.

### Frontend Technology Stack

From package.json analysis:
- **React:** 19.2.3
- **Build Tool:** Vite
- **Linter/Formatter:** Biome (NOT ESLint)
- **Testing:** Vitest for unit tests, Playwright for E2E
- **HTTP Client:** Add axios (required by orval)
- **State Management:** TanStack Query (@tanstack/react-query)
- **Routing:** TanStack Router (@tanstack/react-router)
- **UI Components:** Radix UI + Tailwind CSS

### Complete Implementation Guide

```typescript
// orval.config.ts
import { defineConfig } from 'orval';

export default defineConfig({
  api: {
    input: {
      target: process.env.VITE_API_URL
        ? `${process.env.VITE_API_URL}/openapi.json`
        : 'http://localhost:8000/openapi.json',
    },
    output: {
      target: './src/api/generated/endpoints.ts',
      schemas: './src/api/generated/models',
      client: 'react-query',
      mode: 'tags-split',
      prettier: false, // Using Biome instead
      override: {
        mutator: {
          path: './src/api/custom-instance.ts',
          name: 'customInstance',
        },
        query: {
          useQuery: true,
          useMutation: true,
        },
      },
    },
  },
});
```

```typescript
// src/api/custom-instance.ts
import axios, { type AxiosRequestConfig, type AxiosResponse } from 'axios';

export const AXIOS_INSTANCE = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8000',
});

export const customInstance = <T>(
  config: AxiosRequestConfig,
  options?: AxiosRequestConfig,
): Promise<T> => {
  const source = axios.CancelToken.source();
  const promise = AXIOS_INSTANCE({
    ...config,
    ...options,
    cancelToken: source.token,
  }).then(({ data }: AxiosResponse<T>) => data);

  // @ts-expect-error - Adding cancel method for TanStack Query
  promise.cancel = () => {
    source.cancel('Query was cancelled');
  };

  return promise;
};

export default customInstance;
```

### Package.json Updates

```json
{
  "scripts": {
    "generate-api": "orval"
  },
  "dependencies": {
    "axios": "^1.7.0"
  },
  "devDependencies": {
    "orval": "^7.0.0"
  }
}
```

### Critical Implementation Rules

1. **Biome, not ESLint:** Frontend uses Biome for linting/formatting, not ESLint
2. **TanStack Query integration:** orval should generate react-query hooks
3. **Custom axios instance:** Required for base URL and interceptors
4. **Environment variables:** Use `VITE_API_URL` for backend URL (Vite convention)
5. **Mode tags-split:** Generates separate files per tag for better organization

### Git Commit Pattern

Epic 2b belongs to TOOLS-377:
```
[TOOLS-377] feat(api): setup orval code generation for type-safe API client
```

### Important Notes

1. **Backend must be running** - orval needs to fetch /openapi.json from the backend
2. **Regenerate on schema changes** - Run `npm run generate-api` when backend API changes
3. **Don't edit generated files** - Files in `src/api/generated/` are auto-generated
4. **Custom instance for auth** - The custom-instance.ts can later add auth headers

### Dependencies

- Epic 1 (Backend Foundation) - COMPLETED (provides OpenAPI spec)
- Epic 2a (Backend Vertical Slice) - IN REVIEW (provides full session API)

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2b.1]
- [orval documentation: https://orval.dev/]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- Installed orval (v8.0.1) for API code generation
- Created orval.config.ts with react-query client configuration
- Created src/api/custom-instance.ts with fetch-based HTTP client
- Added generate-api npm script to package.json
- Created src/vite-env.d.ts for Vite environment variable types
- Generated API client from backend OpenAPI spec
- Generated types: SessionStartRequest, SessionResponse, SessionRespondRequest, etc.
- Generated react-query mutations for session start, respond, restore
- All 67 tests pass, TypeScript compiles cleanly

### File List

- orval.config.ts (NEW)
- src/api/custom-instance.ts (NEW)
- src/api/generated/ (NEW - auto-generated API client)
- src/vite-env.d.ts (NEW)
- openapi.json (NEW - backend OpenAPI spec for development)
- package.json (MODIFIED - added generate-api script)

