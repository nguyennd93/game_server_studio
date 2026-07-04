---
name: test-setup
description: "Scaffold the test framework and CI/CD pipeline for the project's Node.js/TypeScript stack. Creates the tests/ directory structure, Vitest/node:test runner configuration, and GitHub Actions workflow. Run once during Technical Setup phase before the first sprint begins."
argument-hint: "[force]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash, Write
model: sonnet
---

# Test Setup

This skill scaffolds the automated testing infrastructure for the project.
It confirms the Node.js/TypeScript stack, generates the test runner
configuration, creates the standard directory layout, and wires up CI/CD
so tests run on every push.

Run this once during the Technical Setup phase, before any implementation
begins. A test framework installed at sprint start costs 30 minutes.
A test framework installed at sprint four costs 3 sprints.

**Output:** `tests/` directory structure + `.github/workflows/tests.yml`

---

## Phase 1: Confirm Stack and Existing State

1. **Read stack config**:
   - Read `.claude/docs/technical-preferences.md` and extract the `Engine:` value
     (the Node.js/library stack).
   - If the stack is not configured (`[TO BE CONFIGURED]`), stop:
     "Stack not configured. Run `/setup-engine` first, then re-run `/test-setup`."

2. **Check for existing test infrastructure**:
   - Glob `tests/` — does the directory exist?
   - Glob `tests/unit/` and `tests/integration/` — do subdirectories exist?
   - Glob `.github/workflows/` — does a CI workflow file exist?
   - Glob `vitest.config.ts`, `package.json`, and `tsconfig.json` for existing
     test/build configuration.

3. **Report findings**:
   - "Stack: [stack]. Test directory: [found / not found]. CI workflow: [found / not found]."
   - If everything already exists AND `force` argument was not passed:
     "Test infrastructure appears to be in place. Re-run with `/test-setup force`
     to regenerate. Proceeding will not overwrite existing test files."

If the `force` argument is passed, skip the "already exists" early-exit and
proceed — but still do not overwrite files that already exist at a given path.
Only create files that are missing.

---

## Phase 2: Present Plan

Based on the confirmed stack and the existing state, present a plan:

```
## Test Setup Plan — Node.js / TypeScript

I will create the following (skipping any that already exist):

tests/
  unit/           — Isolated unit tests for formulas, state, and logic
  integration/    — Cross-system tests and persistence round-trips
  load/           — Load tests (throughput, latency under concurrency)
  soak/           — Long-running endurance tests (leak/drift detection)
  helpers/        — Shared assertion utilities, factories, and mocks
  README.md       — Test framework documentation

vitest.config.ts  — Vitest runner configuration (or node:test if preferred)

.github/workflows/tests.yml  — CI: typecheck + test on every push to main

Estimated time: ~5 minutes to create all files.
```

Ask: "May I create these files? I will not overwrite any test files that
already exist at these paths."

Do not proceed without approval.

---

## Phase 3: Create Directory Structure

After approval, create the following files:

### `tests/README.md`

```markdown
# Test Infrastructure

**Stack**: Node.js 24 LTS + TypeScript (strict)
**Test Framework**: Vitest (or node:test)
**CI**: `.github/workflows/tests.yml`
**Setup date**: [date]

## Directory Layout

```
tests/
  unit/           # Isolated unit tests (formulas, state machines, logic)
  integration/    # Cross-system and persistence round-trip tests
  load/           # Load tests (throughput, latency under concurrency)
  soak/           # Long-running endurance tests (leak/drift detection)
  helpers/        # Shared assertion utilities, factories, and mocks
```

## Running Tests

- Typecheck: `npm run typecheck` (`tsc --noEmit`)
- Unit + integration: `npm test` (e.g. `vitest run` or `node --test`)
- Lint: `npm run lint`

## Test Naming

- **Files**: `[system]_[feature]_test.ts` (or `*.test.ts`)
- **Functions**: `test_[scenario]_[expected]`
- **Example**: `combat_damage_test.ts` → `test_base_attack_returns_expected_damage()`

## Story Type → Test Evidence

| Story Type | Required Evidence | Location |
|---|---|---|
| Logic | Automated unit test — must pass | `tests/unit/[system]/` |
| Integration | Integration test OR documented playtest | `tests/integration/[system]/` |
| Load | Load-test run with throughput/latency metrics | `tests/load/[system]/` |
| Soak | Soak-test run with leak/drift metrics | `production/qa/soak-*.md` |
| Config/Data | Smoke check pass | `production/qa/smoke-*.md` |

## CI

Tests run automatically on every push to `main` and on every pull request.
A failed typecheck or test suite blocks merging.
```
```

### Runner configuration

Create `vitest.config.ts`:

```typescript
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    include: ["tests/**/*.test.ts", "tests/**/*_test.ts"],
    environment: "node",
    coverage: {
      provider: "v8",
      reportsDirectory: "test-results/coverage",
    },
    reporters: ["default", ["junit", { outputFile: "test-results/junit.xml" }]],
  },
});
```

If the project prefers the built-in `node:test` runner instead of Vitest,
skip `vitest.config.ts` and rely on `node --test tests/`; wire the `test`
script in `package.json` to `node --test` accordingly.

Ensure `package.json` exposes the standard scripts:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "lint": "eslint ."
  }
}
```

Create `tests/unit/.gitkeep` and `tests/integration/.gitkeep` (empty)
so the directories are tracked before the first test lands.

---

## Phase 4: Create CI/CD Workflow

Create `.github/workflows/tests.yml`:

```yaml
name: Automated Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Typecheck and Test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '[VERSION FROM docs/engine-reference/nodejs/VERSION.md]'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Typecheck
        run: npm run typecheck

      - name: Lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: test-results/
```

Note: pin `node-version` to the LTS line recorded in
`docs/engine-reference/nodejs/VERSION.md` (Node.js 24 LTS). `npm ci` requires a
committed `package-lock.json`.

---

## Phase 5: Create Smoke Test Seed

Create `tests/smoke/critical-paths.md`:

```markdown
# Smoke Test: Critical Paths

**Purpose**: Run these 10-15 checks in under 15 minutes before any QA hand-off.
**Run via**: `/smoke-check` (which reads this file)
**Update**: Add new entries when new core systems are implemented.

## Core Stability (always run)

1. Server boots and reaches "listening" without crash
2. Health check endpoint returns 200
3. Server handles a basic request/response round-trip without error

## Core Mechanic (update per sprint)

<!-- Add the primary system for each sprint here as it is implemented -->
<!-- Example: "Match can be created, joined, and resolved server-side" -->
4. [Primary system — update when first core system is implemented]

## Data Integrity

5. Write to persistence completes without error (once the data layer exists)
6. Read-back returns the correct persisted state (once the data layer exists)

## Performance

7. No p99 latency regression beyond budget under nominal load
8. No heap growth over 5 minutes of sustained requests (once core loop exists)
```

---

## Phase 6: Post-Setup Summary

After writing all files, report:

```
Test infrastructure created for the Node.js / TypeScript stack.

Files created:
- tests/README.md
- tests/unit/ (directory)
- tests/integration/ (directory)
- tests/load/ (directory)
- tests/soak/ (directory)
- tests/helpers/ (directory)
- tests/smoke/critical-paths.md
- vitest.config.ts
- .github/workflows/tests.yml

Next steps:
1. Install dev dependencies: npm i -D vitest typescript @types/node eslint
2. Write your first test: create tests/unit/[first-system]/[system]_test.ts
3. Run `/qa-plan sprint` before your first sprint to classify stories and set
   test evidence requirements
4. `/smoke-check` before every QA hand-off

Gate note: /gate-check Technical Setup → Pre-Production now requires:
- tests/ directory with unit/ and integration/ subdirectories
- .github/workflows/tests.yml
- At least one example test file
Run /test-setup and write one example test before advancing.

Verdict: **COMPLETE** — test framework scaffolded and CI/CD wired up.
```

---

## Collaborative Protocol

- **Never overwrite existing test files** — only create files that are missing.
  If a test runner file exists, leave it as-is.
- **Always ask before creating files** — Phase 2 requires explicit approval.
- **Stack confirmation is non-negotiable** — if the Node.js/library stack is not
  configured, stop and redirect to `/setup-engine`. Do not guess.
- **`force` flag skips the "already exists" early-exit but never overwrites.**
  It means "create any missing files even if the directory already exists."
- **Never commit secrets** — any CI credentials (database URLs, cloud tokens)
  belong in GitHub repository secrets, referenced via `${{ secrets.* }}`.
  Do not inline them in the workflow.
