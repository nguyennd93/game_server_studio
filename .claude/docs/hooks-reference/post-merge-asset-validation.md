# Hook: post-merge-asset-validation — DISABLED (Server Project)

## Status

**Not applicable.** This is a server-side (Node.js/TypeScript) backend project with
no art, audio, texture, or binary game assets. The original hook validated asset
naming, texture power-of-2 sizing, and file-size budgets — none of which exist here.

The hook is disabled. This file is kept only so existing references to it resolve
without error. It performs no action and should not be wired into `settings.json`.

## If You Need Post-Merge Validation

For a server project, the equivalent concern is configuration and schema integrity,
which is better handled at commit time and in CI. See:

- `pre-commit-code-quality.md` — code and config quality gate before commit
- `pre-commit-design-check.md` — design/config document checks
- CI type-check and test gate (`npm run typecheck`, `npm test`)

If you want a post-merge check, repurpose this slot to validate that `assets/data/**`
JSON config still parses and matches its schema after an integration merge — not to
validate binary art assets.
