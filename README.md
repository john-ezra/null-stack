# Null Stack

A collection of agent skills and authoring templates. Use a skill on its own, or assemble project guidance to suit your work.

## What lives here

| Location | Purpose |
| --- | --- |
| [skills/](skills/) | Standalone capabilities, with a root `SKILL.md` and supporting documents under each skill's `resources/` directory |
| [templates/PROJECT-STARTER.md](templates/PROJECT-STARTER.md) | Layout and assembly guide for an adaptable private workspace with the project's code as a Git submodule; maps templates to their destinations |
| [templates/AGENTS.md](templates/AGENTS.md) | Project overview, decision rules, conventions, and pointers to the guides. Becomes the project's root `AGENTS.md` |
| [templates/CLAUDE.md](templates/CLAUDE.md) | One-line import for Claude Code. Copy it beside `AGENTS.md` |
| [templates/PROJECT-OUTLINE.md](templates/PROJECT-OUTLINE.md) | Template for the project's purpose, audience, capabilities, requirements, architecture and tech stack, and what is out of scope; becomes `agent-docs/PROJECT-OUTLINE.md` |
| [templates/DEVELOPMENT.md](templates/DEVELOPMENT.md) | Development policy template covering requirement ownership, what is worth fixing, verification, kept tests, review, and the project's lifecycle, with a no-lifecycle option; becomes `agent-docs/DEVELOPMENT.md` |
| [templates/GIT.md](templates/GIT.md) | Template for repositories, branching, worktrees, commits, pull requests and merges, and branch cleanup; becomes `agent-docs/GIT.md` |
| [templates/LINEAR.md](templates/LINEAR.md) | Template for Linear bindings, write permission, and project constraints; becomes `agent-docs/LINEAR.md` |
| [templates/RESEARCH.md](templates/RESEARCH.md) | Guide for saving and consulting research reports; becomes `agent-docs/research/README.md` |

A reusable skill owns its task procedure and artifact semantics, including revision and close-out. The project's development policy chooses where requirements and artifacts live, what each kind of change needs, and when work is complete. Topic guides own Git conventions and Linear bindings, permissions, and constraints. Where a project sets its own rules, such as a bar for kept tests or a home for decision records, the skills defer to them. Templates help you express those choices; copying one does not select a lifecycle.

## Use the shared library

Keep one canonical checkout of `skills/` rather than copying it into every project. Changes to that checkout affect the projects using it. A harness may read it live, so even an uncommitted edit can reach running sessions; make changes in a separate checkout or worktree. A harness may also need a new session to pick up a change. To distribute an individual skill, follow [Share individual skills](#share-individual-skills).

Make the library available through your harness using its current documentation for setup, discovery, and invocation. Null Stack maintains one source, without per-harness configuration recipes, adapters, or generated variants. Live setup or migration requires explicit permission and must preserve unrelated settings and resources. Do not expose `templates/` as runnable skills.

Preserve the common package layout when sharing the library:

```text
skills/
  <name>/
    SKILL.md
    resources/
      <supporting-file>.md
```

Keep required cross-package dependencies beside one another under `skills/`; packages without support need no `resources/` directory. Skills may also require task tools such as Git or a runnable project, and some procedures use independent delegates. Report a missing capability rather than silently skipping a step or claiming completion. A missing capability is not permission to install it.

Each skill states its invocation policy in metadata, and manual skills repeat it in their body. Listed skills may be selected when their stated conditions apply; being listed does not guarantee selection. Manual skills require an explicit user invocation through an entrypoint the harness supports. Some hosts require a native user command rather than an ordinary request to the agent. The harness supplies that command; Null Stack does not maintain a separate command definition. Reading source or support does not authorize execution.

The library's layout and prose do not establish runtime compatibility by themselves. Verify required reads, invocation behavior, and delegation in the harness and model version you use.

## Share individual skills

Share the skill with all its required dependencies, including those reached through other packages.

1. Start with the skill's `SKILL.md` and follow its supporting-file pointers. Read every supported branch, including conditional ones, and identify instructions that require another skill or resource. Check references by name as well as links. A required read or handoff counts even if your first task will not trigger it; an optional adjacent suggestion, such as `diagnose` naming `diagnose-crash` when the host has it, does not.
2. Add the complete owning package for each required destination, then inspect that package's instructions and support in the same way. Repeat until every required destination belongs to an included package and no unread required references remain. Visit each package once so references back to an included package do not loop.
3. Copy those package directories with all their supporting files and a copy of [license](license). Preserve package names and internal paths. Keep shared rules in their owning package; do not paste a dependency's rules into the skill that uses them.
4. Make the copied packages discoverable through the destination host using its current documentation, then check every required read against the copied distribution with the original checkout and unrelated installed skills unavailable. Check both skill entry points and supporting-resource paths. Reading support does not invoke its owning skill.

For example, [software-design/resources/DEEPENING.md](skills/software-design/resources/DEEPENING.md) sends test-retirement decisions to the deletion gate in [test-quality/SKILL.md](skills/test-quality/SKILL.md#deletion-gate). Include the complete `software-design/` and `test-quality/` packages, including `test-quality/resources/ASSERTIONS.md` and `test-quality/resources/DOUBLES.md`. Keep the gate in `test-quality`; this README and the copied `software-design` package should only point to it. This is one required dependency path, not the end of the discovery procedure: follow the remaining required references before declaring the distribution complete.

## Start a project

Use [Project Starter](templates/PROJECT-STARTER.md) for the suggested workspace layout and source-to-destination table. It explains how to assemble the workspace from templates, which files to create yourself, and what to omit when you do not use Linear or want no lifecycle. It is a reference to adapt, not a filled project to copy.

Follow the annotated templates to choose and write your project's guidance. For an existing project, reconcile its current instructions rather than overwrite them. Preserve the toolkit's [license notice](#license) without replacing either repository's license.

### Write your project's AGENTS.md

Follow the [instructions in templates/AGENTS.md](templates/AGENTS.md#how-to-use-this-template) to write the overview and assemble the guides. Edit and link to `AGENTS.md`. Claude Code can skip that file when it finds a `CLAUDE.local.md`, so the companion `CLAUDE.md` imports it explicitly with `@AGENTS.md`.

The templates sit in one directory, with authoring notes beside the content they explain. Each template names its destination. Links in the finished project resolve from there, while links in the adoption steps lead to neighbouring templates.

Keep authoring notes and unused examples out of the finished project. Retain the research guide's rules as project guidance, adapting them only where the project differs. Ordinary work with these guides needs no network access, toolkit checkout, installed skills, or host-specific resolver.

Copied guides are project-owned. Updating Null Stack does not overwrite them. Reading them does not authorize execution or publication, and individual skills remain usable on their own.

Check adopted or adapted guidance outside the toolkit checkout. Every retained local link and anchor must resolve from the consuming project, and any skills its guidance names must be available. Authoring instructions belong in the templates, not the finished project; keep formats for documents created during ordinary work.

## Skill packages

Each package keeps its entrypoint at `skills/<name>/SKILL.md`. Supporting documents live under `skills/<name>/resources/`; packages without support need no empty directory. Links between packages use relative filesystem paths, so shared support does not require a host-specific resource resolver.

Use the target format and harness documentation for metadata and loading behavior.

## License

Null Stack's skills, templates, and documentation are licensed under the [MIT License](license).

You may use, modify, and redistribute the material, including commercially. Include the copyright and permission notices in copies or substantial portions. When copying material into another project, keep a copy of [license](license) alongside it or in the project's third-party license notices. You do not have to license the rest of your project under MIT.
