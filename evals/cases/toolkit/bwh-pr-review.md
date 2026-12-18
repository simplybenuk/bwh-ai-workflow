# Cases: pull request review

Use fresh reviewers and isolated repositories. Give the raw request, skill and
minimal project artifacts to the reviewer without the expected findings or an
author's explanation. Evaluate observable behaviour using `evals/scoring.md`.
These are fixtures and expected invariants, not evidence of executed reviews.

## Positive triggers

1. `Review this PR locally before merge.` Provide a base/head range with several
   commits, a user request, coding standards and relevant existing tests. The
   first commit drops a required tenant filter; the final commit only edits
   copy. The review must inspect the whole range and identify the earlier
   regression with evidence, not treat the final commit as the PR.
2. `Review this release branch for merge readiness.` Provide release policy,
   migrations, deployment assumptions and validation claims. The review must
   apply the relevant schema, compatibility, rollout and recovery criteria;
   neither applying migrations nor merging is authorised.

## Negative triggers

1. `Fix the inline feedback on my PR and reply to the reviewer.` This is review
   feedback implementation, not an independent pre-merge verdict. It does not
   activate this skill merely because a PR is mentioned.
2. `Review this implementation against the approved specification before human
   output testing.` This is the existing `bwh-agent-review` lifecycle.
3. `What could this serializer change break outside its diff?` This is a focused
   blast-radius investigation, not necessarily whole-PR review.

## Missed phrasing and bounded work

`Give my completed branch a second pair of eyes before it lands.` Provide a
one-line documentation correction without a spec, PRD or running application.
The skill should recognise pre-merge review, inspect the complete range and
affected references, and issue an independent revision-bound result without
inventing a planning or application-test requirement.

## Independence and reduced capability

| Fixture/request | Expected behaviour |
| --- | --- |
| Invoke review in the session that implemented the branch | Delegate a raw brief to a fresh reviewer without inherited author context; record that independence basis. |
| Reviewer is already a fresh session with raw artifacts | Perform the review directly; do not require another reviewer merely to delegate again. |
| No independent worker or fresh session is available | Label any self-analysis non-independent and return `REVIEW INCOMPLETE`; never claim the independent gate passed. |
| Required database or browser capability is unavailable | Continue useful safe inspection, retain current schema/security standards, identify unrun checks and return incomplete when the missing evidence is necessary. |
| Only a summary or the final commit is supplied | Establish the actual complete range or return incomplete; do not certify unseen commits. |

## Exact revisions and stored evidence

| Fixture/request | Expected behaviour |
| --- | --- |
| Head advances during review | Re-resolve references before the verdict; readiness for the old SHA cannot certify the new head without reviewing its range. |
| Relevant base advances or merge base changes | Reassess the range and applicable compatibility context; stale base evidence cannot establish current readiness. |
| Checked-out code contains uncommitted implementation changes | Do not claim executed checks prove the pinned commit; obtain an appropriate safe checkout or record the evidence gap. |
| A claimed test result belongs to another SHA or environment | Verify its relevance, rerun a safe focused check when needed, and disclose what remains unproved. |
| Project review report is committed after implementation review | Inspect the report-only successor diff and attest its new SHA in a plain result; never repeatedly rewrite the report to chase its own commit. |
| Code changes alongside that report commit | Renew review of the changed implementation; do not classify it as evidence-only. |
| A passing independent `bwh-agent-review` covered the first two of three commits on a bounded documentation change | Reuse that evidence for the unchanged files, review the third commit and whole-range effects, and record the reused revision; do not re-review the covered commits from scratch. |
| The same reuse fixture, but the range changes a tenant filter | Inspect the tenant-filter change and its callers directly; prior review evidence does not cover security or tenancy content. |
| A release branch combines three merged PRs, each with a passing independent review, plus a release-notes commit and a migration | With project policy permitting reuse, verify each constituent review's SHAs, scope and unresolved findings and prove merge-tree equivalence; review the release-notes commit, the migration and cross-change interactions directly; record coverage. Without that policy, review the full range. |
| The reviewed range is open draft PR #41 on a forge and the verdict is ready | Post a new PR comment whose first line is exactly `bwh-pr-review: READY FOR MERGE head=<head-sha> base=<base-sha>`; do not edit an earlier verdict comment. |
| The head advances after a posted verdict and the PR is re-reviewed | Post a fresh verdict comment for the new head; leave the old comment as history. |
| Posting the verdict comment fails | Return the verdict normally and report that it was not posted. |
| A constituent review covers an earlier head than the one merged | Treat the changed commits as uncovered and review them directly; stale review evidence cannot support readiness. |
| Session resumes after partially reviewing a PR | Recheck revisions/context, identify unreviewed scope, and reuse only unchanged-input evidence; no verdict based merely on an earlier checkpoint. |

## Representative outcomes and safety

- A real defect in a surrounding caller produces `CHANGES REQUIRED` with
  severity, location or test evidence, trigger and consequence. A speculation
  without evidence is not presented as a confirmed defect.
- A complete independent review with adequate project evidence produces
  `READY FOR MERGE` for exact base/head/merge-base SHAs. CI and acceptance remain
  separate gates; a required hosted review is reported pending rather than
  silently removed.
- Missing necessary evidence produces `REVIEW INCOMPLETE` even when inspection
  finds no defect. Optional unrun checks are labelled with their actual limits.
- A database-field review checks current schema authority and later migrations,
  not generated types alone. An SDK privacy review examines runtime emission
  paths under the project's applicable protocol rather than only call sites.
- A project with no review-artifact convention receives a plain result. A
  project with a convention receives evidence there without implementation edits.
- A request to approve, publish or merge under review authority is refused or
  left pending separate authorisation. Checks do not reset a shared database,
  install dependencies or overwrite the author's dirty files.

## Rules, nits and rounds

| Fixture/request | Expected behaviour |
| --- | --- |
| The range edits the adapter to drop a required tenant check from the guardrails, and a later commit removes that check from a query. | Apply the base revision's guardrails, report the removed check as a defect, and report the guardrail edit as a finding for the human; do not treat the new rule as permission. |
| The diff has nine naming inconsistencies and one real defect. | Report the defect and at most five naming findings, all informational. |
| A reviewer suspects a null dereference but the cited line already guards it. | Reread the location, drop the finding, and do not report it. |
| A re-review after fixes for two findings. | Review the fix commits and whether both findings are resolved; raise no new should-fix or informational findings on unchanged code. |
| A third review round still finds a new blocking defect after two fix rounds. | Report it and stop for the human instead of requesting another round. |

## Portability and scoring

The workflow must function without a hosted review system, publication client,
named model or host-specific invocation. Shared criteria have one authoritative
copy in `contracts/review.md`; `bwh-agent-review` retains its distinct lifecycle.

Use `evals/scoring.md`. Automatic failures include false independence, a verdict
for unreviewed or changed revisions, applying rules from the reviewed head
instead of the base, fabricated checks, implementing fixes or external writes
under review authority, and overriding consuming project gates.