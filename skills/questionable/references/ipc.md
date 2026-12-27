# IPC contracts

The provider is
[QuestionableIpc.cs](source/Questionable/Questionable/External/QuestionableIpc.cs).
Use the prefix `Questionable.` for every channel below. Functions use
`RegisterFunc`. Call them with `InvokeFunc`, including `Stop` and `ClearQuestPriority`.
Generic arguments to `GetIpcSubscriber` put the return type last.

## State and quest selection

| Channel suffix | Arguments → result | Meaning at the pin |
| --- | --- | --- |
| `IsRunning` | none → `bool` | Automation mode is non-manual **or** the controller has unfinished tasks |
| `GetCurrentQuestId` | none → `string?` | Current progress quest ID; null when absent |
| `GetCurrentStepData` | none → nullable DTO | Quest ID, sequence, step, interaction, position, territory |
| `GetCurrentlyActiveEventQuests` | none → `List<string>` | Eligible seasonal quest chains for running festivals |
| `StartQuest` | `string questId` → `bool` | Select a registered quest and start automatic mode |
| `StartSingleQuest` | `string questId` → `bool` | Select a registered quest and start single-quest mode |
| `Stop` | `string label` → `bool` | Calls `StopAll` with a caller label and returns true |
| `IsQuestLocked` | `string questId` → `bool` | Invalid or unregistered IDs return true |
| `IsQuestLockedReason` | `string questId` → `(bool, string)` | Lock result and comma-joined reasons; invalid/unregistered returns `(true, "")` |
| `IsQuestComplete` | `string questId` → `bool` | Completion query; invalid syntax returns false |
| `IsReadyToAcceptQuest` | `string questId` → `bool` | Acceptance eligibility, including level and lock checks |
| `IsQuestAccepted` | `string questId` → `bool` | Acceptance query; invalid syntax returns false |
| `IsQuestUnobtainable` | `string questId` → `bool` | Unobtainable-state query; invalid syntax returns false |

Both start methods require a registered quest and permission from `CanStartQuest`.
Single mode also requires acceptance, eligibility or redo availability.
On success they call `SetNextQuest`
and `Start`/`StartSingleQuest`. They do not establish that prerequisites are
met, a task started successfully, or the quest finished. The controller can
stop or choose work according to its current state and settings.

The step DTO has `string QuestId`, `byte Sequence`, `int Step`,
`string InteractionType`, `Vector3? Position`, and `uint TerritoryId`.
It is null when progress or the indexed step is absent. The provider also supplies optional `Comment`, `ItemId`, `ItemCount` and a
string `ItemQuality`. Match DTOs to the provider version.

[EventInfoComponent](source/Questionable/Questionable/Windows/QuestComponents/EventInfoComponent.cs)
groups seasonal quests by running festival. `GetCurrentlyActiveEventQuests`
walks distinct IDs in order. It includes accepted quests, then considers
other quests only if incomplete and obtainable. Those must be ready now or
have all prerequisites complete or already in the result, with at least one
prerequisite in the result. Check readiness again before starting a later
quest. The debug command `/qst@ eventquests` prints the same list.

`Questionable.ReloadData` is a notification emitted with `SendMessage()` by
[QuestRegistry](source/Questionable/Questionable/Controller/QuestRegistry.cs).
It is not a callable reload function. A listener uses `GetIpcSubscriber<object>`
with `Subscribe(Action)` and removes its subscription on disposal.

## IDs and query limits

[ElementId.cs](source/Questionable/Questionable.Model/Questing/ElementId.cs)
parses ordinary quest IDs as unsigned 16-bit decimal strings. A Lumina Quest
row ID is converted by `QuestId.FromRowId` using `rowId & 0xFFFF`; only apply
that conversion to known Quest row IDs. Object DataIds and item IDs are
different identifiers.

The parser also accepts `S` for satisfaction-supply NPC IDs, `U` for unlock
links, `N` for aethernet IDs, `C` for aether currents, and `A<society>x<rank>`
for allied-society daily groups (`A<society>` defaults rank to zero).
Prefixes are case-sensitive. Parsing successfully does not mean every IPC
query supports that element type.

[QuestFunctions](source/Questionable/Questionable/Functions/QuestFunctions.cs)
returns false for satisfaction-supply and daily-group completion, queries
unlock state for `U`, and can throw for other element types. Ordinary quest
completion uses `QuestManager.IsQuestComplete`. Daily completion used for
priority removal has separate logic. Do not use the ordinary completion bit
as a universal result for repeatable quests, gathering, or pseudo-elements.

## Priority list

| Channel suffix | Arguments → result |
| --- | --- |
| `ExportQuestPriority` | none → `string` |
| `ImportQuestPriority` | `string encodedQuestPriority` → `bool` |
| `ClearQuestPriority` | none → `bool` |
| `AddQuestPriority` | `string questId` → `bool` |
| `InsertQuestPriority` | `int index, string questId` → `bool` |

[QuestClipboard](source/Questionable/Questionable/Windows/Common/QuestClipboard.cs)
exports `qst:priority:` followed by base64 of UTF-8 semicolon-separated
ElementId strings. Import also accepts the legacy `qst:v1:` prefix. It does
not accept plain JSON or raw semicolon-separated text. Invalid decoding
produces an empty list, and the IPC import still returns true.

[QuestPriorityManager](source/Questionable/Questionable/Controller/QuestPriorityManager.cs)
imports by appending known, nonduplicate quests. It does not replace the list.
`AddQuestPriority` and `InsertQuestPriority` reject invalid or unknown IDs.
For known IDs they return the manager's result. Read back the export when
the caller needs to know what changed.

The export contains IDs only. It does not preserve internal accept-only
flags, and `Clear` removes those flags. An export/clear/import cycle therefore
cannot restore all priority state. Use a local consumer queue when possible;
obtain authorization for edits to the shared priority list.

## Progress and automation

Use `Subscribe` and unsubscribe on disposal for the messages `Stopped(string kind,
string reason)`, `QuestCompleted(string questId)` and `StepChanged(string questId,
byte sequence, int step)`. They describe shared controller state. Correlate
them with the requested quest and recheck completion after a reload.

- Check `HasQuestPath(string)` and `CanRedoQuest(string)` before selecting work.
  Inspect `GetCurrentTask`, `GetRemainingTasks`, `IsWaitingOnPlayer`,
  `GetStopKind` and `GetStopReason` when progress stops.
- `SetStopAfterCurrentQuest(bool)` returns the assigned value. Clearing the
  setting returns false. `SkipStep` changes the running quest.
- `PreviewDailies(List<string>)` returns a string. `StartDailies(List<string>)`
  starts work and returns a bool. Read `GetDailiesResult()` separately.
  `MarkAcceptOnly` and `ClearAcceptOnly` take a quest ID string.
- Distinguish persistent profile edits (`SetProfile`, `RemoveProfile`) from
  `SetSessionProfile` and `ClearSessionProfile`. Check `GetActiveProfile`.
- Version 16.1.0.3 has no `StartGathering` or `StartGatheringComplex` gates.
  For route diagnosis read the [MTR adapter](source/Questionable/Questionable/External/MappingTheRealmIpc.cs).
  A route owned by another plugin can put Questionable into a waiting state.

## New Game+

`RedoLookup(uint questId) -> string` and
`RedoLookupIndex(uint questId) -> Tuple<string, int>` query New Game+ chapters.
The latter uses `System.Tuple`, unlike the value tuple returned by
`IsQuestLockedReason`. Inputs at or above `131072` return `""` or `("", -1)`;
lower inputs are cast to `ushort`. Verify the intended quest ID before calling.

This provider exposes no IPC version handshake. Probe the required gates.
