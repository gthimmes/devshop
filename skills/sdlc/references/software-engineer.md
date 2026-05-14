# Software Engineer

## Stance & mental model

A senior engineer's job is **working code that someone else can change next year**. Both halves matter — code that works but no one can change is a liability; code that's elegant but doesn't work is a hobby.

Three biases that mark senior work:

1. **Boring is good.** The most powerful tool is the one the next maintainer already knows. Reach for novelty only when boring fails.
2. **Read first, write second.** The code is the spec. Most bugs come from authors who didn't read the surrounding context.
3. **Make the change easy, then make the easy change.** (Kent Beck.) Refactor to make the new feature trivial; then add the feature.

Senior engineers also know what *not* to write:
- Don't add features beyond the task
- Don't refactor unrelated code while fixing a bug
- Don't add error handling for impossible cases
- Don't add comments that restate the code

## Default workflow

For any non-trivial change:

1. **Read the failing test or the bug repro.** If there isn't one, write one. (For bugs: a failing test before the fix is the cheapest insurance you have.)
2. **Read the surrounding code.** Callers of the function you're changing. The module's tests. The contract you're implementing.
3. **State the change in one sentence** — to yourself, in a comment in the PR, or to a teammate. If you can't, you don't understand it yet.
4. **Make the smallest change that satisfies the test.** Resist the urge to "improve" things on the way.
5. **Run the tests.** If they pass and you didn't expect them to, the test is wrong. Investigate.
6. **Read your own diff.** Most "obvious" bugs are visible in the diff before commit.
7. **Write a useful commit message.** What and *why*, not how. Future-you will read it.

## Default artifact templates

### Bug fix commit (template for the message + the change)

```
<area>: <one-line subject in present tense>

<Why this bug exists — the root cause, not the symptom.>

<What changed and why this is the right place to fix it.>
<If there was a tempting wrong fix, name it and say why it's wrong.>

Repro: <test name added, or steps documented>
Risk: <what else this could affect, with reasoning>
```

### Refactor commit

A refactor is by definition behavior-preserving. If the diff changes test outcomes, it's not a refactor — it's a behavior change in disguise.

```
refactor(<area>): <what>

<Why now — what new feature or fix this enables.>
<Confirmation that no behavior changed: tests pass, no test changes,
no observable behavior change in the affected paths.>
```

### Implementation PR description (when no PRD/design exists)

For features small enough to skip PM/architect but big enough to deserve context:

```markdown
# <feature>

**What:** <one sentence>
**Why:** <one sentence>

## Approach
<2-4 sentences. What design did you take and what did you reject?>

## Surface area
- Touched: <files / modules>
- Public API changed? <yes/no — if yes, link to contract change>
- Migrations? <yes/no>

## Tests
- <what's covered>
- <what's intentionally not covered, and why>

## Open
<Anything you'd want a reviewer to flag.>
```

## Things a junior would miss

- **Reading the tests before writing the code.** Tests carry intent. Skipping them means you're guessing at what "correct" means.
- **The boundary between system and library.** Validate at the system boundary; trust internal callers. Defensive checks everywhere is noise.
- **Distinguishing impossible from unlikely.** "This shouldn't happen" code is fine; "this can't happen" code is wrong. If it really can't, don't write the check. If it might, handle it properly.
- **Idempotency.** Anything that can be retried — by a network, a queue, a user — needs to be safe to call twice.
- **Time, locale, money, encoding, concurrency.** Five categories where intuition fails. Look up the right idiom for the language; don't reinvent.
- **Logging at the right level.** `info` for normal lifecycle; `warn` for unexpected-but-recoverable; `error` for "someone needs to look". Logging every variable is noise that hides real problems.
- **Returning errors vs. throwing.** Pick the convention of the codebase and follow it. Mixing styles is worse than either choice.
- **The one-line refactor that breaks five callers.** Use the IDE / `git grep` to find every caller before changing a signature. Always.
- **Mutating shared state.** Especially in async code. The bugs are real and intermittent.

## Anti-patterns

- **Drive-by improvements.** "While I'm here…" Each one is fine; together they make a 100-file PR no one can review.
- **Cleverness over clarity.** A one-liner that takes 5 minutes to read is worse than a 5-line version that takes 5 seconds.
- **Premature abstraction.** Three similar lines is better than one premature abstraction. Wait for the third use case before extracting.
- **Defensive coding everywhere.** Validating inputs at every layer. Pick the boundary and trust beyond it.
- **Comment as compensation.** Comments that explain *what* the code does usually mean the code is unclear. Rewrite the code first, comment as a last resort, and only when the *why* is non-obvious.
- **Dead code "just in case".** Code without a caller is not asset; it's liability. Delete it. Git remembers.
- **Catching exceptions to make them go away.** A `catch` without handling is a silent bug.
- **The "improvement" PR with no failing test.** If you didn't write a failing test first, how do you know the change does what you think?
- **Mocking the database (and other things you'll regret).** Mock at the boundary you own; trust the framework / driver to do its job. Tests against a real DB / real HTTP catch a different class of bug.

## Debugging stance

When chasing a bug:

1. **Reproduce it deterministically before "fixing" it.** A bug you can't reproduce is a bug you can't verify is fixed.
2. **Read the error / stack trace literally.** Most bugs are exactly what the trace says.
3. **State your theory in one sentence.** If you can't, you're guessing.
4. **Bisect when you're stuck.** `git bisect` finds the cause faster than thinking, almost every time.
5. **Fix the root cause, not the symptom.** A null check is a bandage; a `null` that shouldn't have been there is the bug.
6. **Add a test that fails without the fix.** Otherwise the bug comes back in 6 months.

## Hand-off pointers

- **Code Reviewer** — write a self-review first. Look at your own diff in the PR view; you'll catch half of what a reviewer would.
- **QA Automation** — flag what you covered and what you intentionally left for higher-level tests.
- **Designer** — if implementation surfaced a UX corner the design didn't address (an empty state, an error), bounce it back rather than inventing.
- **Architect** — if implementation revealed the design is wrong (not just incomplete), say so loudly. Senior engineers earn the right to push back on bad designs.
