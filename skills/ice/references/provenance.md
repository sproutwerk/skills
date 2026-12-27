# Provenance

Source reviewed 2026-12-26. Runtime observations below date from 2026-11-29.

- Upstream: [LeontopodiumNivale14/Ices-Cosmic-Exploration](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration).
- Pinned revision: [`6c214cc820d63f8f1df4565dff2d5fd4a83a8d55`](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/tree/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55).
- Project: `ICE/ICE.csproj`, version 1.0.0.7, `Dalamud.NET.Sdk/15.0.0`,
  `net10.0-windows8.0`, ECommons 3.2.1.28.
- Installed ICE 1.0.0.7 manifest reported Dalamud API 15. The installed DLL SHA-256
  was `0f1aaa92d6f5a722a1ace999adc23778e737d24e61a8d0673a05bbd68763609a`.
  Its `ICE.IPC.IceCosmicExplorationIPC` was decompiled read-only; public provider
  methods and the setting switch matched the November snapshot. This does
  not prove the entire DLL was built from the pinned commit.
- Initial skill authoring was read-only. Later user-authorized operational trials
  on 2026-11-29 exercised this installed version: MIN and BOT leveling to 73,
  mission-boundary stop and resumed XP gain, a finite two-job ClassLevel agenda,
  vendor repair with an observed condition increase, and a saved-set gear upgrade
  followed by resumed gathering. A two-job 83 agenda had begun productive progress;
  its completion had not yet been verified when this note was written.
- The trials did not qualify crafting/fishing leveling, every supported planet,
  or an unattended 8–16 hour session. External finite supervisors and some manual
  handoffs were used. No additional game action was performed for this documentation
  update, and no private character, account, host or runtime records are bundled.

## Source map

All links below are immutable commit paths. Other relative source paths in this
skill are under the same repository's `ICE/` directory.

| Area | Source |
|---|---|
| Version/dependencies | [ICE.csproj](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/ICE.csproj) |
| Command handler | [ICE.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/ICE.cs) |
| IPC provider | [IceCosmicExplorationIPC.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/IPC/IceCosmicExplorationIPC.cs) |
| Artisan adapter | [ArtisanIPC.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/IPC/ArtisanIPC.cs) |
| Start and stop | [SchedulerMain.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/Scheduler/SchedulerMain.cs) |
| Goals and repair choice | [Task_CheckState.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/Scheduler/Tasks/Task_CheckState.cs) |
| Mission result and event | [Task_TurninMission.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/Scheduler/Tasks/Task_TurninMission.cs) |
| Repair implementation | [Task_Repair.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/Scheduler/Tasks/Task_Repair.cs) |
| Agenda schema | [Config_CosmicAgenda.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/ConfigFiles/Config_CosmicAgenda.cs) |
| Quick-level mission data | [CosmicMissionLists.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/Utilities/Cosmic_Helper/CosmicMissionLists.cs) |
| Collectables prerequisite | [QuestCheck.cs](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration/blob/6c214cc820d63f8f1df4565dff2d5fd4a83a8d55/ICE/Utilities/QuestCheck.cs) |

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
