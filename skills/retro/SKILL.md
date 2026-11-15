---
name: retro
description: >
  Analyze a completed session or Pull Request transcript to diagnose friction,
  context load, and rule adherence. Use when the user asks for a session
  retrospective, post-mortem on agent behavior, or runs /retro.
---

# Session Retrospective

Analyze a completed session or Pull Request transcript to help the operator understand why friction occurred and how agent instructions or context loading affected behavior.

The primary goal is operator insight, not generating documentation changes. Proposing zero file edits is a valid, expected outcome when the lesson is operational.

## 1. Diagnostic Analysis

Review the session transcript, tool calls, and operator corrections to evaluate:

1. Context & Attention Load:
   - Estimate how much context (files, specs, skills, tool outputs) was loaded before execution began.
   - Note if heavy upfront reading or bloated instructions diluted attention on core rules.
2. Friction & Intervention Classification:
   For each manual correction, redirect, or sub-optimal agent decision, classify the root cause into one of four categories:
   - Missing constraint: No rule or spec existed, forcing the agent to guess.
   - Ignored or buried rule: A rule existed (`<filepath>`), but the agent missed it. Diagnose why (e.g., buried in long prose, overridden by recency bias, or conflicting instructions).
   - Prompt or scope ambiguity: The initial prompt or task boundary left key expectations unstated.
   - One-off edge case: A situational fluke unlikely to recur.

## 2. Edit Guardrails

Before recommending any instruction or documentation change:
- Never propose adding rules for one-off edge cases or duplicating rules the agent simply failed to follow.
- Prefer tightening, reordering, or deleting bloated instructions over adding new ones.
- Limit any proposed rule addition to 1-2 concise lines. Never propose multi-sentence prose or new paragraphs.
- Respect global precedence when routing proposed fixes and obey all read-only file rules.

## 3. Output Format

Output a concise diagnostic summary in chat:

```markdown
## Session Retrospective

### Context & Execution Health
- [Brief note on upfront context weight, tool efficiency, or attention drift]

### Friction Diagnosis
- [Issue / Correction]: [Category: Missing constraint | Ignored rule | Prompt ambiguity | One-off]
  - Why it happened: [Specific file/rule reference or context factor]
  - Operator takeaway: [Actionable lesson on prompting, context scoping, or rule placement]

### Recommended Instruction Changes (If Any)
- [None — operational lesson only]
  OR
- Target: `<filepath>` (`Global` | `Repo-local`)
  - Action: `[Add | Tighten | Delete]` — `[1-2 line exact change]`
