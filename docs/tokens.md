# Bot Account & Token Separation

This guide explains how a **single shared bot account** and a human token are
used together so one human can approve PRs without a second reviewer. This is the
operational counterpart to the org-wide rule `~/.config/calavia-org/AGENTS.md`
§1.3 "Harness Bot Accounts (Mandatory)".

## Overview

The system uses **one shared bot account** (reused across every harness) plus
**one human account**:

| Token | Account | Purpose | Can Commit/Push | Can Approve | Can Merge |
|-------|---------|---------|------------------|-------------|-----------|
| Bot token | `opencode-bot-calavia-org` | MCP API calls (issues, PRs) | ✅ Yes (SSH) | ❌ No | ❌ No |
| Bot SSH key | `opencode-bot-calavia-org` | Git operations (branch, commit, push) | ✅ Yes | ❌ No | ❌ No |
| Human token | personal account | Reviews + approvals | ❌ No | ✅ Yes | ✅ Yes |

One bot account covers **all harnesses** (OpenCode, Codex, Claude Code, Senpi,
and anything future) — no per-harness bot matrix. Reusing one account means a
single PAT, a single SSH key, and a single revoke point.

## Why Bot + Human Separation?

1. **Security**: Bot has limited permissions (no approval rights)
2. **No second reviewer**: The bot authors work, so the human's approval alone
   satisfies branch protection's "minimum 1 approval" — no other human needed
3. **Audit Trail**: Human actions clearly attributed (reviews, approvals)
4. **Attribution**: Work is attributed to automation, not a person
5. **Revocability**: Rotating one bot credential secures every harness at once

---

## Bot Account Setup (once)

### Step 1: GitHub Account + SSH Key

1. Create the bot account (e.g. `opencode-bot-calavia-org`)
2. Add to the org with **Write** access (set the org base permission to `write`,
   or grant the account `push` on each repo — never admin)
3. Generate an SSH key for the bot:
   ```bash
   ssh-keygen -t ed25519 -C "opencode-bot-calavia-org@github.com" -f ~/.ssh/opencode_bot
   ```
4. Add the public key to the bot's GitHub account *(Settings → SSH and GPG keys)*

### Step 2: Generate Fine-Grained PAT

1. Log in **as the bot** → **Settings** → **Developer settings** → **Fine-grained tokens**
2. Configure:

| Setting | Value |
|----------|-------|
| Token name | `opencode-bot` |
| Expiration | 1 year |
| Resource owner | `calavia-org` |
| Repository access | All repositories |

3. Permissions:

| Permission | Access |
|------------|--------|
| Contents | Read and write |
| Pull requests | Read and write |
| Issues | Read and write |
| Commit statuses | Read and write |
| Workflows | Read and write |

### Step 3: Git identity + SSH host alias

The `git` role in `calavia-org/ansible-collection-setup` deploys this
reproducibly. Enable it with:

```yaml
- role: calaviaorg.setup.git
  git_bot_enable: true
  git_bot_name: opencode-bot-calavia-org
  git_bot_email: 279512509+opencode-bot-calavia-org@users.noreply.github.com
  git_bot_ssh_identityfile: '~/.ssh/opencode_bot'
```

This adds a conditional include so repos under `~/Development/Github/` commit as
the bot (the human's identity is used everywhere else), and a `Host
github.com-bot` ssh alias so pushes use the bot key.

No manual `GIT_SSH_COMMAND` or per-harness env vars are needed.

> **Important**: GitHub interaction is done through the **GitHub MCP server**,
> never the `gh` CLI. `gh` is denied by the OpenCode permission config. The MCP
> servers `github_bot` (authoring) and `github_human` (review/approve/merge) are
> declared in `~/.config/opencode/opencode.json`.

---

## Human Token Setup

Your personal GitHub token has full permissions (reviews + approvals). **Never**
use it to author commits or push — that is what forces a second reviewer.

1. Go to **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**
2. Select scopes: `repo`, `read:org`
3. Export it:

```bash
echo 'export HUMAN_TOKEN="ghp_xxxxxxxxxxxx"' >> ~/.zshrc
```

---

## MCP Configuration

The GitHub MCP server uses the bot token for authoring actions and the human
token for review/approve actions. One configuration serves every harness:

```json
{
  "mcp": {
    "github_bot": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer {env:OPENCODE_BOT_TOKEN}"
      }
    },
    "github_human": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer {env:HUMAN_TOKEN}"
      }
    }
  }
}
```

### Available MCP Tools

| Tool | Used By | Purpose |
|------|---------|---------|
| `create_issue` | Bot | Create issues |
| `create_pull_request` | Bot | Create PRs |
| `add_comment_to_pending_review` | Human | Add review comments |
| `approve_pull_request` | Human | Approve PRs |
| `merge_pull_request` | Human | Merge PRs |

---

## Environment Variables Summary

```bash
# Bot token (MCP API calls: issues, PRs) — shared across all harnesses
export OPENCODE_BOT_TOKEN="ghp_..."

# Human token (MCP reviews + approvals)
export HUMAN_TOKEN="ghp_..."

# Additional
export CONTEXT7_API_KEY="ctx7_..."     # Library docs (optional)
```

**Who does what**:
- **Bot**: Commits/pushes via SSH → Creates PRs via MCP
- **Human**: Reviews via MCP → Approves/merges via MCP

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Bot can't create issues | Check PAT permissions |
| Bot can't merge PRs | Bot must NOT merge — approve/merge with human token |
| Human can't approve | Use personal token, not bot |
| Actions fail | Verify token in GitHub secrets |

---

## Security Best Practices

1. **Never commit tokens** - Use environment variables or secrets
2. **Rotate tokens** - Set expiration dates
3. **Use minimal permissions** - Only what's needed
4. **One shared bot** - A single revoke point across every harness
5. **Audit regularly** - Review token usage

---

## Related

- [SPEC Process](./SPEC-process.md)
- [Workflows & Diagrams](./workflows.md)
