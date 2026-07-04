# API & Services — Reference

> Last verified: `[SET on setup]` · Owner agent: `api-specialist`

## Surface

- **REST/HTTP** (Fastify recommended for throughput; Express/Hono acceptable) for
  client-facing account/matchmaking/inventory/leaderboard/admin endpoints.
- **gRPC** for internal service-to-service contracts (typed, fast, streaming).
- Confirm framework + version in `../VERSION.md`.

## Authentication & Sessions

- Issue session tokens on login; validate/refresh/revoke them. Hand the
  authenticated session off to the realtime layer (see `realtime.md`).
- Never roll custom crypto. Use vetted libraries; coordinate with `security-engineer`.
- Derive identity/authority from the token — never from a client-supplied field.

## Request Rules

- Validate every request at the boundary (zod/valibot): shape, types, ranges.
  Reject oversized payloads.
- Idempotency keys on mutating endpoints (safe client retries).
- Rate-limit per user and per IP; stricter on auth and expensive endpoints.
- Explicit error contract; never leak stack traces / internal detail.

## Versioning

- Version the API (path or header). Backward-compatible changes only, or bump the
  version. Publish the contract (OpenAPI / proto) and keep it in sync.

## Pitfalls

- Trusting client identity instead of the session token
- Non-idempotent mutations that double-apply on retry
- Missing timeouts on downstream calls (cascading failure)
- No rate limit on auth (brute force / credential stuffing)
