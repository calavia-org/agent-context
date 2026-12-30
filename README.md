# agent-context

Tool-neutral, versioned content payload for org-wide agent configuration.

## What this is

`agent-context` is the shared content half of the org's agent setup. It is the
single source that the `calaviaorg.setup` `omo` Ansible role consumes to
provision OpenCode, Codex, Claude Code, and Senpi harnesses from one
repository.

It carries only org-owned, harness-neutral content:

- `skills/` — skill bundles (`SKILL.md` + metadata), e.g. `openscad-design`.
- `commands/` — reusable slash-command definitions + index.
- `agents/` — org-owned agent definitions + index (currently empty; OMO ships
  the built-in agents).
- `docs/` — workflow rules, token setup, and setup guidance.

## What lives elsewhere

- **Machine-local configuration** (paths, per-harness wiring, agent defaults)
  is templated by the `omo` Ansible role in `ansible-collection-setup`, not
  stored here.
- **Secrets** (`.env`, auth tokens, GitHub credentials) stay per-harness and
  are never committed.
- **SPECs** live in **GitHub issues**, not in this repository. See
  `docs/github-workflow-rules.md`.
- **Planning** is OMO's job (`ulw-plan`), not a custom spec skill.

## Layout

| Path | Purpose |
|------|---------|
| `skills/` | Org skill bundles (`openscad-design`) |
| `commands/` | Slash commands (`clean`, `commit`, `optimize`, `test`) |
| `agents/` | Org agent definitions (empty by default) |
| `docs/` | Workflow rules (`github-workflow-rules.md`), token setup (`tokens.md`) |
| `.pre-commit-config.yaml` | Canonical org pre-commit template |

## Development

- Pre-commit is enforced via the canonical org template.
- This repository follows the org-wide rules in the parent `AGENTS.md`.
- Do not add machine-specific paths or secrets here; those belong in the `omo`
  Ansible role and per-harness environments, respectively.
