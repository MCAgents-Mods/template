---
name: 2026-12-04 Repository Baseline
description: Baseline of the template's history up to the command permission rule, taken from the commit log, written when the history folder was created.
tags:
  - agents/history
  - area/repository
date: 2026-12-04
related:
  - "[[release-logs]]"
---

# 2026-12-04 Repository Baseline

## Summary

The template's history before `.agents/history/` existed, summarized from `git log` on `master`. Every change is also recorded in `wiki/logs/0/0/0/CHANGELOG.md`.

## Changes

- 2026-10-12: initial commit, the template repository rule (version stays `0.0.0`, no memory), the build and an empty mod for Fabric, NeoForge and Forge on core, `PROMPT.md`, and the Publish and Release workflows.
- 2026-10-13 to 2026-10-17: Forge `pack.mcmeta`, Minecraft 26.3 only, artifact ids `template-{module}` with only library modules published, and core 0.10.0 to 0.13.0.
- 2026-10-18: loader modules `implementation` only the mod's own modules; one `build.gradle` per platform module.
- 2026-10-22: every file a mod keeps in `MCAgents/{mod}/`, on core 0.14.0.
- 2026-10-31: a permission level on every server command, on core 0.15.0.

## Verification

- `git log --format='%cs %s'` on `master`.

## Agent Docs Updated

- None. This entry records history only.
