# Gathering, leveling, and downtime supply

The workflow below is an operating plan derived from the pinned source, not a
live-tested route or an automatic leveling service.

## Select useful work

For each material, record the item ID, needed local quantity, reserved stock,
actual node/spot, eligible gathering job, and reachable next window. Classify
items with no gatherable location separately: tome purchases, vendor materials,
monster drops, and crafted intermediates cannot be supplied merely by adding
their names to a GBR list. Use game sheets or XIVAPI when a source is uncertain.

For downtime, select a finite normal list that can yield useful stock before
the character's next obligation. Compare observed yield per minute, travel time,
node windows, consumables and repair time against buying. Prioritize currently
needed inputs before speculative surplus according to the user's policy.
A timed-node wait can be a scheduling opportunity for a separate allocation,
but GBR's fallback list is not that scheduler.

Before any handoff to crafting, verify the materials in the intended local
bags and reconcile any transfer. Cached retainer ownership does not satisfy a
craft's ingredient availability. Keep funding approvals separate from gathering
approval; do not silently buy missing folklore, bait or consumables.

## Character readiness and leveling

Use the character's actual class unlocks and levels. Check saved MIN/BTN gearsets,
equipped main/off-hand tools, gathering/perception/GP, condition, inventory room,
node access, aetherytes and flight. Review folklore and class/collectable quest
requirements for selected targets. A source-side level filter is not proof all
unlock and stat requirements are satisfied.

If an adapter checks native folklore unlocks, use the book's unlock key rather
than its item ID or gathering category. The matching API 15 consumer in
[Questionable ItemReward](https://github.com/PunishXIV/Questionable/blob/270da3ab8aeed16873e344e0b21e91a8a71883ef/Questionable/Domain/ItemReward.cs)
passes `Item.ItemAction.Data[0]` for item action 4107 to
`PlayerState.IsFolkloreBookUnlocked`. MIN, BTN and FSH books can share the same
`GatheringSubCategory.Division` but have different native keys. A category-based
flag can misclassify a book; unknown unlock evidence must remain unknown.

At this pin, `ActiveItemList.UpdateItemsToGather` filters MIN/BTN node levels
using `(jobLevel + 5) / 5 * 5`, then considers uptime and other restrictions.
Do not copy that formula as a complete game eligibility test. Starting and node
movement also check perception; missing gearsets or insufficient stats can stop
work. Timed nodes are tracked as visited for their current window. Treasure-map
allowance, weather, home-world restrictions, and fish predator/mooch windows
can further exclude a target.

For leveling, choose a reachable resource batch or a verified collectable/Diadem
plan suitable for the current job and gear. Record starting level/XP, target
level or session deadline and material cap; re-evaluate gear, skills and targets
at useful milestones. GBR does not expose a generic level-to-X IPC controller.
It does not unlock classes, complete every class quest, purchase new equipment,
or learn folklore just because AutoGather is enabled. Arrange those prerequisites
through separately supported workflows.

Collectables are gated on the relevant action level and unlock quest by
`CheckCollectablesUnlocked`; rotations need enabled collectability actions and
adequate stats/GP. Turn-ins are a distinct collectable-manager operation.
Do not count gathered collectables as awarded experience until turn-in and XP
changes are observed. Ordinary resource gathering may be slower than a leveling
route but can supply useful stock at the same time.

Gatherer levels do not grant crafting repair skills. For self-repair, inspect
each equipped item's `ClassJobRepair`, `LevelEquip` and dark-matter requirement.
The pinned repair code requires that craft job at least
`max(1, LevelEquip - 10)` plus suitable dark matter. ICE/Artisan leveling can
address those crafting jobs. Do not infer full repair readiness from a single
max-level profession or from possessing dark matter.

## Dependencies and boundaries

- Set **Navigation plugin** to **MappingTheRealm** for MTR routes. Auto
  selects the first loaded provider in order of NavReborn, MappingTheRealm,
  then vnavmesh. An explicit MTR selection has no fallback when MTR is
  unavailable. The old `UseNavigation` setting is retired. Check readiness,
  mesh status and arrival in the [MTR adapter](source/GatherBuddy/Plugin/MappingTheRealmNavigation.cs)
  and [provider selection](source/GatherBuddy/Plugin/IpcSubscribers.cs).
- Home travel uses configured **Lifestream** behavior. Review `GoHomeWhenIdle`,
  `GoHomeWhenDone` and the configured command before enabling a production worker.
- **AutoRetainer MultiMode** is optional and can switch characters or hold GBR
  waiting. Leave it out of an identity-bound production job unless the outer
  scheduler supports and reconciles that switching.
- **Allagan Tools** is optional for retainer counts. Treat missing/stale cached
  inventory as a source limitation, not a zero-output success.
- Fishing at this pin checks both **AutoHook** availability and an explicit
  **fishing-data-collection opt-in** before proceeding with a fish target.
  Preserve that privacy choice; a general gathering request is not an instruction
  to turn the opt-in on. Ordinary MIN/BTN work does not need this fishing setting.
  Rod fishing and spearfishing have different preset, bait, action and movement
  requirements; the source contains AutoHook/AutoGig integration, but no live
  fishing path was validated for this skill.

## Repairs, resources, and stopping

`DoRepair` enables self-repair at `RepairThreshold` (default 50). The implementation
checks the repair job and dark matter and aborts when unavailable. With repair
automation off it still protects nearly broken gear at a 5% threshold. It does
not take an underleveled character to a repair NPC. Provision repairs or a
supervised return route before a long allocation.

Inspect GP/action thresholds and enabled rotations rather than assuming one
preset fits every level. Food/medicine use is configurable; verify that the
configured items exist and that boosts meet the target's requirements. Retain
teleport money and inventory headroom. Disable or deliberately scope unrelated
reduction, materia extraction, collectable purchases and travel settings before
counting on a predictable handoff.

A bounded supervisor should distinguish: running with gains; waiting for a
known window; unable to gather; inventory full; dependency/path failure; repair
required; and verified quantity reached. Capture status and evidence, stop at
the deadline or after bounded no-progress recovery, and yield to higher-priority
work. Do not repeatedly toggle AutoGather to conceal a missing prerequisite.

Source paths at the pinned revision: `AutoGather/AutoGather.cs`,
`AutoGather/Lists/ActiveItemList.cs`, `AutoGather/AutoGather.Config.cs`,
`AutoGather/AutoGather.Movement.cs`, `AutoGather/AutoGather.Repair.cs`, and
`AutoGather/AutoGather.AutoHook.cs`, under `GatherBuddy/`. See the
[provenance links](provenance.md) and bundled [repair source](source/GatherBuddy/AutoGather/AutoGather.Repair.cs).
