---
name: bwh-model-selector
description: Decide whether delegating work to a subagent is worth it, then select an eligible model and reasoning effort for each delegated job. Use when planning to launch subagents or reviewers, or when asked which model should do a task. Work stays local by default; delegate only when it saves time or main context, require permission for higher-tier models, and warn when model guidance is stale.
---

# Model selector

Use this execution policy alongside the task's owning skill. It does not create a new workflow stage or change the requested deliverable. Apply [autonomy](../../contracts/autonomy.md) and the consuming project's instructions and adapter.

## Decide whether to delegate

Work locally by default. Delegation pays for itself only when it saves more time or main-context space than the handoff, coordination, and checking cost. It usually does when:

- independent reads, tests, or edits can run in parallel with separate ownership;
- a broad search or bulky reading task returns a small, citable conclusion, keeping that reading out of the main context;
- the workflow requires an independent reviewer or a fresh-context check.

It usually does not when the work is small or tightly coupled, when the next decision depends on details only the main context holds, or when you would need to redo the child's reads to trust its result. In that last case, do the work yourself. Do not split work merely to use more models.

If nothing will be delegated, stop here: no guide read, model identification, or freshness check is needed.

## Before delegation

1. Read [model guidance and host mechanics](agents/model-guide.md). Compare its review date with today's UTC date from the environment or a clock. Warn once per task when it is at least 60 days old, missing, invalid, or in the future. Include the review date, age when known, and the need to refresh it. A stale guide is advisory, not a reason to stop useful work. Do not reset the date merely because the skill ran. If the current date is unavailable, report that freshness could not be checked.
2. Identify the current agent's actual model and supported effort from session metadata. Discover the delegation tool's available models and settings. A model mentioned in a prompt, source document, or guide is not evidence of runtime availability. If identity or ranking is unknown, work locally and explain that safe lower-tier delegation could not be established.
3. For each job, choose the least costly eligible model capable of it, judged on total expected cost including context, retries, checking, and latency. Lower price alone does not establish a lower capability tier.

Proceed when each delegated job has an available model, an established lower rank, a supported effort, and a checkable result.

## Model ceiling and escalation

Autonomous children must be strictly below their immediate parent in the maintained same-family ranking. The current model at lower effort is still the same tier and is not an eligible child. Equal-tier children need an explicit user exception. Models from different families, unknown models, and models without an established ordering are incomparable. Ask before using them unless the user has already approved the exact choice or an explicit cross-family ordering.

A project's standing grant, valid under the [autonomy contract](../../contracts/autonomy.md), that names a model and a job, such as its required independent reviewer and that reviewer's fallback, is the user's approval of that exact choice at any tier, including equal-tier, cross-family, or higher-tier models. Use the effort the grant names, or the runtime default when it names none. Use it without asking. It covers only the named job; other delegation still follows the ceiling. When the named model is unavailable, use the grant's named fallback; ask only when no named choice is available.

If a higher-tier model would materially help, ask before launching it or switching the main session to it. Name the proposed model and effort, the bounded job, why the current agent and eligible children are insufficient, and the expected quality benefit and usage or latency trade-off. Use observed failures or concrete task demands. Do not invent a price estimate. Continue unaffected work while awaiting an answer; silence is not approval. Existing approval applies only to its stated scope.

A failed lower-tier run does not grant escalation authority. Prefer doing the difficult part on the main agent over repeated weak attempts; at most try one supported effort increase or another eligible lower tier when the failure suggests it would help. Any change that crosses the ceiling still needs approval, even if it may be cheaper per finished task.

## Delegation and quality

- Give each child its job, the reason it matters, relevant instructions, permitted actions, minimal source material, acceptance criteria, and a concise evidence format with file or source citations, uncertainty, and validation results. Use fresh context rather than the full conversation when supported.
- Keep dependent decisions and overlapping edits sequential. Keep consequential architecture, security, migration, and product judgments on an agent able to support them.
- Tell children to complete their bounded job themselves without further delegation unless specifically authorised. If further delegation is authorised, pass this policy, their actual model identity, and the applicable approval scope. Each parent must enforce its own ceiling.
- Check child results against their citations: spot-check the claims a decision rests on and inspect edits before integration rather than repeating the child's work. A summary or a passing child verdict does not replace the task's required checks. Retain required independent review; if no eligible reviewer can do it adequately, report the review incomplete or request a specific model exception.

## Handoff and maintenance

When delegation was used, briefly report material model choices and effort, and any fallback, permission request, or freshness warning. Record latency, tokens, retries, and outcome when available for an eval, without inventing telemetry. Routine runs need no separate selection artifact.

When asked to refresh the guide, consult current official sources and runtime availability. Update the relevant family recommendations, source links, review date, and rank evidence together. Preserve uncertain or unverified claims as such. Do not install models, change global defaults, or rewrite project instructions merely to apply this skill.
