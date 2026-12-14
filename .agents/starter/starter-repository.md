---
name: Starter Repository Rules
description: Rules that hold only while this repository is the MCAgents mod template, namely the version stays 0.0.0, no .agents/memory/ exists, and task chains record into the 0.0.0 changelog. PROMPT.md deletes this file when a copy becomes a mod.
tags:
  - agents/domain
  - area/template
related:
  - "[[0003-starter-stays-unversioned]]"
source-paths:
  - PROMPT.md
  - gradle.properties
updated: 2026-12-04
---

# Starter Repository Rules

This repository is the starter every new MCAgents mod is copied from, so everything it holds is copied into every mod.

## Is This the Template?

Run `git remote get-url origin`. If it ends in `MCAgents-Mods/template`, this file applies and `PROMPT.md` must not be followed. Otherwise this is a copy: follow `PROMPT.md`.

## Rules and Invariants

- `project-version` in `gradle.properties` stays `0.0.0`. Never change it here, not for a release, a breaking change or a request. If a task asks for a bump, decline, name this rule, and say the version moves only in a mod made from the template. ^version-stays
- The only version directory is `wiki/logs/0/0/0/`. A change worth recording is appended to that changelog.
- Never create `.agents/memory/` or any file under it. ^no-memory
- The Publish and Release workflows ship nothing here, because the version is `0.0.0`.
- `.agents/history/` and `.agents/state/` describe the template. `PROMPT.md` resets both for a new mod.

## Task Chains in the Starter

These override [Run a Task Chain](../skills/run-a-task-chain/SKILL.md) and [Release a Version](../skills/release-a-version/SKILL.md) while this repository is the template:

1. Task 1 on `plan/{slug}` appends a "Planned on {date}" entry to `wiki/logs/0/0/0/CHANGELOG.md` instead of writing a task record.
2. The final task is on `release/0.0.0`. It rewrites that entry to say what landed, with a "What a reader has to do" line, updates the 0.0.0 row in [[release-logs]], writes the history entry, and commits `chore(release): record {change} in 0.0.0`. `project-version` stays `0.0.0`.

## Lifetime

`PROMPT.md` deletes this file, the `.agents/starter/` folder, decision `0003-starter-stays-unversioned.md` and the lines that link them while turning a copy into a mod. From then on the mod versions itself and keeps task records like any other repository.
