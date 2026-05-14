# Roadmap

This is the planned evolution of the `sdlc` skill. Items are grouped by horizon, not commitment. "Now" is being worked or is next; "Next" is on deck once "Now" lands; "Later" is directional.

## Now (v0.1 → v0.2)

### Validation against real use
- Run the 11 validation prompts in [SPEC.md §10](SPEC.md#10-validation-criteria) against a few real projects.
- Capture which prompts the router mis-routes; tune the dispatch table.
- Capture which references produce templates that feel like scaffolding (good) vs. boilerplate (bad).

### Triggering calibration
- Verify the router triggers on indirect phrasings ("this needs a spec", "what could go wrong here") and not just "act as a [role]".
- Add 5-10 more indirect phrasings to the description fields if undertrigger is observed.

### Hand-off polish
- Audit every reference's "Hand-off pointers" section to make sure outputs name *which sections* feed which downstream role.
- Add a one-line example hand-off after each role's artifact template.

## Next (v0.2 → v0.3)

### Orchestration mode
- Formalize multi-hat orchestration as a named flow (`/sdlc orchestrate <description>`). Today it's implicit in the router; promote it.
- Add a one-line "orchestration plan" the router emits before starting (which hats, in which order, producing which artifacts) so the user can edit before run.
- Cap at 3 hats per turn; sequence longer flows across turns with explicit checkpoints.

### Composition with specialized skills
- When `code-reviewer` is installed, `/sdlc-review` should defer with a one-line note rather than producing its own report.
- Same pattern for `security-review`, `frontend-design`, `docx`, `pptx`.
- Detection: probe the available-skills list at run time; fall back gracefully when a specialized skill isn't present.

### Per-stack annotations (lightweight)
- Add an optional "stack notes" annotation pattern to each reference (e.g., "if Spring Boot, see `spring/`; if Rails, see `rails/`"). Not a tutorial — a pointer to project-specific conventions.
- Bias toward "read the project's CLAUDE.md" rather than baking stack-specific content into the skill.

## Later (v0.3+)

### Additional roles to consider
The brief covers 8 roles. Candidates worth evaluating once v0.2 stabilizes:

- **Engineering Manager / People Lead** — 1:1 prep, performance feedback, hiring loops, ladder writing. Distinct from PM and architect.
- **DevOps / Platform Engineer** — infra, deploys, rollback, capacity planning, runbooks. Currently overlaps with architect; may deserve its own hat.
- **SRE / On-Call** — incident response, postmortems, SLO design, error budget thinking. Distinct from QA and security.
- **Data Engineer / Analytics Engineer** — pipelines, schemas, freshness, lineage. Distinct from architect.
- **Technical Writer** — docs strategy, API reference, tutorial vs. how-to vs. reference, information architecture.

Each addition costs router complexity. Add one only when there's a clear gap and the role's stance/templates differ enough from existing hats to justify the dispatch entry.

### Artifact persistence
- Today the skill produces artifacts inline. A future `/sdlc save <artifact>` could write to a project's `docs/` folder using consistent file naming (`PRD-NNNN-<slug>.md`, `ADR-NNNN-<slug>.md`).
- Open: should the skill also *find* prior artifacts (read existing ADRs before writing a new one)? Probably yes; needs design.

### Cross-artifact linking
- A PRD that becomes an ADR should reference the PRD by name. An implementation PR linking back to its ADR. Today this is manual; a future version could surface it automatically when prior artifacts are present.

### Strictness levels
- The `code-reviewer` plugin has `lenient | standard | strict`. The same model could apply across the SDLC hats — `lenient` for quick first passes, `strict` for pre-merge / pre-launch deep dives.
- Risk: adds surface area. Validate the demand before adding the dial.

### Better orchestration
- Current orchestration is simple: lifecycle order, one role per turn. A v0.3+ version could:
  - Detect when a hand-off would loop back ("the architect's contract changes the PRD's success metrics") and offer to update the upstream artifact
  - Track a session-level state ("we're on artifact 3 of 5; here's what's been produced so far")
  - Render a one-line "lifecycle progress bar" at the top of each artifact

## Explicitly out of roadmap

These have been considered and ruled out:

- **Becoming a Jira / Linear / Notion integration.** The brief is explicit: produce artifacts, don't track them.
- **Becoming a tutorial library.** Stack-specific deep dives belong in language tutorials, not in this skill.
- **Becoming a rubber-stamp generator.** Every artifact must engage with the actual situation. Boilerplate output is a regression, not a feature.
- **Adding a "score" to each artifact.** PRD quality scores, ADR completeness scores, etc. Scoring obscures judgment; we surface tradeoffs instead.

## How to propose changes

- Open an issue at https://github.com/gthimmes/devshop with the proposed change and the validation prompt(s) it would unlock.
- Bias toward "this prompt fails today; with this change it would pass" framing.
- Refactors that don't change observable behavior are accepted; refactors that change the user-visible API need a one-line rationale.
