# Game Server Studio (Server Edition) -- Complete Workflow Guide

> **How to go from zero to a shipped game server using the Agent Architecture.**
>
> This guide walks you through every phase of game-server backend development
> using the 24-agent system, 61 slash commands, and 12 automated hooks. It
> assumes you have Claude Code installed and are working from the project root.
>
> The stack is **Node.js 24 LTS + TypeScript (strict), server-side only**. The
> server is authoritative — there is no client, art, audio, narrative, or UI
> pipeline in this repo.
>
> The pipeline has 7 phases. Each phase has a formal gate (`/gate-check`)
> that must pass before you advance. The authoritative phase sequence is
> defined in `.claude/docs/workflow-catalog.yaml` and read by `/help`.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Phase 1: Concept](#phase-1-concept)
3. [Phase 2: Systems Design](#phase-2-systems-design)
4. [Phase 3: Technical Setup](#phase-3-technical-setup)
5. [Phase 4: Pre-Production](#phase-4-pre-production)
6. [Phase 5: Production](#phase-5-production)
7. [Phase 6: Polish](#phase-6-polish)
8. [Phase 7: Release](#phase-7-release)
9. [Cross-Cutting Concerns](#cross-cutting-concerns)
10. [Appendix A: Agent Quick-Reference](#appendix-a-agent-quick-reference)
11. [Appendix B: Slash Command Quick-Reference](#appendix-b-slash-command-quick-reference)
12. [Appendix C: Common Workflows](#appendix-c-common-workflows)

---

## Quick Start

### What You Need

Before you start, make sure you have:

- **Claude Code** installed and working
- **Node.js 24 LTS** and your package manager (pnpm/npm/yarn)
- **Git** with Git Bash (Windows) or standard terminal (Mac/Linux)
- **jq** (optional but recommended -- hooks fall back to `grep` if missing)
- **Python 3** (optional -- some hooks use it for JSON validation)

### Step 1: Clone and Open

```bash
git clone <repo-url> my-game-server
cd my-game-server
```

### Step 2: Run /start

If this is your first session:

```
/start
```

This guided onboarding asks where you are and routes you to the right phase:

- **Path A** -- No idea yet: routes to `/brainstorm`
- **Path B** -- Vague idea: routes to `/brainstorm` with seed
- **Path C** -- Clear concept: routes to `/setup-engine` and `/map-systems`
- **Path D1** -- Existing project, few artifacts: normal flow
- **Path D2** -- Existing project, GDDs/ADRs exist: runs `/project-stage-detect`
  then `/adopt` for brownfield migration

### Step 3: Verify Hooks Are Working

Start a new Claude Code session. You should see output from the
`session-start.sh` hook:

```
=== Game Server Studio -- Session Context ===
Branch: main
Recent commits:
  abc1234 Initial commit
===================================
```

If you see this, hooks are working. If not, check `.claude/settings.json` to
make sure the hook paths are correct for your OS.

### Step 4: Ask for Help Anytime

At any point, run:

```
/help
```

This reads your current phase from `production/stage.txt`, checks which
artifacts exist, and tells you exactly what to do next. It distinguishes
between REQUIRED next steps and OPTIONAL opportunities.

### Step 5: Create Your Directory Structure

Directories are created as needed. The system expects this server-side layout:

```
src/                  # Server source code
  core/               # Core runtime services / process lifecycle
  net/                # Server-authoritative networking & transport
  api/                # HTTP / RPC API surface
  game/               # Server-side game logic and simulation
  ai/                 # Server AI (bots, NPC decisioning)
  matchmaking/        # Matchmaking, lobbies, session management
  persistence/        # Data access, repositories, migrations
  tools/              # Dev tools and pipeline automation
config/               # Data-driven tuning (balance, economy, tick rates)
design/               # Design documents
  gdd/                # Server system design documents
  balance/            # Balance data and progression curves
docs/                 # Technical documentation
  architecture/       # Architecture Decision Records
  api/                # API / wire-protocol documentation
  engine-reference/   # Version-pinned Node.js + stack API snapshots
  postmortems/        # Post-mortems
tests/                # Test suites (unit, integration, load, soak)
prototypes/           # Throwaway prototypes
production/           # Sprint plans, milestones, releases
  sprints/
  milestones/
  releases/
  epics/              # Epic and story files (from /create-epics + /create-stories)
  session-state/      # Ephemeral session state (gitignored)
  session-logs/       # Session audit trail (gitignored)
```

> **Tip:** You do not need all of these on day one. Create directories as you
> reach the phase that needs them. The important thing is to follow this
> structure when you do create them, because the **rules system** enforces
> standards based on file paths. Code in `src/game/` gets game-logic rules,
> code in `src/ai/` gets AI rules, code in `src/net/` gets netcode rules, and
> so on.

---

## Phase 1: Concept

### What Happens in This Phase

You go from "no idea" or "vague idea" to a structured game concept document
with defined pillars and a player journey. This is where you figure out
**what** game the server powers and **why** — the game loop, the multiplayer
model, and the server's authoritative responsibilities.

### Phase 1 Pipeline

```
/brainstorm  -->  game-concept.md  -->  /design-review  -->  /setup-engine
     |                                        |                    |
     v                                        v                    v
  10 concepts     Concept doc with       Validation          Node.js stack pinned
  MDA analysis    pillars, MDA,          of concept          in technical-preferences.md
  Player motiv.   core loop, USP         document            (transport, API, datastore, ORM)
                                                                   |
                                                                   v
                                                             /prototype
                                                       (concept prototype — 1-3 days)
                                                        PROCEED ↓     PIVOT → /brainstorm
                                                                   |
                                                                   v (PROCEED)
                                                             /map-systems
                                                                   |
                                                                   v
                                                            systems-index.md
                                                            (all server systems, deps,
                                                             priority tiers)
```

### Step 1.1: Brainstorm With /brainstorm

This is your starting point. Run the brainstorm skill:

```
/brainstorm
```

Or with a genre hint:

```
/brainstorm competitive online arena
```

**What happens:** The brainstorm skill guides you through a collaborative 6-phase
ideation process using professional studio techniques:

1. Asks about your interests, themes, and constraints
2. Generates 10 concept seeds with MDA (Mechanics, Dynamics, Aesthetics) analysis
3. You pick 2-3 favorites for deep analysis
4. Performs player motivation mapping and audience targeting
5. You choose the winning concept
6. Formalizes it into `design/gdd/game-concept.md`

The concept document includes:

- Elevator pitch (one sentence)
- Core fantasy (what the player imagines themselves doing)
- MDA breakdown
- Target audience (Bartle types, demographics)
- Core loop diagram
- Unique selling proposition
- Comparable titles and differentiation
- Game pillars (3-5 non-negotiable design values)
- Anti-pillars (things the game intentionally avoids)
- Multiplayer/authority framing (what the server owns vs. what clients request)

### Step 1.2: Review the Concept (Optional but Recommended)

```
/design-review design/gdd/game-concept.md
```

Validates structure and completeness before you proceed.

### Step 1.3: Choose Your Runtime & Server Stack

```
/setup-engine
```

**What /setup-engine does:**

- Confirms the **Node.js 24 LTS + TypeScript (strict)** runtime and selects the
  server stack: transport/realtime library, HTTP/API framework, durable + hot
  datastores, DB access layer (ORM/query builder), and validation library
- Populates `.claude/docs/technical-preferences.md` with naming conventions,
  performance budgets (throughput, tick rate, latency), and stack defaults
- Detects knowledge gaps (a chosen library newer than the LLM training data) and
  advises cross-referencing `docs/engine-reference/nodejs/`
- Creates version-pinned reference docs in `docs/engine-reference/nodejs/`

**Why this matters:** Once you pin the stack, the system knows which specialist
agents to route to. The Node.js runtime experts —
`nodejs-specialist`, `api-specialist`, `database-specialist`, and
`api-specialist` — become your go-to authorities for their layers.

### Step 1.4: Decompose Your Concept Into Systems

Before writing individual GDDs, enumerate all the server systems your game needs:

```
/map-systems
```

This creates `design/gdd/systems-index.md` -- a master tracking document that:

- Lists every server system your game needs (matchmaking, simulation, economy,
  persistence, anti-cheat, etc.)
- Maps dependencies between systems
- Assigns priority tiers (MVP, Vertical Slice, Alpha, Full Vision)
- Determines design order (Foundation > Core > Feature > Integration > Polish)

This step is **required** before proceeding to Phase 2. Research from 155 game
postmortems confirms that skipping systems enumeration costs 5-10x more in
production.

### Phase 1 Gate

```
/gate-check concept
```

**Requirements to pass:**

- Runtime and stack configured in `technical-preferences.md`
- `design/gdd/game-concept.md` exists with pillars
- `design/gdd/systems-index.md` exists with dependency ordering

**Verdict:** PASS / CONCERNS / FAIL. CONCERNS is passable with acknowledged
risks. FAIL blocks advancement.

---

## Phase 2: Systems Design

### What Happens in This Phase

You create all the design documents that define how the server works. Nothing
gets coded yet -- this is pure design. Each system identified in the systems
index gets its own GDD, authored section by section, reviewed individually,
and then all GDDs are cross-checked for consistency.

### Phase 2 Pipeline

```
/map-systems next  -->  /design-system  -->  /design-review
       |                     |                     |
       v                     v                     v
  Picks next system    Section-by-section     Validates 8
  from systems-index   GDD authoring          required sections
                       (incremental writes)   APPROVED/NEEDS REVISION
       |
       |  (repeat for each MVP system)
       v
/review-all-gdds
       |
       v
  Cross-GDD consistency + design theory review
  PASS / CONCERNS / FAIL
```

### Step 2.1: Author System GDDs

Design each system in dependency order using the guided workflow:

```
/map-systems next
```

This picks the highest-priority undesigned system and hands off to
`/design-system`, which guides you through creating its GDD section by section.

You can also design a specific system directly:

```
/design-system combat-system
```

**What /design-system does:**

1. Reads your game concept, systems index, and any upstream/downstream GDDs
2. Runs a Technical Feasibility Pre-Check (domain mapping + feasibility brief)
3. Walks you through each of the 8 required GDD sections one at a time
4. Each section follows: Context > Questions > Options > Decision > Draft > Approval > Write
5. Each section is written to file immediately after approval (survives crashes)
6. Flags conflicts with existing approved GDDs
7. Routes to specialist agents per category (game-designer for math,
   game-designer for economy, api-specialist for authority/replication
   concerns, database-specialist for persistence-heavy systems)

**The 8 required GDD sections:**

| # | Section | What Goes Here |
|---|---------|---------------|
| 1 | **Overview** | One-paragraph summary of the system |
| 2 | **Player Fantasy** | What the player experiences when this system runs |
| 3 | **Detailed Rules** | Unambiguous mechanical rules the server enforces |
| 4 | **Formulas** | Every calculation, with variable definitions and ranges |
| 5 | **Edge Cases** | What happens in weird situations? Explicitly resolved. |
| 6 | **Dependencies** | What other systems this connects to (bidirectional) |
| 7 | **Tuning Knobs** | Which values live in `config/` and can be safely changed |
| 8 | **Acceptance Criteria** | How do you test that this works? Specific, measurable. |

Plus an **Authority & Timing** section: authority model (who owns state), tick
rate / update cadence, latency and reconciliation budget, determinism
requirements, and persistence boundaries.

### Step 2.2: Review Each GDD

Before the next system starts, validate the current one:

```
/design-review design/gdd/combat-system.md
```

Checks all 8 sections for completeness, formula clarity, edge case resolution,
bidirectional dependencies, and testable acceptance criteria.

**Verdict:** APPROVED / NEEDS REVISION / MAJOR REVISION. Only APPROVED GDDs
should proceed.

### Step 2.3: Small Changes Without Full GDDs

For tuning changes, small additions, or tweaks that do not warrant a full GDD:

```
/quick-design "add 10% damage bonus for flanking attacks"
```

This creates a lightweight spec in `design/quick-specs/` instead of a full
8-section GDD. Use it for tuning, number changes, and small additions.

### Step 2.4: Cross-GDD Consistency Review

After all MVP system GDDs are approved individually:

```
/review-all-gdds
```

This reads ALL GDDs simultaneously and runs two analysis phases:

**Phase 1 -- Cross-GDD Consistency:**
- Dependency bidirectionality (A references B, does B reference A?)
- Rule contradictions between systems
- Stale references to renamed or removed systems
- Ownership conflicts (two systems claiming the same responsibility)
- Formula range compatibility (does System A's output fit System B's input?)
- Acceptance criteria cross-check

**Phase 2 -- Design Theory (Game Design Holism):**
- Competing progression loops (do two systems fight for the same reward space?)
- Cognitive load (more than 4 active systems at once?)
- Dominant strategies (one approach that makes all others irrelevant)
- Economic loop analysis (sources and sinks balanced?)
- Difficulty curve consistency across systems
- Pillar alignment and anti-pillar violations
- Player fantasy coherence

**Output:** `design/gdd/gdd-cross-review-[date].md` with a verdict.

### Step 2.5: Netcode & Data-Model Design (If Applicable)

For systems with heavy authority, replication, or persistence needs, resolve the
server-model questions before architecture begins:

1. **Authority & replication** -- Use `api-specialist` to define the
   authoritative state model, what is replicated to clients, and reconciliation
   strategy
2. **Session & matchmaking flow** -- Use `api-specialist` to design lobby,
   session lifecycle, and queue behavior
3. **Persistence schema** -- Use `database-specialist` to define the durable data
   model, hot-vs-durable split, and migration strategy

These decisions feed directly into the ADRs written in Phase 3.

### Phase 2 Gate

```
/gate-check systems-design
```

**Requirements to pass:**

- All MVP systems in `systems-index.md` have `Status: Approved`
- Each MVP system has a reviewed GDD
- Cross-GDD review report exists (`design/gdd/gdd-cross-review-*.md`)
  with verdict of PASS or CONCERNS (not FAIL)

---

## Phase 3: Technical Setup

### What Happens in This Phase

You make key technical decisions, document them as Architecture Decision Records
(ADRs), validate them through review, and produce a control manifest that
gives programmers flat, actionable rules. This is where authority model, tick
loop, transport, and persistence architecture get locked.

### Phase 3 Pipeline

```
/create-architecture  -->  /architecture-decision (x N)  -->  /architecture-review
        |                          |                                   |
        v                          v                                   v
  Master architecture       Per-decision ADRs              Validates completeness,
  document covering         in docs/architecture/          dependency ordering,
  all server systems        adr-*.md                       stack compatibility
                                                                      |
                                                                      v
                                                         /create-control-manifest
                                                                      |
                                                                      v
                                                         Flat programmer rules
                                                         docs/architecture/
                                                         control-manifest.md
```

### Step 3.1: Master Architecture Document

```
/create-architecture
```

Creates the overarching architecture document in `docs/architecture/architecture.md`
covering service boundaries, the authoritative tick/update loop, data flow,
transport topology, and integration points.

### Step 3.2: Architecture Decision Records (ADRs)

For each significant technical decision:

```
/architecture-decision "Authoritative fixed-tick loop vs event-driven simulation"
```

**What happens:** The skill guides you through creating an ADR with:
- Context and decision drivers
- All options with pros/cons and stack compatibility
- Chosen option with rationale
- Consequences (positive, negative, risks)
- Dependencies (Depends On, Enables, Blocks, Ordering Note)
- GDD Requirements Addressed (linked by TR-ID)

ADRs go through a lifecycle: Proposed > Accepted > Superseded/Deprecated.

**Minimum 3 Foundation-layer ADRs are required** before the gate check.

**Retrofitting existing ADRs:** If you already have ADRs from a brownfield
project:

```
/architecture-decision retrofit docs/architecture/adr-005.md
```

This detects which template sections are missing and adds only those, never
overwriting existing content.

### Step 3.3: Architecture Review

```
/architecture-review
```

Validates all ADRs together:
- Topological sort of ADR dependencies (detects cycles)
- Stack compatibility verification (runtime + chosen libraries)
- GDD Revision Flags (flags GDD sections that need updates based on ADR choices)
- TR-ID registry maintenance (`docs/architecture/tr-registry.yaml`)

### Step 3.4: Control Manifest

```
/create-control-manifest
```

Takes all Accepted ADRs and produces a flat programmer rules sheet:

```
docs/architecture/control-manifest.md
```

This contains Required patterns, Forbidden patterns, and Guardrails organized
by code layer (core, net, api, game, ai, persistence). Stories created later
embed the manifest version date so staleness can be detected.

### Step 3.5: Non-Functional Targets

Capture the server's non-functional requirements — target throughput, tick
rate, p99 latency, concurrent-session ceiling, and availability/SLO targets —
in the **Performance Budgets** section of `technical-preferences.md`. UX specs
do not exist in this repo; these operational targets are the constraint that
Pre-Production load and soak testing later validate against.

### Phase 3 Gate

```
/gate-check technical-setup
```

**Requirements to pass:**

- `docs/architecture/architecture.md` exists
- At least 3 ADRs exist and are Accepted
- Architecture review report exists
- `docs/architecture/control-manifest.md` exists
- Non-functional targets recorded in `technical-preferences.md`

---

## Phase 4: Pre-Production

### What Happens in This Phase

You prototype risky mechanics, turn design documents into implementable stories,
plan your first sprint, and build a Vertical Slice that proves the core game
loop runs end-to-end against the authoritative server.

### Phase 4 Pipeline

```
/vertical-slice  -->  /create-epics  -->  /create-stories  -->  /sprint-plan
       |                   |                   |                       |
       v                   v                   v                       v
 Production-quality   Epic files in       Story files in          First sprint with
 end-to-end build     production/         production/             prioritized stories
 in prototypes/       epics/*/EPIC.md     epics/*/story-*.md      production/sprints/
 PROCEED/PIVOT/KILL   (one per module)    (one per behaviour)     sprint-*.md
                                               |
                                               v
                                          /story-readiness
                                          (validates each story
                                           before pickup)
                                               |
                                               v
                                          /dev-story
                                        (implements the story,
                                         routes to right agent)
```

### Step 4.1: Build the Vertical Slice

The vertical slice is the production-quality proof that you can run the full
game loop end-to-end — a real session, driven by test clients against the
authoritative server — before committing to full Production.

```
/vertical-slice
```

**What it proves:** Can a session start, run one complete
[connect → play → resolve → persist] cycle through the real server, and shut
down cleanly, without developer babysitting?

**What it builds:** A near-production-quality server build covering at least one
complete gameplay cycle. Uses real architecture layers, real naming conventions,
data-driven config, no hardcoded values — exercised through an integration/E2E
harness or scripted test clients. This is not a throwaway like the concept
prototype; it demonstrates production pipeline feasibility.

**Note on concept prototyping:** If you ran `/prototype` in Phase 1 (Concept),
you already validated the core idea is fun. The vertical slice now validates
you can build it properly on the server. They answer different questions. If you
skipped the concept prototype, now is a reasonable time to run one first before
investing in the full slice.

**Verdict:** The vertical slice produces a PROCEED / PIVOT / KILL verdict.
- **PROCEED** → move to Step 4.2 (epics and stories)
- **PIVOT** → revise affected GDDs with `/design-system [mechanic]`, then re-run `/vertical-slice`
- **KILL** → return to `/brainstorm` with what you learned

### Step 4.2: Create Epics and Stories From Design Artifacts

```
/create-epics layer: foundation
/create-stories [epic-slug]   # repeat for each epic
/create-epics layer: core
/create-stories [epic-slug]   # repeat for each core epic
```

`/create-epics` reads your GDDs, ADRs, and architecture to define epic scope —
one epic per architectural module. Then `/create-stories` breaks each epic into
implementable story files in `production/epics/[slug]/`. Each story embeds:
- GDD requirement references (TR-IDs, not quoted text -- stays fresh)
- ADR references (only from Accepted ADRs; Proposed ADRs cause `Status: Blocked`)
- Control manifest version date (for staleness detection)
- Stack-specific implementation notes (Node.js/TypeScript, chosen libraries)
- Acceptance criteria from the GDD

Once stories exist, run `/dev-story [story-path]` to implement one — it routes
automatically to the correct programmer agent.

### Step 4.3: Validate Stories Before Pickup

```
/story-readiness production/epics/combat/story-combat-damage-calc.md
```

Checks: Design completeness, Architecture coverage, Scope clarity, Definition
of Done. Verdict: READY / NEEDS WORK / BLOCKED.

### Step 4.4: Effort Estimation

```
/estimate production/epics/combat/story-combat-damage-calc.md
```

Provides effort estimates with risk assessment.

### Step 4.5: Plan Your First Sprint

```
/sprint-plan new
```

**What happens:** The `technical-director` agent collaborates on sprint planning:
- Asks for sprint goal and available time
- Breaks the goal into Must Have / Should Have / Nice to Have tasks
- Identifies risks and blockers
- Creates `production/sprints/sprint-01.md`
- Populates `production/sprint-status.yaml` (machine-readable story tracking)

### Step 4.6: Vertical Slice (Hard Gate)

Before advancing to Production, the Vertical Slice must be proven end-to-end:

- One complete core loop, running start to finish through the real server
- Representative quality (not placeholder everything)
- Exercised unattended via integration/E2E harness or scripted test clients
- Evidence recorded (integration test run and/or a short slice report)

This is a **hard gate** -- `/gate-check` will auto-FAIL if the full loop has not
been demonstrated running end-to-end.

### Phase 4 Gate

```
/gate-check pre-production
```

**Requirements to pass:**

- At least 1 prototype with README
- Vertical Slice demonstrated end-to-end (integration/E2E evidence recorded)
- Story files exist in `production/epics/[epic-slug]/`
- At least 1 sprint plan exists

---

## Phase 5: Production

### What Happens in This Phase

This is the core production loop. You work in sprints (typically 1-2 weeks),
implementing features story by story, tracking progress, and closing stories
through a structured completion review. This phase repeats until the server
is feature-complete.

### Phase 5 Pipeline (Per Sprint)

```
/sprint-plan new  -->  /story-readiness  -->  implement  -->  /story-done
       |                     |                    |                |
       v                     v                    v                v
  Sprint created       Story validated      Code written     8-phase review:
  sprint-status.yaml   READY verdict        Tests pass       verify criteria,
  populated                                                  check deviations,
                                                             update story status
       |
       |  (repeat per story until sprint complete)
       v
  /sprint-status  (quick 30-line snapshot anytime)
  /scope-check    (if scope is growing)
  /retrospective  (at sprint end)
```

### Step 5.1: The Story Lifecycle

The production phase centers on the **story lifecycle**:

```
/story-readiness  -->  implement  -->  /story-done  -->  next story
```

**1. Story Readiness:** Before picking up a story, validate it:

```
/story-readiness production/epics/combat/story-combat-damage-calc.md
```

This checks design completeness, architecture coverage, ADR status (blocks
if ADR is still Proposed), control manifest version (warns if stale), and
scope clarity. Verdict: READY / NEEDS WORK / BLOCKED.

**2. Implementation:** Work with the appropriate agents:

- `gameplay-programmer` for server-side game logic
- `nodejs-specialist` for core runtime services
- `gameplay-programmer` for server AI
- `api-specialist` for server-authoritative networking
- `nodejs-specialist` for dev tools

Backend specialists deepen specific layers:

- `nodejs-specialist` for Node.js/TypeScript runtime idioms and performance
- `api-specialist` for transport, sessions, and matchmaking
- `database-specialist` for schema, queries, and migrations
- `api-specialist` for HTTP/RPC surface and wire protocols

All agents follow the collaborative protocol: they read the design doc, ask
clarifying questions, present architectural options, get your approval, then
implement.

**3. Story Completion:** When a story is done:

```
/story-done production/epics/combat/story-combat-damage-calc.md
```

This runs an 8-phase completion review:
1. Find and read the story file
2. Load referenced GDD, ADRs, and control manifest
3. Verify acceptance criteria (auto-checkable, manual, deferred)
4. Check for GDD/ADR deviations (BLOCKING / ADVISORY / OUT OF SCOPE)
5. Prompt for code review
6. Generate completion report (COMPLETE / COMPLETE WITH NOTES / BLOCKED)
7. Update story `Status: Complete` with completion notes
8. Surface the next ready story

Tech debt discovered during review is logged to `docs/tech-debt-register.md`.

### Step 5.2: Sprint Tracking

Check progress anytime:

```
/sprint-status
```

Quick 30-line snapshot reading from `production/sprint-status.yaml`.

If scope is growing:

```
/scope-check production/sprints/sprint-03.md
```

This compares current scope against the original plan and flags scope increase,
recommends cuts.

### Step 5.3: Content Tracking

```
/content-audit
```

Compares GDD-specified content against what has been implemented. Catches
content gaps early.

### Step 5.4: Design Change Propagation

When a GDD changes after stories have been created:

```
/propagate-design-change design/gdd/combat-system.md
```

Git-diffs the GDD, finds affected ADRs, generates an impact report, and
walks you through Superseded/update/keep decisions.

### Step 5.5: Multi-System Features (Coordination)

Some features span multiple layers — for example, a new ability that touches
simulation, networking, and persistence. The `technical-director` coordinates the
propagation and the `lead-programmer` owns how the design is split across
layers. A typical multi-system feature follows the same collaborative loop:

1. **Design** -- game-designer asks questions, presents options
2. **Architecture** -- lead-programmer proposes how the change splits across
   `game/`, `net/`, and `persistence/`
3. **Implementation** -- the relevant specialists implement their layer
4. **Integration** -- gameplay-programmer wires everything together
5. **Validation** -- run `/qa-plan` (qa-tester + qa-tester) against acceptance criteria
6. **Report** -- coordinator summarizes status

The coordination is collaborative, but **decision points stay with you**.

### Step 5.6: Sprint Review and Next Sprint

At the end of a sprint:

```
/retrospective
```

Analyzes planned vs. completed, velocity, blockers, and actionable improvements.

Then plan the next sprint:

```
/sprint-plan new
```

### Step 5.7: Milestone Reviews

At milestone checkpoints:

```
/milestone-review "alpha"
```

Produces feature completeness, quality metrics, risk assessment, and go/no-go
recommendation.

### Phase 5 Gate

```
/gate-check production
```

**Requirements to pass:**

- All MVP stories complete
- Core loop validated end-to-end under representative multi-client load
- Fun/retention hypothesis validated against telemetry
- No correctness or desync issues in integration data

---

## Phase 6: Polish

### What Happens in This Phase

The server is feature-complete. Now you harden it. This phase focuses on
performance and throughput, balance, load and soak stability, security, and
technical-debt reduction.

### Phase 6 Pipeline

```
/perf-profile  -->  /balance-check  -->  /load & /soak-test  -->  /security-audit
       |                  |                    |                        |
       v                  v                    v                        v
  Profile CPU/mem    Analyze formulas     Sustained-load and       Anti-cheat,
  tick latency,      and config for       extended-session         input validation,
  bottlenecks        broken progressions  stability                data exposure

  /tech-debt  -->  /perf-profile
       |                |
       v                v
  Track and        Coordinated hardening pass:
  prioritize       perf + persistence +
  debt items       security + QA
```

### Step 6.1: Performance Profiling

```
/perf-profile
```

Guides you through structured performance profiling:
- Establish targets (throughput, tick latency, memory, concurrent sessions)
- Identify bottlenecks ranked by impact
- Generate actionable optimization tasks with code locations and expected gains

### Step 6.2: Balance Analysis

```
/balance-check config/economy/combat_damage.json
```

Analyzes balance data for statistical outliers, broken progression curves,
degenerate strategies, and economy imbalances.

### Step 6.3: Load & Soak Testing

```
/soak-test
```

Generates a soak test protocol for extended-session server runs: what to observe
and log to surface slow memory leaks, connection churn, and edge cases that only
appear after sustained load. Pair this with a load test that ramps concurrent
sessions to your target ceiling and confirms tick latency and throughput hold.

### Step 6.4: Security Hardening

```
/security-audit
```

Audits the server for cheat vectors, network exploits, input-validation gaps,
save/state tampering, and data exposure — required before any public multiplayer
launch.

### Step 6.5: Technical Debt Assessment

```
/tech-debt
```

Scans for TODO/FIXME/HACK comments, code duplication, overly complex functions,
missing tests, and outdated dependencies. Each item categorized and prioritized.

### Step 6.6: Coordinated Hardening Pass

```
/perf-profile "matchmaking service"
```

Coordinates specialists in parallel to bring an area to release quality:
1. Performance/throughput optimization (nodejs-specialist)
2. Persistence & data integrity (database-specialist)
3. Security & anti-cheat (security-engineer)
4. Correctness validation (qa-tester)

You set priorities; the team executes with your approval at each step.

### Phase 6 Gate

```
/gate-check polish
```

**Requirements to pass:**

- Load and soak evidence exists (target ceiling sustained, no leaks)
- Coordinated hardening pass completed (`/perf-profile`)
- No blocking performance issues (throughput/latency within budget)
- Security audit completed with no critical findings open

---

## Phase 7: Release

### What Happens in This Phase

The server is hardened, tested, and ready. Now you deploy it.

### Phase 7 Pipeline

```
/release-checklist  -->  /release-checklist  -->  /release-checklist
        |                       |                      |
        v                       v                      v
  Pre-release             Full cross-discipline    Coordinate:
  validation across       validation (Go/No-Go     build, QA sign-off,
  build, migrations,      per discipline)          deploy, cutover
  infra, security
                    Also: /changelog, /changelog, /hotfix
```

### Step 7.1: Release Checklist

```
/release-checklist v1.0.0
```

Generates a comprehensive pre-release checklist covering:
- Build/artifact verification (server builds, container images reproducible)
- Database migration plan with a tested rollback path
- Staging deploy validated against production-like config
- Config and secrets management verified
- Monitoring, alerting, and health checks live
- Backup and restore verified
- Analytics/telemetry verification

### Step 7.2: Launch Readiness (Full Validation)

```
/release-checklist
```

Complete cross-discipline validation:

| Discipline | What Is Checked |
|-----------|---------------|
| **Backend / Runtime** | Build stability, crash rates, memory leaks, tick-loop latency |
| **Netcode** | Replication correctness, reconnection, bandwidth budgets |
| **Persistence / Data** | Migration safety, backup/restore, data integrity |
| **Matchmaking / Sessions** | Queue health, session lifecycle, capacity headroom |
| **QA** | Open bug count by severity, regression suite pass rate |
| **Performance / Load** | Load test pass, soak stability, autoscaling headroom |
| **Security** | Anti-cheat, input validation, auth, data privacy (GDPR/COPPA) |
| **Infrastructure** | Servers scaled, CDN/edge configured, monitoring active |
| **Live-Ops** | Patch notes draft, event config, player comms ready |
| **Legal** | ToS finalized, privacy policy, data-retention compliance |

Each item gets a **Go / No-Go** status. All must be Go to ship.

### Step 7.3: Generate Player-Facing Content

```
/changelog v1.0.0
```

Generates player-friendly patch notes from git history and sprint data.
Translates developer language into player language.

```
/changelog v1.0.0
```

Generates an internal changelog (more technical, for the team).

### Step 7.4: Coordinate the Release

```
/release-checklist
```

Coordinates devops-engineer, QA, and DevOps through:
1. Pre-release validation
2. Build and artifact management
3. Final QA sign-off
4. Deployment / migration preparation
5. Go/No-Go decision

### Step 7.5: Ship

The `validate-push` hook will warn you when pushing to `main` or `develop`.
This is intentional -- release pushes should be deliberate:

```bash
git tag v1.0.0
git push origin main --tags
```

Then promote the tagged build through your deploy pipeline (staging → production),
running migrations with the rollback plan on standby.

### Step 7.6: Post-Launch

**Hotfix workflow** for critical production incidents:

```
/hotfix "Session state corrupted when a match exceeds 99 players"
```

Bypasses normal sprint processes with a full audit trail:
1. Creates a hotfix branch
2. Implements the fix
3. Ensures backport to development branch
4. Documents the incident

**Post-mortem** after the launch stabilizes:

```
Ask Claude to create a post-mortem using the template at
.claude/docs/templates/post-mortem.md
```

---

## Cross-Cutting Concerns

These topics apply across all phases.

### Director Review Modes

Director gates are senior agents (technical-director, technical-director, and discipline
leads) that review your work at key workflow steps. By default they run at every
checkpoint. You can control how much review you get.

**Set your review intensity once during `/start`.** Saved to `production/review-mode.txt`.

| Mode | What runs | Best for |
|------|-----------|----------|
| `full` | All director gates at every step | New projects, learning the system |
| `lean` | Directors only at phase transitions (`/gate-check`) | Experienced devs |
| `solo` | No director reviews | Prototypes, spikes, maximum speed |

**Override for a single run** without changing your global setting:

```
/brainstorm competitive shooter --review full
/architecture-decision --review solo
```

The `--review` flag works on all gate-using skills. Change the global mode at any
time by editing `production/review-mode.txt` directly or re-running `/start`.

Full gate definitions and check pattern: `.claude/docs/director-gates.md`

---

### The Collaboration Protocol

This system is **user-driven collaborative**, not autonomous.

**Pattern:** Question > Options > Decision > Draft > Approval

Every agent interaction follows this pattern:
1. Agent asks clarifying questions
2. Agent presents 2-4 options with trade-offs and reasoning
3. You decide
4. Agent drafts based on your decision
5. You review and refine
6. Agent asks "May I write this to [filepath]?" before writing

See `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md` for the full protocol with
examples.

### The AskUserQuestion Tool

Agents use the `AskUserQuestion` tool for structured option presentation.
The pattern is Explain then Capture: full analysis in conversation text first,
then a clean UI picker for the decision. Use it for design choices,
architecture decisions, and strategic questions. Do not use it for open-ended
discovery questions or simple yes/no confirmations.

### Agent Coordination (3-Tier Hierarchy)

```
Tier 1 (Directors):    technical-director, technical-director
                                          |
Tier 2 (Leads):        game-designer, lead-programmer, qa-tester,
                       devops-engineer
                                          |
Tier 3 (Specialists):  gameplay-programmer, nodejs-specialist,
                       gameplay-programmer, api-specialist,
                       nodejs-specialist, game-designer,
                       game-designer, game-designer,
                       devops-engineer, nodejs-specialist,
                       security-engineer, devops-engineer,
                       qa-tester, gameplay-programmer, nodejs-specialist,
                       api-specialist, database-specialist,
                       api-specialist
```

**Coordination rules:**
- Vertical delegation: Directors > Leads > Specialists. Never skip tiers for
  complex decisions.
- Horizontal consultation: Agents at the same tier may consult each other but
  must not make binding decisions outside their domain.
- Conflict resolution: Design and technical conflicts go to
  `technical-director`. Scope conflicts go to `technical-director`.
- No unilateral cross-domain changes.

### Automated Hooks (Safety Net)

The system has 12 hooks that run automatically:

| Hook | Trigger | What It Does |
|------|---------|-------------|
| `session-start.sh` | Session start | Shows branch, recent commits, detects active.md for recovery |
| `detect-gaps.sh` | Session start | Detects fresh projects (no stack, no concept) and suggests `/start` |
| `pre-compact.sh` | Before compaction | Dumps session state into conversation for auto-recovery |
| `post-compact.sh` | After compaction | Reminds Claude to restore session state from `active.md` |
| `notify.sh` | Notification event | Shows Windows toast notification via PowerShell |
| `validate-commit.sh` | Before commit | Checks for design doc references, valid JSON, no hardcoded values |
| `validate-push.sh` | Before push | Warns on pushes to main/develop |
| `validate-assets.sh` | Before commit | Checks `config/` and data file naming and size |
| `validate-skill-change.sh` | Skill file written | Advises running `/skill-test` after `.claude/skills/` changes |
| `log-agent.sh` | Agent start | Logs agent invocations for audit trail |
| `log-agent-stop.sh` | Agent stop | Completes agent audit trail (start + stop) |
| `session-stop.sh` | Session end | Final session logging |

### Context Resilience

**Session state file:** `production/session-state/active.md` is a living
checkpoint. Update it after each significant milestone. After any disruption
(compaction, crash, `/clear`), read this file first.

**Incremental writing:** When creating multi-section documents, write each
section to file immediately after approval. This means completed sections
survive crashes and context compactions. Previous discussion about written
sections can be safely compacted.

**Automatic recovery:** The `session-start.sh` hook detects and previews
`active.md` automatically. The `pre-compact.sh` hook dumps state into the
conversation before compaction.

**Sprint status tracking:** `production/sprint-status.yaml` is the
machine-readable story tracker. Written by `/sprint-plan` (init) and
`/story-done` (status updates). Read by `/sprint-status`, `/help`, and
`/story-done` (next story). Eliminates fragile markdown scanning.

### Brownfield Adoption

For existing projects that already have some artifacts:

```
/adopt
```

Or targeted:

```
/adopt gdds
/adopt adrs
/adopt stories
/adopt infra
```

This audits existing artifacts for **format** (not existence), classifies gaps
as BLOCKING/HIGH/MEDIUM/LOW, builds an ordered migration plan, and writes
`docs/adoption-plan-[date].md`. Core principle: MIGRATION not REPLACEMENT --
it never regenerates existing work, only fills gaps.

Individual skills also support retrofit mode:

```
/design-system retrofit design/gdd/combat-system.md
/architecture-decision retrofit docs/architecture/adr-005.md
```

These detect which sections are present vs. missing and fill only the gaps.

### Gate System

Phase gates are formal checkpoints. Run `/gate-check` with the transition name:

```
/gate-check concept              # Concept -> Systems Design
/gate-check systems-design       # Systems Design -> Technical Setup
/gate-check technical-setup      # Technical Setup -> Pre-Production
/gate-check pre-production        # Pre-Production -> Production
/gate-check production           # Production -> Polish
/gate-check polish               # Polish -> Release
```

**Verdicts:**
- **PASS** -- all requirements met, advance to next phase
- **CONCERNS** -- requirements met with acknowledged risks, passable
- **FAIL** -- requirements not met, blocks advancement with specific remediation

When a gate passes, `production/stage.txt` is updated (only then), which
controls the status line and `/help` behavior.

### Reverse Documentation

For code that exists without design docs (common after brownfield adoption):

```
/reverse-document src/game/combat/
```

Reads existing code and generates GDD-format design documentation from it.

---

## Appendix A: Agent Quick-Reference

### "I need to do X -- which agent do I use?"

| I need to... | Agent | Tier |
|-------------|-------|------|
| Come up with a game idea | `/brainstorm` skill | -- |
| Design a game mechanic / server system | `game-designer` | 2 |
| Design specific formulas/numbers/curves | `game-designer` | 3 |
| Design loot tables / economy | `game-designer` | 3 |
| Plan a sprint | `technical-director` | 1 |
| Make a technical / architecture decision | `technical-director` | 1 |
| Implement server game logic | `gameplay-programmer` | 3 |
| Implement core runtime services | `nodejs-specialist` | 3 |
| Implement server AI | `gameplay-programmer` | 3 |
| Implement server-authoritative networking | `api-specialist` | 3 |
| Build dev tools | `nodejs-specialist` | 3 |
| Review code architecture | `lead-programmer` | 2 |
| Node.js/TypeScript runtime & idiom help | `nodejs-specialist` | 3 |
| Realtime transport / sessions / matchmaking | `api-specialist` | 3 |
| Database schema / queries / migrations | `database-specialist` | 3 |
| API / wire-protocol design | `api-specialist` | 3 |
| Write test cases | `qa-tester` | 3 |
| Plan test strategy | `qa-tester` | 2 |
| Profile performance / throughput | `nodejs-specialist` | 3 |
| Set up CI/CD | `devops-engineer` | 3 |
| Design analytics / telemetry | `devops-engineer` | 3 |
| Plan live operations | `game-designer` | 3 |
| Manage a release | `devops-engineer` | 2 |
| Prototype quickly | `gameplay-programmer` | 3 |
| Audit security / anti-cheat | `security-engineer` | 3 |

### Agent Hierarchy

```
                       technical-director  /  technical-director
                                    |
          -----------------------------------------------------
          |               |            |              |
    game-designer   lead-programmer  qa-tester    devops-engineer
          |               |            |
     specialists     programmers    qa-tester
     (systems,       (gameplay,     + performance,
      economy,        engine, ai,    security,
      live-ops,       net, tools +   analytics,
      analytics)      nodejs,        devops)
                      realtime,
                      database,
                      api specialists)
```

**Escalation rule:** If two agents disagree, go up. Design and technical
conflicts go to `technical-director`. Scope conflicts go to `technical-director`.

---

## Appendix B: Slash Command Quick-Reference

### All 61 Commands by Category

#### Onboarding and Navigation (6)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/start` | Guided onboarding, routes to right workflow | Any (first session) |
| `/help` | Context-aware "what do I do next?" | Any |
| `/project-stage-detect` | Full project audit to determine current phase | Any |
| `/setup-engine` | Confirm Node.js runtime, select server stack, pin versions | 1 |
| `/adopt` | Brownfield audit and migration plan | Any (existing projects) |
| `/skill-improve` | Improve a skill via test-fix-retest loop | Any |

#### Game Design (6)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/brainstorm` | Collaborative ideation with MDA analysis | 1 |
| `/map-systems` | Decompose concept into systems index | 1-2 |
| `/design-system` | Guided section-by-section GDD authoring | 2 |
| `/quick-design` | Lightweight spec for small changes | 2+ |
| `/review-all-gdds` | Cross-GDD consistency and design theory review | 2 |
| `/propagate-design-change` | Find ADRs/stories affected by GDD changes | 5 |

#### Architecture (4)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/create-architecture` | Master architecture document | 3 |
| `/architecture-decision` | Create or retrofit an ADR | 3 |
| `/architecture-review` | Validate all ADRs, dependency ordering | 3 |
| `/create-control-manifest` | Flat programmer rules from Accepted ADRs | 3 |

#### Stories and Sprints (8)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/create-epics` | Translate GDDs + ADRs into epics (one per module) | 4 |
| `/create-stories` | Break a single epic into story files | 4 |
| `/dev-story` | Implement a story — routes to the correct programmer agent | 5 |
| `/sprint-plan` | Create or manage sprint plans | 4-5 |
| `/sprint-status` | Quick 30-line sprint snapshot | 5 |
| `/story-readiness` | Validate story is implementation-ready | 4-5 |
| `/story-done` | 8-phase story completion review | 5 |
| `/estimate` | Effort estimation with risk assessment | 4-5 |

#### Reviews and Analysis (11)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/design-review` | Validate GDD against 8-section standard | 1-2 |
| `/code-review` | Architectural code review | 5+ |
| `/balance-check` | Game balance formula analysis | 5-6 |
| `/content-audit` | GDD-specified content vs. implemented | 5 |
| `/consistency-check` | Cross-GDD entity and formula inconsistency scan | 2+ |
| `/scope-check` | Scope creep detection | 5 |
| `/perf-profile` | Performance profiling workflow | 6 |
| `/tech-debt` | Tech debt scanning and prioritization | 6 |
| `/gate-check` | Formal phase gate with PASS/CONCERNS/FAIL | All transitions |
| `/reverse-document` | Generate design docs from existing code | Any |
| `/security-audit` | Security vulnerability audit (state, network, input) | 6-7 |

#### QA and Testing (9)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/qa-plan` | Generate QA test plan for a sprint or feature | 5 |
| `/smoke-check` | Critical path smoke test gate before QA hand-off | 5-6 |
| `/soak-test` | Soak test protocol for extended server sessions | 6 |
| `/regression-suite` | Map test coverage, identify fixed bugs lacking regression tests | 5-6 |
| `/test-setup` | Scaffold test framework and CI/CD pipeline | 4 |
| `/test-helpers` | Generate stack-specific test helper libraries | 4-5 |
| `/test-evidence-review` | Quality review of test files and manual evidence | 5 |
| `/test-flakiness` | Detect non-deterministic tests from CI logs | 5-6 |
| `/skill-test` | Validate skill files for structural and behavioral correctness | Any |

#### Production Management (5)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/milestone-review` | Milestone progress and go/no-go | 5 |
| `/retrospective` | Sprint retrospective analysis | 5 |
| `/bug-report` | Structured bug report creation | 5+ |
| `/bug-triage` | Re-evaluate open bugs for priority, severity, and owner | 5+ |
| `/onboard` | Onboard a new team member | Any |

#### Release (6)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/release-checklist` | Pre-release validation | 7 |
| `/release-checklist` | Full cross-discipline launch readiness | 7 |
| `/changelog` | Auto-generate internal changelog | 7 |
| `/changelog` | Player-facing patch notes | 7 |
| `/hotfix` | Emergency fix workflow | 7+ |
| `/hotfix` | Scoped patch for issues found after gold master | 7+ |

#### Prototyping & Validation (2)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/prototype` | Concept prototype — validate core idea before GDDs | 1 |
| `/vertical-slice` | Production-quality end-to-end build before Production | 4 |

#### Team Orchestration (4)

| Command | Purpose | Phase |
|---------|---------|-------|
| `/perf-profile` | Coordinated hardening: perf + persistence + security + QA | 6 |
| `/release-checklist` | Release coordination: build + QA + deployment | 7 |
| `/sprint-plan` | Live-ops planning: seasonal events, battle pass, retention | 7+ |
| `/qa-plan` | Full QA cycle: strategy, execution, coverage, sign-off | 6-7 |

---

## Appendix C: Common Workflows

### Workflow 1: "I just started and have no game idea"

```
1. /start (routes you based on where you are)
2. /brainstorm (collaborative ideation, pick a concept)
3. /setup-engine (confirm Node.js runtime, select server stack)
4. /design-review on concept doc (optional, recommended)
5. /map-systems (decompose concept into server systems with deps and priorities)
6. /gate-check concept (verify you're ready for Systems Design)
7. /design-system per system (guided GDD authoring)
```

### Workflow 2: "I have designs and want to start coding"

```
1. /design-review on each GDD (make sure they're solid)
2. /review-all-gdds (cross-GDD consistency)
3. /gate-check systems-design
4. /create-architecture + /architecture-decision (per major decision)
5. /architecture-review
6. /create-control-manifest
7. /gate-check technical-setup
8. /create-epics layer: foundation + /create-stories [slug] (define epics, break into stories)
9. /sprint-plan new
10. /story-readiness -> implement -> /story-done (story lifecycle)
```

### Workflow 3: "I need to add a complex feature mid-production"

```
1. /design-system or /quick-design (depending on scope)
2. /design-review to validate
3. /propagate-design-change if modifying existing GDDs
4. /estimate for effort and risk
5. Coordinate specialists via technical-director + lead-programmer (Step 5.5)
6. /qa-plan to validate the integrated feature
7. /story-done when complete
8. /balance-check if it affects game balance
```

### Workflow 4: "Something broke in production"

```
1. /hotfix "description of the incident"
2. Fix is implemented on hotfix branch
3. /code-review the fix
4. Run tests
5. /release-checklist for the hotfix build
6. Deploy and backport
```

### Workflow 5: "I have an existing project and want to use this system"

```
1. /start (choose Path D -- existing work)
2. /project-stage-detect (determines current phase)
3. /adopt (audits existing artifacts, builds migration plan)
4. /design-system retrofit [path] (fill GDD gaps)
5. /architecture-decision retrofit [path] (fill ADR gaps)
6. /gate-check at appropriate transition
```

### Workflow 6: "Starting a new sprint"

```
1. /retrospective (review last sprint)
2. /sprint-plan new (create next sprint)
3. /scope-check (ensure scope is manageable)
4. /story-readiness per story before pickup
5. Implement stories
6. /story-done per completed story
7. /sprint-status for quick progress checks
```

### Workflow 7: "Shipping the server"

```
1. /gate-check polish (verify Polish phase is complete)
2. /tech-debt (decide what's acceptable at launch)
3. /security-audit (final security pass)
4. /release-checklist v1.0.0
5. /release-checklist (full cross-discipline validation)
6. /release-checklist (coordinate the release)
7. /changelog and /changelog
8. Deploy (staging → production, migrations with rollback ready)
9. /hotfix if anything breaks post-launch
10. Post-mortem after launch stabilizes
```

### Workflow 8: "I'm lost / don't know what to do next"

```
1. /help (reads your phase, checks artifacts, tells you what's next)
2. If /help doesn't help: /project-stage-detect (full audit)
3. If stage seems wrong: /gate-check at the transition you think you're at
```

---

## Tips for Getting the Most Out of the System

1. **Always start with design, then implement.** The agent system is built
   around the assumption that a design document exists before code is written.
   Agents reference GDDs constantly.

2. **Use team skills for coordinated passes.** Do not try to manually
   coordinate 4 agents yourself for hardening or release -- let `/perf-profile`,
   `/qa-plan`, and `/release-checklist` handle the orchestration.

3. **Trust the rules system.** When a rule flags something in your code, fix
   it. The rules encode hard-won server-development wisdom (data-driven values,
   input validation at boundaries, server authority, graceful shutdown, etc.).

4. **Compact proactively.** At ~65-70% context usage, compact or `/clear`.
   The pre-compact hook saves your progress. Do not wait until you are at the
   limit.

5. **Use the right tier of agent.** Do not ask `technical-director` to write a
   query migration. Do not ask `qa-tester` to make design decisions. The
   hierarchy exists for a reason.

6. **Run /help when uncertain.** It reads your actual project state and tells
   you the single most important next step.

7. **Run `/design-review` before handing designs to programmers.** This
   catches incomplete specs early, saving rework.

8. **Run `/code-review` after every major feature.** Catch architectural
   issues before they propagate.

9. **Prototype risky mechanics first.** A day of prototyping can save a week
   of production on a mechanic that does not work.

10. **Keep your sprint plans honest.** Use `/scope-check` regularly. Scope
    creep is the number one killer of indie games.

11. **Document decisions with ADRs.** Future-you will thank present-you for
    recording *why* things were built the way they were.

12. **Use the story lifecycle religiously.** `/story-readiness` before pickup,
    `/story-done` after completion. This catches deviations early and keeps
    the pipeline honest.

13. **Write to files early and often.** Incremental section writing means your
    design decisions survive crashes and compactions. The file is the memory,
    not the conversation.
