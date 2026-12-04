---
name: Agent Entry File
description: Entry point for AI agents working in MCAgents-Mods/template (MCAgentsTemplate). Summarizes the repository and links to detailed docs, skills, current state, and history.
tags:
  - agents/entry
updated: 2026-12-04
---

# Agent Entry File

## Read PROMPT.md First

If `PROMPT.md` exists at the repository root, read it before anything else in this file, and follow it, unless `git remote get-url origin` ends in `MCAgents-Mods/template`: that is the template itself, where `PROMPT.md` is not followed. `PROMPT.md` names every placeholder to replace and the order to do it in. Its last step deletes `PROMPT.md` and this section.

---

> [!info] Audience
> This file and everything under `.agents/` are written for AI agents working in this repository. Human-facing documentation lives in `README.md` and `wiki/`. `.claude/CLAUDE.md` imports this file.

`MCAgents-Mods/template` holds MCAgentsTemplate, a client-side Minecraft mod for Fabric, NeoForge and Forge that runs on MCAgents core (mod id `mcagents_core`), compiled against and never bundled. What the mod does: it is the starter every MCAgents mod is copied from, an empty mod with the module layout, build and agent docs they all share.

## Tech Stack

- Java 25, Gradle 9.7.1 via the committed wrapper.
- Minecraft 26.3 only, on Fabric, NeoForge and Forge; MCAgents core 0.15.0 (`gradle/libs.versions.toml`).
- JUnit tests in `common/`; GitHub Actions for publishing.

## Repository Map

| Path | Purpose |
|------|---------|
| `PROMPT.md` | One-time setup that turns a copy into a named mod; deleted after. |
| `api/` | `template-api`: contracts and the mod's constants. |
| `common/` | `template-common`: implementations, no Minecraft. |
| `platforms/shared/` | `template-shared`: start-up against vanilla Minecraft. |
| `platforms/{fabric,neoforge,forge}/` | One mod jar per loader. |
| `gradle/libs.versions.toml` | Every dependency coordinate. |
| `.github/workflows/` | Publish and Release workflows. |
| `wiki/` | Human documentation and `wiki/logs/0/0/0/`. |
| `.agents/` | Agent docs, skills, state, history, decisions. |

## Key Boundaries

- The mod is client-only, `api/` is contracts only, `common/` never sees Minecraft, and core is never bundled: [Module Layout](.agents/architecture/module-layout.md).
- Every file on disk lives in `MCAgents/template/`, resolved by `TemplatePaths`: [Mod Files on Disk](.agents/architecture/mod-files.md).
- A server command gets the permission level its effect needs: [Server Commands](.agents/architecture/server-commands.md).
- While this repository is the starter, its version stays `0.0.0` and it keeps no task records: [Starter Repository Rules](.agents/starter/starter-repository.md).

## External Integrations

- MCAgents core: `core-api` and `core-common` (`compileOnlyApi`), from a `../core` checkout or GitHub Packages; the `mcagents_core` mod at runtime: [Gradle Build](.agents/gradle/gradle-build.md).
- The owner's shared git and workflow conventions, served by the `lxagents-agents-base` MCP server: [Git Workflow](.agents/conventions/git-workflow.md).

## Documentation

- [Module Layout](.agents/architecture/module-layout.md): modules, names, client-only and core rules.
- [Mod Files on Disk](.agents/architecture/mod-files.md): `MCAgents/template/` and `TemplatePaths`.
- [Server Commands](.agents/architecture/server-commands.md): permission levels for commands.
- [Starter Repository Rules](.agents/starter/starter-repository.md): rules while this is the starter.
- [Gradle Build](.agents/gradle/gradle-build.md): toolchain, core resolution, scopes, jar assembly.
- [GitHub Workflows](.agents/ci/github-workflows.md): Publish and Release.
- [Repository Conventions](.agents/conventions/repository-conventions.md): standing rules.
- [Git Workflow](.agents/conventions/git-workflow.md): branches, commits, pull requests.
- [Human Documentation Map](.agents/documentation/human-docs-map.md): every `wiki/` page.
- [Release Logs](.agents/documentation/release-logs.md): the change log.

## Skills

- [Maintain Agent Docs](.agents/skills/agent-docs/maintain-agent-docs.md): at the start and end of every task.
- [Connect the Shared Instruction Server](.agents/skills/agent-docs/connect-shared-instructions.md): when `lxagents-agents-base` is not listed.
- [Run a Task Chain](.agents/skills/workflow/run-a-task-chain.md): for every multi-step request.
- [Build and Test](.agents/skills/gradle/build-and-test.md): before every pull request.
- [Run a Dev Client](.agents/skills/gradle/run-dev-client.md): to check a loader starts the mod.
- [Release a Version](.agents/skills/release/release-a-version.md): the last task of a chain.

## State and History

- [Project Status](.agents/state/project-status.md): current state of the repository
- [Open Work](.agents/state/open-work.md): in-progress and planned work
- [Known Issues](.agents/state/known-issues.md): known bugs and limitations
- [History Index](.agents/history/history-index.md): chronological record of changes
- [Decisions Index](.agents/decisions/decisions-index.md): significant technical decisions

## Working Rules

- Before starting a task, read Project Status, Open Work and Known Issues.
- Run every multi-step request as a task chain: `plan/{slug}` first, `release/{version}` last.
- After changing the repository, update the affected `.agents/` files and add a history entry, as described in [Maintain Agent Docs](.agents/skills/agent-docs/maintain-agent-docs.md).
- Never write a session link or session identifier into anything committed or posted.
