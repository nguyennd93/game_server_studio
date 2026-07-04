# Breaking Changes — Node.js & Stack

> Last verified: `[SET on setup]`

Track breaking changes across Node.js majors and the key libraries this server
depends on. Populate on `/setup-engine` and whenever you upgrade a dependency.

## Node.js

| Transition | Risk | Notes |
|-----------|------|-------|
| Node 22 → 24 (LTS) | LOW–MEDIUM | Confirm native addon / worker_threads compatibility; check any C++ deps |
| Future majors | — | Add entries on upgrade; re-verify `worker_threads`, `cluster`, crypto |

## Realtime library (`[ws / uWebSockets.js / socket.io / Colyseus]`)

| Version | Risk | Notes |
|---------|------|-------|
| `[pin]` | — | Record schema/room API changes here |

## DB access (`[Prisma / Drizzle / Kysely]`)

| Version | Risk | Notes |
|---------|------|-------|
| `[pin]` | — | Migration format and client API changes go here |

> When the LLM knowledge cutoff advances, re-verify each pinned library against its
> changelog and update this table.
