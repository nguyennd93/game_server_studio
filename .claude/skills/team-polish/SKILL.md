---
name: team-polish
description: "Orchestrate the polish team: coordinates nodejs-specialist, nodejs-specialist, database-specialist, and qa-tester to optimize, harden, and load-test a service or area for release quality."
argument-hint: "[feature or area to polish] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
model: sonnet
---
If no argument is provided, output usage guidance and exit without spawning any agents:
> Usage: `/team-polish [feature or area]` — specify the feature or area to polish (e.g., `matchmaking`, `session service`, `leaderboard endpoint`, `economy API`). Do not use `AskUserQuestion` here; output the guidance directly.

When this skill is invoked with an argument, orchestrate the polish team through a structured pipeline.

**Decision Points:** At each phase transition, use `AskUserQuestion` to present
the user with the subagent's proposals as selectable options. Write the agent's
full analysis in conversation, then capture the decision with concise labels.
The user must approve before moving to the next phase.

## Phase 0: Resolve Review Mode

1. If `--review [mode]` was passed as an argument, use that mode.
2. Else read `production/review-mode.txt` — use whatever is written there.
3. Else default to `lean`.

Modes:
- `full` — spawn all director and lead gates as described
- `lean` — skip director gates unless they are PHASE-GATE type (TD-PHASE-GATE, PR-PHASE-GATE)
- `solo` — skip all director gate spawning entirely; run the skill without any agent gates

Store the resolved mode for use in all subsequent phases.

**Director gate skip rule**: Before spawning any Tier 1 director or lead for review (outside of PHASE-GATE triggers), apply the resolved mode: skip if solo mode; skip if lean mode and this is not a PHASE-GATE.

## Team Composition
- **nodejs-specialist** — Profiling, optimization, memory/GC analysis, tick budget and p99 latency
- **nodejs-specialist** — Core runtime bottlenecks: task scheduling, resource loading, service bootstrap (invoke when nodejs-specialist identifies low-level root causes)
- **nodejs-specialist** — Event-loop lag, async/concurrency hotpaths, memory/GC tuning
- **database-specialist** — Query optimization, caching strategy, connection pooling, hot/cold state
- **nodejs-specialist** — Dev/ops tooling verification, pipeline automation fixes (invoke when tooling is involved in the polished area)
- **qa-tester** — Edge case testing, regression testing, soak and load testing

## How to Delegate

Use the Task tool to spawn each team member as a subagent:
- `subagent_type: nodejs-specialist` — Profiling, optimization, memory/GC analysis
- `subagent_type: nodejs-specialist` — Core runtime fixes for scheduling, resource loading, service bootstrap
- `subagent_type: nodejs-specialist` — Event-loop, async hotpath, and GC tuning
- `subagent_type: database-specialist` — Query, caching, and connection-pool optimization
- `subagent_type: nodejs-specialist` — Dev/ops tooling verification
- `subagent_type: qa-tester` — Edge case testing, regression testing, soak and load testing

Always provide full context in each agent's prompt (target feature/area, performance budgets, known issues). Launch independent agents in parallel where the pipeline allows it (e.g., Phases 3 and 4 can run simultaneously).

## Pipeline

### Phase 1: Assessment
Delegate to **nodejs-specialist**:
- Profile the target feature/area using `/perf-profile`
- Identify performance bottlenecks and tick-budget / latency violations
- Measure memory/GC behaviour and check for leaks
- Benchmark against target load and SLOs
- Output: performance report with prioritized optimization list

### Phase 2: Optimization
Delegate to **nodejs-specialist** (with relevant programmers as needed):
- Fix performance hotspots identified in Phase 1
- Optimize hot request/tick paths, reduce redundant work
- Fix memory leaks and reduce GC/allocation pressure
- Verify optimizations don't change server behavior
- Output: optimized code with before/after metrics

If Phase 1 identified runtime-level root causes (task scheduling, resource loading, memory allocator), delegate those fixes to **nodejs-specialist** in parallel:
- Optimize hot paths in core runtime services
- Fix allocation pressure in core loops
- Output: runtime-level fixes with profiler validation

### Phase 3: Data Layer Optimization (parallel with Phase 2)
Delegate to **database-specialist**:
- Review slow queries and add/adjust indexes
- Optimize caching strategy (Redis hit rate, TTLs) and reduce round-trips
- Tune connection pooling and transaction scope
- Ensure the data layer degrades gracefully under load
- Output: data-layer optimization list with before/after query timings

### Phase 4: Runtime & Concurrency Hardening (parallel with Phase 2)
Delegate to **nodejs-specialist**:
- Review async hotpaths for event-loop blocking and unbounded concurrency
- Check memory/GC behaviour — heap growth, GC pause frequency
- Add backpressure and timeouts where missing
- Verify worker_threads / async boundaries behave under load
- Output: runtime hardening list and tuning notes

### Phase 5: Hardening
Delegate to **qa-tester**:
- Test all edge cases: boundary conditions, malformed requests, unusual sequences
- Soak test: run the service for extended periods checking for degradation (memory leaks, connection exhaustion)
- Load/stress test: maximum connections and throughput, worst-case scenarios
- Regression test: verify polish changes haven't broken existing functionality
- Test under target production-like load
- Output: test results with any remaining issues

### Phase 6: Sign-off
- Collect results from all team members
- Compare performance metrics against budgets
- Report: READY FOR RELEASE / NEEDS MORE WORK
- List any remaining issues with severity and recommendations

## Error Recovery Protocol

If any spawned agent (via Task) returns BLOCKED, errors, or cannot complete:

1. **Surface immediately**: Report "[AgentName]: BLOCKED — [reason]" to the user before continuing to dependent phases
2. **Assess dependencies**: Check whether the blocked agent's output is required by subsequent phases. If yes, do not proceed past that dependency point without user input.
3. **Offer options** via AskUserQuestion with choices:
   - Skip this agent and note the gap in the final report
   - Retry with narrower scope
   - Stop here and resolve the blocker first
4. **Always produce a partial report** — output whatever was completed. Never discard work because one agent blocked.

Common blockers:
- Input file missing (story not found, GDD absent) → redirect to the skill that creates it
- ADR status is Proposed → do not implement; run `/architecture-decision` first
- Scope too large → split into two stories via `/create-stories`
- Conflicting instructions between ADR and story → surface the conflict, do not guess

## File Write Protocol

All file writes (performance reports, test results, evidence docs) are delegated to
sub-agents spawned via Task. Each sub-agent enforces the "May I write to [path]?"
protocol. This orchestrator does not write files directly.

## Output

A summary report covering: performance before/after metrics, data-layer optimizations, runtime hardening changes, test results, and release readiness assessment.

## Next Steps

- If READY FOR RELEASE: run `/release-checklist` for the final pre-release validation.
- If NEEDS MORE WORK: schedule remaining issues in `/sprint-plan update` and re-run `/team-polish` after fixes.
- Run `/gate-check` for a formal phase gate verdict before handing off to release.
