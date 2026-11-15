# Global Agent Instructions

## Context & Precedence
Resolve instructions in order of specificity:
1. Repository-local `AGENTS.md` and linked project specs override global defaults.
2. Global standards under `~/.agents/` (`rules/`, `roles/`, `skills/`, `templates/`).
3. Standard project manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `Makefile`) when no repo-local instructions exist.

## Role Routing
Adopt the matching role before executing specialized tasks:
- Code and test implementation: `~/.agents/roles/engineer.md`
- Documentation and spec maintenance: `~/.agents/roles/librarian.md`
- Code and pull request review: `~/.agents/roles/reviewer.md`
