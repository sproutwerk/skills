# IPC and commands

Source: `ICE/IPC/IceCosmicExplorationIPC.cs` and `ICE/ICE.cs` at the
[pinned revision](provenance.md). The November DLL check predates the relic-run gates.
ECommons registers the provider under the plugin's internal name, `ICE`.

## Relic runs

`ICE.ApiVersion()` returns 1 for this interface. The project still declares
1.0.0.7, so probe the gates even when the installed version looks right.
On the framework thread call `ICE.StartRelicRun(uint job, int targetStage,
uint battleJob)` once. ICE must be idle in a Cosmic zone on the requested
job (8 through 18), with loaded tool research, a higher stage available in
that zone and a battle-job gearset for the turn-in swap.

Read `ICE.RelicRunStatus()` on refusal and during the run. Expect `Idle`,
`Running`, `Done` or `Stopped: reason`. Bound the wait and verify the stage.
`ICE.StopRelicRun()` only stops relic runs started through this interface.
It has no caller ID. Coordinate ownership before stopping. The run leaves
the saved agenda intact.

## Provider surface

| Gate | Signature | Meaning |
|---|---|---|
| `ICE.IsRunning` | `Func<bool>` | Scheduler state differs from Idle. Includes waiting; not proof of useful progress. |
| `ICE.CurrentState` | `Func<string>` | Scheduler enum rendered as text. |
| `ICE.CurrentMission` | `Func<uint>` | Current lunar mission ID. Read with actual character and territory. |
| `ICE.Enable` | `Action` | Sets Start and captures the current job; not an awaitable mission start. |
| `ICE.Disable` | `Action` | Sets Idle, aborts ICE's task manager, restores stored Pandora states and stops active vnavmesh movement. |
| `ICE.AddMissions` | `Action<HashSet<uint>>` | Enables IDs and saves; unknown IDs are indexed directly and can throw. |
| `ICE.RemoveMissions` | `Action<HashSet<uint>>` | Disables IDs and saves; validate IDs first. |
| `ICE.ToggleMissions` | `Action<HashSet<uint>>` | Flips IDs and saves; retrying can undo the first change. |
| `ICE.OnlyMissions` | `Action<HashSet<uint>>` | Disables existing selections, enables known provided IDs, saves. Unknown IDs are ignored. |
| `ICE.ClearAllMissions` | `Action` | Disables all mission selections and saves. |
| `ICE.FlagMissionArea` | `Action<uint>` | Opens/flags a known mission's gathering area; not navigation or mission acceptance. |
| `ICE.ChangeSetting` | `Action<string, bool>` | Only the exact keys below. |
| `ICE.ChangeSettingAmount` | `Action<string, int>` | Only `CosmoCreditsCap` and `LunarCreditsCap`; no provider-side range validation. |
| `ICE.MissionCompleted` | no-payload event | Wake-up signal from the post-turn-in path; observe progress instead of using it as a durable receipt. |

`ChangeSetting` recognizes `OnlyGrabMission`, `StopAfterCurrent`,
`StopOnceHitCosmoCredits`, `StopOnceHitLunarCredits`, and `XPRelicGrind`.
Unknown keys silently return. `XPRelicGrind` selects RelicMode regardless of the
boolean argument, including false. There is no corresponding public setter for
LevelMode, agenda entries, TargetLevel, or repair settings. Do not manufacture
keys from configuration property names.

`StopAfterCurrent` is a runtime mission setting. It is cleared by the relevant
mission completion/manual paths; calling `C.Save()` in the setter does not make
that runtime field a restart-safe promise. Persist the supervisor's intent and
reconcile after reload. Mission IDs are `uint`; the mutator argument is a
`HashSet<uint>`, not an untyped JSON array unless an adapter explicitly converts it.

## Commands

`/ice`, `/icecosmic`, and `/IceCosmic` reach the same handler. With no arguments,
the command toggles the main window.

| Command | Effect |
|---|---|
| `/ice start` / `/ice stop` | Same scheduler start/disable path as IPC. |
| `/ice s` or `/ice settings` | Opens settings. |
| `/ice d` or `/ice debug` | Opens debug window. |
| `/ice i` | Opens information window. |
| `/ice add <id> ...` | Enables valid mission IDs and saves. |
| `/ice remove <id> ...` | Disables valid IDs and saves. |
| `/ice toggle <id> ...` | Flips valid IDs and saves. |
| `/ice only <id> ...` | Replaces selection in memory; this command branch does not call Save in the pin. Prefer the saving IPC for persistent replacement. |
| `/ice clear` | Clears selection and saves. |
| `/ice flag <id>` | Flags a known area only while in a cosmic zone. |
| `/ice help` | Prints command help. |

Mission command parsing uses integer parsing and does not provide a transactional
batch-validation layer. Validate all intended IDs before sending a command.

## Stop and handoff

For a routine handoff, request `ChangeSetting("StopAfterCurrent", true)` and
observe the mission boundary. Give the current mission a bounded completion
window. If it stalls, record state, mission, job, zone, elapsed time and downstream
activity before disabling ICE.

`Disable` does not explicitly issue Artisan's stop request or disable AutoHook.
A false `IsRunning` therefore does not establish that a craft, fishing action,
plugin task, or in-game mission has ended. Inspect those owners separately and
use their documented stop behavior if the authorized handoff requires it.
Do not use ICE as a generic stop button while unrelated navigation is running:
its disable path stops active vnavmesh movement without an ownership lease.

Do not count `MissionCompleted` callbacks as exactly-once results across reloads.
The event carries no character, mission, result or operation ID. Re-read actual
level/experience, mission completion state and relevant counters, retaining
before/after evidence in the supervising application.
