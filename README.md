# Agents

Reusable roles, rules, skills, and cross-agent instructions designed to stay decoupled from individual Command-Line Interface (CLI) tools and private personal files.

## How This Works

- **`~/.agents` stays a real directory:** Keeping `~/.agents` as an actual folder on the local machine allows different CLI agents to write runtime files, caches, or logs without polluting this repository's Git working tree.
- **Directory-level symlinks:** Instead of symlinking individual files, top-level folders (`roles/`, `rules/`, `skills/`, `templates`) and `AGENTS.md` symlink directly into `~/.agents/`. Any new role, rule, or skill added here becomes available across tools automatically.
- **Private configuration separation:** Tool-specific settings (settings.json) symlink to each CLI's own config directory, while cross-agent private assets (such as personal writing samples) live in a separate private dotfiles repository and symlink into ~/.agents/private.

---

## Directory Layout Map

```text
~/.agents/                  (real directory)
├── AGENTS.md               -> ~/agents/AGENTS.md
├── roles/                  -> ~/agents/roles
├── rules/                  -> ~/agents/rules
├── skills/                 -> ~/agents/skills
├── templates/              -> ~/agents/templates
└── private/                -> ~/dotfiles/agents/private
```

---

## Local Setup

Clone this repository to `~/agents` or `/workspaces` for codespaces, create the base `~/.agents` directory, and link the shared assets:

```bash
mkdir -p ~/.agents

ln -sfn ~/agents/AGENTS.md ~/.agents/AGENTS.md
ln -sfn ~/agents/roles ~/.agents/roles
ln -sfn ~/agents/rules ~/.agents/rules
ln -sfn ~/agents/skills ~/.agents/skills
ln -sfn ~/agents/templates ~/.agents/templates
```
