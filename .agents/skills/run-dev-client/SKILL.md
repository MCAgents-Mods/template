---
name: run-dev-client
description: Start a Minecraft development client with the mod loaded for Fabric, NeoForge or Forge. Use to check by hand that a loader starts the mod. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/build
  updated: "2026-12-14"
  related:
    - "[Build and Test](../build-and-test/SKILL.md)"
---

# Run a Dev Client

Starts Minecraft with the mod loaded, in the module's ignored `run/` directory.

## When to Use

- To check by hand that a loader starts the mod.

## Prerequisites

- Core's jar for the same loader and Minecraft version copied into that loader module's `run/mods/`. `runClient` does not put core in the game.
- A display. A 26.3 client needs an sRGB surface; a virtual display (Xvfb) offers one only through a Vulkan driver such as Mesa's lavapipe.

## Steps

1. Run the client for one loader:
   ```bash
   ./gradlew :template-fabric:runClient
   ./gradlew :template-neoforge:runClient
   ./gradlew :template-forge:runClient
   ```
2. For NeoForge on a virtual display, set `earlyWindowControl = false` in the run's `config/fml.toml`.

## Verification

- The main menu loads with the mod and core listed.
