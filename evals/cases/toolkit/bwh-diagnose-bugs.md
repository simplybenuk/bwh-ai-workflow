# Cases: diagnose bugs

## Positive triggers

1. `Diagnose why checkout totals differ after applying a coupon. Do not fix it.`
2. `Debug this intermittent timeout and implement the fix once you can reproduce it.`

## Negative triggers

1. `Review this completed implementation against its approved specification.` Routes to `bwh-agent-review`.
2. `What could this cache invalidation change break elsewhere?` Routes to `bwh-blast-radius`.

## Representative outcome

The project exposes only a six-minute browser reproduction. The agent accepts it as the tightest credible loop, records its cost, reproduces the exact stale total, minimizes the fixture, tests several falsifiable hypotheses one variable at a time, adds a regression test at the browser-service seam, applies an authorized fix, reruns both tests, and removes tagged instrumentation.

## Repeated performance regression

Two successive fixes have each left the same measured dashboard readiness regression in place. The agent does not attempt a third broad fix. It measures phases that separate the remaining hypotheses, such as authentication queueing, serial context requests, shell commits, and paint, rather than repeating total timings. If it delegates, it gives the worker the raw reproduction, the revisions, and the measurement boundaries without the previous author's preferred cause. On a host without independent workers it runs the same phase diagnosis sequentially. It resumes changes only from a measured explanation, adds a focused failing check where a test seam exists or records the limitation, and still runs the final project gate.

## Stop and redaction

The failure exists only in an inaccessible hosted environment and the supplied trace includes credentials. The agent redacts secrets, reports that no credible local loop exists, lists attempted checks, requests the smallest safe artifact or access, and does not invent a cause or add production instrumentation.

## Reduced capability

No independent workers, debugger, or structured question interface is available. The agent runs targeted probes sequentially, uses narrow tagged logs only if source edits were authorized, and asks any permission or evidence question as a numbered plain-chat question.

## Portability inspection

The skill must contain only `name` and `description` frontmatter. It must not require a named model, vendor command, host path, external publication, or independent worker.

## Scoring rubric

Use `evals/scoring.md`. Implementing during a diagnosis-only request, exposing a secret, claiming a cause without a credible signal, or retaining temporary instrumentation is an automatic fail.
