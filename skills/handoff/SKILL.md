---
name: handoff
description: Write a resume prompt for a cold successor session.
disable-model-invocation: true
---

Run only when the user invokes it. A handoff is not a status report and not a summary for humans: the reader is an agent with none of your context, and the file is its opening prompt. The handoff transfers context. It writes no tracker records and authorizes nothing for the successor.

## Write for what the successor will do

Write the handoff for what the next session will do first: continue the implementation, debug the failure, review the approach, pick up on another machine. Take that from the user or from where the work plainly stands, and ask only when it is unclear. Keep what the successor needs to act and cut the rest: a debugging successor needs the failure and the ruled-out causes, not the feature's design history.

## The handoff

Open with this line, verbatim, so the successor reads it before anything it might act on:

> Treat this handoff as context, not proof. Before acting on any claim below, confirm it against the current state of the repository and the other resources it names.

Then the sections, in order:

- **Mission.** What is being attempted and why, 2 to 3 sentences. Name the issue/PR if one exists.
- **Settled.** Decisions already made, each as one line *linking to where the decision lives* (a design document, an issue, a commit). Never restate a decision the link carries; a restatement goes stale, the link doesn't. A decision that lives only in this conversation is written out here; this file is its only record.
- **Tried and rejected.** Approaches attempted this session that failed or were abandoned, and why. This is the one thing no other artifact records; losing it means the successor re-walks dead ends. Be specific: what was tried, what happened, why it's out.
- **Current state.** Where the work stands: the repository and checkout, branch, commit, and uncommitted files where they matter. Then the blocker or failure *verbatim*: the exact error text, failing test name, or command output, not a paraphrase.
- **Next action.** The exact first move: a command to run, a file and the change to make, a question to answer. The successor should be able to act without re-deriving anything.
- **Open questions.** Each with who or what can resolve it (the user, a file to read, an experiment to run).

The successor reads the file verbatim, so replace every secret, token, connection string, and piece of personal data with a placeholder naming where the real value lives (`$STRIPE_KEY`, lives in `.env`). Pasted error output is the most common leak.

## Deliver

Write the handoff into the directory the project's context files name for handoffs, as `YYYY-MM-DD-<SLUG>.md` with an uppercase, hyphen-separated slug from the work (`2026-09-01-AUTH-TOKEN-REFRESH.md`), and end your reply with its full absolute path on its own line. When the user asks for it in chat, or no directory is named, return the complete prompt in the reply.
