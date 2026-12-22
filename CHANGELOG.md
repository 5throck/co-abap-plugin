# Changelog

All notable changes to **co-abap-plugin** are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versions follow [Semantic Versioning](https://semver.org/).

---

## [Unreleased]
- **[2026-12-22]**: feat(models): **refresh Claude 3-tier mapping to `claude-opus-5-6` (High) / `claude-sonnet-5-6` (Medium); Low stays `claude-haiku-5-5`.** Updated `docs/workspace-schema.json`, tier-model prose in `AGENTS.md`, `CLAUDE.md`, `docs/context.md`, execution-plan templates, user guides, and regenerated `docs/VERSION_MANIFEST.md`. Design `docs/designs/2026-12-22-claude-5-6-tier-model-refresh-design.md`. | automation-engineer
- **[2026-12-17]**: chore(upgrade): **sanctioned one-off template upgrade 0.32.2 → 0.34.0 (Backport-Source: co-abap@0c4bc3742).** Templates, scripts, skills, mirrors and docs refreshed; plugin identity guardrails (ADR-0003) applied — re-delivered workspace-only trees (`procedures/`, `schemas/`), unsupported `opencode.json`, and the two removed workspace skills (`source-command-celebrate`, `update-bun-packages` incl. mirrors) were not kept; the custom plugin `.github/workflows/auto-merge.yml` was preserved; 11 deliberately deleted paths were tombstoned; the `CLAUDE.md` skeleton conflict is preserved (option a); the four conflict files superseded by the template (`agent-lifecycle-audit.ts`, `lifecycle-sync-audit.ts`, `skill-session-review.ts`, `skills/project-review/SKILL.md`) and `docs/context.md` took the template copy.

- **[2026-12-17]**: fix(hooks): dedupe Claude/Gemini hook registrations and resolve every hook script command through `${CLAUDE_PROJECT_DIR:-.}` (T-20261215-002).
- **[2026-12-05]**: security(codeql): refresh the delivered handbook and lifecycle scripts from the template with the 2026-12-05 CodeQL fixes (fixed-point tag/comment stripping, ReDoS-safe regexes, URL scheme checks, backslash-aware escaping, `helpers/sanitize-strings.ts`). | automation-engineer |
- **[2026-12-02]**: chore(plugin): slim the workspace scaffold and define the plugin identity (ADR-0003). **Removed**: 31 workspace-only scripts (with their tests and helpers; the four `scripts/tests/*.test.ts` files were kept because the `common` suite in `test-suites.json` targets `scripts/tests`), 5 workspace-operations skills (`delegate-to-hub`, `update-bun-packages`, `standup-synthesizer`, `finishing-a-development-branch`, `source-command-celebrate`) and their platform mirrors and lifecycle records, the workspace-only data trees (`decisions/`, `governance/`, `process/`, `procedures/`), `docs/superpowers/`, and the unsupported-platform leftovers `.zcode/` and `opencode.json`; `memory/*.md` logs stay tracked (only `memory/audit/` is untracked). **Added**: ADR-0003 (plugin identity and backport guardrails), `docs/co-abap-plugin.context.md` (plugin identity context), and the plugin-slimming design with its backport guardrail design (`docs/designs/plugin-slimming-design.md`, registered in the spec registry). **Updated**: `variant.json`, `.gitignore`, `scripts/SCRIPTS.md`, `skills/SKILLS.md`, skill graph, `VERSION_MANIFEST`, `skills/.sync-skills-managed.json`, and stale doc references to the removed items. **User-visible**: the removed scripts, skills, trees and platform files are no longer shipped with the plugin. Follow-ups F1-F8 are listed in design section 12. | automation-engineer
- **[2026-12-01]**: **Added**: `test-suites.json` — ADR-0106 project-owned test manifest (T-20261129-007 fleet adoption sweep; PM ruling: declared = discovered today, no behavior change). Empty declared-suite set: the repo's real layout is exactly the fleet baseline (flat `scripts/tests/*.test.ts`) plus, where present, the auto-run builtin `unit` (`tests/unit`), so `bun scripts/test-runner.ts all` now provably discovers every real test and fails closed on regressions.
- **[2026-11-30]**: fix(parity): complete the 0.32.2 co-abap platform contract — `.codex/config.toml` abap server re-pointed to `scripts/sap-mcp-proxy.ts` (matching the re-pointed `.mcp.json`) and gains `sandbox_mode = "workspace-write"` + `approval_policy = "on-request"` (fleet sibling values, deny-rules contract); SAP safety (proxy) & approvals prose added to AGENTS.md/CLAUDE.md/CODEX.md/GEMINI.md (instruction-sections contract; CLAUDE.md addition lands inside the project-canonical §3 per the adjudication preserve); four orphan `.codex/skills` mirrors removed (project-to-variant, simulate-pipeline, upgrade-project, variant-feature — workspace-L0 skills never in this project roster; skills-mirrors contract); ADR-0002 dead links dereferenced (targets never committed here; first run of the 0.32.2 doc-link gate). `validate-abap-platform-parity.ts` now PASS. | automation-engineer |

- **[2026-11-30]**: chore(upgrade): template 0.10.0 → 0.32.2 wave via `upgrade-project.ts --prune-removed` with NO adopt-template grants (owner-approved supervised adjudication, option a). Delivers the 623-path refresh: scripts lane, sap-action trio (`scripts/hooks/sap-action-audit.ts` 2.0.0, `scripts/hooks/sap-action-gate.ts` 3.0.0, `scripts/lib/sap-action-lib.ts` 2.1.0 — plain adds after the upstream SCRIPTS.md registry-gap fix, upstream U-20261130-001, template PR 5throck/ai-workspace-standards#2276), `scripts/sap-mcp-proxy.ts` with `.mcp.json` mcpServers.abap re-pointed to the proxy, `config/sap-action-policy.json`, agents/skills/commands/docs seeds and config. CLAUDE.md carries the 0.32.2 merge output (11 COMMON-CLAUDE zone updates + skeleton inserts claude-s2/s45/s5/s6) with all project out-of-zone content preserved (§1 hook table, §2 plugin command catalog, §3 `.mcp.json`/abap MCP identity, teammateMode, Setup/Consumer Project Integration, Session Start Checklist); the claude-s3 skeleton replace stays blocked-preserved (project §3 canonical — permanent divergence, expected re-block each wave per the adjudication). 9 PRESERVE-KEEP section groups recorded; EVICTED-LINES/PENDING-BACKPORT transparency listings accepted as ADOPT-TEMPLATE per the ruling. Known immediate hand-merges (next commit) and deferred passes (5 same-version skill drifts, 8 context-commonization reviews) tracked per the adjudication table. template-version.txt → 0.32.2. | automation-engineer |
- **[2026-11-12]**: chore(trail): migrate the code-graph tooling from graft to trail — MCP server entry renamed `graft` -> `trail` (`command: trail`, args `mcp`) in `.mcp.json`, `.agents/mcp.json`, `.gemini/settings.json`, `.codex/config.toml`, `opencode.json`; `.claude/settings.json` drops all graft hooks, status lines and the duplicated PostToolUse entries, adds the trail SessionStart hook and `Bash(trail:*)` permission; deleted the obsolete `.claude/helpers/graft-hooks.cjs` and `graft-statusline.cjs`. docs(governance): remove retired `docs/governance/agents/pm-gateway-workflow.md` (fleet-wide retirement, DEC-20261028-05) and re-point the dangling references in `AGENTS.md` (§3 thin-dispatcher note, footer) and `HERMES.md` to `AGENTS.md` §3 / `agents/pm.md`.
- **[2026-09-26]**: docs(setup): add Bun to the `docs/plugin-setup.md` prerequisites — §2-B's automated hook (`bun "$CLAUDE_PLUGIN_ROOT/scripts/sync-md.ts"`) and the dev-sync utilities require the Bun runtime, but the prerequisites list never mentioned it (found during the bun/bunx default-availability review; install commands mirror the README).
- **[2026-09-26]**: fix(hooks): drop `${CLAUDE_PROJECT_DIR:-.}` shell expansion from the statusLine command in `.claude/settings.json` — the same POSIX-only syntax removed from the graft PostToolUse hooks in b46a2da, missed there because the statusLine entry lives outside the `hooks` block. Plain relative command now (cwd is the project root; the helper resolves `CLAUDE_PROJECT_DIR` internally).
- **[2026-09-26]**: fix(mcp): drop the stray `@nanonets/graft` argument from the graft server entry in `.gemini/settings.json` — a regression reintroduced by the 2026-09-26 workspace sync (commit b46a2da^): the Sep-20 fix f4cc29a had cleaned `.mcp.json`, but the sync overwrote `.gemini/settings.json` with the co-abap copy that still carried the stale form. `graft mcp` reads the second argument as a repository dir, so Gemini CLI sessions got a graft stdio server that failed to resolve this repo's graph. Back to the clean `["mcp"]` form, matching `.mcp.json` and `.agents/mcp.json`.
- **[2026-09-26]**: fix(plugin): cross-platform packaging fixes from the Windows/macOS/Linux support audit. `.claude-plugin/plugin.json` — removed the dangling `"hooks": "./hooks/hooks.json"` reference (the file was deleted 2026-07-08 when hooks moved to consumer-side settings; every platform hit it at plugin load) and switched the abap MCP server to the documented plugin-bundle form `"${CLAUDE_PLUGIN_ROOT}/vsp"` — the previous bare `vsp` PATH lookup never matched either documented install location, so consumers following the README or plugin-setup flows got no working MCP server. `docs/plugin-setup.md` — vsp prerequisite corrected to plugin-root install via `scripts/install-vsp.{sh,ps1}` (was the unreachable `~/abap` location). `.claude/settings.json` — graft hook commands no longer rely on `${CLAUDE_PROJECT_DIR:-.}` shell expansion and the sync-md hook drops `2>/dev/null || true` (POSIX-only syntax that fails under cmd.exe/PowerShell; the helper resolves `CLAUDE_PROJECT_DIR` internally). `.mcp.json.sample` — header now states the three `abap-*` entries are per-OS alternatives to keep exactly one of (an as-is copy launched three duplicate vsp servers) and that `./vsp` expects the binary at the project root. `ci.yml` — audit job now runs a `fail-fast: false` matrix over ubuntu/macos/windows so packaging regressions surface in CI (secret-scan stays ubuntu-only: docker-based gitleaks). Design: `docs/designs/2026-09-26-cross-platform-plugin-fixes-design.md`.
- **[2026-09-26]**: chore(sync): reflect the co-abap workspace (2026-09-26 state, waves #144–#160) into the plugin repo. **Agents**: all 21 definitions refreshed to the W4 thin-dispatcher format (ADR-0090) and `i18n-specialist` added. **Skills**: all refreshed; `design-foundation` added; `handbook`/`explain-me` now carry their assets/examples/references/templates sub-dirs; mirrored across `.agents`/`.claude`/`.codex`/`.gemini` plus the new fifth `.hermes` mirror (ADR-0088). **Docs**: `AGENTS.md` regenerated thin-dispatcher body, ADR-0002, `docs/governance/agents/` workflow docs, lifecycle records (+7 new), context pair, user guides, country-profiles, deliverables templates 05/06 promoted. **Scripts**: full overlay including `scripts/lib/{platforms,upgrade-policy,dependency-guard}.ts`, `regenerate-agents-md.ts`, `review-baseline.ts`, `co-abap/atc-rulepack.json`; plugin-only `install-*.{sh,ps1}`, `scripts/package.json`, `helpers/generate-variant.ts` kept and re-registered in `SCRIPTS.md` (144 scripts verified). **Security posture adopted from upstream**: `.env.sample` example password redacted; committed `SAP_FEATURE_*` defaults flipped to `off` in `.claude/settings.json`/`.codex/config.toml`/`.gemini/settings.json` (plugin.json consumer flags unchanged); `.gitleaks.toml` now scans `memory/` per upstream policy (verified clean locally), drops the co-abap-specific `DEVELOPER:Down1oad` stopword, adds the `scratch/` exclusion. **Plugin-local preserved**: CLAUDE.md Setup/Consumer Integration sections, `.claude/settings.json` sync-md hook, `.codex/hooks.json` SessionStart design, `.gitignore` extras (`.mcp.json`, `bun.lockb`), plugin READMEs (counts refreshed to 21 agents / 47 skills), `docs/specs/registry.json`, `CHANGELOG.md`, `commands/`, `config/`, `.claude-plugin/`. Gates: `audit.ts` PASS, `verify-scripts.ts --verify` 144 OK, agent/skill validators PASS, `gitleaks detect` clean. Design: `docs/designs/2026-09-26-co-abap-sync-design.md`.
- **[2026-09-20]**: fix(ci): declare js-yaml (^5.4.2) in devDependencies — the audit scripts import it, but it was only resolvable through the parent workspace node_modules on operator machines, so the first-ever CI run (enabled today) failed module resolution.
- **[2026-09-20]**: fix(mcp): drop the stray `@nanonets/graft` argument from the graft server entry in `.mcp.json` — `graft mcp` reads that position as a repository dir, so the stdio server failed to resolve this repo's graph and walked up to the workspace root's graph. Matches the clean form in `.agents/mcp.json` and the common template. Fleet follow-up to co-newbiz PR #390.
- **[2026-09-20]**: chore(upgrade): template upgraded to 0.6.0 via `upgrade-project.ts --prune-removed` (2026-09-20 evening resync Step 4) — delivers the common-template LF-enforcement `.gitattributes` block (`*.html/css/js/json/md text eol=lf`), closing the Windows CRLF smudge that failed the pre-push VERSION_MANIFEST gate on 6 of 8 fleet repos; same-version script drift restored to canonical, project-specific gitleaks allowlist entries preserved via merge-aware upgrade `audit.ts` + `verify-scripts.ts --verify` clean post-upgrade.

- **[2026-08-21]**: chore(upgrade+governance): synced template infrastructure via `upgrade-project.ts` (`docs/context.md` v2.1 → v2.4) and backfilled a substantial pre-existing governance gap surfaced by the sync. **Template sync**: `.gitleaks.toml` merged (correctly found zero project-only entries to preserve), 104 script/skill/doc sync operations. **Governance backfill (pre-existing, unrelated to the template sync itself)**: all 21 `agents/*.md` files were missing `lifecycle.phase`/`lifecycle.governance` frontmatter entirely — added `lifecycle: {phase: production, created, last_updated, governance: docs/lifecycle/agents/<name>.md}` to each (`bun scripts/validate-agents.ts` now passes with 0 errors; the `docs/lifecycle/agents/` governance-record directory itself is left absent, matching the same warn-only, frontmatter-first pattern already established elsewhere in this template family, e.g. `co-game`). `scripts/SCRIPTS.md` didn't exist at all — generated via `verify-scripts.ts --generate` then corrected 51 version placeholders against each file's real `@version` header (the generator defaults everything to `1.0.0`); registered `new-requirement.test.ts` and added its missing `@version` header. Moved `CONTRIBUTING.md`/`PR_BODY.md` from the project root to `docs/` (File Organization Policy — non-standard root `.md` files are prohibited; `PR_BODY.md` in particular looked like stale scratch content from a prior PR draft, kept rather than deleted since its provenance wasn't fully clear). `bun scripts/audit.ts` and `gitleaks detect` both pass clean.
- **[2026-08-18]**: chore(align): align agents, skills, and scripts with `templates/co-abap` (canonical variant template). **Agents (20 files)**: replaced legacy-format agent definitions with the current template versions (governance frontmatter `status`/`tier`, PM-ONLY INVOCATION sections, Activation Instructions / Output Format structure); `pm.md` now uses the resolved variant version (extends the workspace `templates/common/agents/pm.md` chain, matching the scaffolded co-abap project); added `agents/README.md`/`README_ko.md`. **Skills (12 SKILL.md)**: updated to template versions with full lifecycle frontmatter (version, last_reviewed, owner, prerequisites). **Scripts**: updated 8 variant scripts (dispatch trio, new-requirement, retry-handler 1.0.2, setup, vsp-publish, vsp-task) and added 4 new ones (install-bun.ts, install-vsp.ts, scratch-cleanup.ts, vsp-audit.ts); restructured the ADR-0050 dispatch wrappers — common logic now at `scripts/dispatch-{parallel,serial}.ts`, variant wrappers at `scripts/co-abap/dispatch*.ts` (`package.json` and `AGENTS.md` references updated). **Fixed a pre-existing template bug surfaced during alignment**: the variant dispatch wrappers' import path `../../dispatch-*.ts` is wrong for every scaffolded layout (resolves outside the project) — corrected to `../dispatch-*.ts` in this project's copies; the template itself still carries the bug. Updated the Scripts table in `docs/co-abap.context.md` to match. `bun scripts/audit.ts`, `validate-docs-links.ts`, `agent-verify.ts` all pass.

- **[2026-08-18]**: docs(context): align `docs/co-abap.context.md` and `docs/context.md` with the canonical templates (`templates/co-abap/docs/co-abap.context.md`, `templates/common/docs/context.md`). **co-abap.context.md**: restored the 4 missing `VARIANT-INJECT` markers (Environment Setup x2, `guidelines [REQUIRED]` + `END VARIANT-INJECT`), added the missing `Read-Only Analyst`/`Schema Inspector` agent rows and `Dump Monitoring`/`Performance Tuning` skill rows (the files/directories already exist in this project but were omitted from the tables), fixed the archiving target (`docs/history.md` → `memory/`), and updated the footer. **context.md**: bumped the 3-Tier model mapping to the current generation (`gemini-3.7-flash`, `claude-opus-5-0`, `claude-sonnet-5-0`), added the "Skills needing non-English reference data" note, completed the Lifecycle Management section, and added the Platform Hooks & Governance Enforcement section (Hook Support table, GateGuard pre-edit gate, Prompt Defense, `nul` avoidance, Sequential Branch Dependency ADR-0038) — adapted for this project: no CONSTITUTION/ADR links (the project has neither), and the `nul`-detection claim was softened because this project's `audit.ts` copy is a generation behind. context.md version 2.0 → 2.1.

- **[2026-08-18]**: fix(hooks): align `.githooks/commit-msg` with the canonical L1 hook — the project copy's memory-log dedup used `grep -qF "## $COMMIT_MSG"`, which does not match the new dev-sync's `## Session Summary
<msg>` block, so every `/sync` commit left a duplicate memory entry in the working tree (repo never clean). Canonical hook uses exact full-line match (`grep -qxF "$COMMIT_MSG"`) and the `## Session Summary` 4-section format, and adds the English commit-message gate; removes the legacy CHANGELOG auto-add (handled by the `/changelog` command and the new pipeline's `[Unreleased]` gate).

- **[2026-08-18]**: chore(scripts): upgrade `dev-sync.ts` to the canonical v1.5.4 pipeline (L1 `templates/common`) with its supporting toolchain — `lib/language-guard.ts`, `retry-handler.ts` 1.0.1, `gen-pr-body.ts`, `sync-skills.ts`, `validate-docs-links.ts`. The old project copy had no `@version` header, lacked `--body-file` argument parsing (it mangled the commit message into the PR branch name), and ran no audit/language/link gates. The new pipeline adds: `--body-file` PR-body support, English commit/PR language gate, documentation link validation gate, workspace audit gate, CHANGELOG `[Unreleased]` gate, memory archival, QA pre-checks, and skill sync to platform directories. Also upgraded `skills/sync/SKILL.md` 1.0.0→1.2.0 (canonical L1) and re-synced the `.claude/`/`.gemini/`/`.agents/` platform skill mirrors; fixed a pre-existing broken link in `docs/co-abap.context.md` (§8 rationale pointed at a workspace-root `docs/constitution/08-coding-guidelines.md` that does not exist in this project — now points at the project's own `context.md#coding-guidelines`), which the new link-validation gate requires to pass. Note: this project still runs an older `audit.ts` and lacks `SCRIPTS.md`/other L1 scripts; a full `upgrade-project.ts` template sync is the recommended follow-up.

### Fixed

- **[2026-08-17]**: fix(git): add merge=union drivers to .gitattributes to prevent CHANGELOG/memory conflicts
- **[2026-08-15]**: fix: correct PostToolUse hook schema and tighten local git permissions
- **[2026-07-09]**: fix: critical gemini blockers and platform parity improvements from project review
- **[2026-05-25]**: fix: test changelog and memory automation

### Changed

- **[2026-08-15]**: chore: rename project to co-abap-plugin and update GitHub repo references
- **[2026-07-10]**: docs: update README skill count after parent sync (15 skills)
- **[2026-07-10]**: chore: sync skills/agents/docs from abap_vibe_coding parent project
- **[2026-07-08]**: chore: update memory log for PR #66 merge
- **[2026-07-08]**: chore: update memory logs for 3-layer skill architecture PR
- **[2026-07-08]**: chore: update memory log
- **[2026-07-08]**: `AGENTS.md`: Expanded to 505 lines with 6-Phase Workflow, Deliverables Pipeline, PM Dispatch Protocol
- **[2026-07-08]**: `CLAUDE.md`: Added CLI vs Desktop App section, 3-Tier Model Mapping, plugin Setup guide
- **[2026-07-08]**: `GEMINI.md`: Added recommended mode, custom commands, coexistence/migration notes
- **[2026-07-08]**: `.claude/settings.json`: Fixed `SAP_ALLOWED_PACKAGES`, added hooks and `enableAllProjectMcpServers`
- **[2026-07-08]**: `.claude/commands/sync.md`: Added Pre-PR Security Gate
- **[2026-07-08]**: Synced 8 agent files from upstream (pm, dba, handoff-spec, read-only-analyst, security-monitor, test-runner)
- **[2026-07-08]**: `scripts/audit.sh` + `audit.ps1`: CONSTITUTION.md check downgraded to WARN for distributable plugins
- **[2026-07-08]**: `scripts/sync-md.ts`, `scripts/audit.ts`, `scripts/setup.ts`, `scripts/vsp-publish.ts`: New TypeScript implementations (Bun runtime, single source of truth)
- **[2026-07-08]**: `scripts/dev-sync.ts`: Updated to call .ts scripts directly; removed sh/ps1 fallback paths
- **[2026-07-08]**: `.githooks/pre-commit`, `.githooks/pre-push`: Migrated from `audit.sh` to `bun scripts/audit.ts`
- **[2026-07-08]**: **Scripting model**: Migrated from hybrid sh/ps1 + ts to **TypeScript (Bun) as single source of truth**. Only `install-bun.sh/.ps1` and `install-vsp.sh/.ps1` remain as shell bootstrap scripts.
- **[2026-07-08]**: `.claude/settings.json` PostToolUse hook: `bash scripts/sync-md.sh` → `bun scripts/sync-md.ts`
- **[2026-07-08]**: All documentation references updated: CLAUDE.md, GEMINI.md, README.md, README_ko.md, docs/context.md, docs/plugin-setup.md, docs/setup-guide.md, docs/co-abap.context.md, docs/antigravity-setup.md, agents/pm.md, skills/abap-dev/SKILL.md, all commands/*.md
- **[2026-07-08]**: `scripts/README.md`, `scripts/README_ko.md`: Rewritten to reflect TypeScript-only model
- **[2026-07-08]**: `scripts/package.json`: Added npm scripts for `sync-md`, `audit`, `sync`, `setup`, `task`, `publish`
- **[2026-05-24]**: Documentation organization aligned with parent project improvements
- **[2026-05-24]**: Agent dispatch patterns standardized
- **[2026-05-24]**: README updated with current agent (20) and skill (9) counts
- **[2026-05-25]**: Unified **Hybrid Scripting Automation** model with core project. Utility `.ts` scripts (`dev-sync`, `audit`, etc.) removed to rely purely on native `.ps1`/`.sh`, keeping `.ts` specifically for Agent Orchestration (`dispatch`, `verify-skills`).
- **[2026-05-23]**: CLAUDE.md: replace minimal session start with standard 6-step checklist
- **[2026-05-23]**: Add ## Environment Setup section and register Session Start Skills in docs/context.md
- **[2026-05-23]**: Add standard slash commands, smart pre-commit hook (memory/ exclusion), and Coding Guidelines section to docs/context.md

### Added

- **[2026-07-09]**: feat: add base-map MCP code quality scan to project-review skill
- **[2026-07-08]**: Cross-platform skills (sync, project-review, meeting) for Claude, Gemini, and Antigravity
- **[2026-07-08]**: `.claude/commands/project-review.md`: 6-phase PM-led workspace audit command
- **[2026-07-08]**: `.gemini/commands/sync.md`, `.gemini/commands/project-review.md`, `.gemini/commands/meeting.md`
- **[2026-07-08]**: `.codex/config.toml` + `.codex/hooks.json`: Codex platform configuration
- **[2026-07-08]**: `skills/project-review/SKILL.md` registration stub
- **[2026-07-08]**: `skills/meeting-facilitation/SKILL.md` registration stub
- **[2026-07-08]**: `agents/handoff-spec_ko.md`: Korean translation of agent handoff spec
- **[2026-07-08]**: `deliverables/` templates (10 files): SRS, Technical Design, Implementation Plan, QA Report, etc.
- **[2026-07-08]**: `docs/co-abap.context.md`: ABAP-specific configuration layer
- **[2026-07-08]**: `scripts/agent-create.ts`, `agent-delete.ts`, `agent-list.ts`, `agent-verify.ts`: Agent CRUD CLI
- **[2026-05-24]**: `.mcp.json`: Single Source of Truth for MCP configuration (abap, abap-docs, sap-docs)
- **[2026-05-24]**: Skills index (skills/SKILLS.md) with auto-discovery documentation
- **[2026-05-24]**: Agent dispatch templates (templates/dispatch-parallel.md, templates/dispatch-serial.md)
- **[2026-05-24]**: Agent handoff specification (agents/handoff-spec.md)
- **[2026-05-24]**: Desktop App fallback skill (skills/desktop-app-fallback/SKILL.md)
- **[2026-05-24]**: Bun-based TypeScript scripts (9 files) for cross-platform compatibility
- **[2026-05-23]**: `.githooks/pre-commit`: Add Markdown date auto-bumper and CHANGELOG auto-dating logic. Automatically updates `Last Updated:` date in staged `.md` files upon commit, and injects date into undated `CHANGELOG.md` entries.
- **[2026-05-23]**: `docs/context.md`: Add `security-monitor` (Security group) to Agents table.
- **[2026-05-23]**: `AGENTS.md`: Register `security-monitor` agent formally in the global Agent Roster.
- **[2026-05-23]**: GEMINI.md: full Antigravity 2.0 / Gemini CLI configuration with Context Loading, tool safeguards, Planning Mode artifacts, and Subagent orchestration
- **[2026-05-23]**: AGENTS.md: canonical 14-agent index with dispatch protocol and skills table

### Removed

- **[2026-07-08]**: 16 shell script files deleted: `audit.sh/.ps1`, `dev-sync.sh/.ps1`, `git-sync.sh/.ps1`, `setup.sh/.ps1`, `sync-md.sh/.ps1`, `vsp-audit.sh/.ps1`, `vsp-publish.sh/.ps1`, `vsp-task.sh/.ps1`
- **[2026-07-08]**: `hooks/hooks.json`, `.codex/hooks.json`: Removed duplicate PostToolUse hook definitions (consolidated to `.claude/settings.json`)
- **[2026-07-08]**: `scripts/gen-pr-body.sh/.ps1`, `scripts/health-check.sh`, `scripts/sync-mcp.sh`: Removed obsolete scripts
- **[2026-05-23]**: `README.md` / `README_ko.md`: Remove obsolete manual kickoff instruction text.

### Technical Details

- **[2026-05-24]**: Applied improvements from abap_vibe_coding parent project
- **[2026-05-24]**: Enhanced agent coordination with standardized templates
- **[2026-05-24]**: Improved error recovery and context passing patterns

### Removed (2026-05-23 Plugin Intent Alignment)

- **[2026-05-23]**: `AGENTS.md`, `GEMINI.md`, `docs/context.md`, `memory/`: Removed live governance and memory artifacts from the plugin package to align with the lightweight design intent. These configurations now strictly live in the reference parent project `abap_vibe_coding`.

### Fixed (2026-05-23 Audit Script — Relative Link Filter)

- **[2026-05-23]**: `scripts/audit.sh` / `audit.ps1`: Add `../../` relative-path exclusion to markdown link checker — GitHub Security Advisory links (`../../security/advisories/new`) are cross-repo relative URLs, not local file paths, and must be excluded from broken-link validation

### Added (2026-05-23 Project Structure Compliance)

- **[2026-05-23]**: `SECURITY.md`: Security vulnerability reporting policy (CONSTITUTION §1 required file)
- **[2026-05-23]**: `.github/pull_request_template.md`: Standard PR body template (CONSTITUTION §1 required file)
- **[2026-05-23]**: `.gemini/settings.json`: Gemini CLI project settings (CONSTITUTION §1 required file)
- **[2026-05-23]**: `scripts/git-sync.sh` / `git-sync.ps1`: Cross-platform git sync script pair (CONSTITUTION §3 script parity rule)
- **[2026-05-23]**: `.claude/commands/triage.md`: Triage slash command — sync with abap_vibe_coding
- **[2026-05-23]**: `.claude/commands/transport.md`: Transport slash command — sync with abap_vibe_coding
- **[2026-05-23]**: `.claude/commands/celebrate.md`: Celebrate slash command — sync with abap_vibe_coding

### Fixed (2026-05-23 Project Structure Compliance)

- **[2026-05-23]**: `.claude/settings.json`: PostToolUse hook matcher extended to `Write|Edit|mcp__abap__WriteSource|mcp__abap__EditSource` — ABAP MCP write calls now trigger the sync-md audit script (parity with abap_vibe_coding)

### Fixed (2026-05-22 Skill Command Wrappers)

- **[2026-05-23]**: `.claude/commands/abap-dev.md`: New wrapper — registers `abap-dev` skill for Skill tool invocation
- **[2026-05-23]**: `.claude/commands/sap-sd/mm/fi/co/le/pp.md`: Six new wrappers — all SAP module skills now invocable via `Skill("sap-*")`
- **[2026-05-23]**: `.claude/commands/post-write.md`: Thin wrapper delegating to `skills/post-write-chain/SKILL.md`

### Changed (2026-05-22)

- **[2026-05-23]**: `scripts/audit.sh` / `audit.ps1`: New standard audit entry point (replaces vsp-audit as primary)
- **[2026-05-23]**: `scripts/vsp-audit.sh` / `vsp-audit.ps1`: Now legacy wrappers delegating to audit.sh/ps1
- **[2026-05-23]**: `scripts/sync-md.sh` / `sync-md.ps1`: Updated to call audit.sh/ps1 directly
- **[2026-05-23]**: `.claude/settings.json`: Added PostToolUse hook (Write|Edit → sync-md)

### Fixed (2026-05-22)

- **[2026-05-23]**: `scripts/sync-md.sh` / `sync-md.ps1`: Skip audit hook for temporary/generated MD files (`scratch/`, `memory/`, `docs/superpowers/`) via `CLAUDE_FILE_PATHS` env var check

### Added (2026-05-21 Project Constitution Compliance)

- **[2026-05-23]**: `scripts/dev-sync.sh` / `dev-sync.ps1`: Project Constitution §3 standard entry-point wrappers delegating to `vsp-sync.*`
- **[2026-05-23]**: `docs/context.md`: Full project context — Project Overview, Tech Stack, Architecture, Agents, Skills, Dev Workflow, Key Files, Gotchas
- **[2026-05-23]**: `memory/MEMORY.md`: Memory system bootstrap — log index for session development history
- **[2026-05-23]**: `.gitignore`: Added `!memory/MEMORY.md` exception so the index is tracked while daily logs remain gitignored

### Changed (2026-05-21 Project Constitution Compliance)

- **[2026-05-23]**: `commands/sync.md`: Updated script invocation from `vsp-sync.sh` → `dev-sync.sh`
- **[2026-05-23]**: `CLAUDE.md`: Added Session Start directive, Development Commands section, Memory & Git rules; updated Last Updated to 2026-05-21

### Added (2026-05-21)

- **[2026-05-23]**: `.githooks/pre-push`: Added Git hook to block direct pushes to `main` branch; enforces PR-based workflow.
- **[2026-05-23]**: `.github/workflows/auto-merge.yml`: Added GitHub Actions workflow that automatically Squash & Merges a PR when it receives an "Approved" review.
- **[2026-05-23]**: `skills/sap-sd/SKILL.md`, `sap-mm`, `sap-fi`, `sap-co`, `sap-pp`, `sap-le`: Synced BAPI lifecycle expansions from the core repository.
- **[2026-05-23]**: `.gitignore`: Added `.claude/settings.local.json` to prevent local configurations from being committed.
- **[2026-05-23]**: `.githooks/pre-commit`: Added Git hook to enforce `CHANGELOG.md` updates on every commit.

### Changed (2026-05-21)

- **[2026-05-23]**: `docs/plugin-setup.md`: Standardized environment variables to use `SAP_*` prefix instead of legacy `VSP_*` prefix.
- **[2026-05-23]**: `docs/plugin-setup.md`: Added instructions for configuring `core.hooksPath` to enforce git hooks.
- **[2026-05-23]**: `README_ko.md`: Restored and translated the missing packaging exclusions note to match the English `README.md` for 100% parity.

---

## [0.1.0] — 2026-05-19

### Added
- Initial release of the ABAP Harness Engineering plugin
- **19 Agents**: pm, architect, code-writer, dba, devops-admin, fiori-developer, form-expert, gui-scripter, interface-expert, test-runner, read-only-analyst, sap-investigator, schema-inspector, and 6 module analysts (sd, mm, fi, co, pp, le)
- **8 Skills**: abap-dev, post-write-chain, sap-sd, sap-mm, sap-fi, sap-co, sap-pp, sap-le
- **7 Commands**: triage, new-task, sync, transport, post-write, memlog, celebrate
- **MCP integration**: vsp (hyperfocused mode), abap-docs, sap-docs
- **Cross-platform hooks**: PostToolUse sync-md with bash → pwsh → powershell fallback
- **Scripts**: install-vsp, sync-md, vsp-audit, dev-sync, vsp-task (`.sh` + `.ps1` pairs)
- **Docs**: abap-dev-rules, plugin-setup, prd-template, security, task-template, testing-guidelines
- `CHANGELOG.md` (this file)

### Changed
- `plugin.json`: rewritten to full marketplace schema (added `$schema`, `displayName`, `repository`, `homepage`, `mcpServers`, `userConfig`; removed explicit component arrays in favour of auto-discovery)
- `plugin.json`: license identifier updated from `AGPL-3.0` to `AGPL-3.0-only` (current SPDX 3.x standard)
- `hooks/hooks.json`: added missing top-level `"hooks"` wrapper; removed invalid `SessionStart` event (not a supported Claude Code hook); replaced `$CLAUDE_PLUGIN_ROOT` with `${CLAUDE_PLUGIN_ROOT}`
- `CLAUDE.md`: clarified difference between marketplace `userConfig` and standalone `.mcp.json` credential flows
- `docs/plugin-setup.md`: corrected example SAP URL from `http://vhcalnplci:50000` to `https://vhcalnplci:44300` (HTTPS ADT port)
- `scripts/vsp-audit.ps1`: enforced script pairing (removed `sync-md` exemption, activated `$failed = $true`); added Check 5 — MCP prefix consistency (detects `VSP_*` env vars in `.mcp.json`)
- `scripts/vsp-audit.sh`: added Check 5 — MCP prefix consistency (detects `VSP_*` env vars in `.mcp.json`)

### Fixed
- Agent `color` values corrected to allowed set (`blue`, `cyan`, `green`, `yellow`, `magenta`, `red`):
  - `pm`: `gold` → `yellow`
  - `devops-admin`: `orange` → `yellow`
  - `dba`, `read-only-analyst`, `sap-investigator`, `schema-inspector`: `purple` → `magenta`
- `agents/pm.md`: removed non-existent `browser_subagent` tool reference

