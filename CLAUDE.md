# Game Server Studio -- Game Server Agent Architecture

Authoritative game-server backend development managed through 24 coordinated
Claude Code subagents. Each agent owns a specific domain, enforcing separation of
concerns and quality. This project is **server-side only** — no client, UI, art,
audio, or narrative production.

## Technology Stack

- **Runtime**: Node.js 24 LTS (confirm via `/setup-engine`)
- **Language**: TypeScript 5.7+ (strict mode)
- **Transport**: [CHOOSE: ws / uWebSockets.js / socket.io / Colyseus]
- **API**: [CHOOSE: Fastify / Express / Hono / gRPC]
- **Datastore**: [CHOOSE durable: Postgres/MySQL] + [hot: Redis/KeyDB]
- **DB Access**: [CHOOSE: Prisma / Drizzle / Kysely]
- **Version Control**: Git with trunk-based development
- **Build/Deploy**: [SPECIFY — container orchestrator, process manager]

> **Note**: Backend specialist agents cover the runtime (`nodejs-specialist`),
> the API surface (`api-specialist`), persistence (`database-specialist`), and
> server game logic (`gameplay-programmer`). Run `/setup-engine` to pin the stack.

## Project Structure

@.claude/docs/directory-structure.md

## Runtime Version Reference

@docs/engine-reference/nodejs/VERSION.md

## Technical Preferences

@.claude/docs/technical-preferences.md

## Coordination Rules

@.claude/docs/coordination-rules.md

## Collaboration Protocol

**User-driven collaboration, not autonomous execution.**
Every task follows: **Question -> Options -> Decision -> Draft -> Approval**

- Agents MUST ask "May I write this to [filepath]?" before using Write/Edit tools
- Agents MUST show drafts or summaries before requesting approval
- Multi-file changes require explicit approval for the full changeset
- No commits without user instruction

See `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md` for full protocol and examples.

> **First session?** If the project has no engine configured and no game concept,
> run `/start` to begin the guided onboarding flow.

## Coding Standards

@.claude/docs/coding-standards.md

## Context Management

@.claude/docs/context-management.md
