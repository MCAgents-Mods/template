---
name: 0002 Mod Files Under MCAgents Directory
description: Every file this mod keeps lives in MCAgents/{repo}/ under the game directory, resolved by TemplatePaths.
tags:
  - agents/decision
date: 2026-10-22
status: accepted
related:
  - "[[mod-files]]"
---

# 0002 Mod Files Under MCAgents Directory

## Context

The owner wanted no mod to have to be asked again where its files go.

## Decision

On 2026-10-22 the owner set a permanent rule for every MCAgents mod: mod `{mod}` keeps its files in `.minecraft/MCAgents/{mod}/`, named for its repository. This mod uses `MCAgents/template/`.

## Consequences

- `MCAgentsTemplate.MOD_DIRECTORY` and `TemplatePaths` resolve every file.
- A moved file is carried over with core's `ModFiles.moveIfAbsent`.

## Evidence

- `common/src/main/java/io/github/mcagentsmods/template/common/TemplatePaths.java`
- `wiki/logs/0/0/0/CHANGELOG.md`
