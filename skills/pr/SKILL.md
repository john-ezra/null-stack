---
name: pr
description: Write pull request titles and bodies, or close out merged work. Use when opening or titling a PR, or recording delivery and closing its linked work after merge.
disable-model-invocation: false
---

Once merged, a pull request's title and body are the permanent record of what changed and why. Write both so a reader who has never seen the conversation needs nothing else.

## Ground

Draft nothing from memory of the work. Read the whole diff against the branch the pull request targets, `git diff <base>...HEAD`, since the body describes everything the reviewer will see. Read the requirement the work delivers against: the issue, spec, or intent found through the pull request's `Issue:` line and linked issues, the issue it was picked up from, the keys in its commits, or a path the user named. Read it with its approved amendments, and follow it to the governing source where project policy names one. With no such source, work from the request and the diff, and invent none. Cite only verification output someone observed, in this session or run now.

## Title

Bare imperative. No type prefixes (`feat:`, `fix:`), no identifiers, no trailing period. It must pass the test:

> if you apply this PR it will …

"Add rate limiting to the login endpoint" passes. "Login fixes", "feat: rate limiting", and "Rate limiting" fail. A PR that carries several small changes names each when there are two, as in "Fix the README's test command and the price rounding", and what they share when there are more.

## Body

Size the body to the change. It carries what the diff cannot show: why the change was needed, what a reviewer would question, and what was observed when it was checked. It never retells the diff or the path taken to the fix.

A small change, about fifty changed lines or fewer with no decision to explain, gets What & why in one or two sentences and Verification in one line, with each check cited once by its command and result. When the work delivers against an issue, the `Issue:` line from the template below leads the body:

```markdown
## What & why

Dates before 1970 exported as blank. `to_iso` now accepts negative timestamps.

## Verification

`bun test export`: 14 pass, 0 fail. The new pre-1970 case failed before the fix.
```

Add Decisions to a small change only for what a reviewer must know and cannot see in the diff, such as a related defect left alone, one line each.

For any other change, use this template, replacing the angle-bracket guidance:

```markdown
Issue: <each issue this work delivers against, as a plain identifier such as `WEB-12`; no closing keyword, so no tracker automation fires. Omit the line when there is no issue.>

## What & why

<1 to 4 sentences: what changed and why it was needed. For several small changes in one PR, one line each.>

## Decisions

<Anything a reviewer would question: the approach chosen over alternatives and the tradeoffs accepted. Name only alternatives that were actually weighed; do not invent a comparison. When a review of the change left notes that were not acted on, list them here, one line each, so they stay with the change. Leave the section out when it would hold nothing.>

## Verification

<What was actually run and what was observed: commands, output, the screenshot compared. Evidence, not assertion: "tests pass" fails this section; "`bun test auth`, 14 pass, 0 fail" passes. Where the work has a spec, one line per acceptance criterion: the check and what it showed.>
```

## After merge

- Confirm on the host that the pull request merged into its intended target, and note the merge commit. An open, approved, or closed-unmerged pull request is not delivered work, and close-out never merges one.
- Read the requirement as [Ground](#ground) finds it, or establish that none exists, and read the shipped diff and the verification evidence either way.
- Write a close-out note naming the pull request and merge commit, how delivery diverged from that requirement if it did, and any criterion left unmet. A merge does not turn unmet scope into completion; that is a scope decision for the user.
- Post the note where the project's tracker policy or the request allows, since a linked issue alone is not permission, then apply only the completion transition they authorize, after any prerequisite project policy sets for it. Without a tracker or permission to write to it, return the note in chat, and create no record just to close one out.
- Read each write back. If the comment landed and the state change did not, report that and do not claim closure.
