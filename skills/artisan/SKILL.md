---
name: artisan
description: Operate, integrate, and debug the FFXIV Dalamud Artisan crafting plugin. Use for crafting lists, Endurance, HQ solvers, consumables, repair stalls, crafting-level progression, or IPC consumers coordinating Artisan with ICE and GatherBuddy Reborn.
license: "MIT for authored guidance; bundled Artisan source is BSD-3-Clause. See NOTICE.md."
metadata:
  compatibility: "Artisan 5.0.3.0, Dalamud API 15; source 516afcbaa5dd7434f029cf68791183c49da6e1aa, reviewed 2026-12-26."
---

# Artisan

Use Artisan for the craft execution part of a plan: a saved list, a bounded
single-recipe run, or the crafting component of another plugin's workflow.
It does not itself establish that supplies were delivered, the desired HQ
outputs were produced, or another worker is free to receive them.

## Choose the reference

| Task | Read |
|---|---|
| Plan and run lists or Endurance; diagnose skipped recipes, missing supplies or poor HQ results | [Crafting operations](references/operations.md) |
| Build an IPC consumer, pause for a trade, resume without duplicating crafts, change recipe settings | [IPC and lifecycle](references/ipc.md) |
| Assess self-repair, recover a repair stall, or set leveling targets for repair independence | [Repairs](references/repairs.md) |
| Coordinate leveling, ICE missions, or gathering instead of purchases | [Leveling and coordination](references/leveling.md) |
| Check versions, inspect exact source, or distinguish live evidence from source review | [Provenance](references/provenance.md), [notices](NOTICE.md) |

## Working sequence

1. Identify the loaded Artisan version and controlling workflow. A saved config
   or a directory containing a newer DLL does not prove that version is loaded.
   Match the source pin before depending on internal fields or solver identifiers.
2. Record the actual character/job, recipe IDs, craft counts, expected output
   yield and quality, current inventory, and a bounded stopping condition.
   Recipe IDs, result item IDs and saved list IDs are different identifiers.
3. Preflight ingredients, including every crystal/cluster slot, required books
   and equipment, usable gearsets, bag space, consumables and repairs. Check
   current stats for the equipped job rather than trusting another job's solver
   setup. Only gather or buy inputs within the user's task and spending scope.
4. Give one controller ownership of Artisan. A standalone list must not compete
   with ICE, another script, or a gathering workflow that may start its own work.
   Select a saved list by ID or use bounded `CraftItem`; check the signatures in
   the IPC reference instead of inventing a list-import or stop gate.
5. Verify the first real output and ongoing inventory gains. A dispatched start,
   an advancing index, `IsBusy=false`, or a list ending is not proof of success.
   Artisan can skip missing ingredients, locked books and unsuitable recipes.
6. For a handoff, request a stop once and wait for the current craft to finish
   and preparation to settle. `IsBusy` remains true for a paused processing list.
   Reconcile inventory transfers before resuming the original list.
7. Report completed HQ/NQ outputs and the exact unmet condition when progress
   stops. Preserve the remaining plan; do not replay the entire list to recover
   one missing item.

## Important boundaries

- `SetListPause(true)` can pause a processing list in 5.0.3.0. For an external handoff use
  `SetStopRequest(true)` and verify settlement; see [IPC](references/ipc.md).
- Prefer supported UI/import or IPC for configuration. If an authorized local
  workflow must edit JSON, wait until no list or Endurance run is processing,
  unload Artisan, verify unload, back up the actual config, edit, reload and
  verify. A paused list is still processing; unloading loses its in-memory work.
- Required HQ food/potions, recipe quality and HQ materials are separate choices.
  NQ ingredients can still produce HQ results; an HQ ingredient shortage is not
  automatically a missing-total-material shortage.
- Repair settings do not supply travel or another character's repair service.
  Do not describe an 8–16 hour run as unattended until supplies, repair recovery,
  progress checks and stopping behavior have been demonstrated over that run.

The operating rules here support already authorized work. Creating or reading
this skill does not start crafting, spending, travel or leveling on a client.
