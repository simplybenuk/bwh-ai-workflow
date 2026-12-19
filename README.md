# BWH Agent Toolkit

BWH Agent Toolkit is a portable collection of agent skills for product discovery, specification, software delivery, engineering analysis, verification, and technical writing.

The public name is `BWH Agent Toolkit`. The repository, marketplace, and package identifier remains `bwh-ai-workflow` so existing installations can update without changing identity.

## What is included

The toolkit has 32 active skills split into profiles.

`bwh-model-selector` is included in every profile. Toolkit work stays on the current agent unless delegation saves more time or main context than it costs. When a skill does delegate, the selector picks strictly lower model tiers, spot-checks results against their citations, asks before higher-tier or incomparable model choices, and warns when its dated guidance is at least 60 days old. Every toolkit skill routes delegation through this policy. Standalone tasks can use it directly; installation alone does not activate it for unrelated work outside toolkit skills.

### Workflow

- `bwh-adopt` installs or updates the toolkit in a project, and can add an optional enforcement layer of checks, hooks, CI and deny rules.
- `bwh-ask` answers repository and workflow questions without advancing work.
- `bwh-ideate` turns an early idea into a bounded discovery brief.
- `bwh-spec` creates a development-ready specification for approval.
- `bwh-refine-spec` revises a draft specification from feedback and evidence.
- `bwh-development` implements authorised requests or approved planned tasks with validation and independent review.
- `bwh-agent-review` independently reviews completed implementation.
- `bwh-pr-review` independently reviews a complete PR or branch before merge.
- `bwh-batch-merge` lands reviewed draft PRs into the integration branch in risk-grouped batches so CI runs once per batch.
- `bwh-archive-change` archives an accepted change and its evidence.
- `bwh-retro` reviews delivery and records workflow improvements, or sweeps recent merged PRs for bugs that keep getting through.

### Engineering

- `bwh-diagnose-bugs` investigates failures without silently implementing a fix.
- `bwh-blast-radius` maps the likely impact of a proposed change.
- `bwh-create-verification` creates a project `verify` skill that runs the app from a fresh clone and checks one failure case per change.
- `bwh-review-architecture` reports observed architectural costs and options.
- `bwh-security-audit` assesses repository security with threat modelling, existing scanners, source review and isolated verification.
- `bwh-prototype` builds disposable evidence for an uncertain idea.
- `bwh-ux-polish` improves UI/UX through scored design reviews and implementation rounds, stopping for human direction after each round.
- `bwh-web-performance` improves loading and interaction performance using comparable measurements and traces.
- `bwh-database-performance` improves query and workload performance while checking correctness and resource trade-offs.
- `bwh-accessibility` improves accessible journeys using automated findings and exercised interaction evidence.
- `bwh-reliability` improves failure handling and recovery using isolated fault scenarios.
- `bwh-developer-experience` improves setup, build, test, and debugging workflows through repeatable task trials.
- `bwh-api-usability` improves consumer tasks and API consistency while preserving compatibility.
- `bwh-maintainability` improves bounded change tasks using evidence of change locality and comprehension costs.
- `burn` turns expiring usage into useful project improvements, with weekly and rolling five-hour stop rules.

### Authoring

- `bwh-technical-writing` writes or edits evidence-backed technical prose.
- `bwh-documentation-usability` improves reader task success through clean-room trials and human-steered rounds.
- `bwh-grill` runs an exhaustive, evidence-first questioning session when requested.
- `bwh-write-agent-instructions` creates clear instructions for agent readers.
- `bwh-skills-audit` reviews a skill collection and recommends what to keep, change, add, or retire.

The `full` profile contains every skill. Project installs default to `workflow`. Machine-level plugin installs expose the full collection.

## Improvement rounds

The UI/UX polish skill and eight domain improvement skills use the same human-steered cadence. Round 1 assesses the baseline, suggests changes, makes one improvement pass, and reassesses with new suggestions. Each later round implements the human's steering, reassesses, and suggests again. Every round stops for human input. On invocation, the agent resolves the target and asks for the number of reviewers and their agents/models unless already supplied.

The domain skills follow [the improvement-rounds contract](contracts/improvement-rounds.md). Reports separate measurements in native units, target/budget results, and individual reviewer judgments. Performance work reports timings and variation; accessibility and reliability work reports exercised scenarios and coverage; usability and maintainability work treats counts and timings as evidence with explicit limits. None converts those indicators into an invented objective quality score. Comparable fixtures, raw evidence, correctness checks, and disclosure of inconclusive results matter more than raising a score.

These skills apply when iterative improvement is requested. Ordinary fixes, read-only audits, documentation edits, and architecture surveys keep their existing workflows. Publication still requires its own authority.

## Default delivery

For a clear change with defined scope, start with the request, implement it, run the
project's required checks, and get a fresh independent review. Follow the
project's acceptance policy. A project can use automated acceptance; human
output testing is required when its rules, consequential residual risk, or
human judgment require it.

Bounded scope can include a substantial feature. The agent can choose an
internal implementation sequence, keep a task list, and delegate within project
rules without adding a formal spec or approval gate for multiple delivery chunks.
This path needs no mandatory spec, PRD, state transition, progress log, archive,
or retrospective. Record consequential decisions proportionally,
using existing project artifacts when needed. Keep handoffs concise without
fixed headings unless a project format or actual consumer requires them.

Use the formal specification path when explicitly requested, required by
applicable project policy, or needed to settle consequential unresolved product
decisions. Respect existing approved specs and non-goals in either path.
The formal path preserves persisted specifications,
human approval, required planning artifacts, and validation. Archive accepted
documentation or run a retrospective only when explicitly requested.

When a change alters user-visible behaviour, the agent writes outside-in
acceptance tests before the code and does not edit them to pass. Review reads
the project's rules from the base revision, so a change cannot weaken the
rules it is judged by. It reports at most five style findings, and after two
fix rounds that still turn up new blocking defects it stops for the human.

Instructions are advisory: a long session can lose them, and some hosts' cloud
threads do not load project settings. Rules that must hold belong in checks
that run anyway. `bwh-adopt` offers an optional enforcement layer for hosts
that have one: a check script, a stop hook, CI, code owners, review
instructions and deny rules, plus the branch-protection and personal-settings
steps for you to apply.

Projects remain authoritative for schemas, domain rules, validation, acceptance,
and release policy. Implementation authority alone does not grant commit,
push, publication, review-request, or merge authority. A project can grant
standing authority for named routine actions and approved reviewer models in
its instruction file or adapter, so agents act on them without asking; see
`contracts/autonomy.md`.

## Hosts

The skill behavior is agent agnostic. Only package metadata, project paths, and invocation syntax vary by host.

| Host | Project agent home | Instruction file | Invocation |
| --- | --- | --- | --- |
| Codex | `.agents/` | `AGENTS.md` | `$bwh-<skill>` |
| Claude Code | `.claude/` | `CLAUDE.md` | `/bwh-<skill>` |
| Cursor | `.cursor/` | `AGENTS.md` or a user-selected project rule | `/bwh-<skill>` |

Codex, Claude Code, and Cursor manifests ship from the same repository. Their validation status remains `pending` until the representative live-host checks in `docs/testing/bwh-agent-toolkit-expansion.md` pass.

## Install on a machine

### Codex

Add this repository as a marketplace, then install the plugin.

```bash
codex plugin marketplace add simplybenuk/bwh-ai-workflow
codex plugin add bwh-ai-workflow@bwh-ai-workflow
```

For development from a local checkout, use its path instead.

```bash
codex plugin marketplace add /path/to/bwh-ai-workflow
codex plugin add bwh-ai-workflow@bwh-ai-workflow
```

### Claude Code

```bash
claude plugin marketplace add simplybenuk/bwh-ai-workflow
claude plugin install bwh-ai-workflow@bwh-ai-workflow
```

### Cursor

Install the repository through Cursor's plugin interface using the package identifier `bwh-ai-workflow`. The Cursor manifest is `.cursor-plugin/plugin.json`.

Restart or begin a new agent session after installation so the host reloads its skill catalog.

## Install in a project

Use `scripts/install.py` from a clean checkout pinned to a commit. Choose the target host and profile explicitly.

```bash
python3 scripts/install.py \
  --source /path/to/bwh-ai-workflow \
  --target /path/to/project \
  --host codex \
  --profile full \
  --dry-run

python3 scripts/install.py \
  --source /path/to/bwh-ai-workflow \
  --target /path/to/project \
  --host codex \
  --profile full
```

Accepted installer host values are `codex`, `claude-code`, and `cursor`. Their live validation status remains pending. Supported profiles are `workflow`, `engineering`, `authoring`, and `full`.

The installer copies exact blobs from the selected Git revision. It rejects dirty source checkouts, tracked symlinks, unsafe lock paths, unresolved skill references, and local changes to managed files. Writes use exclusive temporary files and atomic replacement. Tracked `0644` and `0755` modes are preserved.

## Locks, updates, and recovery

Each project install writes `<agent-home>/bwh-ai-workflow.lock` in version 2 JSON format. The lock records the source, commit, host, profile, installed skills and contracts, and a digest for every managed file.

Run the installer with `--dry-run` before an update. It preserves project instructions, adapters, context maps, unrelated files, and locally edited managed files. Profile changes remove only files whose current digest still matches the previous lock.

Version 1 workflow locks migrate to version 2. Commit SHAs and tags are accepted for the recorded old revision. If validation fails inside the install transaction, the installer restores touched files and keeps the previous lock. External project checks happen after installation. If they fail, reinstall the previous revision and profile recorded before the update.

## Repository layout

```text
skills/                  portable skill instructions and references
contracts/               shared autonomy, completion, review, and host rules
catalog.json             profiles, dependencies, status, and provenance
scripts/                 installer and validators
tests/                   installer and metadata regression tests
evals/cases/toolkit/     behavior and routing cases
evals/results/           scored policy evaluation records
templates/               project adapter and context templates
docs/                    discovery, specification, delivery, and test records
```

Projects remain authoritative for their own rules, schemas, source-of-truth files, validation commands, security policy, and release process.

## Review before merge

Use `bwh-pr-review` for a local review of code, documentation or a release PR. It requires a fresh reviewer separate from the implementer and binds its findings and verdict to exact base, head and merge-base commits. Changed revisions require renewed review; missing independence or necessary evidence returns `REVIEW INCOMPLETE`.

The skill works without a specification or PRD. `bwh-agent-review` reviews delivered work against the request or governing approved spec and follows project acceptance policy. Both use the shared review criteria in `contracts/review.md`.

Design, development and review use a proportionate approach to risks. Credible low-priority findings can be recorded in the consuming project's existing deferred-findings log, or in `docs/deferred-findings.md` when no convention exists. Entries explain the evidence, reason for deferral and when to revisit. Serious concerns and required checks still follow project gates; unsupported speculation does not need a log entry or an automatic GitHub issue.

Projects can require the independent local review and make hosted review optional in their own release policy. Installing the skill does not change an existing hosted-review requirement, CI, acceptance or publication permissions.

## Validate a checkout

```bash
python3 -m unittest discover -s tests -q
python3 scripts/validate_catalog.py
python3 scripts/validate_skills.py
python3 scripts/validate_package.py
git diff --check
```

The repository includes case matrices and scored policy evaluations. Those records do not replace live checks in Codex, Claude Code, and Cursor.

## Provenance and privacy

`catalog.json` records the exact upstream repository, revision, licence, source paths, and BWH adaptations for every derived skill. `THIRD_PARTY_NOTICES.md` contains the upstream notices.

The toolkit does not require transcript collection. `bwh-skills-audit` defaults to repository and catalog evidence. Any usage analysis must be explicitly authorized, read-only, aggregate-only, and stripped of secrets and private content.

## Licence

BWH Agent Toolkit is released under the MIT Licence. See `LICENSE` and `THIRD_PARTY_NOTICES.md`.
