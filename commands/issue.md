---
description: Create a GitHub issue (the SPEC) via MCP github_bot
---

# Issue Command

Create a GitHub issue whose title + body is the spec. Use the `github-workflow` skill.

## Workflow

1. Collect (or take from `$ARGUMENTS`) target repo (`calavia-org/<repo>`), feature name, short summary, **issue type**, and **labels**.
2. Draft the issue body using `skills/github-workflow/templates/issue-spec.md` (Summary, Requirements, Acceptance criteria, Out of scope). Keep it concise.
3. Create the issue with **MCP `github_bot`** (`issue_write`, method `create`) setting:
   - `type`: per request (`Feature` / `Bug` / `Task` — pick the one that fits)
   - `labels`: per request
   - `assignees`: default `["jcalavia"]` unless told otherwise
4. Add the issue to **Org Project** `calavia-org` project 1 (`https://github.com/orgs/calavia-org/projects/1`, owner `calavia-org`, number `1`) via MCP `github_bot` (project item-add).
5. Report the issue number and URL. The implementing PR will link it with `Closes #<n>`.

## Rules

- MCP only. Never use `gh` or `curl`.
- The issue is the single source of truth for the spec; do not write a spec file into the repo.
- One issue per unit of work.
- Default assignee is `jcalavia`; default project is org project 1. Do not skip type/labels/assignee/project.
