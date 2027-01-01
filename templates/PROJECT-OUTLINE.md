# Project Outline
---

The technical description of what the project is and what it must do. It states each requirement the same way whether or not it is built, and it changes only when a requirement does. It holds no status, history, roadmap, or map of the code. The short introduction stays in [project guidance](../AGENTS.md).

*This template becomes `agent-docs/PROJECT-OUTLINE.md`; its links resolve from there. Fill the sections below with confirmed project facts, and remove the editing instructions and examples when filled. Goals and criteria for a single piece of work belong in its own documents, under the [development policy](DEVELOPMENT.md).*

## Purpose

*Describe what the project is and the problem it addresses.*

```
Example: A local desktop app for cataloguing a photographer's image collection without uploading it to a cloud service.
```

## Audience

*Describe who uses the project and what their ordinary use of it looks like. Be specific, because the development policy can weigh faults and tests against this.*

```
Example: Working photographers with tens of thousands of images. They import a card after each shoot, tag in bulk, and search for a picture months later.
```

## Capabilities

*Describe what the project does at a high level, without turning this section into a task list.*

## Product requirements

*State the behavior and limits the product must keep, each specific enough to check.*

```
Example: Importing never changes or moves an original file. Search returns results within one second on a catalogue of 50,000 images.
```

### Architecture

*Name the tech stack and the technical rules every change must respect. Leave out versions, which the manifests own, and file or module names, which drift. Prioritize what an agent would otherwise guess wrong, such as the package manager or an odd choice.*

```
Example: Tauri, with a React and TypeScript front end and SQLite for the catalogue. Bun is the package manager and script runner. All catalogue writes go through the Rust side; the front end never opens the database.
```

## Out of scope

*State what the product deliberately does not do.*

```
Example: Editing photos, and syncing a catalogue between machines.
```
