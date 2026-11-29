# IPC and lifecycle

Checked against the [provider](source/Artisan/Artisan/IPC/IPC.cs) at the
[provenance pin](provenance.md). All names below start with `Artisan.`.
The table uses conceptual C# signatures: `void` means a registered action, not
a function returning completion. Dalamud registrations use `object` as their
placeholder result type for these actions.

## Observation and execution

| Gate | Signature | Meaning |
|---|---|---|
| `GetLists` | `() → Dictionary<int,string>` | Saved and premade list IDs/names. Discover IDs; do not infer them from names. |
| `StartListById` | `(int listId) → void` | Selects and starts an existing list. Rejects an already processing list, missing ID, or active Endurance. |
| `CraftItem` | `(ushort recipeId, int amount) → void` | Queues recipe selection, then sets bounded Endurance. This is a recipe ID and number of crafts, not result items. |
| `GetEnduranceStatus` | `() → bool` | Whether Endurance is enabled. |
| `SetEnduranceStatus` | `(bool enabled) → void` | Toggles Endurance. Enabling requires a selected recipe; does not by itself set a count or prove successful startup. |
| `IsListRunning` | `() → bool` | The list's `Processing` flag, including a paused list. |
| `IsListPaused` | `() → bool` | Processing and paused. |
| `SetListPause` | `(bool paused) → void` | In this pin, writes only when `IsListPaused()` is already true. It can unpause; it cannot initiate a pause. |
| `GetStopRequest` | `() → bool` | The external stop-request flag; this is not a settled-craft acknowledgement. |
| `SetStopRequest` | `(bool stop) → void` | Calls stop or resume behavior described below. |
| `IsBusy` | `() → bool` | True for Endurance, a processing list, queued TM/CTM tasks, or a crafting state other than IdleNormal/IdleBetween. |
| `GetRelicToolListId` | `(int stepOrdinal, uint craftTypeSlot) → uint` | Returns a premade relic list ID, or zero. Check the current premade-list implementation for the accepted ordinals/slots. |

`CraftItem` does not provide the same list/Endurance collision checks as
`StartListById`. Verify exclusive ownership and idle state before dispatch.
Do not pass zero, negative or unbounded counts as a stop mechanism. A timed-out
start request may already have queued work: observe before retrying it.

In this pin, `CraftItem(recipe, amount)` assigns Endurance's requested craft
count directly. A saved UI "next X" amount does not replace that argument.
A live one-craft run completed with exactly one HQ output and no NQ output
while the saved UI amount was larger; ingredients and both clusters decreased
by one recipe's quantities, and Endurance and its queues drained. This verifies
the bounded primitive, not an unattended multi-hour run. List repair settings
and global Endurance repair settings can differ; preflight the mode being used.

Keep the dispatched recipe and expected item identity in the consumer's own
operation record. An external observation adapter may continue exposing the
previous saved list's recipe fields during Endurance. Verify the requested
item's native HQ/NQ inventory delta rather than assigning Endurance output to
those stale list fields.

## Pause, trade or repair, then resume

[Artisan.cs](source/Artisan/Artisan/Artisan.cs), `StopCrafting`, `SetMode` and
`ResumeCrafting`, implement the following:

1. `SetStopRequest(true)` remembers the current mode. It disables Endurance or
   marks the processing list paused, closes quick-synthesis when applicable,
   clears preparation tasks and queues exit from crafting.
2. The ongoing craft and queued exit still need time to settle. Confirm no
   crafting/action animation remains and no preparation or craft tasks remain.
   For integrations that inspect internals, check the loaded assembly and
   framework thread; the relevant state is `Crafting.CurState == IdleNormal`
   with `P.TM`, `P.CTM` and `PreCrafting.Tasks` empty. These are internal members,
   not additional public IPC gates. If your tooling cannot prove settlement,
   observe it in the UI instead of treating the request flag as sufficient.
3. Keep the original list and its current index in memory. Do not unload Artisan
   or replace/restart the list to perform a temporary trade or repair.
4. After the bounded operation reconciles, `SetStopRequest(false)` resumes the
   remembered mode. It does not start an arbitrary new list. Duty queue/duty
   conditions can suppress this resume path in the setter; verify actual state.

`IsBusy=false` is not a necessary condition for a safe, settled paused list:
`Processing` alone keeps it true. Conversely `GetStopRequest=true` and
`IsListPaused=true` do not prove that the current craft has finished.
A direct `SetListPause(false)` also leaves the external stop flag untouched;
use the matching stop/resume protocol when your controller set that flag.

A paused list remains in memory. Same-character travel and a verified return
can preserve it, but a workflow that logs out or switches characters must wait
for full list completion or use a separately verified cancellation and remaining
work ledger. This provider has no list-cancel IPC. Do not treat a stop request,
`/artisan endurance stop`, or plugin unload as list cancellation with automatic
continuation after login.

For a finished list, `CurrentIndex` resets to zero and `Processing` becomes
false; an exit task may still be queued. A list can reach that point after
skipping recipes. Verify result quantities and HQ/NQ separately before marking
an order complete. Public IPC has no complete result ledger or atomic list
progress snapshot. An external adapter may expose one, but it is a separate
capability and must be checked rather than attributed to Artisan.

## Recipe settings

| Gate | Signature |
|---|---|
| `ChangeSolver` | `(uint recipeId, string solverName, bool temporary) → void` |
| `ChangeFood` | `(uint recipeId, uint foodId, bool highQuality, bool temporary) → void` |
| `ChangePotion` | `(uint recipeId, uint potionId, bool highQuality, bool temporary) → void` |
| `ChangeManual` | `(uint recipeId, uint manualId, bool temporary) → void` |
| `ChangeSquadronManual` | `(uint recipeId, uint manualId, bool temporary) → void` |
| `SetTempSolverBackToNormal` | `(uint recipeId) → void` |
| `SetTempFoodBackToNormal` | `(uint recipeId) → void` |
| `SetTempPotionBackToNormal` | `(uint recipeId) → void` |
| `SetTempManualBackToNormal` | `(uint recipeId) → void` |
| `SetTempSquadronManualBackToNormal` | `(uint recipeId) → void` |

`ChangeSolver` searches the solvers available for that recipe/job and matches
the displayed name exactly; macro names include their `Macro: ` prefix.
An unmatched name can return without a change. Verify the effective solver.
Do not persist numeric solver flavours copied from an unrelated version.

Temporary overrides are not serialized and are lost on reload; persistent
changes save config. With consumable settings, zero means inherit the default,
and one means disabled. Read [operations](operations.md) for precedence and
quality implications. Record the prior effective settings and restore only the
overrides your workflow owns.

Expert-specific setters and macro enumeration also exist. Read their exact
registrations and bodies in the provider for that task rather than extending
these signatures by analogy. There is no generic list-create/import API in this
provider. The registration bodies are the signature authority; do not copy its
teardown block as a consumer implementation.

## Chat commands

[The command handler](source/Artisan/Artisan/Artisan.cs), `OnCommand`, supports:

- `/artisan lists <id>` opens an existing saved list for editing.
- `/artisan lists <id> start` starts that saved list when no list or Endurance
  is running. Prefer the IPC action when available so refusal is observable.
- `/artisan endurance start` uses the already selected Endurance recipe.
- `/artisan endurance stop` disables Endurance, not a processing crafting list.
- `/artisan automode` toggles automatic action execution. It is not an idempotent
  "enable" command; observe the setting before and after using it.

Opening an editor, dispatching a chat command and crafting an item are different
outcomes. Do not infer completion from a successful command transport response.
