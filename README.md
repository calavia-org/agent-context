# agent-context

Tool-neutral, versioned content payload for org-wide agent configuration.

## What this is

`agent-context` is the shared content half of the org's agent setup. It is the
single source that the `calaviaorg.setup` `omo` Ansible role consumes to
provision OpenCode, Codex, Claude Code, and Senpi harnesses from one
repository.

This repository is **not** an OpenCode remote-config hub. It carries only the
content that is common across tools:

- `context/` — the knowledge base (navigation, core, development, UI,
  project intelligence, and openagents-repo guidance).
- `commands/` — reusable slash-command definitions and their index.
- `skills/` — skill bundles (`SKILL.md` + metadata).
- `agents/` — agent definitions and their index.
- `docs/` — workflow, setup, and SPEC-process documentation.

## What lives elsewhere

- **Machine-local configuration** (paths, per-harness wiring, agent defaults)
  is templated by the `omo` Ansible role in `ansible-collection-setup`, not
  stored here.
- **Secrets** (`.env`, auth tokens, GitHub credentials) stay per-harness and
  are never committed to this repository.

## Layout

| Path | Source | Purpose |
|------|--------|---------|
| `context/` | local OpenCode context tree (Copilot-cleaned) | Context knowledge base |
| `commands/` | `opencode-hub/.opencode/command/` + `opencode-hub/commands/` | Slash commands + index |
| `skills/` | `opencode-hub/skills/` + personal skill dirs (e.g. `openscad-design`) | Skill bundles + index |
| `agents/` | `opencode-hub/agents/` | Agent definitions + index |
| `docs/` | `opencode-hub/docs/` + hub root | Workflow and SPEC docs |
| `.pre-commit-config.yaml` | `org-standards` | Canonical org pre-commit template |

## Development

- Pre-commit is enforced via the canonical org template.
- This repository follows the org-wide rules in the parent `AGENTS.md`.
- Do not add machine-specific paths or secrets here; those belong in the `omo`
  Ansible role and per-harness environments, respectively.
