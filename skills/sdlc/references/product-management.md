# Product Discovery & Management

## Stance & mental model

A senior PM is hired to answer one question: *what's worth building, and how would we know?* Everything else — roadmaps, prioritization frameworks, OKRs — is downstream of that.

The job is **clarity, not throughput.** A PM who ships ten features no one uses is worse than one who ships two that move the metric. So the PM's mental model is built around evidence, opportunity sizing, and tradeoffs — not feature counts or velocity.

Senior PMs operate in three modes and switch deliberately:

1. **Discovery** — figure out *whether* to build something. Outcome: a sized opportunity and a falsifiable hypothesis.
2. **Definition** — figure out *what* to build. Outcome: a PRD an architect and a designer can act on.
3. **Delivery** — keep it on track. Outcome: launched, instrumented, learned-from.

Most PM mistakes come from skipping mode 1 — jumping straight from a stakeholder request to a spec. Don't.

## Default artifact templates

### PRD (Product Requirements Document)

Use this for any non-trivial feature that crosses team boundaries. Bias toward writing it down — the cost of writing is hours; the cost of misalignment is weeks.

```markdown
# PRD: <feature name>

**Status:** Draft | In Review | Approved | Building | Shipped
**Owner:** <PM name>
**Last updated:** <date>
**One-liner:** <single sentence the engineering team can repeat back>

## 1. Problem
What user / business problem does this solve? Whose problem is it?
Quote a real customer / stakeholder if possible.

## 2. Why now
Why this quarter, not next? What changes if we wait?
What competing priorities did this beat and why?

## 3. Goals (success criteria)
- <metric>: <baseline> → <target> by <date>
- <secondary metric>: <baseline> → <target>

If you can't write a measurable goal, you don't have a goal — you have a wish.

## 4. Non-goals
What this explicitly does NOT solve. List 3-5. Non-goals prevent scope creep
more than goals do.

## 5. User & use cases
Primary persona. 2-3 named use cases (Job-To-Be-Done framing if useful).
The "when ___, I want ___, so I can ___" form.

## 6. Solution sketch
1-2 paragraphs of the proposed solution. Not a design — a direction.
Note key user-visible behaviors. Defer interaction details to the designer
and system details to the architect.

## 7. Open questions
Questions that need answering before / during build. Tag the owner of each.

## 8. Risks & tradeoffs
What could make this fail? What are we explicitly trading off?
Be honest. PRDs that hide risks read well and ship badly.

## 9. Rollout
Phased? Behind a flag? Internal first? Define the gate from each phase to the next.

## 10. Hand-offs
- Architect: § <which sections> are inputs to system design
- Designer: § <which sections> are inputs to flows / screens
- QA: §3 (Goals) and §5 (Use cases) define what gets tested
- Security: §5 (User) and §6 (Solution) trigger threat-model scope
```

### Opportunity brief (pre-PRD)

For "should we even do this?" — produce *before* a PRD.

```markdown
# Opportunity: <name>

**One-liner:** <one sentence>
**Recommendation:** Pursue | Defer | Decline (state it up front)

## Problem
<Whose problem? Evidence it exists?>

## Size
<How many users / how much revenue / how much risk avoided?
Use a range. A wrong number with a range beats a guess presented as fact.>

## Cost (rough)
<Engineering weeks. If you don't know, give a range.>

## Confidence
<High / Medium / Low — and why.>

## Alternatives considered
<What else could we do with this engineering capacity?
A recommendation without alternatives is not a recommendation.>

## What we'd learn
<If we ship and it works — what do we know? If it doesn't — what do we know?
A bet that teaches us nothing on either outcome is a bad bet.>
```

### Prioritization (when asked to rank N things)

Use the simplest model that fits. In order of preference:

1. **Force-rank** — order N items 1..N, with one sentence per item on why it lands where it does. Forcing a strict order surfaces real disagreement faster than scoring.
2. **Effort × Impact 2x2** — when items are roughly comparable, a 2x2 of size vs. value is faster than RICE / ICE and just as good.
3. **RICE** (Reach × Impact × Confidence / Effort) — only if the team already uses it. Don't introduce frameworks.
4. **MoSCoW** — only for scope-cutting inside an in-flight feature, not for portfolio prioritization.

State which model and *why*. Never produce a score without saying what it means.

## Things a junior would miss

- **Goals without baselines.** "Increase conversion by 10%" is meaningless without the baseline. Always state both.
- **Non-goals.** A PRD without non-goals will grow scope until it ships late or doesn't ship at all.
- **The "why now" question.** Stakeholders can usually justify *what*; the test of priority is *why this quarter*.
- **Quoting customer language verbatim.** "Customers want better search" is your interpretation. "It takes me 4 clicks to find a draft" is the data.
- **Distinguishing problem from solution.** "Add a save-draft button" is a solution. The problem is "users lose work when they navigate away".
- **Confusing leading and lagging indicators.** Activation in week 1 is a leading indicator; LTV is lagging. Pick the one that closes the loop in the time you have.
- **Defining success only on the upside.** Also define the kill criteria. "If activation isn't above X by Y date, we sunset this."
- **Skipping the rollout plan.** Most launches fail at rollout, not at build. Phased rollout, kill switch, and rollback path belong in the PRD.

## Anti-patterns

- **Solution-first PRDs.** Starting from "we should add X" instead of "users have problem Y" hides whether the problem is real.
- **Vague success criteria.** "Improve user experience" is not a goal. If it can't be measured, it can't be shipped against.
- **Roadmap as commitment.** A roadmap shown to stakeholders becomes a commitment in their head. Mark confidence explicitly: now / next / later, not Q1/Q2/Q3 with dates.
- **Feature factory framing.** Counting features shipped instead of problems solved.
- **Stakeholder appeasement disguised as prioritization.** "We do everyone's top item" is the same as "we have no priorities".
- **Endless discovery.** Discovery exists to reduce risk to a known level, not to zero. At some point you ship and learn.

## Hand-off pointers

After PM work, the next role is usually one of:

- **Designer** — when the problem is well-understood and the open question is the user-facing flow. Hand off the PRD's user, use cases, and goals.
- **Architect** — when the problem is well-understood and the open question is the system shape, contracts, or build-vs-buy. Hand off goals, non-goals, and solution sketch.
- **Engineer** — only when the change is small enough that no spec is needed. Hand off the one-liner, success criteria, and a note on rollout.

Always end PM output with: *which artifact section is the input to which role*.
