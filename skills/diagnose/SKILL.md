---
name: diagnose
description: Find a bug's cause by experiment before fixing it, including failed fixes, flaky failures, regressions, slowdowns, and exceptions or stack traces in project code. Use when asked to debug, diagnose, or fix a bug. Local segfaults and core dumps go to `diagnose-crash` when it is available.
disable-model-invocation: false
---

Run a failure down to a stated cause, with the evidence that selected it, before changing anything to fix it. A local segfault or core dump goes to `diagnose-crash` when the host has that skill; without it, diagnose here.

## Mode

The request decides. Asked to explain or diagnose a failure, the work is **diagnosis-only**: stop at the cause and a recommended repair, make any test or code change the diagnosis needs in a worktree or a scratch directory, and take all of it out before reporting. Asked to fix it, the work is a **repair**: continue through the repair. Neither mode grants authority to commit.

## Reproduce first

Propose no cause until a loop reproduces the failure, unless what the report supplies already shows it, as described below. The loop:

- runs the code the report implicates, through the entry point the report used or one that reaches the same code;
- asserts the reported symptom itself, the specific error, wrong value, or time over threshold, so it is red on the bug and green without it. A nearby failure, the same error on a different path or a different error in the same module, is not the bug;
- finishes in seconds, with time, randomness, the filesystem, and the network pinned wherever they vary between runs and are not the suspect;
- runs unattended.

Run the loop several times: a failure that does not repeat on every run is intermittent. For an intermittent failure, drive the rate up first, by repetition, concurrency, load, or control of the clock, until a change in rate shows in a handful of runs. Record iterations, concurrency, and seed so two runs compare.

When only a person can trigger the failure, give the user a short numbered procedure or a capture script that prints its own instructions, and ask for the complete output pasted back, never a paraphrase. Never run a prompt-driven script yourself in a non-interactive environment: it hangs or answers itself.

When no loop can be built, read what the report already supplies. A core dump, trace, or log that shows the faulting state and the mechanism establishes the cause without a loop. A repair made on that evidence is checked by the strongest means available short of reproduction, and the report says that nothing reproduced the failure. Otherwise stop. Say what you tried and why each attempt failed, and ask for one of an environment that reproduces, a captured artifact (core dump, HAR file, trace, or the log window around the failure), or approval to add temporary tagged telemetry in production.

A report that already pins the faulting line and the mechanism still gets a loop, and needs nothing more: when the loop fails at that line by that mechanism, the report's trace and the red run are the probe that shows the cause. Go straight to the repair, or to the report when the work is diagnosis-only. When the loop does not fail that way, or the repair does not turn it green, investigate.

## Find the cause

- **Reduce before theorizing.** Remove one thing at a time, an input, a caller, a configuration value, and keep each removal that leaves the failure in place, until every remaining part is needed for it.
- **Predict before probing.** Write several competing candidate causes before the first probe, never one theory alone, each with a prediction one probe could refute: "if the cache returns a stale row, `row.updated_at` read at the boundary in `sync()` will be older than the fixture's write." Drop a candidate no observation could refute. Probe first where the probe is cheap and separates the candidates.
- **Inspect before logging.** Read live state with a debugger or REPL where it can reach the moment. Add a log line only where it cannot, at the boundary that separates candidates.
- **Change one condition per experiment,** and take out a change whose prediction failed before the next probe starts.
- **Tag what is temporary.** Start every temporary log message with one tag for the investigation, `DBG-<slug>`, and put it in a comment on every temporary edit, so one `grep` finds them all.
- **A prototype is a lead.** A disposable harness can isolate a mechanism the real path cannot show in a small experiment. Proof still comes from the loop or the real path.
- **Measure a slowdown before touching it.** When the symptom is time, memory, or throughput, run the workload under a profiler, tracer, query planner, or timer and keep the output as the baseline. The dominant measured cost picks the candidates. Keep a change only when the same workload through the same tool shows the difference the prediction named.

The cause is found when one prediction has held and its competitors have failed or been made irrelevant.

## Repair

- A repair that would be expensive to undo once built, such as one that changes stored data, an interface other work relies on, or a dependency, goes to the user first, with the cause and the probe that showed it.
- A repair respects the decisions that the area's requirements and code comments record.
- A change that turns the loop green without a probe that showed why is a workaround. Go back to probing.
- Build the regression test from the reduced case, at the narrowest place that still recreates the callers and sequence the failure needs; `software-design` covers finding that seam. Run it against the unrepaired code and keep the red output, then apply the repair and keep the green. Whether the test stays in the suite is `test-quality`'s bar for kept tests. Below that bar the red-then-green output is the evidence and the test comes out. When no such place exists, write no test and report what in the structure prevents one.
- Then run the original, unreduced scenario through the surface that reported it, and compare the result with the original symptom.

## Clean up and report

Remove every temporary log, edit, harness, and workaround, and confirm that `grep` for the tag finds nothing. In diagnosis-only work, restore every temporary change, including those whose predictions held.

Report the loop's exact invocation and one real run of it, with the failure rate when it is intermittent, the cause in a sentence or two beside the probe that selected it, and anything left unverified. For a repair, add the change, its red-then-green output, and the result of the original scenario. For a diagnosis, add the recommended repair, marked as not implemented. Keep observations apart from untested candidates. "Fixed the bug" is not a cause: when the work is committed or published, the cause goes in the commit message or the pull request body. Say what would have caught the defect earlier, and hand a structural answer, such as a missing seam or coupling that hid the cause, to `software-design`.
