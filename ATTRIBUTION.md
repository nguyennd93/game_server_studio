# Attribution

**Game Server Studio** is a customized fork, not an original work. It is derived
from and built on top of:

> ### Claude Code Game Studios
> by **Donchitos**
> https://github.com/Donchitos/Claude-Code-Game-Studios
> Licensed under the MIT License.

All credit for the original agent-studio architecture — the multi-agent
coordination model, the skill/hook/rule framework, the workflow pipeline, and the
document-driven collaboration protocol — belongs to the original author. This fork
would not exist without that foundation.

## Why this fork exists

The upstream project is a **client game-development** studio: it ships ~49 agents
and ~73 skills spanning design, programming, **art, audio, narrative, UI/UX, level
design, and localization**, with engine-specialist sets for **Godot, Unity, and
Unreal**.

I did not need any of the client-facing side. I maintained **game-server backends**
(Node.js / TypeScript, request/response — controllers, REST/gRPC APIs, Postgres/Redis,
AWS infra), and I work in a **lightweight, senior-developer loop** with a game
designer. So I customized the template down to exactly that case.

## What I changed

This fork is **server-side only** and deliberately minimal:

- **Renamed** the project to **Game Server Studio**.
- **Removed** every client/content discipline — all art, audio, narrative, UI/UX,
  level-design, accessibility, localization, and community agents and skills.
- **Removed** the Godot / Unity / Unreal engine specialists and their version-pinned
  engine reference libraries.
- **Retargeted the stack to Node.js 24 LTS + TypeScript** — added a runtime
  reference library (`docs/engine-reference/nodejs/`) and backend-focused standards.
- **Trimmed the roster to a lightweight 10 agents**: `technical-director`,
  `game-designer`, `lead-programmer`, `nodejs-specialist`, `api-specialist`,
  `database-specialist`, `gameplay-programmer`, `devops-engineer`,
  `security-engineer`, `qa-tester`.
- **Rewrote the docs, skills, hooks, and rules** to fit a server backend and the
  feature loop I actually use:
  `/quick-design → /architecture-decision → /create-stories → /dev-story → /code-review → /story-done`.

This is tailored to **my** workflow and is not intended as a general-purpose
template. For the full-featured, engine-agnostic original, use the upstream project
linked above.

## License

Both the original work and this fork are distributed under the MIT License. See
[LICENSE](LICENSE), which retains the original copyright notice as required.
