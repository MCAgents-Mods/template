---
name: Mod Files on Disk
description: Where this mod keeps files on a player's disk, the one class that resolves them, and how a moved file is carried over.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[0002-mod-files-under-mcagents-dir]]"
source-paths:
  - api/src/main/java/io/github/mcagentsmods/template/api/MCAgentsTemplate.java
  - common/src/main/java/io/github/mcagentsmods/template/common/TemplatePaths.java
updated: 2026-12-04
---

# Mod Files on Disk

Every file the mod keeps, configuration and data alike, lives in `{game_dir}/MCAgents/template/`, the directory named for the repository.

## Rules and Invariants

- Nothing goes loose in the game directory or at the root of `MCAgents/`, which every MCAgents mod shares. ^mod-files-rule
- `MCAgentsTemplate.MOD_DIRECTORY` names the directory, and `TemplatePaths` is the one place that resolves it. Use `dataDirectory()` or `file(name)`; never build the path by hand.
- A file that moves is moved from its old place on start, before anything opens it, with core's `ModFiles.moveIfAbsent(legacy, target)`.
- Player data never goes into the repository.
