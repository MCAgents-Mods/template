---
name: 0003 Starter Stays at 0.0.0 Without Memory
description: The template repository never changes its version from 0.0.0 and never keeps .agents/memory/, because everything in it is copied into every new mod.
tags:
  - agents/decision
date: 2026-10-12
status: accepted
related:
  - "[[starter-repository]]"
---

# 0003 Starter Stays at 0.0.0 Without Memory

## Context

Every new MCAgents mod starts as a copy of this repository. A version or task memory kept here would be copied into every mod as if it were the mod's own.

## Decision

The owner set both rules on 2026-10-12: `project-version` stays `0.0.0`, the only change log is `wiki/logs/0/0/0/CHANGELOG.md`, and `.agents/memory/` is never created.

## Consequences

- A task chain's record slot is replaced by a "Planned" entry in the 0.0.0 changelog, and its release branch is `release/0.0.0`.
- The Publish and Release workflows ship nothing from the template.
- `PROMPT.md` removes these rules in a copy and resets `.agents/state/` and `.agents/history/`.

## Evidence

- `gradle.properties`
- `git log` on `master`: "chore: add the template repository rule" (2026-10-12)
