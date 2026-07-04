---
name: setup-engine
description: "Confirm the Node.js runtime and select the server stack (transport, API framework, durable + hot datastore, DB access layer, validation). Pins versions in CLAUDE.md, detects knowledge gaps, and populates docs/engine-reference/nodejs/ via WebSearch when a chosen library is beyond the LLM's training data."
argument-hint: "[stack summary] | refresh | upgrade [layer] [old-version] [new-version] | no args for guided selection"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, WebSearch, WebFetch, Task, AskUserQuestion
model: sonnet
---

When this skill is invoked:

## 1. Parse Arguments

Four modes:

- **Full spec**: `/setup-engine fastify + colyseus + postgres + drizzle + zod` — stack layers provided inline
- **Partial spec**: `/setup-engine fastify` — one or more layers provided, the rest resolved in guided mode
- **No args**: `/setup-engine` — fully guided mode (confirm runtime + pick every stack layer)
- **Refresh**: `/setup-engine refresh` — update reference docs for the current stack (see Section 10)
- **Upgrade**: `/setup-engine upgrade [layer] [old-version] [new-version]` — migrate one runtime or library to a new version (see Section 11)

The runtime itself is fixed by project decision: **Node.js 24 LTS + TypeScript (strict), server-side only.** This skill confirms that runtime and selects the libraries that sit on top of it. Choosing a different runtime (Bun, Deno) is out of scope here and requires a `technical-director` architecture decision first.

---

## 2. Guided Mode (No Arguments)

If the stack is not fully specified, run an interactive stack selection process.

### Confirm the runtime
- The project is pinned to **Node.js 24 LTS + TypeScript strict, server-authoritative**. Confirm this with the user via `AskUserQuestion`:
  - Prompt: "This project runs on Node.js 24 LTS + TypeScript (strict), server-side only. Confirm the runtime?"
  - Options: `Confirm — Node.js 24 LTS + TS strict` / `I need a different runtime (requires an ADR)`
  - If they pick the second option → stop and route them: "Switching runtimes (Bun/Deno) is an architecture decision. Run `/architecture-decision` with the `technical-director` first, then re-run `/setup-engine`."

### Check for existing game-server concept
- Read `design/gdd/game-concept.md` if it exists — extract genre, multiplayer model (realtime vs turn-based vs async), expected concurrency, persistence needs, and any stack hints from `/brainstorm`.
- If no concept exists, inform the user:
  > "No game-server concept found. Consider running `/brainstorm` first to define the server systems you want to build (rules, economy, matchmaking, progression, multiplayer model) — it will surface the stack requirements. Or tell me about your game server and I can help you pick the stack."

### Pick each stack layer

Walk through the layers below. For each, present the honest tradeoffs, recommend a default given the concept, and let the user decide. Use `AskUserQuestion` per layer (or bundle related layers into a multi-tab question). Never force a verdict — always end with the user choosing.

**Layer 1 — Transport (realtime)** — how clients connect and exchange state:
- **ws** — minimal, fast raw WebSocket library. You own the protocol, rooms, and serialization. Best when you want full control and a lean dependency.
- **uWebSockets.js** — highest throughput WebSocket/HTTP server, C++ core. Best for high connection counts and tight per-message latency. Steeper API, fewer guardrails.
- **socket.io** — batteries-included (rooms, acknowledgements, reconnection, fallbacks). Heavier wire protocol. Best for rapid development and browser clients that need reconnection semantics for free.
- **Colyseus** — authoritative multiplayer framework: rooms, state sync (schema-based delta encoding), matchmaking hooks, client SDKs. Best for room-based authoritative games where you want the state-sync layer solved. Opinionated.
- Rule of thumb: room-based authoritative game with state sync → Colyseus; maximum raw throughput → uWebSockets.js; full control / custom protocol → ws; fastest to a working browser demo → socket.io. If the game is HTTP/turn-based only, transport may be "none — API framework handles it."

**Layer 2 — HTTP/API framework** — REST/RPC endpoints for auth, matchmaking, profile, store, admin:
- **Fastify** — high throughput, schema-based validation and serialization, strong plugin ecosystem, first-class TypeScript. Recommended default.
- **Express** — ubiquitous, huge ecosystem, simplest mental model. Lower throughput, less type-safe, minimal built-in validation.
- **Hono** — ultralight, edge-friendly, excellent TS ergonomics. Great for lean APIs and edge deployment; smaller ecosystem than Fastify/Express.
- **gRPC** — typed contract-first RPC, efficient binary protocol, bi-directional streaming. Best for service-to-service and typed client contracts; heavier tooling, not browser-native without a proxy.

**Layer 3 — Durable datastore** — accounts, progression, economy ledger, match history, anything that must survive a restart:
- **PostgreSQL** — relational, transactional, strong integrity guarantees, JSONB for semi-structured data. Recommended default for an authoritative economy/ledger.
- **MySQL/MariaDB** — relational alternative; pick when the team has existing MySQL operational experience.
- Note: an authoritative economy ledger needs ACID transactions — favor a relational store for it regardless of what else is used.

**Layer 4 — Hot datastore** — sessions, matchmaking queues, presence, per-tick/ephemeral state, pub/sub between server instances:
- **Redis** — in-memory data structures, pub/sub, streams, TTL keys, Lua scripting. Recommended default for queues, sessions, and cross-instance messaging.
- **KeyDB** — multi-threaded Redis-compatible fork; pick for higher single-node throughput with the same API.
- May be "none" for a single-instance prototype, but flag that horizontal scaling later will require one.

**Layer 5 — DB access (query builder / ORM)** — type-safe queries and migrations against the durable store:
- **Drizzle** — thin, SQL-first, fully typed schema and queries, lightweight migrations. Recommended when you want to stay close to SQL with strong types.
- **Prisma** — schema DSL, generated client, mature migration tooling, great DX. Heavier runtime; excellent for teams that want a guided modeling layer.
- **Kysely** — pure type-safe query builder, no schema DSL, minimal magic. Best when you want a query builder and manage migrations separately.

**Layer 6 — Validation** — validate every external boundary (client messages, HTTP bodies, config):
- **zod** — de-facto standard, rich ecosystem, great inference, integrates with Fastify/tRPC. Recommended default.
- **valibot** — modular, smaller bundle, tree-shakeable. Pick when payload/runtime size matters.

**Layer 7 — Process/runtime management** (light touch — confirm, don't over-specify):
- Ask whether deployment is via **PM2**, **systemd**, or a **container orchestrator** (Docker/Kubernetes). Record it; it informs graceful-shutdown and clustering guidance later.

### Produce a recommendation

Do NOT eliminate options mechanically. Reason through the concept's needs (multiplayer model, concurrency target, persistence, economy authority) against the tradeoffs above, then present a recommended stack with honest reasoning. Always end with the user confirming or adjusting.

**Recommendation format:**
1. Show a stack table: one row per layer, with the recommended choice and a one-line reason tied to this concept.
2. Name the strongest alternative per layer and when to pick it instead.
3. Explicitly state: "This is a starting point, not a lock-in — libraries can be swapped, though transport and datastore choices are the most expensive to change later."
4. Use `AskUserQuestion` to confirm the full stack:
   - Options: `Accept this stack (Recommended)` / `Adjust a layer` / `Explore a tradeoff further` / `Type something`

**If the user picks "Adjust a layer" or "Explore a tradeoff further":**
Use `AskUserQuestion` with concept-specific deep-dive topics generated from the actual concept (e.g., "Colyseus vs ws for [game]'s room model", "does the economy ledger need Postgres or is Redis enough?", "Drizzle vs Prisma for this schema complexity"). Answer each in depth, then return to the stack-confirmation question.

---

## 3. Look Up Current Versions

Once the stack is chosen:

- If versions were provided, use them.
- Otherwise use WebSearch to find the latest stable release of each chosen piece:
  - `"Node.js 24 LTS latest release"`
  - `"[library] latest stable version [current year]"` for each chosen library
  - Confirm with the user: "Latest stable versions are Node [x], Fastify [y], Colyseus [z]… — pin these?"

---

## 4. Update CLAUDE.md Technology Stack

Read `CLAUDE.md` and show the user the proposed Technology Stack changes.
Ask: "May I write these stack settings to `CLAUDE.md`?"

Wait for confirmation before making any edits.

Update the Technology Stack section, replacing the `[CHOOSE]` / `[SPECIFY]` placeholders with the actual values. Use this template (fill each `[…]` from the choices above):

```markdown
- **Runtime**: Node.js 24 LTS
- **Language**: TypeScript (strict)
- **Transport**: [ws / uWebSockets.js / socket.io / Colyseus / none]
- **API Framework**: [Fastify / Express / Hono / gRPC]
- **Durable Datastore**: [PostgreSQL / MySQL]
- **Hot Datastore**: [Redis / KeyDB / none]
- **DB Access**: [Drizzle / Prisma / Kysely]
- **Validation**: [zod / valibot]
- **Version Control**: Git with trunk-based development
- **Build System**: tsc / [tsx | esbuild | swc] for dev, [tsc | esbuild] for prod
- **Process Management**: [PM2 / systemd / container orchestrator]
```

If the CLAUDE.md still contains the old engine placeholders (e.g., `[CHOOSE: Godot / Unity / Unreal Engine 5]`), replace the whole block with the server stack above.

---

## 5. Populate Technical Preferences

After updating CLAUDE.md, create or update `.claude/docs/technical-preferences.md` with
stack-appropriate defaults. Read the existing template first, then fill in:

### Engine & Language Section
Fill from the runtime + stack choices in step 4. Write:
- **Runtime**: Node.js 24 LTS
- **Language**: TypeScript (strict — `strict: true`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` recommended)
- **Transport / Datastore / DB Access / Validation**: from the chosen stack

### Naming Conventions (TypeScript defaults)

- Classes / types / interfaces / enums: PascalCase (e.g., `MatchSession`, `LedgerEntry`)
- Variables / functions / methods: camelCase (e.g., `enqueuePlayer()`, `applyTick`)
- Constants: UPPER_SNAKE_CASE (e.g., `MAX_PLAYERS_PER_ROOM`)
- Files: kebab-case matching the primary export (e.g., `match-session.ts`, `economy-ledger.ts`)
- Test files: `[system]-[feature].test.ts` (e.g., `matchmaking-queue.test.ts`)
- Interfaces: no `I` prefix — use plain PascalCase; prefer `type` for unions, `interface` for object contracts
- Async: functions returning a promise are `async` and suffixed by intent, not `Async`

### Transport & Clients Section

Populate the `## Input & Platform` section (reframe it as **transport, clients, and protocol** for a server project) using the concept and the transport choice. Capture:
- **Target Clients**: which client platforms connect (e.g., web/browser, native game client, mobile) — informs serialization and reconnection needs
- **Transport Protocol**: TCP WebSocket (default), UDP/WebRTC layer (only if real-time twitch latency demands it), HTTP/REST for non-realtime flows
- **Server Authority**: state that the server is authoritative — clients send intents, the server validates and resolves
- **Message Format**: JSON (default), or binary (schema/delta encoding via Colyseus, protobuf, or msgpack) for high-frequency state
- **Session Model**: connection lifecycle, reconnection window, and whether sessions are sticky per instance

Present the derived values and ask the user to confirm or adjust before writing.

Example filled section:
```markdown
## Transport & Clients
- **Target Clients**: Web (browser), native desktop client
- **Transport Protocol**: TCP WebSocket for realtime session; HTTP/REST for auth, matchmaking, store
- **Server Authority**: Authoritative — clients send intents only; server validates and resolves every action
- **Message Format**: Binary schema/delta (Colyseus) for in-session state; JSON for REST
- **Session Model**: Sticky per room instance; 30s reconnection window backed by Redis presence
```

### Remaining Sections
- **Performance Budgets**: Use `AskUserQuestion`:
  - Prompt: "Should I set default server performance budgets now, or leave them for later?"
  - Options: `[A] Set server defaults now (e.g., simulation tick rate, p99 message-handling latency, max concurrent connections/instance, memory ceiling)` / `[B] Leave as [TO BE CONFIGURED] — I'll set these when I know my load target`
  - If [A]: populate with sensible server defaults (e.g., 20 Hz authoritative tick, p99 < 50 ms message handling, target concurrent connections per instance, heap ceiling). If [B]: leave as placeholder.
- **Testing**: Suggest a TypeScript test framework (Vitest recommended; Jest or `node:test` as alternatives) plus a load-testing tool for realtime (e.g., artillery, k6, or a custom socket harness) — ask before adding.
- **Forbidden Patterns**: Leave as placeholder — do NOT pre-populate.
- **Allowed Libraries**: Record only the libraries actually chosen in this session (transport, API framework, DB access, validation, driver packages). Do NOT add speculative dependencies.

> **Guardrail**: Never add speculative dependencies to Allowed Libraries. For example, do NOT add a payments SDK or an anti-cheat service unless that integration is actively beginning in this session. Post-launch integrations are added when that work begins, not during stack setup.

### Backend Specialists Routing

Also populate the `## Engine Specialists` section in `technical-preferences.md` with the routing for the chosen stack. This project has four backend specialists plus surviving programmer agents:

```markdown
## Backend Specialists
- **Primary**: nodejs-specialist (Node.js runtime, TypeScript, module/process architecture, performance)
- **Realtime Specialist**: api-specialist (transport, rooms, state sync, tick loop, netcode — [chosen transport])
- **Database Specialist**: database-specialist (schema, migrations, transactions, indexing — [chosen durable + hot store, chosen DB access])
- **API Specialist**: api-specialist (HTTP/RPC endpoints, auth, request validation, rate limiting — [chosen API framework])
- **Routing Notes**: Invoke primary for runtime architecture, TypeScript idioms, and cross-cutting review. Invoke realtime specialist for anything touching the transport, session tick, or state replication. Invoke database specialist for schema, queries, migrations, and the economy ledger. Invoke API specialist for endpoint design, auth, and boundary validation.

### Surviving Programmer Agents
- **nodejs-specialist**: core runtime services (server bootstrap, module loading, scheduling, resource pooling)
- **gameplay-programmer**: server-side game logic (rules, economy, progression, session simulation)
- **gameplay-programmer**: server AI (bots, matchmaking heuristics, NPC decision logic)
- **api-specialist**: server-authoritative net architecture (replication strategy, lag compensation, anti-cheat boundaries)
- **nodejs-specialist**: internal tooling (admin consoles, load harnesses, data pipelines)

### File / Concern Routing

| File / Concern | Specialist to Spawn |
|----------------|---------------------|
| Runtime/service code (`*.ts` core, bootstrap, scheduling) | nodejs-specialist |
| Transport, room, tick, replication code | api-specialist |
| Schema, migrations, queries, ledger (`*.sql`, migration files, ORM schema) | database-specialist |
| HTTP/RPC handlers, auth, validation schemas | api-specialist |
| Server game logic (rules, economy, progression) | gameplay-programmer |
| Server AI / bots / matchmaking heuristics | gameplay-programmer |
| Net architecture / anti-cheat boundaries | api-specialist |
| General architecture review | nodejs-specialist |
```

### Collaborative Step
Present the filled-in preferences to the user:
> "Here are the default technical preferences for the Node.js server stack ([transport] / [API framework] / [datastore] / [DB access] / [validation]). Want to customize any of these, or shall I save the defaults?"

Wait for approval before writing the file.

---

## 6. Determine Knowledge Gap

Check whether the chosen runtime/library versions are likely beyond the LLM's training data.

**Known approximate coverage** (update this as models change):
- LLM knowledge cutoff: **January 2026**
- Node.js: training data covers the LTS lines through the cutoff well; Node 24 LTS is at/near the edge
- Libraries: realtime frameworks (Colyseus, socket.io, ws, uWebSockets.js), DB access layers (Prisma, Drizzle, Kysely), and validation libs (zod, valibot) ship breaking changes frequently — a version released after the cutoff is HIGH RISK regardless of how mature the library is

For each chosen piece, compare its pinned version's release date against the cutoff:

- **Within training data** → `LOW RISK` — reference docs optional but recommended
- **Near the edge** → `MEDIUM RISK` — reference docs recommended
- **Beyond training data** → `HIGH RISK` — reference docs required

Inform the user which category each layer is in and why. Realtime and ORM layers are the most likely to be HIGH RISK.

---

## 7. Populate Runtime Reference Docs

The reference lives under `docs/engine-reference/nodejs/`. A skeleton already exists (`VERSION.md`, `breaking-changes.md`, `deprecated-apis.md`, `current-best-practices.md`, `modules/`). Update it — do not blindly overwrite.

### Always: update VERSION.md

Fill in the pinned versions and the stack selection table in `docs/engine-reference/nodejs/VERSION.md`:

- `Runtime` → Node.js 24 LTS (confirmed)
- `Language` → TypeScript [version]
- `Package Manager` → the chosen manager (pnpm / npm / yarn)
- `Project Pinned` / `Last Docs Verified` → today's date
- Fill the **Stack Selection** table with every chosen library and its pinned version
- Pin each library's changelog URL under **Verified Sources**

### If any layer is MEDIUM or HIGH RISK:

Populate the full reference set by searching the web:

1. **Search** for each high-risk library:
   - `"[library] [version] breaking changes"`
   - `"[library] [version] changelog"`
   - `"[library] migration guide [old] to [new]"`
   - `"Node.js 24 breaking changes"` / `"Node.js 24 new features"`

2. **Fetch and extract** from official docs and changelogs:
   - Breaking changes since the training cutoff
   - Deprecated APIs with replacements
   - New features / recommended patterns

Ask: "May I update the runtime reference docs under `docs/engine-reference/nodejs/`?"

Wait for confirmation before writing any files.

3. **Update each reference file** with real data:
   - `VERSION.md` — pins + knowledge-gap analysis (above)
   - `breaking-changes.md` — version-by-version breaking changes for Node and each chosen library
   - `deprecated-apis.md` — "Don't use X → Use Y" tables
   - `current-best-practices.md` — new practices since the training cutoff
   - `modules/` — per-concern references. The skeleton already has `realtime.md`, `matchmaking.md`, `persistence.md`, `api.md`; update the ones relevant to the chosen stack. Only expand a module where significant changes exist — don't pad empty files.

Every file must have a "Last verified: [date]" header.

---

## 8. Update CLAUDE.md Import

The `@` import under "Engine Version Reference" should already point to the Node.js reference. Verify it:

```markdown
## Engine Version Reference

@docs/engine-reference/nodejs/VERSION.md
```

If it points anywhere else (e.g., a leftover `godot` path), ask: "May I update the `@` import in `CLAUDE.md` to point to `docs/engine-reference/nodejs/VERSION.md`?" then update after confirmation.

---

## 9. Update Agent Instructions

Ask: "May I add a Version Awareness section to the backend specialist agent files?" before making any edits.

For the four backend specialists (`nodejs-specialist`, `api-specialist`, `database-specialist`, `api-specialist`), verify each has a "Version Awareness" section. If not, add one.

The section should instruct the agent to:
1. Read `docs/engine-reference/nodejs/VERSION.md`
2. Check deprecated APIs before suggesting code
3. Check breaking changes for relevant version transitions (Node and the specialist's owned libraries)
4. Use WebSearch to verify uncertain library APIs

---

## 10. Refresh Subcommand

If invoked as `/setup-engine refresh`:

1. Read `docs/engine-reference/nodejs/VERSION.md` to get the current runtime, stack, and pinned versions.
2. Use WebSearch to check for:
   - New Node.js 24.x patch/minor releases
   - New releases of each chosen library and their changelogs
   - Newly deprecated APIs
3. Update all reference docs with new findings.
4. Update "Last verified" dates on all modified files.
5. Report what changed.

---

## 11. Upgrade Subcommand

If invoked as `/setup-engine upgrade [layer] [old-version] [new-version]`:

`[layer]` is `node` or a library name (e.g., `colyseus`, `drizzle`, `fastify`).

### Step 1 — Read Current Version State

Read `docs/engine-reference/nodejs/VERSION.md` to confirm the pinned version of the target layer, its risk level, and any changelog URL already recorded. If `old-version` was not provided, use the pinned version from this file.

### Step 2 — Fetch Migration/Changelog

Use WebSearch and WebFetch to locate the official changelog/migration notes between `old-version` and `new-version`:

- Search: `"[layer] [old-version] to [new-version] migration guide"`
- Search: `"[layer] [new-version] breaking changes changelog"`
- Fetch the changelog URL from VERSION.md if recorded, or the URL found via search.

Extract: renamed/removed APIs, changed defaults, behavior changes, and any "must migrate" items.

### Step 3 — Pre-Upgrade Audit

Scan `src/` for code using APIs known to be deprecated or changed in the target version:

- Use Grep for the deprecated API names / import paths extracted from the changelog (e.g., old function names, removed exports, renamed options).
- List each matching file with the specific API reference found.

Present the audit results as a table:

```
Pre-Upgrade Audit: [layer] [old-version] → [new-version]
========================================================

Files requiring changes:
  File                              | Deprecated API Found       | Effort
  --------------------------------- | -------------------------- | ------
  src/net/room-session.ts           | old_export_name            | Low
  src/db/ledger-repository.ts       | removed_query_option       | Medium

Breaking changes to watch for:
  - [change description from changelog]
  - [change description from changelog]

Recommended migration order (dependency-sorted):
  1. [module with fewest dependents first]
  2. [next module]
  ...
```

If no deprecated APIs are found in `src/`, report: "No deprecated API usage found in src/ — upgrade may be low-risk."

### Step 4 — Confirm Before Updating

Ask the user before making any changes:

> "Pre-upgrade audit complete. Found [N] files using deprecated APIs.
> Proceed with upgrading VERSION.md to [layer] [new-version]?
> (This updates the pinned version and adds migration notes — it does NOT change any source files. Source migration is done manually or via stories.)"

Wait for explicit confirmation before continuing.

### Step 5 — Update VERSION.md

After confirmation:

1. Update `docs/engine-reference/nodejs/VERSION.md`:
   - The target layer's pinned version → `[new-version]`
   - `Project Pinned` → today's date
   - `Last Docs Verified` → today's date
   - Re-evaluate and update the `Risk Level` if the new version falls beyond the LLM knowledge cutoff
   - Add a `## Migration Notes — [layer] [old-version] → [new-version]` section: changelog URL, key breaking changes, deprecated APIs found in this project, and the recommended migration order from the audit

2. If `breaking-changes.md` or `deprecated-apis.md` exist, append the new version's changes to them.

### Step 6 — Post-Upgrade Reminder

After updating VERSION.md, output:

```
VERSION.md updated: [layer] [old-version] → [new-version]

Next steps:
1. Migrate deprecated API usages in the [N] files listed above
2. Run /setup-engine refresh after installing the new version to catch any newly deprecated APIs
3. Run /architecture-review — the upgrade may invalidate ADRs that reference specific runtime or library capabilities
4. If any ADRs are invalidated, run /propagate-design-change to update downstream stories
```

---

## 12. Output Summary

After setup is complete, output:

```
Server Stack Setup Complete
===========================
Runtime:         Node.js 24 LTS + TypeScript (strict)
Transport:       [choice + version]
API Framework:   [choice + version]
Durable Store:   [choice + version]
Hot Store:       [choice + version]
DB Access:       [choice + version]
Validation:      [choice + version]
Knowledge Risk:  [per-layer LOW/MEDIUM/HIGH]
Reference Docs:  [created/updated/skipped]
CLAUDE.md:       [updated]
Tech Prefs:      [created/updated]
Agent Config:    [verified]

Next Steps:
1. Review docs/engine-reference/nodejs/VERSION.md
2. [If from /brainstorm] Run /map-systems to decompose your concept into server systems
3. [If from /brainstorm] Run /design-system to author per-system GDDs (guided, section-by-section)
4. [If from /brainstorm] Run /prototype [core-system] to validate the core loop/netcode/economy before writing GDDs
5. [If fresh start] Run /brainstorm to define your game-server concept
6. Create your first milestone: /sprint-plan new
```

---

Verdict: **COMPLETE** — server stack configured and reference docs populated.

## Guardrails

- NEVER guess a library version — always verify via WebSearch or user confirmation
- NEVER overwrite existing reference docs without asking — append or update
- The runtime is fixed at Node.js 24 LTS + TypeScript strict; switching runtimes requires a `technical-director` ADR before this skill runs
- Always show the user what you're about to change before making CLAUDE.md edits
- If WebSearch returns ambiguous results, show the user and let them decide
- Treat realtime and DB-access libraries as HIGH RISK for API drift even when mature — always pin the changelog URL and cross-reference before suggesting their APIs
- Only record libraries actually chosen this session in Allowed Libraries — never speculative dependencies

---

## Appendix A — Stack Library Tradeoff Reference

Condensed decision reference for each layer, for use when the user asks to explore a tradeoff (Section 2). Match the recommendation to the concept's multiplayer model, concurrency target, and persistence authority.

### A1. Transport
| Choice | Pick when | Cost |
|--------|-----------|------|
| ws | Full control, custom protocol, lean deps | You build rooms/sync/reconnection yourself |
| uWebSockets.js | Max throughput, high connection counts | Lower-level API, fewer guardrails |
| socket.io | Fastest to a working browser client, free reconnection | Heavier wire protocol, lower ceiling |
| Colyseus | Room-based authoritative game with state sync + matchmaking | Opinionated; you adopt its room/schema model |

### A2. API Framework
| Choice | Pick when | Cost |
|--------|-----------|------|
| Fastify | Throughput + schema validation + TS (default) | Slightly more setup than Express |
| Express | Ubiquity, simplest model, huge ecosystem | Lower throughput, weak typing/validation |
| Hono | Ultralight, edge deploy, great TS DX | Smaller ecosystem |
| gRPC | Typed service-to-service contracts, streaming | Heavier tooling, not browser-native |

### A3. Durable Datastore
| Choice | Pick when | Cost |
|--------|-----------|------|
| PostgreSQL | Authoritative economy/ledger, ACID, JSONB (default) | Operational overhead vs a KV store |
| MySQL/MariaDB | Existing team operational experience | Fewer advanced features than Postgres |

### A4. Hot Datastore
| Choice | Pick when | Cost |
|--------|-----------|------|
| Redis | Queues, sessions, pub/sub, TTL (default) | Another service to operate |
| KeyDB | Higher single-node throughput, Redis-compatible | Smaller community than Redis |

### A5. DB Access
| Choice | Pick when | Cost |
|--------|-----------|------|
| Drizzle | SQL-first, thin, fully typed (default) | Less hand-holding than Prisma |
| Prisma | Guided modeling, mature migrations, best DX | Heavier runtime, generated client |
| Kysely | Pure typed query builder, minimal magic | You manage migrations separately |

### A6. Validation
| Choice | Pick when | Cost |
|--------|-----------|------|
| zod | De-facto standard, rich ecosystem (default) | Larger bundle than valibot |
| valibot | Small bundle, tree-shakeable | Smaller ecosystem |

Validate every external boundary — client messages, HTTP bodies, and config — with the chosen library. Never trust client input; the server is authoritative.
