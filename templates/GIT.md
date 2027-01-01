# Git Conventions
---
The hard guardrails live in [CLAUDE.md](../CLAUDE.md#rules). This file owns the project's repository layout, branching, worktree, commit, PR, and merge conventions, including publication permission.

*This template becomes `agent-docs/GIT.md`; its links resolve from there. Fill each section with this project's conventions. Keep examples only as a guide while editing, then delete them. Remove sections that do not apply.*

## Publication

*State when completed work must be committed and pushed, when to open or update a PR, and which operations still need explicit approval. Distinguish a verified change from a finished issue, cover work without an issue, and say how a request to defer publication overrides the default.*

```
Example: Commit and push each completed, verified change on its task branch without asking again, even while the issue has work remaining. Open or update a ready-for-review PR once the issue's implementation, verification, and documentation are complete; do not wait for Done. Without an issue, use completion of the full requested scope. Merging, amending, rebasing, and force-pushing require explicit approval. Honor requests to keep work local or defer publication. If verification or publication is blocked, preserve the work and report the blocker.
```

## Repositories

*Name each repository the work touches and what it owns. If the code lives in a separate repository, such as a submodule of this workspace, say where Git commands run for each, how the submodule gets its task branch, and the order in which a change spanning both is published. Remove this section for a single repository.*

```
Example: This workspace is the private repository; the code is a submodule at `app/` with its own history and PRs. Agent guidance, agent docs, and worktrees stay here. Identify the owning repository from the changed paths before any Git write. The submodule's checkout can sit on a detached HEAD, because the workspace records a commit rather than a branch, so start a task branch before editing it. Code PRs must make sense without the workspace, so never link workspace files from them.

For a change that spans both, land the code PR first. From the task's workspace branch, record the commit that landed with `git update-index --cacheinfo 160000,<commit>,app`, then land the workspace PR. Never point the workspace at an unpublished commit.
```

## Branches

*Name the default branch for each repository explicitly, such as `main` or `master`, along with the branch naming pattern and any release or maintenance branches. For new repositories, say to create the default branch before creating a task branch. Say whether branch names include tracker IDs; do not require a tracker merely to fill this template.*

```
Example: Use main as the default branch for new repositories and create it before creating any task branch. For existing repositories, use the default branch recorded in repository configuration or hosting metadata, such as master; if unclear, ask the user. Do not infer the default from the current or first-created branch. Branch from the default. Use <kind>/<short-kebab-case-description> with feat, fix, docs, refactor, or chore. Keep tracker IDs out of branch names.
```

## Worktrees

*Say which changes need a linked worktree and what may still happen in a main checkout. Agents working in parallel can switch branches or edit files under one another, and a clean status does not show that a checkout is free. Say where worktrees live, how their directories are named, and what may be installed in one. Name the ignored directory so the location travels with the repository.*

```
Example: Make every change in a worktree on the task's branch, with a separate one for each agent writing in parallel. The one exception is a new repository's first commit, because there is no commit yet to start a worktree from.

Main checkouts are for reading. The only Git changes made in one are fetching, creating or removing worktrees and branches, fast-forwarding the default branch, and updating a clean submodule to its recorded commit. Never stash, because all worktrees share one stash.

Create worktrees under `.worktrees/` at the repository root, which `.gitignore` excludes, named for the branch with `/` replaced by `-`. Inside one, install only what the lockfile records, with a locked command such as `npm ci`.
```

*For a workspace with a submodule, add where the submodule's worktrees go and which checkout creates them.*

```
Example: Create every worktree from the workspace's main checkout, and nest the submodule's under its own path.

git fetch origin
git worktree add --no-track -b feat/login .worktrees/feat-login origin/main
git -C app fetch origin
git -C app worktree add --no-track -b feat/login ../.worktrees/app/feat-login origin/main

A workspace worktree's submodule folder is empty, so `git -C app` there silently acts on the workspace. Never initialize submodules in a workspace worktree, because Git then refuses to remove it without force.
```

## Commits

*Give the commit message format and any project-specific grouping or signing requirements.*

```
Example: Write a plain imperative subject without a type prefix, 72 characters maximum, that completes "If applied, this commit will...". Keep each commit focused on one change.
```

## Pull requests and merges

*Give the target branch, scope, required review and checks, how changes are grouped, merge method, and any release requirements. Keep publication triggers and permissions in Publication above.*

```
Example: Target the repository's default branch. Give each [substantive change](DEVELOPMENT.md#routine-and-substantive-changes) a PR of its own. Routine changes in hand at the same time share one PR, with a commit for each. Require one approval and passing CI, then squash-merge. Merge without deleting the branch; cleanup does that after its checks.
```

## Branch cleanup

*Say what cleanup follows a merge, such as removing the task's worktrees and branches, whether it happens without a separate request, and what must be confirmed first. If the project keeps branches, say so and remove the checks.*

```
Example: A confirmed merge authorizes cleanup of that task's worktrees and branches, locally and remotely. First confirm that they hold nothing uncommitted, unpushed, or ignored but still needed, and that each branch tip matches the merged PR head. Remove worktrees with `git worktree remove` before deleting their branches; a squash-merged branch needs `git branch -D`. If a check fails, leave everything in place and report it. Never delete the default branch or another task's work.
```
