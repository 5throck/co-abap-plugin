# Design: co-abap-plugin template 0.10.0 → 0.32.2 supervised upgrade wave

- **Spec ID**: 2026-11-30-plugin-upgrade-0-32-2-wave
- **Date**: 2026-11-30
- **Status**: implemented
- **Upstream**: U-20261130-001 (sap-action registry gap — fixed template-side, 5throck/ai-workspace-standards PR #2276)
- **Ruling**: owner-approved adjudication table (option a — wave with no adopt-template grants)

## Problem

The plugin-distribution project (DEC-20261107-01 fleet-excluded) sat on template 0.10.0
while the co-abap template advanced to 0.32.2. The owner directed a one-off supervised
upgrade. The adjudication dry-run found 4 delivery conflicts: the sap-action trio
(UNREGISTERED_SCRIPT — template-side registry omission) and CLAUDE.md (claude-s3
skeleton replace blocked by project-authored §3 MCP identity content).

## Decision

1. **Batch 0 (upstream)**: register the sap-action trio as L0+L2 rows in the workspace
   SCRIPTS.md (DEC-20261106-03 sibling precedent) so R2 delivers them as plain adds.
   Landed upstream, merged after real CI (#2276).
2. **Batch 1 (wave)**: `upgrade-project.ts --prune-removed --yes` with no grants.
   Expected result: exactly 1 remaining delivery conflict (CLAUDE.md claude-s3 span,
   fail-closed-safe), everything else delivered — 11 COMMON-CLAUDE zone merges,
   skeleton inserts s2/s45/s5/s6, project out-of-zone content (§1 hook table, §2
   plugin catalog, §3 `.mcp.json`/abap MCP identity, teammateMode, Setup/Consumer
   Project Integration) preserved by the census/zone machinery.
   Delivery-completion repairs demanded by the project's own 0.32.2 gates:
   `.claude/agents/` mirrors generated via the sanctioned `sync-agent-mirrors.ts`
   (24 in parity), and the `co-abap/new-requirement.ts` main-registry row bumped to
   the delivered 1.2.0 (lifecycle-sync-audit Check A).
3. **Batch 2 (hand-merges)**: CLAUDE.md §2/§2.5 duplicate-rule dedupe (drop the
   project-side prose copies of Commit Protection / Sequential Branch — byte-equal
   duplicates of the skeleton's, judgment call per adjudication C3 low-confidence
   flag); `.gemini/settings.json.sample` SAP env block + mcp__abap__ allowlist
   restored into the delivered proxy-based sample (the template sample carries no
   SAP_MODE keys — consumer-facing doc loss per adjudication MANUAL-MERGE #2);
   skills/project-review/SKILL.md detached-L3 block re-added (wave casualty per
   adjudication MANUAL-MERGE #3).
4. **Deferred per ruling**: 5 same-version skill drifts (ADR-0085 D3), 8
   context-commonization REVIEW candidates — known follow-ups, non-blocking.

## Preserved (PRESERVE-KEEP records, 9 section groups)

CLAUDE.md §1 §2 §3 + tail (Setup/Consumer Project Integration, Session Start
Checklist, hooks, Desktop App chain) + Trail-absence; GEMINI/CODEX/HERMES/AGENTS
identity sections auto-preserved as out-of-zone EVOLVED rows.

## Verification

- Re-dry-run post-Batch-0: trio = plain NEW adds, no new census classes vs the ruling.
- Real run: exit 1 solely for the expected CLAUDE.md s3 conflict; template-version.txt
  stamped 0.32.2.
- `bun test`: no new failures vs the pristine origin/main baseline (the one pre-existing
  failure — scripts/tests/lifecycle-l3-baseline.test.ts importing the never-delivered
  scripts/review-baseline.ts — is unchanged; review-baseline.ts is L0-only workspace
  machinery and correctly never delivers to a variant target).
- Post-wave: lifecycle-sync-audit green; agent-mirror parity 24/24.
