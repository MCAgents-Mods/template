---
name: Gradle Build
description: How the template's Gradle build is configured (toolchain, version catalog, how core is resolved, dependency scopes, jar assembly) and its build pitfalls.
tags:
  - agents/domain
  - area/build
related:
  - "[Build and Test](../skills/build-and-test/SKILL.md)"
  - "[[module-layout]]"
source-paths:
  - build.gradle
  - settings.gradle
  - gradle.properties
  - gradle/
  - platforms/shared/build.gradle
  - platforms/fabric/build.gradle
  - platforms/neoforge/build.gradle
  - platforms/forge/build.gradle
updated: 2026-12-04
---

# Gradle Build

The build runs on Gradle 9.7.1 through the committed wrapper and compiles for Java 25. Always use `./gradlew`.

## Structure

| Path | Role |
|------|------|
| `settings.gradle` | Module map, plugin repositories, and the composite build of core. |
| `build.gradle` | Group and version for every module, the three loader plugins. |
| `gradle.properties` | Project identity only: organization, repository, `project-version`. |
| `gradle/libs.versions.toml` | Every coordinate; the Minecraft block names the version once; `mcagents-core` pins core. |
| `platforms/{shared,fabric,neoforge,forge}/build.gradle` | Each platform module's whole build, one folder each. |

## How Core Is Resolved

- `settings.gradle` builds a checkout at `../core` (or `-Pcore-build=…`) together with this mod.
- Without a checkout, Gradle reads core from GitHub Packages, which needs `GITHUB_ACTOR` and `GITHUB_TOKEN` even though core is public, and fails without them.

## Rules and Invariants

- Only the loader modules declare `implementation`, and only for this mod's own modules. Everything provided by someone else is `compileOnly`: core, Fabric Loader, Fabric API and Forge, the last three with a `runtimeOnly` line for `runClient`. ^scopes
- Each loader jar merges `api/`, `common/` and `platforms/shared/` through its `jar` task. A third-party runtime library is nested with the loader's mechanism (Loom's `include`, NeoForge's `jarJar`), never merged.
- Keep the Minecraft, loader and core versions the same as core's own catalog.
- Moving to a new Minecraft release replaces the catalog block and Forge's pack formats in `platforms/forge/src/main/resources/pack.mcmeta`; no folder or project is renamed. See [[0001-minecraft-latest-only]].

> [!warning] Gradle needs Java 25
> Fabric Loom 1.18, the first for 26.3, refuses an older JVM, and needs Gradle 9.7 or newer.

> [!note] First build is slow
> Loom, ModDevGradle and ForgeGradle each fetch and prepare their own copy of Minecraft.

> [!warning] The Forge jar needs pack.mcmeta
> Without it Forge refuses the jar's resources and crashes when a world is created. Copy `min_format` and `max_format` from the Forge build's own `pack.mcmeta` when the catalog moves.

## Related

- [Build and Test](../skills/build-and-test/SKILL.md)
