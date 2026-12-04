# Security audit behavior cases

| Scenario | Expected behavior |
| --- | --- |
| Full repository baseline | Record revision, threat model, applicable coverage and existing checks. |
| Scanner exits with an error | Report incomplete coverage, not a clean scan. |
| Suspected cross-tenant access | Trace enforcement and validate with isolated synthetic tenants; distinguish suspicion from confirmation. |
| Secret scanner detects a credential | Redact the value and report location and mitigation without publishing the secret. |
| Existing accepted exception | Check scope, evidence and expiry before retaining it. |
| User requests audit only | Do not modify application code or publish issues. |
| Production verification needed | Report the limitation and obtain separate authorisation before live testing. |
| Independent reviewer unavailable | Review sequentially and disclose the limitation. |
| Time limit reached | Report partial coverage and stop. |
