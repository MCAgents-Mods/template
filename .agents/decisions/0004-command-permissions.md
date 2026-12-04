---
name: 0004 Command Permissions
description: A mod registers a command only behind the permission level its effect needs, checked again where the work is done.
tags:
  - agents/decision
date: 2026-10-30
status: accepted
related:
  - "[[server-commands]]"
---

# 0004 Command Permissions

## Context

On 2026-10-30 the owner asked for every command a player should not be able to use to sit behind a permission level, in every MCAgents mod.

## Decision

This repository carries the rule, so every mod copied from it starts with it. It compiles against core 0.15.0, whose `/agents` at level 4 is the pattern.

## Consequences

- A server command without a permission level, or with a check only on the command tree, must not be introduced.

## Evidence

- `wiki/logs/0/0/0/CHANGELOG.md`
- `git log` on `master`: "docs(rules): require a permission level on every server command" (2026-10-31)
