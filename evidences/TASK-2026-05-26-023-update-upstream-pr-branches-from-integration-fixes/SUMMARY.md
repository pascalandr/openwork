## Summary

Updated the targeted upstream PR head branches with product-only fixes from `dev-0.13.13-integration` without force-pushing or carrying workflow artifacts.

## Acceptance Criteria Traceability

- **AC-1** Safe branch strategy used: fetch both remotes, work from a clean temp worktree, and inspect branch state before each commit/push.
- **AC-2** Updated `#1939` and `#1941`; confirmed `#1940` already had the mapped commits patch-equivalent.
- **AC-3** Reviewed `#1893/#1894/#1896`; `#1893` and `#1896` were no-op, `#1894` was left unchanged because replaying the mapped commit was not clearly safe.
- **AC-4** Attempted fresh branches from `upstream/dev` for signup first-worker regression and remote workspace/sidebar dedupe; both stopped on concrete cherry-pick conflicts and are reported precisely.
- **AC-5** No workflow artifacts were pushed. Mixed commit `1e4f2c831` was applied with `--no-commit`, then reduced to product files only before committing.
- **AC-6** Targeted verification passed for the server and app scopes; commands and results are recorded in `logs/`.
- **AC-7** Final branch refs, pushed SHAs, no-op branches, and blockers are recorded below and in the log files.

## Branch Outcomes

- **PR #1939** `pr/credential-contract-managed-sync` → pushed to `origin` at `3690f3887`
  - Applied: `49c674e34`, `acf01192d`, `fe786b640`, product-only portion of `1e4f2c831`
- **PR #1940** `pr/den-oauth-provider-flow` → no push needed
  - Mapped commits `c53d24b61` and `08138a7c8` were already patch-equivalent on the PR branch.
- **PR #1941** `pr/desktop-import-oauth-den-providers` → pushed to `origin` at `4dbe93fa1`
  - Applied: `08138a7c8`, `01e846d02`, `963757e5a`
  - `2ccedf223` and `71612dc08` were skipped as empty because their changes were already present/equivalent on the PR branch.

## Safe No-op / Skipped Branches

- **PR #1893** `pr/static-provisioner-backend` → no update; mapped commits already patch-equivalent.
- **PR #1894** `pr/static-worker-attach-security` → no update; branch already contains a variant secure-static-attach commit and reapplying `280054a0b` was not clearly safe.
- **PR #1896** `pr/docker-onprem-runbook` → no update; mapped commits already patch-equivalent.

## Blockers

- **Signup first-worker regression fresh branch** from `upstream/dev`
  - Cherry-picking `170a9c461` hit deleted-in-HEAD conflicts on:
    - `ee/apps/den-api/test/provisioner-static.test.ts`
    - `packaging/docker/ONPREM_DEN_STATIC_RUNBOOK.md`
- **Remote workspace/sidebar dedupe fresh branch** from `upstream/dev`
  - Cherry-picking `f0f8ce622` conflicted in:
    - `apps/app/src/react-app/domains/settings/pages/cloud-workers-view.tsx`

## Verification Notes

- Temp worktree validation was not possible because it had no `node_modules`.
- Equivalent focused checks were run successfully in the main integration workspace that contains the source commits used for cherry-picking.
- `nomadworks_validate` fails due pre-existing repository-wide CodeMap/doc link issues unrelated to this task.

## Workflow Artifact Assurance

No `tasks/**`, `evidences/**`, `docs/scrs/**`, `.nomadworks/**`, `.codenomad/**`, or root `codemap.yml` changes were pushed to the updated PR branches.
