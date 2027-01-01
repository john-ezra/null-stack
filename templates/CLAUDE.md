# *Project name*
---
*One or two sentences: what the project is and does. The full description, with its requirements and tech stack, goes in `agent-docs/PROJECT-OUTLINE.md`.*

```
Example: A Go orchestrator that dispatches coding-agent workers to tmux on a remote host over SSH.
```

## Commands
---
*Point to the single home where commands live and how to enumerate them (package.json scripts, a justfile, a Makefile). Inline only what the home can't express: the single-test form, a required env var, a service that must be running.*

```
Example: Commands are package.json scripts, run with bun (`bun run <script>`). One-off test: `bun test path/to/file.test.ts`.
```

## Project structure
---
*Top-level directories only, one line each: what lives where. Deeper structure is discoverable; prose copies of it drift.*

```
Example:

- cmd/: entrypoints
- internal/orchestrator/: dispatch core
- internal/transport/: SSH and tmux plumbing
- agent-docs/: project guidance; mapped in Agent docs below
```

## Decisions
---
*Say which decisions wait for you and which the agent settles alone. Sort them by what they would cost to undo, and edit the list of expensive ones to fit the project.*

```
Example: A one-way door is a decision that is expensive to undo once built. Bring these to the user before building: what is built and why, the tech stack, stored data and schemas, interfaces other work relies on, and anything that costs money or adds a dependency. A decision one of these rests on counts too, and so does any you cannot place.

Every other decision is a two-way door, such as a layout, a label, or a default setting. Settle it yourself and state the choice in the pull request. If the work turns out to cross a one-way door nobody cleared, stop and report.
```

## Building
---
*Say how to divide large work, and how far a change may reshape the design it lands in.*

```
Example: Deliver substantive work in small slices that each work end to end. Finish the requested scope, and never present part of it as the whole.

Care for the codebase as a whole, not only the change in front of you. Look at its structure before choosing an approach, then fit the change into the design or improve the design to take it. Never bolt it on.
```

## Agent docs
---
One home per kind of information; a fact lives in its home, everywhere else points to it. A change that invalidates a doc updates that doc in the same change.

| Read | When |
| --- | --- |
| [Project outline](agent-docs/PROJECT-OUTLINE.md) | Before designing, building, or reviewing what the project does, or proposing a change to what it must do |
| [Research](agent-docs/research/README.md) | Before investigating a topic or making a decision that prior research may inform |
| [Development policy](agent-docs/DEVELOPMENT.md) | Before scoping, implementing, verifying, reviewing, or closing out a change, or writing a requirement, intent, spec, or handoff |
| [Git conventions](agent-docs/GIT.md) | Before the first edit or Git write in a session, and before pull request, merge, or cleanup work |
| [Linear context](agent-docs/LINEAR.md) | Before reading or writing Linear records for this project |

## Conventions
---
A code comment states only what the code cannot: a real constraint or a non-obvious why. It never restates the code or records its history.

*Add what an agent would otherwise get wrong: language rules, reference documentation, names and domain terms, documents and their links, and the formatter. Skip anything a linter or formatter already enforces.*

```
Example:

- In TypeScript, never introduce `any`; use `unknown` and narrow it. Exported functions carry JSDoc.
- A customer is the billing account and a user is an individual login. Define other easily confused terms in `agent-docs/GLOSSARY.md`, and read it, if present, before introducing one.
- Name Markdown documents in uppercase with hyphens, as in `PROJECT-OUTLINE.md`. Link them with relative links, and do not hard-wrap paragraphs.
- Prettier owns formatting, configured in package.json. Run `bun run format`.
```

## Rules
---
A rule lives here only if no event can trigger reading it, or violating it is hard to reverse; everything else belongs in a file above.

- Git: follow [Git conventions](agent-docs/GIT.md#publication) for publication permission before handing back completed work. Without a recorded policy, commit, push, or open or update a PR only when explicitly asked. Never work directly on the default branch; use a task branch first. Stage exact paths only, never `git add -A`, `git add .`, or `git commit -a`.
- Linear: follow the [Linear write policy](agent-docs/LINEAR.md#write-permission) for tracker changes. Without a recorded policy, change records only when explicitly asked.

*Add the limits on deleting and installing, then the project's ambient prohibitions: rules with no trigger moment that must hold on every line of output, such as vocabulary bans, cleanroom constraints, and forbidden targets.*

```
Example:

- Deleting anything you did not create in the current task, or rewriting history, needs explicit permission. The one exception is the merged-branch cleanup that Git conventions allow.
- Permission to edit the repository does not cover installs, live configuration changes, releases, or deployment. Prefer project-local installs. When asking for a system-wide or user-wide one, say what, where, and why local will not do.
- No nautical language: naming, docs, comments, and identifiers never use nautical or maritime vocabulary. This is cleanroom development alongside a related project; shared vocabulary must not creep in.
```

## Working with the operator
---
*Project-specific collaboration rules only: the mode of working that is a fact about this project (teaching stance, decision process, review cadence). Delete the section if this project has nothing special to say.*

```
Example: Teach while building. When a Go idiom or a design move shows up in the work, explain in a sentence or two why it is shaped that way.
```

## How to use this template
---
1. Copy this file as the project's `CLAUDE.md`. If the project already has a `CLAUDE.md` or `AGENTS.md`, merge its content first.
2. Beside it, create `AGENTS.md` as a symlink with `ln -s CLAUDE.md AGENTS.md`. Agent harnesses differ in which of the two names they load, and the symlink gives both the same guidance. Keep `CLAUDE.md` as the real file, because some harnesses read `AGENTS.md` only when no `CLAUDE.md` exists in the starting folder or any folder above it. A session started in a code repository with its own `CLAUDE.md` would then miss a workspace that had only `AGENTS.md`. Edit and link to `CLAUDE.md`, never the symlink.
3. Copy the companion templates into `agent-docs/`: [PROJECT-OUTLINE.md](PROJECT-OUTLINE.md), [DEVELOPMENT.md](DEVELOPMENT.md), [GIT.md](GIT.md), and [LINEAR.md](LINEAR.md). Copy [RESEARCH.md](RESEARCH.md) as `agent-docs/research/README.md`. Omit Linear or research if the project does not use it, and remove its row, rule, and other references. Source links in these adoption steps resolve beside this template; finished-project links elsewhere resolve from each file's destination. For layout and assembly choices, read [Project Starter](PROJECT-STARTER.md).
4. In this overview, unlabeled text, bullets, and the table are project content. Retain them unless the project differs. Each guide supplies its own authoring instructions.
5. Italic text is an editing instruction. Replace it with project facts, or remove the section when it does not apply.
6. Fenced blocks labeled "Example:" illustrate filled content, not project facts. Keep, change, or delete what each one says, and leave no label or fence behind.
7. Remove this section when the project is filled. Completion means the project's choices are explicit, no editing instructions or unused examples remain, and every retained document link and anchor resolves from the consuming project.
