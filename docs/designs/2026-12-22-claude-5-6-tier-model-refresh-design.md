# Claude 5.6 tier model refresh — co-abap-plugin

- **Spec id**: `2026-12-22-claude-5-6-tier-model-refresh-design`
- **Date**: 2026-12-22
- **Status**: implemented
- **Scope**: `docs/workspace-schema.json` models, tier-model prose in `AGENTS.md` / `CLAUDE.md`, `docs/context.md`, `docs/governance/agents/execution-plan-templates.md`, `docs/user-guide.md`, `docs/user-guide_ko.md`, and generated `docs/VERSION_MANIFEST.md`.

## Decision

Align the plugin with the workspace Claude 3-tier registry refresh:

| Tier | Old | New |
|---|---|---|
| High | `claude-opus-5-5` | `claude-opus-5-6` |
| Medium | `claude-sonnet-5-5` | `claude-sonnet-5-6` |
| Low | `claude-haiku-5-5` | unchanged |

`models.hermes` mirrors the same Claude IDs. Other platform columns and plugin identity files are unchanged.

## Verification

- `bun scripts/generate-version-manifest.ts` regenerated the manifest.
- `bun scripts/audit.ts` passed.
- No `claude-opus-5-5` / `claude-sonnet-5-5` remain in the delivered model tier prose or schema (historical CHANGELOG entries and code comments keep the old IDs as provenance).
