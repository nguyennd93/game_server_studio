# Persistence & Data — Reference

> Last verified: `[SET on setup]` · Owner agent: `database-specialist`

## Hot vs Cold State

| State | Store | Examples |
|-------|-------|----------|
| **Hot** (per-tick, ephemeral, low-latency) | Redis / in-memory | Sessions, matchmaking queues, live match state, rate-limit counters |
| **Cold** (durable, transactional) | Postgres | Accounts, progression, inventory, economy ledger, match history, audit logs |

Never put per-tick state in Postgres (latency); never keep the only copy of
durable state in Redis (data loss on restart).

## Access & Consistency

- Use a type-safe layer (Prisma / Drizzle / Kysely) — confirm version in `../VERSION.md`.
- Bounded cost on every hot-path query: indexes for all lookups, no `SELECT *` in
  loops, no N+1 in request/tick handlers.
- **Currency/inventory** mutations are transactional and auditable — use an
  append-only ledger or atomic Redis ops, never a naive read-modify-write
  (double-spend risk). Coordinate with `game-designer`.
- Idempotent writes for anything retryable (network retries will happen).

## Caching

- Explicit TTLs and invalidation. Guard against cache stampedes (locking / jittered
  expiry). Never serve stale player state where correctness matters.

## Migrations

- Forward + rollback migrations, authored as files (never manual prod edits).
- Expand/contract pattern for zero-downtime: additive change → deploy code →
  backfill → remove old column in a later migration. Migrations must be compatible
  with the currently-running server version.

## Privacy

- Encrypt PII at rest; support export/deletion. No secrets/tokens in plaintext.
  Coordinate with `security-engineer`.
