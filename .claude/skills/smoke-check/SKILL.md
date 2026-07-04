---
name: smoke-check
description: "Run the critical path smoke test gate before QA hand-off. Executes the automated test suite, verifies core functionality, and produces a PASS/FAIL report. Run after a sprint's stories are implemented and before manual QA begins. A failed smoke check means the build is not ready for QA."
argument-hint: "[sprint | quick | --platform container|vm|serverless|all]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash, Write, AskUserQuestion
model: sonnet
---

# Smoke Check

This skill is the gate between "implementation done" and "ready for QA
hand-off". It runs the automated test suite, checks for test coverage gaps,
batch-verifies critical paths with the developer, and produces a PASS/FAIL
report.

The rule is simple: **a build that fails smoke check does not go to QA.**
Handing a broken build to QA wastes their time and demoralises the team.

**Output:** `production/qa/smoke-[date].md`

---

## Parse Arguments

Arguments can be combined: `/smoke-check sprint --platform console`

**Base mode** (first argument, default: `sprint`):
- `sprint` — full smoke check against the current sprint's stories
- `quick` — skip coverage scan (Phase 3) and Batch 3; use for rapid re-checks

**Deployment-target flag** (`--platform`, default: none):
- `--platform container` — add container checks (image boots, env/secrets
  injected, readiness probe, graceful SIGTERM shutdown)
- `--platform vm` — add VM/instance checks (process starts under supervisor,
  config loads, port binding, restart-on-crash)
- `--platform serverless` — add serverless checks (cold-start within budget,
  handler init, connection reuse across invocations, timeout handling)
- `--platform all` — add all deployment-target variants; output per-target verdict table

If `--platform` is provided, Phase 4 adds target-specific batches and
Phase 5 outputs a per-target verdict table in addition to the overall verdict.

---

## Phase 1: Detect Test Setup

Before running anything, understand the environment:

1. **Test framework check**: verify `tests/` directory exists.
   If it does not: "No test directory found at `tests/`. Run `/test-setup`
   to scaffold the testing infrastructure, or create the directory manually
   if tests live elsewhere." Then stop.

2. **CI check**: check whether `.github/workflows/` contains a workflow file
   referencing tests. Note in the report whether CI is configured.

3. **Stack detection**: read `.claude/docs/technical-preferences.md` and
   extract the `Engine:` value (the Node.js/library stack). Store this for
   reference in the Phase 5 report.

4. **Smoke test list**: check whether `production/qa/smoke-tests.md` or
   `tests/smoke/` exists. If a smoke test list is found, load it for use in
   Phase 4. If neither exists, smoke tests will be drawn from the current QA
   plan (Phase 4 fallback).

5. **QA plan check**: glob `production/qa/qa-plan-*.md` and take the most
   recently modified file. If found, note the path — it will be used in
   Phase 3 and Phase 4. If not found, note: "No QA plan found. Run
   `/qa-plan sprint` before smoke-checking for best results."

Report findings before proceeding: "Stack: [stack]. Test directory:
[found / not found]. CI configured: [yes / no]. QA plan: [path / not found]."

---

## Phase 2: Run Automated Tests

Attempt to run the test suite via Bash. First run the type check, then the
tests:

**Node.js / TypeScript:**
```bash
npm run typecheck 2>&1
npm test 2>&1
```
`npm run typecheck` runs `tsc --noEmit`; `npm test` runs the configured runner
(`vitest run` or `node --test`). A typecheck failure is a FAIL — the build does
not compile.

If `npm` scripts are missing or the runner is not installed, fall back to
checking for recent test result artifacts:
```bash
ls -t test-results/ 2>/dev/null | head -5
```
If test result files exist (JUnit XML or JSON), read the most recent one and
parse PASS/FAIL counts.

**Stack not configured:**
"Stack not configured in `.claude/docs/technical-preferences.md`. Run
`/setup-engine` to select the Node.js/library stack, then re-run `/smoke-check`."

**If the test runner is not available in this environment** (Node not on PATH,
dependencies not installed, etc.), report clearly:

"Automated tests could not be executed — Node/npm not found on PATH or
dependencies not installed. Status will be recorded as NOT RUN. Confirm test
results from your local environment or CI pipeline. Unconfirmed NOT RUN is
treated as PASS WITH WARNINGS, not FAIL — the developer must manually confirm
results."

Do not treat NOT RUN as an automatic FAIL. Record it as a warning. The
developer's manual confirmation in Phase 4 can resolve it.

Parse runner output and extract:
- Total tests run
- Passing count
- Failing count
- Names of any failing tests (up to 10; if more, note the count)
- Any crash or error output from the runner itself

---

## Phase 3: Check Test Coverage

Draw the story list from, in priority order:
1. The QA plan found in Phase 1 (its Test Summary table lists expected test
   file paths per story)
2. The current sprint plan from `production/sprints/` (most recently modified
   file)
3. If the `quick` argument was passed, skip this phase entirely and note:
   "Coverage scan skipped — run `/smoke-check sprint` for full coverage
   analysis."

For each story in scope:

1. Extract the system slug from the story's file path
   (e.g., `production/epics/combat/story-001.md` → `combat`)
2. Glob `tests/unit/[system]/` and `tests/integration/[system]/` for files
   whose name contains the story slug or a closely related term
3. Check the story file itself for a `Test file:` header field or a
   "Test Evidence" section

Assign a coverage status to each story:

| Status | Meaning |
|--------|---------|
| **COVERED** | A test file was found matching this story's system and scope |
| **MANUAL** | Story type is Load or Soak; a metrics/evidence document was found |
| **MISSING** | Logic or Integration story with no matching test file |
| **EXPECTED** | Config/Data story — no test file required; spot-check is sufficient |
| **UNKNOWN** | Story file missing or unreadable |

MISSING entries are advisory gaps. They do not cause a FAIL verdict but must
appear prominently in the report and must be resolved before `/story-done` can
fully close those stories.

---

## Phase 4: Run Manual Smoke Checks

Draw the smoke test checklist from, in priority order:
1. The QA plan's "Smoke Test Scope" section (if QA plan was found in Phase 1)
2. `production/qa/smoke-tests.md` (if it exists)
3. `tests/smoke/` directory contents (if it exists)
4. The standard fallback list below (used only when none of the above exist)

Tailor batches 2 and 3 to the actual systems identified from the sprint or QA
plan. Replace bracketed placeholders with real mechanic names from the current
sprint's stories.

Use `AskUserQuestion` to batch-verify. Keep to at most 3 calls.

**Batch 1 — Core stability (always run):**
```
question: "Core stability — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Server fails to boot or crashes before reaching \"listening\""
  - "Health check endpoint does not return 200"
  - "A basic request/response round-trip fails"
  - "Crash, hang, or unhandled rejection observed during basic requests"
```

For any selected item, ask the user to briefly describe what failed before generating the report.

**Batch 2 — Sprint changes and regression (always run):**
```
question: "Sprint changes and regression — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "[Primary mechanic this sprint] — FAILED"
  - "[Second notable change this sprint, if any] — FAILED"
  - "Regression in a previous sprint's feature — FAILED"
  - "Other unexpected breakage observed — FAILED"
```

For any selected item, ask the user to briefly describe what broke before generating the report.

**Batch 3 — Data integrity and performance (run unless `quick` argument):**
```
question: "Data integrity and performance — select any items that FAILED or were skipped (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Persistence write/read-back — FAILED (data loss or corruption observed)"
  - "Persistence — N/A (data layer not yet implemented)"
  - "Latency/throughput regression or memory growth observed — FAILED"
  - "Performance not checked this session"
```

For any FAILED item selected, ask the user to describe what broke before generating the report.

Record each response verbatim for the Phase 5 report.

**Deployment-target Batches** *(run only if `--platform` argument was provided)*:

**Container target** (`--platform container` or `--platform all`):
```
question: "Container Target — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Image boots and process reaches \"listening\" — FAILED (describe issue after)"
  - "Environment variables / secrets injected correctly — FAILED (describe issue after)"
  - "Readiness / liveness probe passes — FAILED (describe issue after)"
  - "Graceful shutdown on SIGTERM (connections drained) — FAILED (describe issue after)"
```

For any selected item, ask the user to briefly describe what failed before generating the report.

**VM / instance target** (`--platform vm` or `--platform all`):
```
question: "VM / Instance Target — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Process starts under the supervisor (systemd/pm2) — FAILED (describe issue after)"
  - "Config file / environment loads correctly — FAILED (describe issue after)"
  - "Port binding succeeds (no conflict) — FAILED (describe issue after)"
  - "Restart-on-crash policy works — FAILED (describe issue after)"
```

For any selected item, ask the user to briefly describe what failed before generating the report.

**Serverless target** (`--platform serverless` or `--platform all`):
```
question: "Serverless Target — select any items that FAILED (leave all unselected if everything passed):"
multiSelect: true
options:
  - "Cold start within budget — FAILED (describe issue after)"
  - "Handler initialization / dependency wiring — FAILED (describe what breaks after)"
  - "Connection reuse across invocations (no pool exhaustion) — FAILED (describe issue after)"
  - "Invocation timeout / retry handling — FAILED (describe issue after)"
```

For any selected item, ask the user to briefly describe what failed before generating the report.

---

## Phase 5: Generate Report

Assemble the full smoke check report:

````markdown
## Smoke Check Report
**Date**: [date]
**Sprint**: [sprint name / number, or "Not identified"]
**Stack**: [stack]
**QA Plan**: [path, or "Not found — run /qa-plan first"]
**Argument**: [sprint | quick | blank]

---

### Automated Tests

**Status**: [PASS ([N] tests, [N] passing) | FAIL ([N] failures) |
NOT RUN ([reason])]

[If FAIL, list failing tests:]
- `[test name]` — [brief failure description from runner output]

[If NOT RUN:]
"Manual confirmation required: did tests pass in your local IDE or CI? This
will determine whether the automated test row contributes to a FAIL verdict."

---

### Test Coverage

| Story | Type | Test File | Coverage Status |
|-------|------|-----------|----------------|
| [title] | Logic | `tests/unit/[system]/[slug]_test.ts` | COVERED |
| [title] | Load | `production/qa/load-[slug].md` | MANUAL |
| [title] | Logic | — | MISSING ⚠ |
| [title] | Config/Data | — | EXPECTED |

**Summary**: [N] covered, [N] manual, [N] missing, [N] expected.

---

### Manual Smoke Checks

- [x] Server boots and reaches "listening" — PASS
- [x] Health check endpoint returns 200 — PASS
- [x] [Core system] — PASS
- [ ] [Other check] — FAIL: [user's description]
- [x] Persistence write/read-back — PASS
- [-] Performance — not checked this session

---

### Missing Test Evidence

Stories that must have test evidence before they can be marked COMPLETE via
`/story-done`:

- **[story title]** (`[path]`) — Logic story has no test file.
  Expected location: `tests/unit/[system]/[story-slug]_test.ts`

[If none:] "All Logic and Integration stories have test coverage."

---

### Deployment-Target Results *(only if `--platform` was provided)*

| Target | Checks Run | Passed | Failed | Target Verdict |
|----------|-----------|--------|--------|-----------------|
| Container | [N] | [N] | [N] | PASS / FAIL |
| VM / instance | [N] | [N] | [N] | PASS / FAIL |
| Serverless | [N] | [N] | [N] | PASS / FAIL |

**Target notes**: [any target-specific observations not captured in pass/fail]

Any target with one or more FAIL checks contributes to the overall FAIL verdict.

---

### Verdict: [PASS | PASS WITH WARNINGS | FAIL]

[Verdict rules — first matching rule wins:]

**FAIL** if ANY of:
- Automated test suite ran and reported one or more test failures
- Any Batch 1 (core stability) check returned FAIL
- Any Batch 2 (primary sprint mechanic or regression check) returned FAIL

**PASS WITH WARNINGS** if ALL of:
- Automated tests PASS or NOT RUN (developer has not yet confirmed)
- All Batch 1 and Batch 2 smoke checks PASS
- One or more Logic/Integration stories have MISSING test evidence

**PASS** if ALL of:
- Automated tests PASS
- All smoke checks in all batches PASS or N/A
- No MISSING test evidence entries
````

---

## Phase 6: Write and Gate

Present the full report in conversation, then ask:

"May I write this smoke check report to `production/qa/smoke-[date].md`?"

Write only after approval.

After writing, deliver the gate verdict:

**If verdict is FAIL:**

"The smoke check failed. Do not hand off to QA until these failures are
resolved:

[List each failing automated test or smoke check with a one-line description]

Fix the failures and run `/smoke-check` again to re-gate before QA hand-off."

**If verdict is PASS WITH WARNINGS:**

"Smoke check passed with warnings. The build is ready for manual QA.

Advisory items to resolve before running `/story-done` on affected stories:
[list MISSING test evidence entries]

QA hand-off: share `production/qa/qa-plan-[sprint].md` with the qa-tester
agent to begin manual verification."

**If verdict is PASS:**

"Smoke check passed cleanly. The build is ready for manual QA.

QA hand-off: share `production/qa/qa-plan-[sprint].md` with the qa-tester
agent to begin manual verification."

---

## Collaborative Protocol

- **Never treat NOT RUN as automatic FAIL** — record it as NOT RUN and let
  the developer confirm status manually. Unconfirmed NOT RUN contributes to
  PASS WITH WARNINGS, not FAIL.
- **Never auto-fix failures** — report them and state what must be resolved.
  Do not attempt to edit source code or test files.
- **PASS WITH WARNINGS does not block QA hand-off** — it records advisory
  gaps for `/story-done` to follow up on.
- **`quick` argument** skips Phase 3 (coverage scan) and Phase 4 Batch 3.
  Use it for rapid re-checks after fixing a specific failure.
- Use `AskUserQuestion` for all manual smoke check verification.
- **Never write the report without asking** — Phase 6 requires explicit
  approval before any file is created.
