# Node.js Runtime — Version Reference

| Field | Value |
|-------|-------|
| **Runtime** | Node.js 24 LTS (`[CONFIRM — run /setup-engine]`) |
| **Language** | TypeScript 5.7+ |
| **Package Manager** | `[CHOOSE: pnpm / npm / yarn]` |
| **Project Pinned** | `[SET on setup]` |
| **Last Docs Verified** | `[SET on setup]` |
| **LLM Knowledge Cutoff** | January 2026 |

## Knowledge Gap Warning

The LLM's training data covers Node.js and the npm ecosystem well through its
cutoff, but **library APIs move fast** — realtime frameworks (Colyseus, socket.io,
ws, uWebSockets.js), ORMs/query builders (Prisma, Drizzle, Kysely), and validation
libraries (zod, valibot) ship breaking changes frequently. Always cross-reference
the pinned versions in this directory and the library's own changelog before
suggesting API calls.

## Stack Selection (fill in via /setup-engine)

| Layer | Choice | Notes |
|-------|--------|-------|
| **Runtime** | Node.js 24 LTS | Consider Bun/Deno only with technical-director sign-off |
| **Transport (realtime)** | `[ws / uWebSockets.js / socket.io / Colyseus]` | TCP WebSocket by default; UDP via separate layer if needed |
| **HTTP/API framework** | `[Fastify / Express / Hono / gRPC]` | Fastify recommended for throughput |
| **Datastore (durable)** | `[Postgres / MySQL]` | Accounts, progression, economy ledger, match history |
| **Datastore (hot)** | `[Redis / KeyDB]` | Sessions, matchmaking queues, per-tick/ephemeral state |
| **DB access** | `[Prisma / Drizzle / Kysely]` | Type-safe queries + migrations |
| **Validation** | `[zod / valibot]` | Validate every external boundary |
| **Process manager** | `[PM2 / systemd / container orchestrator]` | Graceful restarts, clustering |

## Verified Sources

- Node.js docs: https://nodejs.org/docs/latest-v24.x/api/
- Node.js release schedule: https://github.com/nodejs/release#release-schedule
- TypeScript releases: https://devblogs.microsoft.com/typescript/
- Pin the changelog URL for each chosen library here on setup.

## Maintenance

Run `/setup-engine` to confirm the runtime and populate this file. Re-verify when
upgrading Node's major version, changing a core library, or when the LLM model's
knowledge cutoff advances.
