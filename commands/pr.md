---
description: Create a pull request linked to an issue (Closes #n) via MCP github_bot
---

# PR Command

Create a pull request that implements one issue. Use the `github-workflow` skill.

## Workflow

1. Confirm the issue number (ask if missing), target repo, and **labels**.
2. Confirm the branch is pushed (`/push` first; git over SSH). Do not push here.
3. Draft the PR using `skills/github-workflow/templates/pull-request.md`. Title = conventional commit (`type(scope): description`). Body must include `Closes #<n>`.
4. Create the PR with **MCP `github_bot`** (`create_pull_request`), base `main`, head current branch. Then set metadata via MCP `github_bot` (`update_pull_request` / issue edit as needed):
   - `assignees`: default `["jcalavia"]` unless told otherwise
   - `labels`: per request
5. Add the PR to **Org Project** `calavia-org` project 1 (`https://github.com/orgs/calavia-org/projects/1`, owner `calavia-org`, number `1`) via MCP `github_bot` (project item-add).
6. Report the PR number and URL.

## Rules

- MCP only. Never use `gh` or `curl`.
- One PR per issue. Do not bundle unrelated issues.
- Bot authors the PR; human reviews/approves/merges via `github_human` MCP.
- Default assignee is `jcalavia`; default project is org project 1. Do not skip labels/assignee/project.
