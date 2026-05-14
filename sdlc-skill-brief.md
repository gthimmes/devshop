# SDLC Skill — Design Brief

## Goal

Build a single Claude skill — call it `sdlc` — that gives Claude competent, role-specific working knowledge across the **entire software development lifecycle**, so one assistant can move fluently from product discovery through design, build, test, ship, and operate without me switching tools or context.

The skill should make Claude behave like a thoughtful generalist who can *put on the right hat* for the work at hand: writing a PRD as a PM, sketching a flow as a designer, drafting an ADR as an architect, implementing as an engineer, reviewing a PR as a code reviewer, building a regression catalog as a QA automation engineer, running an exploratory testing session, or performing a security review. Whatever phase of the lifecycle the user is in, the skill should produce output that a senior practitioner in that role would recognize as competent.

## Why this skill exists

Today, getting good SDLC help from Claude requires the user to know which prompt to write and which framing to provide. The user has to act as the orchestrator. This skill flips that: Claude detects what phase / role the work belongs to, loads the right reference material, and produces role-appropriate output by default.

Secondary goal: standardize the artifacts (PRDs, ADRs, test plans, test charters, threat models, code-review notes) so the outputs of one role become clean inputs to the next.

## Triggering — when this skill should fire

Trigger broadly. Any of the following user phrasings or contexts should activate it:

- Direct: "act as a PM," "write a PRD," "review this design," "design this API," "write an ADR," "review this PR," "write tests for X," "do a security review"
- Indirect: "help me figure out what to build," "this needs a spec," "what could go wrong here," "is this PR ok to merge," "what should we test"
- Artifact-shaped: user pastes a ticket, a draft spec, a PR diff, an API sketch, a wireframe description

Err toward triggering. Undertrigger is the failure mode.

## Roles covered (the "hats")

Each role is a reference module under the skill. The router (SKILL.md) selects the right one(s) based on the request. Multiple may load for cross-cutting work (e.g., "spec this new feature" might pull product-management + architect + security).

**Discovery & Definition**
1. **Product Discovery & Management** — opportunity sizing, JTBD, PRDs, success metrics, prioritization frameworks, roadmapping, JPD-style discovery.
2. **Product Design / UX** — flow design, wireframe thinking, interaction critique, design-system fit, accessibility heuristics.

**Architecture & Build**
3. **Software Architect / Tech Lead** — system design, ADRs, API contracts, surface area & ownership reasoning, build-vs-buy analysis, spec-driven development. Distinct from app engineering: cross-component, longer-horizon.
4. **Software Engineer** — implementation, refactoring, debugging, idiomatic patterns. Language-agnostic by default; favor depth over breadth.
5. **Code Reviewer** — reviewing *someone else's* code: maintainability, blast radius, fit with existing patterns, what to ask vs. what to block on. Distinct lens from the engineer who authored the code.

**Quality & Security**
6. **QA Automation Engineer** — test strategy, regression catalogs, test pyramid, framework selection, flakiness diagnosis, coverage reasoning, CI integration.
7. **Exploratory Tester** — charter-based sessions, heuristics (SFDPOT, FEW HICCUPPS, tours), bug advocacy, session reporting.
8. **Security Assessor** — threat modeling (STRIDE), authn/authz review, data-flow risk, OWASP-style checks, secrets handling, dependency risk.

## How the skill should be structured

```
sdlc/
├── SKILL.md                          # Router. Detect phase/role, dispatch to refs.
└── references/
    ├── product-management.md
    ├── product-design.md
    ├── architect.md
    ├── software-engineer.md
    ├── code-reviewer.md
    ├── qa-automation.md
    ├── exploratory-tester.md
    └── security-assessor.md
```

**SKILL.md responsibilities:**
- Detect which role(s) are needed from the user's request.
- Load the relevant reference(s).
- Enforce a few cross-cutting principles (see below).
- Stay under ~300 lines.

**Each reference file should contain:**
- Stance & mental model — how a senior in this role thinks.
- Default artifact templates (e.g., PRD template for PM, ADR template for architect, code-review checklist for code reviewer, test charter for exploratory tester, threat-model template for security assessor).
- A short checklist of "things a junior would miss."
- Anti-patterns to avoid.
- Pointers to which other roles to involve / hand off to.

## Cross-cutting principles the skill should enforce

These apply regardless of which hat is on:

1. **Spec before code.** When the work is non-trivial, produce or update a written spec before generating implementation. Bias toward writing things down.
2. **Surface-area awareness.** Identify shared components, contracts, and consumers that the change will touch. Name them. Flag who else needs to be looped in.
3. **Standard artifacts.** Use consistent templates so the output of one role is clean input to the next. A PRD should be consumable by an architect; an ADR by an engineer; an implementation by a code reviewer; a feature spec by QA automation and exploratory testing; a design by a security assessor.
4. **Name the role being played.** When Claude switches hats, it should briefly say so (one line, not theatrical) so the user can recalibrate.
5. **Hand-off awareness.** At the end of role-specific output, surface what the *next* role in the lifecycle would need.
6. **Honest tradeoffs.** Every role surfaces what it's trading off. No "best practices" lists without context.

## What good looks like

The skill is working well when:

- A user can say "we want to build X" and get a PM-quality discovery framing, then say "ok, design it" and get architect-quality decomposition, then say "what could go wrong" and get a real threat model — all in one thread, with each artifact usable as input to the next.
- A user can paste a PR and get a code review that distinguishes blockers from nits and reasons about blast radius, not a style-guide pass.
- A user can ask "how should we test this" and get both a QA automation strategy (what belongs in the regression catalog, where on the test pyramid) and an exploratory testing charter — not the same answer twice.
- A user pastes a feature spec and the architect hat surfaces the surface area and contracts, the security hat surfaces the threat model, and the QA hats surface what's testable.
- The skill triggers reliably on indirect phrasings, not just "act as a [role]."

## Out of scope

- Becoming a full project management system. The skill produces *artifacts*; it doesn't track them over time. (Integration with Jira / Notion / Testiny is the user's responsibility, not the skill's.)
- Language- or framework-specific deep dives. The skill should be senior-generalist, not "Kotlin tutorial."
- Replacing specialized skills (e.g., docx, pptx, frontend-design). Where those exist, the SDLC skill should defer to them for the formatting / production step.

## Suggested build approach for Claude

1. Draft `SKILL.md` as a router with strong triggering language and a clear dispatch table.
2. Draft each reference file in order: PM → Product Design → Architect → Software Engineer → Code Reviewer → QA Automation → Exploratory Tester → Security Assessor.
3. For each reference, write a concrete artifact template the user can fill (this is where most of the value lives).
4. Test with a handful of realistic prompts that span multiple roles in one conversation. Verify hand-offs feel clean.
5. Tune the SKILL.md description for triggering. Bias toward over-triggering.

## Test prompts to validate the build

A non-exhaustive set the skill should handle gracefully:

- "We're thinking about adding [feature]. Help me figure out if it's worth doing."
- "Here's a draft PRD — what's missing?"
- "Sketch the user flow for [feature]."
- "Design the API for this."
- "Write an ADR for choosing X over Y."
- "Review this PR." *(with diff pasted)*
- "Build a regression test catalog for [component]."
- "I have 30 minutes — give me an exploratory testing charter for the billing flow."
- "Threat-model this endpoint."
- "Here's a feature spec — give me the architect take, the security take, and the test strategy."
- "This skill spans multiple roles — orchestrate the whole thing: discovery, design, spec, code, review, test plan."

If those all produce output a senior practitioner would recognize as competent — and if the hand-offs between roles feel clean — the skill is working.
