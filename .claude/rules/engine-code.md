---
paths:
  - "src/core/**"
---

# Core Runtime Services Rules

Core runtime services (`src/core/**`) are the authoritative server framework:
the simulation tick loop, session/connection lifecycle, resource management, and
shared infrastructure everything else builds on.

- ZERO allocations in hot paths (per-tick simulation loops, per-request handlers) — pre-allocate, pool, reuse
- All shared services must be concurrency-safe OR explicitly documented as single-context-only; never block the event loop
- Profile before AND after every optimization — document the measured numbers
- Core code must NEVER depend on gameplay code (strict dependency direction: core <- gameplay)
- Every public API must have usage examples in its doc comment
- Changes to public interfaces require a deprecation period and migration guide
- Use deterministic cleanup (explicit dispose / `using` / `finally`) for all resources — no leaked handles, timers, or sockets
- All core services must support graceful degradation
- Before writing runtime API code, consult `docs/engine-reference/nodejs/VERSION.md` for the pinned Node.js/TypeScript version and verify APIs against the reference docs

## Examples

**Correct** (zero-alloc hot path):

```typescript
// Pre-allocated buffer reused each tick
private readonly nearbyCache: Entity[] = [];

tick(deltaMs: number): void {
  this.nearbyCache.length = 0;            // Reuse, don't reallocate
  this.spatialGrid.queryRadius(this.position, this.radius, this.nearbyCache);
}
```

**Incorrect** (allocating in hot path):

```typescript
tick(deltaMs: number): void {
  const nearby: Entity[] = [];            // VIOLATION: allocates every tick
  const all = this.world.getAll().filter(e => e.group === "enemies"); // VIOLATION: full scan every tick
}
```
