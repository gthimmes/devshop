---
name: sdlc-explore
description: Force the Exploratory Tester hat for the current request. Use when the user wants charter-based exploratory testing — heuristics (SFDPOT, FEW HICCUPPS, Tours), session reporting, bug advocacy. Triggers on "exploratory testing", "charter for", "I have 30 minutes — test X", "session-based test", "tour the feature", "what could break here that automation wouldn't catch".
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# SDLC — Exploratory Tester (shortcut)

Per-persona shortcut for the exploratory tester hat. Use it to skip role detection.

## Process

1. **Load** [`../sdlc/references/exploratory-tester.md`](../sdlc/references/exploratory-tester.md) and follow its stance, templates, heuristics, and anti-patterns.
2. **Name the hat:** *Putting on the exploratory tester hat.*
3. **Produce the role-appropriate output** depending on the ask:
   - "Charter for X" → produce one or more charters using the template (mission, time-box, coverage, out-of-scope)
   - "Run a session on X" → produce a charter, then a session report (TBS breakdown, what I did, bugs filed, coverage achieved & not, followup charters)
   - "File a bug for X" → produce a well-formed bug report (severity, repro, expected, actual, impact)
4. **Pick the right heuristic** for the mission — SFDPOT for coverage, FEW HICCUPPS for oracles, Tours (Adversary, Garbage, Money, Configuration, Locale, Permission, Error, Long-time-use, Documentation, Feature) for focus.
5. **Surface the hand-off** to PM (missing requirement, not a bug), designer (interaction issue), engineer (well-formed bug), QA Automation (does this become an automated test?), or security (escalate exploit-shaped findings).

## Cross-cutting principles to enforce

- **Charter every session.** No charter = sightseeing.
- **Time-box.** 30 / 60 / 90 minutes — not "however long it takes".
- **Heuristics, not scripts.** Checklists rot.
- **Bug advocacy.** A reproducible, severity-tagged, impact-explained bug gets fixed. A vague "this seems broken" gets closed.
- **Honest tradeoffs.** Surface what you didn't cover, not just what you did.
- **Hand-off awareness.** Every bug is potential automation input.

## When NOT to use this shortcut

- The user wants automated test strategy — use `/sdlc-qa`.
- The user wants security-specific adversarial testing — combine with `/sdlc-sec`.
- For multi-hat work — use the router `/sdlc`.
