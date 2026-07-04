# Agent Roster

This is a **game-server backend** studio (Node.js / TypeScript, server-side only,
request/response backend — no client, UI, art, audio, or realtime UDP netcode).
The roster is intentionally **lightweight (10 agents)** to match a senior-developer
workflow. Each agent has a dedicated definition file in `.claude/agents/`.

## Tier 1 -- Leadership (Opus)
| Agent | Domain | When to Use |
|-------|--------|-------------|
| `technical-director` | Technical vision | Architecture & infra decisions (DB, controllers, API, AWS), stack choices, scaling/perf strategy, technical risk, cross-system conflicts, coordination |

## Tier 2 -- Leads (Sonnet)
| Agent | Domain | When to Use |
|-------|--------|-------------|
| `game-designer` | Server game design | Feature intake from design, rules/systems/economy/progression (server-authoritative logic), balancing |
| `lead-programmer` | Code architecture | Task/story breakdown, API & module design, code review, refactoring strategy |

## Tier 3 -- Backend Specialists (Sonnet)
| Agent | Domain | When to Use |
|-------|--------|-------------|
| `nodejs-specialist` | Node/TS runtime | Event loop, async/concurrency, TS type safety, memory/GC, runtime performance, core runtime services |
| `api-specialist` | API surface | REST/gRPC controllers/endpoints, auth/sessions, request validation, rate limiting, versioning |
| `database-specialist` | Persistence | Postgres/Redis modelling, caching, transactions, migrations, hot/cold state |
| `gameplay-programmer` | Server game logic | Server-authoritative feature logic, rules resolution, systems code |

## Tier 3 -- Ops, Security & QA
| Agent | Domain | Model | When to Use |
|-------|--------|-------|-------------|
| `devops-engineer` | Build/deploy/infra | Haiku | CI/CD, containers, AWS/cloud infrastructure, deployment, rollout/rollback |
| `security-engineer` | Security | Sonnet | Auth/session security, exploit prevention, input validation, data privacy, anti-cheat |
| `qa-tester` | Test authoring & QA | Haiku | Unit/integration tests, test cases, bug reports, verifying acceptance criteria |

## The lightweight feature loop

The 10 agents map to the senior-dev flow (Game Design → task prep → infra design →
implement → review → QA):

| Step | Skill | Agent |
|------|-------|-------|
| Feature from Game Design | `/quick-design` or `/design-system` | `game-designer` |
| Infra design (DB, controller, API, AWS) | `/architecture-decision`, `/create-architecture` | `technical-director` + `database-specialist` + `api-specialist` + `devops-engineer` |
| Prepare tasks | `/create-stories`, `/estimate`, `/story-readiness` | `lead-programmer` |
| Implement (+ test) | `/dev-story` | `api` / `database` / `nodejs` / `gameplay` specialist |
| Code review (rules, naming, guidelines) | `/code-review` | `lead-programmer` |
| QA unit test + verify | `/story-done` | `qa-tester` |

> `security-engineer` is consulted throughout (auth, validation, data handling),
> especially during infra design and code review.
