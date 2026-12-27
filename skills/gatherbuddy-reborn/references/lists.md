# Lists and quantities

Source: [AutoGatherList.cs](source/GatherBuddy/AutoGather/Lists/AutoGatherList.cs),
[AutoGatherListsManager.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/Lists/AutoGatherListsManager.cs),
[ActiveItemList.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/Lists/ActiveItemList.cs),
[GatherableExtensions.cs](source/GatherBuddy/AutoGather/Extensions/GatherableExtensions.cs),
and [AutoGather.Gather.cs](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn/blob/3f1feee2da159b7014497d87a41cdbe0710f3029/GatherBuddy/AutoGather/AutoGather.Gather.cs).

In 7.5.8.33, `AutoGatherList` normalizes gatherable sources and saves entries
by item ID. Keep the serialized spelling `PrefferedLocations`. The optional
`CreatedByCraftingIpc` flag identifies lists created through crafting IPC.
Omitting it leaves the flag false.

## Target counts

Normal active list entries are needed while the applicable inventory count is
less than their target. To gain 200 units when the counted stock is 80, a sole
active allocation needs target 280, not 200. If other enabled lists contain
that item, their quantities **sum** within the normal or fallback group.
Do not enable a duplicate list accidentally or assign the same shortage to
multiple characters without separate allocations.

When `CheckRetainers` is on and Allagan Tools is ready, ordinary targets can
include owned retainer inventory, including retainer crystals. Otherwise the
count falls back to local inventory. This is cached ownership, not a guarantee
that the material is immediately available for crafting or trade. The internal
`UsesRetainerInventory` list flag can opt out, but it is not serialized in the
public config struct; do not invent a JSON setting for it.

Item quantities are normalized to 1..999999. A zero quantity does not disable
an entry; use `EnabledItems`. Crystals have a separate local-count cap of 9999,
and treasure maps have possession/allowance checks. Native yield can overshoot
a target; reconcile the actual quantity. Collectables use specialized counting
and occupy slots individually, so ordinary stack-capacity estimates do not apply.

`Fallback=true` removes a list from the normal navigation target set. Its items
can be selected among slots of a node already being gathered, after normal
requested items. `UseSkillsForFallbackItems` affects skill use there. It is not
an independent low-priority route that starts after other lists finish.

`RemoveCompletedItems` changes the saved list as targets are met. Disable it for
a reusable stock-target list unless removal is intended; a depleted list is
not an immutable run receipt.

## Persisted/imported shape

The manager saves a JSON array to its own `auto_gather_lists.json`, with a legacy
`gather_window.json` fallback. Each config contains:

| Field | Type / role |
|---|---|
| `ItemIds` | Ordered `uint[]` of item IDs. |
| `Quantities` | Item ID → `uint` stock target. |
| `PrefferedLocations` | Item ID → location ID; preserve this upstream spelling. |
| `EnabledItems` | Item ID → bool. |
| `Name`, `Description`, `FolderPath` | Strings. |
| `Order` | Integer order within a folder. |
| `Enabled`, `Fallback`, `RemoveCompletedItems` | Boolean list controls. |

Preferred locations must belong to that specific item's locations; missing or
invalid locations can be dropped during conversion. Unknown item IDs are skipped.
Inspect the resulting list after an import rather than assuming every input
survived.

Export uses the plugin's compressed-base64 format containing a leading version
byte followed by UTF-8 JSON. This pin writes version 6 and accepts 4, 5 and 6.
A plain JSON array is not a clipboard export string. Prefer a UI-generated
export over hand-encoding an import.

A config file is persistence, not a live control API. Prefer the UI or an
explicit verified adapter. If authorized file editing is needed, first settle
and disable automation, unload the plugin, back up the actual resolved config,
edit only the intended lists, reload, then inspect the loaded lists before
starting. Reloading or editing a shared config can affect another launcher
profile; establish which file the active client uses.
