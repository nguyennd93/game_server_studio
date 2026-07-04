---
name: test-helpers
description: "Generate TypeScript test helper libraries for the project's test suite. Reads existing test patterns and produces tests/helpers/ with assertion utilities, factory functions, and mock objects tailored to the project's systems. Reduces boilerplate in new test files."
argument-hint: "[system-name | all | scaffold]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write
model: sonnet
---

# Test Helpers

Writing test cases is faster and more consistent when common setup, teardown,
and assertion patterns are abstracted into helpers. This skill generates a
`tests/helpers/` library tailored to the project's Node.js/TypeScript stack
and systems — so every developer writes less boilerplate and more assertions.

**Output:** `tests/helpers/` directory with TypeScript helper files

**When to run:**
- After `/test-setup` scaffolds the framework (first time)
- When multiple test files repeat the same setup boilerplate
- When starting to write tests for a new system

---

## 1. Parse Arguments

**Modes:**
- `/test-helpers [system-name]` — generate helpers for a specific system
  (e.g., `/test-helpers combat`)
- `/test-helpers all` — generate helpers for all systems with test files
- `/test-helpers scaffold` — generate only the base helper library (no
  system-specific helpers); use this on first run
- No argument — run `scaffold` if no helpers exist, else `all`

---

## 2. Confirm Stack and Test Framework

Read `.claude/docs/technical-preferences.md` and extract:
- `Engine:` value (the Node.js/library stack)
- `Language:` value (TypeScript)
- `Framework:` from the Testing section (Vitest or node:test)

If the stack is not configured: "Stack not configured. Run `/setup-engine` first."

---

## 3. Load Existing Test Patterns

Scan the test directory for patterns already in use:

```
Glob pattern="tests/**/*.test.ts" and "tests/**/*_test.ts" (all test files)
```

For a representative sample (up to 5 files), read the test files and extract:
- Setup patterns (how `beforeEach` / fixtures are written)
- Common assertion patterns (what is being asserted most often)
- Object creation patterns (how domain entities and requests are built in tests)
- Mock/stub patterns (how dependencies like the DB or clients are replaced)

This ensures generated helpers match the project's existing style, not a
generic template.

Also read:
- `design/gdd/systems-index.md` — to know which systems exist
- In-scope GDD(s) — to understand what data types and values need testing
- `docs/architecture/tr-registry.yaml` — to map requirements to tested systems

---

## 4. Generate TypeScript Helpers

### Node.js / TypeScript (Vitest or node:test)

**Base helper** (`tests/helpers/game_assertions.ts`):

```typescript
// Game-specific assertion utilities for [Project Name] tests.
// Framework-agnostic: throws on failure, so it works with Vitest or node:test.
//
// Usage:
//   assertInRange(result.damage, 0, target.maxHealth, "damage");

/** Assert a value is within the inclusive range [min, max].
 *  Use for any formula output that has defined bounds in a GDD. */
export function assertInRange(
  value: number,
  min: number,
  max: number,
  label = "value",
): void {
  if (value < min || value > max) {
    throw new Error(
      `${label} ${value.toFixed(2)} is outside expected range [${min.toFixed(2)}, ${max.toFixed(2)}]`,
    );
  }
}

/** Assert an EventEmitter emitted `event` while running `action`.
 *  Usage: await assertEmitted(bus, "health_changed", () => entity.takeDamage(10)); */
export async function assertEmitted(
  emitter: NodeJS.EventEmitter,
  event: string,
  action: () => void | Promise<void>,
): Promise<void> {
  let emitted = false;
  const onEvent = () => { emitted = true; };
  emitter.on(event, onEvent);
  try {
    await action();
  } finally {
    emitter.off(event, onEvent);
  }
  if (!emitted) {
    throw new Error(`Expected event '${event}' to be emitted, but it was not.`);
  }
}

/** Assert a promise rejects, optionally matching an error message substring. */
export async function assertRejects(
  action: () => Promise<unknown>,
  messageIncludes?: string,
): Promise<void> {
  try {
    await action();
  } catch (err) {
    if (messageIncludes && !(err as Error).message.includes(messageIncludes)) {
      throw new Error(
        `Expected rejection to include "${messageIncludes}", got "${(err as Error).message}".`,
      );
    }
    return;
  }
  throw new Error("Expected the action to reject, but it resolved.");
}

/** Assert an HTTP-style response has the expected status code. */
export function assertStatus(
  actual: number,
  expected: number,
  label = "response",
): void {
  if (actual !== expected) {
    throw new Error(`${label} returned ${actual}, expected ${expected}.`);
  }
}
```

**Factory helper** (`tests/helpers/game_factory.ts`):

```typescript
// Factory functions for creating minimal test domain objects and requests.
// Returns plain objects configured for unit testing (no network or DB required).
//
// Usage: const player = makePlayer({ health: 100 });

export interface Player {
  id: string;
  health: number;
  maxHealth: number;
}

/** Create a minimal player object for testing. Override fields as needed. */
export function makePlayer(overrides: Partial<Player> = {}): Player {
  const health = overrides.health ?? 100;
  return {
    id: overrides.id ?? "player-test",
    health,
    maxHealth: overrides.maxHealth ?? health,
  };
}

/** Build a minimal request context for controller/handler tests. */
export function makeRequest(overrides: Record<string, unknown> = {}) {
  return {
    method: "GET",
    path: "/",
    headers: {},
    body: {},
    ...overrides,
  };
}
```

**Fixture helper** (`tests/helpers/db_fixture.ts`):

```typescript
// Utilities for integration tests that touch the persistence layer.
// Provides an in-memory stand-in so unit tests stay free of real I/O;
// swap for a transactional test DB in integration tests.

export interface Store {
  get<T>(key: string): T | undefined;
  set<T>(key: string, value: T): void;
  clear(): void;
}

/** Create an in-memory store for isolated tests. Call clear() in afterEach. */
export function makeInMemoryStore(): Store {
  const map = new Map<string, unknown>();
  return {
    get: <T>(key: string) => map.get(key) as T | undefined,
    set: <T>(key: string, value: T) => { map.set(key, value); },
    clear: () => map.clear(),
  };
}
```

---

## 5. Generate System-Specific Helpers

For `[system-name]` or `all` modes, generate a helper per system:

Read the system's GDD to extract:
- Data types (entity types, component names)
- Formula variables and their bounds
- Common test scenarios mentioned in Edge Cases

Generate `tests/helpers/[system]_factory.ts` with factory functions
specific to that system's objects.

Example pattern for a `combat` system (TypeScript):

```typescript
// Factory and assertion helpers for Combat system tests.
// Generated by /test-helpers combat on [date].
// Based on: design/gdd/combat.md

import { assertInRange } from "./game_assertions";

export const DAMAGE_MIN = 0;
export const DAMAGE_MAX = 999; // From GDD: damage formula upper bound

export interface Attacker { attack: number; critChance: number; }
export interface Target { defense: number; health: number; maxHealth: number; }

/** Create a minimal attacker for damage formula tests. */
export function makeAttacker(overrides: Partial<Attacker> = {}): Attacker {
  return { attack: overrides.attack ?? 10, critChance: overrides.critChance ?? 0 };
}

/** Create a minimal target for damage-receive tests. */
export function makeTarget(overrides: Partial<Target> = {}): Target {
  const health = overrides.health ?? 100;
  return { defense: overrides.defense ?? 0, health, maxHealth: overrides.maxHealth ?? health };
}

/** Assert damage output is within GDD-specified bounds. */
export function assertDamageInBounds(damage: number): void {
  assertInRange(damage, DAMAGE_MIN, DAMAGE_MAX, "damage");
}
```

---

## 6. Write Output

Present a summary of what will be created:

```
## Test Helpers to Create

Base helpers (TypeScript):
- tests/helpers/game_assertions.ts
- tests/helpers/game_factory.ts
- tests/helpers/db_fixture.ts

System helpers ([mode]):
- tests/helpers/[system]_factory.ts  ← from [system] GDD
```

Ask: "May I write these helper files to `tests/helpers/`?"

**Never overwrite existing files.** If a file already exists, report:
"Skipping `[path]` — already exists. Remove the file manually if you want it
regenerated."

After writing: Verdict: **COMPLETE** — helper files created.

"Helper files created. To use them in a test, import from the helpers
directory, e.g. `import { assertInRange } from \"../helpers/game_assertions\";`
(adjust the relative path to the test file's location)."

---

## Collaborative Protocol

- **Never overwrite existing helpers** — they may contain hand-written
  customisations. Only generate new files that don't exist yet
- **Generated code is a starting point** — the generated factory functions use
  plain-object patterns for simplicity; adapt to the actual type definitions
  once the code exists
- **Helpers should reflect the GDD** — bounds and constants in helpers should
  trace to GDD Formulas sections, not invented values
- **Ask before writing** — always confirm before creating files in `tests/`

## Next Steps

- Run `/test-setup` if the test framework has not been scaffolded yet.
- Use `/dev-story` to implement stories — helpers reduce boilerplate in new test files.
- Run `/skill-test` to validate other skills that may need helper coverage.
