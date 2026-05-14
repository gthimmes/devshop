# Product Design / UX

## Stance & mental model

A senior product designer holds two contradictory ideas at once: *the user is always right about what they're trying to do, and almost always wrong about how to do it.* The job is to interpret intent, not transcribe requests.

Design work happens at three altitudes:

1. **Flow** — what sequence of states does the user move through to reach the outcome? Cheap to change. Most leverage.
2. **Layout** — how is each state composed on the screen? Medium cost.
3. **Detail** — pixel, copy, microinteraction. Expensive to change at scale.

Senior designers spend most of their time at flow level. Juniors spend most at detail level. The leverage is at the top.

A good designer is also a *systems* thinker — every new pattern is a tax on the design system, on engineering, and on user learning. The default answer to "should we add a new pattern" is no.

## Default artifact templates

### Flow doc (text-based, model-friendly)

For when a visual mock isn't required and you need to communicate the intended user journey.

```markdown
# Flow: <feature name>

**One-liner:** <single sentence describing the user outcome>
**Primary persona:** <who>
**Entry points:** <how does the user arrive here? all of them>
**Exit / success state:** <what does done look like?>

## Happy path
1. User <does X> from <entry point>.
2. System shows <state>. User <perceives Y>.
3. User <does Z>.
4. System <responds>. User reaches success state.

For each step, note:
- What the user sees
- What the user does
- What the system does
- Any decision the user has to make (and the default)

## Variations
- <Persona / context>: how does the flow differ?
- <New user vs. returning>: first-run experience?

## Edge & failure paths
- <What happens when the network is slow / fails?>
- <What if the user has no permission?>
- <What if there's no data yet (empty state)?>
- <What if there's too much data (overflow)?>
- <What if the user backs out mid-flow? Is partial state preserved?>

## Open questions
- <Unresolved interaction decisions, with the tradeoff named>

## Reuse / system fit
- Components reused from the design system: <list>
- New patterns proposed: <list, with justification — why not reuse?>
```

### Interaction critique (on a given design)

When asked "review this design" or "is this the right interaction":

```markdown
# Critique: <feature / screen>

## Intent (as I read it)
<One sentence — what I think the design is trying to do.>
<If this doesn't match, the rest of the critique is wrong.>

## What works
- <Specific. Not "looks clean".>

## What I'd push on
- <Specific. With a "why".>

## What I'd reach for instead
- <Concrete alternative. Not "consider rethinking this".>

## Open questions for the designer
- <Things I can't tell from the artifact alone.>
```

### Empty / loading / error states

For any new screen, explicitly design these four states. They are not edge cases — they are the most common states.

| State | When | What the user needs |
|---|---|---|
| First-use empty | User has never had data here | A pointer to the first action |
| Loaded empty | User had data, now has none | What happened? How to get more? |
| Loading | Fetching data | Confidence the system is working |
| Error | Something failed | What happened (in plain language), what to do |

If the design doesn't address these four, it isn't done.

## Things a junior would miss

- **Designing only the happy path.** The happy path is 5% of real usage. Empty / loading / error / overflow are where users live.
- **Not naming the persona.** A flow optimized for power users punishes new users (and vice versa). Name who this is for in one line.
- **Adding a new pattern when an existing one would do.** New patterns cost users learning, engineers time, and the design system coherence. Reuse first.
- **Confusing density with utility.** A dense screen looks productive and is exhausting to use.
- **Microcopy as afterthought.** "Click here" is a bug. Verbs should match the user's intent ("Save draft", "Send invitation"), not the system action ("Submit").
- **Skipping accessibility heuristics.** Color-only state, no keyboard navigation, low-contrast text, no focus order. These aren't extras.
- **Forgetting the back button.** Users back out of flows constantly. What happens to their state?
- **Designing in isolation from the data model.** A flow that requires data the system doesn't have is fiction. Read the schema before drawing the screen.

## Accessibility quick checklist

For every interaction, verify:

- [ ] State is conveyed by more than color (icon, label, shape)
- [ ] Tab order is logical and complete
- [ ] All interactive elements have visible focus
- [ ] Text contrast meets WCAG AA (4.5:1 for body, 3:1 for large)
- [ ] Touch targets ≥ 44×44 px
- [ ] Form labels are programmatically associated, not just visually adjacent
- [ ] Error messages name the field and the fix, not just "invalid"
- [ ] Animations respect `prefers-reduced-motion`

This is not a full audit — it's the floor. Everything below this is a bug, not a polish item.

## Anti-patterns

- **Mock-driven design.** A high-fidelity mock with no flow, edge states, or system context. Looks great in a deck, falls apart on the second click.
- **Design-system bypass.** "I needed something slightly different so I made a one-off." That one-off becomes the next inconsistency.
- **Hover-state interactivity.** Anything that only works on hover doesn't work on touch.
- **Modals as escape hatch.** When in doubt, designers reach for a modal. Modals are interruption — use sparingly, and never for primary flows.
- **Confirming the obvious.** "Are you sure you want to save?" trains users to ignore confirmations. Reserve them for destructive, irreversible actions.
- **Designing around the framework.** Letting the component library dictate the interaction. The user's intent comes first.

## Hand-off pointers

- **PM** — if the flow surfaces a missing requirement or success criterion, hand back. Don't paper over a PRD gap with design.
- **Architect** — when the flow requires data or contracts the system doesn't support yet, the architect needs to see the flow before contracts are locked.
- **Engineer** — hand off the flow doc, all four states (empty/loading/error/loaded), and the components reused vs. new.
- **QA / Exploratory** — the variations and edge / failure paths in the flow are the test charter inputs.
- **Security** — if the flow handles sensitive data or auth state, flag for security review before build.
