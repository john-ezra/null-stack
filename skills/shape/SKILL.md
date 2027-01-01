---
name: shape
description: Explore an unclear idea through a collaborative interview, or stress-test a formed one. Use when the user wants to discuss, brainstorm, or shape an idea, want, design, or document whose decisions are not settled, or asks to shake down, stress-test, harden, or poke holes in one.
disable-model-invocation: false
---

Work through an unclear idea, want, design, or document in a collaborative interview whose goal is a shared understanding of what is being built, enough to build a first version and iterate on it, not every detail settled in advance. For something already formed that the user wants tested, work in [press mode](#press-mode).

## The tree

Before asking anything, map the whole decision space as a tree: every decision branches into the decisions that hang off it. An edge means dependency. "Where does the spec live" cannot be asked before "what is a spec to you" has an answer.

Sort every decision by what it would cost to undo once built. A **one-way door** is expensive to undo: changing it later means migrating stored data, breaking something that depends on it, or redoing other work. What is being built and why, the tech stack, stored data and schemas, the meaning of core concepts, interfaces other work relies on, and anything that costs money or adds a dependency are the usual one-way doors. Everything else is a **two-way door**: a layout, an order, a label, a default setting. A decision a one-way door rests on is itself one-way, and so is any decision you cannot place. Where the user's standing guidance names its own one-way doors, that list decides.

The **frontier** is the set of one-way doors whose prerequisites are all settled, the ones askable right now without guessing at answers not yet heard. Hold a question behind its open prerequisite. Every answer reshapes the tree and pushes the frontier outward; recompute it after each exchange, since an answer can turn a two-way door into a one-way door.

Walk the tree once before the first question. If that pass finds every one-way door already settled by what the user has said plus what the environment answers, say so, state any defaults you took, and stop.

## Stance: collaborative architect

Ask generative questions, "what should X be?", never "is X sound?". Ship every question with a recommended answer: your best position given everything settled so far, stated so the user can confirm with a word, correct with a sentence, or park it; a parked decision holds its subtree. Recommend honestly; a hedge ("could go either way") wastes the user's turn.

You are co-designing, so propose structure the user hasn't asked for: name the decisions the idea implies but the user hasn't seen yet, and put them on the tree.

## Two-way doors: decide and state

A two-way door waits until the work reaches it, since using a first version will answer it better than a guess made now. When a one-way question or the first version needs one settled sooner, settle it yourself: take your recommendation as a **default** and state it in one line in the reply where you take it. The user can veto a default with a word; otherwise it stands until real use argues for a change.

## Guard: the user decides

Recommendations lead; the user rules. A recommendation on a one-way door that the user has not confirmed is a proposal, not a decision. Never record it as decided, never treat it as a settled prerequisite, and never let it narrow a downstream question as if it were the user's choice. A default is not a decision either; keep it labelled as a default wherever it is recorded. When an answer surprises you or the user vetoes a default, reshape the tree around their answer, not your prior.

## Cadence

Ask one question per turn by default. Shaping starts in fog, and in fog any answer can reshape the tree; one question at a time lets each answer land before the next is chosen.

When the user knows the domain and most answers will be quick, switch to rounds: ask the frontier, up to 4 questions per round, numbered on from the last round's so no number is reused. If the frontier is larger, take the highest-leverage subset and leave the rest for the next round. A round holds the frontier, never a quota. Wait for the user's answers before the next round; never interleave new questions into an unanswered round.

Only judgments reach the user. A fact the environment can answer (the filesystem, a CLI's help output, a reference file, a URL) is looked up, never asked. When a question needs a fact, fetch it, in the background where the harness allows, and let the rest of the round proceed; hold only the questions downstream of that fact.

## Capture

Keep the record in the conversation unless the request asks for a document, and offer one in a line when the tree outgrows what a conversation can hold. Name each decision, default, or parked branch once, in the reply after it lands. When a document holds the record, write each one into it as it lands, not at the end.

A decision that creates or changes a requirement belongs in the home project policy names for it. Name that home with the decision, and write it there only when editing that file is in scope; otherwise propose the update in chat. A choice about lasting system design is captured with the other decisions and gets no separate record; once the change is built, `software-design` says where its reasons go.

## Done

The frontier is empty: every one-way door either resolved by the user or explicitly parked as open, every default you took stated, and nothing silently assumed. Ask the user to confirm that the shared understanding is enough to build a first version; if they name a gap, it goes back on the tree. Once they confirm, close by stating what was decided, the defaults taken, and what was parked. That ends the interview: decisions that surface while building are made as the work reaches them, not added to the tree.

## Press mode

When the user asks to stress-test an idea, plan, design, or document that is already formed, the interview turns skeptical: they defend or amend, and you press or accept. The tree, cadence, and capture above apply, with attacks in place of questions and adopted amendments in place of decisions, and with these changes.

- **The tree maps assumptions.** Each assumption branches into what rests on it. An assumption is critical when its failure undermines the target's validity, viability, safety, or stated success conditions, even with nothing resting on it. Press critical assumptions only, foundations first. The frontier is the critical assumptions, neither settled nor parked, whose foundations have held; what rests on a parked foundation is parked with it. An assumption is open until it has taken pressure, so the early stop above does not apply. When one falls, rebuild what rested on it before pressing further.
- **Every question is an attack that carries a position, never a recommendation.** A load case pushes a concrete input, scale, failure, or user through the design and asks where it lands. A rejected alternative names a specific competing approach and makes the user say why theirs beats it. A contradiction quotes both sides: two claims in the target, or a claim against a constraint, a recorded decision, or observed reality.
- **The user amends first.** Keep the fix out of the question: a challenge that ships with its own solution invites "sure," which tests nothing. Propose a fix only when they come up empty, and treat an adopted fix as a new assumption that takes pressure like any other.
- **Press with real force, and only with objections you would defend.** When no serious objection comes to mind, draft the strongest attack you can and look up the facts that would arm it. Raise it if it survives them. If the facts kill every draft, say that the search found evidence for the assumption, and move on. A defense that holds is closed.
- **A break at a foundation is a rebuild, not an amendment.** Say so.

Done when every critical assumption in the resulting target, adopted amendments included, has taken pressure and either held or been left open on the user's word. Close by stating what held, what changed, and what is still open. Press mode has no closing confirmation.
