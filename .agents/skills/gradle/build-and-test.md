---
name: Build and Test
description: Build the template's three mod jars and run its tests. Use before every pull request and after every change to the build or the placeholder names.
tags:
  - agents/skill
  - area/build
related:
  - "[[gradle-build]]"
updated: 2026-12-04
---

# Build and Test

Produces `MCAgentsTemplate{Loader}-{version}+{minecraft}.jar` in `platforms/{fabric,neoforge,forge}/build/libs/` and a passing test run.

## When to Use

- Before opening any pull request (see [[github-workflows#^no-pr-checks]]).
- After `PROMPT.md`'s renames in a copy.

## Prerequisites

- JDK 25 for Gradle itself.
- Core: a checkout at `../core`, or `GITHUB_ACTOR` and `GITHUB_TOKEN`. See [[gradle-build#How Core Is Resolved]].

## Steps

1. Build every module, run the tests, and produce all three jars:
   ```bash
   ./gradlew build
   ```
2. Or run only the `common/` tests, without Minecraft:
   ```bash
   ./gradlew :template-common:test
   ```

## Verification

- `BUILD SUCCESSFUL`, and three jars in `platforms/{fabric,neoforge,forge}/build/libs/`.

## Related

- [[run-dev-client|Run a Dev Client]]
