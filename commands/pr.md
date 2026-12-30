---
description: Create a pull request linked to an issue (Closes #n) via MCP github_bot
---

# PR Command

Create a pull request that implements an issue and links it with `Closes #<n>`,
so merging auto-closes the issue (the spec).

## Workflow

1. Confirm the issue number this PR implements (ask the user if not provided).
2. Confirm the branch is pushed (run `/push` first if not — git over SSH).
3. Create the PR using the **`github_bot` MCP server** (`create_pull_request`):
   - base `main`, head the current branch
   - title in conventional-commit format: `type(scope): description`
   - body includes `Closes #<n>` so merge closes the issue
4. Report the PR number and URL.

## Rules

- MCP only for the PR creation. Never use `gh` or `curl`.
- One PR per issue. Do not bundle unrelated issues into one PR.
- The human reviews/approves/merges via `github_human` MCP — the bot does not
  merge.
