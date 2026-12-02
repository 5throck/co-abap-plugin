# Design: Dependabot configuration for co-abap-plugin

> **Status: on hold.** Implementation deferred to the outcome of upstream request U-20261202-001 (ai_workspace owns fleet-wide Dependabot configuration).

- **Spec ID**: 2026-12-02-dependabot-config-design
- **Date**: 2026-12-02
- **Status**: approved (2026-12-02; the user approved the scope in chat before this design was written). On hold since 2026-12-02: the user decided that Dependabot configuration is handled centrally in ai_workspace (see §6). The spec registry has no on-hold status, so the registry entry stays `approved`.
- **Author role**: architect (Design Gate Row 0)
- **Scope** (on hold, see §4 and §6): add one file, `.github/dependabot.yml`. No workflow, waiver, or manifest changes in this task.

## 1. Problem

co-abap-plugin has no `.github/dependabot.yml`. Nothing proposes dependency or GitHub Actions updates.

Fleet check under `Projects/` (2026-12-02):

| Finding | Detail |
|---------|--------|
| Projects with a config | 7 of 17: co-develop, co-export, co-hr, co-learning, co-news, co-security, co-work |
| Fleet standard | 6 of the 7 files are byte-identical: `bun` at `/` weekly, and `github-actions` at `/` weekly |
| Variation | co-security adds a third `bun` entry for `/services/assessment-service` |
| Templates | `templates/common/.github` and `templates/co-abap/.github` do not ship a config |

This repo has two bun manifests:

- `package.json` and `bun.lock` at the root
- `scripts/package.json` and `scripts/bun.lock`, both tracked by git

It also has three workflows: `ci.yml`, `auto-merge.yml`, and `delete-merged-branches.yml`.

The CI `dependency-audit` job installs and audits only the root lockfile. The job's install step checks only `hashFiles('bun.lock')`. So no CI check covers `scripts/bun.lock` today.

## 2. Decision

Add `.github/dependabot.yml` with the fleet standard plus one `bun` entry for `/scripts`. That makes three entries:

```yaml
version: 2
updates:
  - package-ecosystem: "bun"
    directory: "/"
    schedule:
      interval: "weekly"
  - package-ecosystem: "bun"
    directory: "/scripts"
    schedule:
      interval: "weekly"
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

The file has no grouping, no custom labels, and no `ignore` rules (§3.3 recommends Option A). This keeps the file comparable line by line with the fleet standard. The only difference is the `/scripts` entry, placed in the same style as co-security's extra entry.

## 3. Checks

### 3.1 Dependency waivers file (`.github/dependency-waivers.toml`)

**What the code does.** The `ci.yml` step "Security audit - dependency vulnerabilities" runs `bun scripts/dependency-audit.ts`. In that script, `main()` step 2 loads the waivers file only if the file exists. If the file is absent, the script logs `(absent — no waivers in effect)` and continues with an empty waiver list.

**Result.** A missing waivers file does not fail the step. It is treated as empty. A file that has only comments also parses to an empty list: `parseWaiverFile` returns `[]` when there is no `waiver` key.

**Fleet example.** `co-price/.github/dependency-waivers.toml` has a header comment that covers four things:

- the semantics: one advisory per entry, matched on package name plus GHSA ID, with a version pin
- the strict schema: only `[[waiver]]` entries are allowed
- the fail-closed guards: expired `revisit_by`, stale waivers, version drift, duplicates, and scope contradiction
- the rule that every entry needs a deciding DEC ticket

Each entry has seven required fields: `advisory`, `package`, `version`, `scope`, `reason`, `decided_by`, and `revisit_by`.

**Recommendation: leave the file absent.** An empty file adds nothing, because absent already means "no waivers". It would also add one more path to the plugin surface and to the F1 allowlist, which goes against the slimming direction.

Add the file only when a DEC decides on a real waiver. At that point, copy co-price's header comment block word for word and add the single entry.

### 3.2 Auto-merge on approval (risk, no change in this task)

`auto-merge.yml` runs on `pull_request_review` events. It squash-merges the PR whenever the review state is `approved`. It does not check CI status and does not check who opened the PR.

**Risk R1.** Approving a Dependabot PR merges it at once, even if CI is still running or has failed. The only exception is if branch protection requires status checks. Whether this repo's branch protection does that is not verified here.

**Reviewer notes for every Dependabot PR:**

- Approve only after all CI jobs are green and the §3.3 checklist is done. Approval is the merge action.
- Agents must never submit an approving review on a Dependabot PR.
- Changing `auto-merge.yml`, for example to skip `dependabot[bot]` PRs or to require green checks, is out of scope. It is listed as follow-up FU-3.

### 3.3 SAP integrity manifest and `package.json` bumps

**Source of the facts.** An earlier read-only investigator scan found that `INTEGRITY_ROOT_FILES` in `scripts/lib/sap-action-lib.ts` includes `package.json`. That file was not re-read for this design, because read access to it is denied for this role.

The header of `scripts/sap-integrity.ts` adds two facts:

- The manifest is local to each machine: `~/.config/co-abap/manifests/<repo-hash>.json`, HMAC-signed with a local key. It is not a committed file.
- When the manifest does not match, the proxy allows only hardcoded read-only calls.

**Effect.** When a merged Dependabot PR that changes the root `package.json` is pulled, the SAP proxy on that machine goes read-only. It stays read-only until a human reviews the change and runs `bun scripts/sap-integrity.ts sign`. This matches decision D11 in `plugin-slimming-design.md`: only the user changes `package.json`, and then the user signs. A Dependabot PR is a prepared diff that the user approves.

**Mandatory checklist for every Dependabot PR that touches `package.json`:**

1. Review the version diff and the changelog of each bumped package.
2. Confirm that CI is green, including Dependency Audit.
3. A human approves. Approval triggers the squash merge (§3.2).
4. On each maintainer machine, after pulling: run `bun scripts/sap-integrity.ts sign`, then `bun scripts/sap-integrity.ts verify`. `verify` is read-only and safe for agents.
5. Record the re-sign in the session memory log.

**Options:**

| Option | Change | Pros | Cons |
|--------|--------|------|------|
| A. Accept bumps, with the sign step | No `ignore` rule. The checklist above applies. | Root updates stay active, including `js-yaml`, the only runtime dependency. The file stays comparable with the fleet. Read-only mode is fail-closed (safe). | Each merged bump needs a manual re-sign on every maintainer machine. |
| B. Exclude by `ignore` | Add `ignore: [{dependency-name: "*"}]` to the root `bun` entry. | No integrity churn. | It turns off the root entry, so the root manifest gets no updates. It is no longer comparable with the fleet. Whether `ignore` also suppresses Dependabot security updates is UNVERIFIED. |

**Recommendation: Option A.** The re-sign step is the human checkpoint the integrity design intends. Option B would quietly remove update coverage for the manifest that holds the runtime dependency.

**UNVERIFIED: is `scripts/package.json` hashed?** The investigator finding names only the root `package.json`. Checklist step 4's `verify` call shows whether a `/scripts` bump also breaks the manifest. Run it after the first `/scripts` Dependabot merge too.

### 3.4 Dependabot support for `bun.lock` (UNVERIFIED)

The `bun` ecosystem's support for the text `bun.lock` format is taken from fleet practice: seven projects use the same entry. It was not verified against GitHub documentation or a real Dependabot run for this repo.

**Verification step.** The first Dependabot PR for each `bun` entry must do three things:

- open without a Dependabot error in the repository's Dependabot tab
- update the matching `bun.lock` (root or `scripts/`) together with its `package.json`
- pass `bun install --frozen-lockfile` in CI

If any of these fails, remove the failing entry and report the problem as an upstream request.

## 4. Branching (Sequential Branch Dependency Rule)

PR #111 (`pr/20261202-plugin-slimming`) is still open. `dev-sync.ts` touches shared files on every run: `CHANGELOG.md`, `VERSION_MANIFEST`, and generated indexes.

**Finding.** `scripts/dev-sync.ts` (v1.59.0) has **no base-branch option**.

- The flags it parses are `--require-current-main`, `--conclude-merge`, `--honor-staged`, `--body-file`, `--spec-exempt`, `--scoped-staging`, `--warn-staging`, `--allow-generated-only`, and `--stage`.
- Every `gh pr create` call (lines 3594-3628) omits `--base`, so each PR targets the repository's default branch, `main`.
- The PR title is derived from the `origin/main...HEAD` diff.
- `skills/sync/SKILL.md` documents branches as created from `main` and names no base option.

**Effect of stacking.** A branch stacked on `pr/20261202-plugin-slimming` would open a PR to `main` that also contains PR #111's commits. Retargeting the PR by hand with `gh pr edit --base` was considered and rejected. `auto-merge.yml` squash-merges, so after #111 merges, the stacked branch would still carry #111's original commits, not the squash commit. That brings back the shared-file conflicts this rule exists to prevent.

**Decision: on hold.** The local implementation does not proceed unless the outcome of upstream request U-20261202-001 says projects must add the config locally (§6). If it does, these parts of this design remain the starting point:

- the proposed three-entry config in §2
- the waivers recommendation in §3.1 (leave the file absent)
- `package.json` Option A with the 5-step checklist in §3.3
- auto-merge risk R1 in §3.2

In that case the branching analysis above still applies. Create the branch from an up-to-date `origin/main` only after PR #111 has merged, then run `/sync`.

## 5. Verification

These checks apply only if the local implementation is unblocked (§4, §6).

1. `.github/dependabot.yml` matches §2 exactly. `diff` against `co-develop/.github/dependabot.yml` shows only the added `/scripts` entry.
2. The YAML parses. GitHub's Dependabot tab shows three update configurations with no config error after merge.
3. The first PR per entry meets §3.4.
4. The first root `package.json` PR follows the §3.3 checklist, and `verify` passes after the re-sign.

## 6. Relation to upstream request

- **Ticket**: U-20261202-001 (layer L1). Status at filing: backlog/inbox. It is flagged for human review, because the client identity was untrusted and the `.github` paths are not template-managed.
- **Owner**: ai_workspace owns fleet-wide Dependabot configuration. This design waits for its outcome.

Facts the request carries:

| Fact | Source in this design |
|------|-----------------------|
| Fleet coverage: 7 of 17 projects have a config | §1 |
| 6 of those 7 files are byte-identical (the fleet standard) | §1 |
| co-security is a variant with a third `bun` entry | §1 |
| The templates ship no Dependabot config | §1 |
| `scripts/package.json` (and `scripts/bun.lock`) has no update or CI audit coverage | §1 |
| Auto-merge on approval does not check CI or the PR author (risk R1) | §3.2 |
| A merged root `package.json` bump forces an integrity re-sign on each maintainer machine | §3.3 |
| Dependabot support for the text `bun.lock` format is unverified | §3.4 |

**Local patch rule.** If a local patch is ever made, for example because the outcome tells projects to add the file themselves, the patched file must carry the marker `LOCAL-PATCH(upstream-request: U-20261202-001)` as a comment.

## 7. Follow-ups

| ID | Follow-up |
|----|-----------|
| FU-1 | **Conditional on the U-20261202-001 outcome.** Only if a local `.github/dependabot.yml` is added: add it to the F1 backport allowlist (`plugin-slimming-design.md` §12 and §14.3, ADR-0003 (c)) as **plugin-owned**, so template upgrades and backports neither drop it nor overwrite it. Not needed if ai_workspace delivers the file centrally. |
| FU-2 | **Filed as U-20261202-001** (2026-12-02, see §6). `templates/common` ships no Dependabot config, and 10 of 17 projects have none. Proposal: ship the fleet standard from `templates/common/.github/`. |
| FU-3 | Optional: make `auto-merge.yml` require green checks or exclude `dependabot[bot]` (§3.2). Needs its own design. |
| FU-4 | Optional: extend CI `dependency-audit` to cover `scripts/bun.lock` (§1). Needs its own design. |

Note: `plugin-slimming-design.md` §14.4 removes `docs/designs/` in the last slimming batch. If that happens, this spec stays traceable through its registry ID.
