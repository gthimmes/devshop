# SDLC Skill (devshop)

Senior-generalist working knowledge across the entire software development lifecycle for [Claude Code](https://claude.ai/code) — one assistant moves fluently from product discovery through design, build, test, ship, and operate, putting on the right hat for the work at hand.

## What This Is

A Claude Code plugin that gives Claude competent, role-specific working knowledge across **eight engineering personas** — Product Management, Product Design, Architecture, Software Engineering, Code Review, QA Automation, Exploratory Testing, and Security Assessment. Each persona has its own slash command; a router (`/sdlc`) auto-detects which hat the work needs.

The skill produces standard artifacts (PRDs, ADRs, test plans, threat models, code-review reports, exploratory testing charters) so the output of one role becomes clean input to the next.

## Installation

### Step 1: Add the marketplace

```
/plugin marketplace add gthimmes/claude-marketplace
```

### Step 2: Install the plugin

```
/plugin install sdlc
```

> **Note:** If a slash command doesn't work immediately after installation, restart Claude Code to refresh the skill registry.

## Quick Start

Use the auto-routing entry point:

```
/sdlc help me figure out if this feature is worth building
/sdlc review this PR
/sdlc threat-model the new /api/users endpoint
/sdlc what should we test for the billing flow
```

Or use a per-persona shortcut to force a specific hat:

```
/sdlc-pm write a PRD for in-app notifications
/sdlc-design sketch the user flow for the password reset
/sdlc-arch design the API for tenant-scoped reports
/sdlc-eng implement email validation in the registration handler
/sdlc-review look at the current branch
/sdlc-qa build a regression catalog for the auth module
/sdlc-explore I have 30 minutes — give me a charter for the checkout flow
/sdlc-sec threat-model the new file-upload endpoint
```

Or just describe the work:

```
"We're thinking about adding in-app notifications. Help me figure out
 if it's worth doing."

"Here's a draft PRD — what's missing?"

"Here's a feature spec — give me the architect take, the security take,
 and the test strategy."
```

The skill triggers on direct phrasings, indirect phrasings, and artifact-shaped inputs (pasted PRD, diff, sketch, ticket).

## The Eight Hats

| Slash command | Role | Lifecycle phase | Default artifact |
|---|---|---|---|
| `/sdlc-pm` | Product Discovery & Management | Discovery & Definition | PRD, opportunity brief, prioritization |
| `/sdlc-design` | Product Design / UX | Discovery & Definition | Flow doc, interaction critique, state inventory |
| `/sdlc-arch` | Software Architect / Tech Lead | Architecture & Build | ADR, system design doc, API contract |
| `/sdlc-eng` | Software Engineer | Architecture & Build | Bug fix, refactor, implementation PR |
| `/sdlc-review` | Code Reviewer | Architecture & Build | Code review report (4-tier severity) |
| `/sdlc-qa` | QA Automation Engineer | Quality & Security | Test strategy, regression catalog, pyramid placement |
| `/sdlc-explore` | Exploratory Tester | Quality & Security | Charter, session report, bug report |
| `/sdlc-sec` | Security Assessor | Quality & Security | STRIDE threat model, security finding |

The router `/sdlc` selects one or more hats automatically from the request.

## What Good Looks Like

The skill is working when:

- A user can say "we want to build X" and get a PM-quality discovery framing, then say "ok, design it" and get architect-quality decomposition, then say "what could go wrong" and get a real threat model — all in one thread, with each artifact usable as input to the next.
- A user can paste a PR and get a code review that distinguishes blockers from nits and reasons about blast radius — not a style-guide pass.
- A user can ask "how should we test this" and get *both* a QA automation strategy (what belongs in the regression catalog, where on the pyramid) *and* an exploratory testing charter — not the same answer twice.
- A user pastes a feature spec and the architect hat surfaces the surface area and contracts, the security hat surfaces the threat model, and the QA hats surface what's testable.
- The skill triggers reliably on indirect phrasings ("what should we test", "is this safe to ship"), not just "act as a [role]".

## Cross-Cutting Principles

These apply regardless of which hat is on:

1. **Spec before code.** When the work is non-trivial, produce or update a written spec before generating implementation. A bug fix doesn't need a spec; a new feature does.
2. **Surface-area awareness.** Every change touches consumers, contracts, and shared components. Name them.
3. **Standard artifacts.** PRD → ADR → implementation → review → test plan → threat model. Each role's output is the next role's input.
4. **Name the role.** When switching hats, say so in one line. *Putting on the architect hat.*
5. **Hand-off awareness.** Every role-specific output ends with what the next role would need.
6. **Honest tradeoffs.** Every role surfaces what's being traded off. No "best practices" lists without context.

## When to Use This Skill

### Use for:
- Any non-trivial task that touches multiple lifecycle phases
- Producing standard artifacts (PRD, ADR, threat model, test plan, code review)
- Multi-hat orchestration: spec → design → arch → security → test in one thread
- When you don't yet know which role the work belongs to

### Skip for:
- Pure formatting / production work (defer to `docx`, `pptx`, `frontend-design` if available)
- Language- or framework-specific tutorials (this skill is senior-generalist, not "Kotlin tutorial")
- Project tracking — this skill produces *artifacts*; it does not track them in Jira / Notion / Linear
- Deep security audits when the dedicated `security-review` plugin is installed (defer to it)
- Precision code review when the dedicated `code-reviewer` plugin is installed (defer to it)

## Repository Structure

```
devshop/
├── .claude-plugin/
│   └── plugin.json                  # Plugin manifest
├── skills/
│   ├── sdlc/
│   │   ├── SKILL.md                 # Router — detects role(s), dispatches
│   │   └── references/              # The actual role knowledge
│   │       ├── product-management.md
│   │       ├── product-design.md
│   │       ├── architect.md
│   │       ├── software-engineer.md
│   │       ├── code-reviewer.md
│   │       ├── qa-automation.md
│   │       ├── exploratory-tester.md
│   │       └── security-assessor.md
│   ├── sdlc-pm/SKILL.md             # /sdlc-pm shortcut
│   ├── sdlc-design/SKILL.md         # /sdlc-design shortcut
│   ├── sdlc-arch/SKILL.md           # /sdlc-arch shortcut
│   ├── sdlc-eng/SKILL.md            # /sdlc-eng shortcut
│   ├── sdlc-review/SKILL.md         # /sdlc-review shortcut
│   ├── sdlc-qa/SKILL.md             # /sdlc-qa shortcut
│   ├── sdlc-explore/SKILL.md        # /sdlc-explore shortcut
│   └── sdlc-sec/SKILL.md            # /sdlc-sec shortcut
├── README.md                        # This file
├── SPEC.md                          # Design rationale
├── ROADMAP.md                       # Planned improvements
├── CHANGELOG.md                     # Version history
├── LICENSE                          # MIT
└── sdlc-skill-brief.md              # Original design brief
```

## Multi-Hat Orchestration

For requests like "give me the architect take, the security take, and the test strategy on this":

1. Router identifies all roles requested (max 3 per turn).
2. Each role produces its artifact in lifecycle order (`pm → design → arch → eng → review → qa → explore → sec`).
3. Where artifacts overlap (e.g., the architect's API contract is the QA hat's test surface), the same name is used across roles.
4. A combined hand-off section calls out where artifacts conflict or compose.

For long orchestrations ("orchestrate the whole thing — discovery → design → spec → code → review → test plan"):

1. The router proposes a one-line plan: which roles, in which order, with which artifacts.
2. User confirms before running.
3. One role per turn so each artifact lands cleanly.

## Validation Prompts

Test the skill against these to verify it's working:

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
- "Orchestrate the whole thing: discovery, design, spec, code, review, test plan."

## Documentation

- **[SKILL.md](skills/sdlc/SKILL.md)** — the router specification
- **[SPEC.md](SPEC.md)** — design rationale and tradeoffs
- **[ROADMAP.md](ROADMAP.md)** — planned improvements
- **[CHANGELOG.md](CHANGELOG.md)** — version history
- **[Original brief](sdlc-skill-brief.md)** — the requirements doc this skill was built from

## License

MIT — see [LICENSE](LICENSE).

---

Built with [Claude Code](https://claude.ai/code).
