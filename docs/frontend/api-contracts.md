# API Contracts

> Generated: 2026-01-15 | Project: GTO Agile Tooling Portal Frontend

## Overview

The frontend expects a REST API backend (FastAPI/Python planned). Currently, all API calls are mocked in `src/lib/api/functions.ts`. This document defines the expected contracts for backend implementation.

---

## Base Configuration

```typescript
// Environment Variables
VITE_SERVICENOW_URL=https://powerfulfinancial.service-now.com
VITE_HELPDESK_EXT=x1234

// API Base Path (expected)
/tooling/api/v1/
```

---

## Query Endpoints

### User Search

```
GET /api/users/search?q={query}
```

**Request:**
| Param | Type | Required | Description |
|-------|------|----------|-------------|
| q | string | Yes | Search query (min 2 chars) |

**Response:** `ApiUser[]`

```typescript
interface ApiUser {
  id: string;
  email: string;
  displayName: string;
  department: string;
}
```

**Example Response:**
```json
[
  {
    "id": "user-001",
    "email": "john.smith@powerfulfinancial.com",
    "displayName": "John Smith",
    "department": "Engineering"
  }
]
```

**Cache:** 30 seconds stale time

---

### Jira Projects

```
GET /api/jira/projects
```

**Response:** `ApiProject[]`

```typescript
interface ApiProject {
  id: string;
  key: string;
  name: string;
}
```

**Example Response:**
```json
[
  { "id": "proj-001", "key": "PLAT", "name": "Platform Services" },
  { "id": "proj-002", "key": "MOB", "name": "Mobile Applications" },
  { "id": "proj-003", "key": "WEB", "name": "Web Development" }
]
```

**Cache:** 5 minutes stale time

---

### Jira Teams

```
GET /api/jira/teams
```

**Response:** `ApiTeam[]`

```typescript
interface ApiTeam {
  id: string;
  name: string;
}
```

**Example Response:**
```json
[
  { "id": "team-001", "name": "Platform Team" },
  { "id": "team-002", "name": "Mobile Squad" },
  { "id": "team-003", "name": "Web Excellence" }
]
```

**Cache:** 5 minutes stale time

---

### Confluence Spaces

```
GET /api/confluence/spaces
```

**Response:** `ApiSpace[]`

```typescript
interface ApiSpace {
  id: string;
  key: string;
  name: string;
}
```

**Example Response:**
```json
[
  { "id": "space-001", "key": "ENG", "name": "Engineering" },
  { "id": "space-002", "key": "PROD", "name": "Product" },
  { "id": "space-003", "key": "HR", "name": "Human Resources" }
]
```

**Cache:** 5 minutes stale time

---

### Miro Teams

```
GET /api/miro/teams
```

**Response:** `ApiTeam[]`

```typescript
interface ApiTeam {
  id: string;
  name: string;
}
```

**Example Response:**
```json
[
  { "id": "miro-001", "name": "Design Team" },
  { "id": "miro-002", "name": "Product Team" },
  { "id": "miro-003", "name": "Engineering Team" }
]
```

**Cache:** 5 minutes stale time

---

## Mutation Endpoints

### Troubleshoot

```
POST /api/troubleshoot/{tool}/{issueType}
```

**Path Parameters:**
| Param | Type | Values |
|-------|------|--------|
| tool | string | jira, align, confluence, miro |
| issueType | string | access, permissions, new-project, etc. |

**Request Body:**
```typescript
Record<string, string>
// Dynamic key-value pairs from flow inputs
```

**Example Request:**
```json
{
  "userEmail": "john.smith@powerfulfinancial.com",
  "errorType": "403",
  "projectKey": "PLAT"
}
```

**Response:** `TroubleshootResult`

```typescript
interface TroubleshootResult {
  success: boolean;
  actions: TroubleshootAction[];
  nextSteps: string[];
  ticketCreated: boolean;
  ticket?: ServiceNowTicket;
  error?: string;
}

interface TroubleshootAction {
  id: string;
  description: string;
  status: "pending" | "in-progress" | "completed" | "failed";
  details?: string;
}
```

**Example Response:**
```json
{
  "success": true,
  "actions": [
    {
      "id": "action-001",
      "description": "Checking user account status",
      "status": "completed",
      "details": "Account active in Azure AD"
    },
    {
      "id": "action-002",
      "description": "Verifying Jira license",
      "status": "completed",
      "details": "Valid license assigned"
    },
    {
      "id": "action-003",
      "description": "Checking project permissions",
      "status": "failed",
      "details": "User missing 'Browse Projects' permission"
    }
  ],
  "nextSteps": [
    "Contact your project administrator to request access",
    "Reference ticket INC12345 when following up"
  ],
  "ticketCreated": true,
  "ticket": {
    "id": "ticket-001",
    "number": "INC12345",
    "url": "https://powerfulfinancial.service-now.com/nav_to.do?uri=incident.do?sys_id=ticket-001",
    "summary": "Jira Access Issue - john.smith@powerfulfinancial.com",
    "description": "User experiencing 403 error when accessing PLAT project",
    "state": "New",
    "priority": "3"
  }
}
```

**Retry:** 2 attempts with exponential backoff

---

### Knowledge Search

```
POST /api/knowledge/search
```

**Request Body:**
```typescript
{
  tool: Tool;
  query: string;
}
```

**Example Request:**
```json
{
  "tool": "jira",
  "query": "how to request project access"
}
```

**Response:** `KnowledgeSearchResult`

```typescript
interface KnowledgeSearchResult {
  articles: KnowledgeArticle[];
  aiSummary?: string;
}

interface KnowledgeArticle {
  id: string;
  title: string;
  excerpt: string;
  url: string;
  relevanceScore: number;
}
```

**Example Response:**
```json
{
  "articles": [
    {
      "id": "kb-001",
      "title": "Requesting Jira Project Access",
      "excerpt": "To request access to a Jira project, navigate to...",
      "url": "https://confluence.powerfulfinancial.com/display/HELP/jira-access",
      "relevanceScore": 0.95
    },
    {
      "id": "kb-002",
      "title": "Jira Permission Levels Explained",
      "excerpt": "Jira uses a hierarchical permission system...",
      "url": "https://confluence.powerfulfinancial.com/display/HELP/jira-permissions",
      "relevanceScore": 0.78
    }
  ],
  "aiSummary": "To request Jira project access, you need to contact your project administrator or submit a request through the IT Service Portal. Make sure you have a valid Jira license first."
}
```

**Retry:** 2 attempts

---

### Create Ticket

```
POST /api/tickets/create
```

**Request Body:**
```typescript
{
  template: TicketTemplate;
  data: Record<string, string>;
}

interface TicketTemplate {
  summary: string;       // Template with {variables}
  description: string;   // Template with {variables}
  configurationItem: string;
  assignmentGroup: string;
  priority: "1" | "2" | "3" | "4";
}
```

**Example Request:**
```json
{
  "template": {
    "summary": "Jira Access Issue - {userEmail}",
    "description": "User is experiencing {errorType} error when accessing {projectKey} project.\n\nReported via Agile Tooling Console.",
    "configurationItem": "Jira Cloud",
    "assignmentGroup": "Agile Tooling Support",
    "priority": "3"
  },
  "data": {
    "userEmail": "john.smith@powerfulfinancial.com",
    "errorType": "403",
    "projectKey": "PLAT"
  }
}
```

**Response:** `ServiceNowTicket`

```typescript
interface ServiceNowTicket {
  id: string;
  number: string;        // INC12345
  url: string;           // ServiceNow URL
  summary: string;
  description: string;
  configurationItem: string;
  assignmentGroup: string;
  requestedFor: string;
  state: string;
  priority: string;
  createdAt: string;
}
```

**Example Response:**
```json
{
  "id": "sys-id-12345",
  "number": "INC12345",
  "url": "https://powerfulfinancial.service-now.com/nav_to.do?uri=incident.do?sys_id=sys-id-12345",
  "summary": "Jira Access Issue - john.smith@powerfulfinancial.com",
  "description": "User is experiencing 403 error when accessing PLAT project.\n\nReported via Agile Tooling Console.",
  "configurationItem": "Jira Cloud",
  "assignmentGroup": "Agile Tooling Support",
  "requestedFor": "john.smith@powerfulfinancial.com",
  "state": "New",
  "priority": "3",
  "createdAt": "2026-01-15T10:30:00Z"
}
```

**Retry:** 2 attempts

---

## Planned: AI Intent Classification

> **Status:** Planned for Phase 3 | **Provider:** OpenAI or Amazon Bedrock (configurable)

This endpoint enables the simplified UX where users select "Not sure" / "Other" and describe their need in natural language. The AI classifies the intent and routes to the appropriate deterministic flow.

### Classify Intent

```
POST /api/ai/classify-intent
```

**Request Body:**
```typescript
{
  tool: Tool;
  userInput: string;          // Natural language description
  conversationContext?: {     // Optional: prior conversation context
    messages: string[];
    collectedData: Record<string, string>;
  };
}
```

**Example Request:**
```json
{
  "tool": "align",
  "userInput": "I need to add a new user to our Jira Align instance"
}
```

**Response:** `IntentClassificationResult`

```typescript
interface IntentClassificationResult {
  success: boolean;
  classifiedIssueType: IssueType;
  confidence: number;           // 0.0 - 1.0
  flowId: string;               // Maps to existing FlowDefinition.id
  followUpQuestions?: string[]; // Input IDs needed from the flow
  clarificationNeeded?: boolean;
  clarificationPrompt?: string; // If confidence is low
  reasoning?: string;           // AI's explanation (for debugging)
}
```

**Example Response (High Confidence):**
```json
{
  "success": true,
  "classifiedIssueType": "add-update-user",
  "confidence": 0.95,
  "flowId": "align-add-update-user",
  "followUpQuestions": ["user_email", "user_role", "program_assignment"],
  "clarificationNeeded": false,
  "reasoning": "User explicitly mentioned 'add a new user' for Jira Align"
}
```

**Example Response (Low Confidence - Needs Clarification):**
```json
{
  "success": true,
  "classifiedIssueType": null,
  "confidence": 0.45,
  "flowId": null,
  "clarificationNeeded": true,
  "clarificationPrompt": "I'm not sure I understand. Are you trying to: (1) Add a new user, (2) Update an existing user's role, or (3) Remove a user from the system?",
  "reasoning": "User input 'help with users' is ambiguous - could be add, update, or remove"
}
```

**Confidence Thresholds:**
| Confidence | Behavior |
|------------|----------|
| >= 0.80 | Route directly to classified flow |
| 0.50 - 0.79 | Route with confirmation: "It sounds like you need X. Is that right?" |
| < 0.50 | Request clarification before routing |

**Provider Configuration:**
```typescript
// Environment variable
VITE_AI_PROVIDER=openai | bedrock

// Backend handles provider selection transparently
```

**Error Cases:**
| Code | Meaning |
|------|---------|
| AI_PROVIDER_UNAVAILABLE | AI service temporarily unavailable |
| INVALID_TOOL | Tool not supported for AI classification |
| RATE_LIMITED | Too many requests to AI provider |

**Retry:** 1 attempt (AI calls are expensive)

---

## Error Responses

All endpoints should return errors in this format:

```typescript
interface ApiError {
  error: string;
  code: string;
  details?: Record<string, unknown>;
}
```

**HTTP Status Codes:**
| Code | Meaning |
|------|---------|
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Missing/invalid auth |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 500 | Internal Server Error |
| 503 | Service Unavailable - Downstream system down |

**Example Error:**
```json
{
  "error": "User not found in Azure AD",
  "code": "USER_NOT_FOUND",
  "details": {
    "email": "unknown@example.com"
  }
}
```

---

## TanStack Query Configuration

### Query Keys

```typescript
const queryKeys = {
  users: ["users"],
  userSearch: (query: string) => ["users", "search", query],
  flows: ["flows"],
  jira: {
    all: ["jira"],
    projects: ["jira", "projects"],
    teams: ["jira", "teams"],
  },
  confluence: {
    all: ["confluence"],
    spaces: ["confluence", "spaces"],
  },
  miro: {
    all: ["miro"],
    teams: ["miro", "teams"],
  },
  knowledge: {
    all: ["knowledge"],
    search: (tool: string, query: string) => ["knowledge", tool, query],
  },
  apiOptions: (endpoint: string) => ["apiOptions", endpoint],
};
```

### Stale Time Configuration

```typescript
const STALE_TIMES = {
  INFINITE: Infinity,     // Static config (flows, tool options)
  LONG: 10 * 60 * 1000,   // 10min - Teams, org structures
  MEDIUM: 5 * 60 * 1000,  // 5min - Projects, spaces
  SHORT: 2 * 60 * 1000,   // 2min - Search results
  FAST: 30 * 1000,        // 30sec - User search
  REALTIME: 10 * 1000,    // 10sec - Real-time data
};
```

### Garbage Collection Times

```typescript
const GC_TIMES = {
  STANDARD: 5 * 60 * 1000,    // 5min
  EXTENDED: 10 * 60 * 1000,   // 10min - Keep data during operations
  SEARCH: 60 * 1000,          // 1min - User search
};
```

---

## Authentication (Planned)

The backend should expect authentication headers:

```
Authorization: Bearer {jwt_token}
```

**Token Payload (expected):**
```typescript
interface JwtPayload {
  sub: string;           // User ID
  email: string;
  displayName: string;
  department: string;
  exp: number;           // Expiration timestamp
}
```

**Current State:** Authentication is hard-coded in MVP. User data comes from `userStore`.

---

## ServiceNow Integration

### URL Pattern

```typescript
const SERVICENOW_INCIDENT_URL = `${VITE_SERVICENOW_URL}/nav_to.do?uri=incident.do?sys_id={ticketId}`;
```

### Ticket Creation Fields

| Field | Source | Description |
|-------|--------|-------------|
| summary | Template | Templated from flow definition |
| description | Template | Templated from flow definition |
| configurationItem | Flow | Tool name (Jira Cloud, Confluence, etc.) |
| assignmentGroup | Flow | Support team name |
| priority | Flow | 1-4 (1 = Critical, 4 = Low) |
| requestedFor | Form | User email from form input |
| category | Static | "Software" |
| subcategory | Static | "Agile Tools" |

---

## Mock Data Reference

For backend implementation, refer to mock data in `src/data/mock/`:

| File | Contains |
|------|----------|
| `jira.ts` | Projects (10), Teams (8) |
| `confluence.ts` | Spaces |
| `miro.ts` | Teams |
| `users.ts` | User directory |
| `knowledge.ts` | KB articles |
| `helpers.ts` | Result generation logic |
| `errorSimulation.ts` | Error scenarios |
