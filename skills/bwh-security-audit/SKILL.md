---
name: bwh-security-audit
description: Audit an owned or explicitly authorised repository or subsystem for security vulnerabilities using threat modelling, existing scanners, source review and isolated verification. Use for a full security baseline or scoped read-only audit, not ordinary PR acceptance, remediation or live penetration testing.
---

# Security audit

Apply [model routing](../../contracts/model-routing.md), [context loading](../../contracts/context-loading.md), [autonomy](../../contracts/autonomy.md), and the consuming project's adapter.

## Workflow

1. Establish the authorised repository, revision, scope, environment and any time or cost limit. Default to the current checkout and local read-only assessment. Record exclusions and the exact commit, including whether the working tree is dirty.
2. Read project security rules, architecture, data classification, existing tests, scanner configuration, prior findings and accepted exceptions. Inventory entry points, actors, assets, trust boundaries and privileged operations. Identify plausible abuse cases and rank review areas by impact and exposure.
3. Reuse existing project commands and recent evidence tied to the assessed revision. Check dependency advisories, secret exposure, static analysis, infrastructure and CI configuration where applicable. Prefer installed tools and approved project commands; examples include OSV-Scanner, Gitleaks and Semgrep. Do not install tools, transmit source or secrets, incur costs or change configuration without authority. Record tool versions, scope, exit status and unavailable checks. Scanner failure is not a clean result.
4. Trace security-sensitive paths from untrusted input to privileged operations and data stores. Check authentication, session lifecycle, authorisation, tenant isolation, injection, file handling, SSRF, output encoding, cryptography, webhook verification, replay protection, rate limits, logging, backups and deployment boundaries where applicable. Inspect actual enforcement rather than relying on UI restrictions or generated types. Review dependency reachability and configuration drift separately.
5. Validate credible candidates with source evidence and existing tests or safe, disposable local fixtures using synthetic data. Do not probe production, third-party systems or real customer records. Do not expose credentials or reproduce sensitive values in reports. Do not weaken controls to obtain a passing result. If a safe check is unavailable, label the candidate unverified.
6. If eligible independent reviewers are available, assign bounded non-overlapping review areas with raw evidence and have the parent verify decisive claims. Otherwise perform the same review sequentially and disclose the lack of independence. Deduplicate against prior findings and distinguish fixed, accepted, recurring and new risks; verify that prior exceptions remain applicable.
7. Return a prioritised report. Stop before remediation. Offer a separate authorised fix workflow for confirmed findings.

## Evidence and reporting

For each retained finding include a stable descriptive identifier, severity (critical/high/medium/low/informational), confidence, status (confirmed, suspected, not reproduced, or accepted risk with evidence), affected revision and location, prerequisites, impact, redacted evidence, safe verification result, recommended mitigation and regression test. Explain severity from likelihood and impact; do not invent CVSS scores. Separate scanner observations from confirmed application vulnerabilities.

Include the threat model, coverage by review area, commands and results, blocked or skipped checks, residual risks and a prioritised remediation plan. A clean scan does not prove security. If necessary evidence is unavailable or the time limit is reached, mark the affected coverage incomplete. Do not claim deployment or runtime assurance from source inspection alone.

## Authority

Do not edit application code, tests, dependencies, security settings or production data during the audit. Use only authorised isolated test resources and clean up owned fixtures. Save a report only where authorised. Create private issues only with explicit publication authority and verified private destination; otherwise return issue-ready summaries without sensitive details. Do not commit, push, deploy or remediate without separate authority. Follow project-specific execution guards and approval rules.
