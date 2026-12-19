---
name: bwh-development
description: Implement authorised scoped requests or approved planned tasks with focused changes, project validation, and independent review. Use for requested fixes, features, and implementation work.
---

# Development

Apply the shared contracts in `../../contracts/autonomy.md`, `../../contracts/collaboration.md`, `../../contracts/completion.md`, `../../contracts/context-loading.md`, `../../contracts/handoff.md`, [model routing](../../contracts/model-routing.md), and `../../contracts/states.md`, plus the consuming project's adapter.

This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.

## Goal

Complete the requested change while preserving project scope, security, source-of-truth rules, and any approved specification that governs the work.

## Authority and planning

A clear request with defined scope authorises local implementation. Bounded scope does not mean a small change. A substantial settled feature can use an internal implementation sequence or task list, and delegation within project rules, without a written spec, PRD, progress log, state transition, or new human approval prerequisite.

Use the formal planning path when explicitly requested, required by applicable project policy, or needed to resolve consequential product decisions. Multiple independently verifiable delivery chunks alone do not require it. For the formal path, confirm human approval of the governing spec and any project-required readiness artifacts before implementation. Update the project's plan or PRD from the approved task outline when its planning rules require it, checking active, backlog, and completed work for duplicates. Preserve existing approved specs and non-goals in either path. Stop on missing required approval; do not infer approval from a draft being complete.

## Workflow

1. Read the request, project adapter, relevant instructions, and authoritative context. Establish the intended behaviour, acceptance criteria, validation requirements, and allowed actions. Use the project's planning rules to select a task when working from a plan.
2. Resolve routine technical choices from evidence. Ask only for missing consequential decisions, and continue unaffected work while waiting.
3. When the change alters user-visible behaviour, write acceptance tests before changing the code. A small fix can use a focused test instead and list it in the handoff. Test from the outside the way a user would, with end-to-end, property, or differential tests where they fit, because unit tests can all pass while the feature is broken. Focus on what could look fine and still be wrong, keep the set small enough to read, and show which tests fail today and why. Reviewing these tests is shorter than reviewing the whole change, so when the project's acceptance policy requires it, or when the human is in the session and the change is substantial or crosses a boundary named below, show the tests and wait for their review before implementing. In an unattended session, continue and list the tests first in the handoff. Once the tests are reviewed or listed, do not edit those tests to make the change pass; if one looks wrong, stop and report it.
4. Implement the smallest complete change. Add or update focused tests when needed to verify the changed behaviour; preserve every project-required check. When the project has a verify skill, follow it for the changed path.
5. Run required validation, including real schema, access-control, rollout, or recovery checks for affected risks. Resolve failures that are in scope. Mocked evidence does not prove a live boundary is safe.
6. Record material decisions and validation proportionally. Update existing planning or progress artifacts when required by project policy or the chosen formal workflow. Commit and publish only with authority from the session or a standing project grant under the [autonomy contract](../../contracts/autonomy.md).
7. Hand the result to a fresh independent reviewer using `bwh-agent-review`. In the handoff, map each acceptance criterion, and each test a task outline names, to the specific test, check, or observation that proves it. Mark any with only indirect evidence or none; aggregate pass counts do not prove a specific criterion. One independent review is enough for bounded work. Reuse adequate review evidence for unchanged inputs, including in a later `bwh-pr-review`; additional review should cover a different risk, changed work, or an explicit project requirement.
8. Fix the findings that hold up. For each one you do not fix, give the reason in the handoff or record it under the deferred-findings guidance. Re-review covers only the fixes, following the rounds rule in the shared review criteria.

When fixing a review or human-testing finding, read [references/fixing-findings.md](references/fixing-findings.md) before changing code.

Use stronger reasoning or additional review when the task crosses architecture, tenancy, permissions, security, migration, rollout, or recovery boundaries, or when validation repeatedly fails.

## Stop conditions

Stop on a material blocker, failed required validation that cannot be safely resolved in scope, missing authority for an external or destructive action, or material scope expansion. Report the blocker and do not start another planned task. Do not manufacture planning artifacts to resolve a gate that does not apply to bounded work.

## Handoff

Lead with what changed and why. Include required validation results with their output and limits, how to revert the change, material assumptions or blockers, relevant files or existing artifacts, commit status when relevant, and the `bwh-agent-review` handoff. Keep the format proportional to the change.

After review, follow the project's acceptance policy. Human output testing is conditional on that policy, consequential residual risk, or a decision only the human can judge. When required checks and review pass and no required work remains, bounded work can finish. Do not automatically archive it or start a retrospective.
