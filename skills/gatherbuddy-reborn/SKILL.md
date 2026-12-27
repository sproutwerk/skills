---
name: gatherbuddy-reborn
description: "Operate, integrate, and debug FFXIV GatherBuddy Reborn (GBR): bounded mining and botany lists, gathering during downtime, gatherer leveling, fishing dependencies, AutoGather, vendor and Vulcan IPC. Use for gathering supply plans or stalled GBR automation; use Artisan for crafting and ICE for Cosmic Exploration leveling."
license: MIT for authored guidance; bundled upstream files retain Apache-2.0. See NOTICE.md.
---

# GatherBuddy Reborn

This skill describes **GatherBuddy Reborn 7.5.8.33**, Dalamud API 15, at commit
`3f1feee2da159b7014497d87a41cdbe0710f3029`. It is the CombatReborn fork,
internal name `GatherBuddyReborn`, not upstream GatherBuddy. Its public IPC
version is **2**. The separate automation API reports **1**. Match the loaded build before applying the reference;
installed folders can contain older versions.

For MTR travel, choose **MappingTheRealm** under **Navigation plugin**.
Auto prefers NavReborn when both are loaded.

## Choose the task

- For bounded resource gathering, downtime priorities, leveling prerequisites,
  repairs, and failure diagnosis: [operations](references/operations.md).
- For exact IPC names, commands, enable/stop behavior, and consumer design:
  [control](references/control.md).
- For list quantities, retainer counts, import format, and fallback behavior:
  [lists](references/lists.md).
- For source pins, installed-assembly checks, and validation limits:
  [provenance](references/provenance.md).

## Working rules

Identify item IDs and actual gatherable locations before allocating work.
Resolve crafted, vendor, tomestone, monster-drop, and gathered ingredients
separately. Finding an item name does not prove a particular character can
reach or gather it.

Inventory quantities in GBR lists are **stock targets**, not requested gains.
Account for other enabled lists and optional retainer counts before setting a
target. Use fresh destination inventory to establish the gain needed; verify
actual local output before a handoff or before cancelling a purchase.

For downtime work, use a finite normal gathering list with a deadline. Give
urgent submaterials, materia, crafting, and distribution precedence according
to the user's policy. GBR's `Fallback` flag only chooses extra items at an
already visited node; it does not schedule independent downtime work.

Use explicit enable/disable controls rather than toggles. Read the enabled
state back after dispatch. `Waiting` can mean a timed node is unavailable;
`Idle...` can follow a stop or failure. Neither proves quantity completion.
After stopping, verify navigation and gathering/fishing have settled before
another plugin takes control of the character.

This skill supplies reference guidance, not a running scheduler. A finite
MIN/BTN resource run and explicit stop were verified on 7.5.8.9; see
[validation limits](references/provenance.md). That ten-minute run does not
establish an unattended 8–16 hour duration, leveling, or fishing readiness.
