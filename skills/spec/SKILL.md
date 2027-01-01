---
name: spec
description: Write specs that cut an intent or an approved requirement into slices with acceptance criteria.
disable-model-invocation: true
---

Run only when the user invokes it. A spec says what one slice delivers and how to check it, nothing more. How a slice gets built is the builder's to work out from the code, and no document records it.

## Ground in the source

For intent-backed work, read the intent, then the existing specs and what blocks what. For standalone work, read the report, issue, or requirement, and confirm the requirement with the user unless they have already approved it; a standalone spec needs neither an intent nor a project. Where the project's policy makes maintained guidance the owner of requirements, follow the source to that guidance and slice from it.

## Slice the frontier

The frontier is the work whose blockers are done or absent.

- **Slice vertically.** Each spec delivers a narrow, complete, independently verifiable path through the work, sized for one session of implementation and verification. Split outcomes that can be delivered separately.
- **Justify a larger slice.** When dependencies or verification force a larger coordinated change, say why beside the breakdown and tie the acceptance criteria to the final observable outcome. Disconnected scaffolding or a passing intermediate check is not a deliverable.
- **Slice finely only at the frontier.** Work behind an unfinished blocker stays a placeholder, a title and a sentence, until the frontier reaches it. So does work that depends on an open question in the source.
- **A spec is malleable until it is picked up.** Split, merge, re-scope, or kill it freely.

## Keep the blocking order honest

State the blocking order once, outside the spec bodies. When a slice is split, merged, re-scoped, or removed, give each dependent the specific slice that supplies what it needs, and reassess the original slice's own blockers against each new slice; a dependency on a placeholder meant all of it, so never retarget dependents wholesale to the first new slice. A canceled or superseded blocker is not evidence that its deliverable exists. The order you present has no cycles, and no dependent can start while a deliverable it needs is missing.

## Write and approve

Write each frontier slice from the template and present the set once for approval: the specs with their criteria, the placeholders, and the blocking order with each changed edge.

```markdown
# <What this slice delivers, in one imperative sentence>

Source: <link or reference to the intent or approved standalone report or requirement>

## Delivers

<What exists and works when this slice is done: the observable result, 1 to 3 sentences.>

## Acceptance criteria

- <Checkable condition an implementer can verify.>
- <...>
```

Every spec carries its `Source:` line. Where maintained guidance owns the requirements, reference its relevant sections and the approved revision too.

Once approved, write the specs to the destination the request or project policy names, or return them in chat when none is named. Publishing to a tracker needs the project's tracker permission or the user's request. Approving the specs alone grants neither.

When publishing, read the current issue before replacing its body and preserve unrelated edits and approved amendments. Check dependencies in both directions. Add and verify replacement blockers before removing obsolete links so no dependent appears ready too early. If that order would create a cycle, stop and report it. Read back the result. After a partial failure, reconcile what landed before retrying and report completed and outstanding writes separately.

## After pickup

Pickup freezes what a slice delivers. Only the user's scope decision changes it; implementation difficulty or a changed route does not. A detail of look or behavior inside a criterion that the user's standing guidance leaves to the builder is settled and stated in the pull request, and does not reopen the spec.

- **Put the difference to the user:** the affected deliverables and criteria, the proposed change, and its cause. Until they decide, the contract stands, and a criterion that cannot be met is reported, not dropped.
- **Record an approved change below the original, never over it.** An amendment is dated and numbered, gives the reason, the change's source, and a reference to the user's approval, and states each added, removed, or replaced requirement with the wording before and after. Requirements it does not mention still apply.
- **A replaced slice keeps its text** and gains a dated note pointing to its replacements, the change's source, and the user's approval; each replacement names its predecessor.
- **Follow-on work is new specs.** The original still owes every criterion; moving an unmet one into follow-on work takes an amendment.

When the change alters the source intent or requirement, settle that with the user too. Then reconcile the blocking order and take the amendment or new specs through [Write and approve](#write-and-approve); a scope decision alone authorizes no tracker write.
