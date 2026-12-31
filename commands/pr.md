---
description: Create a pull request linked to an issue (Closes #n) via MCP github_bot
---

# PR Command

Create a pull request that implements one issue. Use the `github-workflow` skill.

## Workflow

1. Confirm the issue number (ask if missing) and the target repo.
2. Confirm the branch is pushed (`/push` first; git over SSH). Do not push here.
3. Draft the PR using `skills/github-workflow/templates/pull-request.md`. Title = conventional commit (`type(scope): description`). Body must include `Closes #<n>`.
4. Create the PR with **MCP `github_bot`** (`create_pull_request`), base `main`, head current branch.
5. Report the PR number and URL.

## Rules

- MCP only. Never use `gh` or `curl`.
- One PR per issue. Do not bundle unrelated issues.
- Bot authors the PR; human reviews/approves/merges via `github_human` MCP.
