# Agents

> *Note: There is intentional overlap between this README and the README in `dotfiles/agents` (`maryfranks/dotfiles`) so the full context and setup reminders are available right where they are needed. If you update this file, check `dotfiles/agents/README.md` as well to keep them in sync.*

Reusable roles, rules, skills, and cross-agent instructions designed to stay decoupled from individual Command-Line Interface (CLI) tools and private personal files.

## How This Works

- **`~/.agents` stays a real directory:** Keeping `~/.agents` as an actual folder on the local machine allows different CLI agents to write runtime files, caches, or logs without polluting this repository's Git working tree.
- **Directory-level symlinks:** Instead of symlinking individual files, top-level folders (`roles/`, `rules/`, `skills/`, `templates/`) and `AGENTS.md` symlink directly into `~/.agents/`. Any new role, rule, or skill added here becomes available across tools automatically.
- **Private configuration separation:** Tool-specific settings (`settings.json`) symlink to each CLI's own config directory, while cross-agent private assets (such as personal writing samples) live in your private `dotfiles` repository (`dotfiles/agents/private`) and symlink into `~/.agents/private`.

---

## Directory Layout Map

*(Where `$AGENTS_DIR` and `$DOTFILES_DIR` resolve to `/workspaces/agents` and `/workspaces/dotfiles` in devcontainers/Codespaces, or `~/agents` and `~/dotfiles` on macOS/standalone machines.)*

```text
~/.agents/                  (real directory)
├── AGENTS.md               -> $AGENTS_DIR/AGENTS.md
├── roles/                  -> $AGENTS_DIR/roles
├── rules/                  -> $AGENTS_DIR/rules
├── skills/                 -> $AGENTS_DIR/skills
├── templates/              -> $AGENTS_DIR/templates
└── private/                -> $DOTFILES_DIR/agents/private
```

---

## Automated Setup (`dotfiles`)

If you use `maryfranks/dotfiles`, you do not need to clone or symlink this repository manually:

- **Master Bootstrapper:** Running `./abracadabra.sh <personal|work>` (or `postCreateCommand` in `.devcontainer/devcontainer.json`) automatically clones `maryfranks/agents` if missing and creates all symlinks into `~/.agents` and `~/.gemini/`.
- **Agent Symlink Module Only:** You can also invoke the agent symlink script directly:
  ```bash
  DOTFILES_DIR="$HOME/dotfiles" bash "$DOTFILES_DIR/agents/symlinks.sh"
  ```

---

## Manual Setup

If setting up standalone without `dotfiles`, clone this repository to `~/agents` (or `/workspaces/agents` in devcontainers), create the base `~/.agents` directory, and link the shared assets:

```bash
AGENTS_DIR="${AGENTS_DIR:-$HOME/agents}"
mkdir -p ~/.agents

ln -sfn "$AGENTS_DIR/AGENTS.md" ~/.agents/AGENTS.md
ln -sfn "$AGENTS_DIR/roles" ~/.agents/roles
ln -sfn "$AGENTS_DIR/rules" ~/.agents/rules
ln -sfn "$AGENTS_DIR/skills" ~/.agents/skills
ln -sfn "$AGENTS_DIR/templates" ~/.agents/templates
```
