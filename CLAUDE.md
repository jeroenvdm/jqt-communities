# JQT Communities — Project Configuration

## Technology Stack

### Frontend
- **Framework**: Svelte 5 with TypeScript
- Frontend is the **only** layer using Svelte/TypeScript
- Use Svelte 5 runes (`$state`, `$derived`, `$effect`, etc.) — no legacy Svelte 4 patterns
- **Component library**: [shadcn-svelte](https://www.shadcn-svelte.com/) — use it as the default source for UI primitives (buttons, dialogs, forms, tables, etc.)
- Use the `svelte-code-writer` skill for Svelte documentation lookup and code validation
- Use the `svelte-core-bestpractices` skill for reactivity patterns, event handling, and component structure
- Use the `frontend-design:frontend-design` skill for design decisions, layout, and visual hierarchy
- Use `--c7` / Context7 MCP when looking up shadcn-svelte or other library docs to get current, version-accurate API usage

### Messaging Layer
- **NATS.io** for all inter-service communication
- Use JetStream for persistent messaging where durability is required
- Use the `nats` skill for NATS server setup, JetStream streams/consumers/KV/object-store, security, clustering, and microservice patterns
- Use the `jqtlogs` skill when reading or tailing service logs via NATS

### Microservices
- **Go (Golang)** is the preferred language for all backend microservices
- Follow idiomatic Go conventions: small interfaces, explicit error handling, no ORM magic

### Database
- **SurrealDB 3+** as the primary database
- Use the `24601-surreal-skills-surrealdb` skill for schema design, SurrealQL queries, and SDK integration
- Leverage SurrealDB's multi-model capabilities (document, graph, vector) where appropriate

### Deployment
- **Railway** — Amsterdam region
- Use the `use-railway` skill for all infrastructure operations, deployments, and environment management
- Target region: `europe-west4` (Amsterdam)
