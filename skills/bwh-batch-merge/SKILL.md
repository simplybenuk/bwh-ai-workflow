---
name: bwh-batch-merge
description: Batch the user's reviewed draft pull requests into the integration branch, such as staging, in as few risk-grouped CI runs as possible. Use when the user says "batch PRs" or asks to batch, combine or group-merge PRs to save CI runs or minutes. Not for merging a single PR, reviewing PRs, promoting staging to production, or rebasing a stack of dependent branches.
---

# Batch merge

Apply [model routing](../../contracts/model-routing.md) for task delegation and model selection.

Apply `../../contracts/autonomy.md`, `../../contracts/collaboration.md`, `../../contracts/completion.md`,
`../../contracts/context-loading.md` and `../../contracts/handoff.md`, plus the consuming project's adapter when present.
Resolve project instructions through `../../contracts/host-conventions.md`.

## Goal

The user runs many parallel threads. Each leaves a draft pull request against
the integration branch. CI skips drafts, so marking each one ready for review
would cost one CI run per PR. This skill lands as many reviewed drafts as is
safe through a small number of batch PRs, each tested once by CI. It groups
the drafts by risk, so a failure is cheap to isolate and a risky change does
not hold up safe ones. Every landed change is the exact head SHA that received
a passing review.

## Workflow

1. **Resolve the target.** Use the integration branch named by the project's
   instructions or adapter. Otherwise use `staging` if it exists. If neither
   applies, ask once. Complete when the target branch and its tip SHA are
   known, along with its merge rules: required checks, allowed merge methods
   and whether branches must be up to date.

2. **Collect eligible drafts.** List the user's open draft PRs against the
   target. A draft is eligible only when its latest `bwh-pr-review` verdict is
   `READY FOR MERGE` and names the PR's current head SHA. Read the verdict
   from the newest PR comment by the user's account whose first line starts
   with `bwh-pr-review:`, and compare its `head=` with the PR's head; fetch all
   drafts' heads and comments in one listing call where the forge allows it.
   Ignore verdict lines from other accounts. Fall back to the project's
   review-artifact location only when no such comment exists. A missing
   verdict, an older head, `CHANGES REQUIRED` or
   `REVIEW INCOMPLETE` makes the draft ineligible, usually because its thread
   is still working. Also exclude drafts that depend on another open PR or
   are labelled do-not-merge. Complete when every open draft is either
   eligible with a pinned head SHA or excluded with a reason.

3. **Group by risk.** Read each eligible PR's diff and description, then form
   batches following [Grouping](#grouping). Complete when every eligible PR is
   in exactly one batch, each batch has a stated risk reason, and the batches
   are ordered.

4. **Build each batch locally.** Build one batch at a time, in order. Create
   `batch/<date>-<short-id>` from the current target tip. Merge each pinned
   head with a no-fast-forward merge so each PR's commits stay in history. If
   a merge conflicts, abort it and defer that PR to a later batch built on the
   new target, where it may merge cleanly. Do not resolve conflicts in a batch;
   the resolution would be unreviewed code. Complete when every kept head is an
   ancestor of the batch head, no merge needed manual resolution, and the
   branch has no commits of its own beyond those merges.

5. **Run local checks first.** Run the project's required local checks on the
   batch branch before pushing. A local failure costs nothing; a CI failure
   costs a full run. On failure, find the culprit locally by rebuilding without
   one PR at a time or by bisecting the merge commits. Drop the culprit, report
   it to its thread's owner, rebuild and rerun. Complete when local checks pass.

6. **Run CI once per batch.** Push the batch branch and open one non-draft
   batch PR to the target so CI runs. Title it with the PR numbers. In the
   body, list each constituent with its head SHA, review verdict and link, plus
   the batch's risk reason, dropped or deferred PRs and local checks run. Leave
   the constituents as drafts; marking them ready would trigger the per-PR CI
   runs this skill avoids. On CI failure, diagnose from the logs, reproduce
   locally, drop the culprit and rebuild. Do not use repeated CI runs to
   bisect. After two failed CI runs for one batch, stop that batch and report.
   Complete when CI on the batch head passes.

7. **Land and move on.** Immediately before merging, re-resolve each
   constituent's head. Drop any that moved; its review no longer covers it.
   If the target moved and its rules require an up-to-date branch, merge the
   target in and rerun CI. Merge the batch PR with a merge commit; squash and
   rebase merges rewrite the reviewed commits and the drafts will not show as
   merged. If the target permits only squash merges, stop and ask the user how
   to land. Then build the next batch from the new target tip, retrying deferred
   PRs. Complete when every batch is landed, stopped or reported.

8. **Close out the constituents.** Check that each landed draft now shows as
   merged, which the forge does when its head commit is reachable from the
   target. Close any that do not with a comment linking the batch PR and merge
   commit, without marking them ready. Delete head branches only when the
   project's convention or the user says to. Complete when every landed draft
   is merged or closed with a link.

## Grouping

Fewer batches save more CI; smaller batches make failures cheaper to isolate
and keep one risky change from blocking safe ones. Balance the two.

Start from the risky paths the project lists in its adapter, or in the forge's
code-owner file when the adapter names none. Read the list at the target tip,
not from any PR, so a PR that edits the list cannot lower its own tier. A PR that touches one is elevated
risk whatever its description says. Your reading of the diff can raise a PR's
risk but never lower it below that list. The list was written before the PR
existed; a description is the author's own account.

- **Low risk**: documentation, copy, ordinary tests, and isolated UI or feature
  code touching no shared module. Put them together in one batch.
- **Elevated risk**: files that decide what passes, such as acceptance tests,
  check scripts and agent hooks or settings; database migrations,
  authentication and permissions, security, dependency or lockfile changes, CI or build configuration,
  environment configuration, and shared core modules or public interfaces.
  Each goes in a small batch with low-risk PRs that do not touch the same
  area, or alone when its failure would be hard to separate from others. Two
  elevated-risk PRs never share a batch.
- **Overlap**: PRs that change the same files or module can merge cleanly and
  still break together. Keep them in one batch only when both are low risk;
  otherwise separate them.
- **Size**: cap a batch at about eight PRs, or fewer when the project's CI is
  slow or flaky, so a failure can be found locally in a few rebuilds.
- **Order**: land the largest low-risk batch first for the most CI saved, then
  elevated-risk batches, each built on the target as it stands.

When content is unclear from the diff and description, treat the PR as
elevated risk. Run `bwh-pr-review` on a batch PR before landing it when its
constituents overlap in an elevated-risk area. Its evidence-reuse rule covers
batches built from separately reviewed changes.

## Authority

The user saying "batch PRs" authorises, for eligible drafts against the
integration branch: creating and pushing batch branches, opening batch PRs,
merging them once the target's gates pass, and commenting on and closing the
drafts they landed. Proceed without a separate plan confirmation. It does not
authorise pushing to constituent branches, changing their draft state,
resolving conflicts, approving PRs, bypassing branch protection,
force-pushing, changing CI configuration, promoting the integration branch to
production or deleting branches without that convention or instruction. Stop
and ask before any of those.

## Reduced capability

- Without forge access, build and check the batches locally and hand off each
  branch, its SHAs and PR body for the user to push.
- If review verdicts cannot be read from the forge or the project, ask the
  user which drafts are reviewed rather than treating any as eligible.
- If the project has no required local checks, say so and rely on CI, but
  still verify that each merge applied cleanly.

## Output

Return each batch with its PR link, merge commit, constituents and risk
reason; CI runs used against the one-per-PR alternative; drafts excluded,
dropped or deferred, with reasons and the thread action each needs; and any
batch stopped with its cause.
