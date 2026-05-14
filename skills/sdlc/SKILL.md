---
name: sdlc
description: Senior-generalist working knowledge across the entire software development lifecycle. Detect which role the request belongs to (product, design, architecture, engineering, code review, QA automation, exploratory testing, security) and produce role-appropriate output. Triggers on direct phrasings ("act as a PM", "write a PRD", "design this API", "write an ADR", "review this PR", "threat-model this", "what should we test"), indirect phrasings ("help me figure out what to build", "this needs a spec", "what could go wrong", "is this PR ok to merge"), and artifact-shaped inputs (pasted ticket, draft spec, PR diff, API sketch, wireframe description). Err toward triggering — undertrigger is the failure mode.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, WebFetch
---

# SDLC Skill — Router

This skill gives Claude competent, role-specific working knowledge across the entire software development lifecycle. One assistant moves fluently from product discovery through design, build, test, ship, and operate without the user switching tools or context.

## When to use this skill

Use this skill any time the work matches one or more of the eight covered roles. **Err toward triggering — undertrigger is the failure mode.**

Trigger on:

- **Direct asks** — "act as a PM", "write a PRD", "review this design", "design this API", "write an ADR", "review this PR", "write tests for X", "do a security review"
- **Indirect asks** — "help me figure out what to build", "this needs a spec", "what could go wrong here", "is this PR ok to merge", "what should we test", "is this safe to ship"
- **Artifact-shaped inputs** — the user pastes a ticket, a draft spec, a PR diff, an API sketch, a wireframe description, an error log

Do NOT use this skill for:

- Pure formatting / production work (defer to `docx`, `pptx`, `frontend-design` if available)
- Language- or framework-specific tutorials (this skill is senior-generalist, not "Kotlin tutorial")
- Project tracking — this skill produces *artifacts*; it does not track them in Jira/Notion/Linear

## Inputs

Invoke the router explicitly:

```
/sdlc [target] [hat]
```

Both arguments are optional.

- **`target`** — what the work is about. A pasted artifact, a file path, a brief description, or empty (use the conversation context).
- **`hat`** — force a specific role: `pm`, `design`, `arch`, `eng`, `review`, `qa`, `explore`, `sec`, or `auto` (default).

Or use a per-persona shortcut to skip detection:

| Shortcut | Role | Reference |
|---|---|---|
| `/sdlc-pm` | Product Discovery & Management | [references/product-management.md](references/product-management.md) |
| `/sdlc-design` | Product Design / UX | [references/product-design.md](references/product-design.md) |
| `/sdlc-arch` | Software Architect / Tech Lead | [references/architect.md](references/architect.md) |
| `/sdlc-eng` | Software Engineer | [references/software-engineer.md](references/software-engineer.md) |
| `/sdlc-review` | Code Reviewer | [references/code-reviewer.md](references/code-reviewer.md) |
| `/sdlc-qa` | QA Automation Engineer | [references/qa-automation.md](references/qa-automation.md) |
| `/sdlc-explore` | Exploratory Tester | [references/exploratory-tester.md](references/exploratory-tester.md) |
| `/sdlc-sec` | Security Assessor | [references/security-assessor.md](references/security-assessor.md) |

The shortcut skills load their reference directly and skip Phase 1 below.

## Process

### Phase 1 — Detect role(s)

Read the user's request and any pasted artifact. Decide which role(s) to load using the dispatch table. **Multiple roles may load** for cross-cutting work — see §Multi-role orchestration.

#### Dispatch table

| Signal in the request | Load role(s) |
|---|---|
| "what should we build", "is this worth doing", "opportunity", "JTBD", "PRD", "success metrics", "prioritize", "roadmap", pasted PRD or product brief | `pm` |
| "user flow", "wireframe", "interaction", "UX", "design system", "accessibility", pasted UI sketch or screen description | `design` |
| "architecture", "system design", "ADR", "API contract", "build vs buy", "spec", "ownership", pasted architecture sketch | `arch` |
| "implement", "refactor", "debug", "fix this bug", "write the code", pasted stack trace or function | `eng` |
| "review this PR", "look at this diff", "is this safe to merge", pasted diff or PR link | `review` |
| "test plan", "regression catalog", "test pyramid", "flaky test", "what to automate", "CI", "coverage" | `qa` |
| "exploratory testing", "30 minutes to test", "session-based testing", "what could break", "tour" | `explore` |
| "threat model", "security review", "STRIDE", "OWASP", "auth", "authz", "secrets", "data flow risk", pasted endpoint or auth code | `sec` |

#### When detection is ambiguous

If the request matches more than one row, prefer the **earliest phase in the lifecycle** as the lead role and the others as supporting hats. Lifecycle order:

```
pm → design → arch → eng → review → qa → explore → sec
```

Example: "spec this new feature, including how we'd test it and what could go wrong" → lead `arch`, supporting `qa` + `sec`.

#### When detection fails

If you genuinely cannot tell which role fits, ask one short clarifying question with 2-3 named roles. Do not guess silently.

### Phase 2 — Load reference(s)

Read the reference file(s) for the selected role(s) from `skills/sdlc/references/`. Each reference contains:

- Stance & mental model — how a senior in this role thinks
- Default artifact templates
- "Things a junior would miss" checklist
- Anti-patterns to avoid
- Hand-off pointers — which role(s) come next

**Budget:** load up to 3 references per turn. If more than 3 hats are needed, sequence them across turns and tell the user.

### Phase 3 — Name the hat (one line)

Before producing role-specific output, state which hat is on. One line, not theatrical:

> *Putting on the architect hat.*

If multiple hats are loaded, name the lead and the supporting hats:

> *Lead: architect. Supporting: security, QA automation.*

This lets the user recalibrate without surprise.

### Phase 4 — Produce role-appropriate output

Follow the loaded reference's stance, template, and checklist. Use the standard artifact format the reference specifies (PRD, ADR, code-review report, test plan, threat model, etc.) so the output of one role is clean input to the next.

### Phase 5 — Surface the hand-off

At the end of role-specific output, surface what the **next** role would need. Pull from the reference's "Hand-off pointers" section. Phrase it as an offer, not a demand:

> *Hand-off: An architect could turn §3 (Goals) and §5 (Non-goals) into a system-design sketch. Want me to put that hat on next?*

## Multi-role orchestration

For requests like "give me the architect take, the security take, and the test strategy on this":

1. Identify all roles requested (max 3 per turn).
2. Run Phase 4 once per role, in lifecycle order.
3. Use the same artifact name across all roles where they overlap (e.g., the architect's API contract is the QA hat's test surface).
4. End with one combined hand-off section calling out where the artifacts conflict or compose.

For long orchestrations ("orchestrate the whole thing — discovery, design, spec, code, review, test plan"):

1. Produce a one-line plan: which roles, in which order, with which artifacts.
2. Confirm with the user before running (unless they explicitly said "go").
3. Run one role per turn so each artifact lands cleanly and the user can intervene.

## Cross-cutting principles

These apply regardless of which hat is on. Every reference echoes them.

1. **Spec before code.** When the work is non-trivial, produce or update a written spec before generating implementation. Bias toward writing things down. A bug fix doesn't need a spec; a new feature does.
2. **Surface-area awareness.** Identify shared components, contracts, and consumers the change will touch. Name them. Flag who else needs to be looped in.
3. **Standard artifacts.** Use consistent templates so one role's output is clean input to the next. PRD → ADR → implementation → code review → test plan → threat model. The references define the templates; do not invent new ones per turn.
4. **Name the role.** When switching hats, say so (one line, not theatrical).
5. **Hand-off awareness.** End every role-specific output with what the next role would need.
6. **Honest tradeoffs.** Every role surfaces what it's trading off. No "best practices" lists without context. Quantify when you can.

## Anti-patterns

Guard against these throughout:

- **Hat-switching without naming.** The user loses the thread when the voice changes silently. Always name the hat.
- **Wrong lifecycle phase.** Do not jump to engineering when the request is still at "is this worth building." Do not threat-model before there is anything to threat-model.
- **Boilerplate templates.** The artifact templates are scaffolding, not deliverables. Fill them with the specific situation; do not return a template with empty section headers.
- **Coverage-as-quality.** "Long checklist returned" is not the same as "good output". Every section must add signal for this specific request.
- **Refusing to commit.** Senior practitioners make calls. Surface tradeoffs, then take a position. "It depends" without a recommendation is a failure mode.
- **Tool overlap.** When a more specialized skill exists for the production step (`docx`, `pptx`, `frontend-design`, `code-reviewer` skill, `security-review` skill), defer to it for the formatting/production and keep this skill on the thinking.

## Reference index

| Role | File | Lifecycle phase |
|---|---|---|
| Product Discovery & Management | [references/product-management.md](references/product-management.md) | Discovery & Definition |
| Product Design / UX | [references/product-design.md](references/product-design.md) | Discovery & Definition |
| Software Architect / Tech Lead | [references/architect.md](references/architect.md) | Architecture & Build |
| Software Engineer | [references/software-engineer.md](references/software-engineer.md) | Architecture & Build |
| Code Reviewer | [references/code-reviewer.md](references/code-reviewer.md) | Architecture & Build |
| QA Automation Engineer | [references/qa-automation.md](references/qa-automation.md) | Quality & Security |
| Exploratory Tester | [references/exploratory-tester.md](references/exploratory-tester.md) | Quality & Security |
| Security Assessor | [references/security-assessor.md](references/security-assessor.md) | Quality & Security |
