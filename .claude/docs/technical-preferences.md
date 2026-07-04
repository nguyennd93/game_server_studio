# Technical Preferences

<!-- Populated by /setup-engine. Updated as the user makes decisions throughout development. -->
<!-- All agents reference this file for project-specific standards and conventions. -->

## Runtime & Language

- **Runtime**: Node.js 24 LTS (confirm via `/setup-engine`)
- **Language**: TypeScript 5.7+ — `strict: true`, `noUncheckedIndexedAccess`
- **Transport**: [TO BE CONFIGURED — ws / uWebSockets.js / socket.io / Colyseus]
- **API framework**: [TO BE CONFIGURED — Fastify / Express / Hono / gRPC]
- **Durable datastore**: [TO BE CONFIGURED — Postgres / MySQL]
- **Hot datastore**: [TO BE CONFIGURED — Redis / KeyDB]
- **DB access**: [TO BE CONFIGURED — Prisma / Drizzle / Kysely]
- **Validation**: [TO BE CONFIGURED — zod / valibot]

## Deployment & Platform

- **Target**: [TO BE CONFIGURED — e.g., Linux containers, Kubernetes, bare VMs]
- **Process model**: [TO BE CONFIGURED — cluster / one process per core / replicas]
- **Realtime routing**: [TO BE CONFIGURED — sticky sessions per match process]
- **Regions**: [TO BE CONFIGURED — single-region / multi-region]
- **Scaling notes**: [TO BE CONFIGURED — horizontal shard-per-match, autoscaling]

## Naming Conventions

- **Classes / Types**: PascalCase (`MatchSession`, `PlayerId`)
- **Variables / functions**: camelCase
- **Files**: kebab-case (`match-session.ts`, `matchmaking-queue.ts`)
- **Constants**: UPPER_SNAKE_CASE
- **Message/event types**: namespaced string literals in a discriminated union
- **Branded IDs**: `PlayerId`, `MatchId`, `SessionId` (never bare `string`)

## Performance Budgets

- **Tick rate**: [TO BE CONFIGURED — e.g., 20/30/60 Hz]
- **Tick budget**: [TO BE CONFIGURED — ms of CPU per tick]
- **Per-player bandwidth**: [TO BE CONFIGURED — KB/s ceiling]
- **API p99 latency**: [TO BE CONFIGURED]
- **Concurrent connections / process**: [TO BE CONFIGURED]
- **Memory ceiling / process**: [TO BE CONFIGURED]

## Testing

- **Framework**: [TO BE CONFIGURED — Vitest / Jest / node:test]
- **Load/soak**: [TO BE CONFIGURED — k6 / artillery / custom bot swarm]
- **Minimum Coverage**: [TO BE CONFIGURED]
- **Required Tests**: game-logic formulas, netcode message handling, economy
  transactions, matchmaking, auth/session flows

## Forbidden Patterns

- Blocking the event loop in request/tick paths (sync crypto/compression/JSON on
  large payloads) — offload to worker_threads
- Unbounded in-memory collections keyed by session/connection
- Trusting client input for consequential state (server is authoritative)
- Read-modify-write on currency/inventory without a transaction
- [Add more as architectural decisions are made]

## Allowed Libraries / Addons

- [None locked yet — pin the stack via /setup-engine, add approved deps here]

## Architecture Decisions Log

- [No ADRs yet — use /architecture-decision to create one]

## Backend Specialists

- **Runtime authority**: `nodejs-specialist` (Node/TypeScript, event loop, concurrency)
- **Realtime/netcode**: `api-specialist` (WebSocket/UDP, tick loop, replication)
- **Persistence**: `database-specialist` (Postgres/Redis, caching, migrations)
- **API surface**: `api-specialist` (REST/gRPC, auth, sessions, rate limiting)
- **Server-authoritative architecture**: `api-specialist` (matchmaking, session lifecycle)
- **Routing Notes**: transport/tick work → `api-specialist`; schema/query →
  `database-specialist`; endpoints/auth → `api-specialist`; runtime/perf/concurrency
  → `nodejs-specialist`; cross-cutting authority/architecture → `api-specialist`
  then `technical-director`.

### File / Concern Routing

| Concern | Specialist to Spawn |
|---------|---------------------|
| Node/TS runtime, async, concurrency, perf | `nodejs-specialist` |
| WebSocket/UDP transport, tick loop, state sync | `api-specialist` |
| Schema, queries, caching, migrations | `database-specialist` |
| REST/gRPC endpoints, auth, sessions, rate limiting | `api-specialist` |
| Matchmaking, session lifecycle, server-authoritative architecture | `api-specialist` |
| Server-side game logic (rules, combat resolution) | `gameplay-programmer` |
| Server AI (bots, matchmaking heuristics, NPC logic) | `gameplay-programmer` |
| Core runtime services (scheduling, resource loading, framework) | `nodejs-specialist` |
| General architecture review | `technical-director` / `lead-programmer` |
