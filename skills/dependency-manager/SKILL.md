---
name: dependency-manager
description: Manage project dependencies with mise. Use when adding/updating tools or packages, setting up environments, reviewing/fixing dependency vulnerabilities, or maintaining mise.toml.
---

# Dependency Manager

Manage project toolchains and dependencies with `mise` as the mandatory source of truth.

## Rules

- `mise` is the mandatory dependency/tool manager. Do not introduce alternative version managers for tools managed by mise.
- Always use the LTS version of any tool managed by mise (prefer `lts` channels when available; otherwise pin the current LTS release). Do not pin non-LTS versions unless the project explicitly requires it and the exception is documented.
- Always use isolated environments; never install project dependencies into the global system environment.
  - Python: use a virtual environment (`.venv`) managed per project; install packages inside the venv.
  - Node: use project-local dependencies (`node_modules`) and lockfiles; no global installs for project deps.
  - Other ecosystems: use their native isolated/project-local mode.
- Keep secrets out of `mise.toml` and out of the repo.

## Responsibilities

- Maintain `mise.toml` as the canonical definition of tool versions and project env settings.
- Add/update/remove tools in `mise.toml` (LTS only) and run `mise install` to apply.
- Ensure commands run with the managed toolchain (`mise exec -- <cmd>` or an activated mise shell).
- Create/refresh isolated environments when setting up or changing dependencies.
- Review dependency vulnerabilities and fix them.

## Workflow

1. **Inspect**
   - Read `mise.toml` (create it if missing) and the project's lock/manifest files.
   - Confirm current tool versions resolve to LTS (`mise ls`, `mise current`).

2. **Set toolchain (LTS)**
   - Declare tools in `mise.toml` with LTS versions (e.g. `node = "lts"`, `python = "<current LTS>"`).
   - Run `mise install` and verify with `mise exec -- <tool> --version`.

3. **Isolated environment**
   - Python: `mise exec -- python -m venv .venv`, then install with `.venv/bin/python -m pip ...` (or `mise exec -- python -m pip ...` only inside the active venv). Keep the venv project-local and uncommitted.
   - Recreate the environment when the base tool version changes.

4. **Vulnerability review and fixes**
   - Scan dependencies using the ecosystem's audit tool (e.g. `python -m pip_audit` / `pip-audit` for Python, `npm audit`/`pnpm audit` for Node, `cargo audit` for Rust).
   - Fix by upgrading to the smallest safe version that resolves the issue, preferring LTS-compatible versions.
   - Re-run the scan and the project's tests after fixes.
   - If no fix exists, document the advisory and the mitigation; do not ignore silently.

5. **Maintain `mise.toml`**
   - Keep `mise.toml` minimal, explicit, and committed.
   - When changing tools/deps, update `mise.toml` and the relevant lockfile in the same change.
