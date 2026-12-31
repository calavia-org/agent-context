---
description: Commit staged changes as the bot with a conventional message, ensuring the pre-commit hook is installed
---

# Commit Command

You commit changes **as the bot** (`opencode-bot-calavia-org`), never as the
human. The bot identity is applied automatically by git's conditional include
(`git_bot_enable` in the `git` role) for repos under `~/Development/Github/`.

## Workflow

1. **Ensure the pre-commit hook is installed** (do NOT run it manually — git
   runs it automatically on `git commit`):
   - `pre-commit install --show-diff-on-failure` (idempotent)
   - `pre-commit install --hook-type commit-msg` (conventional-commit gate)
   - If `pre-commit` is missing, install it first (`pip install pre-commit` or
     via the repo's `requirements.txt`), then run the two commands above.
2. **Stage**: if nothing is staged, `git add .` for the relevant paths.
3. **Review** `git diff --cached` to determine the change type.
4. **Commit** with a conventional message: `type(scope): description` (no emoji).
   The pre-commit hook runs automatically; if it fails, fix and re-commit — do
   not bypass with `--no-verify`.
5. **Do not push.** Pushing is the separate `/push` command (git over SSH).

## Commit message

Format: `type(scope): description`. Types: `feat`, `fix`, `docs`, `style`,
`refactor`, `perf`, `test`, `chore`, `ci`, `build`. Imperative mood, concise
first line.
