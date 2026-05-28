# TASK-2026-05-26-023 — Update upstream PR branches from integration fixes

---
complexity: complex
track: implementation
slice: foundation
status: implemented
owner: product_manager
scr_required: false
---

## Objective

Update the relevant upstream PR branches with the product fixes accumulated on `dev-0.13.13-integration`, while excluding workflow/task/evidence artifacts and avoiding broad integration-branch pollution.

## Context

Current integration branch has many product fixes plus workflow/evidence/install commits. The Product Owner instructed PMA to proceed through updating upstream PR branches.

Open PRs / branches of interest:

- #1939 — `pr/credential-contract-managed-sync`
- #1940 — `pr/den-oauth-provider-flow`
- #1941 — `pr/desktop-import-oauth-den-providers`
- #1893 — `pr/static-provisioner-backend`
- #1894 — `pr/static-worker-attach-security`
- #1896 — `pr/docker-onprem-runbook`

Potential new PRs:

- Signup first-worker regression / issue `https://github.com/different-ai/openwork/issues/1961`
- Remote workspace/sidebar dedupe

## Commit Mapping

### #1939 Provider contract + managed sync

- `b26b58a41` provider credential contract base
- `935527f89` sync managed providers to workers
- `49c674e34` restore managed provider auth apply
- `4cdb6fe0d` harden provider sync verification
- `5d9adb647` treat empty provider sync as applied
- `acf01192d` sanitize managed provider model config
- `fe786b640` filter managed OAuth models
- `1e4f2c831` handle live provider shapes — code-only, exclude task/evidence

### #1940 Den OAuth provider flow

- `c53d24b61`
- `08138a7c8`

### #1941 Desktop import OAuth-backed Den providers

- `2ccedf223`
- `71612dc08`
- `01e846d02`
- `963757e5a`

### #1893 Static provisioner backend

- `ea1a64a2f`
- `6dd1b4607`

### #1894 Static worker attach security

- `280054a0b`
- `0e88ee9bf`

### New PR — Signup first-worker regression

- `170a9c461`
- `63196ada0`
- consider relevant code-only portions of `5ce6eca10` if needed for static connect prerequisites

### New PR — Remote workspace/sidebar dedupe

- `f0f8ce622`
- `7b82836ec`

## Exclusions

Do not include workflow-only artifacts/commits in product PRs:

- `tasks/**`
- `evidences/**`
- `docs/scrs/**`
- `.nomadworks/**`
- `.codenomad/**`
- `codemap.yml` unless explicitly part of a product CodeMap update
- workflow/evidence/install commits such as `ae88c1827`, `0afbfdbbe`, `ef909d12e`, `07ea16bc8`, `22305bc1d`, `c79dce8e5`

## Acceptance Criteria

- **AC-1:** Fetch current `upstream/dev`, inspect PR branches, and choose a safe branch update strategy.
- **AC-2:** Update #1939, #1940, and #1941 branches with mapped product commits only, or produce a precise blocker if conflicts require PMA/PO decision.
- **AC-3:** Update #1893/#1894/#1896 only if mapped commits are missing and safe to apply.
- **AC-4:** Create new PR branch(es) for signup first-worker regression and remote workspace/sidebar dedupe if safe; otherwise report exact commands/branches needed.
- **AC-5:** Do not commit/push workflow artifacts.
- **AC-6:** Run targeted tests/typechecks relevant to changed branch scope where practical and record results.
- **AC-7:** Return final PR URLs/branch names, commit SHAs pushed, tests run, and blockers.

## Non-goals

- Do not force-push.
- Do not rewrite upstream PR branches destructively.
- Do not update git config.
- Do not include secrets/tokens/codes.
- Do not run unrelated deployment tasks.

## Discussion Record

- Product Owner approved proceeding through upstream branch/PR updates after the integration fixes were validated locally on VM158.

# Post Implementation Task Updates

## Workflow Runner: Post Implementation Expectations

- PR #1939 branch `pr/credential-contract-managed-sync` is updated on `origin` at `3690f3887` with product-only managed-sync fixes from integration.
- PR #1940 branch `pr/den-oauth-provider-flow` required no push because mapped commits were already patch-equivalent on the PR branch.
- PR #1941 branch `pr/desktop-import-oauth-den-providers` is updated on `origin` at `4dbe93fa1` with OAuth flow follow-up plus managed-provider import/model-picker fixes.
- Optional static branches were reviewed conservatively: `#1893` and `#1896` were no-op, while `#1894` was intentionally left untouched because reapplying the mapped commit was not clearly safe.
- New PR branch creation for signup first-worker regression and remote workspace/sidebar dedupe was attempted from `upstream/dev` and stopped on concrete cherry-pick conflicts, which are documented in the evidence packet.
- Targeted verification passed for server and app branch scopes; `nomadworks_validate` still fails due pre-existing repository CodeMap/doc issues unrelated to this task.
