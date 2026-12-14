---
name: Known Issues
description: Known bugs, limitations, and technical debt currently present in the template.
tags:
  - agents/state
updated: 2026-12-04
---

# Known Issues

## No Pull Request Checks ^no-pr-ci

- **Where:** `.github/workflows/`
- **Symptom:** Publish and Release run only on `master`. A pull request is never built or tested.
- **Workaround:** Run `./gradlew build` before opening a pull request.
- **Evidence:** `.github/workflows/publish.yml`

## Dev Client Lacks Core ^dev-client-core

- **Where:** `platforms/{fabric,neoforge,forge}/build.gradle`
- **Symptom:** `runClient` does not put core in the development game.
- **Workaround:** Copy core's jar for the same loader into that module's `run/mods/`. See [Run a Dev Client](../skills/run-dev-client/SKILL.md).
- **Evidence:** `wiki/environments/setup.md`
