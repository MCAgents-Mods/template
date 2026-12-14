---
name: GitHub Workflows
description: What this repository's two GitHub Actions workflows (Publish and Release) do, and why they ship nothing while the version is 0.0.0.
tags:
  - agents/domain
  - area/ci
related:
  - "[Release a Version](../skills/release-a-version/SKILL.md)"
source-paths:
  - .github/workflows/
updated: 2026-12-04
---

# GitHub Workflows

Two workflows run on `master`. Nothing runs on a pull request. Neither names the mod, so they need no change when it is renamed.

## Structure

| File | Trigger | What it does |
|------|---------|--------------|
| `.github/workflows/publish.yml` | Push to `master`, or by hand | Reads `project-version`. Stops at `0.0.0` or when tag `v{version}` exists. Otherwise builds, publishes the library modules and pushes the tag. |
| `.github/workflows/release.yml` | After each Publish run on `master` | Attaches one jar per loader to the new tag's GitHub release; nothing at `0.0.0`. |

## Rules and Invariants

- Merging a version above `0.0.0` publishes it, and a published version can never be overwritten. The core version the catalog pins must already be published.
- Run `./gradlew build` before opening a pull request. No check runs on it. ^no-pr-checks
