---
name: software-design
description: Design or review code structure using A Philosophy of Software Design. Use when designing or reshaping a module, class, API, interface, or seam, making code testable or AI-navigable, or reviewing complexity in code, diffs, or PRs. Design quality, not bug hunting.
disable-model-invocation: false
---

# A Philosophy of Software Design

Everything here serves one goal: **reduce complexity**. That goal outranks every rule below, every move carries its limit, and the tiebreaker is always total system complexity: best information hiding, fewest dependencies, deepest interfaces.

## The complexity model

**Complexity** is anything about the system's structure that makes it hard to understand and modify. Size, feature count, and sophistication are not complexity. Design for the next reader, not the writer: when a person reading the code gets lost, it is non-obvious, so clarify instead of arguing.

Tie every problem you raise to a symptom and its cause, because the cause picks the fix.

- **Symptoms.** Change amplification: one simple change forces edits in many places. Cognitive load: how much a reader must know to finish a task, which is not line count. Unknown unknowns: it is not obvious what must change or be known, the worst of the three because it surfaces as bugs after the change.
- **Causes.** Dependencies: code that cannot be understood and changed in isolation, fixed by restructuring or hiding. Obscurity: important information that is not visible, fixed by a simpler design first and by names or comments second.

Dependencies cannot all be removed. Reduce their number, then make each survivor obvious: carried in a signature, a shared name, or a type the compiler or a search will catch, never a convention two places must both remember. Eliminate complexity before encapsulating it, since a module that hides removable complexity is interface spent on nothing. Complexity arrives in hundreds of small dependencies and obscurities, so the small ones count. Weigh it by the time developers spend in a part: complexity isolated where nobody reads is almost as good as removed.

## Strategic, not tactical

Working code is not enough: most code is written by extending existing code, so what you leave behind outweighs how fast you finished. The bar for modifying existing code: **when the change is done, the system has the structure it would have had if it had been designed from the start with that change in mind.** Before the first edit, ask whether the current design is still the best one given this change. If not, refactor to the design that is, then make the change on top of it. A flaw on the path of the change gets fixed, since a workaround is a second flaw that hides the first. A flaw beside the path is reported with what fixing it would cost, never fixed unasked and never silently coded around.

Grow the system by abstractions, not by features: the first time a feature needs an abstraction, design it cleanly and whole, not as a minimal special case to generalize later, and not by letting a sequence of tests discover it one passing case at a time. Work in the project's terms: read its domain glossary where one exists and the requirements and code comments that govern the area, and use [MODULE-DESIGN.md](resources/MODULE-DESIGN.md)'s vocabulary for the architecture.

*Too far:* a whole-system design up front. The right structure emerges from real changes to running code, so invest in improvements tied to each change, never a speculative redesign. When a constraint outside the work forces a smaller fix, such as a refactor that would break other teams, find the cleanest design inside that constraint and name the deferred refactor, so the patch does not stand silently.

## Where a design's reasons live

The argument for a design, with what was weighed and rejected, goes in the body of the pull request that makes the change. Its lasting part, a constraint or a non-obvious why the next change must respect, goes in a comment at the seam it governs. A requirement the design creates or changes, or a rule the whole system must respect, goes to the project's requirements home under project policy. An explanation of how several modules fit together goes in a comment at the top of the module that owns the concept, or in the code repository's README when no module does. Where the project keeps decision records, follow its guide. Otherwise write no separate record: a record describes the present, so the next change makes it wrong.

State only reasons and alternatives that were actually weighed. Never reconstruct a motive from today's structure, and name a gap rather than fill it: a guessed reason, once written beside the code, is obeyed as a constraint. When evidence contradicts a stated reason, raise the conflict rather than silently following it or working around it.

## Reference files

Whatever the request, read [MODULE-DESIGN.md](resources/MODULE-DESIGN.md) for depth, information hiding, seam placement, and the brake on over-deepening. Read [DEEPENING.md](resources/DEEPENING.md) when dependencies, adapters, I/O, or testing are in question.

## A narrower question

A question about one module's depth, an interface, a seam, an adapter, or testability gets a narrower answer, without the comparison of shapes or the pass over the red flags: what callers must know now, what the module hides, where the complexity of change or testing spreads, and one recommended structure with the reason it lowers total complexity. Name a competing structure only when the trade-off is real.

## Designing

For a new module or interface, a redesign, or an implementation that changes code structure.

- **Weigh two shapes before committing to one.** Compare at least two interfaces that differ in kind, in reasoning; [DESIGN-IT-TWICE.md](resources/DESIGN-IT-TWICE.md) holds the frame and the comparison. Write the alternatives out, or dispatch subagents for them, only when the user asks. A request that splits a system into major modules compares two decompositions first.
- **Shape the winner.** [DESIGN.md](resources/DESIGN.md) holds the moves and their limits.
- **Weigh two implementations as well,** in reasoning, on simplicity and performance, and expose neither in the interface.
- **Check it before building.** The interface's comment is simple and complete, and the common case asks the least possible of the caller. Check the design against every named flag in [RED-FLAGS.md](resources/RED-FLAGS.md) and each supplemental check that applies. Each one that fires is eliminated, or accepted in so many words because its best fix would add more complexity than it removes.
- **Build only when asked.** Without a request for code changes, stop at the recommendation.
- **Write comments with the code.** A new method's comment comes before its body and a member variable's with its declaration. A declaration that already says everything gets none.
- **Read deviations as evidence.** One extra parameter or unplanned edge case is a requirement the frame missed. A pattern of them, two of the same shape, a cast repeated across call sites, optional fields that always arrive together, or callers each learning the same hidden rule, means the chosen shape is wrong: go back to the constraint and weigh the alternatives again instead of bolting on an escape hatch.
- **Read the whole diff before handing off.** Update every comment the change invalidates, and remove leftover debugging code and unresolved TODO markers.

## Reviewing

A design review of a diff, PR, module, or file is not a bug hunt, and correctness bugs belong to whatever code review the project runs. Deliver findings; apply fixes only when asked.

- **Scope is the modules the changed code lives in,** not only the changed lines.
- **Check every module in scope against every named flag in [RED-FLAGS.md](resources/RED-FLAGS.md) and each supplemental check that applies, and report only those that fire.** A review where none fires reports "No design findings" and is complete.
- **For a diff, ask whether the change clears the strategic bar** or is the smallest patch that bends the design. When a convention nit can be checked mechanically, propose the lint rule or pre-commit check instead of the nit.
- **Each finding is a prompt to redesign.** It names the symptom, the cause behind it, and a concrete alternate design that removes it. Drop a finding whose best fix adds more interface than it removes.
- **Order findings by complexity cost.** A finding is blocking when it names a likely next change the structure makes harder, and a note otherwise.

> Distilled from John Ousterhout, *A Philosophy of Software Design* (2019, v1.01).
