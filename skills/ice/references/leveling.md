# Leveling and repair readiness

All plugin paths below refer to the [pinned source](provenance.md). See provenance for the limited live gathering qualification; crafting and
fishing leveling were not qualified by those trials.

## Enter with the right prerequisites

Cosmic Exploration requires a Disciple of the Hand or Land at level 10 and the
main scenario quest Endwalker. Its introductory quest is A Cosmic Homecoming.
Access is from the character's Home World; do not route a visiting character to
cosmic content before reconciling their world. These requirements are documented
in the [official 7.21 notes](https://na.finalfantasyxiv.com/lodestone/topics/detail/5078f41351ca968c3b37382ec8eaa2249ccfd9fc/)
and [official quest record](https://na.finalfantasyxiv.com/lodestone/playguide/db/quest/ca187a60a9b/).
Later hubs have their own access and content checks; introductory access does not
establish access to every planet.

For each requested class, record its actual level, unlock state, valid gearset,
usable main/off hand, and gear condition. A locked class or one below the entry
level needs a separate bootstrap step. ICE's gearset changer scans existing
valid gearsets and logs when none exists; it does not unlock a class or create its
gearset (`Scheduler/Handlers/GearsetHandler.cs`).

Crafting collectable missions need the collectables unlock. The implementation
checks quest 2095, Inscrutable Tastes, in `Utilities/QuestCheck.cs` and stops in
`Task_CheckMissions.cs` when that prerequisite is missing. The help text's
location advice is inconsistent; use the game's quest record rather than copying
its location claim. Do not blindly restart the same mission after this stop.

## Select the leveling goal

| Goal | Configuration and meaning |
|---|---|
| One job to a target level | `SelectedMode = LevelMode` (2), `StopWhenLevel = true`, `TargetLevel = target`; start on the intended class. |
| Several jobs to individual levels | `SelectedMode = AgendaMode` (10), with `Cosmic_Agenda` entries using `SelectedMode = LevelMode`, `SelectedOption = ClassLevel` (9), `SelectedJob`, and `ClassLevel`. |
| Relic progress | `RelicMode` (1), a different objective; not a substitute for class leveling. |

These are configuration semantics, not a supported JSON-write API. Prefer the
installed UI. For external configuration changes, use the host's established
backup and verified unload/reload procedure while ICE and dependencies are idle;
then verify the effective values. Do not edit a running configuration file and
assume it became active. The public `ChangeSetting` IPC cannot select LevelMode,
set TargetLevel or create agenda entries; see [control](control.md).

`SchedulerMain.EnablePlugin()` captures the current job. Ordinary mode checks
`StopWhenLevel` against that selected job. Agenda mode scans entries in order,
skips goals already met and chooses the first unmet goal. It sets the working
job and mode from that entry; when all goals are met it becomes idle. Confirm
that each job switch succeeded and that the equipped tools are usable.

Leveling Grind targets the plugin's quick-level mission set. Its implementation
accepts bronze completion for leveling; chasing gold or high quality is not the
same objective. ICE's Artisan integration has a leveling path for the progress
solver. Do not copy a high-end gearcraft rotation or costly food policy into all
low-level missions without checking need and success.

Hub support is data dependent. `CosmicMissionLists.QuickLevelMissionIds` is seeded
from manual additions, and `HasLevelingContent` checks those against mission data.
The source's Auxesia additions explicitly carry an unverified offset comment.
Do not infer a mission ID by adding a fixed offset, promise support merely from
a territory being recognized, or copy a mission from a different hub. Verify the
current mission's job, level, territory, unlock and availability in the game.

## Gear, consumables, and self-repair

Make a per-character equipment plan instead of setting every class to level 100
by default. For the self-repair goal, inspect each relevant item's repair class
and required level; derive the class targets from that equipment and planned
upgrades. Confirm all those requirements after leveling. Completion of an ICE
level goal is not itself proof of repair capability.

The optional Stylist integration runs `/stylist crafter` or `/stylist gatherer`
after a mission in leveling mode if Stylist is installed. It equips items already
available to it; this does not acquire missing gear. Inspect the resulting stats
and gearset after upgrades. Treat the help window's suggested upgrade intervals
as the author's experience, not guaranteed minimum stats.

ICE has global standard/expert Artisan settings, per-mission recipe settings and
character overrides. Resolve the effective food, potion, manuals and solver
settings rather than assuming a shared profile is appropriate for every class.
Stock the chosen consumables before the next batch and verify their use in a
trial. Do not let ICE and another Artisan list own crafting simultaneously.

Until the equipment's repair requirements are met, configure supported cosmic
vendor repairs with enough gil and a reachable mender. `RepairAtVendor` takes
precedence over self-repair in the hub activity check. Character overrides can
change the effective repair choices. Once self-repair is possible, stock the
appropriate dark matter and verify a full repair of the relevant gear before
removing the vendor fallback.

Source landmarks: `ConfigFiles/Config_Mission.cs`, `Config_CosmicAgenda.cs`,
`Config_Character.cs`, `Config_Repair.cs`, `Scheduler/Tasks/Task_CheckState.cs`,
`Task_CheckMissions.cs`, `Task_CheckScore.cs`, `Task_TurninMission.cs`,
`IPC/ArtisanIPC.cs`, and `Ui/MainUi/HelpFolder/Tips_Folder/ModeSelection.cs`.

## Equipment upgrade handoff

Stop after a mission and verify ICE Idle, mission zero, downstream crafting and
travel settled before changing tools or vendor gear. Check actual item level,
wearable class/level, ownership across bags/equipped/armory, current shop price
and the remaining repair budget. A leveling milestone does not make every item
in that vendor category wearable. In the observed Sinus shops, a level 73 worker
could wear the level 71 tier; a level 83 worker could wear the level 81 tier.
Recheck the installed game's rows rather than selecting by a remembered ordinal.

After a Stylist update, wait for its task and inventory-mover queues to settle.
Then equip each intended saved set and verify the actual job, main/off hand and
shared armor. A changed gearset label or average item level alone is insufficient.
Preserve unrelated sets and the saved agenda. Resume the same goal and verify a
new mission result or XP increase. NPC purchasing remains a separately guarded
operation; ICE and Stylist do not establish a purchase receipt.
