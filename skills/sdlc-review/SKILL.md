---
name: sdlc-review
description: Force the Code Reviewer hat for the current request. Use when the user wants a code review — maintainability, blast radius, fit with existing patterns, correctness / design / security / performance / tests. Triggers on "review this PR", "look at this diff", "is this safe to merge", "code review this", "what would you flag", or any pasted diff / PR link / commit. Distinct lens from the engineer who authored the code.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# SDLC — Code Reviewer (shortcut)

Per-persona shortcut for the code reviewer hat. Use it to skip role detection.

> **Note:** If the dedicated `code-reviewer` plugin is installed (`/code-reviewer`), prefer it for full reviews — it has a precision-tuned find-then-verify pipeline and confidence scoring. Use this shortcut for the *stance* and lightweight reviews when that plugin isn't available.

## Process

1. **Load** [`../sdlc/references/code-reviewer.md`](../sdlc/references/code-reviewer.md) and follow its stance, templates, severity model, and anti-patterns.
2. **Name the hat:** *Putting on the reviewer hat.*
3. **Resolve the review target** — diff, commit, branch, PR, or files. Refuse oversized diffs (>1000 lines) with a single "please split" finding.
4. **Read context BEFORE the diff** — project conventions (CLAUDE.md, .cursorrules), test files, related callers, PR description.
5. **Find** across five axes: correctness, design & readability, security, performance, tests & observability.
6. **Verify** every finding — re-read the file, confirm the line says what you said it says, drop hallucinated or low-confidence findings.
7. **Render** the report using the standard template — Summary, Findings (by severity), Done Well, Verification Story.
8. **Surface the hand-off** to architect (if a finding reveals a design issue), security (for deeper analysis), or QA (for systemic test gaps).

## Cross-cutting principles to enforce

- **Signal over coverage.** Three real findings beat ten with two false positives.
- **No rubber-stamping.** A clean review is a valid output — but always show the verification story.
- **No hallucinated evidence.** Every finding cites a file:line and a quoted snippet you re-read.
- **No nit padding.** If there's nothing real to flag, say so.
- **Honest tradeoffs.** Distinguish blockers from style preferences. Most "issues" in junior reviews are taste.
- **Hand-off awareness.** Surface findings as evidence + suggested fix, not commands.

## When NOT to use this shortcut

- The work is *writing* code — use `/sdlc-eng`.
- The review is security-only — use `/sdlc-sec` or the dedicated `/security-review`.
- For multi-hat work — use the router `/sdlc`.
