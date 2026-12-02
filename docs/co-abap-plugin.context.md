# co-abap-plugin — Plugin Identity and Maintainer Context

> This file governs the **plugin repository itself**: what it is, which paths belong to it,
> how each supported platform consumes it, and how backports from the parent are filtered.
>
> - ABAP domain rules for agents (data access, CDS, SQL, coding rules) live in
>   [docs/co-abap.context.md](co-abap.context.md). That file is upstream ABAP content shipped to
>   consumers. This file does not repeat it.
> - Decision record: [ADR-0003 Plugin Identity, Layering, and Backport Guardrails](adr/0003-plugin-identity-and-backport-guardrails.md).
> - Slimming design: [docs/designs/plugin-slimming-design.md](designs/plugin-slimming-design.md),
>   section "Plugin identity and backport guardrails" (spec `2026-12-02-plugin-slimming-design`).
>   If `docs/designs/` is removed, replace this link with the spec ID or a commit-pinned URL.
> - Parent project: [abap_vibe_coding](https://github.com/5throck/abap_vibe_coding) and the
>   `co-abap` variant of ai_workspace. Parent governance is **linked, never copied**.
>
> Read order for maintainers and backporters: this file → ADR-0003 → `docs/co-abap.context.md`.

---

## Identity

**co-abap-plugin is** an installable package for consumers. It gives SAP ABAP developers a
ready-to-use setup in their own repository:

- a PM-led team of SAP agents
- ABAP skills and slash commands
- an `abap` MCP server (vsp) behind a platform-neutral SAP safety layer
- setup material for Claude Code (CLI and the Desktop App Code tab), Gemini CLI, Codex CLI,
  Hermes, and Antigravity

**co-abap-plugin is not** a workspace or variant governance repository.

- It keeps no daily memory logs.
- It has no workspace decision, governance, process, procedure, or deliverable trees.
- It holds no copy of the parent's lifecycle and spec registries.
- It is not a mirror of the parent tree.

**Membership test.** A tracked path belongs here only if at least one answer is yes:

1. Does a consumer load or run it?
2. Is it a mirror or surface for a supported platform?
3. Is it maintainer tooling that a kept script needs, or that acts on the plugin itself?

## Scope

**In scope**

- SAP ABAP harness engineering for consumers:
  - agents, skills, and commands
  - MCP wiring through the SAP safety proxy
  - vsp install and runtime support
  - consumer setup docs
- Platform mirrors and surfaces for the five supported platforms.
- Maintainer tooling that builds, validates, syncs, and publishes this repository (kept largely
  as is, per ADR-0003 U4).

**Out of scope** (ADR-0003 (g); supporting any of these later requires a new ADR)

- **Claude Desktop chat and Cowork screens.** They would need an MCPB bundle or
  `claude_desktop_config.json`, a separate channel without plugin agents, skills, or commands.
  The Desktop App **Code tab** runs Claude Code and is covered by the plugin.
- **ChatGPT.** It needs a remote MCP endpoint. That would expose SAP access outside the local
  stdio-proxy and tty-approval safety model.
- **Running the ai_workspace fleet lifecycle on this repository:** templates, scaffolding,
  fleet upgrades, tickets.
- **Unsupported agent platforms:** `.zcode/` and `opencode.json`. Both were removed from this
  repository because no kept validator depends on them.
- **Workspace governance records.** Link to the parent for these.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| SAP MCP server | `vsp` Go binary, connecting to SAP NetWeaver AS ABAP through ADT REST APIs. Installed into the plugin or repository root by `scripts/install-vsp.sh` / `scripts/install-vsp.ps1` (or `scripts/co-abap/install-vsp.ts`) |
| SAP safety layer | TypeScript on Bun: `scripts/sap-mcp-proxy.ts` and its policy, approval, integrity, and audit companions |
| Agent content | Markdown agents, skills, and commands (`agents/`, `skills/`, `commands/`) |
| Agent platforms | Claude Code (CLI and Desktop App Code tab), Gemini CLI, Codex CLI, Hermes Agent, Antigravity (IDE and CLI) |
| Documentation MCP | `abap-docs` and `sap-docs` (remote HTTP MCP servers) |
| Maintainer tooling | TypeScript on Bun (`scripts/`), git hooks (`.githooks/`), GitHub Actions |

## Agents

The consumer-facing SAP agents are the shipped roster in `agents/*.md`. They match the
slimming design keep set (§4.2):

- **Business group:** `pm`, `sd-analyst`, `mm-analyst`, `fi-analyst`, `co-analyst`,
  `pp-analyst`, `le-analyst`, `read-only-analyst`, `sap-investigator`, `schema-inspector`
- **Technical group:** `architect`, `code-writer`, `test-runner`, `dba`, `devops-admin`,
  `interface-expert`, `fiori-developer`, `form-expert`, `gui-scripter`, `security-monitor`,
  `i18n-specialist`

The workspace-only agents (`automation-engineer`, `contract-gate-engineer`,
`design-system-lead`) are not consumer-facing.

- They are on the slimming removal list (design D10).
- Kept files still reference all three, so each is marked "verify before delete" (design §8.2
  G1-G3).
- Until they are removed, they must not be described to consumers as plugin agents.

`i18n-specialist`, the i18n skills, and `translate` stay (design D9).

**Agent text rules** (ADR-0003 (d)):

- Agent text must work in a consumer repository that contains only the installed plugin.
- It must not send consumers to `/sync`, `dev-sync.ts`, `audit.ts`, `AGENTS.md` governance
  sections, or `docs/lifecycle/*`.
- Commit and PR steps defer to the consumer's own git workflow.

The current violations are listed in ADR-0003 (d) and fixed by follow-up F6.

## Skills

| Group | Members | Layer |
|-------|---------|-------|
| ABAP skills (consumer-facing) | `abap-code-review`, `abap-dev`, `desktop-app-fallback`, `dump-monitor`, `performance-tuning`, `post-write-chain`, `sap-co`, `sap-fi`, `sap-le`, `sap-mm`, `sap-pp`, `sap-sd` | Distribution |
| Generic skills (category C) | `design-foundation`, `handbook*`, `i18n-*`, `translate`, `ui-ux-design-intelligence`, `accessibility-audit`, `api-documentation`, `explain-me`, `service-design`, `meeting-facilitation`, `research-analysis`, `documentation-writing`, `security-scan` | Distribution; reviewed separately (follow-up F5) |
| Workspace-operations skills | `sync`, `project-review`, `*-lifecycle-manager`, `team-builder`, `gateguard`, `decision-record`, `evidence-ledger`, `token-usage-lint`, `ci-triage`, `zod-contract-gate` | Not consumer-facing; never advertised in consumer counts. `sync` and `gateguard` stay (pipeline and hook companions). Removed from this repository: `delegate-to-hub`, `update-bun-packages`, `standup-synthesizer`, `finishing-a-development-branch`, `source-command-celebrate` (D2). The rest are removed unless a kept file references them (design §8.2 S1-S18) |

Commands shipped by the plugin: `commands/*.md` (`celebrate`, `memlog`, `new-task`,
`post-write`, `transport`, `triage`).

## Environment Setup

Each supported platform is installed as follows. Every platform except the current Claude Code
marketplace path (see ADR-0003 O1) reaches SAP only through `scripts/sap-mcp-proxy.ts`. Bun is
required wherever the proxy runs.

### Claude Code (CLI and Desktop App Code tab)

- **Install:** use the Claude Code plugin marketplace, or point Claude Code at a local path.
  See [docs/plugin-setup.md](plugin-setup.md).
- **Loaded from the plugin:**
  - `.claude-plugin/plugin.json`: the manifest, `userConfig` prompts for the SAP URL, user,
    password, and client, and `mcpServers`
  - root `agents/`, `commands/`, `skills/`
- **vsp:** install it into the plugin root with `scripts/install-vsp.sh` or
  `scripts/install-vsp.ps1`.
- **Proxy:** the marketplace manifest currently launches `${CLAUDE_PLUGIN_ROOT}/vsp` directly,
  so there is no proxy enforcement (open item O1). Repository-local use reads `.mcp.json`,
  which routes through the proxy.
- **Repository development** uses the `.claude/{agents,commands,skills}` mirrors and
  `.claude/settings.json`.

### Gemini CLI

- **Surfaces:**
  - `.gemini/settings.json`: MCP `abap` through the proxy
  - `.gemini/commands/*.toml`: rendered by `scripts/render-commands.ts`
  - `.gemini/skills/`, `.gemini/skills.json`, `.geminiignore`, `GEMINI.md`
- **Install today:** this is project-scoped config. Run Gemini CLI in a checkout of this
  repository, or copy `.gemini/` together with the safety layer (`scripts/`, `config/`) into
  the consumer repository root.
- **Native packaging:** a Gemini CLI extension manifest is optional under follow-up F2 and not
  required now.
- **Status:** kept as is. Removal is deferred and happens only if forced. ADR-0003 O3 lists the
  removal surface.

### Codex CLI

- **Surfaces:**
  - `.codex/config.toml`: MCP `abap` through the proxy, sandbox and approval keys
  - `.codex/hooks.json`, `.codex/prompts/`, `.codex/rules/`, `.codex/skills/`
  - `.agents/skills/`, `.agents/skills.json`, `.agents/mcp.json`
  - `CODEX.md`, `AGENTS.md`
- **Install today:** this is project-scoped config, used the same way as Gemini CLI.
- **Native packaging:** a Codex plugin manifest is follow-up F2.
- **Known defect:** in `.codex/config.toml`, `sandbox_mode` and `approval_policy` sit under
  `[features]` instead of at the top level. Fixing this is follow-up F3.

### Hermes Agent

- **Surfaces:** `.hermes/skills/`, `HERMES.md`, `config/platforms/hermes-mcp.example.yaml`
  (`approvals.mode: manual`).
- **Install:** follow [docs/platform-setup/hermes.md](platform-setup/hermes.md).
  1. Trust the project directory for skills.
  2. Copy the `mcp_servers.abap` block into the user-level `~/.hermes/config.yaml`, with an
     absolute path to the proxy.
  3. Never register `./vsp` directly.

### Antigravity (IDE and CLI)

- **Footprint:** `GEMINI.md` (shared with Gemini CLI), `.agents/*` (`.agents/mcp.json` for the
  proxied `abap` server, `.agents/skills/`), and
  [docs/platform-setup/antigravity.md](platform-setup/antigravity.md).
- **Install:** follow `docs/platform-setup/antigravity.md`.
  1. Register only the proxied `abap` server.
  2. Keep MCP tool approval and terminal execution on manual.
  3. Add the deny entries from `config/platforms/protected-paths.json` by hand. These are
     per-user steps that the repository cannot enforce.
- **Known conflict:** `docs/antigravity-setup.md` says Antigravity reads MCP from
  `.gemini/settings.json`. That contradicts `docs/platform-setup/antigravity.md`. Until
  follow-up F8 reconciles them, treat `docs/platform-setup/antigravity.md` as authoritative.

### Common prerequisites

- An SAP connection in `.env`, copied from `.env.sample`. Never commit `.env`.
- Bun.
- The vsp binary in the repository root (or the plugin root for Claude Code marketplace
  installs).
- A human runs `bun scripts/sap-integrity.ts init` once before first use. Until then, the proxy
  is read-only.

## Layer Map

Every tracked path belongs to exactly one layer (ADR-0003 (b)). Anything that fits no layer is
out of identity.

### Layer D — Distribution (consumers load or run it)

| Path | Role |
|------|------|
| `.claude-plugin/plugin.json` | Claude Code plugin manifest (plugin-owned) |
| `.mcp.json`, `.mcp.json.sample` | MCP server source of truth for repository-local use (proxy-routed) |
| `agents/*.md` | Consumer SAP agents (source of truth for every mirror) |
| `commands/*.md` | Plugin slash commands (source of truth) |
| `skills/<name>/` | Skills (source of truth for every mirror) |
| `scripts/sap-mcp-proxy.ts`, `scripts/sap-approve.ts`, `scripts/sap-integrity.ts` | SAP safety: enforcement point, human approval, integrity |
| `scripts/hooks/sap-action-gate.ts`, `scripts/hooks/sap-action-audit.ts`, `scripts/lib/sap-action-lib.ts` | SAP safety: action gate, audit, shared classifier |
| `config/sap-action-policy.json` | SAP action policy |
| `config/platforms/protected-paths.json` | Deny-rule source of truth for every platform |
| `scripts/co-abap/**`, `scripts/install-vsp.sh`, `scripts/install-vsp.ps1` | vsp install, task, audit, publish, dispatch, retry |
| `.env.sample`, `config/env.sample`, `config/mcp.json.sample` | Consumer config templates |
| `README.md`, `README_ko.md`, `LICENSE`, `SECURITY.md` | Consumer entry docs (README plugin-owned) |
| `docs/plugin-setup.md`, `docs/user-guide*.md`, `docs/mcp_usage.md`, `docs/platform-setup/*.md` | Consumer setup docs |
| `docs/co-abap.context.md`, `docs/prd-template.md`, `docs/standards/clean-abap-checklist.md`, `docs/transport-release-checklist.md`, `docs/sap-globalization-checklist.md`, `docs/testing-guidelines.md` | Docs cited by agents and skills (final list from slimming design §8) |

### Layer M — Platform mirrors and surfaces (five platforms)

| Platform | Generated mirrors (never hand-edited) | Hand-maintained surfaces (parity-validated) |
|----------|---------------------------------------|--------------------------------------------|
| Claude Code | `.claude/agents/`, `.claude/commands/`, `.claude/skills/`, `.claude/skills.json` | `CLAUDE.md` |
| Gemini CLI | `.gemini/commands/`, `.gemini/skills/`, `.gemini/skills.json` | `.gemini/settings.json`, `.geminiignore`, `GEMINI.md` |
| Codex CLI | `.codex/prompts/`, `.codex/skills/`, `.codex/rules/`, `.agents/skills/`, `.agents/skills.json` | `.codex/config.toml`, `.codex/hooks.json`, `.agents/mcp.json`, `CODEX.md`, `AGENTS.md` |
| Hermes | `.hermes/skills/` | `config/platforms/hermes-mcp.example.yaml`, `HERMES.md` |
| Antigravity | `.agents/skills/` (shared with Codex) | `.agents/mcp.json` (shared), `GEMINI.md` (shared with Gemini CLI) |

Rules for this layer:

- Every `abap` entry routes through `scripts/sap-mcp-proxy.ts`.
- `AGENTS.md` and `HERMES.md` must carry the SAP proxy, parallel-dispatch, and `sap-approve`
  sections that `scripts/validate-abap-platform-parity.ts` checks.
- Mirror and surface text must not send consumers to Layer T paths.

### Layer T — Maintainer tooling (kept largely as is)

| Path | Role |
|------|------|
| `scripts/sync-agent-mirrors.ts`, `scripts/sync-skills.ts`, `scripts/render-commands.ts` | Mirror generators |
| `scripts/validate-abap-platform-parity.ts`, `scripts/validate-agents.ts`, `scripts/validate-skills.ts`, `scripts/verify-platform-lifecycle.ts` | Mirror and parity validators |
| `scripts/audit.ts`, `scripts/dev-sync.ts`, `scripts/sync-md.ts` | Maintainer audit and commit pipeline |
| `scripts/hooks/*` (other than `sap-action-*`), `.githooks/`, `.claude/settings.json` | Gate hooks and their wiring |
| `scripts/lib/*`, `scripts/helpers/*` in the import closure of the kept scripts (for example `helpers/resolve-pm-stub.ts`, `lib/encoding-utils.ts`, `lib/error-handling.ts`, `lib/extends-resolution.ts`, `lib/platforms.ts`) | Shared modules |
| Tests for the kept scripts | Tool verification |
| `docs/workspace-schema.json` and other data files read by kept scripts | Tool inputs |
| `.claude-plugin/backport-allowlist.txt`, `scripts/plugin-identity-check.ts` | Identity guardrail (proposed, follow-up F1) |
| `.github/workflows/*`, `.gitignore`, `.gitattributes`, `.editorconfig`, `.ignore`, `.gitleaks.toml` | CI and repository hygiene |
| `CHANGELOG.md` | Release notes |
| `docs/adr/` (plugin-level ADRs only), `docs/co-abap-plugin.context.md` | Maintainer decision records and this context (plugin-owned) |

**Identity risk.** Layer T is large and workspace-shaped.

- It reaches consumer disks with every Claude Code plugin install, because the install copies
  the whole repository.
- Some kept scripts regenerate workspace state, such as memory logs (ADR-0003 O5). `memory/*.md` stay tracked; `memory/audit/` stays untracked.

**Mitigation:**

- The allowlist names Layer T by **exact path**, never by a `scripts/**` glob.
- The identity check rejects any Layer D or Layer M reference to Layer T.

**Not in any layer (removal list, design §8):**

- `.zcode/`, `opencode.json`
- tracked `memory/` logs (but not `memory/audit/`), `scratch/` content
- `decisions/`, `governance/`, `process/`, `procedures/`
- `PROMOTION_CHECKLIST.md`, `docs/PR_BODY.md`, `.claude/last-upgrade-*`
- ADR-0001, `docs/superpowers/`
- scripts, skills, agents, and commands that no kept file references

**Kept as Layer T inputs:** `deliverables/`, `docs/lifecycle/`, `docs/governance/`,
`docs/specs/`, `template-version.txt`, `variant.json`.

## Development Workflow

This is the maintainer workflow inside this repository. It does not apply to consumers.

1. **Edit the source of truth.** Change only Layer D (`agents/`, `commands/`, `skills/`,
   safety layer, docs) or a hand-maintained Layer M surface.
2. **Regenerate mirrors.** Run `bun scripts/sync-agent-mirrors.ts`,
   `bun scripts/sync-skills.ts`, and `bun scripts/render-commands.ts`. Never hand-edit a
   generated mirror.
3. **Validate.**
   - `bun scripts/validate-abap-platform-parity.ts`, plus the agent and skill validators
   - `bun scripts/audit.ts`
   - the identity check (F1); use the manual checklist in Backport Guidelines until it exists
4. **Counts and version.**
   - Measure the counts: `agents/*.md` excluding `README*`, `skills/*/SKILL.md`, and
     `commands/*.md`.
   - Write them into `plugin.json`, `README.md`, and `README_ko.md`.
   - Bump the `plugin.json` `version` per ADR-0003 (e).
5. **Commit.** Use the maintainer pipeline (`/sync`, which runs `scripts/dev-sync.ts`). Direct
   commits and `--no-verify` are not used.

## Backport Guidelines

**Policy summary** (ADR-0003 (c)):

- `.claude-plugin/backport-allowlist.txt` is the **default-deny** list of every path the
  repository may contain. A parent path not on it is not backported.
- Adding a path is its own reviewed allowlist commit that names the layer and the reason.
- Layer T entries are exact paths.
- Plugin-owned paths are never overwritten by a backport: `.claude-plugin/**`, `README*.md`,
  plugin-level `docs/adr/**`, this file, and the allowlist.
- Generated mirrors are regenerated here, never copied from the parent.
- Parent governance documents are linked (absolute URL), never copied.
- This repository stays excluded from ai_workspace fleet upgrades until the upstream
  `upgrade-project` flow honors the allowlist.

**Backporter checklist** (apply in every backport PR):

- [ ] The PR names the parent commit: `Backport-Source: co-abap@<sha>`.
- [ ] Every copied path matches an allowlist entry. Any new entry is in its own commit with a
      layer and a reason.
- [ ] No path from [Never Backport](#never-backport) is present.
- [ ] No plugin-owned path was overwritten.
- [ ] Mirrors were regenerated with the Layer T generators, not copied.
- [ ] `bun scripts/validate-abap-platform-parity.ts` passes. Every `abap` entry routes through
      the proxy; the only recorded exception is `plugin.json`, open item O1.
- [ ] Copied agent, skill, and command text sends consumers nowhere outside Layer D. No
      `/sync`, `dev-sync.ts`, `audit.ts`, `AGENTS.md` governance sections, `docs/lifecycle/*`,
      or `CONSTITUTION.md`.
- [ ] Parent governance references are absolute links to the parent repository.
- [ ] Counts in `plugin.json`, `README.md`, and `README_ko.md` equal the measured counts.
- [ ] The version bump and the `CHANGELOG.md` entry match the consumer-visible change.
- [ ] No parent version marker (`variant.json` version, `template-version.txt`,
      `docs/VERSION_MANIFEST.md`) was used as the plugin version.

## SAP Safety Summary

The safety layer works the same on every platform (ADR-0003 U3) and is part of Layer D.

- **Single enforcement point.** Every `abap` MCP call passes through
  `scripts/sap-mcp-proxy.ts`. The proxy classifies each call as allow, ask, or deny under
  `config/sap-action-policy.json` and writes an audit line to
  `memory/audit/sap-actions-YYYY-MM.jsonl`. Keep that directory writable and untracked.
- **Human-only approvals.** An action that needs approval returns `APPROVAL_REQUIRED`. A human
  runs `bun scripts/sap-approve.ts <id>` in a separate terminal. Agents never approve.
- **Integrity.** A human runs `bun scripts/sap-integrity.ts init` once, and `sign` after
  reviewed enforcement changes. Until then, the proxy is read-only. Agents never run `init` or
  `sign`.
- **Hooks are secondary.** `scripts/hooks/sap-action-gate.ts` and
  `scripts/hooks/sap-action-audit.ts` add gating and audit where a platform runs hooks.
  Enforcement does not depend on them.
- **Package scope.** `SAP_ALLOWED_PACKAGES` defaults to `Z*,$TMP,$ZADT_VSP,$VSP_ADT`.
- **Feature flags.** The defaults for `SAP_FEATURE_*` are inconsistent across platforms. They
  need one stated default (ADR-0003 O2).
- **Known gap.** The Claude Code marketplace manifest launches vsp directly (ADR-0003 O1,
  follow-up F7). The safety layer stays shipped so the gap can be closed toward the proxy.
- **Deny rules.** `config/platforms/protected-paths.json` is the source of truth. Each
  platform's deny configuration is checked against it by the parity validator.

## Never Backport

These paths and classes never enter this repository from the parent, even if someone widens the
allowlist. Check (ii) of the identity check rejects them.

- **Workspace state:**
  - tracked `memory/` logs (daily logs, `MEMORY.md`, `skill-review/`, `archive/`)
  - `scratch/`
  - `PROMOTION_CHECKLIST.md`, `template-version.txt`, `variant.json`, `scripts-snapshot.json`,
    `external-deps.json`
  - `docs/PR_BODY.md`, `.claude/last-upgrade-*`
- **Governance trees:** `decisions/`, `governance/`, `process/`, `procedures/`, `deliverables/`.
- **Parent governance docs:**
  - `docs/lifecycle/**`, `docs/governance/**`, `docs/specs/**`, `docs/superpowers/**`
  - the parent's `docs/adr/**` and `docs/designs/**`
  - `CONSTITUTION.md`
  - the parent's `AGENTS.md` governance sections
- **Fleet tooling:** ticket, upgrade, scaffold, promotion, and template-propagation scripts that
  the kept Layer T scripts do not import. Examples: `upgrade*.ts`, `new-project*`, `scan-l3-*`,
  `spec-register.ts`, `team-builder.ts`.
- **Unsupported platforms:** `.zcode/`, `opencode.json`, `.opencode/`.
- **Generated mirrors from the parent.** Regenerate them here instead.
- **Parent version and release markers:** `docs/VERSION_MANIFEST.md` as a plugin version
  source, and parent `CHANGELOG.md` entries or memory entries.
- **Secrets and personal config:**
  - `.env`, `.mcp.local.json`, `.claude/settings.local.json`
  - approval keys (`~/.config/co-abap/**`)
  - personal MCP server entries (for example a `trail` server in `.mcp.json` or
    `.agents/mcp.json`)

## File Organization Policy

- **Layer D:**
  - New consumer docs go in `docs/`, and only when an agent, skill, command, or README cites
    them.
  - New agents go in `agents/`, new skills in `skills/<name>/SKILL.md`, and new plugin commands
    in `commands/`.
- **Layer M:** produced only by the generators. Hand edits are limited to the platform config
  and instruction files listed in the Layer Map.
- **Layer T:** a new script is added only if it acts on this plugin or is imported by a kept
  script. Add it to the allowlist by exact path.
- **Decision records:** plugin-level decisions go in `docs/adr/NNNN-<slug>.md`, numbered from
  the next free number. Workspace or parent decisions are linked, not stored.
- **Local working files:** ABAP copies, scratch output, and runtime audit logs are untracked.
  This covers `scratch/` and `memory/audit/`.
- **Language:** all repository docs are English. Locale translations use the `*_ko.md` suffix
  convention.

## Domain Rules

1. **Identity first.** Apply the membership test before adding any path. When unsure, leave the
   path out and link to the parent.
2. **Default deny.** No backport without an allowlist match. No allowlist change without its
   own reviewed commit. No new layer without an ADR-0003 amendment.
3. **Self-contained consumer surface.** Layer D and Layer M never depend on Layer T or on
   workspace-only files.
4. **Proxy-only SAP access.** Every `abap` MCP entry routes through `scripts/sap-mcp-proxy.ts`.
   The one recorded exception is `plugin.json`, until O1 is resolved. Never register `vsp`
   directly in a new surface.
5. **Derived counts.** Advertised agent, skill, and command counts are measured, never typed by
   hand.
6. **One version.** `plugin.json` `version` is the only release version. It follows ADR-0003
   (e).
7. **Generated means generated.** Never hand-edit a generated mirror. Fix the source of truth
   and regenerate.
8. **Five platforms.** Claude Code, Gemini CLI, Codex CLI, Hermes, and Antigravity are
   supported.
   - Adding or dropping a platform is a consumer-visible change (minor bump before 1.0.0). It
     must update the parity validator and `protected-paths.json`.
   - Gemini CLI removal is deferred, and happens only if forced (ADR-0003 O3).
   - Remote MCP exposure of SAP tools (for example for ChatGPT) requires a new ADR.

## References

- [ADR-0003 Plugin Identity, Layering, and Backport Guardrails](adr/0003-plugin-identity-and-backport-guardrails.md)
- [Plugin slimming design](designs/plugin-slimming-design.md), section "Plugin identity and
  backport guardrails" (spec `2026-12-02-plugin-slimming-design`)
- [ABAP domain context](co-abap.context.md)
- [Plugin setup](plugin-setup.md), [Hermes setup](platform-setup/hermes.md)
- Parent: [abap_vibe_coding](https://github.com/5throck/abap_vibe_coding)

*Last Updated: 2026-12-02. Created with ADR-0003.*
