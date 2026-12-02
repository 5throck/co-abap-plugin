---
status: "Accepted"
---

# ADR-0003: Plugin Identity, Layering, and Backport Guardrails

- **Status:** Accepted on 2026-12-02. The user approved it in chat during this session.
  - Open items O1 (MCP launch path) and O2 (SAP feature defaults) stay **open**. The user has
    not ruled on them, and both affect SAP write access.
  - They do not block the slimming deletion work.
  - The slimming makes no change to either.
- **Date:** 2026-12-02
- **Decider:** PM (on user direction)
- **Author role:** architect
- **Related design:** spec `2026-12-02-plugin-slimming-design`
  (`docs/designs/plugin-slimming-design.md`, section "Plugin identity and backport
  guardrails"). That design file may be removed with `docs/designs/`. If it is, its durable
  record is the git history and the slimming PR body. This ADR does not depend on the design
  file existing.
- **Maintainer context:** [docs/co-abap-plugin.context.md](../co-abap-plugin.context.md)
- **Parent project:** [abap_vibe_coding](https://github.com/5throck/abap_vibe_coding)
  (reference implementation) and the `co-abap` variant of ai_workspace

## Context

`co-abap-plugin` is a distributable plugin for SAP ABAP harness engineering. Consumers install
it into their own repositories and do not develop the plugin.

The plugin receives backports from its parent, the `co-abap` variant of ai_workspace. The
parent is a full workspace project. It carries:

- the PM Gateway governance trees
- roughly 200 workspace pipeline scripts
- workspace-operations skills
- daily memory logs
- ADR, lifecycle, and spec registries
- mirrors for eight agent platforms

Backports were bulk copies with no filter. Commits such as `7aa4a96` (633 files changed, about
83k lines inserted) and `297c8c3` brought in the whole workspace governance scaffold:
`docs/lifecycle/`, `docs/governance/`, `docs/specs/`, `decisions/`, `governance/`,
`process/`, `procedures/`, `memory/`, ticket, upgrade, and scaffold tooling,
workspace-operations skills such as `sync`, `project-review`, and `team-builder`, and the
`.zcode/` and `opencode.json` surfaces.

The original plugin commit, `0b30e38`, shipped only `.claude-plugin/`, `.mcp.json`,
`README.md`, `agents/`, `commands/`, `hooks/`, `scripts/`, and `skills/`.

This damaged the plugin's identity in four ways:

1. **Dead instructions.** Consumers receive files they cannot use. Agent and skill text tells
   them to run `/sync`, read `AGENTS.md`, or follow `docs/lifecycle/*`. None of these exist in
   a consumer project.
2. **Wrong counts.** The counts in `plugin.json` and `README.md` (21 agents, 47 skills,
   7 commands) are typed by hand and no longer match the shipped tree.
3. **No entry rule.** Each new backport restores whatever was removed, because nothing defines
   what may enter the repository.
4. **Unclear purpose.** Nobody can say which files exist to serve consumers and which exist
   only to run the parent workspace's own processes.

Slimming is in progress under spec `2026-12-02-plugin-slimming-design`. The user narrowed its
scope (U4 below). This ADR sets the identity and rules that keep removed content from coming
back. It also records the identity risk left by the maintainer tooling that stays.

### Recorded user decisions (facts, 2026-12-02)

- **U1 — Supported platforms.** The plugin supports exactly five agent platforms: Claude Code,
  Gemini CLI, Codex CLI (OpenAI), Hermes (NousResearch Hermes Agent), and Antigravity.
  - These mirrors and platform surfaces stay:
    - `.claude/{agents,commands,skills}`, `.gemini/`, `.geminiignore`, `.codex/`, `.agents/`,
      `.hermes/`
    - `config/platforms/hermes-mcp.example.yaml`, `config/platforms/protected-paths.json`
      (including its gemini arrays)
    - `docs/platform-setup/hermes.md`, `docs/platform-setup/antigravity.md`
    - `GEMINI.md` (not renamed), `CODEX.md`, `HERMES.md`
  - The scripts that generate and validate these mirrors also stay. This includes
    `render-commands.ts`, and `docs/workspace-schema.json` keeps its gemini entries.
  - Gemini CLI is kept as is. Its removal is deferred and happens only if forced (open item
    O3).
  - Antigravity's real footprint is `GEMINI.md`, `.agents/*`, and
    `docs/platform-setup/antigravity.md`.
  - `.zcode/` and `opencode.json` are not supported targets. Neither is hard-wired into the
    kept validators, and both remain removal candidates.
- **U2 — Slimming continues.** Slimming proceeds under spec
  `2026-12-02-plugin-slimming-design`. U1 and U4 override that design wherever they
  conflict.
- **U3 — SAP safety layer.** The SAP safety layer works the same on every platform and stays:
  `scripts/sap-mcp-proxy.ts`, `scripts/sap-approve.ts`, `scripts/sap-integrity.ts`,
  `scripts/hooks/sap-action-gate.ts`, `scripts/hooks/sap-action-audit.ts`,
  `scripts/lib/sap-action-lib.ts`, `config/sap-action-policy.json`.
- **U4 — Maintainer tooling stays largely as is.**
  - Kept: `scripts/audit.ts`, `scripts/dev-sync.ts`, `scripts/sync-md.ts`, the gate hooks under
    `scripts/hooks/`, the mirror generators and validators, and the `scripts/lib/` and
    `scripts/helpers/` modules they import.
  - Slimming targets only non-mirror workspace content: memory logs, workspace trees, and
    ticket, upgrade, and scaffold tooling that no kept script needs.
  - Final ruling, 2026-12-02 (slimming design §7 and §8):
    - **Removed:** `.zcode/`, `opencode.json`, `memory/` except `memory/audit/`, `scratch/`
      content, `decisions/`, `governance/`, `process/`, `procedures/`,
      `PROMOTION_CHECKLIST.md`, `docs/PR_BODY.md`, `.claude/last-upgrade-*`, ADR-0001, and
      category B scripts, skills, agents, and docs that kept files do not reference. Every
      item that has a referrer is marked "verify before delete".
    - **Kept:** `deliverables/`, which `scripts/co-abap/new-requirement.ts` and the triage
      prompts use; `docs/lifecycle/`, `docs/governance/`, and `AGENTS.md`, which kept agents
      and tooling reference; `docs/specs/`, which `spec-register.ts` uses; ADR-0002; and
      `template-version.txt`, which `sync-skills.ts` reads.
- **U5 — Follow-ups, outside this change.**
  - **F2:** a Codex plugin manifest. A Gemini CLI extension manifest is optional: Gemini is
    kept, but its manifest is not required now.
  - **F3:** fix `.codex/config.toml`, where `sandbox_mode` and `approval_policy` sit under the
    `[features]` table instead of at the top level.
- **U6 — Explicit non-goals.** Claude Desktop chat/Cowork screens and ChatGPT are out of scope
  (see (g)).

## Decision

### (a) Identity statement

**co-abap-plugin IS** an installable package for consumers. It gives SAP ABAP developers a
ready-to-use setup in their own repository, on Claude Code (CLI, Desktop App Code tab), Gemini
CLI, Codex CLI, Hermes, or Antigravity:

- a team of SAP agents (module analysts, architect, developer, QA, DBA, and others)
- ABAP skills and slash commands
- an `abap` MCP server (vsp) behind a platform-neutral SAP safety layer
- the setup material needed to connect to an SAP system

**co-abap-plugin IS NOT** a workspace or variant governance repository.

- It does not keep daily memory logs or the workspace decision, governance, process, and
  procedure trees.
- Some workspace documents stay because kept maintainer tooling or kept agent text reads
  them: `docs/lifecycle/`, `docs/governance/`, `docs/specs/`, and `AGENTS.md`. They are L-T
  inputs, not consumer content. Consumers must never depend on them (see (d)).
- It is not a mirror of the parent tree.
- Its maintainer tooling exists only to build, validate, sync, and publish this plugin.

**Membership test** for any tracked path. It belongs only if at least one answer is yes:

1. Does a consumer load or run it?
2. Is it a mirror or surface for one of the five supported platforms?
3. Is it maintainer tooling that a kept script needs, or that acts on the plugin itself?

### (b) Three layers

Every tracked path belongs to exactly one layer. The authoritative path-level map is in
[docs/co-abap-plugin.context.md](../co-abap-plugin.context.md) ("Layer Map").

**L-D: Distribution** — what consumers load or run.

- *Contents:*
  - `.claude-plugin/plugin.json`, `.mcp.json`
  - `agents/*.md`, `commands/*.md`, `skills/<name>/`
  - the SAP safety layer (U3)
  - vsp support: `scripts/co-abap/`, `scripts/install-vsp.*`
  - consumer config templates: `.env.sample`, `config/env.sample`, `config/mcp.json.sample`
  - the deny-rule source of truth: `config/platforms/protected-paths.json`
  - consumer docs: `README*.md`, `LICENSE`, `SECURITY.md`, `docs/platform-setup/*.md`, and
    the `docs/` files that agents and skills cite
- *Rule:* source of truth, edited by hand, and self-contained (see (d)).

**L-M: Platform mirrors and surfaces** — five platforms.

- *Generated mirrors* (from L-D):
  - `.claude/{agents,commands,skills}`, `.claude/skills.json`
  - `.gemini/{commands,skills}`, `.gemini/skills.json`
  - `.codex/{prompts,skills,rules}`
  - `.agents/skills/`, `.agents/skills.json`, shared by Codex and Antigravity
  - `.hermes/skills/`
- *Hand-maintained surfaces:*
  - config: `.gemini/settings.json`, `.geminiignore`, `.codex/config.toml`,
    `.codex/hooks.json`, `.agents/mcp.json` (the Antigravity and Codex MCP registration),
    `config/platforms/hermes-mcp.example.yaml`
  - instruction files: `CLAUDE.md`, `GEMINI.md` (shared by Gemini CLI and Antigravity),
    `CODEX.md`, `AGENTS.md`, `HERMES.md`
- *Rules:*
  - Generated mirrors are never edited by hand.
  - Surfaces must pass `scripts/validate-abap-platform-parity.ts`, and every `abap` entry must
    route through `scripts/sap-mcp-proxy.ts`.
  - Mirror and surface text must not send consumers to L-T-only paths.

**L-T: Maintainer tooling** — kept largely as is (U4).

- *Contents:*
  - workspace-derived pipeline and gates: `scripts/audit.ts`, `scripts/dev-sync.ts`,
    `scripts/sync-md.ts`, the `scripts/hooks/*` gate hooks, `.githooks/`,
    `.claude/settings.json` hooks
  - mirror generators and validators: `sync-agent-mirrors.ts`, `sync-skills.ts`,
    `render-commands.ts`, `validate-abap-platform-parity.ts`, `validate-agents.ts`,
    `validate-skills.ts`, `verify-platform-lifecycle.ts`
  - their transitive `scripts/lib/` and `scripts/helpers/` imports, and their tests
  - data and documents these scripts or kept agent text read: `docs/workspace-schema.json`,
    `variant.json`, `template-version.txt`, `docs/lifecycle/`, `docs/governance/`,
    `docs/specs/`, `docs/skill-graph*` (generated), `docs/VERSION_MANIFEST.md` (generated),
    `deliverables/` (also used by `scripts/co-abap/new-requirement.ts`)
  - the identity check and allowlist from (c)
  - CI, repository hygiene files, `CHANGELOG.md`
  - maintainer docs: plugin-level `docs/adr/`, `docs/co-abap-plugin.context.md`
- *Rules:*
  - A script stays only if it is in the import closure of a kept script or acts on the plugin.
  - Ticket, upgrade, and scaffold tooling outside that closure is removed.

Anything outside the three layers is out of identity. Slimming removes it, and the backport
rule keeps it out.

**Identity risk left by U4.** L-T stays large and workspace-shaped:

- It holds on the order of a hundred scripts.
- A Claude Code plugin install copies the whole repository, so L-T reaches consumer disks even
  though no platform loads it.
- Several kept scripts expect or regenerate workspace state. For example, `dev-sync.ts`
  and the memlog flow write `memory/YYYY-MM-DD.md`. The SAP audit writes
  `memory/audit/sap-actions-*.jsonl`. `audit.ts` checks workspace document trees.
- L-T is the most likely route for future drift: a backported script pulls in its imports,
  and those imports pull in the data they expect.

The backport allowlist mitigates this risk:

- L-T is listed **by explicit path, never by a `scripts/**` glob**. A backport cannot widen
  L-T without a reviewed allowlist change.
- Check (c)(4)(iii) keeps L-D and L-M from depending on L-T.
- Open item O5 decides how workspace state regenerated by kept tooling is handled.

### (c) Backport rule: default-deny allowlist

1. **Allowlist file.** `.claude-plugin/backport-allowlist.txt` (proposed, not yet created) is
   the single definition of which paths may exist in the repository.
   - *Format:* one glob per line, `#` comments, `!` for exclusions, grouped under
     `# layer: distribution`, `# layer: mirror`, and `# layer: tooling` headers. L-T entries are
     exact paths.
   - *Plugin-owned paths:* a second marker class records paths that exist only in the plugin
     and must never be overwritten by a backport. These are `.claude-plugin/**`, `README*.md`,
     plugin-level `docs/adr/**`, `docs/co-abap-plugin.context.md`, and the allowlist itself.
   - The final marker syntax is fixed by the implementation spec (F1).
2. **Default deny.** A parent path that matches no allowlist entry must not be backported.
   - Reviewers grant no exceptions.
   - Adding a path is its own reviewed allowlist commit. The commit names the layer and the
     reason the path is needed.
   - Adding a path that fits none of the three layers requires an amendment to this ADR.
3. **Backport procedure.**
   1. Copy only allowlisted, non-plugin-owned paths from `co-abap`, one change set per backport.
   2. Record the parent source commit in the PR (`Backport-Source: co-abap@<sha>`).
   3. Regenerate L-M from L-D with the mirror generators. Generated mirrors are never copied
      from the parent.
4. **Required identity check.** Review and CI must run one maintainer check (proposed
   `scripts/plugin-identity-check.ts`, L-T, part of F1). It fails when any of these holds:
   - (i) `git ls-files` contains a path that matches no allowlist entry.
   - (ii) A path on the never-backport list (context doc, "Never Backport") is present, even
     if the allowlist was widened to include it.
   - (iii) L-D or L-M text tells consumers to use a workspace-only or L-T-only file or command
     (see (d)).
   - (iv) Advertised counts differ from measured counts (see (e)).
   - (v) An `abap` MCP entry on a supported platform launches vsp directly instead of through
     the proxy. Until open item O1 is resolved, `.claude-plugin/plugin.json` is the one recorded
     exception, and the check reports it as a warning.

   Until the check exists, reviewers apply the backporter checklist in the context doc by hand.
   The existing `audit.ts` and `validate-abap-platform-parity.ts` keep running alongside it.
5. **Parent governance documents are referenced by link, never copied.**
   - This covers the PM Gateway workflow, execution-plan templates, lifecycle docs,
     `CONSTITUTION.md`, and workspace ADRs and designs.
   - Link to [abap_vibe_coding](https://github.com/5throck/abap_vibe_coding) or the `co-abap`
     variant, using absolute links only.
   - If a consumer-facing rule from such a document is needed, restate it briefly inside the
     L-D file that needs it.
6. **Upstream upgrade flow.** The ai_workspace `upgrade-project` flow is template-owned. It must
   honor the same allowlist. That requirement is filed as an upstream request, not patched
   here. Until it does, this repository stays excluded from fleet upgrades.

### (d) PM Gateway and agents for consumers

The PM-led agent team is part of what the plugin offers consumers. The PM agent:

- triages requests
- writes the execution plan table
- dispatches specialists
- runs the post-write QA chain (SyntaxCheck, RunUnitTests, RunATCCheck)
- hands off transport

That workflow stays. The repository's own maintainer lifecycle (`/sync`, `dev-sync.ts`,
memory logs, audit) is L-T. It applies to people who maintain this repository, not to
consumers.

Rules for every file in L-D and L-M:

1. **Self-contained.** Agent, skill, and command text must not depend on workspace-only or
   L-T-only scripts, documents, or commands. Each instruction must work in a consumer
   repository that contains only the installed plugin.
2. **Resolvable doc references.** References to shipped plugin docs must resolve from the
   installed plugin. A bare path such as `docs/foo.md` resolves against the consumer
   repository, not the plugin. Follow-up F6 fixes the exact citation convention.
3. **Consumer git workflow.** Commit and PR steps defer to the consumer's own git workflow. No
   consumer-facing agent may tell a consumer to run `/sync`, `dev-sync.ts`, `audit.ts`, or the
   pre-commit pipeline.
4. **Workspace-only gates.** These are removed from consumer-facing agent text or marked
   maintainer-only:
   - Design Gate Row 0 for L0/L1
   - the tier-to-model mapping through `docs/workspace-schema.json`
   - ADR-0078 and ADR-0098 routing
   - `automation-engineer` finalization rows

Known violations, working tree as of 2026-12-02. Follow-up F6 fixes them; this ADR does not.

The referenced files (`/sync`, `dev-sync.ts`, `AGENTS.md`, `docs/lifecycle/`) all stay in this
repository after slimming. These references therefore remain **valid for maintainers**: the
slimming does not break them. They are violations only from a consumer's point of view,
because a consumer repository does not contain those files.

The slimming design §8.3 lists the other dangling links: those that already exist and those
the deletion would create.

| Reference | Locations |
|-----------|-----------|
| `/sync` | `agents/architect.md:94,109,139`; `agents/pm.md:77,113,240`; `commands/memlog.md:38`; `commands/transport.md:56` |
| `scripts/dev-sync.ts` | `skills/desktop-app-fallback/SKILL.md:54,66` |
| `AGENTS.md` governance sections | `agents/pm.md:81,91,117,121,174,176,178,214`; `agents/architect.md:212`; `agents/code-writer.md:124` (the other agents' "Dispatch Protocol" sections repeat the same reference) |
| `docs/lifecycle/agents/*.md` (frontmatter `governance:` key) | `agents/pm.md:15`, `agents/architect.md:22`, `agents/code-writer.md:22` (the same key appears in the other agents) |
| `automation-engineer` finalization | `agents/pm.md:113` |

### (e) Versioning and counts

1. **One version.** `.claude-plugin/plugin.json` `version` is the plugin's only version. It is
   independent of the parent. `variant.json` `version`, `template-version.txt`, and
   `docs/VERSION_MANIFEST.md` never define a plugin release.
2. **Bump rules.**
   - Before 1.0.0, any change consumers can see bumps the minor version. That includes adding,
     removing, or renaming an agent, skill, command, MCP server, `userConfig` key, or
     supported platform.
   - Before 1.0.0, content fixes bump the patch version.
   - From 1.0.0 on, standard semver applies, and a removal or rename is a major bump.
3. **Derived counts.** Counts in the `plugin.json` `description`, `README.md`, `README_ko.md`,
   and consumer docs are measured from the tree, never typed by hand:
   - agents: `agents/*.md`, excluding `README*`
   - skills: `skills/*/SKILL.md`
   - commands: `commands/*.md`

   A maintainer step writes these counts, or check (c)(4)(iv) fails on a mismatch.
4. **Changelog.** Each release has a `CHANGELOG.md` entry whose consumer-visible changes match
   the version bump.

### (f) Open item O1: MCP launch path (explicitly not resolved)

**Current state:**

- `.claude-plugin/plugin.json` starts `${CLAUDE_PLUGIN_ROOT}/vsp` directly.
- `.mcp.json`, `.gemini/settings.json`, `.codex/config.toml`, `.agents/mcp.json` (Codex and
  Antigravity), and the Hermes example start `bun scripts/sap-mcp-proxy.ts` (Hermes with an
  absolute path).
- So Claude Code marketplace installs get no proxy enforcement.
- No plugin `hooks/hooks.json` is shipped, so the `sap-action-*` hooks are not wired for
  those consumers either.

**Options**, recorded here and **not chosen by this ADR**:

- **(a)** Point `plugin.json` at
  `bun ${CLAUDE_PLUGIN_ROOT}/scripts/sap-mcp-proxy.ts -- --mode hyperfocused`. This makes Bun a
  prerequisite for marketplace consumers. It also needs confirmation that the proxy resolves
  its policy, approval, and audit paths from its own location under the plugin root. The
  Hermes setup doc says the proxy does this; it has not been verified for plugin-root
  installs.
- **(b)** Keep the direct launch and document the gap for consumers.
- **(c)** Ship a native launcher that embeds the proxy.

Resolving O1 is follow-up F7. Whatever F7 decides, the safety layer stays in L-D so option (a)
remains possible.

The slimming change leaves O1 and O2 exactly as they are:

- `plugin.json` `mcpServers`, `.mcp.json`, and the per-platform MCP configs are not edited.
- SAP feature flags keep their current values.

Both items stay open until the user rules on them.

### Other open items (unresolved)

- **O2 — SAP feature defaults.** `SAP_FEATURE_ABAPGIT`, `SAP_FEATURE_TRANSPORT`,
  `SAP_FEATURE_UI5`, and `SAP_FEATURE_RAP` are `on` in `plugin.json` and `.mcp.json`, but `off`
  in `.codex/config.toml`. ADR-0002 item 4 sets least-privilege `off` defaults. The plugin needs
  one stated default across all five platforms.
- **O3 — Gemini CLI removal: deferred, and only if forced.** Gemini CLI is kept as is. Removal
  is considered only if it becomes necessary, for example after upstream discontinuation or
  validator breakage. The known removal surface is recorded here so that a future decision is
  cheap:
  - `scripts/render-commands.ts`
  - the `.gemini` leg of `scripts/sync-skills.ts`
  - the gemini block of `scripts/validate-abap-platform-parity.ts`
  - the gemini arrays and `platforms.gemini` in `config/platforms/protected-paths.json`
  - `models.gemini` and `models.gemini-cli` in `docs/workspace-schema.json`
  - `.githooks/post-checkout`
  - the `.gemini/` tree and `.geminiignore`
  - many L0-managed scripts that mention gemini. Each would need a
    `LOCAL-PATCH(upstream-request: <id>)` marker plus an upstream request.

  `GEMINI.md` is also Antigravity's instruction file. Removing Gemini CLI therefore must not
  remove or rename `GEMINI.md`, `.agents/*`, or the `antigravity` profile in
  `scripts/lib/platforms.ts`.
- **O4 — Instruction file content.** The instruction files (`CLAUDE.md`, `GEMINI.md`,
  `CODEX.md`, `AGENTS.md`, `HERMES.md`) stay as L-M platform entry points. The parity validator
  requires `AGENTS.md` and `HERMES.md` to carry the SAP proxy, parallel-dispatch, and
  `sap-approve` sections. They also carry workspace governance text, which is a source of the
  dead references in (d). Decide how far to trim them.
- **O5 — Regenerated workspace state.** Kept L-T scripts regenerate workspace state: memory
  logs, `memory/audit/`, and, depending on `dev-sync.ts` configuration, spec and version
  manifests. Two options:
  - (a) Treat it as maintainer-local and untracked, via `.gitignore`. The identity check then
    rejects tracked copies.
  - (b) Allowlist it explicitly as L-T state.

  Recommendation: (a). Resolved 2026-12-02 (PR #111): `memory/*.md` stay tracked, because dev-sync step 3.88 memory union-verify and the commit-msg hook treat them as versioned; `memory/audit/` stays untracked.

  Already decided (2026-12-02): `memory/audit/` stays as a local, writable runtime directory,
  because the SAP audit trail lives there, and it is untracked via `.gitignore`. Only the
  handling of regenerated memory logs remains open.

### Follow-ups (outside this change)

| ID | Follow-up |
|----|-----------|
| F1 | Implement `.claude-plugin/backport-allowlist.txt` and `scripts/plugin-identity-check.ts`, and wire the check into CI |
| F2 | Codex plugin manifest for native packaging. A Gemini CLI extension manifest is optional: Gemini is kept, but the manifest is not required now (U5) |
| F3 | Fix `.codex/config.toml`: move `sandbox_mode` and `approval_policy` out of `[features]` to the top level (U5). The parity validator's line-anchored regex currently passes this misplacement. |
| F6 | Scrub the consumer-facing dead references listed in (d) |
| F7 | Resolve O1 (MCP launch path) in a separate design |
| F8 | Reconcile `docs/antigravity-setup.md` with `docs/platform-setup/antigravity.md`. The first says Antigravity reads MCP from `.gemini/settings.json`; the second registers the proxied server through `.agents/mcp.json`. Keep one source, then retire the duplicate. |

The design's existing F4 (minimal CI) and F5 (category C skill review) keep their IDs. Its
earlier F2 (reference scrub) and F3 (D1 resolution) become F6 and F7, so that F2 and F3 can
carry the user-assigned follow-ups. F8 is new.

### (g) Non-goals (explicitly out of scope)

- **Claude Desktop chat and Cowork screens.** Reaching them would need a separate packaging
  channel: an MCPB bundle or `claude_desktop_config.json`. That channel has no plugin-loaded
  agents, skills, or commands. The Claude Desktop App **Code tab** runs Claude Code, so the
  Claude Code plugin already covers it.
- **ChatGPT.** It needs a remote MCP endpoint. Providing one would expose SAP access outside the
  plugin's local safety model: a stdio proxy on the user's machine with human approval on a
  local tty.

Supporting either surface later requires a new ADR. Any proposal that exposes SAP tools over a
remote endpoint must, in that ADR, define how authentication, the approval channel, and audit
replace the local stdio and tty guarantees.

## Consequences

**Positive**

- The repository's contents are a reviewed definition rather than the result of repeated
  copying. A backport can no longer silently bring back the workspace scaffold or widen L-T.
- Consumers on all five platforms get instructions that work in their own repository.
- Advertised counts stay correct, and version bumps follow consumer-visible changes.
- The SAP safety layer has an explicit, protected place in L-D.
- Keeping the maintainer tooling (U4) preserves the commit path (`/sync`, `dev-sync.ts`,
  `.githooks/`), the gate hooks, and mirror parity validation.
  - The slimming lands as a single PR through the existing `/sync` pipeline (design D7, as
    ruled).
  - No hook-ordering cleanup (design C1) is needed for the kept scripts.

**Negative / costs**

- Every backport needs a deliberate allowlist decision, which is slower than a bulk copy.
- L-T remains large and workspace-shaped (see the identity risk under (b)). The allowlist and
  the identity check contain this risk but do not remove it.
- Kept tooling recreates workspace state unless O5 is resolved.
- Gemini CLI, Hermes, and Antigravity are wired into the kept validators, sync scripts, and
  `protected-paths.json`. For example, `validate-abap-platform-parity.ts` hard-requires
  `config/platforms/hermes-mcp.example.yaml` and both `docs/platform-setup/*.md` files. Any
  later reduction of platforms has to change that tooling first (see O3 for Gemini).
- The identity check and the allowlist are new L-T work (F1).

**Neutral**

- The `co-abap` variant stays the upstream for ABAP domain content (agents, skills,
  `docs/co-abap.context.md`). Only the way content is carried into this repository changes.

## Alternatives considered

1. **Separate repositories, with the plugin as a generated release artifact.** All development
   happens in `co-abap`, and a publish script exports allowlisted files into `co-abap-plugin`,
   which takes no direct commits.
   - *Pros:* identity is enforced by construction, and the maintainer tooling would not live in
     the plugin repository at all.
   - *Cons:* plugin-specific files (`plugin.json` `userConfig`, plugin-level ADRs, the consumer
     README) would need a home inside a workspace variant, and the release cadence would be tied
     to the workspace. The plugin could not take plugin-only fixes or consumer PRs.
   - *Status:* rejected for now. This is the escalation path if allowlist drift recurs after the
     identity check is in place.
2. **Allowlist-based backport (chosen).** A default-deny list of permitted paths, an identity
   check in review and CI, and parent governance referenced by link. It keeps one repository
   that accepts direct plugin work. Its cost is the review discipline described under
   Consequences.
3. **Denylist-based backport.** Copy the parent tree, then exclude known workspace paths.
   - *Rejected:* it fails open. Every new parent directory or script enters by default, which is
     how `7aa4a96` and `297c8c3` happened.
4. **Do nothing.** Keep bulk backports and clean up after each one.
   - *Rejected:* the next backport undoes the cleanup (slimming risk R7). Consumers keep getting
     dead instructions and wrong counts, and every parent wave makes cleanup more expensive.

## Placement after slimming

The user decided placement on 2026-12-02 (slimming design §10). This ADR itself moves and
deletes nothing; the slimming batches do.

- **`docs/adr/`:** stays as the home of **plugin-level ADRs only**, starting with this one.
  - ADR-0001 (skill-graph pipeline adoption) is workspace-level and is removed. No kept file
    references it.
  - ADR-0002 is kept.
- **`docs/designs/`:** removal is deferred to the **last** slimming batch. Before that batch,
  the context doc's relative link to the design file is changed to the spec ID
  `2026-12-02-plugin-slimming-design`. This ADR and `docs/co-abap-plugin.context.md` hold the
  durable content; the design section is only a pointer.
- **Keep set:** `docs/co-abap-plugin.context.md` and this ADR are in the slimming keep set, and
  the allowlist marks both as plugin-owned.
