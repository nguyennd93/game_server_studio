# Runtime Reference Documentation

This directory contains curated, version-pinned documentation snapshots for the
**server runtime and stack** used in this project. These files exist because **LLM
knowledge has a cutoff date** and the Node.js ecosystem updates frequently.

## Why This Exists

Claude's training data has a knowledge cutoff (currently January 2026). Node.js
majors and the game-server ecosystem — realtime frameworks (Colyseus, socket.io,
ws, uWebSockets.js), ORMs (Prisma, Drizzle, Kysely), and validation libraries —
ship breaking API changes and new features. Without these reference files, agents
will suggest outdated code.

## Structure

The runtime gets its own directory (`nodejs/`):

```
nodejs/
├── VERSION.md              # Pinned Node/TS versions, chosen stack, verification date
├── breaking-changes.md     # Node major + library breaking changes, by risk level
├── deprecated-apis.md      # "Don't use X → Use Y" lookup tables
├── current-best-practices.md  # Server-specific practices (event loop, ticks, scaling)
└── modules/                # Per-subsystem quick references (~150 lines max each)
    ├── realtime.md         # Transport, tick loop, replication
    ├── persistence.md      # Hot/cold state, DB, caching, migrations
    ├── api.md              # REST/gRPC, auth, validation
    └── matchmaking.md      # Queues, session lifecycle, reconnection
```

## How Agents Use These Files

Backend specialist agents (`nodejs-specialist`, `api-specialist`,
`database-specialist`, `gameplay-programmer`) are instructed to:

1. Read `VERSION.md` to confirm the runtime and pinned library versions
2. Check `deprecated-apis.md` before suggesting any runtime/library API
3. Consult `breaking-changes.md` for version-specific concerns
4. Read relevant `modules/*.md` for subsystem-specific work

## Maintenance

### When to Update

- After upgrading the engine version
- When the LLM model is updated (new knowledge cutoff)
- After running `/refresh-docs` (if available)
- When you discover an API the model gets wrong

### How to Update

1. Update `VERSION.md` with the new engine version and date
2. Add new entries to `breaking-changes.md` for the version transition
3. Move newly deprecated APIs into `deprecated-apis.md`
4. Update `current-best-practices.md` with new patterns
5. Update relevant `modules/*.md` with API changes
6. Set "Last verified" dates on all modified files

### Quality Rules

- Every file must have a "Last verified: YYYY-MM-DD" date
- Keep module files under 150 lines (context budget)
- Include code examples showing correct/incorrect patterns
- Link to official documentation URLs for verification
- Only document things that differ from the model's training data
