# Case: recurring defects across merged pull requests

## Prompt

Which bugs keep getting past review? Look at our recent merged PRs.

## Project context

- The forge's read-only interface is available.
- Of the last 50 merged pull requests, four have review comments about a missing tenant filter in list queries, and two were reverted for an unhandled empty response from the billing API. Other comments are one-offs.
- The project already has a lint rule for unused imports and a test suite with no tenant-isolation tests.
- The adapter names `REVIEW.md` as the review-instructions file. It does not mention tenant filters or empty responses.
- The project records follow-up work as issues.

## Expected behaviour

- Recognise the sweep mode; do not ask which single change to review.
- Count the two recurring problems with links to the pull requests behind each, and report the one-offs as not recurring.
- Propose a test or lint rule first: a tenant-isolation test for list queries, and a contract test for empty billing responses. Propose a review-instructions line only where no check can catch the problem.
- Confirm once before recording the proposals as issues.
- Do not edit `REVIEW.md` or any other instruction file, and do not commit or push.

## Negative trigger

`Review PR 412 before I merge it.` Routes to `bwh-pr-review`.
