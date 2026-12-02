# Design: co-abap-plugin slimming to the plugin-consumer surface

- **Spec ID**: 2026-12-02-plugin-slimming-design
- **Date**: 2026-12-02
- **Status**: approved (2026-12-02; user approval given in chat; decisions in §10 and §14.1)
- **Author role**: architect (Design Gate Row 0)
- **Scope**: removal categories A and B only (category C explicitly out of scope), as narrowed
  by §14.1
- **Inputs**:
  - PM scope brief (2026-12-02)
  - `variant.json` agent and skill manifests
  - the original lean plugin layout at commit `0b30e38`
  - the read-only referrer check of the kept files (§8, filled 2026-12-02)

## 1. Problem

`co-abap-plugin` is distributed as a Claude Code marketplace plugin, but its tree is a full
backport of the co-abap workspace project: eight-platform mirrors (`.gemini/`, `.codex/`,
`.agents/`, `.hermes/`, `.zcode/`, opencode), the template governance pipeline (~96 top-level
scripts plus `scripts/lib/`, `scripts/hooks/`, tests), workspace-operations skills and agents,
and governance document trees (`decisions/`, `governance/`, `process/`, `procedures/`,
`docs/adr/`, `docs/specs/`). A plugin consumer needs none of this. The original plugin commit
`0b30e38` shipped only `.claude-plugin/`, `.mcp.json`, `README.md`, `agents/`, `commands/`,
`hooks/`, `scripts/`, `skills/`.

> **Scope update (2026-12-02, see §14).** The user later ruled that five agent platforms are
> supported: Claude Code, Gemini CLI, Codex CLI, Hermes, and Antigravity. Their mirrors and
> surfaces stay. Maintainer tooling also stays largely as is. Only `.zcode/` and
> `opencode.json` remain as platform removal candidates. Where §2-§13 say otherwise, §14
> governs.

The extra surface (a) inflates install size and load time, (b) exposes workspace-only skills
and agents to consumers (for example `sync`, `project-review`, `automation-engineer`), whose
instructions reference files that do not exist in a consumer project, and (c) makes the
advertised counts in `plugin.json` and `README.md` wrong (21 agents / 47 skills / 7 commands).

## 2. Goals

1. G1: Remove every category A path from the repository. Per §14.1, category A now covers
   the unsupported platforms (`.zcode/`, `opencode.json`), workspace state, and governance
   trees. Supported-platform mirrors and git-governance tooling stay.
2. G2: Remove every category B path (workspace pipeline scripts, workspace-operations skills,
   workspace-only agents, governance doc subtrees, workspace-only slash commands).
3. G3: Keep the SAP safety boundary intact and runnable: the `sap-mcp-proxy` path, the approval
   and integrity tools, the action gate/audit hooks, and the policy file (§4.4).
4. G4: Leave `.claude/settings.json` with no hook or permission entry that points at a deleted
   file (constraint C1).
5. G5: Bring advertised counts in `plugin.json` and `README.md` (and `README_ko.md`) in line
   with the shipped tree (constraint C3).
6. G6: Perform all removals with `git rm` so the history is preserved and each batch is
   reviewable and revertible (constraint C4).

## 3. Non-goals

- NG1: Category C (generic skills: `design-foundation`, `handbook*`, `i18n-*`, `translate`,
  `ui-ux-design-intelligence`, `accessibility-audit`, `api-documentation`, `explain-me`,
  `service-design`). These stay untouched in this change, even where their owning agent is
  removed (see §9 R6).
- NG2: Resolving the `plugin.json` vs `.mcp.json` launch-path divergence (recorded as open
  decision D1, §10).
- NG3: Rewriting `CLAUDE.md`, `AGENTS.md`, `CHANGELOG.md`, or `docs/context.md` content. They
  are repository-developer files, not consumer files; their stale references are a follow-up
  (§11).
- NG4: Any SAP object change. This is a repository-structure change only; no ADT write tool is
  involved, so the A/B/C ABAP pattern table does not apply (closest analogue: Pattern C
  multi-object, serial batches, dependency order "dependents removed before dependencies
  are removed", rollback per batch).
- NG5: Changing the behavior of any kept script, agent, skill, or command.

## 4. Keep set

### 4.1 Plugin manifest and root files

| Path | Reason |
|------|--------|
| `.claude-plugin/plugin.json` | Plugin manifest (count text updated, §7 step 7) |
| `.mcp.json` | MCP server SSOT; launches abap through `scripts/sap-mcp-proxy.ts` |
| `README.md` | Consumer entry point (count text updated) |
| `LICENSE` | AGPL-3.0-only, required for distribution |
| `.env.sample` | Consumer SAP connection template |

### 4.2 Agents (21 — matches `variant.json` `agents`)

`architect`, `co-analyst`, `code-writer`, `dba`, `devops-admin`, `fi-analyst`,
`fiori-developer`, `form-expert`, `gui-scripter`, `i18n-specialist`, `interface-expert`,
`le-analyst`, `mm-analyst`, `pm`, `pp-analyst`, `read-only-analyst`, `sap-investigator`,
`schema-inspector`, `sd-analyst`, `security-monitor`, `test-runner`.

`agents/README.md` and `agents/README_ko.md` stay for now; their roster tables must drop the
three removed agents (§7 step 7). Whether a non-agent `.md` inside `agents/` is tolerated by the
plugin loader is open decision D4.

### 4.3 Commands and skills

| Set | Members |
|-----|---------|
| `commands/` (6, plugin-loaded) | `celebrate`, `memlog`, `new-task`, `post-write`, `transport`, `triage` |
| ABAP skills (12) | `abap-code-review`, `abap-dev`, `desktop-app-fallback`, `dump-monitor`, `performance-tuning`, `post-write-chain`, `sap-co`, `sap-fi`, `sap-le`, `sap-mm`, `sap-pp`, `sap-sd` |
| `.claude/commands/` (14 after removal, repo-developer only) | `abap-dev`, `celebrate`, `memlog`, `new-task`, `post-write`, `sap-co`, `sap-fi`, `sap-le`, `sap-mm`, `sap-pp`, `sap-sd`, `security-check`, `transport`, `triage` |

Note: `variant.json` lists 13 skills; the 13th is `source-command-celebrate`, which falls under
the category B `source-command-*` rule. It duplicates `commands/celebrate.md`. Disposition is
open decision D2 (recommended: remove, per category B).

### 4.4 SAP safety scripts and config

| Path | Role |
|------|------|
| `scripts/sap-mcp-proxy.ts` | Single enforcement point for every SAP tool call (allow/ask/deny + audit line) |
| `scripts/sap-approve.ts` | Human-only approval grant |
| `scripts/sap-integrity.ts` | Integrity check of the safety files |
| `scripts/lib/sap-action-lib.ts` | Shared classifier library |
| `scripts/hooks/sap-action-gate.ts`, `scripts/hooks/sap-action-audit.ts` | Action gate and audit hooks |
| `scripts/co-abap/*` (incl. `SCRIPTS.md`, `atc-rulepack.json`, `tsconfig.json`) | vsp task/audit/publish, setup, dispatch, retry |
| `scripts/install-vsp.sh`, `scripts/install-vsp.ps1` | vsp binary install |
| `config/sap-action-policy.json` | Action policy |
| `config/env.sample`, `config/mcp.json.sample` | Consumer config templates |

Transitive imports of these files (for example any `scripts/lib/*` module the proxy or the
co-abap scripts import) are added to the keep set from the dependency report (§8). Until that
report lands, no `scripts/lib/*` file other than `sap-action-lib.ts` may be removed.

### 4.5 Docs referenced by agents and skills

These docs stay:

- `docs/co-abap.context.md`, `docs/prd-template.md`, `docs/testing-guidelines.md`
- `docs/clean-abap-checklist.md`, `docs/transport-release-checklist.md`,
  `docs/sap-globalization-checklist.md`
- `docs/plugin-setup.md`, `docs/mcp_usage.md`, `docs/user-guide.md`
- `docs/co-abap-plugin.context.md`, `docs/adr/0002-*`, `docs/adr/0003-*`

**Correction (2026-12-02).** `docs/standards/clean-abap-checklist.md` does not exist. The three
checklists live at the `docs/` root, and `docs/standards/` holds only
`llm-interaction-standard.md`. The skill references to `docs/standards/*-checklist.md` are
broken today (§8.3 R3).

## 5. Remove set

### 5.1 Category A — unsupported platforms, workspace state, governance trees

| Group | Paths |
|-------|-------|
| Unsupported platforms | `.zcode/`, `opencode.json`. Superseded by §14.1: `.gemini/`, `.codex/`, `.agents/`, `.hermes/`, `GEMINI.md`, `CODEX.md`, `HERMES.md`, `.geminiignore` are supported-platform surfaces and **stay** |
| Workspace state | `memory/`, `scratch/`, `PROMOTION_CHECKLIST.md`, `template-version.txt`, `variant.json`, `scripts-snapshot.json`, `docs/PR_BODY.md`, `.claude/last-upgrade-delivery.json`, `.claude/last-upgrade-pr-body.md` |
| Governance trees | `decisions/`, `governance/`, `process/`, `procedures/`, `deliverables/`, `external-deps.json` |
| Git governance (superseded by §14.1: `.githooks/` and the CI gates stay with the kept maintainer tooling) | `.githooks/`, `.gitleaks.toml`, `.github/gitleaks-full.toml`, `.github/pull_request_template.md`, the workspace-gate jobs of `.github/workflows/ci.yml` (it runs `audit.ts`, `validate-docs-links.ts`, `validate-abap-platform-parity.ts`, `dependency-audit.ts`, `test-runner.ts` — all removed in B; disposition of the whole file is D5) |
| package manifest | `package.json` `scripts` entries `agent:create`, `agent:delete`, `agent:list`, `agent:verify`, `verify-skills` (targets removed in B); keep `dispatch:parallel`, `dispatch:serial`, `typecheck` only if `scripts/tsconfig.json` survives (§8) |

`variant.json` is removed, but its agent and skill lists are copied into §4 of this document
first, so the keep set remains traceable after deletion.

### 5.2 Category B — workspace pipeline and workspace-operations surface

| Group | Paths |
|-------|-------|
| Workspace scripts (superseded by §14.1: only ticket, upgrade, and scaffold tooling outside the kept scripts' import closure is removed) | all top-level `scripts/*.ts` except the four in §4.4 (audit, dev-sync, sync-md, validate-*, generate-*, upgrade*, spec-register, agent-*, verify-skills, etc.); `scripts/install-bun.*` (D6); `scripts/helpers/`; `scripts/tests/` and any `tests/`; `scripts/lib/*` except `sap-action-lib.ts` and dependency-report keeps; `scripts/hooks/*` except `sap-action-gate.ts` and `sap-action-audit.ts` (removes `agent-model-gate`, `codex-user-prompt-gate`, `delete-guard`, `gateguard-fact-force`, `pm-dispatch-gate`, `pm-role-bootstrap`, `post-write-lifecycle-check`, `pre-commit`, `pre-push`) |
| Workspace-ops skills (18) | `sync`, `project-review`, `agent-lifecycle-manager`, `skill-lifecycle-manager`, `platform-command-lifecycle-manager`, `platform-skill-lifecycle-manager`, `script-lifecycle-manager`, `team-builder`, `gateguard`, `delegate-to-hub`, `decision-record`, `evidence-ledger`, `token-usage-lint`, `update-bun-packages`, `standup-synthesizer`, `source-command-celebrate` (D2), `source-command-commit-push-pr`, `finishing-a-development-branch` |
| Agents (3) | `automation-engineer`, `contract-gate-engineer`, `design-system-lead` |
| Docs subtrees | `docs/adr/`, `docs/lifecycle/`, `docs/governance/`, `docs/designs/` (including this file, last batch only), `docs/specs/`, `docs/superpowers/`, `docs/skill-graph.json`, `docs/skill-graph.md`, `docs/skill-graph.overrides.json`, `docs/*.template.*` (`README.template.md`, `README_ko.template.md`, `components.template.md`, `screen-patterns.template.md`, `design-tokens.template.css`), `docs/workspace-schema.json`, `docs/VERSION_MANIFEST.md` |
| `.claude/commands/` (5) | `sync.md`, `changelog.md`, `gateguard.md`, `project-review.md`, `commit-push-pr.md` |
| Mirrors | `.claude/agents/<name>.md` for the 3 removed agents; `.claude/skills/<name>/` for every removed skill; matching rows in `.claude/skills.json`. The mirror trees themselves survive (D3 closed by §14.1) |

### 5.3 Unlisted paths (neither keep nor A/B) — provisional disposition

These are not in the PM brief. Default is **leave untouched**; the dependency report (§8) or a
PM ruling may move them.

| Path | Provisional | Note |
|------|-------------|------|
| `CLAUDE.md`, `AGENTS.md`, `CHANGELOG.md`, `SECURITY.md`, `README_ko.md` | keep | Repo-developer docs; stale refs are follow-up F2 |
| `.mcp.json.sample`, `.editorconfig`, `.gitattributes`, `.gitignore`, `.ignore`, `.trail/` | keep | Repo hygiene |
| `config/README.md` | keep | Update if it lists removed files |
| `config/platforms/` (`hermes-mcp.example.yaml`, `protected-paths.json`) | keep (§14.1) | Hermes is supported; `protected-paths.json` is the deny-rule source of truth, and the parity validator requires both files |
| `security/README.md` | keep | — |
| `skills/SKILLS.md` | keep, edit | Index must drop removed skills |
| `skills/ci-triage`, `skills/zod-contract-gate` | candidate B | `ci-triage` targets audit/scaffold failures (workspace pipeline); `zod-contract-gate` is owned by the removed `contract-gate-engineer` |
| `skills/meeting-facilitation`, `skills/research-analysis`, `skills/documentation-writing`, `skills/security-scan` | keep (C-like) | `security-scan` likely used by `security-monitor` — confirm via §8 |
| `docs/context.md`, `docs/abap-dev-rules.md`, `docs/phase-definitions.md`, `docs/handoff-spec*.md`, `docs/task-template.md`, `docs/dispatch-parallel.md`, `docs/dispatch-serial.md`, `docs/standards/`, `docs/countries/`, `docs/country-profiles.md`, `docs/security.md`, `docs/setup-guide.md`, `docs/tooling-matrix.md`, `docs/user-guide_ko.md`, `docs/README*.md`, `docs/CONTRIBUTING.md`, `docs/project.md`, `docs/skill.md`, `docs/stack-profile.json`, `docs/design-foundation.md` | keep pending §8 | Likely agent/skill references |
| `docs/platform-setup/` (`antigravity.md`, `hermes.md`) | keep (§14.1) | Setup docs for supported platforms; the parity validator requires both |
| `docs/antigravity-setup.md` | keep, cleanup follow-up F8 (§14.1) | Contradicts `docs/platform-setup/antigravity.md`; reconcile, then retire the duplicate |
| `docs/procedure-schema-spec.md` | candidate A | Describes removed `procedures/` |
| `.github/CODEOWNERS`, `.github/workflows/auto-merge.yml`, `.github/workflows/delete-merged-branches.yml` | keep | Repo hosting, not governance gates |

## 6. Constraints addressed

- **C1 — settings hooks.** `.claude/settings.json` references, in hooks:
  `scripts/hooks/post-write-lifecycle-check.ts` (PostToolUse, TeammateIdle),
  `scripts/sync-md.ts` (PostToolUse), `git config core.hooksPath .githooks` and
  `scripts/hooks/pm-role-bootstrap.ts` (SessionStart), `scripts/hooks/gateguard-fact-force.ts`
  (PreToolUse Edit/Write), `scripts/hooks/pm-dispatch-gate.ts` and
  `scripts/hooks/agent-model-gate.ts` (PreToolUse Agent), `scripts/hooks/delete-guard.ts`
  (PreToolUse Bash), `scripts/audit.ts` (TaskCompleted); and in `permissions.allow`:
  `audit.ts`, `lifecycle-sync-audit.ts`, `agent:verify`, `validate-templates.ts`. All of these
  entries are removed. The `.trail/hook.cjs` SessionStart entry stays. The `deny` list stays
  as-is. Superseded by §14.1: the entries for `.codex/**`, `.gemini/**`, `.agents/**`,
  `.geminiignore`, and `scripts/dispatch-parallel.ts` protect supported-platform surfaces and
  kept tooling, so they stay active and must not be dropped.
  **Ordering is critical**: the settings cleanup must land before the hook scripts are deleted.
  A deleted `delete-guard.ts` with its PreToolUse Bash hook still configured makes every Bash
  call emit a hook error; the same applies to Edit/Write (gateguard) and Agent (two gates).
  **Permission constraint**: `.claude/settings.json`, `.mcp.json`, and `package.json` are on
  the agent `deny` list for Edit/Write. These edits are performed by the user (or by an
  explicitly user-approved path); the agent prepares the exact diff.
- **C2 — launch-path divergence.** `plugin.json` starts `${CLAUDE_PLUGIN_ROOT}/vsp` directly,
  bypassing the proxy, while `.mcp.json` starts `bun scripts/sap-mcp-proxy.ts`. Out of scope;
  recorded as D1. This change must not widen it: the proxy and its dependencies stay shipped
  so D1 can be resolved toward the proxy later.
- **C3 — advertised counts.** After removal, counts are measured, not hand-entered:
  agents = `ls agents/*.md` minus README files (expected 21, unchanged); skills =
  `ls -d skills/*/ | wc -l` (expected 31 with the provisional §5.3 dispositions; 29 if
  `ci-triage` and `zod-contract-gate` move to B; +1 if D2 keeps `source-command-celebrate`);
  commands = `ls commands/*.md` (expected 6, down from the advertised 7). Update the description
  in `.claude-plugin/plugin.json`, the intro line in `README.md`, the matching line in
  `README_ko.md`, and any count in `docs/plugin-setup.md` / `docs/user-guide*.md`. Bump
  `plugin.json` `version` 0.1.0 → 0.2.0 (consumer-visible surface change).
- **C4 — git rm.** Every removal is `git rm -r --quiet <paths>` from the repository root, one
  batch per §7 step. No `rm -rf` (also denied by settings).
- **C5 — uncommitted changes.** Four modified files exist: `bun.lock`, `package.json`
  (js-yaml 5.4.2 → 5.5.0, bun-types 1.4.2 → 1.4.5), `.mcp.json` (drops the `trail` MCP server),
  `.claude/settings.json` (drops empty `UserPromptSubmit`/`Stop`, `Bash(trail:*)`,
  `Bash(node dist/cli.js:*)`). They must be committed (own PR, before step 1) or explicitly
  discarded by the user before any deletion, so the slimming diff contains only slimming.

## 7. Execution order

*Rewritten 2026-12-02 for the final scope (§14.1).*

**Final scope:**

- All five platforms stay: Claude Code, Gemini CLI, Codex CLI, Hermes, and Antigravity.
- Gemini CLI is **not** removed.
- Maintainer tooling stays: `audit.ts`, `dev-sync.ts`, `sync-md.ts`, the gate hooks,
  `.githooks/`, the mirror generators and validators, and the full reference closure of those
  scripts.
- The `/sync` commit pipeline stays and gates this change (D7).
- O1 and O2 (ADR-0003) are not touched.

**Execution rules:**

- Steps run serially, with verification (§9-a) after each step. No two steps run in parallel.
- Every item marked **verify before delete** in §8 needs its referrer fixed, or proven
  harmless, in the same batch before the `git rm` runs.

0. **Settle C5 (user).** The settings files are changed only by the user, from diffs that the
   automation role prepares (§8.4). The user commits or discards the uncommitted edits to
   `.claude/settings.json`, `.mcp.json`, `package.json`, and `bun.lock`, which predate this
   change.
   - After those edits land, the user runs `bun scripts/sap-integrity.ts sign`, because
     `.mcp.json` and `.claude/settings.json` are enforcement-relevant.
   - Under the final scope, slimming itself needs no further change to these three files.
1. **Approve.** PM approval and the user decisions of 2026-12-02 are recorded in §10 and §14.1.
   Advance the spec to `approved` with
   `bun scripts/spec-register.ts --update 2026-12-02-plugin-slimming-design --status approved`.
   `docs/specs/` and `spec-register.ts` stay, so `implemented` can be recorded the same way at
   the end.
2. **Prepare ignore rules.** The automation role edits `.gitignore`, which is not on the
   deny list:
   - add `memory/audit/` (the SAP audit runtime directory stays local and untracked);
   - add `scratch/` only. `memory/*.md` and `memory/skill-review/` stay tracked (REVERSED: kept tracked, because dev-sync step 3.88 memory union-verify and the commit-msg hook treat memory/*.md as versioned; discovered at the PR #111 conflict resolution);
   - add `!scratch/.gitkeep` only if the PM keeps the directory marker.
3. **Batch A1 — unsupported platforms.** `.zcode/` and `opencode.json` (§8.1 rows A1-A2).
4. **Batch A2 — workspace state.** `scratch/.gitkeep`, `PROMOTION_CHECKLIST.md`, `docs/PR_BODY.md`, and
   `.claude/last-upgrade-*` (§8.1 rows A3-A6 and A11-A14). Fix the referrers first: `audit.ts:971` and
   `variant.json:410` for the promotion checklist; `dev-sync.ts:1761` for the last-upgrade
   manifest.
5. **Batch A3 — governance trees.** `decisions/`, `governance/`, `process/`, `procedures/`
   (§8.1 rows A7-A10). Before deleting, confirm that `generate-skill-graph.ts` tolerates their absence
   (lines 39, 69, 86, 1309-1325, 2306), and edit `docs/context.md:528`.
6. **Batch B1 — skills, agents, commands, and their mirrors** (§8.2 tables B-skills, B-agents,
   B-commands).
   - For each removed skill, also remove its five platform mirrors
     (`.claude/.gemini/.agents/.codex/.hermes/skills/<name>/`) and its
     `docs/lifecycle/skills/<name>.md` record.
   - Then regenerate with `sync-skills.ts`, `sync-agent-mirrors.ts`, and `render-commands.ts`,
     plus `generate-skill-graph.ts` and `generate-version-manifest.ts`.
   - Edit `skills/SKILLS.md` and `agents/README*.md`.
   - Category C, the i18n skills, `translate`, and `i18n-specialist` are untouched.
7. **Count updates (C3).** Measure the counts, then edit `plugin.json` `description`,
   `README.md`, `README_ko.md`, and docs that state counts. The version bump follows
   ADR-0003 (e).
8. **Batch B2 — docs.** The §8.2 B-docs rows: `docs/adr/0001-skill-graph-adoption.md`,
   `docs/superpowers/`, `docs/procedure-schema-spec.md`, `docs/README.template.md`,
   `docs/README_ko.template.md`.
   - Kept: `docs/lifecycle/`, `docs/governance/`, `docs/specs/`, `docs/skill-graph*`,
     `docs/VERSION_MANIFEST.md`, `docs/workspace-schema.json`, `docs/platform-setup/`,
     `docs/antigravity-setup.md` (F8), ADR-0002, and the design-foundation templates.
9. **Batch B3 — scripts not referenced by kept files** (§8.2 B-scripts).
   - Delete the index-only rows first, then the verify rows after their referrer edits.
   - Update `scripts/SCRIPTS.md` and regenerate `docs/VERSION_MANIFEST.md`.
   - `.github/workflows/ci.yml` stays. Edit only a step that calls a removed script; none does
     under the final scope (§8.4).
10. **Dangling-reference fixes** (§8.3). This runs in the same PR, before the last batch.
11. **Last batch — `docs/designs/`.**
    - First change the link to this file in `docs/co-abap-plugin.context.md` to the spec ID
      `2026-12-02-plugin-slimming-design`.
    - Then `git rm` all of `docs/designs/` (6 files, this one included). Its durable record is
      ADR-0003, the context doc, the git history, and the PR body.
12. **Commit and PR.** Land everything as a single PR through the existing `/sync` pipeline
    (`scripts/dev-sync.ts`, `.githooks/pre-commit`). No direct-commit exception is needed (D7).
13. **Post-merge (user).** If any further SAP-safety-relevant file changed after the step-0
    `sign`, the user runs `bun scripts/sap-integrity.ts sign` again after reviewing. Agents
    never run `init` or `sign`.

**Rollback:**

- Each batch is a separate commit on the slimming branch, so reverting one batch is
  `git revert <sha>`.
- Before commit, the user runs `git restore --staged --worktree <paths>`, because `git restore`
  is agent-denied.
- If a removal breaks a kept script, stop, restore that one file, add a §8 row, and continue.

## 8. Keep-set adjustments and removal list (final scope)

*Filled 2026-12-02 by the architect, with a read-only referrer check on the working tree.*

**Method:**

1. A reference closure was computed from the kept tooling roots:
   - `audit.ts`, `dev-sync.ts`, `sync-md.ts`
   - the mirror generators and validators
   - all `scripts/hooks/*.ts` gate hooks and `scripts/co-abap/*.ts`
   - `.githooks/*`
   - `.claude/settings.json`, `.gemini/settings.json`, `.codex/hooks.json`
   - `package.json`, `.github/workflows/ci.yml`

   The closure follows static imports, `scripts/<path>` strings, and script basenames. The SAP
   safety files are agent-denied for reading, so they were treated as kept roots without
   expanding them.
2. For each candidate, `git grep` searched every tracked file that stays. These were excluded:
   other removal candidates, `CHANGELOG.md`, `docs/specs/`, `docs/designs/`, and the generated
   indexes (`docs/VERSION_MANIFEST.md`, `docs/skill-graph*`, `**/skills.json`,
   `skills/.sync-skills-managed.json`).

**Result legend:**

- **none:** no referrer.
- **index-only:** referenced only by `scripts/SCRIPTS.md`, `docs/VERSION_MANIFEST.md`, or an
  ignore list. Delete, then update or regenerate the index.
- **found → verify before delete:** a kept file references the path. Fix or prove harmless in
  the same batch.

### 8.1 Category A removal list

| # | Path | Referrer check (kept file:line) | Result |
|---|------|--------------------------------|--------|
| A1 | `.zcode/` (2 files, `plans/`) | `.gitignore:59,135` (ignore rule); `docs/workspace-schema.json:218` (`.zcodeignore` exclusion); `scripts/dev-sync.ts:213` (comment) | found (non-functional) → **verify before delete** |
| A2 | `opencode.json` | `scripts/validate-abap-platform-parity.ts:71` (`conditional: true`, skipped when absent); `scripts/lib/upgrade-policy.ts:587`; `docs/co-abap.context.md:218` | found → **verify before delete** (edit the context-doc sentence) |
| A3 | `memory/MEMORY.md` | `scripts/sync-md.ts` (rewrites it after every edit); `.claude/commands/memlog.md`; `.claude/commands/sync.md` | **REVERSED: kept tracked, because dev-sync step 3.88 memory union-verify and the commit-msg hook treat memory/*.md as versioned; discovered at the PR #111 conflict resolution** |
| A4 | `memory/2026-11-30.md` and every other tracked `memory/*.md` daily log | `.githooks/commit-msg:79-103` (appends to `memory/<date>.md` on every commit); `scripts/dev-sync.ts`; `scripts/verify-memory.ts`; `scripts/spec-register.ts` | **REVERSED: kept tracked, because dev-sync step 3.88 memory union-verify and the commit-msg hook treat memory/*.md as versioned; discovered at the PR #111 conflict resolution** |
| A5 | `memory/skill-review/` (tracked files) | `skills/skill-lifecycle-manager` (removal candidate); `skills/sync/SKILL.md` (kept) | found → **verify before delete** |
| A6 | `scratch/.gitkeep` | `scripts/co-abap/scratch-cleanup.ts:5,24,122-136`; `scripts/co-abap/vsp-task.ts` (runtime directory) | found → **verify before delete**: confirm both scripts create `scratch/` when it is missing, then gitignore it |
| A7 | `decisions/gates.yaml` | `scripts/generate-skill-graph.ts:1309-1325,2306` (graph source; skips malformed input) | found → **verify before delete** (absence handling) |
| A8 | `governance/raci.yaml` | `scripts/bootstrap-stages.ts:739,796,826,927` and `scripts/generate-raci.ts:172,376`. Both are B-script removal candidates (B2, B7) | found → **verify before delete**: delete together with B2 and B7 |
| A9 | `process/stages.yaml` | `scripts/generate-skill-graph.ts:86` (kept); `scripts/generate-raci.ts:123,134` (candidate); `docs/phase-definitions.md:49` | found → **verify before delete** |
| A10 | `procedures/` (7 files) | `scripts/generate-skill-graph.ts:39,69` (corpus); `docs/context.md:528,536`; `.gitattributes:31`; `scripts/validate-procedures.ts` (candidate) | found → **verify before delete** |
| A11 | `PROMOTION_CHECKLIST.md` | `scripts/audit.ts:971`; `variant.json:410` (`promotionChecklist`); `scripts/validate-variant-readiness.ts`; `scripts/validate-templates.ts` | found → **verify before delete** |
| A12 | `docs/PR_BODY.md` | only `docs/designs/*` (removed in the last batch) | none |
| A13 | `.claude/last-upgrade-delivery.json` | `scripts/dev-sync.ts:1758-1761` (detects upgrade syncs); `scripts/lib/upgrade-policy.ts`; `scripts/detect-backport.ts`; `scripts/agent-lifecycle-audit.ts`; `scripts/skill-lifecycle-audit.ts` | found → **verify before delete** |
| A14 | `.claude/last-upgrade-pr-body.md` | same referrer set as A13 | found → **verify before delete** |

**Moved out of the removal list (kept):**

- `template-version.txt`: `scripts/sync-skills.ts:366-370` uses it as the project-context
  marker.
- `memory/audit/`: SAP audit runtime directory; untracked via `.gitignore`.
- `deliverables/`: used by `scripts/co-abap/new-requirement.ts:3-16`,
  `.codex/prompts/triage.md:51-54`, `.claude/commands/triage.md`, and
  `agents/sd-analyst.md:91`.
- `variant.json`, `scripts-snapshot.json`, `external-deps.json`: read by kept tooling
  (`audit.ts`, `detect-backport.ts`, `scripts/hooks/pre-commit.ts`, `scripts/lib/external-deps.ts`).
- Every supported-platform surface (§14.1).

### 8.2 Category B removal list (only paths that kept files do not reference)

**B-scripts.** 39 entries: 35 deleted, 4 kept as tests. B29-B32 moved to "kept: referenced by test-suites.json (added by #110 after the original scan)", because the `common` suite targets `scripts/tests`.

| # | Path | Referrer check | Result |
|---|------|---------------|--------|
| B1 | `scripts/analyze-git-history.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B2 | `scripts/bootstrap-stages.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B3 | `scripts/cleanup-completed-md.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B4 | `scripts/clear-pm-approval.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B5 | `scripts/evidence-backport-scan.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B6 | `scripts/generate-ide-rules.ts` | SCRIPTS.md, VERSION_MANIFEST, `.gitignore` | index-only (also removes the `*.context.md` pick-first risk) |
| B7 | `scripts/generate-raci.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B8 | `scripts/lint-instructions.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B9 | `scripts/md-to-ooxml.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B10 | `scripts/migrate-quality-gates.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B11 | `scripts/normalize-registry-provenance.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B12 | `scripts/render-pdf-deck.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B13 | `scripts/setup-github-branch-protection.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B14 | `scripts/sync-skill-status.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B15 | `scripts/validate-process.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B16 | `scripts/validate-raci.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B17 | `scripts/verify-agent-deliverables.ts` | SCRIPTS.md, VERSION_MANIFEST | index-only |
| B18 | `scripts/helpers/gitleaks-merge.ts` | SCRIPTS.md | index-only |
| B19 | `scripts/helpers/ignored-tooling.ts` | SCRIPTS.md | index-only |
| B20 | `scripts/helpers/registry-append.ts` | SCRIPTS.md | index-only |
| B21 | `scripts/helpers/template-utils.ts` | SCRIPTS.md | index-only |
| B22 | `scripts/lib/auth.ts` | SCRIPTS.md | index-only |
| B23 | `scripts/lib/context-md-schema.ts` | SCRIPTS.md (`validate-templates.ts` carries its own copy) | index-only |
| B24 | `scripts/lib/dependency-guard.ts` | SCRIPTS.md, `docs/designs/*` | index-only |
| B25 | `scripts/lib/platform-context.ts` | SCRIPTS.md | index-only |
| B26 | `scripts/lib/post-delivery-verify.ts` | SCRIPTS.md | index-only |
| B27 | `scripts/lib/skill-frontmatter-merge.ts` | SCRIPTS.md | index-only |
| B28 | `scripts/lib/variant-overlay-guard.ts` | SCRIPTS.md | index-only |
| B29 | `scripts/tests/apply-handbook-theme.test.ts` | SCRIPTS.md, VERSION_MANIFEST | kept: referenced by test-suites.json (added by #110 after the original scan) |
| B30 | `scripts/tests/check-structure.test.ts` | SCRIPTS.md, VERSION_MANIFEST | kept: referenced by test-suites.json (added by #110 after the original scan) |
| B31 | `scripts/tests/deploy-readme-patch.test.ts` | SCRIPTS.md, VERSION_MANIFEST | kept: referenced by test-suites.json (added by #110 after the original scan) |
| B32 | `scripts/tests/validate-docs-links.test.ts` | SCRIPTS.md, VERSION_MANIFEST | kept: referenced by test-suites.json (added by #110 after the original scan) |
| B33 | `scripts/helpers/delivery-riding.ts` | `scripts/lib/upgrade-policy.ts` (text mention; kept) | found → **verify before delete** |
| B34 | `scripts/lib/template-vintage.ts` | `scripts/lib/upgrade-policy.ts` (text mention; kept) | found → **verify before delete** |
| B35 | `scripts/lib/pipeline-state.ts` | `skills/delegate-to-hub` (removal candidate); `.gitignore` | found → **verify before delete**: delete together with the `delegate-to-hub` skill |
| B36 | `scripts/route-audit-scan.ts` | `docs/workspace-schema.json` (kept) | found → **verify before delete** |
| B37 | `scripts/validate-procedures.ts` | `docs/context.md`; `docs/procedure-schema-spec.md`; `scripts/validate-process.ts` (B15) | found → **verify before delete**: delete with A10 and B15 |
| B38 | `scripts/team-builder.ts` | `skills/documentation-writing/SKILL.md`, `skills/meeting-facilitation/SKILL.md` (category C, kept) | found → **verify before delete**; edit the two skills or keep the script |
| B39 | `scripts/install-bun.ps1` | `docs/superpowers/*` (B-docs candidate); SCRIPTS.md | found → **verify before delete** (D6) |

Moved to keep: `scripts/translate-readme.ts` (the `translate` skill uses it),
`scripts/handbook/handbook-sync-audit.ts` (the `handbook` and `handbook-sync-audit` skills use
it), and `scripts/install-bun.sh` (`README.md`, `README_ko.md`).

**B-skills.** 18 entries: 3 none, 15 verify. Each row also removes the skill's 5 platform
mirrors and its `docs/lifecycle/skills/<name>.md` record.

| # | Skill | Referrer check (kept files, excluding the skill's own mirrors) | Result |
|---|-------|----------------------------------------------------------------|--------|
| S1 | `delegate-to-hub` | lifecycle record and indexes only | none |
| S2 | `standup-synthesizer` | lifecycle record and indexes only | none |
| S3 | `finishing-a-development-branch` | lifecycle record and indexes only | none |
| S4 | `source-command-celebrate` (D2: remove) | `variant.json:150-151,240`; `docs/co-abap.context.md:121` | found → **verify before delete** (edit both) |
| S5 | `source-command-commit-push-pr` | `scripts/generate-version-manifest.ts`; `scripts/sync-skills.ts` | found → **verify before delete** |
| S6 | `project-review` | `skills/handbook-sync-audit`, `skills/meeting-facilitation` (kept); `AGENTS.md`; `CLAUDE.md:64,80`; `CODEX.md`; `docs/co-abap.context.md`; `scripts/lifecycle-sync-audit.ts`; `scripts/verify-platform-lifecycle.ts`; `scripts/validate-templates.ts` | found → **verify before delete** |
| S7 | `agent-lifecycle-manager` | `agents/pm.md:34`; `AGENTS.md`; `docs/context.md`; `docs/co-abap.context.md:611` | found → **verify before delete** |
| S8 | `skill-lifecycle-manager` | `agents/pm.md:35`; `AGENTS.md`; `scripts/hooks/post-write-lifecycle-check.ts`; `scripts/verify-platform-lifecycle.ts` | found → **verify before delete** |
| S9 | `platform-command-lifecycle-manager` | `scripts/hooks/post-write-lifecycle-check.ts`; `scripts/hooks/pre-commit.ts`; `scripts/verify-platform-lifecycle.ts` | found → **verify before delete** |
| S10 | `platform-skill-lifecycle-manager` | `scripts/hooks/post-write-lifecycle-check.ts`; `scripts/verify-platform-lifecycle.ts`; `scripts/validate-templates.ts` | found → **verify before delete** |
| S11 | `script-lifecycle-manager` | `scripts/generate-skill-graph.ts`; `scripts/lib/skill-graph-compat.ts` | found → **verify before delete** |
| S12 | `team-builder` | `skills/documentation-writing`, `skills/meeting-facilitation` (kept) | found → **verify before delete** |
| S13 | `decision-record` | `agents/pm.md:251`; `AGENTS.md`; `docs/context.md`; `scripts/generate-skill-graph.ts`; `scripts/lib/platform-mirror-freshness.ts` | found → **verify before delete** |
| S14 | `evidence-ledger` | `AGENTS.md`; `scripts/lifecycle-sync-audit.ts` | found → **verify before delete** |
| S15 | `token-usage-lint` | `skills/design-foundation`, `skills/service-design` (kept); `scripts/audit.ts`; `scripts/design-lint.ts`; `docs/workspace-schema.json`; `docs/design-foundation.md` | found → **verify before delete** |
| S16 | `update-bun-packages` | `skills/security-scan` (kept) | found → **verify before delete** |
| S17 | `ci-triage` (D8) | `scripts/skill-lifecycle-audit.ts`; `scripts/verify-skills.ts` | found → **verify before delete** |
| S18 | `zod-contract-gate` (D8) | `skills/accessibility-audit` (kept) | found → **verify before delete** |

Moved to keep: `sync` (`AGENTS.md`, and the `/sync` pipeline stays) and `gateguard` (companion
to the kept GateGuard hook and `.claude/commands/gateguard.md`).

**B-agents.** 3 entries, all verify. Each also removes `.claude/agents/<name>.md` and
`docs/lifecycle/agents/<name>.md`.

| # | Agent | Referrer check | Result |
|---|-------|---------------|--------|
| G1 | `automation-engineer` | `agents/pm.md:113` (the `/sync` finalization row, still valid because `/sync` stays); `skills/sync/SKILL.md`; `CLAUDE.md`; `HERMES.md`; `docs/workspace-schema.json`; `scripts/validate-skills.ts`; `scripts/validate-pm-extends.ts`; `scripts/dispatch-serial.ts` | found → **verify before delete**. PM should weigh keeping it while `/sync` dispatches it |
| G2 | `contract-gate-engineer` | `scripts/agent-lifecycle-audit.ts`; `scripts/helpers/scaffold-markers.ts` | found → **verify before delete** |
| G3 | `design-system-lead` | `skills/design-foundation/SKILL.md` (kept) | found → **verify before delete** |

**B-commands** (`.claude/commands/`). 2 entries, both verify. `sync`, `changelog`, and
`gateguard` stay because the pipeline and the hook stay.

| # | Command | Referrer check | Result |
|---|---------|---------------|--------|
| C1 | `project-review.md` | `CLAUDE.md:64,80`; generated mirrors `.gemini/commands/project-review.{md,toml}` and `.codex/prompts/project-review.md` (regenerate) | found → **verify before delete** (tied to S6) |
| C2 | `commit-push-pr.md` | `CLAUDE.md:61,78`; generated mirrors (regenerate) | found → **verify before delete** (tied to S5) |

**B-docs.** 5 entries: 1 none, 4 verify.

| # | Path | Referrer check | Result |
|---|------|---------------|--------|
| D-1 | `docs/adr/0001-skill-graph-adoption.md` | none | none |
| D-2 | `docs/superpowers/` | `deliverables/templates/abap_technical_design.md:132` (kept) | found → **verify before delete** (edit the template footer) |
| D-3 | `docs/procedure-schema-spec.md` | `docs/context.md`; `scripts/helpers/scaffold-markers.ts` | found → **verify before delete** |
| D-4 | `docs/README.template.md` | `scripts/helpers/scaffold-markers.ts`; `scripts/lib/upgrade-policy.ts`; `scripts/validate-templates.ts` | found → **verify before delete** |
| D-5 | `docs/README_ko.template.md` | `scripts/helpers/scaffold-markers.ts`; `scripts/lib/upgrade-policy.ts` | found → **verify before delete** |

Moved to keep:

- `docs/components.template.md`, `docs/design-tokens.template.css`,
  `docs/screen-patterns.template.md`: the design-foundation skill and
  `docs/design-foundation.md` use them.
- `docs/lifecycle/`, `docs/governance/`: kept agents, `AGENTS.md`, `CLAUDE.md`, and the tooling
  reference them.
- `docs/specs/`, `docs/skill-graph*`, `docs/VERSION_MANIFEST.md`, `docs/workspace-schema.json`:
  kept tooling owns them.
- `docs/antigravity-setup.md`: handled by F8.

**Last batch:** `docs/designs/` (6 files), after the context-doc link change (§7 step 11).

**Totals:**

| Group | Entries | none / index-only | verify before delete |
|-------|---------|-------------------|----------------------|
| A | 12 | 1 | 11 |
| B-scripts | 35 | 28 | 7 |
| B-skills | 18 | 3 | 15 |
| B-agents | 3 | 0 | 3 |
| B-commands | 2 | 0 | 2 |
| B-docs | 5 | 1 | 4 |
| **Total** | **75** | **33** | **42** |

The last batch (`docs/designs/`) and mirror and lifecycle-record companions are not counted
above.

### 8.3 Dangling references: existing, and created by the deletion

| # | Location | Reference | Status | Fix |
|---|----------|-----------|--------|-----|
| R1 | `commands/new-task.md:15`, `commands/triage.md:45` | `scripts/vsp-task.ts` | broken now (the file is `scripts/co-abap/vsp-task.ts`) | Point to `scripts/co-abap/vsp-task.ts` |
| R2 | `skills/abap-dev/SKILL.md:261,302` | `scripts/vsp-audit.ts` | broken now | Point to `scripts/co-abap/vsp-audit.ts` |
| R3 | `skills/abap-code-review/SKILL.md:3,30,35,51,74,83`; `skills/abap-dev/SKILL.md:241` | `docs/standards/{clean-abap,transport-release,sap-globalization}-checklist.md` | broken now (the files are at `docs/*-checklist.md`; `docs/standards/` holds only `llm-interaction-standard.md`). §4.5 has the same error | Edit the references to `docs/<name>-checklist.md`, or move the three files into `docs/standards/` (pick one) |
| R4 | `agents/pm.md:2` | `extends: ../../common/agents/pm.md` | resolves only inside ai_workspace, through the `sync-agent-mirrors.ts` resolver (`templates/common/agents/pm.md`); dangling in a standalone or consumer checkout | Keep for the tooling; record as consumer-dangling (F6) |
| R5 | `agents/sd-analyst.md:91` | `../deliverables/templates/01_srs.md` | valid in the repository (`deliverables/` kept); consumer-dangling | F6 |
| R6 | `agents/read-only-analyst.md:101` | `../../docs/co-abap.context.md` | broken now (one level too deep) | Change to `../docs/co-abap.context.md` |
| R7 | `skills/dump-monitor/SKILL.md:100` | `../../.claude/commands/triage.md` | valid in the repository (mirror); consumers load `commands/triage.md` | Change to `../../commands/triage.md` |
| R8 | `skills/post-write-chain/SKILL.md:117` | `../accessibility-audit/SKILL.md` | valid (category C kept) | none; revisit if F5 removes `accessibility-audit` |
| R9 | `skills/post-write-chain/SKILL.md:119,130` | `../fiori-rap-dev/SKILL.md` | broken now (no such skill) | Remove the links, or point to the `fiori-developer` agent |
| R10 | `skills/abap-dev/SKILL.md:25`, `skills/dump-monitor/SKILL.md:23` | `relates_to: research-analysis` | valid (category C kept) | none; revisit if F5 removes it |
| R11 | `agents/architect.md:94,109,139`; `agents/pm.md:77,113,240`; `commands/memlog.md:38`; `commands/transport.md:56` | `/sync` | valid (`/sync` stays); consumer-facing (ADR-0003 (d)) | F6 |
| R12 | every agent's `governance:` frontmatter key and "Dispatch Protocol" section | `docs/lifecycle/agents/*.md`, `AGENTS.md` | valid (both stay); consumer-facing | F6 |
| R13 | `skills/desktop-app-fallback/SKILL.md:54,66` | `scripts/dev-sync.ts` | valid (stays); consumer-facing | F6 |
| R14 | `variant.json:150-151,240`; `docs/co-abap.context.md:121` | `source-command-celebrate` | created by S4 | Remove the entries in the same batch |
| R15 | `docs/co-abap.context.md:218` | `opencode.json` | created by A2 | Drop opencode from the "6 surfaces" note |
| R16 | `agents/pm.md:34,35,251` | `agent-lifecycle-manager`, `skill-lifecycle-manager`, decision records | created by S7, S8, S13 | Edit `pm.md`, or keep those skills |
| R17 | `deliverables/templates/abap_technical_design.md:132` | `docs/superpowers/` | created by D-2 | Edit the footer |
| R18 | `docs/context.md:528,536` | `procedures/`, `docs/procedure-schema-spec.md` | created by A10 and D-3 | Edit the paragraph |
| R19 | `CLAUDE.md:61,64,78,80` | `/commit-push-pr`, `/project-review` | created by C1 and C2 | Edit the command tables |
| R20 | `skills/SKILLS.md`, `agents/README*.md`, `scripts/SCRIPTS.md`, `**/skills.json`, `docs/skill-graph*`, `docs/VERSION_MANIFEST.md` | rows for removed items | created by every B batch | Regenerate (generators) or edit (indexes) |

### 8.4 Settings files, CI, and SAP integrity

- **Settings files.** Under the final scope, every script path referenced by
  `.claude/settings.json` (hooks and allow entries), `package.json` (`scripts`), `.mcp.json`,
  `.gemini/settings.json`, `.codex/hooks.json`, and `.github/workflows/ci.yml` is in the kept
  set, so slimming needs **no edit** to any of them. The only pending diffs are the
  pre-existing C5 working-tree edits (step 0):
  - `.claude/settings.json`: drop the empty `UserPromptSubmit` and `Stop` hook arrays; drop
    the `Bash(trail:*)` and `Bash(node dist/cli.js:*)` allow entries.
  - `.mcp.json`: drop the personal `trail` MCP server.
  - `package.json`: `bun-types` `^1.4.2` → `^1.4.5`; `js-yaml` `^5.4.2` → `^5.5.0` (with
    `bun.lock`).

  The user applies them, then runs `bun scripts/sap-integrity.ts sign`.
- **CI.** `ci.yml` is kept. Its steps call `audit.ts`, `dependency-audit.ts`, `test-runner.ts`,
  `validate-docs-links.ts`, `validate-abap-platform-parity.ts`, and `scripts/tsconfig.json`, and
  all of these are kept. Removing `scripts/tests/*.test.ts` (B29-B32) needs no step edit,
  unless `test-runner.ts` pins those files by name; verify this in step 9.
- **SAP integrity.**
  - `scripts/sap-integrity.ts` and `scripts/hooks/sap-action-audit.ts` reference
    `memory/audit/` only, and `memory/audit/` is kept.
  - Whether the integrity manifest lists any other file in this removal list could not be read
    by the agent (the path is denied). The user confirms this with
    `bun scripts/sap-integrity.ts verify-audit` before and after the PR.

## 9. Verification

a. **Per batch**:
   - `git status --short` shows only `D` entries for the batch (plus intended edits).
   - `grep -rn` across kept files for each removed path's basename returns no live reference
     not already listed in §8.
   - A Bash call, an Edit, and an Agent dispatch run without hook errors (validates C1).
b. **Final**:
   - Tree matches §4 plus the resolved §5.3 rows; nothing from §5.1/§5.2 remains
     (`git ls-files | grep -E '<remove-set regex>'` is empty).
   - `bun scripts/sap-mcp-proxy.ts --help` (or equivalent dry start, run by the user, since the
     proxy path is agent-denied) starts without a module-resolution error.
   - `bun scripts/co-abap/setup.ts --help`, `bun scripts/co-abap/vsp-task.ts --help`, and
     `bun scripts/co-abap/dispatch.ts --help` resolve their imports.
   - `bunx tsc --noEmit -p scripts/tsconfig.json` passes if the tsconfig is kept.
   - `.claude/settings.json` parses as JSON and every `command` path in `hooks` exists.
   - Plugin validation: `claude plugin validate .` (or the plugin-dev validator) passes;
     counts in `plugin.json`/`README.md` equal the measured counts.
   - Install the plugin from a local path into a scratch consumer project: 21 agents, the
     measured skill count, and 6 commands load; `/triage` and the `abap` MCP server start.

## 10. Decisions

*Ruled 2026-12-02 (user approval in chat) unless marked OPEN.*

| ID | Decision | Ruling |
|----|----------|--------|
| D1 | `plugin.json` launches `vsp` directly, bypassing `sap-mcp-proxy` (C2) | **OPEN.** This is ADR-0003 O1. The user has not ruled, and it affects SAP write access. It does not block deletion work, and slimming makes no change to it. Resolution is follow-up F7. |
| D1b | `SAP_FEATURE_*` defaults differ: `on` in `plugin.json` and `.mcp.json`, `off` in `.codex/config.toml` | **OPEN.** This is ADR-0003 O2. It is not touched by slimming and does not block deletion. |
| D2 | `source-command-celebrate` | **Remove** (§8.2 S4, verify before delete: edit `variant.json` and `docs/co-abap.context.md`). |
| D3 | `.claude/{agents,skills}` mirror trees | **Closed:** the trees and their generators stay (§14.1). |
| D4 | `agents/README*.md` inside `agents/` | **OPEN** (low risk). Move them if the §9-b install test shows the plugin loader treats them as agents. |
| D5 | `.github/workflows/ci.yml` | **Keep.** Edit only steps that call a removed script. None does under the final scope (§8.4). |
| D6 | `scripts/install-bun.*` | Keep `scripts/install-bun.sh` (`README.md` cites it) and `scripts/co-abap/install-bun.ts`. Remove `scripts/install-bun.ps1` after its referrer check (§8.2 B39). |
| D7 | Commit method | **A single PR through the existing `/sync` pipeline.** `dev-sync.ts` and `.githooks/pre-commit` stay, so no direct-commit exception is needed and `core.hooksPath` is not unset. |
| D8 | `ci-triage`, `zod-contract-gate` | Category B, on the removal list, but referrers were found (§8.2 S17, S18): verify before delete. |
| D9 | i18n skills (`i18n-audit`, `i18n-formatting`, `i18n-layout`, `i18n-locale-config`), `translate`, and the `i18n-specialist` agent | **Keep.** Category C is untouched. |
| D10 | Workspace-only agents (`automation-engineer`, `contract-gate-engineer`, `design-system-lead`) and workspace-ops skills | **Stay on the removal list,** except anything a kept file or a kept platform mirror references. Kept tooling includes the mirror generators and validators with their lib and helpers, `audit.ts`, `dev-sync.ts`, `sync-md.ts`, the gate hooks, `workspace-schema.json`, `variant.json`, `config/platforms/*`, and `docs/platform-setup/*`. Every candidate with a referrer is marked verify before delete in §8.2. |
| D11 | Settings files (`.claude/settings.json`, `.mcp.json`, `package.json`) | Changed **only by the user,** from diffs the automation role prepares (§8.4). The user then runs `bun scripts/sap-integrity.ts sign`. |
| D12 | ADRs and designs | ADR-0001 is removed with the workspace ADR content (§8.2 D-1). ADR-0002 and ADR-0003 are kept. `docs/designs/` is removed in the last batch, after the context-doc link is changed to the spec ID (§7 step 11). |
| D13 | `memory/audit/` | **Keep** as the local SAP audit runtime directory, untracked via `.gitignore` (§7 step 2). |
| D14 | `deliverables/` | **Keep.** `scripts/co-abap/new-requirement.ts` and the triage prompt and command use it. |

## 11. Risks

| ID | Risk | Likelihood | Impact | Mitigation |
|----|------|-----------|--------|------------|
| R1 | A removed script is still configured as a hook | Low (all hooked scripts are kept, §8.4) | High | §8.4 check; §9-a hook smoke test |
| R2 | A kept safety script imports a removed `scripts/lib/*` module, so the proxy fails to start and the abap MCP server goes down | Low | High | Only `scripts/lib` files outside the kept closure are removed (§8.2); §9-b proxy start check |
| R3 | `sap-integrity.ts` lists deleted files and fails closed | Low | High | The user runs `sap-integrity.ts verify-audit` before and after the change (§8.4) |
| R4 | Kept agents and skills send consumers to repository-only files (`/sync`, `AGENTS.md`, `docs/lifecycle/`) | High | Medium | Valid for maintainers; consumer scrub is follow-up F6 (§8.3) |
| R5 | Commit-protection policy blocks committing the change | Resolved | — | D7: single PR through `/sync` |
| R6 | Category C skills owned by removed agents (`design-foundation` by `design-system-lead`) become ownerless | Certain | Low | Accepted; category C review is a separate change |
| R7 | The next template upgrade (`upgrade-project.ts` from ai_workspace) re-delivers removed files | High | Medium | Follow-up F1 (backport allowlist); mark the project fleet-excluded for upgrades until F1 lands |
| R8 | Uncommitted C5 edits get mixed into the slimming diff | Medium | Low | Step 0 |
| R9 | This spec ends without a final `implemented` entry | Low (`docs/specs/` and `spec-register.ts` stay) | Low | Record `implemented` with `spec-register.ts` after merge |
| R10 | Kept tooling recreates removed workspace state (memory logs via `.githooks/commit-msg`, `sync-md.ts`) | Certain | Low | Resolved by keeping `memory/*.md` tracked (A3, A4 reversed); `memory/audit/` stays untracked via `.gitignore` |

## 12. Follow-up proposal: backport allowlist (F1)

Problem: this repo is "backported from the co-abap workspace". Without a filter, every future
backport or template upgrade restores the removed surface.

Proposal: add a committed allowlist, `.claude-plugin/backport-allowlist.txt` (one glob per line,
`!` prefix for exclusions), that is the single definition of what a plugin release contains:

```text
.claude-plugin/**
.mcp.json
README.md
README_ko.md
LICENSE
.env.sample
agents/*.md
commands/*.md
skills/<12 ABAP skills + approved category C skills>/**
scripts/sap-mcp-proxy.ts
scripts/sap-approve.ts
scripts/sap-integrity.ts
scripts/install-vsp.*
scripts/co-abap/**
scripts/hooks/sap-action-*.ts
scripts/lib/sap-action-lib.ts
scripts/lib/<dependency-report keeps>
config/sap-action-policy.json
config/env.sample
config/mcp.json.sample
docs/<referenced docs from §4.5 and §8>
```

Use: (1) a backport step copies only allowlisted paths from co-abap; (2) a small CI check fails
when `git ls-files` contains a path that matches no allowlist entry; (3) the upstream
ai_workspace upgrade flow honors the same file (filed as an upstream request, since
`upgrade-project.ts` is template-owned). Design and implementation are a separate spec after
this change lands.

F1 is refined by §14.3 and ADR-0003 (c).

**Follow-up register.** This register is the single numbering; §14 and ADR-0003 use the same
labels.

| ID | Follow-up |
|----|-----------|
| F1 | Backport allowlist and identity check (`.claude-plugin/backport-allowlist.txt`, `scripts/plugin-identity-check.ts`, CI wiring) |
| F2 | Codex plugin manifest. A Gemini CLI extension manifest is optional and not required now. |
| F3 | Move `.codex/config.toml` `sandbox_mode` and `approval_policy` out of `[features]` to the top level |
| F4 | CI review. Superseded in scope by D5: `ci.yml` is kept and only broken steps are edited. F4 remains only if a minimal plugin-validate job is wanted later. |
| F5 | Category C review (`design-foundation`, handbook, i18n, and the others) |
| F6 | Scrub consumer-facing references to repository-only files in kept agents, skills, and commands (ADR-0003 (d); §8.3 R4, R5, R11-R13) |
| F7 | Resolve D1 / ADR-0003 O1 (MCP launch path for marketplace installs) |
| F8 | Reconcile `docs/antigravity-setup.md` with `docs/platform-setup/antigravity.md` |

Labels F2 and F3 were reassigned on 2026-12-02. The earlier F2 (reference scrub) is now F6,
and the earlier F3 (resolve D1) is now F7.

## 13. Handoffs

- **PM:** sequence §7 steps 0-13. For each "verify before delete" row in §8, rule
  "fix referrer and delete" or "keep". G1 (`automation-engineer`) needs special attention while
  `/sync` dispatches it.
- **User:**
  - Step 0: apply and commit the settings diffs from §8.4, then run
    `bun scripts/sap-integrity.ts sign`.
  - Confirm with `sap-integrity.ts verify-audit` before and after the PR.
  - Rule on D1 and D1b (ADR-0003 O1 and O2) whenever ready; neither blocks this change.
- **Implementer (repository automation role):**
  - Run §7 steps 2-11.
  - Prepare the settings diffs; do not apply them.
  - Land the change as one PR through `/sync` (step 12).
- **DBA / SAP:** none. No SQL, CDS, or index change.

## 14. Plugin identity and backport guardrails

This section connects the slimming change to the plugin's identity decision. The normative text
lives in two places:

- [ADR-0003 Plugin Identity, Layering, and Backport Guardrails](../adr/0003-plugin-identity-and-backport-guardrails.md):
  identity statement, three layers, default-deny backport rule, consumer-facing agent rules,
  versioning and counts, non-goals, and open items O1-O5.
- [docs/co-abap-plugin.context.md](../co-abap-plugin.context.md): the path-level layer map,
  per-platform install, the backporter checklist, the SAP safety summary, and the
  never-backport list.

This section is a pointer plus the deltas the user ruled on 2026-12-02. If `docs/designs/` is
removed, nothing normative is lost.

### 14.1 User decisions that supersede earlier sections

| Decision | Supersedes | Effect on this design |
|----------|-----------|-----------------------|
| **Five supported platforms** — Claude Code, Gemini CLI, Codex CLI, Hermes, Antigravity (ADR-0003 U1) | §1 problem statement; G1; §5.1 "Other platforms" row; §5.3 rows for `config/platforms/`, `docs/platform-setup/`, `docs/antigravity-setup.md`; C1 deny-list note; §7 step 4; D3 | These **stay**: `.gemini/`, `.geminiignore`, `.codex/`, `.agents/`, `.hermes/`, `.claude/{agents,commands,skills}`, `GEMINI.md` (not renamed), `CODEX.md`, `HERMES.md`, `config/platforms/hermes-mcp.example.yaml`, `config/platforms/protected-paths.json` (including its gemini arrays), `docs/platform-setup/{antigravity,hermes}.md`, `render-commands.ts`, and the gemini entries in `docs/workspace-schema.json`. Only `.zcode/` and `opencode.json` remain in batch A1. D3 is closed: the mirror trees and their generators stay. |
| **Gemini CLI kept as is; removal deferred** (ADR-0003 O3) | none (new) | No Gemini removal is planned. It happens only if forced, for example by upstream discontinuation or validator breakage. ADR-0003 O3 records the removal surface so that a later decision is cheap. |
| **Antigravity supported** (ADR-0003 U1) | the earlier §14.2 statement that it was unsupported | Its real footprint is `GEMINI.md`, `.agents/*`, and `docs/platform-setup/antigravity.md`. `docs/antigravity-setup.md` contradicts `docs/platform-setup/antigravity.md`; reconciling them is follow-up **F8**. |
| **Out of scope: Claude Desktop chat/Cowork and ChatGPT** (ADR-0003 (g)) | none (new) | Claude Desktop chat/Cowork would need an MCPB bundle or `claude_desktop_config.json`. ChatGPT would need a remote MCP endpoint, which would expose SAP access outside the local stdio and tty-approval safety model. The Claude Desktop **Code tab** is covered by the Claude Code plugin. Supporting either later requires a new ADR. |
| **Maintainer tooling kept largely as is** (ADR-0003 U4) | §5.2 "Workspace scripts" row; §5.1 "Git governance" row; C1; D5; D7; R1; R5; §13 implementer note | Kept: `audit.ts`, `dev-sync.ts`, `sync-md.ts`, the `scripts/hooks/*` gates, `.githooks/`, the mirror generators and validators, and their `scripts/lib` and `scripts/helpers` import closure. Batch B3 shrinks to scripts outside the reference closure (§8.2 B-scripts). No settings hook entry points at a removed file (§8.4). D7 is ruled: a single PR through `/sync`. |
| **Slimming re-scoped; final removal list** (ADR-0003 U4; §10 D2, D9-D14) | §5.1 / §5.2 removal scope | The final list is in §8.1 and §8.2: 75 entries, 42 of them verify before delete. Kept: `deliverables/`, `docs/lifecycle/`, `docs/governance/`, `docs/specs/`, `template-version.txt`, `memory/audit/` (untracked), the i18n skills, `translate`, and `i18n-specialist`. Workspace-only agents and ops skills are removed unless a kept file references them. |
| **Follow-up renumbering** (ADR-0003 U5) | §12 "Other follow-ups" | **F2** is now a Codex plugin manifest; a Gemini CLI extension manifest is optional, not required now. **F3** is now moving `.codex/config.toml` `sandbox_mode` and `approval_policy` out of `[features]`. The earlier F2 (reference scrub) becomes **F6**, and the earlier F3 (resolve D1) becomes **F7**. **F8** (new) reconciles the two Antigravity setup docs. F1, F4, and F5 are unchanged. |

### 14.2 Hard-wiring findings (read-only, 2026-12-02)

- **`.zcode/`.** Not wired into `scripts/validate-abap-platform-parity.ts` or
  `scripts/lib/platforms.ts`, and it holds only `plans/`. `models.zcode` in
  `docs/workspace-schema.json` is read by `validate-model-registry.ts`. That is a model-tier
  entry, not the directory. Safe to remove `.zcode/`.
- **`opencode.json`.** Listed in the parity validator's `MCP_CONFIGS` as `conditional: true`,
  so it is skipped when absent. It is also referenced by upgrade and template tooling
  (`lib/upgrade-policy.ts`, `validate-templates.ts`), which are re-scoped removal candidates.
  Not hard-wired; safe to remove.
- **Hermes.** Hard-wired. The parity validator fails without
  `config/platforms/hermes-mcp.example.yaml` (`approvals.mode: manual`) and without
  `docs/platform-setup/hermes.md`, and that doc must reference
  `config/platforms/protected-paths.json`.
- **Antigravity.** Hard-wired, and supported. The parity validator fails without
  `docs/platform-setup/antigravity.md`, and `lib/platforms.ts` keeps an `antigravity` profile
  that owns `GEMINI.md`.
- **Gemini CLI.** Wired into many places, which is why its removal is deferred (ADR-0003 O3):
  - `render-commands.ts`
  - the `.gemini` leg of `sync-skills.ts`
  - the gemini block of `validate-abap-platform-parity.ts`
  - the gemini arrays and `platforms.gemini` in `protected-paths.json`
  - `models.gemini` and `models.gemini-cli` in `workspace-schema.json`
  - `.githooks/post-checkout`
  - L0-managed scripts that would each need a `LOCAL-PATCH` marker and an upstream request

### 14.3 Backport guardrail (replaces the F1 sketch in §12)

- F1 implements ADR-0003 (c): a default-deny `.claude-plugin/backport-allowlist.txt` with layer
  headers and a plugin-owned marker class, and an identity check (proposed
  `scripts/plugin-identity-check.ts`) run in review and CI.
- The §12 glob sketch remains a starting point, with two differences: Layer T entries are
  listed by exact path, and the five platforms' mirrors are listed under `# layer: mirror`.
- Until F1 lands, reviewers apply the backporter checklist in `docs/co-abap-plugin.context.md`.

### 14.4 Placement after slimming (decided, D12)

- **`docs/adr/`:** stays and holds plugin-level ADRs.
  - ADR-0001 is removed (§8.2 D-1; no referrer).
  - ADR-0002 and ADR-0003 are kept.
- **`docs/designs/`:** removed in the last batch (§7 step 11), this file included. First, the
  context doc's link to this file is changed to the spec ID.
- **Keep set:** `docs/co-abap-plugin.context.md` and
  `docs/adr/0003-plugin-identity-and-backport-guardrails.md` are in the §4.5 keep set. The
  allowlist (F1) marks both as plugin-owned.

### 14.5 Follow-up labels

§12 holds the follow-up register: F1-F8 with the 2026-12-02 reassignment. §14 and ADR-0003 use
the same labels:

- F2 is the Codex manifest; the Gemini manifest is optional.
- F3 is the `.codex/config.toml` key fix.
- F6 is the consumer reference scrub.
- F7 resolves O1.
- F8 reconciles the Antigravity docs.
