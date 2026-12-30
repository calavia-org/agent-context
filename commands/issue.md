---
description: Create a GitHub issue (the SPEC) via MCP github_bot
---

# Issue Command

Create a GitHub issue whose title + body **is** the spec. SPECs live in issues,
never as repo files.

## Workflow

1. Ask for (or receive via `$ARGUMENTS`) the feature name and a short summary.
2. Draft the spec in the issue body: purpose, requirements, acceptance
   criteria, out-of-scope. Keep it concise — it is the spec, not a document.
3. Create the issue using the **`github_bot` MCP server** (`create_issue`),
   targeting `calavia-org/<repo>`. Use the bot token, not the human token.
4. Report the issue number and URL. That number is what the implementing PR
   will link with `Closes #<n>`.

## Rules

- MCP only. Never use `gh` or `curl` to create the issue.
- The issue is the single source of truth for the spec. Do not also write a
  spec file into the repo.
