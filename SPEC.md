# `sdlc` Skill — Design Spec

**Status:** Draft v0.1
**Owner:** gthim
**Last updated:** 2026-05-13

---

## 1. Summary

A Claude Code plugin that gives Claude senior-generalist working knowledge across the entire software development lifecycle. One router (`/sdlc`) plus eight per-persona shortcuts (`/sdlc-pm`, `/sdlc-design`, `/sdlc-arch`, `/sdlc-eng`, `/sdlc-review`, `/sdlc-qa`, `/sdlc-explore`, `/sdlc-sec`).

**Design thesis:** Getting good SDLC help from Claude today requires the user to know which prompt to write and which framing to provide. The user has to act as the orchestrator. This skill flips that: Claude detects which lifecycle phase / role the work belongs to, loads the right reference material, and produces role-appropriate output by default.

**One-line north star:** *A user can move from "is this worth building" through "what could go wrong" without restating the problem or switching tools.*

## 2. Goals

1. **Role-appropriate output by default.** Whatever phase of the lifecycle the user is in, the skill produces output a senior practitioner in that role would recognize as competent.
2. **Standardized artifacts.** PRDs, ADRs, code-review reports, test plans, threat models. Consistent templates across the eight hats so each role's output is clean input to the next.
3. **Triggers broadly.** Direct asks ("act as a PM"), indirect asks ("this needs a spec"), and artifact-shaped inputs (pasted PRD, diff, sketch). Undertrigger is the failure mode.
4. **Hat detection + explicit shortcuts.** A router that auto-routes when the user doesn't know which hat they need; eight shortcuts when they do.
5. **Composes with specialized skills.** Where dedicated skills exist (`/code-reviewer`, `/security-review`), defer to them for the production step. The SDLC skill is for the *thinking*, not the precision pipeline.

## 3. Non-goals

- **Not a project management system.** Produces artifacts; doesn't track them. Integration with Jira / Linear / Notion is the user's responsibility.
- **Not language-specific.** No "Kotlin tutorial" content. The skill is senior-generalist; depth comes from the user's project context.
- **Not a replacement for dedicated skills.** Where `code-reviewer`, `security-review`, `frontend-design`, `docx`, `pptx`, etc. exist, the SDLC skill defers for the formatting / precision step.
- **Not auto-execution of the lifecycle.** Even in multi-hat orchestration, the skill confirms the plan before running and produces one artifact per turn so the user can intervene.

## 4. User-facing surface

### 4.1 Invocation

The router:

```
/sdlc [target] [hat]
```

Both arguments optional. `target` is what the work is about (pasted artifact, file path, brief description, or empty). `hat` is `pm`, `design`, `arch`, `eng`, `review`, `qa`, `explore`, `sec`, or `auto` (default).

The shortcuts:

```
/sdlc-pm        # Product Discovery & Management
/sdlc-design    # Product Design / UX
/sdlc-arch      # Software Architect / Tech Lead
/sdlc-eng       # Software Engineer
/sdlc-review    # Code Reviewer
/sdlc-qa        # QA Automation Engineer
/sdlc-explore   # Exploratory Tester
/sdlc-sec       # Security Assessor
```

Each shortcut loads its single reference and skips the router's detection phase.

### 4.2 Outputs

A role-specific artifact, produced inline in the conversation. The artifact uses the standard template defined in the role's reference file (`references/<role>.md`). The skill does not write files unless explicitly asked.

Every output ends with a one-line hat declaration at the start (*Putting on the X hat*) and a hand-off section at the end (*A Y could turn this into Z. Want me to put that hat on next?*).

## 5. Architecture

```
devshop/
├── .claude-plugin/
│   └── plugin.json                  # Plugin manifest, "skills": ["./skills/"]
└── skills/
    ├── sdlc/
    │   ├── SKILL.md                 # Router with dispatch table & cross-cutting principles
    │   └── references/
    │       ├── product-management.md
    │       ├── product-design.md
    │       ├── architect.md
    │       ├── software-engineer.md
    │       ├── code-reviewer.md
    │       ├── qa-automation.md
    │       ├── exploratory-tester.md
    │       └── security-assessor.md
    └── sdlc-<role>/SKILL.md         # 8 shortcut skills, one per role
```

**Why this shape:**

- **One router + many shortcuts** gives auto-detection *and* explicit access. The brief asked for "each with its own slash command(s)"; the router provides multi-hat orchestration on top.
- **References live under the router skill**, not duplicated per shortcut. Shortcuts load `../sdlc/references/<role>.md`. Single source of truth.
- **Plugin manifest points at `./skills/`**, matching every other skill in the marketplace (`code-reviewer`, `tdd`, `tech-debt-analyzer`, etc.).

## 6. The dispatch table

The router uses a signal → role table to pick a hat from the request. The table privileges:

- **Earliest lifecycle phase wins** when multiple roles match. Lifecycle order: `pm → design → arch → eng → review → qa → explore → sec`. So "spec this and tell me what could go wrong" routes to `arch` lead with `sec` supporting, not the other way around.
- **Artifact-shaped inputs override keyword matches.** A pasted diff routes to `review` regardless of the surrounding text.
- **Multi-role requests cap at 3 hats per turn.** Larger orchestrations are sequenced across turns with explicit confirmation.

When detection genuinely fails, the router asks one short clarifying question with 2-3 named role options. It does not guess silently.

## 7. Each reference file's shape

Every reference under `skills/sdlc/references/` follows the same structure so the router can rely on consistent contents:

1. **Stance & mental model** — how a senior in this role thinks. The first thing the router-loaded persona "puts on".
2. **Default artifact templates** — the canonical artifact for the role (PRD, ADR, code-review report, test plan, charter, threat model). Templates are scaffolding, not deliverables.
3. **"Things a junior would miss" checklist** — high-leverage gaps senior practitioners catch and juniors don't.
4. **Anti-patterns** — failure modes to actively guard against.
5. **Hand-off pointers** — which downstream role(s) need what part of the output.

This consistency is what lets the router compose multi-hat outputs cleanly: every role ends with hand-offs, every role names its anti-patterns, every role uses a template the next role can read.

## 8. Cross-cutting principles

The router enforces these regardless of which hat is on. Each reference echoes them in its hand-off section:

1. **Spec before code** — non-trivial work produces a written spec first.
2. **Surface-area awareness** — name every consumer, contract, and shared component touched.
3. **Standard artifacts** — use the canonical templates so output composes.
4. **Name the role** — one-line declaration when switching hats. Not theatrical.
5. **Hand-off awareness** — every output ends with what the next role needs.
6. **Honest tradeoffs** — surface what's being traded off, in plain language. No "best practices" without context.

## 9. Composition with specialized skills

The SDLC skill is *generalist by design*. Where a dedicated specialized skill exists, the SDLC skill defers:

| When the user's intent matches | And `sdlc` is the only skill | And a dedicated skill is installed |
|---|---|---|
| Code review | `/sdlc-review` produces a structured report | Defer to `/code-reviewer` for the precision pipeline |
| Security audit | `/sdlc-sec` produces a STRIDE threat model | Defer to `/security-review` for deep audits |
| Doc / slide production | Generalist artifact rendering | Defer to `docx` / `pptx` for formatting |
| Frontend design | Text-based flow critique | Defer to `frontend-design` for visual work |

The shortcut skills mention this in their "When NOT to use" sections.

## 10. Validation criteria

The skill ships when these prompts produce role-appropriate output and the hand-offs feel clean:

1. "We're thinking about adding in-app notifications. Help me figure out if it's worth doing." → PM hat, opportunity brief
2. "Here's a draft PRD — what's missing?" → PM hat, gap analysis using the PRD template
3. "Sketch the user flow for password reset." → Designer hat, flow doc with all four states
4. "Design the API for tenant-scoped reports." → Architect hat, API contract sketch
5. "Write an ADR for choosing Postgres over DynamoDB." → Architect hat, ADR
6. "Review this PR." (diff pasted) → Reviewer hat, structured report
7. "Build a regression test catalog for the auth module." → QA hat, regression catalog
8. "I have 30 minutes — give me an exploratory testing charter for the billing flow." → Explorer hat, charter
9. "Threat-model the new file-upload endpoint." → Security hat, STRIDE model
10. "Here's a feature spec — give me the architect take, the security take, and the test strategy." → Multi-hat orchestration, 3 artifacts in lifecycle order
11. "Orchestrate the whole thing: discovery, design, spec, code, review, test plan." → Router proposes a plan, confirms with user, runs one artifact per turn

A pass on (1)–(9) means individual hats work. A pass on (10)–(11) means the router and orchestration work. A pass on indirect phrasings (no "act as a [role]" wording) means triggering is calibrated.

## 11. Open questions

- **Should the router ever produce *no* output for ambiguous requests, or always pick a hat?** Current design: ask one clarifying question when truly ambiguous, otherwise pick. Erring toward triggering is the brief's stated goal.
- **How aggressive should the multi-hat cap be?** Current cap is 3 hats per turn. May need to drop to 2 for output quality.
- **Where does the line sit between "this skill" and "the user's project context"?** Current design: the skill provides the role's *stance and templates*; the user's CLAUDE.md provides the project specifics. The skill should not pretend to know the user's stack.

These move into ROADMAP as concrete iterations once we have feedback from real use.

## 12. Tradeoffs accepted

- **Generalist depth.** No language- or framework-specific knowledge. Users on niche stacks get less value than users on common stacks.
- **Templates are visible.** Users will see the same PRD/ADR/report shapes repeatedly. This is a feature (consistency) and a tax (predictability). Net positive.
- **Routing can mis-fire.** A request that matches multiple rows in the dispatch table picks the earliest lifecycle phase. Sometimes that's wrong; the user can override with a shortcut.
- **Marketplace coupling.** The skill assumes other plugins (`code-reviewer`, `security-review`) may or may not be installed. Behavior degrades gracefully but is best when those are present.
