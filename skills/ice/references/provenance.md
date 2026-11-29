# Provenance

Reviewed 2026-11-29.

- Upstream: [LeontopodiumNivale14/Ices-Cosmic-Exploration](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration).
- Pinned revision: [`cf564300b693874c04af54ff9852e3564224f670`](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/tree/cf564300b693874c04af54ff9852e3564224f670).
- Project: `ICE/ICE.csproj`, version 1.0.0.7, `Dalamud.NET.Sdk/15.0.0`,
  `net10.0-windows8.0`, ECommons 3.2.1.15.
- Installed ICE 1.0.0.7 manifest reported Dalamud API 15. The installed DLL SHA-256
  was `0f1aaa92d6f5a722a1ace999adc23778e737d24e61a8d0673a05bbd68763609a`.
  Its `ICE.IPC.IceCosmicExplorationIPC` was decompiled read-only; public provider
  methods and the setting switch matched the source reviewed here. This does
  not prove the entire DLL was built from the pinned commit.
- No ICE operation, leveling mission, repair, or UI callback was live-tested as
  part of writing this skill. No runtime configuration was changed.

## Source map

All links below are immutable commit paths. Other relative source paths in this
skill are under the same repository's `ICE/` directory.

| Area | Source |
|---|---|
| Version/dependencies | [ICE.csproj](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/ICE.csproj) |
| Command handler | [ICE.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/ICE.cs) |
| IPC provider | [IceCosmicExplorationIPC.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/IPC/IceCosmicExplorationIPC.cs) |
| Artisan adapter | [ArtisanIPC.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/IPC/ArtisanIPC.cs) |
| Start and stop | [SchedulerMain.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/Scheduler/SchedulerMain.cs) |
| Goals and repair choice | [Task_CheckState.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/Scheduler/Tasks/Task_CheckState.cs) |
| Mission result and event | [Task_TurninMission.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/Scheduler/Tasks/Task_TurninMission.cs) |
| Repair implementation | [Task_Repair.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/Scheduler/Tasks/Task_Repair.cs) |
| Agenda schema | [Config_CosmicAgenda.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/ConfigFiles/Config_CosmicAgenda.cs) |
| Quick-level mission data | [CosmicMissionLists.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/Utilities/Cosmic_Helper/CosmicMissionLists.cs) |
| Collectables prerequisite | [QuestCheck.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/cf564300b693874c04af54ff9852e3564224f670/ICE/Utilities/QuestCheck.cs) |

The `ICE` prefix follows ECommons' documented `EzIPC.Init` default of the
provider plugin's internal name. The ICE provider calls `EzIPC.Init(this)` and
its installed internal name is `ICE`.

Game-access prerequisites were checked against the official
[7.21 patch notes](https://na.finalfantasyxiv.com/lodestone/topics/detail/5078f41351ca968c3b37382ec8eaa2249ccfd9fc/)
and [A Cosmic Homecoming quest page](https://na.finalfantasyxiv.com/lodestone/playguide/db/quest/ca187a60a9b/).
Recheck the installed game's current quest data for later access changes.

## Refreshing

Compare the installed provider, scheduler start/stop, agenda checks, repair paths,
mission-ID data and Artisan adapter before updating the pin. A version match is
useful but not proof that internal implementation is unchanged. Update NOTICE.md,
this record, and the parent repository's sources.json together.
