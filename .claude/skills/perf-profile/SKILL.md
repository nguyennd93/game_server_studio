---
name: perf-profile
description: "Structured performance profiling workflow. Identifies bottlenecks, measures against budgets, and generates optimization recommendations with priority rankings."
argument-hint: "[system-name or 'full']"
user-invocable: true
agent: nodejs-specialist
allowed-tools: Read, Glob, Grep, Bash
model: sonnet
---

## Phase 1: Determine Scope

Read the argument:

- System name → focus profiling on that specific system
- `full` → run a comprehensive profile across all systems

---

## Phase 2: Load Performance Budgets

Check for existing performance targets in design docs or CLAUDE.md:

- Tick budget / tick rate (e.g., 20 ticks/s = 50ms tick budget)
- Request latency targets (p50 / p99)
- Throughput targets (requests/s) and connections per process
- Memory/GC budget (heap ceiling, acceptable GC pause)
- Event-loop lag ceiling
- DB query time budget (p95)

---

## Phase 3: Analyze Codebase

**CPU Profiling Targets:**
- Tick-loop / request-handler functions — list all and estimate cost
- Nested loops over large collections
- Synchronous work blocking the event loop
- Allocation patterns in hot request/tick paths
- Unoptimized search/sort over in-memory game state
- Expensive per-request DB or cache calls that could be batched

**Memory Profiling Targets:**
- Large data structures and their growth patterns
- Per-connection / per-session memory footprint estimates
- Object pool vs allocate/discard patterns in hot paths
- Leaked references (objects retained past their lifetime)
- Cache sizes and eviction policies

**Concurrency & Event Loop Targets:**
- Event-loop lag under load
- Unbounded concurrency / missing backpressure
- Blocking async boundaries (sync FS/crypto/JSON in the request path)
- Promise/timer churn in hot paths

**I/O Targets:**
- Persistence read/write performance (Postgres, Redis)
- Config/resource loading patterns (sync vs async)
- Network message frequency and payload size

---

## Phase 4: Generate Profiling Report

```markdown
## Performance Profile: [System or Full]
Generated: [Date]

### Performance Budgets
| Metric | Budget | Estimated Current | Status |
|--------|--------|-------------------|--------|
| Tick time | [50ms] | [estimate] | [OK/WARNING/OVER] |
| p99 latency | [target] | [estimate] | [OK/WARNING/OVER] |
| Throughput | [target req/s] | [estimate] | [OK/WARNING/OVER] |
| Memory / GC | [target] | [estimate] | [OK/WARNING/OVER] |
| DB query p95 | [target] | [estimate] | [OK/WARNING/OVER] |

### Hotspots Identified
| # | Location | Issue | Estimated Impact | Fix Effort |
|---|----------|-------|------------------|------------|

### Optimization Recommendations (Priority Order)
1. **[Title]** — [Description]
   - Location: [file:line]
   - Expected gain: [estimate]
   - Risk: [Low/Med/High]
   - Approach: [How to implement]

### Quick Wins (< 1 hour each)
- [Simple optimization 1]

### Requires Investigation
- [Area that needs actual runtime profiling to confirm impact]
```

Output the report with a summary: top 3 hotspots, estimated headroom vs budget, and recommended next action.

---

## Phase 5: Scope and Timeline Decision

Activate this phase only if any hotspot has Fix Effort rated M or L.

Present significant-effort items and ask the user to choose for each:

- **A) Implement the optimization** (proceed with fix now or schedule it)
- **B) Reduce feature scope** (run `/scope-check [feature]` to analyze trade-offs)
- **C) Accept the performance hit and defer to Polish phase** (log as known issue)
- **D) Escalate to technical-director for an architectural decision** (run `/architecture-decision`)

If multiple items are deferred to Polish (choice C), record them under `### Deferred to Polish`.

This skill is read-only — no files are written. Verdict: **COMPLETE** — performance profile generated.

---

## Phase 6: Next Steps

- If bottlenecks require architectural change: run `/architecture-decision`.
- If scope reduction is needed: run `/scope-check [feature]`.
- To schedule optimizations: run `/sprint-plan update`.

### Rules
- Never optimize without measuring first — gut feelings about performance are unreliable
- Recommendations must include estimated impact — "make it faster" is not actionable
- Profile against production-like load, not just a local dev machine
- Confirm candidates with runtime profiling: `node --prof`, `clinic`, `0x`, `node --inspect`, or `perf_hooks` — never optimize on static analysis alone
- Static analysis (this skill) identifies candidates; runtime profiling confirms
