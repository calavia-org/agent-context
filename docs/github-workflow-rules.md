# GitHub Workflow Rules

Canonical policy for moving work from idea to merged PR in `calavia-org`.
The operative skill is `skills/github-workflow/SKILL.md`; commands in
`commands/` implement it. Use the commands, not ad-hoc tool calls.

## Model

- The GitHub issue title + body is the spec. No spec files in repos.
- One PR per issue. The PR body includes `Closes #<n>` so merge closes the issue.
- Planning is delegated to OMO (`ulw-plan`).

## Two channels (never mixed)

| Operation | Channel | Why |
|---|---|---|
| Create issue (spec) | MCP `github_bot` | GitHub API |
| Create PR (`Closes #n`) | MCP `github_bot` | GitHub API |
| Review / approve / merge | MCP `github_human` | human, least privilege |
| Branch / commit / push | git over SSH (bot key) | MCP has no git tools |

MCP has no git tools. `gh` is forbidden (OpenCode denies `gh`).

## Token separation

| Token / identity | Used for |
|---|---|
| `OPENCODE_BOT_TOKEN` + bot SSH key (`opencode-bot-calavia-org`) | authoring: issue, PR, branch, commit, push |
| `HUMAN_TOKEN` (personal) | review, approve, merge |

## Commands

| Command | Channel | Purpose |
|---|---|---|
| `/issue` | MCP `github_bot` | create spec issue (template: `skills/github-workflow/templates/issue-spec.md`) |
| `/commit` | git | ensure pre-commit hook installed; commit as bot (no push) |
| `/push` | git over SSH | push branch with bot key |
| `/pr` | MCP `github_bot` | create PR linked `Closes #n` (template: `skills/github-workflow/templates/pull-request.md`) |
| (human) | MCP `github_human` | review, approve, merge |

See `tokens.md` for credential setup; the `git` role in
`calavia-org/ansible-collection-setup` wires the bot identity + SSH alias.
