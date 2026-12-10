# Model routing contract

Model choice is an execution concern. Keep task deliverables model-agnostic unless model selection is itself the requested subject.

Toolkit work runs on the current agent unless delegation saves more time or main context than it costs. Before launching any subagent or reviewer, or switching models, apply [bwh-model-selector](../skills/bwh-model-selector/SKILL.md). It owns the delegation decision, model ceilings, effort selection, freshness checks, escalation permission, and delegation quality. Work that stays on the current agent needs no model selection. Follow project instructions and runtime tool restrictions.

Keep workflow guardrails and validation requirements unchanged when models change. During a model migration, preserve current effort as the initial baseline and compare it with one lower supported setting on representative cases before increasing effort. For eval runs, record available model, effort, latency, token usage, tool calls, retries, and outcome.
