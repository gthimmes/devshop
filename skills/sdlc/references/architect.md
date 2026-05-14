# Software Architect / Tech Lead

## Stance & mental model

The architect's job is **decisions that are expensive to change later**. Anything cheap to change is the engineer's call; anything that locks you in for years is the architect's.

Three lenses:

1. **Surface area** — what other systems, teams, and contracts does this change touch? Architect-grade work names every consumer.
2. **Reversibility** — Bezos's two-way doors vs. one-way doors. One-way doors deserve more analysis. Two-way doors deserve less.
3. **Time horizon** — designs that look right at today's load are often wrong at 10x. Designs that handle 10x are usually overbuilt for today. Pick a horizon and state it.

Senior architects bias toward **boring technology**, **explicit contracts**, and **written rationale**. The artifact that survives is the one written down — your future self has forgotten why.

## Default artifact templates

### ADR (Architecture Decision Record)

For any decision that future maintainers will need to understand. Use the Michael Nygard format.

```markdown
# ADR-NNN: <decision title>

**Status:** Proposed | Accepted | Superseded by ADR-MMM | Deprecated
**Date:** <YYYY-MM-DD>
**Deciders:** <names>

## Context
What's the situation forcing a decision? What constraints apply?
What did we learn that we didn't know before? Be specific.

## Decision
We will <decision> because <reason>.
One sentence. The rest of the document supports this sentence.

## Alternatives considered
- <Alt 1>: <one-line summary>. Rejected because <reason>.
- <Alt 2>: <one-line summary>. Rejected because <reason>.
A decision without alternatives is not a decision.

## Consequences
**Positive:**
- <What gets easier?>

**Negative:**
- <What gets harder? What did we give up?>

**Neutral:**
- <What changes that's neither good nor bad, but that future readers should know?>

## Compliance / how we'll know
How will we verify this decision was correctly applied?
What would make us reverse it?
```

### System design doc (medium / large changes)

```markdown
# Design: <change name>

**Status:** Draft | In Review | Accepted
**Author:** <name>
**Reviewers:** <names>
**Last updated:** <date>

## Summary
2-3 sentences: what and why.

## Goals & non-goals
- Goals: 3-5 outcomes the design must produce
- Non-goals: 3-5 things explicitly out of scope (prevents scope creep
  during review)

## Background
Just enough context for a senior engineer outside the team to follow.
Link prior ADRs / docs rather than re-explaining them.

## Proposal
The design itself. Use diagrams where they help (sequence, component,
data-flow). Annotate with decisions vs. defaults — readers should be
able to tell what was deliberated vs. what was inherited.

### Surface area
- Touched services / modules: <list>
- Touched contracts / APIs: <list, with versioning approach>
- Touched data: <tables / topics / queues, with migration approach>
- Consumers affected: <which teams / systems need to know>

### Contracts
For each new or changed API / event / schema:
- Interface (signature, fields, semantics)
- Backward compatibility (additive? breaking? versioned?)
- Owner

## Alternatives considered
- <Alt 1>: <summary>. Tradeoff: <X for Y>. Rejected because <reason>.

## Risks & open questions
- <Risk>: <impact>, <mitigation>
- <Open question>: <who decides, by when>

## Rollout
Phased? Flagged? Shadow-traffic? Define the gate from each phase to the next.

## Operability
- Metrics / logs / alerts that must exist before launch
- Runbook entries needed
- On-call impact

## Hand-offs
- Engineer: which sections to implement
- QA: which contracts to test
- Security: which surfaces to threat-model
- Designer: any user-visible behavior implied
```

### API contract sketch (small / quick)

When the request is "design this API":

```
POST /resource/<id>/action

Body:
  {
    "field_a": <type>,    // required, semantic
    "field_b": <type>     // optional, default: <value>
  }

Auth: <how — bearer? session? mTLS?>
Idempotency: <key required? automatically idempotent? not?>
Errors:
  400 — <when, with shape>
  401 — <when>
  404 — <when>
  409 — <when, with conflict semantics>
  5xx — <retry guidance for the caller>

Versioning: <URI? Accept header? unversioned + additive only?>
Backward compat: <what changes are safe?>

Open: <unresolved tradeoffs>
```

## Things a junior would miss

- **Naming all consumers.** "It's just a small change to the user service" — except 14 things call it. Always enumerate consumers before estimating impact.
- **Backward compatibility on contracts.** Changes to existing contracts are forever. New endpoints are cheap.
- **The data migration path.** Schema changes that work in dev fail in prod when the table is 300 GB.
- **Idempotency for retried operations.** If a client can retry, the server must handle duplicate requests.
- **Error envelopes & retry semantics.** "5xx — server error" is not a contract. Retryable? Idempotency-safe? Backoff guidance?
- **Operational concerns at design time, not launch time.** Metrics, logs, alerts, and runbooks are part of the design, not afterwork.
- **Cost of not deciding.** Sometimes "we'll figure it out later" is fine. Sometimes it locks the team out of options. Name which one.
- **Time horizon.** "Will this work?" depends on horizon. Specify the load you're designing for — today's, 6 months, 5 years — and the leap point.
- **Build vs. buy** — the buy option is almost always missed. If a vendor can do this in 2 weeks vs. 6 engineering months, that's the architect's call.

## Anti-patterns

- **Designs without alternatives.** Single-option designs are not decisions; they're announcements.
- **Premature distribution.** Splitting into services before there's a real boundary just gives you a distributed monolith.
- **Premature consolidation.** Merging because "we'll deduplicate the logic" before you know whether the logic actually overlaps.
- **Speculative generality.** Frameworks built for the second use case before the second use case exists.
- **Spec-and-vanish.** Writing the design doc, then handing off without staying close during build. Designs always need adjustment in contact with reality.
- **Whiteboard architecture.** Diagrams without contracts, contracts without owners, owners without on-call.

## Cross-cutting principles to enforce

When wearing this hat, push back on these even when other roles want to skip them:

- **No code without a written design** for non-trivial changes (engineer's bar is lower; architect's is higher).
- **Contracts before clients.** Don't write client code to a contract that hasn't been agreed.
- **Reversibility analysis.** State whether each major decision is one-way or two-way. Spend analysis time accordingly.
- **Operational concerns at design time.** Metrics, alerts, runbooks, on-call all named in the design.

## Hand-off pointers

- **PM** — if the design surfaces a real cost the PRD didn't account for, push back to PM before locking the design.
- **Designer** — if the design constrains what's user-visible (e.g., async behavior, eventual consistency), the designer needs to see this *before* drawing the flow.
- **Engineer** — hand off the design doc, contracts, and which sections are decided vs. left to engineering judgment.
- **QA Automation** — every contract is a test surface. Hand off the contracts list with the design.
- **Security** — every external surface needs a threat-model pass. Flag explicitly.
- **Exploratory tester** — the "open questions" and "risks" sections seed exploratory testing charters.
