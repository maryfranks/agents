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

## CLI Execution
- **Verify Flags:** Never guess CLI flags; run `--help` or check man pages if unsure.
- **Single Commands:** Run single, unchained commands—never chain with `&&`, `;`, or pipes unless required.
- **File Inputs & Scratch:** Never use heredocs (`<< 'EOF'`), multiline strings, or inline scripts (`python3 -c`). Write temp files exclusively to the active harness's session scratch directory (never `/tmp` or the repo), pass via `--body-file` (or equivalent), and never run `rm` to delete them.

