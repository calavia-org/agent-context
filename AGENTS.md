# agent-context

Tool-neutral, versioned content payload for org-wide agent configuration,
consumed by the `calaviaorg.setup` `omo` Ansible role.

## Project-specific rules

- **Content only, no config or secrets.** This repository holds shared content
  (`skills/`, `commands/`, `agents/`, `docs/`). Machine-local configuration
  belongs in the `omo` Ansible role; secrets stay per-harness and are never
  committed.
- **SPECs live in GitHub issues**, not in this repo. Planning is OMO's job
  (`ulw-plan`). See `docs/github-workflow-rules.md`.
- **Do not add machine-specific paths.** Paths, harness wiring, and agent
  defaults are templated in Ansible, not hardcoded here.
- **Not a remote-config hub.** Do not add OpenCode-only remote-config files
  (`.well-known/`, `vercel.json`, `index.html`, `api/`, `themes/`, or
  `.opencode/config/`), and do not set a `defaultAgent`.
- **Pre-commit** uses the canonical org template at `.pre-commit-config.yaml`.

## Structure

See `README.md` for the full layout.
