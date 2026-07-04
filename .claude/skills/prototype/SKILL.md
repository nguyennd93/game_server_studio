---
name: prototype
description: "Concept prototype — validate the core server idea is worth designing before writing GDDs. Run right after /brainstorm and /setup-engine. Routes to Script, Server, or Model path based on what's uncertain (rules/economy vs netcode/session vs balance). Produces a throwaway build and a PROCEED/PIVOT/KILL verdict."
argument-hint: "[concept-description] [--path script|server|model] [--review full|lean|solo] [--spike]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion
model: sonnet
agent: gameplay-programmer
isolation: worktree
---

## Purpose

This is the **concept prototype** — a fast, throwaway build that answers one question:
*"Is this core server idea actually worth building?"* — is the core loop interesting,
does the netcode/session model hold up, is the economy/progression sound?

**Default use** — run right after `/brainstorm` and `/setup-engine`, before writing
GDDs or architecture docs. Its verdict determines whether the concept is worth the
investment of full design documentation.

**Mid-production?** You can also run this at any stage to test a specific mechanic,
netcode approach, or technical question. Pass `--spike` to activate spike mode: a
lightweight ~4-hour build with no GDD prerequisites and no phase gate implications.

**Already have GDDs and architecture complete?** To validate the full authoritative
flow (client-stub → matchmaking → session → persistence) before committing to
Production, run `/vertical-slice` instead.

---

## Phase 1: Define the Question

Resolve the review mode (once, store for all gate spawns this run):
1. If `--review [full|lean|solo]` was passed → use that
2. Else read `production/review-mode.txt` → use that value
3. Else → default to `lean`

**Check for spike mode:** If `--spike` was passed, skip to the **Spike Mode** section
at the bottom of this skill.

Otherwise, use `AskUserQuestion` to confirm intent before proceeding:

- **Prompt**: "How would you like to use this prototype session?"
- **Options**:
  - `Prototype this concept` — build a throwaway build to validate the core server idea before writing GDDs (1–3 days)
  - `Skip — concept already proven` — I have enough evidence this works; log it and proceed directly to design
  - `Mid-production spike` — I'm already in Production and want to test a specific mechanic or technical question quickly (~4 hours, no phase gate implications)

**If "Skip — concept already proven":**
Ask (plain text, not a widget): "What evidence do you have that the concept works?"
Record the one-line answer, then stop. Note: "Concept prototype skipped — evidence:
[answer]." Suggest next step: `/map-systems` or `/design-system [system]`.

**If "Mid-production spike"**: skip to the **Spike Mode** section below.

**If "Prototype this concept"**: continue with Phase 1 below.

---

**A note on prototype strategy:** Building 2-3 concept variants and letting the best
one win is far more likely to succeed than iterating one concept until it works. This
is your first prototype, not necessarily your only one. If this prototype produces a
PIVOT verdict, consider whether to refine this concept OR start fresh with a different
angle on the same server idea and prototype that instead.

Read the concept description from the argument. Before building anything, define
the **falsifiable hypothesis** this prototype must answer:

> *"If [the server does X], then [measurable outcome Y] — we will know this is true if [signal Z]."*

Good: "If matchmaking pairs players by rating within a widening window, queue times
stay under 15s at 200 concurrent players while match quality stays within ±100 rating —
we'll know by running a simulated queue of 200 synthetic players and measuring both."

Bad: "Is this fun?" ← not testable, not falsifiable.

**If the concept is too vague to form a hypothesis, stop here.** Ask the user to
narrow the question before proceeding. A prototype without a clear question wastes time.

Also ask: **"What is the riskiest assumption in this concept?"** That is the first
thing the prototype should test — not the easiest part, the riskiest. For a game
server the riskiest assumption is usually one of: netcode/authority feel under
latency, economy/exploit resistance, matchmaking quality, or per-tick throughput.

---

## Phase 2: Load Concept Context

Read `design/gdd/game-concept.md` if it exists. Extract:
- Core loop (the moment-to-moment server flow being tested)
- Session/multiplayer model and concurrency target
- Persistence/economy scope

Read `CLAUDE.md` and `.claude/docs/technical-preferences.md` for the runtime and
stack in use (transport, datastore, DB access, validation).

---

## Phase 3: Choose the Prototype Path

Select the prototype path. If `--path [script|server|model]` was passed, use that.
Otherwise, use this quick-reference first, then read the full path details below:

| What's uncertain | Recommended path | Key reason |
|------------------|-----------------|------------|
| Economy sinks/faucets, progression pacing | **Model** or **Script** | Validate the math before code; balance is the point, not latency |
| Rules / state machine / turn resolution | **Script** | Deterministic logic — a headless harness proves correctness fast |
| Matchmaking quality / queue behavior | **Script** (synthetic players) | Simulate a population; measure queue time and match quality |
| Netcode feel / authority under latency | **Server** | Real transport + stub client; latency IS the hypothesis |
| Authoritative session loop / tick rate | **Server** | Must run the real tick loop to observe it |
| End-to-end flow (queue → session → persist) | **Server** | Only a running server proves the wiring |
| Anti-cheat / exploit resistance | **Script** → **Server** | Reason on paper, then try to break the running server |
| Throughput / connection ceiling | **Server** (load harness) | Measure real numbers under synthetic load |

**Rule of thumb:** "Is this logic/economy correct?" → Script or Model. "Does the
netcode/session hold up under real transport and latency?" → Server. "Are these
economy/progression numbers balanced?" → Model first.

### Path: Script (throwaway Node/TS harness)

**Best for:** Rules engines, turn/state resolution, economy simulations, progression
curves, matchmaking logic, loot tables, anti-cheat reasoning. Anything where the
question is "is this logic correct / interesting?" and latency is not the point.

**Reliability:** ~85–90% one-shot. A single self-contained TypeScript file (run with
`tsx` or `node --experimental-strip-types`) that simulates the system deterministically
and prints results — no network, no datastore, no framework.

**Limitation — a local script cannot validate networked feel.** It proves the rules
are internally consistent and the numbers behave. It cannot tell you whether the game
feels responsive under real network latency. If netcode feel is the hypothesis, use
the Server path.

**Technique — synthetic populations:** For matchmaking, economy, or progression,
generate hundreds/thousands of synthetic players and run the system over many
simulated ticks/rounds. Seed the RNG for determinism and log aggregate metrics
(queue time distribution, match-quality spread, currency inflation, time-to-level).

**Output:** A single `prototype.ts` (plus a short `RESULTS.md` of the metrics it printed)
in `prototypes/[name]-concept/`, runnable with one command.

### Path: Server (minimal Node/TS server + stub client)

**Best for:** Netcode, authoritative session loops, tick-rate feel, matchmaking →
session → persistence wiring, throughput, and anything where behavior under real
transport and latency IS the hypothesis.

**Reliability:** ~50–60% one-shot. Expect 2–4 rounds of iteration — this is normal,
not a failure.

**Shape of the build:**
1. A minimal authoritative server using the project's chosen transport (or the
   simplest one that answers the question — e.g., raw `ws`), with just the loop under test
2. A **stub client** — a headless Node script or tiny CLI that connects, sends
   intents, and logs what the server returns (no real game client, no UI)
3. Optional **latency injection** — throttle/delay messages to observe behavior at
   e.g. 80ms RTT, since 0ms local feel is misleading for networked mechanics

This path is a multi-turn collaborative loop:
1. Agent writes the server + stub client
2. User runs both (`node server`, `node client`) and reports output/errors
3. Agent fixes and iterates

**Sunk cost rule:** If the user has been iterating for more than 2 hours without a
running end-to-end exchange, stop. The scope is too large or the question is wrong.
Reframe the hypothesis and simplify aggressively, or drop to the Script path.

**Output:** A minimal runnable server + stub-client pair in `prototypes/[name]-concept/`,
with a README describing how to run it.

### Path: Model (spreadsheet / written simulation)

**Best for:** Economy balance (sinks vs faucets), progression pacing, resource curves,
degenerate-strategy analysis — anything where you need to validate numbers and rules
before writing any code.

**Reliability:** 100%. No code, no server, no install.

**Limitation — cannot validate runtime behavior.** A model proves the economy math
and rule interactions are sound on paper. It cannot tell you whether the running
server sustains the tick rate or whether the netcode feels right.

**Model protocol:**
1. Write the rules and formulas explicitly (currencies, sources, sinks, rates, caps).
2. Simulate N rounds/days by hand or in a spreadsheet, tracking every quantity.
3. Look for runaway inflation/deflation, dominant strategies, dead resources, and
   pacing walls. If a single strategy dominates, the ruleset is broken — redesign
   before writing code.

**Output:** A `model.md` (rules + formulas) and a `simulation-log.md` (one full worked
simulation showing the numbers evolving) in `prototypes/[name]-concept/`.

---

Assess which path best fits the hypothesis, then use `AskUserQuestion` with your
recommendation pre-stated:

- **Prompt**: "Which prototype path would you like to use? (Based on your concept, I'd recommend [path] — [one sentence reason].)"
- **Options**:
  - `Script — throwaway Node/TS harness` — rules, economy, matchmaking, progression logic. Deterministic, ~85–90% reliable. Cannot validate networked feel.
  - `Server — minimal server + stub client` — netcode, session loop, end-to-end wiring, throughput. 50–60% one-shot; 2–4 iteration rounds are normal. Validates behavior under real transport.
  - `Model — spreadsheet / written simulation` — economy balance, progression pacing, degenerate-strategy analysis. 100% reliable. Cannot validate runtime behavior.

---

## Phase 4: Plan the Prototype

Define in 3–5 bullet points the minimum viable prototype:

- What is the falsifiable hypothesis?
- What is the riskiest assumption — and how does this prototype test it first?
- What is the absolute minimum needed to answer the question?
- What is explicitly cut? (auth, real datastore, error handling, scaling, observability, real client — all of it, unless it IS the hypothesis)

**Scope constraint:** A concept prototype tests ONE system or interaction — not the
whole server. If scope covers more than one, cut it down. When in doubt, cut more.

Present this plan to the user before building. Get confirmation before proceeding.

Once confirmed, write a session checkpoint to `production/session-state/active.md`
(create `production/session-state/` if it does not exist). Include: concept name,
hypothesis, path chosen, scope bullet points, and current phase ("Phase 5 —
Implement"). This lets the next session resume without starting over if the session
ends mid-build — especially important for multi-day Server path work.

---

## Phase 5: Implement

Ask: "May I create the prototype directory at `prototypes/[concept-name]-concept/`
and begin implementation?"

If yes, create the directory. Every file must begin with:

```
// PROTOTYPE - NOT FOR PRODUCTION
// Question: [Core question being tested]
// Date: [Current date]
```

Standards are intentionally relaxed:

- Hardcode values freely
- Use in-memory stubs instead of real datastores (a `Map` instead of Postgres/Redis)
- Skip auth and error handling entirely
- Use the simplest transport/approach that answers the question
- Copy code rather than importing from production
- No architecture, no patterns, no abstractions

**Do not add polish.** No auth, no admin endpoints, no metrics dashboards, no real
persistence unless persistence IS the hypothesis. Every addition beyond the
hypothesis is waste.

**Testing AI, matchmaking, or complex system behavior before writing the real code?**
Use the **Wizard of Oz** technique: drive the system's decisions by hand (or with a
trivial stub) while observing whether the design produces the behavior you want. This
validates whether the design *is right* before you invest in the real algorithm.

### Server path: multi-turn loop

After writing the initial server + stub client:

> "The prototype server and stub client are written. Run them now (start the server,
> then run the client). If there are errors, paste them here and I'll fix them. If it
> runs, describe what the client observed and whether it answers the question. If
> netcode feel is the point, run with latency injection enabled."

Iterate until the exchange is working. Each loop:
1. User runs → reports errors or observations
2. Agent fixes errors or adjusts the loop/logic
3. Repeat until it answers the question or the sunk cost rule triggers

### Script path: single output

Write a single `prototype.ts` to `prototypes/[concept-name]-concept/`. It must run
with one command (`tsx prototype.ts` or equivalent) and print the metrics that answer
the hypothesis. Seed any RNG for determinism.

### Model path: document + log

Write `prototypes/[concept-name]-concept/model.md` (rules + formulas) and
`prototypes/[concept-name]-concept/simulation-log.md` (one complete worked simulation
with every quantity tracked round by round).

---

## Phase 6: Results Debrief

The prototype is built. Now capture what it actually showed. Do NOT skip to report
generation — the report is only as good as the observations you collect here.

**For Script path:** Say exactly this:
> "Run `prototype.ts` and read the metrics it prints (and `RESULTS.md`). Look at the
> numbers against the hypothesis — do they hold? Come back with what you saw."

**For Server path:** The multi-turn iteration loop already captured errors and behavior.
Now ask for the overall assessment:
> "Now that it runs end to end — exercise it a few times (with latency injection if
> feel is the point). Come back when you have a read on whether it answers the question."

**For Model path:** Say exactly this:
> "Read through `model.md` and walk the `simulation-log.md`. Check for runaway
> inflation, dominant strategies, or dead resources. Come back when you've seen one
> full simulation play out."

Once the user returns, ask these questions **one at a time** — wait for each answer
before asking the next:

1. **Hypothesis check:**
   > "The hypothesis was: [restate from Phase 1]. Did it hold up — CONFIRMED,
   > PARTIALLY CONFIRMED, or REFUTED? Tell me what the numbers/behavior showed."

2. **Best signal:**
   > "What was the clearest sign it's working? Be specific — a metric, a behavior, a number."

3. **Worst signal:**
   > "What was the most broken or concerning result? Be specific — not 'it felt off'
   > but 'queue time blew up to 40s past 150 players' or 'currency inflated 3x over 100 rounds'."

4. **Surprise:**
   > "Did anything happen that you didn't expect — good or bad?"

5. **Verdict:**
   > "PROCEED, PIVOT, or KILL — and one sentence why."

Collect all answers before moving to report generation. If any answer is vague, ask a
follow-up: "Can you be more specific? What exactly was the number/behavior?" Precise
observations make the report useful. Vague ones make it useless.

---

## Phase 7: Generate Prototype Report

Read `.claude/docs/templates/prototype-report.md` to get the report structure.
Fill in every section based on what was observed during this session. Replace all
placeholder text with real observations — no generic filler.

Ask: "May I write this report to `prototypes/[concept-name]-concept/REPORT.md`?"

If yes, write the file. Then update `prototypes/index.md` (create if it does not
exist) — append one row to the concept prototype table: concept name, date, path
used, verdict (PROCEED/PIVOT/KILL), and a link to the REPORT.md. If a PIVOT chain
exists (prior PIVOT-NOTE.md in a related concept folder), note the chain. This file
is the project's complete history of what was tried and what was learned.

---

## Phase 8: Technical Director Review

**Review mode check:**
- `solo` → skip. Note: "TD-FEASIBILITY (prototype) skipped — Solo mode."
- `lean` → skip. Note: "TD-FEASIBILITY (prototype) skipped — Lean mode."
- `full` → spawn `technical-director` via Task using gate **TD-FEASIBILITY**
  (`.claude/docs/director-gates.md`) if `design/gdd/game-concept.md` exists with
  server pillars defined. If pillars are not yet defined, note: "TD-FEASIBILITY
  skipped — server pillars not yet defined at concept prototype stage."

Pass: the full REPORT.md content, the original hypothesis, and server pillars /
core loop from `design/gdd/game-concept.md`.

The technical director evaluates the result against the server's design pillars and
technical feasibility and confirms, modifies, or overrides the recommendation. Their
verdict is final. Update REPORT.md if the verdict differs.

---

## Phase 9: Summary and Next Steps

Output a summary: the hypothesis, the result, and the final recommendation.
Link to `prototypes/[concept-name]-concept/REPORT.md`.

**If PROCEED:**
Your concept prototype validated the core idea. Now design it properly, informed by
what you just learned.

Recommended path (in order):
1. `/design-review design/gdd/game-concept.md` — validate the concept doc against what the prototype revealed
2. `/gate-check` — confirm readiness to advance to Systems Design
3. `/map-systems` — decompose the concept into all server systems
4. `/design-system [system]` — GDD for each MVP system; use prototype learnings
   in the Formulas and Tuning Knobs sections
5. `/review-all-gdds` — cross-system consistency check

**Note:** If you used the Script or Model path and netcode feel is still uncertain,
consider a quick Server path prototype targeting latency behavior before writing GDDs.

**If PIVOT:**

Before routing to the next prototype, capture the carry-forward note. Ask these
two questions (plain text, one at a time):

1. "What specifically worked in this prototype that we should preserve in the next version?"
2. "What is the single most important thing to change?"

Ask: "May I write this to `prototypes/[concept-name]-concept/PIVOT-NOTE.md`?"

If yes, write the file with: original hypothesis, what to keep, what to change, and
the revised hypothesis for the next prototype. When `/prototype` is next run, check
`prototypes/` for any `PIVOT-NOTE.md` files — if found, read them and use the
revised hypothesis as the starting point rather than forming one from scratch.

- Run `/prototype [revised-concept]` to test the adjusted direction
- Or `/brainstorm [hint]` if the concept needs more fundamental rethinking

**If KILL:**

Before moving on, run this check to confirm the verdict is sound and not temporary frustration:

- [ ] Core loop/economy still broken or uninteresting after 2+ prototype rounds?
- [ ] No promising signal (a metric trending right, an interaction that clearly works) in any run?
- [ ] 3+ PIVOT iterations on the same concept with no clear improvement?
- [ ] Concept only works with unrealistic assumptions (no latency, no exploits, infinite scale)?
- [ ] Building this feels like obligation, not conviction?

If 2+ boxes apply → KILL verdict is sound. If 0–1 apply → consider one more focused PIVOT before killing.

**Document the kill in `prototypes/GRAVEYARD.md`** (create if it doesn't exist).
Ask: "May I append this concept to `prototypes/GRAVEYARD.md`?" If yes, add one entry:

```
## [Concept Name] — YYYY-MM-DD
- **Kill reason:** [specific blocker — not "it was boring" but "matchmaking never converged above 150 players"]
- **What worked:** [2-3 things worth carrying forward to future concepts]
- **What failed:** [the specific system, rule, or scaling issue]
- **Next time:** [one explicit action to try differently on a similar concept]
```

This file exists so the same mistake doesn't get made twice on the next concept.

- Run `/brainstorm open` or `/brainstorm [new-hint]` to explore a different concept
- The prototype report is the deliverable — no further action needed

---

## Spike Mode

**Triggered by:** `--spike` flag OR "Mid-production spike" entry choice in Phase 1.

**Purpose:** Test a specific technical or design question mid-production, without
the overhead of a full concept prototype workflow. No GDD prerequisites. No phase
gate implications. Hard cap: ~4 hours.

**When to use:**
- You're in Production and want to test whether a new mechanic/rule should be added
- You're unsure if a technical approach (a transport option, a schema shape, a
  caching strategy) will work before building it properly
- A design change is being considered and you want a quick before/after comparison
- A GDD system is proving harder than expected and you want to prototype the hard part
- You need to confirm the server can sustain the required throughput/tick rate before
  writing gameplay code (**performance spike** — see below)

**Spike Mode workflow (replaces Phases 1–9):**

1. **Define the spike question** (plain text, not a widget): "What specific question does this spike answer? Give me one sentence: 'Can we [do X] using [approach Y]?'"

2. **Choose path** — same AskUserQuestion widget as Phase 3 (Script / Server / Model).

3. **Scope** — maximum 2-3 bullet points. One system, one technical question, nothing else.

4. **Build** — same relaxed standards as concept prototype. Hard cap: 4 hours. If not demonstrable in 4 hours, the question is too large. Split it.

5. **Observe and decide** — no formal debrief. Ask: "Did the spike answer the question? YES or NO, and why in one sentence."

6. **Write a spike note** (not a full report) to `prototypes/[concept-name]-spike-[date]/SPIKE-NOTE.md`:
   - Question tested
   - Result (YES it works / NO it doesn't / PARTIAL — needs more investigation)
   - What to do next (add to current sprint / investigate further / abandon the idea)

7. **Update `production/session-state/active.md`** to clear the spike and return to the current sprint state.

**No director gate. No phase gate. No PROCEED/PIVOT/KILL.** Spike results inform
decisions; they don't make them.

**Performance spike (special case):** If the server involves demanding load — high
tick rate, thousands of concurrent connections, heavy per-tick simulation, large
transactional throughput — run a performance spike before writing gameplay code to
confirm the target hardware can sustain it. This is distinct from other spikes:
- The question is "can one instance sustain [N] concurrent sessions at [T] Hz on
  [target hardware]?" not "does this mechanic feel good?"
- The output is a benchmark number (throughput, p99 latency, memory), not a verdict
- No game logic is needed — just a load harness driving the maximum intended load
  (synthetic connections, message rate, transaction rate) at once
- Build time stays within the ~4-hour cap; the spike is setting up the load, not the game
- If the answer is NO at this scope, it's an architecture or scope constraint that
  affects everything downstream — better to surface it now than during Sprint 8

---

### Important Constraints

- Prototype code must NEVER import from production source files
- Production code must NEVER import from prototype directories
- If the recommendation is PROCEED, production implementation is written from
  scratch — prototype code is never refactored into production
- Total effort is hard-capped at 1 day (concept prototypes test one system)
- Test ONE system or interaction — if scope grows, stop and simplify the question
- No polish. No auth, no real datastore, no observability unless it IS the hypothesis
- If stuck after 2 hours of Server iteration, reframe the question or drop to Script
- **3 PIVOT iterations → force a KILL decision.** If this is the third PIVOT on the
  same concept, the concept likely doesn't work. Ask: "Is this the right idea, or am
  I in the sunk cost trap?" A fresh concept will almost always beat a fourth iteration.
- Building 2-3 different concept variants and picking the best one beats iterating one
  concept to death.
- **Networked mechanics:** A Script/Model prototype cannot validate netcode feel.
  Latency fundamentally changes how authority, prediction, and reconciliation behave —
  a system running at 0ms local will behave entirely differently at 80ms RTT. Use
  Script/Model to prove the logic/economy is sound; use the Server path with latency
  injection (real peers or a throttle/network-condition simulator) to prove it holds
  up under real conditions.
