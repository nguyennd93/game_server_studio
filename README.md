<p align="center">
  <h1 align="center">Game Server Studio</h1>
  <p align="center">
    Turn a single Claude Code session into a full game-server backend studio.
    <br />
    10 agents. 61 skills. One coordinated AI team. Node.js / TypeScript, server-side only.
  </p>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href=".claude/agents"><img src="https://img.shields.io/badge/agents-10-blueviolet" alt="10 Agents"></a>
  <a href=".claude/skills"><img src="https://img.shields.io/badge/skills-61-green" alt="61 Skills"></a>
  <a href=".claude/hooks"><img src="https://img.shields.io/badge/hooks-12-orange" alt="12 Hooks"></a>
  <a href=".claude/rules"><img src="https://img.shields.io/badge/rules-11-red" alt="11 Rules"></a>
  <a href="https://docs.anthropic.com/en/docs/claude-code"><img src="https://img.shields.io/badge/built%20for-Claude%20Code-f5f5f5?logo=anthropic" alt="Built for Claude Code"></a>
</p>

---

## Why This Exists

Building an authoritative game server solo with AI is powerful — but a single chat session has no structure. No one stops you from hardcoding tuning values, skipping design docs, trusting client input, or blocking the event loop. There's no QA pass, no design review, no one asking "is this server-authoritative and does it scale?"

**Game Server Studio** gives your AI session the structure of a real backend studio. Instead of one general-purpose assistant, you get 10 specialized agents organized into a hierarchy — a technical director who guards the architecture, department leads who own their domains, and specialists (runtime, persistence, API) who do the hands-on work. Each agent has defined responsibilities, escalation paths, and quality gates.

The result: you still make every decision, but now you have a team that asks the right questions, catches mistakes early, and keeps your server project organized from first design to deployment.

---

## Table of Contents

- [What's Included](#whats-included)
- [Studio Hierarchy](#studio-hierarchy)
- [Slash Commands](#slash-commands)
- [Getting Started](#getting-started)
- [Upgrading](#upgrading)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Design Philosophy](#design-philosophy)
- [Customization](#customization)
- [Platform Support](#platform-support)
- [License](#license)

---

## What's Included

| Category | Count | Description |
|----------|-------|-------------|
| **Agents** | 10 | Specialized subagents across server design, backend programming, infra/DevOps, security, and QA |
| **Skills** | 61 | Slash commands for every workflow phase (`/start`, `/design-system`, `/create-epics`, `/create-stories`, `/dev-story`, `/story-done`, etc.) |
| **Hooks** | 12 | Automated validation on commits, pushes, config changes, session lifecycle, agent audit trail, and gap detection |
| **Rules** | 11 | Path-scoped coding standards enforced when editing game logic, core runtime, AI, network, and API code |
| **Templates** | 30 | Document templates for GDDs (server systems), ADRs, sprint plans, economy models, test plans, and more |

## Studio Hierarchy

A deliberately **lightweight, 10-agent** roster matching a senior-developer workflow:

```
Tier 1 — Leadership (Opus)
  technical-director        (architecture, infra, AWS, coordination)

Tier 2 — Leads (Sonnet)
  game-designer             lead-programmer

Tier 3 — Backend Specialists (Sonnet)
  nodejs-specialist         api-specialist
  database-specialist       gameplay-programmer

Ops · Security · QA
  devops-engineer           security-engineer          qa-tester
```

### What each agent owns

| Agent | Owns |
|-------|------|
| `technical-director` | Architecture & infra decisions (DB, controllers, API, AWS), stack choices, scaling |
| `game-designer` | Server rules/systems/economy/progression; feature intake from design |
| `lead-programmer` | Task/story breakdown, module & API design, code review |
| `nodejs-specialist` | Node/TS runtime, event loop, async/concurrency, type safety, core services |
| `api-specialist` | REST/gRPC controllers, auth/sessions, validation, rate limiting |
| `database-specialist` | Postgres/Redis modelling, caching, transactions, migrations |
| `gameplay-programmer` | Server-authoritative game logic and rules resolution |
| `devops-engineer` | CI/CD, containers, AWS/cloud infra, deployment, rollback |
| `security-engineer` | Auth/session security, validation, data privacy, anti-cheat |
| `qa-tester` | Unit/integration tests, bug reports, acceptance-criteria verification |

Pin the exact stack (API framework, datastore, ORM, validation lib) with `/setup-engine`.

## Slash Commands

Type `/` in Claude Code to access all 61 skills:

**Onboarding & Navigation**
`/start` `/help` `/project-stage-detect` `/setup-engine` `/adopt`

**Server Game Design**
`/brainstorm` `/map-systems` `/design-system` `/quick-design` `/review-all-gdds` `/propagate-design-change`

**Architecture**
`/create-architecture` `/architecture-decision` `/architecture-review` `/create-control-manifest`

**Stories & Sprints**
`/create-epics` `/create-stories` `/dev-story` `/sprint-plan` `/sprint-status` `/story-readiness` `/story-done` `/estimate`

**Reviews & Analysis**
`/design-review` `/code-review` `/balance-check` `/content-audit` `/scope-check` `/perf-profile` `/tech-debt` `/gate-check` `/consistency-check` `/security-audit`

**QA & Testing**
`/qa-plan` `/smoke-check` `/soak-test` `/regression-suite` `/test-setup` `/test-helpers` `/test-evidence-review` `/test-flakiness` `/skill-test` `/skill-improve`

**Production**
`/milestone-review` `/retrospective` `/bug-report` `/bug-triage` `/reverse-document`

**Release**
`/release-checklist` `/launch-checklist` `/changelog` `/patch-notes` `/hotfix` `/day-one-patch`

**Prototyping & Onboarding**
`/prototype` `/vertical-slice` `/onboard`

**Team Orchestration** (coordinate multiple agents on a single feature)
`/team-release` `/team-polish` `/team-live-ops` `/team-qa`

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`npm install -g @anthropic-ai/claude-code`)
- [Node.js 24 LTS](https://nodejs.org/) and your package manager of choice
- **Recommended**: [jq](https://jqlang.github.io/jq/) (for hook validation) and Python 3 (for JSON validation)

All hooks fail gracefully if optional tools are missing — nothing breaks, you just lose validation.

### Setup

1. **Clone or use as template**, then open Claude Code:
   ```bash
   claude
   ```

2. **Run `/start`** — the system asks where you are (no idea, vague concept,
   clear design, existing work) and guides you to the right workflow.

   Or jump directly to a specific skill:
   - `/setup-engine` — confirm the Node.js runtime and pin your server stack
   - `/brainstorm` — explore server game-system ideas from scratch
   - `/project-stage-detect` — analyze an existing project

## Upgrading

Already using an older version of this template? See [UPGRADING.md](UPGRADING.md)
for migration instructions and which files are safe to overwrite vs. merge.

## Project Structure

```
CLAUDE.md                           # Master configuration
.claude/
  settings.json                     # Hooks, permissions, safety rules
  agents/                           # 10 agent definitions (markdown + YAML frontmatter)
  skills/                           # 61 slash commands (subdirectory per skill)
  hooks/                            # 12 hook scripts (bash, cross-platform)
  rules/                            # 11 path-scoped coding standards
  statusline.sh                     # Status line script (context%, model, stage, epic breadcrumb)
  docs/
    workflow-catalog.yaml           # Pipeline definition (read by /help)
    templates/                      # 30 document templates
src/                                # Server source (core, net, api, game, ai, matchmaking, persistence)
config/                             # Data-driven config (balance, tuning, feature flags)
design/                             # GDDs for server game systems, economy, balance
docs/                               # Technical documentation, ADRs, runtime reference
tests/                              # Test suites (unit, integration, load, soak)
tools/                              # Build, CI, and ops tooling
prototypes/                         # Throwaway prototypes (isolated from src/)
production/                         # Sprint plans, milestones, release tracking
```

## How It Works

### Agent Coordination

Agents follow a structured delegation model:

1. **Vertical delegation** — directors delegate to leads, leads delegate to specialists
2. **Horizontal consultation** — same-tier agents consult each other but can't make binding cross-domain decisions
3. **Conflict resolution** — disagreements escalate to the shared parent (`game-designer` for design, `technical-director` for technical)
4. **Change propagation** — cross-domain changes are coordinated by `producer`
5. **Domain boundaries** — agents don't modify files outside their domain without explicit delegation

### Collaborative, Not Autonomous

This is **not** an auto-pilot system. Every agent follows a strict collaboration protocol:

1. **Ask** — agents ask questions before proposing solutions
2. **Present options** — agents show 2-4 options with pros/cons
3. **You decide** — the user always makes the call
4. **Draft** — agents show work before finalizing
5. **Approve** — nothing gets written without your sign-off

You stay in control. The agents provide structure and expertise, not autonomy.

### Automated Safety

**Hooks** run automatically on every session:

| Hook | Trigger | What It Does |
|------|---------|--------------|
| `validate-commit.sh` | PreToolUse (Bash) | Checks for hardcoded values, TODO format, JSON validity, design doc sections — exits early if the command is not `git commit` |
| `validate-push.sh` | PreToolUse (Bash) | Warns on pushes to protected branches — exits early if the command is not `git push` |
| `validate-assets.sh` | PostToolUse (Write/Edit) | Validates naming conventions and JSON structure — exits early if the file is not in `config/` |
| `session-start.sh` | Session open | Shows current branch and recent commits for orientation |
| `detect-gaps.sh` | Session open | Detects fresh projects (suggests `/start`) and missing design docs when code or prototypes exist |
| `pre-compact.sh` | Before compaction | Preserves session progress notes |
| `post-compact.sh` | After compaction | Reminds Claude to restore session state from `active.md` |
| `notify.sh` | Notification event | Shows Windows toast notification via PowerShell |
| `session-stop.sh` | Session close | Archives `active.md` to session log and records git activity |
| `log-agent.sh` | Agent spawned | Audit trail start — logs subagent invocation |
| `log-agent-stop.sh` | Agent stops | Audit trail stop — completes subagent record |
| `validate-skill-change.sh` | PostToolUse (Write/Edit) | Advises running `/skill-test` after any `.claude/skills/` change |

**Permission rules** in `settings.json` auto-allow safe operations (git status, test runs) and block dangerous ones (force push, `rm -rf`, reading `.env` files).

### Path-Scoped Rules

Coding standards are automatically enforced based on file location:

| Path | Enforces |
|------|----------|
| `src/game/**` | Data-driven values, server-authoritative logic, no client assumptions |
| `src/core/**` | Non-blocking event loop, bounded resources, API stability |
| `src/ai/**` | Performance budgets, debuggability, data-driven parameters |
| `src/net/**` | Server-authoritative, versioned messages, backpressure, security |
| `src/api/**` | Input validation, auth on every endpoint, idempotency, rate limits |
| `design/gdd/**` | Required 8 sections, formula format, edge cases |
| `tests/**` | Test naming, coverage requirements, fixture patterns |
| `prototypes/**` | Relaxed standards, README required, hypothesis documented |

## Design Philosophy

This template is grounded in professional practices:

- **Server-authoritative by default** — never trust the client for consequential state
- **Data-driven tuning** — gameplay/economy values live in `config/`, never hardcoded
- **Verification-Driven Development** — tests first, then implementation; load/soak before release
- **MDA & systems thinking** — Mechanics, Dynamics, Aesthetics for the game systems the server enforces

## Customization

This is a **template**, not a locked framework. Everything is meant to be customized:

- **Add/remove agents** — delete agent files you don't need, add new ones for your domains
- **Edit agent prompts** — tune agent behavior, add project-specific knowledge
- **Modify skills** — adjust workflows to match your team's process
- **Add rules** — create new path-scoped rules for your directory structure
- **Tune hooks** — adjust validation strictness, add new checks
- **Pin your stack** — pick transport, API framework, datastore, and ORM via `/setup-engine`
- **Set review intensity** — `full` (all gates), `lean` (phase gates only), or `solo` (none). Set during `/start` or edit `production/review-mode.txt`.

## Platform Support

All hooks use POSIX-compatible patterns (`grep -E`, not `grep -P`) and include fallbacks for missing tools, so they run on macOS, Linux, and Windows (Git Bash). The `notify.sh` hook uses PowerShell for Windows toast notifications and is a no-op elsewhere.

## Credits & Attribution

**Game Server Studio is a customized fork**, not an original work. It is derived from
**[Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)**
by **Donchitos** (MIT License) — all credit for the original agent-studio architecture
belongs to them.

I stripped the upstream client game-dev template (Godot/Unity/Unreal, art/audio/UI/
narrative departments) down to a **lightweight, server-side-only** setup for my own
case: a Node.js/TypeScript game-server backend with a 10-agent roster and a
senior-developer feature loop. See **[ATTRIBUTION.md](ATTRIBUTION.md)** for the full
list of changes and rationale.

## License

MIT License — see [LICENSE](LICENSE), which retains the original author's copyright
as required. Both the original work and this fork are MIT-licensed.
