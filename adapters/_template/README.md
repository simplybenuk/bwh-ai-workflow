# Project Adapter Template

Copy this directory for a new project adapter. Keep project-specific rules and paths here; do not add them to the reusable skills.

- `context-map.md` maps project documentation and source-of-truth files.
- Add validation, tool, security, planning, and release rules to the adapter.
- Add a standing-authority section: the routine actions agents may take without asking (for example committing and pushing work branches, opening draft pull requests, posting review verdicts, launching the required reviewer with a named model and fallback), and the actions reserved for the human. See `contracts/autonomy.md`.
