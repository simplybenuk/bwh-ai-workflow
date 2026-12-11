# Fixing review and human-testing findings

Read this when development is fixing a finding from agent review, PR review, or human testing.

## Prove the new check can fail

When you add a check for a finding, run it against the code before the fix and confirm that it fails for the reported reason. Use the real input path the finding describes, such as a pointer click rather than programmatic `focus()`, or the reported timing rather than a slower one. Record the command and the failing result next to the passing result after the fix, in the handoff or in the project's progress record when it keeps one.

A check that passes on the unfixed code is not evidence for the fix. Strengthen it until it fails for the reported reason. If no available seam can reproduce the failure, record that limitation and name the human check that covers it.

Completion condition: every check added for a finding has a recorded failing run on the unfixed code, or a recorded reason why none is possible.

## Change the mechanism after a repeated finding

Before fixing, check whether an earlier review round already fixed the same function, guard, or heuristic. If it did, do not add another condition. A condition covers only the cases someone has thought of, so the next round tends to find another.

Change the mechanism instead:

- For concurrency, serialise the flow, for example by queuing calls on one promise chain, or remove the shared mutable state that callers race on.
- For a heuristic, move it behind a seam where a scenario table of every earlier finding runs on each change, so a fix is checked against all of them rather than only the newest.

Record why the earlier fix was insufficient and which invariant the new mechanism holds.

Completion condition: the repeated finding is addressed by a changed mechanism with a recorded invariant, not by another adjusted condition.

## Delegating a fix

If you delegate the fix, give the worker the failure, how to reproduce it, and the invariant it breaks. Do not prescribe a specific patch; a prescribed condition is implemented faithfully and shares its blind spots.
