# agent-context

This repository is the tool-neutral, versioned content payload for org-wide
agent configuration.

It holds only org-owned, harness-neutral content that can be shared across
OpenCode, Codex, Claude Code, and Senpi:

- `skills/` for skill bundles
- `commands/` for reusable command definitions
- `agents/` for org-owned agent definitions (if/when we add them)

Machine-local configuration (paths, env, per-harness wiring, agent defaults) is
owned by the `omo` role in `ansible-collection-setup`. Secrets (`.env`, tokens)
and SPECs (GitHub issues, not files) stay out of this repository. Planning is
delegated to OMO (`ulw-plan`).

Follow the organization-wide rules in the parent `AGENTS.md` (PR-only workflow,
conventional commits, pre-commit, squash merge).
