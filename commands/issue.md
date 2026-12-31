---
description: Create a GitHub issue (the SPEC) via MCP github_bot
---

# Issue Command

Create a GitHub issue whose title + body is the spec. Use the `github-workflow` skill.

## Workflow

1. Collect (or take from `$ARGUMENTS`) target repo (`calavia-org/<repo>`), feature name, and a short summary.
2. Draft the issue body using `skills/github-workflow/templates/issue-spec.md` (Summary, Requirements, Acceptance criteria, Out of scope). Keep it concise.
3. Create the issue with **MCP `github_bot`** (`create_issue`).
4. Report the issue number and URL. The implementing PR will link it with `Closes #<n>`.

## Rules

- MCP only. Never use `gh` or `curl`.
- The issue is the single source of truth for the spec; do not write a spec file into the repo.
- One issue per unit of work.
