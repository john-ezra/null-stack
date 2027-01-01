---
name: test-quality
description: Pick, write, review, and prune tests so the suite guards what callers rely on. Use when asked whether something needs a test, to write or review tests, to add a regression test for a bug, to judge a suite, or to work test-first.
disable-model-invocation: false
---

Each kept test names the promise it guards and the one mistake it would catch, and stays green through any change that keeps that promise. Where a production seam, port, or adapter belongs is `software-design`'s decision, never a side effect of wanting a test.

## Checks and kept tests

A test does one of two jobs. A check shows that a change works while it is being built. It may be a test, a script, or a run of the program, as many as the proof needs, and it is held to one standard: it fails when the change is wrong. A kept test pins a behavior against later changes, and it is the only kind committed. A check becomes a kept test only by passing the bar below, and then the rules under [A kept test](#a-kept-test) shape it. Remove every other check before the commit, and report what was run in words enough to run it again.

The bar is that the mistake the test catches is one someone would meet in ordinary use and, if shipped, would be quiet or costly.

- **Quiet.** The result looks right and is false, so people go on trusting it: a total a cent off, a due date a day late, a record missing from a list too long or too changing to know by heart.
- **Costly.** By the time anyone sees it, something is gone that a fix cannot bring back: input dropped, stored data migrated wrongly, a message never sent, a secret exposed.

A mistake that is plain to see and that a fix puts right gets no kept test, however seldom anyone uses that part: a label's wording, a layout, the order of a short list, a control that visibly does nothing. Neither does a mistake that only a contrived setup reaches, however costly: timing nobody could hit twice, a file edited by hand, an input no user sends. Where one mistake shows both a false value and a wrong look, the kept test asserts the value. A request to add tests asks for this judgment: when nothing passes the bar, say so with the checks that proved the code, and keep a test only if the user still wants one. Where the project's guidance sets its own bar for kept tests, that bar decides instead.

## Reviewing without changing

Asked to review tests, judge a suite, or say whether something needs a test, change nothing: no test edits, no source edits, no deletions, no mistake planted in the code under test. Run the suite where what is red and green bears on the judgment. Hold each test to the bar and the rules below, and report each failure as a finding. Where a rule calls for proof by planting a mistake, give the prediction instead: the mistake the test would survive and the assertion that lets it. Edits wait for a request.

## Deletion gate

Delete an existing test only when the user asked for pruning within its scope, approved that candidate for removal, or wrote standing consent that covers it into their global guidance or the project's. A request to add or change tests does not cover removing others. Without that authority, report removal candidates with their reasons and leave them in place; they do not hold up the requested work. When the requested change turns a candidate red, read why first, because a behavior changed by accident is a mistake to fix. Otherwise, without authority to remove it, make the smallest edit that turns it green and report it as a candidate. Checks, proposed tests, and tests added during this task are yours to remove.

## A kept test

- **Name the promise and the mistake.** Say what a caller can rely on and the spec, issue, documentation, or existing test that establishes it, the one concrete mistake the test exists to catch ("the cap check uses `<` instead of `<=`"), and the observation that tells the two apart. Drop a proposed test that cannot name a distinct promise and a believable mistake, or whose mistake misses the bar. When the promise is unclear because the interface's shape is unchosen, stop before inventing behavior to test: the product question goes to the user, through `shape` when it needs talking through, and the interface question to `software-design`.
- **Start where the work started.** For a defect, the reported failure is the first candidate. For a feature or interface change, the candidates cover the changed public behavior, never the steps of the implementation. Then look where a caller could notice a believable mistake: limits, precedence between competing rules, ordering, state transitions, the errors callers must handle, and commitments to older callers or formats. No two kept tests guard the same risk.
- **Leave out what no caller relies on.** Private helpers, structural wiring, incidental defaults, and construction that echoes its own arguments get no test unless the thing is itself an external commitment. An unexecuted line in a coverage report is no argument for any particular test, though an enforced threshold is still met.
- **Observe through the caller's interface.** Call the subject through the narrowest stable interface a real client uses that still exercises the whole promise, and observe only what the contract documents: the return value, the error, or a promised external effect such as a persisted row, an emitted message, or an outgoing request. An effect the code happens to produce is not a promise. A promise visible only through private state, a deep import, or a seam that does not exist is a design question for `software-design`, never answered with a test-only hook, an injected dependency, or an adapter added for the test.
- **Take the expected value from somewhere else.** Set up the least data under which the named mistake and the correct behavior give different answers, and take the expected side from a source other than the code under test. Confirm any library or runtime behavior the test rests on before relying on it. Assert one precise outcome, and name the test for the behavior it protects.
- **Keep it green through harmless change.** Name the changes that would turn the test red, such as a refactor, a copy edit, or a new field. If one of them keeps the promise, tighten the test until none does, or do not keep it.
- **Keep collaborators as real as stays deterministic.** A double supplies an input from outside or captures an effect the contract promises to the outside. It never proves that internal methods called each other, and never restates the logic under test.
- **Prove the test can fail.** Run the changed test and the relevant suite. For a test written after its implementation and not watched failing on the mistake it names, or one whose sensitivity you doubt, put that mistake into the source, watch the test fail, restore the source, and watch it pass. A test that stays green under its own mistake is not kept, and an existing one goes through the deletion gate.
- **Test-first orders the work, it does not choose the design.** When asked to work test-first, settle the interface before the first test, watch the test fail for the expected reason, then implement until it passes, and finish the structure while it is in hand.

When a focused failing test would cost disproportionate harness work, fragile doubles, state that exists only in production, or an assertion less faithful than the failure the user saw, say so before touching source and prove the change with the strongest check available instead.

Read [ASSERTIONS.md](resources/ASSERTIONS.md) when writing or judging assertions or case tables; it holds the shape each kind needs. Read [DOUBLES.md](resources/DOUBLES.md) when the behavior crosses I/O or a collaborator you could control.

## Report

For tests added or changed, say what each guards and why its mistake passes the bar, which checks were run and thrown away, and how each test was shown to fail. For a review, give the findings and the mistake each faulted test is predicted to survive. Either way, give the commands run with their actual results, and each existing test removed or left as a candidate, with its reason and, for a removal, what authorized it.
