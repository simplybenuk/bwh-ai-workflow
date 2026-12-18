# Enforcement layer for Claude Code

Read this when adopting the toolkit for Claude Code and the user accepts the optional enforcement layer. Instructions are advisory: a long session can lose them when it compacts, and cloud threads in Claude Code Projects do not load the repository's `.claude/settings.json`. This layer makes the rules that must hold run as checks.

Check each setting against the installed Claude Code version and its documentation. Where they disagree with this file, follow the documentation and tell the user.

## Look first

Before proposing anything, report in one short table what the project already has, what is missing, and what does not apply:

- the project agent instruction file, skills, and hooks;
- `.claude/settings.json` (deny rules and hooks);
- how tests and CI run, and whether a `scripts/check.sh` or equivalent exists;
- a verify skill;
- `.github/CODEOWNERS` and the default branch's protection rules, read-only through `gh`.

Leave `~/.claude.json` and `.env` files closed. For `~/.claude/settings.json` and `.claude/settings.local.json`, list keys and count rules with `jq` rather than printing them, because they can hold secrets.

Ask what the repository cannot tell you, one question at a time with your best guess: what here cannot be undone, which paths are risky, who reviews, whether a merge or a PR comment can start a deploy, and whether the project uses `bwh-batch-merge`. Then propose what to add and what to skip. A small setup the user understands beats a complete one.

## What goes in the repository

Work on a new branch after confirming there are no uncommitted changes. For each item, say in two sentences what it protects against, show the diff, and commit only once the user agrees.

1. **`scripts/check.sh`.** Runs the checks that must pass before a PR, including acceptance tests. It runs on Ubuntu from a fresh clone, in cloud sessions and in CI, installs dependencies and starts services only when needed, runs every check, ends with a short list of what failed, and exits non-zero if anything did. It runs whenever Claude stops, so leave out anything slower than about two minutes and tell the user what was left for CI.
2. **Stop hook.** In `.claude/settings.json`:

   ```json
   {
     "hooks": {
       "Stop": [{
         "hooks": [{
           "type": "command",
           "command": "bash",
           "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]
         }]
       }]
     }
   }
   ```

   Copy this script to `.claude/hooks/on-stop.sh` as is:

   ```bash
   #!/bin/bash
   # Only do this in a cloud session; locally, hooks run outside the sandbox
   [ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
   cd "$CLAUDE_PROJECT_DIR" || exit 2
   # Checks pass, so Claude can stop
   if bash scripts/check.sh > /tmp/check.log 2>&1 < /dev/null; then
     rm -f /tmp/check.tries; exit 0
   fi
   # Still failing after three tries, so let Claude stop
   echo try >> /tmp/check.tries
   if [ "$(wc -l < /tmp/check.tries)" -gt 3 ]; then
     rm -f /tmp/check.tries
     echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'
     exit 0
   fi
   # Show Claude what failed, and send it back
   echo "scripts/check.sh failed:" >&2
   tail -n 80 /tmp/check.log | tail -c 8000 >&2
   echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." >&2
   echo "Checks failed"
   exit 2
   ```

   In a cloud session this hook sends Claude back while checks fail, so an unattended agent continues past any point where it would otherwise stop to wait for review.

   Exit 0 lets Claude stop. Exit 2 sends stderr back and Claude keeps working. Any other code is treated as a broken hook and Claude stops anyway, which is why a failing test's exit 1 must become exit 2. Keep the final `echo`: with empty stdout and a "no such file" message on stderr, Claude Code assumes the script is missing. Hooks are cancelled after ten minutes. Because the hook gives up after three tries, failing code can still get past it, so CI must run the same checks.
3. **Verify skill.** If the project has none, create one with `bwh-create-verification`.
4. **CI.** A GitHub Actions workflow that runs `scripts/check.sh` on every PR, plus the checks too slow for the hook. Do not put the job behind a condition, because a skipped job counts as passed. Give it no deploy secrets. Tell the user the job name to require.
5. **`.github/CODEOWNERS`.** List every file that decides what passes (`/.github/`, `/.claude/`, `/scripts/check.sh`, the acceptance tests, and the dependency manifests) and the risky paths. Record the risky paths in the project adapter too, so `bwh-batch-merge` and reviewers can use them.
6. **Review instructions.** A short review-instructions file such as `REVIEW.md`, written or approved by whoever owns the code. It says what failure means in this project and that such a failure is always important, requires a file and line for any claim about behaviour, skips lockfiles, generated code, and whatever CI checks, and caps style and naming findings at five. Name it in the project adapter and add it to CODEOWNERS.
7. **Deny rules, last and in one edit.** They take effect immediately and block your own later edits. In `.claude/settings.json` under `permissions.deny`:
   - `Edit` rules for the hook folder, the settings files, and `scripts/check.sh`, for example `Edit(/.claude/hooks/**)`, `Edit(/.claude/settings*.json)`, `Edit(/scripts/check.sh)`. Do not add a standing rule for the acceptance-test folder: agents write new acceptance tests there for each change. Instead, tell the user that once a change's acceptance tests are reviewed and committed, they can lock that folder with a rule such as `Edit(/tests/acceptance/**)` for the run, check `git diff` on it against that commit before merging (sandbox settings do not reach cloud sessions), and remove the rule afterwards. CODEOWNERS covers the folder permanently;
   - a `Read` rule for every ignored file that holds a secret. Find them with `git ls-files --others --ignored --exclude-standard --directory`. `Read(.env)` matches in every folder; `Read(/.env)` only at the root; `.env.production` needs its own line;
   - `Bash` rules for commands that throw away uncommitted work, publish, deploy, or delete data, for example `Bash(git * --hard*)`, `Bash(git checkout -- *)`, `Bash(git stash drop *)`, `Bash(git clean *)`, `Bash(git restore *)`.

   Add merge rules such as `Bash(gh pr merge *)` only when the project does not use `bwh-batch-merge`; that skill merges batch PRs, and branch protection is what actually stops an unwanted merge. Tell the user that `Bash` rules match command text only (`Bash(git checkout -- *)` misses `git checkout .`) and that `Read` rules do not stop a script from reading a file.

## What the user does

Do not change GitHub settings or the user's own settings files. Give the steps or the snippet instead.

- **Branch protection on the default branch, and on every branch that deploys:** require a PR, the CI job by name pinned to GitHub Actions, code-owner review (skip this when working alone and a merge does not deploy by itself), resolved conversations, and an up-to-date branch; dismiss stale approvals; apply the rules to admins and remove the user from the bypass list. Move deploy keys into a GitHub environment only the default branch can use. Test it by opening a PR with a failing test and confirming it cannot merge.
- **`~/.claude/settings.json`:**
  - prune saved allow rules that are no longer needed, because specific allow rules skip the auto-mode classifier, and `Bash(git push *)` also matches `git push --force`;
  - put trusted repositories and hosts in `autoMode.environment`, keeping `"$defaults"` in every `autoMode` list so the built-in rules stay;
  - add `Read(~/.ssh/**)` and `Read(~/.aws/**)` deny rules for keys in the home folder;
  - to keep control of pushes, add `Bash(git push *)` to `permissions.ask` here rather than in the repository, where it would make cloud sessions wait;
  - enable the sandbox with `sandbox.enabled` and `sandbox.failIfUnavailable` true, `sandbox.allowUnsandboxedCommands` and `sandbox.autoAllowBashIfSandboxed` false, and a deny entry in `sandbox.credentials.envVars` for every token in the shell. Never put the test runner in `sandbox.excludedCommands`. Skip the sandbox on native Windows; Linux and WSL2 need `bubblewrap` and `socat`.
- **Commands to run:** `/doctor prompt-audit` to find outdated instructions, `/permissions`, `/auto-mode-setup`, and `/install-github-app` for a PR reviewer.
- **Cloud threads:** they do not load the repository's deny rules or hooks, so project instructions must say what done means (`scripts/check.sh` passes and the verify skill was followed, with output), which files are off limits, and what needs asking first. CI catches the rest.

## Prove it works

In a fresh clone in a temporary directory, so no ignored files are present, run `on-stop.sh` with `CLAUDE_CODE_REMOTE=true` and `CLAUDE_PROJECT_DIR` set to that clone: once as is, then once with a test broken on purpose. Show the output and exit codes, which should be 0 and then 2, and remove `/tmp/check.tries` afterwards. Use only fake secrets and nothing that publishes, pushes, or deploys. If the machine is not Ubuntu-compatible, give the user a prompt to run this check in a cloud session instead.

## Report

Return what was added and committed, what was skipped and why, the job name to require, the steps and snippets left for the user, and what could not be checked.
