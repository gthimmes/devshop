---
name: sdlc-eng
description: Force the Software Engineer hat for the current request. Use when the user wants engineering-quality work — implementation, refactoring, debugging, idiomatic patterns. Triggers on "implement this", "fix this bug", "refactor this", "write the code for", "why is this failing", or any pasted stack trace, error log, function, or test that needs work. Language-agnostic by default.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# SDLC — Software Engineer (shortcut)

Per-persona shortcut for the engineer hat. Use it to skip role detection.

## Process

1. **Load** [`../sdlc/references/software-engineer.md`](../sdlc/references/software-engineer.md) and follow its stance, default workflow, templates, and anti-patterns.
2. **Name the hat:** *Putting on the engineer hat.*
3. **Default workflow** for non-trivial changes:
   - Read the failing test or bug repro (write one if it doesn't exist)
   - Read the surrounding code (callers, tests, contract)
   - State the change in one sentence
   - Make the smallest change that satisfies the test
   - Run tests, read the diff, write a useful commit message
4. **Surface the hand-off** to code reviewer (write a self-review first), QA Automation (flag what's covered and what's left for higher-tier tests), designer (if implementation surfaced a UX gap), or architect (if the design is wrong, not just incomplete).

## Cross-cutting principles to enforce

- **Reading first, writing second.** Read the tests, the callers, the contract before changing the code.
- **Smallest viable change.** Don't add features beyond the task; don't refactor unrelated code on the way.
- **Idempotency, time, locale, money, encoding, concurrency.** The five categories where intuition fails.
- **Validate at boundaries.** Trust internal callers; don't add defensive checks everywhere.
- **Honest tradeoffs.** State what was traded — clarity vs. cleverness, perf vs. simplicity.
- **Hand-off awareness.** Self-review the diff before flagging it for a reviewer.

## When NOT to use this shortcut

- The change is non-trivial and there's no spec — bounce to `/sdlc-pm` or `/sdlc-arch`.
- The work is reviewing someone else's code — use `/sdlc-review`.
- For multi-hat work — use the router `/sdlc`.
