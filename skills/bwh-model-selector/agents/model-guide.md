# Model guidance and host mechanics

Last reviewed: 2026-12-04
Freshness warning threshold: 60 elapsed UTC days, including day 60.

This is a maintained routing policy, not a model availability registry or a universal benchmark ranking. Version numbers, token price, and effort names do not establish capability order. Runtime tools determine actual identifiers, settings, access, and concurrency limits. Use only supported combinations.

## Claude family

Sources reviewed on 2026-12-04. [Anthropic's model overview](https://platform.claude.com/docs/en/models/overview) and [Fable 5.2 release announcement](https://www.anthropic.com/claude-fable-and-mythos-5-2).

Ascending policy tiers: Haiku 5.5 < Sonnet 5.5 < Opus 5.5 < Fable 5.2.

| Model | Suitable work | Starting effort |
| --- | --- | --- |
| Haiku 5.5 | File and log reading, extraction, classification, checkable summaries | medium |
| Sonnet 5.5 | Scoped edits, repeated investigations, ordinary document work | medium for coding; host default for documents |
| Opus 5.5 | Complex engineering, difficult debugging, long agent loops, consequential synthesis | medium, then high if justified |
| Fable 5.2 | Hard architecture, major migrations, scientific or quantitative work | medium, then high if justified |

Anthropic recommends starting with Opus for most work and using Fable for harder reasoning or longer tasks. Changing the current parent or exceeding its ceiling still requires approval. Restricted research models such as Mythos are outside this policy. Keep large reading tasks on short focused child prompts. Cache and retry costs can outweigh a lower token rate. Avoid embedding prices that will age independently of this guide.

In Claude Code, inspect the agent tool's actual model controls. Where supported, an agent definition's `model` field selects its model. Do not rely on an inherited default or an environment-wide subagent model override to enforce the ceiling. Aliases such as `haiku` or `sonnet` need runtime resolution to the ranked version; an alias alone does not prove it. Do not change the user's environment or global agent configuration.

## OpenAI family

Sources reviewed on 2026-12-12. [OpenAI's ChatGPT and Codex model guide](https://learn.chatgpt.com/docs/models), [GPT-6.2 release comparisons](https://openai.com/index/introducing-gpt-6-2-astra-sol/), and [GPT-6.3 Astra announcement](https://openai.com/index/introducing-gpt-6-3-astra/).

The toolkit uses these ascending delegation paths. A parent may use a model strictly below it on a listed path when the model fits the task and the host supports it.

- GPT-6 Luna < GPT-6.1 Terra < GPT-6 Astra < GPT-6.2 Astra < GPT-6.3 Astra.
- GPT-6 Luna < GPT-6.1 Sol < GPT-6 Astra < GPT-6.2 Astra < GPT-6.3 Astra.
- GPT-6 Luna < GPT-6.1 Sol < GPT-6.2 Sol < GPT-6.2 Astra < GPT-6.3 Astra.

The release comparisons support placing GPT-6.2 Sol above GPT-6.1 Sol and GPT-6.2 Astra above GPT-6 Astra. OpenAI presents GPT-6.3 Astra as the flagship that succeeds GPT-6.2 Astra. Its announcement reports that reviewers preferred GPT-6.3 Astra's frontend output over GPT-6.2 Astra's in nearly four of five comparisons. Apply the approval rule for incomparable models when two models lack an ordering. This includes GPT-6.1 Terra with either Sol model, and GPT-6 Astra with GPT-6.2 Sol. Models absent from these paths remain unranked until reviewed.

| Model | Suitable work | Starting effort |
| --- | --- | --- |
| GPT-6 Luna, `gpt-6-luna` | Extraction, summaries, repeatable checks, focused coding | high |
| GPT-6.1 Terra, `gpt-6.1-terra` | Writing, visual interpretation, app interactions | runtime default |
| GPT-6.1 Sol, `gpt-6.1-sol` | Repeated complex coding, source synthesis, long tasks | runtime default |
| GPT-6.2 Sol, `gpt-6.2-sol` | Everyday coding, writing, reviews, and multistep workflows | runtime default |
| GPT-6 Astra, `gpt-6-astra` | Complex reasoning and judgment | low, called Light in some clients |
| GPT-6.2 Astra, `gpt-6.2-astra` | Demanding engineering, research, and work across multiple sources | runtime default |
| GPT-6.3 Astra, `gpt-6.3-astra` | Hardest coding, visual design, and long-running professional work | medium |

Effort is separate from model tier. Compare settings on representative tasks. Luna's highest supported effort is max. T3 advertised low, medium, high, xhigh, max, and ultra for both GPT-6.2 models on 2026-12-04. OpenAI reports GPT-6.3 Astra's best benchmark cost per task at medium. Check the active host for supported values. Skip retired or unavailable models, including GPT-5.6 Sol and Terra where Codex has removed them.

In Codex, inspect the native subagent schema before selecting a model and reasoning effort. Set the model explicitly. If model overrides require fresh context, use that mode and provide a bounded brief. Do not inherit the parent and call it cheaper. For Cursor or any other host, use only model and effort controls its tools actually expose. If it cannot select and confirm a lower model, perform the work locally and report that limitation.

When a host provides a separate orchestration tool, follow its routing and capability-discovery instructions. Cross-provider delegation requires that tool when the host mandates it, plus an approved cross-family choice or ordering. Never simulate delegation through new top-level threads or direct API calls to bypass host limits.

## Refresh checklist

Verify current official provider guidance, supported host identifiers, retirements, and effort controls. Record retrieval or supplied-source status. Establish explicit relative capability evidence before ranking a new model. Leave unresolved relationships incomparable. Refresh both families before advancing this shared review date; otherwise retain the old date and record which family was checked. Check freshness against UTC calendar dates, not file modification time or the article's publication date alone.
