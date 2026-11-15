---
name: github-issue-pipeline
description: >-
  Orchestrates the end-to-end Implementation -> Documentation -> Adversarial
  Review subagent pipeline for a GitHub issue and Pull Request. Activate when
  the user asks to implement, run, or execute a GitHub issue through the full
  role loop.
---

# GitHub Issue Pipeline

Sequential multi-agent runbook executing implementation, documentation, and adversarial review for a GitHub issue until its Pull Request (PR) is approved.

## Context & Role Resolution

Require a target GitHub issue (`#<id>`). If omitted, ask the user for the issue number before proceeding.

Extract read-only file rules, excluded paths, and verification commands before starting.

## Subagent Registration

Register three discrete subagents sharing the current workspace, with nested subagent spawning disabled:

1. `implementer`: Follows resolved implementation role, repo overrides, global rules, and specs. Has write access to source, tests, and config files; must respect read-only rules and excluded paths.
2. `docs`: Follows resolved documentation role (`librarian.md` by default), repo overrides, and doc standards. May only modify documentation files; never modify code, tests, or configs.
3. `reviewer`: Follows resolved review role (`reviewer.md` by default), repo overrides, and repo standards. Clean-room evaluator only; never modify source or documentation files.

## Execution Loop

Do not pause for user input between phases unless a subagent stalls on a permission prompt or hits an unrecoverable blocker. Wait for each subagent to complete before invoking the next.

### Phase 1: Implementation
- Invoke `implementer` with issue `#<id>` and resolved context:
  - Follow git rules to create a branch, implement scoped requirements and tests, run verification checks, and open a GitHub PR using the `gh-pr-create` skill.
- Record the `implementer` session ID and PR number (`<pr>`).

### Phase 2: Documentation
- Invoke `docs` on the active PR branch with `<pr>` and issue `#<id>`:
  - Audit repository documentation against branch changes.
  - Commit and push doc updates if needed and summarize changes on `<pr>`; otherwise comment that docs are up to date.
- Record the `docs` session ID.

### Phase 3: Adversarial Review
- Invoke `reviewer` with `<pr>` and issue `#<id>`:
  - Independently verify the PR diff against issue requirements, architectural boundaries, and doc accuracy.
  - Re-run all repository lint, formatting, test, and build checks from scratch.
  - Post `## Review Assessment: [APPROVED | CHANGES REQUESTED]` to `<pr>` and return the assessment.

### Phase 4: Remediation (If `CHANGES REQUESTED`)
- Up to 3 total iterations: route code/test fixes to the existing `implementer` session and doc fixes to the existing `docs` session.
- Re-run Phase 3 once fixes are pushed.
- If still unapproved after 3 iterations, halt and report blocking issues to the user.

### Phase 5: Handoff
- When `APPROVED`, present the PR link and a concise status summary to the user.
