---
name: Run a Dev Client
description: Start a Minecraft development client with the mod loaded for Fabric, NeoForge or Forge. Use to check by hand that a loader starts the mod.
tags:
  - agents/skill
  - area/build
related:
  - "[[build-and-test]]"
updated: 2026-12-04
---

# Run a Dev Client

Starts Minecraft with the mod loaded, in the module's ignored `run/` directory.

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
