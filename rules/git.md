# Git Rules

- Sync & Branching: Never commit directly to `main`. Always switch to `main` and pull the latest changes before creating a branch or starting work.
- Branch Naming: Format branches as `<issue-number>-<short-description>`, `fix-<short-description>`, or `docs-<short-description>`.
- Commit Scope & Hygiene: Make small, frequent, atomic commits. Ensure all tests and checks pass before committing.
- Staging: Inspect `git status` before staging. Include all intentional changes (such as updated lockfiles or snapshots) and never commit `.env` files, secrets, `node_modules/`, or build artifacts.
- Commit Messages: Use a plain imperative subject line followed by a body that tells a story—explain the problem the commit solves and why, not just what files changed.
- History Safety: Never force-push or rewrite published history.
