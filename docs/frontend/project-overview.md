# GTO Agile Tooling Portal Frontend - Project Overview

> Generated: 2026-01-15 | Scan Level: Exhaustive | Source: Specs Repo Orchestrator

## Executive Summary

The **Agile Tooling Console** is an internal support tool for Powerful Financial's Agile Tooling team. It features a homepage and an AI-powered Assistant chat interface that helps users troubleshoot issues with Jira Cloud, Jira Align, Confluence, and Miro.

### Key Capabilities

- **Conversational Troubleshooting**: Flow-based chat interface guides users through issue diagnosis
- **Multi-Tool Support**: 4 integrated enterprise tools with 30+ issue types
- **ServiceNow Integration**: Automatic ticket creation with templated content
- **Knowledge Base Search**: AI-powered search across tool documentation

## Project Classification

| Property | Value |
|----------|-------|
| Repository Type | Monolith |
| Project Type | Web (SPA) |
| Primary Language | TypeScript |
| Framework | React 19 |
| Build Tool | Vite 7 |
| Current State | Early Development (MVP with mock data) |

## Tech Stack Summary

### Core Framework
- **React 19** with React Compiler (babel-plugin-react-compiler)
- **TypeScript** in strict mode
- **Vite 7** with HMR and code splitting

### State Management
- **TanStack Query v5** - Server state with SWR patterns
- **Zustand v5** - Client state with persistence
- **React Context** - Theme and conversation contexts

### Routing
- **TanStack Router** - File-based routing with type safety
- Auto code splitting
- View Transitions API support
- Route masking for clean URLs

### UI & Styling
- **Tailwind CSS 4** - Utility-first styling
- **Radix UI** - Headless accessible components
- **Framer Motion** - Animations
- **Lucide React** - Icons

### Validation
- **Zod** - Runtime validation and type inference

## Architecture Pattern

**Component-Based SPA with Flow State Machine**

The application follows a declarative flow-based architecture where:
1. Conversations are defined as typed flow definitions
2. Each flow contains steps with inputs, conditions, and actions
3. State is managed through Zustand stores with granular selectors
4. API interactions use TanStack Query with SWR caching

## Business Domain

| Entity | Description |
|--------|-------------|
| Tool | Enterprise software (Jira, Align, Confluence, Miro) |
| IssueType | Problem category within a tool (30+ types) |
| Flow | Conversational script for diagnosing issues |
| FlowStep | Individual step in a flow with message/input |
| TroubleshootResult | Outcome of diagnostic process |
| ServiceNowTicket | Generated support ticket |

## Integration Points

| System | Integration Type | Status |
|--------|------------------|--------|
| Backend API (FastAPI) | REST | Mock (planned) |
| ServiceNow | Ticket creation | Mock (URL pattern ready) |
| Azure OpenAI | AI responses | Mock (planned) |
| Knowledge Base | Search | Mock |

## Development Status

- **MVP Complete**: Chat interface functional with mock data
- **No Backend**: All API calls return mock responses
- **Limited Testing**: Store tests exist, component tests minimal
- **Authentication**: Hard-coded for MVP

## Links

- [Architecture Documentation](./architecture.md)
- [Source Tree Analysis](./source-tree-analysis.md)
- [Component Inventory](./component-inventory.md)
- [Development Guide](./development-guide.md)
- [API Contracts](./api-contracts.md)
- [State Management](./state-management.md)
