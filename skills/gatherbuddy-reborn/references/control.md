# Control and integration

Source: [GatherBuddyIpc.cs](source/GatherBuddy/Plugin/GatherBuddyIpc.cs),
[Executor.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/24f24fd5e91035a4c61230f6681e2ef11f085fea/GatherBuddy/Plugin/Executor.cs),
[commands](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/24f24fd5e91035a4c61230f6681e2ef11f085fea/GatherBuddy/GatherBuddy.Commands.cs),
and [AutoGather.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/24f24fd5e91035a4c61230f6681e2ef11f085fea/GatherBuddy/AutoGather/AutoGather.cs).

## Public IPC version 2

The prefix is exactly `GatherBuddyReborn.`. Functions use `InvokeFunc`; the
setter is an action using `InvokeAction`. Do not substitute a bool return for
its `void` result.

| Full gate | Signature | Meaning |
|---|---|---|
| `GatherBuddyReborn.Version` | `Func<int>` | Returns 2 at this pin. |
| `GatherBuddyReborn.Identify` | `Func<string, uint>` | Resolves a gatherable or fish; zero means no match. |
| `GatherBuddyReborn.IsAutoGatherEnabled` | `Func<bool>` | Requested automation mode, not proof of progress. |
| `GatherBuddyReborn.GetAutoGatherStatusText` | `Func<string>` | Human-readable status, not a stable enum. |
| `GatherBuddyReborn.SetAutoGatherEnabled` | `Action<bool>` | Enables or disables AutoGather. |
| `GatherBuddyReborn.IsAutoGatherWaiting` | `Func<bool>` | Waiting state, not completion. |
| `GatherBuddyReborn.AutoGatherWaiting` | event `Action` | A waiting notification; can recur. |
| `GatherBuddyReborn.AutoGatherEnabledChanged` | event `Action<bool>` | Mode-change notification. |

The provider does not expose list CRUD, a selected-list ID, a progress receipt,
or a start-list-by-name function. Use the actual list UI/import workflow, or a
separately verified version-specific adapter. A consumer should report a missing
capability rather than invent a gate. SND wrappers may expose only a subset;
inspect the installed wrapper before writing Lua.

## Commands

| Command | Behavior |
|---|---|
| `/gbr`, `/gatherbuddy` | Open/toggle the main interface. |
| `/gbr auto on`, `/gbr auto off` | Explicitly request enabled/disabled mode. |
| `/gbr auto` | Toggle; unsuitable for retryable automation. |
| `/gather`, `/gathermin`, `/gatherbtn` plus item text | Identify/mark a node, teleport and change gear through the configured macro executor. This is not an item-quantity gathering queue. |
| `/gatherfish` plus fish text | Locate a fishing spot and apply the configured travel/gear sequence. |
| `/gbc collect`, `/gbc collectstop` | Start/stop the collectable manager, a separate operation. |

`Executor.DoCommand` compares automation arguments exactly; use the lowercase
spellings above. Command text saying enabled is not reliable confirmation:
the enable setter can refuse when its perception check fails. Query the bool.

This release also contains Vulcan crafting/vendor interfaces. `/vulcan craft`
starts a broader gather-and-craft pipeline. Do not use it as a shortcut for a
request limited to gathering; preserve the user's buying and spending scope.

## Start, monitor, stop

Before enabling, inspect every enabled list and the current actor, job,
location, inventory, dependency readiness, and competing automation. The setter
starts all eligible active targets, not a named list. It may lock YesAlready,
disable quick gathering, and interact with AutoHook. Prevent two controllers
from owning travel or gathering simultaneously.

After enabling, confirm `IsAutoGatherEnabled`, then observe inventory gain and
location/action progress. Record the source of any wait: node uptime/weather,
AutoRetainer, GP, pathing, equipment, or an unavailable target. A long wait
requires an explicit deadline and next useful check, not rapid enable retries.

Setting false aborts GBR's task manager, stops navigation, clears target state,
unlocks YesAlready and performs integration cleanup. It can also stop its
collectable manager or delete a temporary Vulcan list, and disables AutoRetainer
MultiMode if GBR enabled it. Treat it as a real operation, not a harmless read.
It does not prove the current native gathering/fishing action has finished.
Check character conditions and vnav readiness before travel, trade or crafting.
In particular, `SetAutoGatherEnabled(false)` does not call the separate
`CloseGatheringAddons` path used by `AbortAutoGather`. Require both native
`Gathering` and `ExecutingGatheringAction` conditions to clear; a general repair
or movement-ready flag may omit them.

The supervisor should keep the allocation and observed output outside the
plugin. On reconnect/reload, read current enabled state and bags before
resuming; do not count the same output twice. Stop on identity changes,
full inventory, repeated no-progress, the allotted deadline, or higher-priority
work. Capture the status and failed prerequisite rather than masking it as
successful completion.
