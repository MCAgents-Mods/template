---
name: Human Documentation Map
description: Where this repository's human-facing documentation lives under wiki/ and what each page covers, so an agent can open the one page it needs instead of copying it.
tags:
  - agents/domain
  - area/documentation
related:
  - "[[release-logs]]"
source-paths:
  - wiki/
updated: 2026-12-04
---

# Human Documentation Map

`wiki/` holds documentation written for people: plain Markdown, no frontmatter. Agent files reference these pages by path and never copy them.

## Rules and Invariants

- A change to a public type, module, command or workflow updates its `wiki/` page in the same commit.
- A page added to or removed from `wiki/` is added to or removed from this map in the same commit.
- Release notes under `wiki/logs/` are listed in [[release-logs]], not here.

## Pages

### Information

| Path | Purpose |
|------|---------|
| `wiki/information/architecture.md` | The module split, why each boundary exists, and how the mod reaches MCAgents core. |

### Environments

| Path | Purpose |
|------|---------|
| `wiki/environments/setup.md` | Toolchain requirements, where versions live, and the commands to build and run the mod locally. |

