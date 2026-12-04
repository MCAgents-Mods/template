---
name: 0001 Only the Latest Minecraft Release
description: Every MCAgents mod, this one included, supports exactly one Minecraft version, the latest release, named once in the version catalog.
tags:
  - agents/decision
date: 2026-10-16
status: accepted
related:
  - "[[gradle-build]]"
---

# 0001 Only the Latest Minecraft Release

## Context

Supporting two Minecraft versions doubled every build, release and dev-client check in the MCAgents mods.

## Decision

The owner decided, as permanent, on 2026-10-16: every MCAgents mod supports exactly one Minecraft version, the latest release (26.3 today). The catalog's Minecraft block in `gradle/libs.versions.toml` names it once, and each platform module is one folder.

## Consequences

- Moving to a new release replaces the catalog block and Forge's pack formats, and renames no folder or project.
- Jar names carry the Minecraft version (`+{minecraft}`); project names and artifact ids do not.

## Evidence

- `gradle/libs.versions.toml`
- `wiki/logs/0/0/0/CHANGELOG.md`
