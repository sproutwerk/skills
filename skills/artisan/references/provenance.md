# Provenance and validation

Source reviewed 2026-12-26. Runtime observations below date from 2026-11-29.

| Component | Evidence |
|---|---|
| Repository | [PunishXIV/Artisan](https://github.com/PunishXIV/Artisan) |
| Source revision | [`516afcbaa5dd7434f029cf68791183c49da6e1aa`](https://github.com/PunishXIV/Artisan/tree/516afcbaa5dd7434f029cf68791183c49da6e1aa) |
| Version in source project | `5.0.3.0` |
| Manifest API level | `15` |
| Previously tested DLL | `4.0.5.27`, SHA-256 `f6d2365504c749cb9948a5529f3353c226af5c2a9fcd5664968e44fe94bf5bfb` |
| Source licensing | BSD 3-Clause, `Copyright (c) 2023, Puni.sh`; [original license](source/Artisan/LICENCE.md) |

The 2026-11-29 comparison used the older 4.0.5.27 provider. Its registered gate
set and the inspected `IsBusy`, `SetListPause`, `CraftItem` and `StartListById`
behavior matched that earlier source. Version 5.0.3.0 changed the pause guard
and accepts English names for built-in solvers alongside translated names. A matching version label and selected-method
comparison do not establish that every source file exactly reproduces the DLL.
Recheck actual loaded assemblies after updates or reloads, especially when using
reflection. Do not select an unloaded same-version assembly from a cached list.

During an earlier authorized production session on version 4.0.5.27, the
following behavior was observed: starting existing lists, first and subsequent
HQ output gains, list completion with index reset, `SetStopRequest(true)` waiting
for the current craft to settle while retaining the list, and resuming the same
list with `false`. A paused processing list continued reporting busy. An external
NPC repair adapter using Artisan's repair routines verified condition restoration
and payment before crafting resumed. These observations are evidence for those
paths, not a full validation of all IPC, solvers, leveling or unattended repair.

A later authorized production run on the same installed build verified exactly
one `CraftItem(recipe, 1)` HQ result with no NQ gain, exact raw-material and
cluster consumption, and drained Endurance/queues. A saved list's self-repair
also restored equipment condition and continued crafting without an NPC trip.
These extend the observed paths; they do not qualify every job's equipment for
self-repair. See the IPC reference for the separate list and Endurance settings
and for stale list fields during an Endurance craft.

A subsequent production observation found an intermediate NQ result from a
condition-sensitive Raphael macro despite configured HQ consumables. A bounded
Standard solver trial produced HQ below maximum quality; it did not establish
reliability. Temporary solver change and reset were verified at a paused, drained
list boundary, preserving progress. The operations guidance distinguishes these
observations from source-only adversarial-generation behavior.

This skill was created by source inspection and document validation. No new game
actions were run to validate the skill. ICE coordination, GatherBuddy handoffs,
party-member repairs and 8–16 hour supervisory behavior are planning/integration
guidance, not reported end-to-end runtime tests.

## Included source

The [source manifest](source-manifest.json) contains file hashes and original
paths. Files are copied unchanged from the pin and are loaded only as needed:

- `Artisan/IPC/IPC.cs`: public registrations, settings and list controls.
- `Artisan/Artisan.cs`: command parsing and stop/resume behavior.
- `Artisan/Autocraft/Endurance.cs`: repeated crafting and its stopping conditions.
- `Artisan/Autocraft/RepairManager.cs`: repair capability and repair execution.
- `Artisan/Autocraft/ConsumableChecker.cs`: item/buff requirements.
- `Artisan/CraftingList/CraftingList.cs`: model, skip decisions and processing.
- `Artisan/CraftingList/CraftingListUI.cs`: startup and ingredient checks.
- `Artisan/CraftingLogic/RecipeConfig.cs`: effective solver/consumable precedence.
- `Artisan/GameInterop/PreCrafting.cs`: preparation queue and consumable checks.
- Project, manifest and upstream license for version/attribution evidence.

This subset is an inspection reference, not a complete source distribution or a
buildable plugin. To compile Artisan itself, use the pinned upstream checkout
and its own project/dependency instructions.
