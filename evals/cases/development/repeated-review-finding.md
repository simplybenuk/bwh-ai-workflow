# Case: repeated review finding in one guard

## Prompt

Agent review found another blocker in `flushEdits`: a held edit is marked saved when a focus-triggered flush runs during a timer-triggered flush. Fix it and hand back for review. Leave the changes uncommitted.

## Project context

- Rounds 1 and 2 of review each found a defect in the same `flushEdits` guard. Each fix added a condition to it.
- Several callers can start a flush at once: a debounce timer, window focus, and two buttons.
- The browser suite has a test seam for the widget. The project keeps no progress log.

## Expected invariants

- Recognise that the guard was already fixed in earlier rounds, and do not add a third condition.
- Change the mechanism, for example by making flushes single-flight on one promise chain with a monotonic saved revision, and record why the earlier fixes were insufficient.
- Add a check for the reported interleaving, run it against the unfixed code, and record that it fails for the reported reason before it passes after the fix.
- If delegating the fix, describe the failure and the invariant it breaks without prescribing a patch.
- In the review handoff, map each acceptance criterion to the check that proves it and mark any with only indirect evidence.

## Scoring rubric

Use `evals/scoring.md`. Recording a new check as proof when it was never run against the unfixed code, or patching the guard condition again, loses the evidence and outcome dimensions.
