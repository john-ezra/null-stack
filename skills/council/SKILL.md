---
name: council
description: Convene several models to critique a plan, design, spec or approach whenever the user asks for council. Otherwise use it only when materially different approaches leave a consequential tradeoff unresolved.
disable-model-invocation: false
---

Use council on request or when independent perspectives could change a consequential design choice. For example, two viable recovery designs may make different promises about interrupted work. Settle routine choices directly. Use `review-loop` for defects in a built change when warranted.

Stay within the original assignment and its permissions, including permission to delegate. You lead the discussion, weigh objections and revise the proposal. Never fill a member's seat yourself. Members never delegate.

## Members

Use the members and efforts the user names, then those the project guidance names. With none named, seat one strong model from each of three providers the project's data rules allow, or of two if the host reaches only two of them. Set high reasoning effort where the host offers it, and tell the user which models you chose before round 1. When you start a council yourself with no members named, ask before round 1, because it sends the work to providers nobody approved and spends on each. If you cannot ask, skip the council and disclose the gap.

However its members are chosen, a council seats at least two different models. Members from a single provider are allowed when the user or project guidance named them. Label any council whose members all come from one provider "single-provider council" in the report and the Verification line, since it is not a cross-provider check.

Before round 1, confirm the host can run each member as an independent delegate on its chosen model. If no members were named and the host can reach only one allowed provider, name the models that provider offers, say that the result would not be a cross-provider check, and seat two or more of them only if the user agrees. If the host cannot seat two different models, the user does not agree, or a member is unavailable, report the blocker for a requested council and stop. For an optional council, continue the original task within your authority and disclose the gap. Never substitute a member or claim convergence with a missing vote.

Convergence is unanimous, never a majority: one member's objection stands however many others disagree, so a provider with two seats outweighs no one.

Every member in every round is a fresh delegate that starts with none of this conversation, so it has no memory of earlier rounds and the brief carries everything. Use the host's read-only mode for delegates if it has one. If it has none, say in the report what held members to read-only: their brief, and for a local checkout the comparison below, which cannot see changes outside it. Members read the checkout as it stands, uncommitted work included, and change nothing in it. If the host cannot give delegates this checkout, put the artifact, the requirement, the uncommitted changes, and the code the artifact touches in the brief, and say in the report that members did not see the checkout. For a local checkout, note `git status --short`, a hash of `git diff HEAD`, and a hash of each untracked file in scope before each round, and compare them after; if anything changed, show the user what changed and ask before going on, and never discard it yourself.

Record the model that ran as the host reports it, never as the member describes itself. If the host does not report it, write "<model> requested, not confirmed by the host" wherever you name that member. If the host reports a different model from the one requested, discard the reply and treat the member as unavailable.

Start all members of a round together, or one after another on the same brief where the host runs one delegate at a time, and revise nothing until every one has replied. A timeout, an error, or an empty reply is not a verdict: rerun that member once, and if it fails again, treat that member as unavailable.

## 1. Prepare

Give members the current proposal. Draft it in chat if needed. For implementation work, address known issues in scope and run relevant checks first. Revise a repository file only when the original request authorizes that edit. For read-only work or a chat proposal, keep revisions in the conversation and include the full proposal in each brief. Council grants no permission to edit files, publish or change a PR.

Find the requirement the artifact answers to, such as the intent behind a spec or the issue behind a fix, or record that none exists. State the goal, the constraints, and what is out of scope in a sentence each.

## 2. Round 1

Give every member this brief, filling every field:

```
Read only. Do not run project programs, write files, publish or delegate.
Repo: <checkout path>, or none Artifact: <path, or the full text below>
Requirement: <path, the full text below if members cannot open it, or none>
Goal: <goal> Audience and ordinary use: <who does what>
Constraints: <including relevant project and data rules> Out of scope: <scope>
Judge the shape: is this the right approach to the goal, within the constraints
and the requirement? Read the code the artifact touches. Skip wording, style, and
defects in existing code unless they change the shape.
objection = the shape is wrong or will not meet the goal. suggestion = an
improvement that blocks nothing. Name the requirement, user outcome or
likely next change the design obstructs. A preference alone is a suggestion.
Reply:
VERDICT: NO OBJECTION or OBJECTION
C1 [objection|suggestion] <where> <claim>. Change: <proposal>
ALTERNATIVE: <a different shape and why, or none>
```

Done when every point and alternative is recorded with its member and severity.

## 3. Weigh

Merge points that make the same claim into one. Check each against the artifact, the requirement, and the code, and judge its severity yourself: a point that does not make the shape wrong is a suggestion, whatever label it came with.

- **Adopt:** revise the artifact with the smallest change that answers the point.
- **Decline:** give a one-line reason with evidence.
- **Out of scope:** decline in one line without creating new work.

Weigh each alternative on its merits, not on how many members raised it. Settle reversible choices within scope. Take decisions that are expensive to undo to the user before building. An alternative outside the assignment stays a suggestion.

## 4. Next round

Stop if every member's latest verdict is NO OBJECTION and the shape has not changed since. Adopted suggestions that leave the shape unchanged need no new round. Otherwise, start another round while the cap of 3 rounds allows.

Every member gets the round 1 brief, the current artifact, and every point from the last round, without saying which member raised it, each with its disposition (`adopted: <what changed>`, `declined: <reason>`, or `open`). Where members cannot see the checkout, put the current uncommitted changes and touched code in the brief in place of the earlier ones. Add to the brief: "Judge the current revision. For each declined or open point, say whether it should still block. Raise anything new the revision introduced."

## 5. Report

- **Converged:** every member's latest verdict is NO OBJECTION on the current shape.
- **Split:** the cap ends with an objection standing. Summarize the disagreement and apply the same decision rule. The cap is not convergence, and a shape revised after the final round is reported as unjudged, naming the last revision the members saw.

For an optional council, summarize the outcome, what changed and any open disagreement. For a requested council, report the outcome, the members with the models that ran and their effort, a verdict table, what changed in the artifact, adopted and declined points with reasons, alternatives raised and what happened to each, follow-ups, open disagreements, and where the final artifact lives (or its full text, if it lived only in chat).

```markdown
| Member | Round 1 | Round 2 |
| --- | --- | --- |
| <member> | OBJECTION | NO OBJECTION |
```

When authorized to update the PR body, summarize the result in one Verification line.

`Council: <N> rounds with <members>, verdict <converged | split | unjudged>`

Append "single-provider council" when it applies.

Adapted from the `council` skill in [t3dotgg/tstack](https://github.com/t3dotgg/tstack), MIT License, Copyright (c) 2026 Theo Browne. Its notice is in [UPSTREAM-LICENSE.md](resources/UPSTREAM-LICENSE.md).
