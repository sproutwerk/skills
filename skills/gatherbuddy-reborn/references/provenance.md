# Provenance and verification

Source reviewed 2026-12-26. Runtime observations below date from 2026-11-29.

| Component | Pin |
|---|---|
| Repository | [FFXIV-CombatReborn/GatherBuddyReborn](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn) |
| Commit | `3f1feee2da159b7014497d87a41cdbe0710f3029` |
| Release tag | `7.5.8.33` (points at that commit) |
| Project | `GatherBuddy/GatherBuddy.csproj`, Dalamud.NET.Sdk 15.0.0, net10.0 Windows target |
| Previously tested assembly | GatherBuddyReborn 7.5.8.9, SHA-256 `e3f1d169237aa94505c40dde66a9894c35a60b991450b85a4b1ff510250df0df` |
| Public IPC | Version 2, prefix `GatherBuddyReborn.` |

The csproj's source version is `0.0.0.0`; the release workflow injects the tag
into assembly/file/package/informational versions. Do not mistake that placeholder
for the installed runtime version. An older installed directory alone is also
not evidence of which build is loaded.

The earlier 7.5.8.9 assembly's `GatherBuddy.Plugin.GatherBuddyIpc` was decompiled
read-only and matched the six functions and two events documented in
[control](control.md). The separate automation API was reviewed in the 7.5.8.33 source only. No plugin build was attempted.

A separately authorized resource run on 2026-11-29 qualified one finite normal
list across MIN and BTN. Four stock targets of 100/30/30/30 started from zero
local inventory and yielded 108/31/40/32 in approximately ten minutes. Other
lists, fallback, retainer counting, maps, reduction, extraction and automatic
home return were disabled. The loaded list was checked after a backed-up,
plugin-unloaded configuration edit and reload. Public explicit enable/disable
calls and native bag counts established progress and completion; after the
stop, native gathering readiness and stopped navigation/travel were verified.
The supervisor tolerated one transient read error without restarting the work.

This qualifies that bounded resource path, including yield overshoot. It does
not establish fishing, leveling, long-duration supervision, every node route,
repair recovery or folklore-book eligibility. The four targets were untimed
and did not depend on folklore. Other behavior remains source-reviewed.

Relevant source at this pin:

- [GatherBuddyIpc.cs](source/GatherBuddy/Plugin/GatherBuddyIpc.cs): public gates/events.
- [AutoGatherList.cs](source/GatherBuddy/AutoGather/Lists/AutoGatherList.cs): serialized fields and import versions.
- [GatherableExtensions.cs](source/GatherBuddy/AutoGather/Extensions/GatherableExtensions.cs): local and retainer counts.
- [AutoGather.Repair.cs](source/GatherBuddy/AutoGather/AutoGather.Repair.cs): repair thresholds and capability checks.
- [AutoGather.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/AutoGather.cs): enable/disable, waiting, gearsets, collectable and fishing prerequisites.
- [ActiveItemList.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/Lists/ActiveItemList.cs): node eligibility, time windows and target comparisons.
- [AutoGatherListsManager.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/Lists/AutoGatherListsManager.cs): persistence and summed active quantities.
- [AutoGather.Gather.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/AutoGather.Gather.cs): fallback slots inside the current node.
- [AutoGather.Config.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/AutoGather.Config.cs): optional features and defaults.
- [AutoGather.AutoHook.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/AutoGather.AutoHook.cs): fishing preset handling.
- [Executor.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/Plugin/Executor.cs) and [commands](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/GatherBuddy.Commands.cs): command routing.

The README's older ten-stack description is less precise than this release's
list normalization (1..999999) and separate inventory caps; the skill follows
source behavior and still requires a finite allocation and available capacity.
When updating, review these files and the installed provider again, preserve
upstream source bytes and licenses, and update both the source manifest and the
repository's `sources.json` entry.
