---
name: github-workflow
description: GitHub workflow for calavia-org. Use whenever the user asks to develop, implement, add, create, fix, or change a feature, bug, skill, command, or agent, and when creating issues, commits, pushes, or PRs. Enforces the spec-issue-first flow (no implementation before issue/PR linkage), MCP-vs-git channel split, bot/human token separation, and the /issue /commit /push /pr command flow.
---

# GitHub Workflow

Canonical workflow for moving work from idea to merged PR in `calavia-org`.

## Model

- The GitHub issue title + body is the spec. No spec files in repos.
- One PR per issue. The PR body includes `Closes #<n>` so merge closes the issue.
- Planning is delegated to OMO (`ulw-plan`); this skill does not define planning.

## Two channels (never mixed)

| Operation | Channel | Why |
|---|---|---|
| Create issue (spec) | MCP `github_bot` | GitHub API |
| Create PR (`Closes #n`) | MCP `github_bot` | GitHub API |
| Review / approve / merge | MCP `github_human` | human, least privilege |
| Branch / commit / push | git over SSH (bot key) | MCP has no git tools |

`gh` is forbidden. Never use `gh` or `curl` for GitHub API actions.

## Token / identity separation

| Actor | Use for |
|---|---|
| `opencode-bot-calavia-org` (`OPENCODE_BOT_TOKEN` + bot SSH key) | issue/PR authoring, branch/commit/push |
| Human (`HUMAN_TOKEN`) | review, approve, merge |

Bot authors; human approves/merges. Never author commits/pushes with the human identity/token.

## Commands (use these, not ad-hoc calls)

| Command | Channel | Purpose |
|---|---|---|
| `/issue` | MCP `github_bot` | create the spec issue using `templates/issue-spec.md` and set required metadata |
| `/commit` | git | ensure pre-commit hook installed; commit as bot (no push) |
| `/push` | git over SSH | push branch with bot key |
| `/pr` | MCP `github_bot` | create PR using `templates/pull-request.md`, linked with `Closes #n`, and set required metadata |
| (human) | MCP `github_human` | review, approve, merge |

## Metadata (required)

| Item | Issue | PR | Default / rule |
|---|---|---|---|
| Org Project | required | required | `calavia-org` project 1 (`https://github.com/orgs/calavia-org/projects/1`, owner `calavia-org`, number `1`) |
| Type | required | n/a | Depends on request: `Feature` / `Bug` / `Task` |
| Labels | required | required | Depends on request (pick fitting repo labels) |
| Assignee | required | required | Default `jcalavia` unless told otherwise |

Apply via MCP `github_bot`: set type/labels/assignees on create/edit, then add the item to the org project (project item-add). If the project add fails due token scope/permission, report the error explicitly (do not silently skip).

## Rules

- One PR per issue.
- PR title uses conventional commit format: `type(scope): description`.
- `/commit` ensures the pre-commit hook is installed but does not run it manually; git runs hooks on commit. Do not bypass with `--no-verify`.
- `/commit` does not push; `/push` is separate.
- If an MCP GitHub call fails, stop and report the error; do not fall back to `gh`/`curl`.
