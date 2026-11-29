# Repairs and self-repair readiness

Source: [RepairManager](source/Artisan/Artisan/Autocraft/RepairManager.cs),
`CanRepairItem`, `HasDarkMatterOrBetter`, `CanRepairAny`, `ProcessRepair` and
`GetMinEquippedPercent`. Check the [pin](provenance.md) before reflecting these
internal members. They are not public Artisan IPC endpoints.

## Build a per-item capability check

For each equipped item with a repair class:

1. Resolve `Item.ClassJobRepair`, `Item.LevelEquip` and the required resource
   through `Item.ItemRepair.Value.Item` from the current game sheets.
2. Read the character's actual level in that repair class. The source requires
   `jobLevel >= max(LevelEquip - 10, 1)`.
3. Check the required dark matter or a higher repair-resource grade in bags.
   The pin resolves this through the `ItemRepairResource` sheet and inventory.
4. Record current condition and whether that specific piece can be repaired.

Crafting one job at level cap does not imply self-repair for shared crafter gear.
Jewelry, tools and clothing can require different classes. An unlocked level-zero
or missing class is not ready just because its gearset exists. For a leveling
plan, group worn items by their repair class and target the maximum required
level in each group. Recompute when the equipment changes.

`CanRepairAny` means at least one qualifying worn piece can be repaired. It does
not establish that the lowest-condition item, or all items, can be repaired.
This distinction matters when the plugin repeatedly opens repairs but the minimum
condition does not improve enough to continue.

## What the automation actually does

List mode uses its list's `Repair` and `RepairPercent`. Endurance uses the global
settings. The minimum-condition read includes every occupied equipment slot;
checking only tools or only HQ gear can miss the limiting item.

Below threshold, `ProcessRepair` handles an already open repair window or tries
a nearby repair NPC when preferred or when self-repair is unavailable. In this
pin, a repair NPC is identified by service data `720915` and must be within
seven units. If self-repair is possible, it can open that action instead.

The NPC path checks available gil against its repair estimate. It does not
teleport to a city, find a route across the map, arrange a party member's repair,
or return to the crafting location. Those are separate controller steps.
A successful NPC visit restores the equipped set to 100%; verify condition and
payment rather than treating a closed dialog as success.

`DisableListsNoRepair` pauses a list when the repair routine cannot proceed;
`DisableEnduranceNoRepair` disables Endurance. Keep the applicable protection
when operating without a complete repair route. A large craft list can still
stop at its next threshold even after a fresh NPC repair. Provisioning enough
materials does not remove this maintenance dependency.

## Recovery with another workflow

Use the [stop/settle protocol](ipc.md) before moving, trading or invoking a
repair adapter. Keep the original list loaded. Save the character, list identity,
remaining quantities, location and condition before handing over control.

Select an available authorized repair method:

- Self-repair only when the full relevant equipment check passes.
- A repair NPC with a bounded travel route and spending ceiling, followed by a
  verified return to the intended crafting location.
- Another player's repair service only through a verified workflow that checks
  party membership, recipient identity, proximity and both participants' state.
  This skill supplies no unverified repair-request callback sequence.

After repair, check the actual minimum condition, closed repair/confirmation UI
and any expected payment/resource consumption. Resume the retained list once.
If travel or repair fails, leave a specific paused reason and reconcile before
retrying; do not disable repair checks or restart the whole crafting list.

For sustained production, the external supervisor must implement and verify this
cycle. A manual NPC recovery is evidence for that recovery, not proof of an
unattended multi-hour repair controller.
