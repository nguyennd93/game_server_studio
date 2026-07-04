---
name: vertical-slice
description: "Pre-Production validation — build a production-quality end-to-end authoritative flow (client-stub → matchmaking → realtime session → persistence) to confirm the full server loop is achievable before committing to Production. Run after GDDs and architecture are complete. Produces a PROCEED/PIVOT/KILL verdict that gates the Pre-Production → Production transition."
argument-hint: "[--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion
model: sonnet
agent: gameplay-programmer
isolation: worktree
---

## Purpose

The **vertical slice** answers a different question from the concept prototype:
*"Can we build this full server loop at production quality, on schedule?"*

**Default use** — run late in Pre-Production, after GDDs and architecture are
complete. It is a near-production-quality build demonstrating one complete
authoritative flow: **client-stub → matchmaking → realtime session → persistence**,
proving the loop end to end.

**Post-pivot?** If a PIVOT verdict from an earlier vertical slice sent you back to
revise GDDs and architecture, run this again after revisions to re-validate. It can
be run as many times as needed until a PROCEED or KILL verdict is reached.

It validates:

1. The pipeline (can the team actually produce this quality of server code?)
2. Execution feasibility (are the architecture decisions correct for this server?)
3. Loop survival (does the core loop from the concept prototype survive full design and real transport/persistence?)
4. **Velocity** (how long did this take? That's your real production rate estimate.)

**Earlier in the project?** If you haven't written GDDs yet and want to validate
whether the core idea is worth designing, run `/prototype` (concept prototype) instead.

---

## Phase 1: Resolve Review Mode and Load Context

Resolve the review mode:
1. If `--review [full|lean|solo]` was passed → use that
2. Else read `production/review-mode.txt` → use that value
3. Else → default to `lean`

See `.claude/docs/director-gates.md` for the full check pattern.

Read the following files to understand the full design intent:
- `CLAUDE.md` — runtime and server stack
- `design/gdd/game-concept.md` — core loop, session model, server pillars
- `design/gdd/systems-index.md` — MVP systems and their priorities
- `docs/architecture/architecture.md` — layer structure
- `docs/architecture/control-manifest.md` — technical rules for implementation
- Key GDDs for the systems being sliced
- `docs/engine-reference/nodejs/VERSION.md` — pinned stack + version-awareness notes

---

## Phase 2: Define the Slice Scope and Validation Question

Before building, define the **falsifiable validation question**:

> *"Does a client-stub, starting from a clean state, complete one full authoritative
> loop — [connect → matchmake → session tick → resolution → persist] — through the
> real server without manual intervention, and can we build one such flow in [X] days
> at representative quality?"*

Both parts matter: end-to-end correctness AND build feasibility.

**Scope discipline:**
- Include ALL core-loop systems (minimum). If a system is required to complete one
  authoritative [connect → matchmake → session → resolve → persist] cycle, it must be
  in the slice.
- **Target scope: one complete authoritative loop for a small session** (e.g., 2
  players / one match / one economy transaction round). Long enough to exercise
  matchmaking, an authoritative session tick, and a durable write; short enough to
  build at representative quality. If the slice needs a large population or many match
  types to be meaningful, cut content, not quality.
- **Cut scope before cutting quality.** A slice that skips real transport or real
  persistence cannot validate production feasibility.
- If the scope feels too large to build in 1–3 weeks, the slice scope is wrong —
  it's trying to prove too much at once.

**Scope creep warning:** The vertical slice is the highest-risk moment for scope
creep in the pre-production phase. Systems feel "almost there" and it's tempting to
add "just one more system." Resist this. Cut, do not extend.

Present scope to the user before building and get confirmation.

---

## Phase 3: Plan the Build

Define in bullet points:
- Systems implemented (which GDD sections are being exercised)
- The complete authoritative loop cycle (connect → matchmake → session tick → resolution → persist, exactly)
- Realism level of each dependency (in-memory stub vs real datastore/transport — representative preferred; the transport and durable write should be real)
- Specific, measurable success criteria for the validation question (e.g., loop completes deterministically; state is authoritative; the durable write survives a restart)
- Hard time limit: [X] days. If exceeded, scope was wrong — stop and reassess.

Ask the user to confirm scope before building.

Once confirmed, write a session checkpoint to `production/session-state/active.md`
(create `production/session-state/` if it does not exist). Include: concept name,
validation question, systems in scope, realism level, and current phase ("Phase 4 —
Implement"). Update this file at the end of each build day with what was completed.
This is the primary recovery mechanism if the session ends mid-slice — multi-week
Server builds will span many sessions.

---

## Phase 4: Implement

Ask: "May I create the vertical slice directory at
`prototypes/[concept-name]-vertical-slice/` and begin implementation?"

If yes, create the directory. Every file must begin with:

```
// VERTICAL SLICE - NOT FOR PRODUCTION
// Validation Question: [What this build is proving]
// Date: [Current date]
```

**Quality standards** — higher than concept prototype, not full production:
- Follow architecture layers from `docs/architecture/control-manifest.md`
- Naming conventions from `.claude/docs/technical-preferences.md` (TypeScript strict)
- No hardcoded gameplay values — use constants or config files
- Validate every external boundary (client-stub messages) with the chosen validation library
- Basic error handling on critical paths (connection drop, invalid intent, failed write)
- Real transport and a real durable write preferred; in-memory stubs acceptable only for non-core dependencies

**Multi-turn loop:** After writing the initial files, ask the user to run the
server + client-stub and report what they observe. Iterate until the complete
authoritative loop cycle is demonstrable. Each round:
1. User runs → reports errors or observations
2. Agent fixes errors or adjusts systems
3. Repeat until the full [connect → matchmake → session → resolve → persist] cycle completes

**Sunk cost checkpoint (day 3 of planned timeline):** If the full loop cycle is not
yet demonstrable, stop and reassess. Either the scope is too large or an architectural
assumption is wrong. Surface the blocker explicitly rather than continuing to iterate.

Run the loop at least once end to end with a client-stub once it's demonstrable.

**Exercise it like a real client would:** Drive the loop through the client-stub
(headless script or CLI), not by poking internal server functions. What the stub can
and can't accomplish through the real message boundary is the signal — if it can only
work by reaching past the transport, the loop isn't actually complete.

**Latency and failure injection:** For any networked mechanic, run the client-stub
with injected latency (e.g., 80ms RTT) and a forced mid-session disconnect. Behavior
at 0ms local is misleading; reconnection and authority under delay are exactly what
the slice must prove.

**Testing AI, matchmaking, or complex system behavior before it's fully implemented?**
Use the **Wizard of Oz** technique: drive the system's decisions by hand or with a
trivial stub while observing whether the design produces the behavior you want. This
validates the *design intent* of a matchmaking or economy system before the real
implementation is complete, and reveals exactly what behaviors it must produce.

---

## Phase 5: Loop Debrief

The loop is demonstrable. Before writing the report, collect structured observations
from actually running it. Do NOT skip to report generation — the report is only as
good as the observations you capture here.

Say exactly this:
> "Run the full [connect → matchmake → session → resolve → persist] cycle from a clean
> state through the client-stub, with latency injection on. Don't reach past the
> transport or use developer shortcuts. Come back when the loop completes — or when
> something stops it."

Once the user returns, ask these questions **one at a time**:

1. **Loop completion:**
   > "Did the client-stub complete the full authoritative cycle on its own, through
   > the real message boundary, without you intervening in server internals?"

2. **Authority & correctness:**
   > "Was the server authoritative throughout — did it reject invalid intents and
   > resolve state consistently? Did the durable write persist correctly (and survive
   > a restart if you tested that)?"

3. **Behavior under latency/failure:**
   > "How did it behave under injected latency and the forced disconnect — did
   > reconnection recover the session, or did state diverge/desync?"

4. **Blockers:**
   > "What broke, stalled, or behaved incorrectly? Any race condition, desync, dropped
   > write, or point where the loop couldn't proceed?"

5. **Pipeline check:**
   > "As the developer — does this feel achievable at this quality for the full server?
   > What surprised you about how long things took to build?"

6. **Verdict:**
   > "PROCEED, PIVOT, or KILL — and the specific reason."

If any answer is vague, ask: "Can you give me the specific step where that happened?"
Precise observations populate the report. Vague ones produce a useless report.

---

## Phase 6: Generate Vertical Slice Report

Track velocity throughout the build. Log:
- Day 1: what was built
- Day 2: what was built
- etc.

This is the most honest data you will ever have about your production rate. Do not
skip it. It feeds directly into sprint planning.

Read `.claude/docs/templates/vertical-slice-report.md` to get the report structure.
If the template file is not found, use this fallback structure:
- `## Vertical Slice Report — [Server Title] — [Date]`
- `### Executive Summary` (PROCEED / PIVOT / KILL verdict + 2-sentence rationale)
- `### Loop Validation` (what was tested end to end, what passed, what failed)
- `### Authority & Correctness` (server authority, state consistency, persistence durability)
- `### Netcode Findings` (behavior under latency, reconnection, desync risk)
- `### Technical Findings` (throughput, stack issues, architectural risks)
- `### Velocity Log` (day-by-day actual progress — do not skip)
- `### Recommended Next Steps`

Fill in every section based on what was observed and built during this session. The
velocity log must reflect actual day-by-day progress, not estimates — this is the
most honest production rate data you will ever have. Replace all placeholder text
with real observations.

### Lessons Learned
- What assumptions were broken by actually building to near-production quality?
- What surprised us about the pipeline or architecture?
- What would we change about the slice scope if we ran this again?

Ask: "May I write this report to
`prototypes/[concept-name]-vertical-slice/REPORT.md`?"

If yes, write the file. Then update `prototypes/index.md` (create if it does not
exist) — append one row to the vertical slice table: concept name, date, verdict,
and a link to the REPORT.md. Note whether this was a first-run slice or a re-run
after a PIVOT. The velocity log in this report is some of the most valuable data in
the project — cross-reference it with sprint estimates.

---

## Phase 7: Technical Director Review

**Review mode check:**
- `solo` → skip. Note: "TD-FEASIBILITY (slice) skipped — Solo mode."
- `lean` → skip (not a PHASE-GATE). Note: "TD-FEASIBILITY (slice) skipped — Lean mode."
- `full` → spawn `technical-director` via Task using gate **TD-FEASIBILITY**
  (`.claude/docs/director-gates.md`).

Pass: the full REPORT.md content, the validation question, server pillars and core
loop from `design/gdd/game-concept.md`, and the architecture layer structure.

The technical director evaluates the vertical slice result against the server's
design pillars and architecture, then confirms, modifies, or overrides the
recommendation. Their verdict is final. Update REPORT.md if the verdict differs.

---

## Phase 8: Summary and Next Steps

Output a summary: the validation question, velocity data, and final recommendation.
Link to `prototypes/[concept-name]-vertical-slice/REPORT.md`.

**If PROCEED:**
Your vertical slice validated the full server loop. The project is ready for
Production.

Recommended next steps:
- `/create-epics layer:foundation` — plan Foundation layer epics
- `/create-epics layer:core` — plan Core layer epics
- `/create-stories [epic-slug]` — break each epic into implementable stories
- `/sprint-plan` — plan the first sprint using velocity data from the slice
- `/gate-check pre-production` — formally advance the stage to Production

**Evidence note:** `/gate-check` will look for a documented slice run. At minimum, 1
documented end-to-end run with a REPORT.md showing PROCEED is required to pass the
gate. Runs under latency/failure injection give more reliable signal — cover the
reconnection and consistency paths before committing the full team to Production.

**If PIVOT:**

Before routing back to GDD revision, capture the carry-forward note. Ask these
two questions (plain text, one at a time):

1. "What systems held up at this quality level and should be preserved in the revised design?"
2. "What specifically failed — the core loop, the architecture, the netcode, or the persistence model?"

Ask: "May I write this to `prototypes/[concept-name]-vertical-slice/PIVOT-NOTE.md`?"

If yes, write the file with: what worked, what failed, the specific systems or
architecture decisions that need revision, and what the next slice should prove
differently. When `/vertical-slice` is next run after a PIVOT, check the
`prototypes/` directory for a `PIVOT-NOTE.md` — use it to frame the new validation
question and inform scope decisions.

- Revise affected GDDs with `/design-system [system]`
- Address architecture issues via `/architecture-decision`
- Then re-run `/vertical-slice` to validate the revised direction

**If KILL:**

Before abandoning the concept, confirm the verdict is sound:

- [ ] The authoritative loop cannot complete end to end even for a minimal session?
- [ ] State desyncs or writes are lost under latency/failure with no clear fix?
- [ ] 50%+ of runs fail at the same step after 2+ slice attempts?
- [ ] Architecture issues would require rebuilding more than 50% of what was built?
- [ ] This is the 3rd vertical slice attempt on the same concept?

If 2+ boxes apply → KILL verdict is sound. If 0–1 apply → one targeted PIVOT may recover the concept.

**Document the kill in `prototypes/GRAVEYARD.md`** (create if it doesn't exist).
Ask: "May I append this to `prototypes/GRAVEYARD.md`?" If yes, add one entry:

```
## [Concept Name] Vertical Slice — YYYY-MM-DD
- **Kill reason:** [what specifically prevented the authoritative loop from completing reliably]
- **What worked at slice quality:** [systems that held up]
- **What failed:** [core loop issue, architecture decision, netcode, or persistence blocker]
- **Next time:** [one specific change for the next time a similar concept is attempted]
```

- Return to `/brainstorm` with what you learned
- Or run `/prototype [new-concept]` to test a new direction cheaply first

---

### Important Constraints

- Vertical slice code must NEVER be refactored into production — it is reference only
- Production code must NEVER import from `prototypes/`
- If recommendation is PROCEED, production implementation is written from scratch
  using the slice as a design reference only
- Scope cuts are acceptable; quality cuts are not — a slice that skips real transport
  or persistence proves nothing
- Total effort: 1–3 weeks. If longer, scope is too large — cut the slice, not the quality.
- Day 3 sunk cost rule: if the full loop cycle is not demonstrable by then, stop and
  surface the blocker
- **Networked mechanics:** The slice must be exercised under injected latency and a
  forced disconnect — 0ms local behavior is misleading. The slice validates that the
  authoritative loop is complete and correct; reconnection, authority under delay, and
  state consistency must be tested with real transport plus a network-condition
  simulator (or real peers), not assumed.
