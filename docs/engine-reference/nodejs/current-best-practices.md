# Node.js Game Server — Current Best Practices

> Last verified: `[SET on setup]` · Runtime: Node.js 24 LTS · See `VERSION.md`

Practices that matter specifically for an authoritative, latency-sensitive game
server. Cross-reference the chosen library changelogs before relying on any API.

## Event Loop Discipline (non-negotiable)

- Never block the event loop. Offload CPU-bound work (heavy serialization,
  compression, crypto, pathfinding, physics steps) to `worker_threads` or a
  dedicated process. A single blocking call stalls *every* connected player.
- Prefer async I/O; avoid `*Sync` fs/crypto outside startup.
- Cap concurrency on outbound fan-out — unbounded `Promise.all` over DB/HTTP will
  exhaust the connection pool. Use a bounded queue/semaphore.
- Respect backpressure on sockets and streams (`write()` return value + `drain`).

## Scaling Model

- Node is single-threaded per process. Scale horizontally: one process per core
  (`cluster` or container replicas), each process handling a shard of matches.
- Keep processes as stateless as possible; put shared/hot state in Redis so any
  process can serve a reconnecting player.
- Sticky routing for realtime connections (a socket must stay on its process for
  the life of a match) — coordinate with `devops-engineer`.

## Fixed-Timestep Simulation

- Advance the authoritative sim on a fixed accumulator, not wall-clock deltas:
  accumulate elapsed time, run N fixed steps, keep the remainder. This keeps the
  simulation deterministic and prevents tick drift.
- Do zero heavy work inside the tick; enqueue and offload.

## TypeScript Configuration

- `strict: true`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes: true`.
- Model all network messages as discriminated unions; validate at the boundary.
- Branded ID types (`PlayerId`, `MatchId`) to prevent argument mix-ups.

## Reliability

- Graceful shutdown on `SIGTERM`/`SIGINT`: stop accepting new connections, drain
  in-flight work, flush/persist state, then exit.
- Timeouts on every outbound call (DB, HTTP, RPC). No unbounded awaits.
- Idempotent writes for anything that can be retried.
- Structured logging (pino) with rate limiting in hot paths — never `console.log`
  per tick or per message.

## Security Posture (coordinate with security-engineer)

- Server is authoritative for all consequential state. Never trust client input —
  validate shape, range, and authority on every message and request.
- Bound every per-connection buffer/collection (DoS + memory-leak prevention).
- No secrets in code or logs; load from the environment/secret manager.

## Common Mistakes This Server Must Avoid

- Blocking the loop with sync JSON/crypto/compression on large payloads
- Unbounded Maps/Sets keyed by session or connection (leak + DoS)
- Sending full world state to every client every tick (see `modules/realtime.md`)
- Wall-clock tick deltas causing simulation drift
- Read-modify-write on currency without a transaction (see `modules/persistence.md`)
