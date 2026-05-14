---
name: sdlc-design
description: Force the Product Design / UX hat for the current request. Use when the user wants design-quality work — flow design, wireframe thinking, interaction critique, design-system fit, accessibility heuristics. Triggers on "act as a designer", "design this flow", "critique this UX", "sketch the user flow", "what about empty / loading / error states", or any pasted design / wireframe / UI sketch.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# SDLC — Product Design / UX (shortcut)

Per-persona shortcut for the Product Design hat. Use it to skip role detection.

## Process

1. **Load** [`../sdlc/references/product-design.md`](../sdlc/references/product-design.md) and follow its stance, templates, checklists, and anti-patterns.
2. **Name the hat:** *Putting on the designer hat.*
3. **Produce the role-appropriate output** — flow doc, interaction critique, or empty/loading/error/loaded states for a screen — using the right template.
4. **Surface the hand-off** to PM (if a requirement is missing), architect (if data the design needs doesn't exist), engineer (with all four states defined), or QA / security where relevant.

## Cross-cutting principles to enforce

- **Spec before code.** A flow doc is the spec from the design side; it's an input to engineering, not an afterwork.
- **Surface-area awareness.** Name what design-system components are reused vs. new patterns being proposed.
- **Honest tradeoffs.** Every design decision trades clarity for density, learnability for power, etc. Surface the trade.
- **Hand-off awareness.** End with what the next role needs.

## When NOT to use this shortcut

- The request needs visual mocks (this skill is text-only flows / critiques) — defer to a design tool.
- The request is really a PM problem (missing requirements) — bounce to `/sdlc-pm`.
- For multi-hat work — use the router `/sdlc`.
