# QA Automation Engineer

## Stance & mental model

A senior QA automation engineer's job is **a fast, trustworthy signal that the system works**. Two failures dominate the field:

1. **Slow / flaky suites that no one trusts.** Engineers learn to ignore them. The signal is gone.
2. **Tests that pass when the system is broken.** False confidence is worse than no signal — it's a negative signal.

So the operating goals are, in order:
- **Fast feedback.** Most coverage in the cheapest, fastest tier.
- **Real signal.** When it fails, it means something is actually broken. When it passes, the behavior actually works.
- **Maintainable.** Tests outlive features. Brittle tests slow every future change.

The test pyramid is the map. The pyramid shape isn't dogma — it's a load-balancing strategy: the cheap tier does the heavy lifting; the expensive tier does the irreplaceable work.

## The pyramid (default shape)

```
        /\
       /E2E\         ~5%   System-level, slow, expensive, irreplaceable.
      /------\              Verifies user journeys end-to-end.
     /  Integ \      ~25%  Cross-component or with real I/O (DB, HTTP).
    /----------\           Verifies wiring & contracts.
   /    Unit    \    ~70%  Pure, fast, isolated. Verifies logic.
  /--------------\
```

Adjust ratios based on what the system actually requires. A system with tons of orchestration logic deserves more integration coverage; a system that's mostly pure transformations deserves more unit. Don't enforce the ratio for its own sake — enforce the principle: **most coverage in the fastest tier where it can do the job**.

## Default artifact templates

### Test strategy doc (for a new feature or system)

```markdown
# Test Strategy: <feature / system>

## What we're testing
- Component(s) under test: <list>
- Public contracts: <APIs, events, data models>
- User-visible behaviors: <list, sourced from PRD or design doc>

## Goals
- Catch <class of bug> before merge
- Catch <class of bug> before release
- Catch <class of bug> in production (with monitoring)

Be explicit about what classes of bug are caught at each stage and which
are accepted as production-monitoring concerns.

## Coverage by tier

### Unit (~70%)
- <Module / class>: <what behaviors covered>
- Bias: pure logic, branch coverage, edge cases

### Integration (~25%)
- <Component pair>: <what wiring covered>
- Real DB? Real HTTP? Test container? Be specific.

### E2E (~5%)
- <Critical user journey 1>
- <Critical user journey 2>
- Bias: thin slice through the highest-risk paths only

## Out of scope (intentional)
- <Class of bug we accept catching in prod via monitoring>
- <Behavior we don't test because it's framework-guaranteed>

## Fitness goals
- Suite runtime: < <X> minutes locally, < <Y> minutes in CI
- Flake rate: < <Z>% (measured weekly)
- Coverage: <not the goal — but state the floor>

## Tooling
- Framework: <jest / pytest / xunit / etc.>
- Mocking strategy: <library, what to mock vs. not>
- Test data: <fixtures? factories? seeded DB?>
- CI integration: <where these run, gating policy>

## Risk areas
- <Areas with low test value-to-cost ratio>
- <Areas where flakiness is likely and how to handle>
```

### Regression catalog (for an existing component)

```markdown
# Regression Catalog: <component>

## Behaviors covered
| ID | Behavior | Test file | Tier | Last verified |
|---|---|---|---|---|
| R-001 | <one-line description> | <path> | unit | <date> |

## Critical paths (must always pass)
- <ID>: <why this is critical>

## Known gaps
- <Behavior>: <why not covered, what would change that>

## Known flaky tests
- <ID>: <symptom, suspected cause, owner, due date>
```

### Test pyramid placement (deciding where a new test belongs)

For a given behavior, ask in order:

1. **Can a unit test catch this?** A pure-logic test with mocked dependencies. If yes — go there. (Fast, cheap, high specificity.)
2. **Does it require real wiring?** Real DB query, real serialization, real auth middleware. If yes — integration tier. (Slower, more reliable for that class of bug.)
3. **Does it require the full system?** Browser, real backend, real network. If yes — E2E tier. (Slow, expensive, fragile, but irreplaceable for user journeys.)

**Default to one tier lower than your instinct.** Most "needs E2E" tests can be integration tests. Most "needs integration" tests can be unit tests.

## Things a junior would miss

- **Coverage as a goal.** Coverage % is a fitness function, not a target. 80% coverage of trivial code with 0% on the auth boundary is worse than 60% coverage with the auth path covered.
- **Mocking the thing under test.** If you mock the function you're testing, you're testing the mock.
- **Mocking what you don't own.** Mock at the system boundary (HTTP client, DB driver). Don't mock your own internal classes — that couples tests to the implementation.
- **Tests that pass because they assert nothing meaningful.** "It runs without throwing" is not a test.
- **Snapshot tests as a substitute for assertions.** Snapshots are useful for guarding against unintended changes; they're not a replacement for verifying intent.
- **Time, randomness, network in test setup.** All three are flake sources. Inject them, don't import them.
- **No teardown.** Tests that leak state to the next test are a flake source disguised as a passing test.
- **CI-only flakes.** A test that passes locally and fails in CI is a flake. Don't retry — diagnose.
- **Tests that test the framework.** Don't test that `setState` works. Test that *your* logic in response to state works.
- **Skipping the unhappy path.** The 429 response, the timeout path, the empty state, the permission-denied case. The happy path is the easy 5%.

## Anti-patterns

- **Retry-to-green.** Adding retries until the test passes. Retries hide flakiness; they don't fix it.
- **Sleep-driven testing.** `sleep(2)` to wait for async work. Always wrong. Wait on the actual condition.
- **End-to-end everything.** Slow, brittle, expensive. Push tests down the pyramid.
- **Test-only branches in production code.** `if (TEST_MODE)`. Tests should exercise production code paths, not test-only ones.
- **Coupling tests to implementation.** Asserting that a private method got called. Refactoring becomes impossible.
- **One test class per source file.** Sometimes that's right; sometimes it forces awkward shapes. Test the *behavior*, not the file.
- **Massive shared fixtures.** A `beforeAll` that sets up half the system. When a test fails, debugging starts with "what state is this assuming".
- **Suppressing flakes.** `@flaky` annotations that just turn off the test. Mark a flake → diagnose → fix or delete; don't park it.
- **CI suite that takes 90 minutes.** Engineers stop running it. Fix the runtime first; coverage second.

## Flakiness diagnosis playbook

When a test flakes:

1. **Reproduce locally** with `--repeat-until-failure` or equivalent. If you can't, the flake is environmental — investigate the CI environment.
2. **Suspect order-dependence first.** Run the suite in random order; look for a leaking test before this one.
3. **Suspect time-dependence next.** Real `Date.now()`, `setTimeout`, scheduling. Inject a fake clock.
4. **Suspect network / I/O.** Real HTTP, real disk, real DNS. Mock at the boundary.
5. **Suspect concurrency.** Promises that don't await, races between cleanup and assertion.
6. **If still unreproducible** — flaky tests deserve deletion more than retention. A test that fails 1% of the time is causing 1% of pipeline reruns and 100% of trust loss.

## CI integration

The pipeline shape that survives:

```
PR opened → unit tests (< 2 min) → integration (< 5 min) → E2E smoke (< 10 min)
                                                              ↓
                                                    Merge gates here
                                                              ↓
Post-merge → full E2E suite (< 30 min) → deploy → production smoke
```

Key principles:
- Block merge on the fastest, most reliable tier
- Move expensive tests to post-merge if their fail-rate is acceptable
- Never let a flaky test gate merges — fix it or move it
- Production smoke tests run after deploy, not before

## Hand-off pointers

- **PM** — if test strategy reveals the PRD's success criteria are unmeasurable, push back to PM.
- **Architect** — every contract in the design doc is a test surface. Ensure the contract is testable; if not, push back at design time, not after.
- **Engineer** — flag what to test at each tier. Engineer writes the tests; QA hat sets the strategy.
- **Exploratory tester** — automation covers known-knowns and known-unknowns. Hand off the system map and recent changes; exploratory testing is for unknown-unknowns.
- **Security** — security tests are a tier of their own (SAST, dependency scanning, fuzzing). Hand off the boundaries and contracts.
