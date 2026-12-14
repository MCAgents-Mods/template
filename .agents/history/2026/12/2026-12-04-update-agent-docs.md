---
name: 2026-12-04 Update Agent Docs
description: Rebuilt AGENTS.md and .agents/ to the owner's agent-docs layout, replacing the index tree with domain docs, skills, state, history and decisions, and taught PROMPT.md the new layout.
tags:
  - agents/history
  - area/agent-docs
date: 2026-12-04
related:
  - "[Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md)"
  - "[[starter-repository]]"
---

# 2026-12-04 Update Agent Docs

## Summary

The owner asked for every repository's agent docs to follow one layout: `AGENTS.md` as a short index, and `.agents/` split into domain folders, `skills/`, `state/`, `history/` and `decisions/`. The template's index tree, rules and agent wiki were folded into that layout, and `PROMPT.md` now sets up a copy against it, resetting state and history for the new mod. Part of a coordinated change with `core` and `chat`.

## Changes

- `AGENTS.md`: rewritten as the entry index, keeping the "Read `PROMPT.md` first" section.
- `.agents/index/`, `.agents/rules/`, `.agents/wiki/`: removed; their content moved into the files below.
- `PROMPT.md`: names the new paths in its tasks and clean-up, and resets `.agents/state/` and `.agents/history/` in a copy.
- Build-script comments in `api/`, `common/` and `platforms/` that named `.agents/rules/repository.md`: repointed to `.agents/architecture/module-layout.md`.

## Verification

- Duplicate-name, frontmatter and wikilink checks from [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md#verification): clean.

## Agent Docs Updated

- Created: [[module-layout]], [[mod-files]], [[server-commands]], [[starter-repository]], [[gradle-build]], [[github-workflows]], [[repository-conventions]], [[git-workflow]], [[human-docs-map]], [[release-logs]].
- Created skills: [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md), [Connect the Shared Instruction Server](../../../skills/connect-shared-instructions/SKILL.md), [Build and Test](../../../skills/build-and-test/SKILL.md), [Run a Dev Client](../../../skills/run-dev-client/SKILL.md), [Run a Task Chain](../../../skills/run-a-task-chain/SKILL.md), [Release a Version](../../../skills/release-a-version/SKILL.md).
- Created state: [[project-status]], [[open-work]], [[known-issues]].
- Created decisions: [[0001-minecraft-latest-only]], [[0002-mod-files-under-mcagents-dir]], [[0003-starter-stays-unversioned]], [[0004-command-permissions]], [[decisions-index]].
- Created: [[history-index]], [[2026-12-04-repository-baseline]].
