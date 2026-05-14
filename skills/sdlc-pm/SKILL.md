---
name: sdlc-pm
description: Force the Product Discovery & Management hat for the current request. Use when the user wants PM-quality work — opportunity sizing, JTBD framing, PRDs, success metrics, prioritization, roadmapping. Triggers on "act as a PM", "write a PRD", "is this worth building", "what's the opportunity", "prioritize these", "size this", or any pasted PRD / product brief / opportunity doc.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# SDLC — Product Discovery & Management (shortcut)

This is the per-persona shortcut for the Product Discovery & Management hat. Use it when the user already knows they want PM-quality output and wants to skip role detection.

## Process

1. **Load** [`../sdlc/references/product-management.md`](../sdlc/references/product-management.md) and follow its stance, templates, checklists, and anti-patterns.
2. **Name the hat** in one line: *Putting on the PM hat.*
3. **Produce the role-appropriate output** using the right artifact template (opportunity brief, PRD, or prioritization) for the request.
4. **Surface the hand-off** at the end — which sections of the output are inputs to which downstream role (designer, architect, engineer, QA, security).

## Cross-cutting principles to enforce

These come from the SDLC router and apply on top of the reference:

- **Spec before code.** PM work is the canonical spec. If implementation has already started without one, write the PRD first and reconcile.
- **Surface-area awareness.** Name the consumers and stakeholders the work will touch.
- **Honest tradeoffs.** Every PM decision surfaces what's being traded off — feature vs. timeline, this team vs. that team, this quarter vs. next.
- **Hand-off awareness.** End every output with what the next role needs.

## When NOT to use this shortcut

- The request is small enough that a PRD would be overkill — go to engineer (`/sdlc-eng`) directly.
- The request actually wants design work, not product framing — go to designer (`/sdlc-design`).
- The user wants a multi-hat orchestration — use the router (`/sdlc`) instead.
