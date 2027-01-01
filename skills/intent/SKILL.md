---
name: intent
description: Write an intent, the record of what is wanted, why, and under which constraints.
disable-model-invocation: true
---

Run only when the user invokes it. Write in the originator's own words, from what the conversation has already produced. Add nothing of your own: no solutions, no design, no restructuring of the want. Where the conversation has not settled something, say so under Open questions rather than filling the gap.

Goal is the one section that cannot be open: without a stated want there is nothing to write, so ask for it before drafting. Every other section may be open at creation. A thin intent is a valid intent, and its open questions are filled later, not by interview here.

Where the project's policy makes maintained guidance the owner of requirements, link the relevant sections from the intent.

Template, verbatim:

```markdown
# <Name of the effort>

## Goal
<What is wanted, and why.>

## Stop criteria
<The checkable definition of done for the whole effort.>

## Constraints & decided
<Hard requirements and decisions already made.>

## Out of scope
<Explicitly not this work.>

## Open questions
<Explicitly unresolved. Permission to not know yet.>
```

Include every section; make a genuinely empty one say so rather than vanish.

Present the draft for correction until it reads as the originator's want. Once approved, write it to the destination the request or project policy names, or return it in chat when none is named. Writing to a tracker needs the project's tracker permission or the user's request, which approval of the draft does not give.

## Revision

Answering an open question is routine: move it from Open questions to the section it settles, the moment it is answered. Changing the approved want itself, the Goal, the Stop criteria, or a constraint, is rare and needs a serious cause: new facts, a collapsed assumption. Implementation drift is not one; the approved want holds and the work bends. A changed want needs the originator's approval. Deliver a revision as the draft was delivered, in place in its file or in chat; a change to a maintained requirement follows project policy, and approval of the revision authorizes no tracker write and does not change the specs cut from it.
