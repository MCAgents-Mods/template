---
name: build-and-test
description: Build the template's three mod jars and run its tests. Use before every pull request and after every change to the build or the placeholder names. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/build
  updated: "2026-12-14"
  related:
    - "[[gradle-build]]"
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

- [Run a Dev Client](../run-dev-client/SKILL.md)
