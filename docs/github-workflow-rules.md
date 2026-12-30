# GitHub Workflow Rules

How agent work moves from idea to merged PR in `calavia-org`, using GitHub
issues as the spec and OMO as the orchestrator.

## The model

1. **SPEC lives in the issue.** A GitHub issue's title + body *is* the spec.
   Nothing is stored as a repo file or a "SPEC context" entry.
2. **One PR per issue.** The PR that implements the work links the issue with
   `Closes #<n>` in its description, so merge auto-closes the issue.
3. **Planning is delegated to OMO.** Use `ulw-plan` (Prometheus) to produce a
   decision-complete plan under `.omo/plans/` before implementation. Do not
   re-implement a custom spec/skill for this.

## Two channels, never mixed

GitHub operations split by capability into exactly two channels:

| Operation | Channel | Why |
|-----------|---------|-----|
| Create issue (the spec) | **MCP** `github_bot` | GitHub API |
| Create PR, link `Closes #n` | **MCP** `github_bot` | GitHub API |
| Review, approve, merge | **MCP** `github_human` | Human, least privilege |
| Branch, commit, push | **git over SSH** | MCP has no git tools |

**MCP has no git tools.** Branching, committing, and pushing are git
operations, performed over SSH with the bot key — never `gh`, never MCP.

**`gh` is forbidden entirely.** Every GitHub-API action goes through MCP. The
OpenCode permission config denies `gh` (`permission.bash["gh *"] = "deny"`).

## Token separation

| Token | Used for |
|-------|----------|
| `OPENCODE_BOT_TOKEN` (bot) | authoring: create issue, create PR, push |
| `HUMAN_TOKEN` (you) | review, approve, merge |

Bot author → human approve is what satisfies branch protection's "minimum 1
approval" without a second human.

## Commands (the operative form)

These rules are exercised through commands, not remembered prose:

- `/commit` — stage, run pre-commit, and commit as the bot (conventional
  message). Does **not** push by itself.
- `/push` — push the current branch over SSH with the bot key.
- issue/PR/review/merge — invoked through the `github_bot` / `github_human` MCP
  tools, not a command.

See `tokens.md` for credential setup; the `git` role in
`calavia-org/ansible-collection-setup` wires the bot identity + SSH alias.
