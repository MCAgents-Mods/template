---
name: Project Status
description: Current state of the template, including what the empty mod contains, build and test health, versions, and the last change.
tags:
  - agents/state
updated: 2026-12-04
---

# Project Status

> [!abstract] Snapshot
> The template is the empty starter for MCAgents mods at `0.0.0`, built for Minecraft 26.3 on Fabric, NeoForge and Forge against core 0.15.0. `PROMPT.md` turns a copy into a named mod. The agent docs were rebuilt to the current layout on 2026-12-04.

## Implemented Capabilities

- An empty client-side mod per loader that starts `TemplateRuntime` with the game directory. See [[module-layout]].
- `TemplatePaths` resolving files under `MCAgents/template/`, with a test. See [[mod-files]].
- `PROMPT.md`: the one-time rename and setup for a new mod.
- Publish and Release workflows that ship nothing at `0.0.0`. See [[github-workflows]].

## Build and Test Health

| Check | Command | Last Result | Verified |
|-------|---------|-------------|----------|
| Build and tests | `./gradlew build` | not run in this task | 2026-12-04 |
| Publish workflow | `.github/workflows/publish.yml` on `master` | pass (stops at `0.0.0`) | 2026-10-30 |

## Versions and Environment

- `project-version` 0.0.0 (`gradle.properties`), fixed by [[0003-starter-stays-unversioned]].
- MCAgents core 0.15.0 (`mcagents-core` in `gradle/libs.versions.toml`).
- Minecraft 26.3, Fabric Loader 0.19.5, Fabric API 0.162.0+26.3, Fabric Loom 1.18.4, NeoForge 26.3.0.76, ModDevGradle 2.0.148, Forge 26.3-66.0.11, ForgeGradle 7.0.40, JUnit 6.1.3 (`gradle/libs.versions.toml`).
- Java 25; Gradle 9.7.1 (`gradle/wrapper/gradle-wrapper.properties`).

## Last Change

- [[2026-12-04-update-agent-docs|2026-12-04 Update Agent Docs]]
