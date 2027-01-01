---
name: conformance
description: Audit a change set against the requirements that originated it. Not a code review; never run unasked.
disable-model-invocation: true
---

Run only when the user invokes it. This is a read-only audit of whether a change set does what its originating requirements asked, no more and no less. Code quality, style, security, test adequacy, and general defects belong to the repository's ordinary review. Fix nothing, propose no fixes, and never reconstruct requirements the sources do not state.

## Pin the comparison

The user supplies the base as a commit, branch, tag, or revision expression. With none, ask; never guess a base. Resolve the base and `HEAD` once to full commit IDs, along with their merge base, and use those IDs for everything after, even if a branch moves:

- the audited change is `git diff <merge-base-oid> <target-oid>`, and its commits are `git log <base-oid>..<target-oid>`;
- implementation is read only from the target commit, unchanged files included, with `git show <target-oid>:<path>` and `git grep -n -e '<pattern>' <target-oid>`, never from the checkout.

A reference that does not resolve, or an empty diff, is reported as that and ends the audit. Uncommitted work is outside it; say so when the user asked about their working state.

## Establish the sources

The sources are the contracts that originated the work: the issues the commits deliver against, a spec or requirement document the user names, a confirmed intent. Commit messages and the pull request body can point at a source and are never one. Where the project's policy makes maintained guidance the owner of requirements, follow working documents to that guidance and the revision that governed the work.

- **Collect every reference on the change:** issue keys, trailers, and `Fixes #N` lines across the pinned commits, the pull request's `Issue:` line and linked issues, and any issue key in the audited branch's name. Look up the pull request by the audited branch's name, never by whatever branch is checked out later, and by an established pull request or issue identifier when the target is detached. Read each source in full. A reference is a source only when the commits deliver against it.
- **An amending comment governs only when the project's policy counts it approved.** Otherwise it is an unconfirmed source for the user to settle.
- **Search the filesystem for local requirement documents,** since they may be untracked or ignored: `agent-docs/`, then `docs/`, `specs/`, `design/`, `rfcs/`, root-level Markdown, and the workspace when the repository is its submodule. A match by name is a candidate until a provenance link or the user confirms it.
- **Ask when the set is unclear** or sources conflict with nothing to settle them. With no source established, report that and stop.

## Compare

Give one read-only delegate the repository path, the three commit IDs, the pinned commands with the rule that implementation is read only from the target commit, and every source in full, never a summary. Ask for candidates in three classes only:

1. **Omitted or partial.** A stated requirement the resulting implementation does not meet, or meets incompletely.
2. **Unrequested.** Behavior the diff adds that no requirement asked for, however well built.
3. **Incorrect.** A requirement implemented in a way that contradicts what it states.

Each candidate quotes its requirement in full with its source and location, and cites the diff hunk, or for an omission the places searched at the target commit and what the searches returned. When no delegate is available, make this pass yourself and say so in the report.

## Confirm every candidate

A candidate is confirmed against the requirement's text and the pinned evidence, or it is dropped without mention.

- **The citation is an operative requirement,** reread in context: not background, an example, a rejected alternative, an open question, or deferred work. Read it as any governing amendment or other source qualifies it.
- **An omission survives a search** of the whole pinned diff and the implementation at the target commit. Another file, a config entry, a migration, or unchanged code may already carry the behavior.
- **Unrequested behavior is checked against the whole source set and is new,** not moved or renamed: `git diff -M -w <merge-base-oid> <target-oid> -- <file>`, and `git grep` for a distinctive line at the merge base.
- **A contradiction is with the requirement's text,** not with how you would have built it.
- **A stated builder choice is not a finding.** Where the project's guidance leaves a detail of look or behavior to the builder and the pull request states the departure, list it apart as a builder choice awaiting the pull request's ruling.

Conformance is a claim too. Before reporting it, check every acceptance criterion in the source set yourself against the pinned evidence; the delegate's silence on one is not evidence.

## Report

Order findings by impact; at comparable impact, omitted or incorrect outranks unrequested.

```markdown
Verdict: <one line: N findings against <source identifiers>, or conforms>
Sources: <each source's identifier, location, amendments, and provenance>
Base: <full base-oid>; target: <full target-oid>; merge base: <full merge-base-oid>

## Findings

1. <Omitted | Partial | Unrequested | Incorrect>. <one line naming the disagreement>
   Requirement: "<the requirement quoted in full, enough to keep its meaning>" (<source identifier, section or comment>)
   Change: <what the diff does, or what the resulting implementation fails to do, one or two sentences>
   Evidence: <file and pinned-diff hunk, or for an omission the locations searched at the target commit and the results>
```

A citation shortened until it loses a condition is a misquote. With no confirmed findings, replace the findings section with one sentence saying the change set conforms to the sources as written, apart from any stated builder choices listed after it. A blocker, such as an unresolved reference or no established source, is reported as only that, with no verdict.
