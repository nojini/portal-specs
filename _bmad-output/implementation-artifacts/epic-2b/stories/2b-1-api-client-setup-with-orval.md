# Story 2b.1: API Client Setup with orval

Status: ready-for-dev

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

- [ ] **Task 1: Install orval and dependencies** (AC: #1, #4)
  - [ ] 1.1 Add orval as dev dependency: `npm install -D orval`
  - [ ] 1.2 Add axios as dependency for HTTP client: `npm install axios`

- [ ] **Task 2: Create orval configuration** (AC: #4)
  - [ ] 2.1 Create `orval.config.ts` in project root
  - [ ] 2.2 Configure input from backend OpenAPI spec URL
  - [ ] 2.3 Configure output to `src/api/generated/`
  - [ ] 2.4 Set up custom HTTP client configuration

- [ ] **Task 3: Add npm script for generation** (AC: #1)
  - [ ] 3.1 Add `"generate-api": "orval"` to package.json scripts
  - [ ] 3.2 Test generation against running backend

- [ ] **Task 4: Generate initial client** (AC: #1, #2)
  - [ ] 4.1 Run `npm run generate-api` with backend running
  - [ ] 4.2 Verify generated types in `src/api/generated/`
  - [ ] 4.3 Verify sessionApi methods are generated

- [ ] **Task 5: Verify and finalize** (AC: all)
  - [ ] 5.1 Run lint/typecheck - ensure passes
  - [ ] 5.2 Run tests - ensure no regressions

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

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List

