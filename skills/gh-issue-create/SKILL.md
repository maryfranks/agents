---
name: gh-issue-create
description: >-
  Creates well-structured GitHub issues using standardized templates and title
  conventions. Activate when creating or filing a GitHub issue.
---

# Create GitHub Issue

Draft and file a GitHub issue via `gh` using `~/.agents/templates/github-issue.md`.

## Rules
- Title Field: Always pass the issue title via `--title`. Never put an `# H1` title inside the issue body.
- No Sequence Numbers: Never include manual numbering (such as `#1`, `1.`, or `[1/3]`) in the title; GitHub assigns issue numbers automatically.
- Template Structure: Populate all sections from `~/.agents/templates/github-issue.md`.

## Execution
1. Draft the issue body following `~/.agents/templates/github-issue.md` into a temporary file in the active harness's session scratch directory.
2. Run `gh issue create --title "<title>" --body-file <scratch-file>`.
3. Return the created issue URL and number.
