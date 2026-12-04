---
name: Server Commands
description: The rule for any command this mod registers, namely a permission level matching its effect, a second check where the work is done, and replies that carry no secret.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[0004-command-permissions]]"
updated: 2026-12-04
---

# Server Commands

Every command this mod registers follows these rules, so a command a player should not use is never reachable by one.

## Rules and Invariants

- A command that only touches the player's own client (settings, keys, files) needs no permission level.
- A command that runs on a server and changes or reveals anything beyond the caller's own view (keys, money, files, other players) gets Brigadier's `requires` at the level that effect needs: `Commands.hasPermission(Commands.LEVEL_OWNERS)` for anything that spends the server owner's money or touches their keys. ^permission-level
- The check is made again where the work is done, so a second way in (a console bridge, a hologram button, another mod) is refused the same way. Core's `/agents` is the pattern: `requires` on the tree and `ServerCommandAuthority` on every call.
- A reply never contains a secret and goes to the caller alone (`sendSuccess(…, false)`).
- Prefer a hologram to a command for anything the player does in game; holograms reach only the player's own client.
- Never introduce a server command with no permission level, or one that checks only the command tree.
