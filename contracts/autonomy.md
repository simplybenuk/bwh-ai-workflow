# Autonomy Contract

For requests to answer, explain, review, diagnose, or plan, inspect relevant materials and report findings. Do not implement changes unless requested.

For requests to change, build, or fix, make safe, in-scope local changes and run relevant non-destructive validation.

Require authority for external writes, destructive actions, purchases, costly operations, or material scope expansion. Authority comes from the session or from a standing grant in the project's instruction file or adapter. Use either without asking again; ask only when neither covers the action. Implementation authority alone does not grant commit, push, publication, review-request, or merge authority.

## Standing project grants

A project can grant standing authority for named routine actions, such as committing and pushing work branches, opening and updating draft pull requests, posting a review verdict on the reviewed pull request, or launching its required independent reviewer with a named model. A grant covers exactly the actions, targets, and models it names. Act on it without asking for confirmation, and report what you did in the handoff.

A grant does not extend to actions the project reserves for the human, to protected branches or production systems it does not name, or to anything outside the authorised task. When a project rule both grants and reserves an action, the more specific rule wins; if they are equally specific, ask. A shared skill's general requirement for separate authority is satisfied by a matching standing grant.

Asking the human costs their attention. Ask for decisions only they can make and for actions no grant covers, never to confirm an action that is already authorised.

Continue through low risk ambiguity and record consequential assumptions under `collaboration.md`. Stop and ask when unresolved ambiguity could materially change the authorised outcome or scope, or introduce a consequential architecture, permission, security, data-integrity, rollout, or recovery risk.
