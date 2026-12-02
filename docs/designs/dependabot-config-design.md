# Design: Dependabot configuration for co-abap-plugin

> **Status: implemented.** `.github/dependabot.yml` landed through PR #116 (commits 5491783 and merge 4365204), made by the maintainer, not by an agent. Checked on 2026-12-03: `git show origin/main:.github/dependabot.yml` equals the three entries in §2 (bun `/`, bun `/scripts`, github-actions `/`, all weekly).

- **Spec ID**: 2026-12-02-dependabot-config-design
- **Date**: 2026-12-02
- **Status**: implemented (2026-12-03). Approved 2026-12-02 (the user approved the scope in chat before this design was written); on hold the same day pending upstream request U-20261202-001; then implemented by the maintainer via PR #116.
- **Author role**: architect (Design Gate Row 0)
- **Scope**: add one file, `.github/dependabot.yml`. No workflow, waiver, or manifest changes in this task.

## 1. Problem

At design time, co-abap-plugin had no `.github/dependabot.yml`. Nothing proposes dependency or GitHub Actions updates.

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

`auto-merge.yml` (changed by PR #112) runs on `pull_request_review` (submitted) and on completed `CI` workflow runs. It squash-merges a PR only when all of these hold:

- an APPROVED review exists (latest state per reviewer) and no reviewer has an outstanding CHANGES_REQUESTED;
- every check run on the head SHA is `success`, `neutral`, or `skipped`, and at least one check run is present (it fails closed when CI has not reported);
- the combined commit status is green, if any statuses exist;
- `mergeable_state` is `clean`;
- the PR is open, not a draft, not from a fork, and its head SHA still matches the event SHA.

**Risk R1 (revised).** Approving a Dependabot PR still merges it immediately once those conditions hold. The workflow does not check who opened the PR, so approval remains the merge action.

**Reviewer notes for every Dependabot PR:**

- Approve only after reading the diff and the changelog, especially for major version bumps. Approval is the merge action once CI is green.
- Agents must never submit an approving review on a Dependabot PR.
- Skipping `dependabot[bot]` PRs in `auto-merge.yml` is out of scope. It is listed as follow-up FU-3.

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

### 3.4 Dependabot support for `bun.lock` (VERIFIED, see §7)

The `bun` ecosystem's support for the text `bun.lock` format was first taken from fleet practice. It is now verified by real Dependabot PRs for this repo (§7).

**Verification step.** The first Dependabot PR for each `bun` entry must do three things:

- open without a Dependabot error in the repository's Dependabot tab
- update the matching `bun.lock` (root or `scripts/`) together with its `package.json`
- pass `bun install --frozen-lockfile` in CI

If any of these fails, remove the failing entry and report the problem as an upstream request.

## 4. Branching (historical; superseded because the maintainer landed the file via #116)

This analysis was written while PR #111 (`pr/20261202-plugin-slimming`) was open. It is kept as context only.

**Finding.** `scripts/dev-sync.ts` (v1.59.0) has **no base-branch option**.

- The flags it parses are `--require-current-main`, `--conclude-merge`, `--honor-staged`, `--body-file`, `--spec-exempt`, `--scoped-staging`, `--warn-staging`, `--allow-generated-only`, and `--stage`.
- Every `gh pr create` call omits `--base`, so each PR targets `main`.
- A branch stacked on an unmerged PR would carry that PR's original commits after its squash merge, which brings back the shared-file conflicts the Sequential Branch Dependency Rule exists to prevent.

**Outcome.** The implementation is done: the maintainer added `.github/dependabot.yml` via #116. The design parts that still apply are the three-entry config in §2, the waivers recommendation in §3.1 (leave the file absent), `package.json` Option A with the 5-step checklist in §3.3, and the auto-merge risk in §3.2.

## 5. Verification

1. **Done (2026-12-03).** `.github/dependabot.yml` on `origin/main` matches §2 exactly.
2. Not re-checked here: the Dependabot tab showing three update configurations without a config error.
3. **Done for the `bun` entries (see "First observed Dependabot PRs").** The first PRs per entry updated the matching lock file.
4. Open: the first root `package.json` Dependabot PR to be merged must follow the §3.3 checklist, and `verify` must pass after the re-sign.

## 6. Relation to upstream request

- **Ticket**: U-20261202-001 (layer L1). Flagged for human review, because the client identity was untrusted and the `.github` paths are not template-managed.
- **Status**: the local file now exists via #116. The request stays open for the fleet-wide and template question: 10 of 17 projects had no config.
- **Local patch rule**: no `LOCAL-PATCH` marker is required, because `.github/dependabot.yml` is not template-managed.

Facts the request carries:

| Fact | Source in this design |
|------|-----------------------|
| Fleet coverage: 7 of 17 projects have a config | §1 |
| 6 of those 7 files are byte-identical (the fleet standard) | §1 |
| co-security is a variant with a third `bun` entry | §1 |
| The templates ship no Dependabot config | §1 |
| `scripts/package.json` (and `scripts/bun.lock`) has no update or CI audit coverage | §1 |
| Auto-merge on approval merges a Dependabot PR once approved and green (risk R1) | §3.2 |
| A merged root `package.json` bump forces an integrity re-sign on each maintainer machine | §3.3 |

## 7. First observed Dependabot PRs

On 2026-12-03 these Dependabot PRs were open (`gh pr list --state open --author app/dependabot`): #117 (@types/node 20.19.43 -> 26.6.11, root), #119 (typescript 5.9.3 -> 7.0.2, root), #120 (@types/node 20.19.43 -> 26.6.11 in `/scripts`), #121 (typescript 5.9.3 -> 7.0.2 in `/scripts`), #122 (actions/github-script 7.1.0 -> 9.0.0), #123 (actions/checkout 4.2.2 -> 7.0.1). All are major version jumps.

Files changed (`gh pr diff <n> --name-only`): #117 and #119 change `bun.lock` and `package.json`; #120 and #121 change `scripts/bun.lock` and `scripts/package.json`; #122 changes `.github/workflows/auto-merge.yml`; #123 changes `.github/workflows/ci.yml`.

**bun.lock support: VERIFIED** for both `bun` entries, because the PRs update the lock file together with its `package.json`. Not checked here: whether `bun install --frozen-lockfile` passes on those PRs.

**Still UNVERIFIED:** whether the SAP integrity manifest covers `scripts/package.json` (`sap-action-lib.ts` was not read).

## 8. Follow-ups

| ID | Follow-up |
|----|-----------|
| FU-1 | Now applicable (the file exists): add `.github/dependabot.yml` to the F1 backport allowlist (`plugin-slimming-design.md` §12 and §14.3, ADR-0003 (c)) as **plugin-owned**, so template upgrades and backports neither drop it nor overwrite it. |
| FU-2 | **Filed as U-20261202-001** (2026-12-02, see §6); stays open for the fleet-wide and template question. |
| FU-3 | Optional: make `auto-merge.yml` skip `dependabot[bot]` PRs (§3.2). Needs its own design. |
| FU-4 | Optional: extend CI `dependency-audit` to cover `scripts/bun.lock` (§1). Needs its own design. |

Note: `plugin-slimming-design.md` §14.4 removes `docs/designs/` in the last slimming batch. If that happens, this spec stays traceable through its registry ID.
