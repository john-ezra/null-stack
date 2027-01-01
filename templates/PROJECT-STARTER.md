# Project Starter
---

A reference layout for a private project workspace with the code in a separate Git repository. Use it to assemble the templates into guidance that fits your project. This document explains the layout; it is not a filled project policy or a file the agent needs during ordinary work.

## Workspace layout

```text
<project>-workspace/
  .gitignore
  .gitmodules
  AGENTS.md
  CLAUDE.md                    # imports AGENTS.md for Claude Code
  agent-docs/
    PROJECT-OUTLINE.md
    DEVELOPMENT.md
    GIT.md
    LINEAR.md                  # optional
    research/
      README.md
  .worktrees/                  # ignored, created when needed
  <project>/                   # code repository, a Git submodule
```

The workspace keeps agent guidance and project administration in a private repository. The code submodule has its own history and pull requests and can be public or private. This separation lets you change how agents work without putting that guidance in the code repository. The workspace records the code revision it uses through Git's submodule pointer.

This is a suggested arrangement, not a requirement for using the templates or skills. A single repository can hold both code and guidance. If you choose that arrangement, omit the submodule and adapt the repository descriptions and paths accordingly.

## Document map

Source links below open the templates in this directory. Destination paths are relative to the consuming workspace root.

| Template | Destination | Responsibility |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | `AGENTS.md` | Short project overview, commands, structure, decision rules, conventions, ambient rules, and pointers telling an agent when to read each guide |
| [CLAUDE.md](CLAUDE.md) | `CLAUDE.md` beside `AGENTS.md` | Imports the project instructions into Claude Code with a single line, `@AGENTS.md` |
| [PROJECT-OUTLINE.md](PROJECT-OUTLINE.md) | `agent-docs/PROJECT-OUTLINE.md` | The project's purpose, audience, capabilities, requirements, architecture and tech stack, and what is out of scope, separate from individual tasks |
| [DEVELOPMENT.md](DEVELOPMENT.md) | `agent-docs/DEVELOPMENT.md` | Requirement ownership, what is worth fixing, verification, review, and the chosen lifecycle or an explicit choice of none |
| [GIT.md](GIT.md) | `agent-docs/GIT.md` | Repository ownership, publication permission, branches, commits, reviews, merges, and worktrees |
| [LINEAR.md](LINEAR.md) | `agent-docs/LINEAR.md` | Confirmed Linear bindings, tracker-write permission, and project constraints, if Linear is used |
| [RESEARCH.md](RESEARCH.md) | `agent-docs/research/README.md` | Where research reports go and when to consult them; findings and recommendations remain distinct from approved decisions |

Keep the overview short and put each policy in its own guide. For example, the overview points to the development policy rather than repeating its lifecycle. Research holds evidence, not accepted choices. Task-specific requirements belong at the artifact homes the project selects in its development policy, not in the project outline.

Reusable skills supply task procedures, and the guides do not copy them. Adopting a guide runs nothing.

## Choose what applies

The layout does not select a tracker, lifecycle, branch scheme, or merge method. Fill those choices in their owning guides. Existing examples show possible answers; they do not become project rules until you adopt them.

- **Without Linear.** Omit `agent-docs/LINEAR.md`. Remove its row and tracker rule from `AGENTS.md`, and remove or replace Linear references in the development policy and any other retained document. If you use another tracker, give its bindings and permissions a project-owned home and update the pointers to match. Do not invent a tracker account to fill a template.
- **Without a lifecycle.** Replace the Lifecycle section of the development policy with its [no-lifecycle block](DEVELOPMENT.md#option-no-lifecycle). The rest of that policy still applies: where requirements live, what is worth fixing, verification, and review do not depend on a lifecycle.

## Assemble the workspace

1. Choose the repository arrangement and document ownership. For an existing project, [merge its instructions and check for symlinks](AGENTS.md#how-to-use-this-template) before copying files.
2. If using the two-repository layout, create the private workspace repository and add the existing code repository as its submodule. Git creates or updates `.gitmodules` and records the submodule pointer; neither comes from a Markdown template. Record both repositories and their publication order in `agent-docs/GIT.md`.
3. Create the directories and copy the selected files to the destinations in the document map. Preserve existing entries in `.gitignore` or create it if missing. For the illustrated worktree location, add `/.worktrees/` and create worktrees there only when needed under the project's Git conventions. Keep a copy of the toolkit's [license](../license) with adopted material without replacing either repository's own license.
4. Follow each template's authoring instructions. Replace annotations with confirmed project facts, remove unused examples and editing notes, and retain useful project rules and document formats. Template links resolve from their destination paths, not from this directory. The research guide already contains generic rules; adapt them only where the project differs and remove its authoring note.
5. Check the assembled workspace outside the toolkit checkout. Every retained local link and anchor must resolve. Check that omitted tools have no remaining references and that ordinary project guidance requires no access to the toolkit checkout.

Start agent sessions at the workspace root. From a subdirectory, Claude Code asks for permission to import the workspace's `AGENTS.md` from outside its working directory. Without prior approval, noninteractive sessions skip that import silently.

The adopted files belong to the consuming project. Updating Null Stack does not overwrite its choices.
