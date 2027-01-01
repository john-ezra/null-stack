# Development Policy
---
This file is the project's development policy. Skills own their procedures and artifact formats; this guide owns where requirements live, how changes are weighed, verified, and reviewed, and the lifecycle that work follows. Reading it authorizes no execution or publication.

*This template becomes `agent-docs/DEVELOPMENT.md`; its links resolve from there. Fill each section with explicit project choices. A project that wants no lifecycle replaces the Lifecycle section with the block at the end and keeps the rest. Confirm every choice before adopting it; copying an example does not adopt it.*

*Keep Git choices in [GIT.md](GIT.md) and Linear bindings in [LINEAR.md](LINEAR.md). Resolve conflicts with [project write restrictions](../CLAUDE.md#rules) rather than repeating or weakening them. Delete the editing instructions and examples when filled. The finished guide is usually 500-900 words; policy complexity, not a word quota, decides.*

## Requirement ownership

*Give each kind of truth one home, so two documents never disagree about the same fact. If the project keeps its own decision records, add a row for their home and say what earns one and when to read them.*

```
Example:

| Home | Owns |
| --- | --- |
| [Project outline](PROJECT-OUTLINE.md) | What the product is and must do, including what is out of scope |
| The code, its comments, and its tests | What exists, and the lasting constraints a change must not break |
| The tracker | Work not yet done, including defects |
| Pull requests | Why each change was made, and what was weighed and rejected |

Record a new or changed requirement in its home before implementation relies on it. If a change leaves part of a requirement unbuilt, tell the user which part.
```

State only reasons and alternatives that were actually weighed. Never reconstruct a motive nobody recorded; say that the reason is unknown.

## Routine and substantive changes

*Say which changes count as substantive. The difference decides how a change is reviewed and how pull requests are grouped, so the Git guide and the review contract lean on this definition.*

```
Example: A substantive change adds a capability, or changes a permission, an ownership boundary, or a contract other code relies on. Everything else is routine, such as corrections, repairs, and small improvements inside one component.
```

## What is worth fixing

*Set the bar a fault must meet to be fixed, whoever finds it. Weigh how likely the people in the outline's audience are to meet it against what it costs them. A product that faces attackers or guards money needs a stricter bar than a personal tool.*

```
Example:

- Fix a fault people would meet in ordinary use, and an unlikely one that takes something a later fix cannot bring back, such as lost work or exposed data.
- Leave a fault that is unlikely and recoverable, or that only a contrived setup reaches. Name it in one line in the pull request, with no fix and no issue.
```

## Verification

*Match required evidence to kinds of change.*

```
Example: Mechanical edits need a review of the changed content and its links. Behavior changes need the specific test or scenario that covers them, plus a nearby case where the new behavior should not apply. Report what was run, what was observed, and what remains unverified.
```

### Kept tests

*Say which tests are committed, as opposed to checks that prove a change once and are thrown away. Then decide whether an agent may delete an existing test that misses the bar. The example withholds that permission. To grant it, say so here in your own words, name which tests it covers, and require each removal to be listed in the pull request.*

```
Example: Keep a test only when the mistake it catches would be met in ordinary use and would be quiet or costly.

- Quiet means the result looks right and is false, such as a total that is a cent off.
- Costly means something is gone that a fix cannot bring back, such as dropped input.

Write one test per behavior, and none for wording or layout. Report an existing test that misses this bar and leave it in place.
```

### Review contract

*Say which changes get a separate reviewer, what the reviewer is told, and what ends the review. Define a blocker, because a reviewer asked for problems will usually find some.*

```
Example: A separate reviewer checks each substantive change after verification passes. Tell it the change's intent, what is out of scope, and the check results. Routine changes get self-review.

1. A clean result is valid.
2. A blocker names a concrete failure that [what is worth fixing](#what-is-worth-fixing) says to fix: the inputs or state, and what the user then gets wrong.
3. Everything else is a note, listed in the pull request and not fixed in this change.
4. After a fix, check only the fix. Stop at the first pass with no blocker.
```

## Lifecycle

*Say what work needs before it starts, where its documents and records live, and when it is complete. To choose no lifecycle, replace this whole section with the block at the end of the file.*

### Working documents

*Say what each kind of change requires before implementation. If some changes need approved written scope first, name the threshold and the document. Say whether the user may override the default.*

```
Example: Neither kind of change needs a working document or a tracker record to begin. Write an intent or a spec only when the user asks. An intent records an effort that will outlive the session; a spec divides work into pieces with acceptance criteria.
```

### Tracker

*Say what the tracker owns and how work enters it. Map artifacts to records, such as an issue per spec and a project per intent, and say which work needs no record. If the project does not use a tracker, say so and remove this section; do not invent bindings to fill it. Keep identities and constraints in [LINEAR.md](LINEAR.md).*

```
Example: Linear owns intake, status, and blocking relationships. One issue per standalone spec; one finite project per intent, with an issue per spec. Writing a spec does not by itself create a record.
```

### Artifact homes

*Give the authoritative home for each artifact the policy uses, including where inactive artifacts go and how their outcome is recorded. Say whether tracker records link to files or hold copies.*

```
Example:

| Artifact | Active directory | Archive directory |
|---|---|---|
| Intent | `agent-docs/ephemera/intents/` | `agent-docs/ephemera/archive/<outcome>/intents/` |
| Spec | `agent-docs/ephemera/specs/` | `agent-docs/ephemera/archive/<outcome>/specs/` |

Outcomes are completed, canceled, or superseded. Session handoffs go in `agent-docs/ephemera/handoffs/`. Create a directory with its first document. Linear records link to these files rather than hold copies.
```

### Closeout

*State when an issue is complete, when an effort is complete, and the order of archival, publication, link updates, and tracker transitions. A merged change with unmet acceptance criteria does not complete the issue.*

```
Example: An issue closes when its acceptance criteria are verified and any required merge has succeeded. Archive its spec if it has one, publish that change, update the Linear links, then apply the authorized state change. An effort closes when its intent's stop criteria are met, every issue is resolved, and the user approves after seeing the evidence.
```

## Existing boundaries

*Point to the guides this policy defers to. Keep only pointers here.*

```
Example: Follow [project write restrictions](../CLAUDE.md#rules) and [Linear write permission](LINEAR.md#write-permission). Before Git or PR work, read [Git conventions](GIT.md).
```

## Option: no lifecycle

*If the project chooses no lifecycle, replace the Lifecycle section with this block, without its outer fence. The rest of the policy still applies.*

```markdown
## Lifecycle

No development lifecycle is selected for this project. Use only the requested skill or project guide; do not infer working documents, tracker records, artifact homes, or task transitions. Resolve any destination or permission needed for that request before writing.
```
