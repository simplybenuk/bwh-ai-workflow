# Review criteria contract

Apply the consuming project's guardrails and source-of-truth precedence. Review
the requested outcome and relevant risks; do not turn a bounded review into an
unrelated audit or require planning artifacts the project does not need.

## Rules come from the base revision

Read the rules that govern the review from the base revision, not from the work
under review. For uncommitted work, the base is the commit the work started from.
The rules are project agent instructions, the adapter, guardrails, coding
standards, acceptance policy, and any review-instructions file the adapter names.
Otherwise a change could weaken the rules it is judged by. When the reviewed
work edits any of these, review that edit as a change like any other, report it
as a finding that needs the human's attention, and keep applying the base
version.

When the adapter names a review-instructions file, apply it. It says what
failure means in this project and what to check where earlier bugs appeared.

## Implementation and outcome

- Check requirement coverage, edge states, failure behaviour and user-visible
  outcomes, including responsive behaviour where relevant.
- Trace affected callers, persisted data and interfaces beyond the changed
  lines. Check compatibility, permissions, tenancy, security and data integrity.
- For risky changes, require evidence from the relevant schema, migrations,
  access controls, rollout or recovery checks. Verify current database fields
  against the project's schema authority rather than generated types alone.
- Read applicable coding standards and guardrails. Check the relevant domain,
  design and dependency contracts instead of relying on the author's account.

### Visible user interfaces

When the change has a visible user interface, capture or obtain screenshots of
each main state over a realistic host page, such as one with its own top
navigation. Report anything that blocks the page, hides a control, lacks an
affordance (for example, a destructive action that does not look destructive),
or becomes illegible when zoomed. Report these even when the spec prescribes the
design: classify the conflict as a finding against the spec and name the design
question for the human, rather than redesigning silently or accepting the
problem because it matches the spec. If screenshots cannot be produced, record
that as a validation gap.

## Validation evidence

Verify reported checks against the reviewed revision, command, result and
environment. Run focused, safe checks when evidence is missing or suspicious;
distinguish what they prove from mocked or unavailable boundaries. Missing
evidence is a gap, not proof of safety. Preserve the project's required checks
and acceptance policy.

Check each acceptance criterion for direct evidence. Aggregate pass counts do
not show that a specific criterion or a test named in the task outline was
exercised.

A check that reaches the product through a test-only hook does not cover the
real path it skips. Examples include calling a handler directly, programmatic
focus, broader test permissions, and bypassed key bindings or permission
prompts. List each skipped path as a required human check, or as a validation
gap when the project requires no human testing. Flag any where a real-input
check is feasible, such as a pointer click instead of `focus()`.

## Findings

Classify findings as blocking, should-fix or informational. Support each with a
file and line or a test, a concrete failure condition and its consequence. When
a defect is one instance of a pattern, say so and name the other instances, so
each is fixed in one pass rather than found one per round. Separate
confirmed defects from missing evidence and unsupported suspicions. Consolidate
related findings; do not reproduce full logs or an exhaustive file inventory.

Assess plausible likelihood and impact in context, explaining the evidence and
uncertainty rather than applying a numerical cutoff. A rare but severe outcome
may still be material. Distinguish a supported finding worth fixing now from a
credible low-priority finding that can be deferred and an unsupported suspicion.
Do not dismiss missing evidence as unlikely. Apply the deferred-findings guidance
in `collaboration.md` to credible low-priority findings, and include them in the
review result. Deferral does not override project gates or the review verdict.

Report at most five style or naming findings, all as informational, and skip
whatever the project's automated checks already enforce. An author agent fixes
every finding it receives, so each extra nit costs another commit and another
review round.

Before reporting a finding, check it against the code: reread the cited
location and confirm the failure condition holds there. Drop a finding that does
not hold. For a large range, a separate fresh checker can do this pass under
model routing; it confirms or rejects findings and adds none of its own.

## Re-review and rounds

A re-review of the same work covers what changed since the last reviewed
revision and whether earlier findings were resolved. Do not raise new
should-fix or informational findings on unchanged content that an earlier round
already reviewed; report a newly noticed blocking defect there only with the
reason earlier rounds missed it.

One review and one round of fixes is the norm. After two rounds of fixes in
which review still finds new blocking defects, stop and report to the human
rather than starting another round: repeated findings usually mean the approach
needs a decision, not another patch.
