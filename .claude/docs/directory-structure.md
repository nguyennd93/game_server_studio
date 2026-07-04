# Directory Structure

Server-side only. No client, art, audio, or asset pipeline.

```text
/
├── CLAUDE.md                    # Master configuration
├── .claude/                     # Agent definitions, skills, hooks, rules, docs
├── src/                         # Server source code (TypeScript)
│   ├── core/                    # Runtime services, config, lifecycle, logging
│   ├── net/                     # Realtime transport, tick loop, replication
│   ├── api/                     # REST/gRPC endpoints, auth, sessions
│   ├── game/                    # Server-authoritative game logic (rules, systems)
│   ├── ai/                      # Server AI: bots, matchmaking heuristics, NPC logic
│   ├── matchmaking/             # Queues, session lifecycle, room assignment
│   ├── persistence/             # DB access, repositories, caching, migrations
│   └── tools/                   # Internal dev/ops utilities
├── config/                      # Data-driven config (balance, tuning, feature flags)
├── design/                      # Design docs (gdd = server game systems, balance, economy)
├── docs/                        # Technical documentation (architecture, api, postmortems)
│   └── engine-reference/        # Curated runtime/stack API snapshots (version-pinned)
├── tests/                       # Test suites (unit, integration, load, soak)
├── tools/                       # Build, CI, and ops tooling
├── prototypes/                  # Throwaway prototypes (isolated from src/)
└── production/                  # Production management (sprints, milestones, releases)
    ├── session-state/           # Ephemeral session state (active.md — gitignored)
    └── session-logs/            # Session audit trail (gitignored)
```

> Notes:
> - `design/gdd/` holds design docs for **server-side game systems** (rules,
>   economy, progression, combat resolution) — the mechanics the authoritative
>   server enforces, not client presentation.
> - Gameplay values live in `config/` (data-driven), never hardcoded.
