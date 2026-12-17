# Design: co-abap-plugin template 0.32.2 → 0.34.0 sanctioned one-off upgrade wave

- **Spec ID**: `2026-12-17-plugin-upgrade-0-34-0-wave-design`
- **Date**: 2026-12-17
- **Status**: implemented
- **Ruling**: owner-approved sanctioned one-off (`--allow-non-member` pathway; DEC-20261107-01 exclusion row unchanged)
- **Parent**: `co-abap` template 0.34.0 at workspace commit `0c4bc3742`

## Problem

The plugin-distribution project is excluded from the template fleet (`docs/fleet-membership.json`, DEC-20261107-01) and stayed at template 0.32.2 while the parent `co-abap` template reached 0.34.0. The owner explicitly approved a sanctioned one-off upgrade. The generic upgrade engine also re-delivers workspace-only assets and removed paths, so plugin identity guardrails (ADR-0003) must be applied to the delivered tree.

## Decision

1. Run `upgrade-project.ts` once from an isolated worktree of `origin/main` (`--prune-removed --yes --changelog-entry`), leaving the local main checkout's existing WIP untouched.
2. Record tombstones for the 11 template paths deliberately deleted in #114 (three removed workspace skills, their lifecycle records, and the `decisions/`, `governance/`, `process/` seed files).
3. Adopt the newer template copy for the five project-evolved conflicts superseded by 0.34.0: `scripts/agent-lifecycle-audit.ts`, `scripts/lifecycle-sync-audit.ts`, `scripts/skill-session-review.ts`, `skills/project-review/SKILL.md`, and `docs/context.md`.
4. Preserve the `CLAUDE.md` skeleton-replace conflict (prior adjudication option a) and the project's custom `.github/workflows/auto-merge.yml` (template copy had evicted 101 project-authored lines); keep `docs/phase-definitions.md` and `.gemini/settings.json.sample` preserved by the engine.
5. Apply ADR-0003 identity filtering to the re-delivered tree: remove `procedures/`, `schemas/`, `opencode.json`, the re-added removed skills `source-command-celebrate` / `update-bun-packages` (and mirrors), and workspace-only new fleet scripts not imported by kept scripts. Keep the four transitive helper modules imported by updated kept scripts, the new `orca-model-gate` hook + its library, the toolchain SSOT files (`toolchain.json`, `.tool-versions`, `toolchain-check.ts`) required by the updated CI workflow, the handbook sidebar-drawer tool and test, and the consumer-facing `fiori-rap-dev` skill (now linked from `post-write-chain`).
6. Regenerate `docs/VERSION_MANIFEST.md`, `docs/skill-graph.json`, and `docs/skill-graph.md`; prune deleted-script rows from `scripts/SCRIPTS.md`.

## Verification

- `bun scripts/audit.ts` passes (all checks green; only pre-existing WARNs remain).
- `bun scripts/validate-abap-platform-parity.ts` PASS.
- `template-version.txt` stamped `version=0.34.0`; `.claude/last-upgrade-delivery.json` records 11 tombstones and the one accepted CLAUDE.md conflict.
- `bun scripts/sync-skills.ts` clean after mirror pruning; removed skills absent from all five platform mirrors.
