# Agent Coordination and Delegation Map

**Lightweight game-server backend studio (Node.js / TypeScript, 10 agents).**

## Organizational Hierarchy

```
                        [Human Developer — Studio Lead]
                                    |
                          technical-director
                    (architecture, infra, AWS, coordination)
                                    |
                 +------------------+------------------+
                 |                                     |
           game-designer                        lead-programmer
      (server rules/systems/economy)     (task breakdown, code review)
                                                       |
                    +----------------+----------------+----------------+
                    |                |                |                |
             nodejs-specialist  api-specialist  database-specialist  gameplay-programmer
             (runtime/core)      (controllers/API) (persistence)       (game logic)

   Ops / Security / QA (consulted throughout):
     devops-engineer     -- CI/CD, containers, AWS/cloud infra, deployment
     security-engineer   -- auth/session security, validation, data privacy
     qa-tester           -- unit/integration tests, bug reports, criteria verification
```

## Delegation Rules

| From | Can Delegate To |
|------|----------------|
| technical-director | lead-programmer, devops-engineer, security-engineer, and any specialist for scoped work |
| game-designer | (advises; hands specs to lead-programmer for breakdown) |
| lead-programmer | nodejs-specialist, api-specialist, database-specialist, gameplay-programmer |
| security-engineer | api-specialist (auth), database-specialist (data-at-rest), reviews all |

## Escalation Paths

| Situation | Escalate To |
|-----------|------------|
| Design intent unclear / feature scope | game-designer |
| Game design vs technical feasibility | technical-director |
| Code architecture disagreement | technical-director |
| Infra / AWS / scaling decision | technical-director (with devops-engineer + database-specialist) |
| Security / authority concern | security-engineer flags, technical-director decides |
| Quality gate disagreement | qa-tester flags, lead-programmer / technical-director decides |

## The Feature Loop (primary workflow)

```
1. game-designer      -- Hands the feature; captured via /quick-design (or /design-system)
2. technical-director -- Infra design discussion (DB, controllers, API, AWS); ADR via /architecture-decision
   + database-specialist, api-specialist, devops-engineer, security-engineer
3. lead-programmer    -- Breaks the feature into stories (/create-stories, /estimate, /story-readiness)
4. [specialist]       -- Implements via /dev-story (routes to api/database/nodejs/gameplay specialist);
                         writes the test alongside the code
5. lead-programmer    -- /code-review: technical rules, coding standards, naming conventions
6. qa-tester          -- /story-done: verifies each acceptance criterion; unit tests pass; closes
```

## Other Workflow Patterns

### Bug Fix
```
1. qa-tester       -- Files bug report (/bug-report)
2. lead-programmer -- Root cause, assigns to the right specialist
3. [specialist]    -- Fixes
4. lead-programmer -- /code-review
5. qa-tester       -- Verifies fix + regression
```

### Infra / Architecture Decision
```
1. technical-director -- Frames the decision (DB engine, caching, API contract, AWS topology)
2. database-specialist / api-specialist / devops-engineer -- Provide options + trade-offs
3. security-engineer  -- Reviews the security implications
4. technical-director -- Decides; /architecture-decision records the ADR
```

## Anti-Patterns to Avoid

1. **Bypassing the hierarchy** — a specialist shouldn't make lead/architecture decisions without consultation.
2. **Cross-domain implementation** — don't modify files outside your area without delegation.
3. **Shadow decisions** — infra/architecture decisions get an ADR, not a verbal agreement.
4. **Monolithic tasks** — a story should be completable in 1-3 days; break down bigger work.
5. **Assumption-based implementation** — ambiguous spec → ask, don't guess.
