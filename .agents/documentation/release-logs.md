---
name: Release Logs
description: The layout of this repository's versioned change logs under wiki/logs/ and the list of every version, newest first.
tags:
  - agents/domain
  - area/documentation
related:
  - "[Release a Version](../skills/release-a-version/SKILL.md)"
source-paths:
  - wiki/logs/
updated: 2026-12-04
---

# Release Logs

Every version has a directory `wiki/logs/{Major}/{Minor}/{Patch}/` (numeric segments only, no `v`) holding `CHANGELOG.md`. The Release workflow uses that file as the GitHub release notes.

## Rules and Invariants

- Creating a version directory is a version claim and needs the owner's approval. See [[repository-conventions#^version-rule]].
- Add a row to the table below in the same commit that adds a version directory.

## Versions

| Version | Directory | Summary |
|---------|-----------|---------|
| 0.0.0 | `wiki/logs/0/0/0/` | The starter: the build, an empty mod for Fabric, NeoForge and Forge on core, `PROMPT.md`, the Publish and Release workflows, one jar per loader for Minecraft 26.3, files in `MCAgents/template/`, and the command permission rule, on core 0.15.0. |
