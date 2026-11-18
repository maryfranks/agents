---
name: gh-pr-create
description: >-
  Opens well-structured GitHub pull requests with pre-flight verification,
  decision context, and template fallback. Activate when creating or opening a
  pull request.
---

# Create Pull Request

Verify branch readiness and open a GitHub pull request via `gh`.

## Pre-Flight
- Confirm all tests, linters, and repository checks pass before opening the PR.
- Push the current feature branch to `origin`.

## Rules
- Title: Write a clear, plain imperative title summarizing the change. Never use the raw branch name as the title, and never put an `# H1` title in the body.
- Template Resolution: Use any PR template or contribution guidelines found in the repository (such as in `.github/`); otherwise fall back to `~/.agents/templates/pull-request.md`.
- Issue Linking: Reference any related or resolved issue (e.g., `Closes #<id>`).

## Execution
1. Draft the PR body using the resolved template into a temporary file in the active harness's session scratch directory.
2. Run `gh pr create --title "<title>" --body-file <scratch-file>`.
3. Return the created pull request URL.
