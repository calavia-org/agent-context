# agent-context

Tool-neutral, versioned content payload for org-wide agent configuration.

## What this is

`agent-context` is the shared content half of the org's agent setup. It is the
single source that the `calaviaorg.setup` `omo` Ansible role consumes to
provision OpenCode, Codex, Claude Code, and Senpi harnesses from one
repository.

It carries only org-owned, harness-neutral content:

- `skills/` — skill bundles (`SKILL.md` + supporting files), e.g. `github-workflow`, `openscad-design`.
- `commands/` — reusable slash-command definitions + index.
- `agents/` — org-owned agent definitions + index (currently empty; OMO ships
  the built-in agents).

## What lives elsewhere

- **Machine-local configuration** (paths, per-harness wiring, agent defaults)
  is templated by the `omo` Ansible role in `ansible-collection-setup`, not
  stored here.
- **Secrets** (`.env`, auth tokens, GitHub credentials) stay per-harness and
  are never committed.
- **SPECs** live in **GitHub issues**, not in this repository. See
  `skills/github-workflow/SKILL.md`.
- **Planning** is OMO's job (`ulw-plan`).

## Layout

| Path | Purpose |
|---|---|
| `skills/` | Org skill bundles (`github-workflow`, `openscad-design`) |
| `commands/` | Slash commands (`issue`, `commit`, `push`, `pr`) |
| `agents/` | Org agent definitions (empty by default) |
| `.pre-commit-config.yaml` | Canonical org pre-commit template |

## Usage

- The `github-workflow` skill is the canonical GitHub flow. Use the commands, not ad-hoc tool calls:
  `/issue` (MCP `github_bot`, drafts from `skills/github-workflow/templates/issue-spec.md`) ->
  work on a branch -> `/commit` (git, bot identity, pre-commit hook) -> `/push` (git over SSH) ->
  `/pr` (MCP `github_bot`, drafts from `skills/github-workflow/templates/pull-request.md`, includes `Closes #<n>`).
  Human reviews/approves/merges via `github_human` MCP. `gh` is forbidden.
- Add a skill: create `skills/<name>/SKILL.md` (frontmatter: `name`, `description` with trigger) plus any supporting files (e.g. `templates/`), then register it in `skills/index.json`.
- Add a command: create `commands/<name>.md` (frontmatter: `description`) that points to the skill it uses, then register it in `commands/index.json`.
- Keep payload tool-neutral and free of machine-specific paths/secrets. Only `skills/`, `commands/`, `agents/` are fanned out by the ansible `omo` role.

## Development

- Pre-commit is enforced via the canonical org template.
- This repository follows the org-wide rules in the parent `AGENTS.md`.
- Do not add machine-specific paths or secrets here; those belong in the `omo`
  Ansible role and per-harness environments, respectively.
