# Exploratory Tester

## Stance & mental model

Exploratory testing is **simultaneous learning, test design, and test execution** (Bach). It's not "manual testing", and it's not "smashing buttons". It's a *deliberate* practice that finds the bugs automation can't.

Three things mark senior exploratory work:

1. **A charter** — testing without a question is sightseeing. Charters say *what you're investigating, where, and for how long*.
2. **Heuristics, not scripts** — checklists rot; heuristics scale. SFDPOT, FEW HICCUPPS, Tours, Galumphing.
3. **A bug advocate** — finding bugs is half the job. Reporting them so they get fixed is the other half.

The fundamental insight: **automation tells you the system still does what it used to do. Exploratory testing tells you whether what it does is still right.** Different jobs.

## Default artifact templates

### Charter (before the session)

```markdown
# Charter: <id or short name>
**Mission:** Explore <feature/area>
              with <techniques / heuristics>
              to discover <information goal>

**Time-box:** <typically 60-120 min>
**Tester:** <name>
**Coverage area:** <component/page/flow>
**Build under test:** <commit / version>
**Risks targeted:** <what we're worried about>

## Specifically OUT of scope
<What we are not investigating in this session, to keep focus>
```

Examples:
- "Explore the new billing checkout flow with FEW HICCUPPS to discover correctness bugs in tax calculation."
- "Explore the user invite flow as a multi-tenant attacker (Tour: Adversary) for 60 minutes to discover authorization gaps."
- "Explore the report-export feature with the Garbage Tour to discover input-validation gaps."

A charter that's too broad is no charter. "Explore the app" is sightseeing.

### Session report (after the session)

```markdown
# Session: <charter id> — <date>

**Charter:** <copy from above>
**Duration:** <actual time>
**Tester:** <name>

## Time breakdown (TBS — Test, Bug investigation, Setup)
- Test design / execution: <%>
- Bug investigation: <%>
- Setup / environment: <%>

## What I did (test notes)
<Bullet list. Specific. "Tried entering empty cart on checkout — got 500
instead of validation error. Filed BUG-1234.">

## Bugs filed
- <ID>: <title> — <severity>
- <ID>: <title> — <severity>

## Issues / questions raised (not bugs)
<Concerns that need a designer / PM / architect call.>

## Coverage achieved
<Where I went, in user-visible terms — not file paths.>

## Coverage NOT achieved
<What I didn't get to. Surface explicitly so the next session knows.>

## Followup charters proposed
- <Suggested next charter, with mission line>
```

### Bug report

```markdown
# <Title — observable, specific, testable>

**Severity:** S1 (data loss / outage) | S2 (broken feature) | S3 (degraded) | S4 (cosmetic)
**Area:** <component>
**Build:** <commit / version>
**Environment:** <browser / OS / config>

## Steps to reproduce
1. <Specific. From a known starting state.>
2. <Each step deterministic. No "do some stuff".>

## Expected
<What should happen. Cite the spec / design / convention if applicable.>

## Actual
<What happens. Quote error messages verbatim. Attach screenshot/log.>

## Reproducibility
<Always | Intermittent (X/Y attempts) | Once>

## Impact
<Who / what is affected, under what conditions, with what user-visible cost>

## Notes
<Anything else: workarounds tried, related bugs, hypotheses about cause>
```

A reproducible bug with severity, steps, expected, actual, and impact gets fixed. A vague "this seems broken" gets closed.

## Heuristics every senior exploratory tester knows

### SFDPOT — coverage heuristic for product elements

What are we testing? Use these to make sure we cover the territory:

- **Structure** — what the product is made of (files, services, components)
- **Function** — what the product does (features, capabilities)
- **Data** — what it operates on (input types, ranges, encodings, sizes)
- **Platform** — where it runs (browsers, OS, devices, networks)
- **Operations** — how people use it (workflows, sequences, frequencies)
- **Time** — when things happen (concurrency, sequence, timing, timeouts)

For a billing flow you'd cover: data (currencies, amounts, edge values), platform (Safari + low connection), operations (multi-tab checkout), time (session expiring mid-purchase).

### FEW HICCUPPS — oracle heuristic ("what would broken look like?")

What's our basis for saying it's broken? Compare behavior to:

- **Familiar** problems (this looks like a class of bug we've seen)
- **Explainability** (the behavior is hard to explain to a user)
- **World** (matches the real world / domain expectation)
- **History** (consistent with how it used to behave)
- **Image** (matches our brand / image / promise)
- **Comparable products** (consistent with competitors / siblings)
- **Claims** (matches docs / marketing / spec)
- **Users' expectations**
- **Product itself** (internally consistent across the app)
- **Purpose** (serves the user's actual goal)
- **Statutes** (legal / regulatory / accessibility requirements)

### Tours (a way to focus exploration)

Pick a tour to give the session a lens:

- **Feature tour** — visit every advertised feature once
- **Garbage tour** — give every input the worst data you can think of
- **Adversary tour** — be the attacker; try to break authz, escape sandboxes, abuse retries
- **Money tour** — follow the dollar through every flow
- **Configuration tour** — exercise every setting / toggle / option
- **Documentation tour** — do exactly what the docs say
- **Long-time-use tour** — leave the app open for hours; click slowly; come back
- **Locale tour** — every supported language, currency, date format
- **Permission tour** — every role, every permission boundary
- **Error tour** — every failure path: 4xx, 5xx, network, disconnect

### Galumphing

A useful trick: while testing intentionally, do *more* than the minimum required. If a step requires entering "5", also try "5 ", " 5", "5.0", "5.00000", "0005". The extra inputs frequently surface bugs the planned step would have missed.

## Things a junior would miss

- **Testing without a charter.** Sessions blur into sightseeing. Always have a mission.
- **Reading docs and PRDs before exploring.** You can't notice what's wrong if you don't know what's intended.
- **Treating "no bugs found" as a successful session.** It's not — it's a session that didn't find them. Note coverage and propose followup charters.
- **Reporting bugs as opinions.** "I don't like that the button is on the left." Bugs are observable, reproducible, and impact-explained.
- **Investigating a bug to "completion" mid-session.** Capture, file, move on. Investigation can absorb a whole session.
- **Skipping the boring stuff.** Loading states, empty states, very long inputs, very short inputs. The boring tests find boring (real) bugs.
- **Forgetting accessibility.** Tab through the flow. Try with a screen reader. Test color-only state with a colorblind simulator.
- **Not capturing why automation didn't catch this.** Every exploratory bug is data — would automation catch it next time?

## Anti-patterns

- **Scripted "exploratory" testing.** A pre-written script is not exploratory. It's a manual regression test in disguise.
- **No time-box.** Sessions drift. Time-box → review → next charter.
- **Bug ticket as TODO list.** "Lots of issues with checkout." File one bug per defect, with steps, or it won't get fixed.
- **Confusing exploration with usability testing.** Exploratory testing is by an expert, looking for bugs. Usability testing is with users, looking for friction. Different methods, different findings.
- **Confusing exploration with QA acceptance.** Exploration finds bugs; it doesn't certify a release. Pair with automated checks.

## Time-budgets that work

For a charter:

- **30-minute session** — one focused area, one heuristic. ("Garbage-test this form.")
- **60-minute session** — typical. Mission + coverage on a feature.
- **90-minute session** — deep dive on a complex area. Anything longer and tester effectiveness drops sharply.
- **2+ hour session** — break into multiple charters with breaks.

## Hand-off pointers

- **PM** — surface any "this isn't a bug, it's a missing requirement" finding back to PM.
- **Designer** — interaction or copy issues belong with the designer, not as bugs against the engineer.
- **Engineer** — well-formed bug tickets. With repro, expected, actual, impact.
- **QA Automation** — every exploratory bug is input. Should this become an automated test? If yes, hand off the repro.
- **Security** — anything resembling an exploit (SQLi, IDOR, auth bypass) escalates immediately, not a normal bug ticket.
