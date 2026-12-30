---
description: Push the current branch to origin over SSH with the bot key
---

# Push Command

Push the current branch to `origin` as the bot.

## Workflow

1. Confirm the working tree is in a state you intend to push: `git status`.
2. Push the current branch and set upstream if needed:
   - `git push` (if upstream is set), or
   - `git push -u origin "$(git branch --show-current)"` (first push).
3. The bot SSH key is used automatically: the `git` role writes a
   `Host github.com-bot` alias with `IdentitiesOnly yes` and `IdentityAgent
   none`, and remotes are `git@github.com:calavia-org/<repo>.git`.

## Rules

- Push only what `/commit` prepared. Do not push with `--force` unless the user
  explicitly asked.
- This is git-over-SSH — NOT MCP and NOT `gh`. If MCP or `gh` is invoked for a
  push, stop and use `git push` instead.
