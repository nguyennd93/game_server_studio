---
name: soak-test
description: "Generate a soak test protocol for extended play sessions. Defines what to observe, measure, and log during long play sessions to surface slow leaks, fatigue effects, and edge cases that only appear after sustained play. Primarily used in Polish and Release phases."
argument-hint: "[duration: 30m | 1h | 2h | 4h] [focus: memory | stability | balance | all]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write
model: sonnet
---

# Soak Test

A soak test (also called an endurance test) is an extended play session run
with specific observation goals. Unlike a smoke check (broad critical path,
~10 min) or a single-feature playtest (~30 min), a soak test runs for **30
minutes to several hours** to surface:

- **Memory leaks** — gradual heap growth that only appears after many
  requests or session churn
- **Performance drift** — p99 latency or event-loop lag degradation that worsens over time
- **State accumulation bugs** — issues that only appear after N repetitions
  of an operation (unbounded caches, counter overflow, stale sessions, AI state corruption)
- **Resource exhaustion** — connection-pool, socket, or file-handle leaks that
  only surface after sustained load
- **Balance drift** — economy or progression values that degrade over a long-running session

**This skill generates the observation protocol and analysis harness — the
human does the actual playing.**

**Output:** `production/qa/soak-test-[date]-[duration].md`

**When to run:**
- Polish phase — before `/gate-check release`
- After fixing a memory or stability issue (regression soak)
- When extended play has not been formally tracked

---

## 1. Parse Arguments

**Duration** (default: `1h`):
- `30m` — short soak; suitable for testing a single mechanic or scene
- `1h` — standard soak; covers most common leak categories
- `2h` — extended soak; recommended for first full Polish soak
- `4h` — deep soak; required for games with long session design (RPGs, sims)

**Focus** (default: `all`):
- `memory` — focus on heap size, object count, leak patterns
- `stability` — focus on crash/freeze/hang detection
- `balance` — focus on fun fatigue, content exhaustion, difficulty perception
- `all` — all of the above

---

## 2. Load Context

Read:
- `.claude/docs/technical-preferences.md` — stack (for memory/GC monitoring
  guidance), performance budgets (memory ceiling, latency/throughput targets)
- `design/gdd/game-concept.md` — intended session length (for comparison against
  soak duration), core loop description
- Most recent file in `production/playtests/` — prior playtest findings
  (to avoid re-documenting known issues)
- Most recent file in `production/qa/qa-plan-*.md` — current sprint test coverage
  (to understand what has been formally tested vs. what the soak covers)

Note any performance budget targets from technical-preferences.md:
- Memory ceiling: [N MB, or "not set"]
- Latency budget (p99): [N ms, or "not set"]
- Throughput target: [N req/s, or "not set"]

---

## 3. Define Observation Checkpoints

Based on duration, generate timed checkpoints:

**30m soak**: T+0, T+10, T+20, T+30
**1h soak**: T+0, T+15, T+30, T+45, T+60
**2h soak**: T+0, T+20, T+40, T+60, T+80, T+100, T+120
**4h soak**: T+0, T+30, T+60, T+90, T+120, T+180, T+240

At each checkpoint, the observer records the observation items defined in
Phase 4.

---

## 4. Generate the Soak Test Protocol

### Memory / Stability observation items (if focus = memory or all)

Node.js monitoring guidance:

**Process memory / heap:**
- Sample `process.memoryUsage()` at each checkpoint (expose via a metrics
  endpoint, or read from your APM/dashboard: RSS, `heapUsed`, `heapTotal`,
  `external`, `arrayBuffers`)
- Record: RSS (MB), Heap Used (MB), active handles/requests
  (`process._getActiveHandles().length`), event-loop lag (ms)
- Alert threshold: Heap Used growth > 20% from T+0 after the first 15 minutes
  (some growth on warm-up is expected; sustained monotonic growth indicates a leak)

**Deeper diagnosis (when a leak is suspected):**
- Capture V8 heap snapshots at two checkpoints (`--inspect` + Chrome DevTools,
  or `v8.writeHeapSnapshot()`) and diff retained objects
- Run under `clinic doctor` / `clinic heapprofiler` or `node --prof` for a
  sustained window to attribute growth to a specific allocation site
- Alert threshold: GC pauses lengthening or `heapUsed` climbing across 3+
  checkpoints without returning after major GC

### Stability observation items (if focus = stability or all)

At each checkpoint, note:
- [ ] No crash, hang, or unhandled rejection since last checkpoint
- [ ] p99 latency still within target budget ([latency budget] ms)
- [ ] Throughput still within target ([throughput target] req/s, no error-rate spike)
- [ ] No connection pool / socket exhaustion (DB, Redis, upstream clients)
- [ ] Event-loop lag stable (no growing delay)

### Balance / fatigue observation items (if focus = balance or all)

Collect observations at each checkpoint (server-authoritative state over time):
- [ ] Core system still resolves correctly (Y/N)
- [ ] Perceived difficulty / economy balance: [too easy / appropriate / too hard]
- [ ] Any state-accumulation drift since last checkpoint? (unbounded growth,
      counter overflow, stale sessions)
- [ ] Any error or degraded response since last checkpoint? Note cause.
- [ ] Any throughput/latency inflection point since last checkpoint? Note cause.

---

## 5. Generate the Protocol Document

```markdown
# Soak Test Protocol

> **Date**: [date]
> **Duration**: [duration]
> **Focus**: [memory | stability | balance | all]
> **Stack**: [stack]
> **Generated by**: /soak-test

---

## Pre-Session Setup

Before starting the soak:

- [ ] Server is running from a **fresh start** (not resumed from a prior process)
- [ ] Load generator ready (or a client/human driving sustained traffic)
- [ ] Metrics monitoring in place and recording:
  - Process metrics endpoint or APM dashboard exposing `process.memoryUsage()`
  - Event-loop lag and p99 latency tracked (e.g. via your metrics middleware)
  - `--inspect` available for heap snapshots if a leak is suspected
- [ ] Soak target confirmed: [session design intent from game concept]
- [ ] Prior known issues to watch for: [from most recent playtest / qa-plan]

---

## Baseline (T+0) — Record Before Load

| Metric | Baseline Value |
|--------|---------------|
| RSS / Heap Used | [record before the first sustained request] |
| Active handles/requests | [record] |
| p99 latency (first 30 seconds) | [record] |
| Event-loop lag | [record] |

---

## Checkpoint Log

### T+[N] minutes

**Memory / Stability** *(if applicable)*:

| Metric | Value | Δ from Baseline | Alert? |
|--------|-------|-----------------|--------|
| RSS / Heap Used | | | |
| Active handles/requests | | | |
| p99 latency | | | |
| Crashes / Unhandled rejections | | | |

**Stability checks**:
- [ ] No crash, hang, or unhandled rejection since last checkpoint
- [ ] p99 latency within budget ([N] ms target)
- [ ] Throughput within target (no error-rate spike)
- [ ] No connection pool / socket exhaustion
- [ ] Event-loop lag stable

**Balance / Fatigue** *(if applicable)*:
- Core system still resolves correctly: Y / N
- Difficulty / economy balance: too easy / appropriate / too hard
- Notable inflections: [note any latency/throughput or error inflection point]
- State-accumulation drift signs: Y / N — [describe]

**Free observations**:
*(Note anything unexpected observed since the last checkpoint)*

---

[Repeat Checkpoint Log section for each timed checkpoint]

---

## Post-Session Analysis

### Memory Trend

| Checkpoint | Memory | Δ/hr extrapolated |
|------------|--------|-------------------|
| T+0 | | |
| [T+N] | | |

**Leak detected?** Y / N
**Estimated time to OOM at current rate**: [N hours / not applicable]

### Stability Summary

Total crashes: [N]
Total hangs / unhandled rejections: [N]
Worst p99 latency observed: [N] ms at [checkpoint]
Performance degradation: stable / mild / severe

### Balance / Fatigue Summary

Load-handling curve: [stable throughout / degradation onset at T+N / degraded from start]
State-accumulation point: [never / at T+N / early]
Balance arc: [appropriate / too easy throughout / difficulty spike at T+N]

### Issues Found

| ID | Severity | Checkpoint | Description |
|----|----------|------------|-------------|
| SOAK-001 | S[1-4] | T+[N] | [description] |

---

## Verdict: PASS / PASS WITH CONCERNS / FAIL

**PASS**: No leaks detected, stability maintained, fun factor consistent
**PASS WITH CONCERNS**: Minor drift or fatigue noted; addressable in Polish
**FAIL**: Memory leak confirmed, stability breach, or severe fun fatigue

---

## Sign-Off

- **Tester**: [name] — [date]
- **QA Lead review**: [name] — [date]
```

---

## 6. Write Output

Present the protocol summary in conversation, then ask:

"May I write this soak test protocol to
`production/qa/soak-test-[date]-[duration].md`?"

Write only after approval.

After writing:

"Protocol written. To run the soak:
1. Open the file and follow the Pre-Session Setup checklist
2. Record each checkpoint as you play
3. Complete the Post-Session Analysis section when done
4. File bugs from 'Issues Found' to `production/qa/bugs/`
5. Run `/bug-triage sprint` after the session to integrate any S1/S2 issues

If the verdict is FAIL, run `/smoke-check` again after fixing the issues."

---

## Collaborative Protocol

- **This skill generates a protocol — humans run it** — never attempt to
  run a soak test automatically. The observations require a human observer.
- **Duration should match the game's session design** — a 5-minute game
  doesn't need a 4h soak; a city-builder might. Use judgment and ask if unclear.
- **First soak should be `all` focus** — narrow focus (memory-only) is for
  regression soaks after a specific fix, not the first pass
- **Ask before writing** — always confirm before creating the protocol file
