---
name: Module Layout
description: This mod's six Gradle modules, their names, the one-way dependency chain, the client-only rule, and how MCAgents core is compiled against but never bundled.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[gradle-build]]"
  - "[[mod-files]]"
source-paths:
  - api/
  - common/
  - platforms/
  - settings.gradle
updated: 2026-12-04
---

# Module Layout

MCAgentsTemplate is a client-side mod with the module layout every MCAgents mod shares. The reasoning is explained for humans in `wiki/information/architecture.md`.

## Structure

| Path | Gradle module | Holds today | May depend on |
|------|---------------|-------------|---------------|
| `api/` | `template-api` | `MCAgentsTemplate`: mod id, name and on-disk directory names. | The JDK and core's API. |
| `common/` | `template-common` | `TemplatePaths`, the mod's directory under a game directory, and its test. | `api/`, core, plain JVM libraries. |
| `platforms/shared/` | `template-shared` | `TemplateRuntime.start(Path)`, the start-up every loader calls. | All of the above and vanilla Minecraft. |
| `platforms/fabric/` | `template-fabric` | `TemplateFabricClient` and `fabric.mod.json`. | All of the above, Fabric. |
| `platforms/neoforge/` | `template-neoforge` | `TemplateNeoForgeClient` (client only) and `META-INF/neoforge.mods.toml`. | All of the above, NeoForge. |
| `platforms/forge/` | `template-forge` | `TemplateForgeMod` (starts on the client only), `META-INF/mods.toml` and `pack.mcmeta`. | All of the above, Forge. |

`settings.gradle` maps the Gradle names to the directories; they differ so this mod's `:api` never collides with core's in the composite build. The chain is one-way: `api/` ← `common/` ← `platforms/shared/` ← each loader module.

## Names

- Gradle projects and artifact ids are `template-{module}` under group `io.github.mcagentsmods`. Jars are `MCAgentsTemplate{Module}`.
- Packages are `io.github.mcagentsmods.template.{api|common|shared|fabric|neoforge|forge}`.
- The mod id is `mcagents_template` in every manifest, in `MCAgentsTemplate.MOD_ID`, and in the Loom and ModDevGradle `mods {}` blocks.
- `PROMPT.md` replaces every one of these names in a copy.

## Rules and Invariants

- The mod runs on the client only: `"environment": "client"` in `fabric.mod.json`, `side = "CLIENT"` on every dependency in both `.toml` manifests, `@Mod(dist = Dist.CLIENT)` on NeoForge, and Forge starts the mod only when `FMLEnvironment.dist.isClient()`. ^client-only
- Starting the mod never throws out of a loader's entry point. A failure is logged and the mod carries on without what it could not set up.
- `api/` holds contracts only: interfaces, records, enums, sealed types, abstract classes and constants. No logic, no I/O, no third-party dependency.
- `common/` compiles and tests without Minecraft. Pass Minecraft values in through an `api/` contract.
- `platforms/shared/` holds everything Minecraft-specific the loaders share, with no loader type.
- A loader module holds only its entry point, the registrations the loader insists on making itself, its events, and the game directory it hands to `TemplateRuntime.start`.
- Core is compiled against, never bundled: `core-api` and `core-common` are `compileOnlyApi`, and the `mcagents_core` mod provides them. Every manifest requires `mcagents_core` at the compiled-against version or newer. ^core-not-bundled
- What core does is not written again here: the model client, transport, request types, model naming and holograms are core's.
- The interface is in game, on core's holograms, never in a browser.
- Never introduce a Minecraft, loader or core version that differs from core's own catalog.

## Related

- [[gradle-build|Gradle Build]]: dependency scopes and jar assembly.
