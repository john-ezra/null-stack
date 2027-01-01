---
name: review-loop
description: Run an independent review of a code change whenever the user asks for review-loop, even on a small diff. Otherwise use it only when a consequential implementation risk warrants a second model checking the change and its fixes.
disable-model-invocation: false
---

Use this loop on request. Otherwise choose it only when another model could catch a consequential mistake that your checks might miss, such as lost work during recovery. A single fresh read may suffice. Leave design alternatives to `council`.

Stay within the original assignment and its permissions, including permission to delegate. For read-only work, report findings after the first pass and leave fixes, publication and PR edits to the user. Reviewers never start another review.

## Reviewer

Use the reviewer and effort the user names, then those the project guidance names. With none named, choose a strong model from a different provider than the model that wrote the change, or than your own if a person wrote it. Choose only a provider the project's data rules allow, set high reasoning effort where the host offers it, and tell the user which model you chose before round 1. When you start a loop yourself with no reviewer named, ask before round 1, because it sends the change to a provider nobody approved and spends there. If you cannot ask, skip the loop and disclose the gap.

However it is chosen, the reviewer is never the model that wrote the change, or your own if a person wrote it: a fresh copy of the same model is a fresh read, not this loop. A different model from the same provider is allowed when the user or project guidance named it. Label any review by a same-provider model "same-provider review" in the report and the Verification line, since it is not a cross-provider check.

Before round 1, confirm the host can run the reviewer as an independent delegate on that model. If no reviewer was named and the host can reach no other allowed provider, name the other models it offers from an allowed provider, say that a same-provider review is not a cross-provider check, and use one only if the user agrees. If the host cannot run the chosen reviewer, has no other allowed model to offer, or the user does not agree, the reviewer is unavailable: report the blocker for a requested loop and stop. For an optional loop, continue the original task with appropriate checks and disclose the gap. Never substitute another model or claim an independent review that did not happen.

Every round is a fresh delegate that starts with none of this conversation, so it has no memory of earlier rounds: the brief carries the ledger, and the ledger carries everything. Use the host's read-only mode for delegates if it has one. If it has none, say in the report what held the reviewer to read-only: its brief, and for a local checkout the comparison below, which cannot see changes outside it. The reviewer reads the checkout as it stands, uncommitted work included, and changes nothing in it. If the host cannot give the delegate this checkout, put the full diff, untracked files included, and the surrounding code in the brief, and say in the report that the reviewer did not see the checkout. For a local checkout, note `git status --short`, a hash of `git diff HEAD`, and a hash of each untracked file in scope before each round, and compare them after; if anything changed, show the user what changed and ask before going on, and never discard it yourself.

Record the model that ran as the host reports it, never as the reviewer describes itself. If the host does not report it, write "<model> requested, not confirmed by the host" wherever you name that reviewer. If the host reports a different model from the one requested, discard the reply and treat the reviewer as unavailable.

Do not edit files in scope while a round runs. Retry a failed or empty round once from the ledger. If it fails again, treat the reviewer as unavailable. Only a completed review can give approval.

## Budget

- Default: 3 rounds total. Round 1 is a full review. Later rounds check only changed code and open findings.
- Extend to 5 only for security, permissions, auth, data loss, or state and concurrency, while a blocker or should stays open with evidence, or when the user asks.
- Stop early if a round returns only nits. Declined nits and comment, doc, or format-only fixes need no new round.
- One reviewer only. It must not start subagents or reviewers.
- Keep a ledger: id, severity, outcome, and usage if the host reports it. Never estimate usage.

## 1. Scope

For read-only requests, use the available diff and checkout or read the PR from the host. Skip fetches and worktree creation. For a hosted diff without a checkout, supply the PR base, head and diff directly in the brief and skip local Git steps.

For implementation work on a PR, work in the checkout that holds its branch. If none does, add a worktree for it as the project's Git guidance says; never switch an existing checkout to it, since another session may be using it.

In a local checkout, run `git status --short`. Do not stash, discard, or include unrelated changes. Limit review to the change's paths if they separate cleanly; otherwise stop and ask.

For implementation work with a remote, fetch the base before comparison. Determine the base as follows.

- PR: read its base branch and head SHA from the host. Confirm `HEAD` is the PR head, or ahead of it only by this change. Base: `git merge-base HEAD origin/<baseRefName>`.
- Local: `git merge-base HEAD origin/<default-branch>`. With no remote, use a base the user names, or `HEAD` for uncommitted changes only.

The change is base to working tree in those paths, including untracked files, which the brief lists since the diff omits them. Use one diff command for every round.

For implementation work, address known issues in scope and run relevant checks before review. Include any missing or already failing checks. Give the reviewer the intent, ordinary use and constraints without steering it toward suspected faults.

## 2. Round 1

Use this brief, adapting the checkout fields for a hosted diff. If the project has no test policy, give the reviewer this one under Requirements: keep a new test only when the mistake it catches would be met in ordinary use and would be quiet or costly if shipped.

```
Read only. Do not run project programs, write files, publish or delegate.
Repo: <checkout or PR URL> Base: <sha> Intent: <intent>
Out of scope: <scope> Checks: <results>
See: <diff command and untracked paths, or hosted head SHA and diff>
Audience and ordinary use: <who does what>
Requirements: <relevant project rules, including privacy and test policy>
Read surrounding code and check the change against these requirements.
Give the triggering state, expected and observed or inferred outcome, and
impact. Mark code inferences as untested. List experiments for the lead.
blocker = broken promise in ordinary use, irreversible loss, or a violated
mandatory project rule. should = another in-scope bug users would encounter.
nit = rest. Check that new tests meet the test policy above. A clean review is valid.
Reply:
VERDICT: APPROVE or CHANGES
No findings, or one line per finding:
S1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

Start the reviewer with it.

## 3. Answer findings

Judge each finding against the actual requirement and any threshold the user has set for fixes. A rare, recoverable edge case is a nit. Apply the project's privacy rules and consider irreversible harm even when unlikely.

- Reproduce a reported failure with a focused check or scenario before fixing it. Mark an unconfirmed failure as untested and explain what remains uncertain. A directly observable rule violation, including a new test that fails the test policy, needs no runtime reproduction.
- Fix the smallest demonstrated case and rerun the check. Widen the fix only when the same fault occurs elsewhere. Keep a regression test only if it meets that test policy and [test-quality](../test-quality/SKILL.md).
- Give evidence for disagreements. Record declined nits in one line and leave them closed. They create no follow-up work.

Update the ledger. Re-run the checks and `git diff --shortstat <base>`. If review grew the diff, cut first. Do not agree just to end the loop.

Done when every finding has an outcome with its reason or evidence, and the checks pass on the current tree.

## 4. Next round

With budget remaining, start another round only for an open blocker or should, or to check a behavior fix. Leave settled findings and unchanged code closed.

The new reviewer gets the round 1 brief with `Checks:` updated to the latest results, the ledger (`fixed:` / `disagree:` / `declined:` with evidence), the same base diff command, and the files and lines you changed since the last round. Where the reviewer cannot see the checkout, put the current diff and changed code in the brief in place of the earlier ones. Add to the brief: "Review open ids and changed code only. Mark each old id `resolved` or `still open: <reason>`."

## 5. Stop and ship

- **Agreed:** APPROVE on the current behavior diff, no blocker or should open, and no concern of your own. A round whose findings are all nits, by the reviewer's labels and by your own check, ends the loop as agreed whatever its verdict word, provided no earlier blocker or should is still open.
- **Stuck:** an item stays disputed after two replies, or the budget ends. Report both sides briefly. Resolve reversible choices within your authority and take decisions that are expensive to undo to the user. A stopped loop gives no approval.

Do not push during the loop. After it ends, publishing follows the project's git policy. When authorized to update the PR body, summarize the result in one Verification line.

`Review loop: <N> rounds with <model> on <effort>, verdict <approved | stuck | budget ended>`

Append "same-provider review" when it applies.

For an optional loop, summarize the outcome, any changes and remaining risks. For a requested loop, report the rounds run, the reviewer model and effort, what changed in response, the diff size before and after, fixed and declined findings with reasons, usage if the host reported it (otherwise say it did not), and whether anything was pushed.

## Adjacent work

`council` for judging the shape of a plan, design, or approach.

Adapted from the `sol-loop` skill in [t3dotgg/tstack](https://github.com/t3dotgg/tstack), MIT License, Copyright (c) 2026 Theo Browne. Its notice is in [UPSTREAM-LICENSE.md](resources/UPSTREAM-LICENSE.md).
