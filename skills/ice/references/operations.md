# Operation and diagnosis

This is source-reviewed guidance for the [pinned version](provenance.md), not a
claim of a tested unattended run.

## Dependencies and ownership

Crafting missions need Artisan. Miner and botanist movement needs vnavmesh;
fishing also needs AutoHook and suitable presets/collectable handling. Automated
hub activities use vnavmesh even during an otherwise crafting-focused run.
ICE's dependency window checks repositories and installed plugins, but the
operator must still verify their loaded state and readiness.

Before ICE takes a character, let any existing crafting list, gathering route,
trade, melding operation or distribution journey reach an appropriate handoff.
Record the chosen ICE job/goal and effective config. Verify the actual territory
after travel: a generic Cosmic Exploration shortcut can choose the latest
unlocked planet instead of the hub required by the plan. Do not run another controller
for that character's movement or crafting alongside ICE.

ICE can change Artisan recipe solver and consumable overrides through temporary
IPC settings. Inspect `IPC/ArtisanIPC.cs` and Artisan's matching version before
extending that integration. A successful craft in one job does not establish
working stats, actions or recipe prerequisites on another.

## Short trial, then a bounded run

Record the starting character/job, territory, player level/XP, goal, gear
condition, resources and current mission. Run one mission of the intended class
and verify its result and level/XP change. Exercise a graceful stop before
expanding to an agenda. Preserve stopping reasons such as missing unlock,
missing gearset, unavailable mission, failed craft, depleted repair resource or
navigation failure; restarting does not resolve those causes.

For longer sessions, set the target level/agenda goal and an external wall-clock
limit. The provider has no generic time-budget or heartbeat lease API. Poll with
reasonable intervals, track actual progress changes, and bound the number of
retries at the same state. Treat Waiting as potentially legitimate timed content,
not success or an immediate fault; compare the selected mission's availability.
Do not leave an unexpected non-progressing state running for the entire budget.
Persist the stop intent before dispatch and reconcile an uncertain reply before
retrying. A boundary-stop request needs a later idle/downstream check; an
unreachable client cannot be reported stopped. Distinguish an intentional
production handoff from a leveling stall, and rearm monitoring after resumption.

When production needs the character, stop at a mission boundary and verify the
handoff before starting crafting, materia work or delivery. Resume the retained
leveling goal later; do not replace a saved agenda or reset cumulative progress
merely because priorities changed.

## Repairs

`Config_Repair.cs` defines self-repair choices for gatherers/crafters, vendor
repair, percentage threshold, all-gear repair and a dark-matter floor.
`Config_Character.cs` can override these per character. The default crafter
self-repair flag is false, gatherer self-repair true and vendor repair false;
configuration presence is not proof of the actual repair capability.

`Task_CheckState.HubActivityCheck` chooses vendor repair first when configured.
Vendor routing relies on the current hub's `NpcData` and vnavmesh. Verify the hub
entry and the actual mender before trusting it on a newly added planet. Do not
copy its raw addon callback numbers into another context: the implementation
assumes its particular UI and NPC interaction path.

The self-repair path tests the configured dark-matter floor and the condition
threshold, but this is not a comprehensive test of every item's required repair
class. Inspect the character's crafting levels and equipment first. If condition
does not improve, stop/reconcile rather than repeatedly pressing Repair All.
Vendor repairs need enough gil; this skill does not imply a spending approval.
Check the user's existing budget and authorization.

ICE's repair routine inside a supported cosmic hub does not solve repair travel
for an unrelated Artisan production list elsewhere. Keep that distinction when
reporting unattended readiness.

## Reloaded assemblies

Prefer the active public ICE IPC state over ad hoc reflection. In a qualified
reload, older ICE assemblies remained enumerable alongside the active assembly;
the first matching assembly reported stale Idle while the live plugin gathered.
If reflection is unavoidable for another plugin, establish the active instance
or require an unambiguous single assembly and fail on ambiguity. Do not load a
second assembly merely to make a Lua type import resolve. Native readiness and
actual job/level observations must still agree with the selected owner.

## Common stalls

| Observation | Inspect next |
|---|---|
| Start accepted, no mission | Correct territory, current class/gearset, selected mode, valid enabled mission IDs and prerequisites. |
| Missing collectables warning | Inscrutable Tastes completion; don't retry the same selection unchanged. |
| Unsupported hub/leveling selection | `HasLevelingContent`, quick-level IDs, actual sheet rows and gathering route data. |
| Repeated job switching | Valid gearset with usable tools for the requested class; successful actual job change. |
| Craft state without progress | Artisan loaded/busy/paused/stop request, recipe/solver configuration, mission materials, stats, and actions. |
| Repair state without improvement | Correct repair source, class requirements, dark matter/gil and reachable supported NPC. |
| Fishing doesn't settle after ICE stops | AutoHook and native fishing state; ICE idle is not a downstream stop guarantee. |
| Navigation repeats | Mesh readiness, movement owner, destination and progress; do not add guessed teleports or callbacks. |
| Goal appears complete but ICE continues | Difference between player level, relic XP, score and currency; ordinary stop flags versus agenda entry goals. |

Source landmarks: `Scheduler/SchedulerMain.cs`, `Scheduler/Tasks/Task_CheckState.cs`,
`Task_Craft.cs`, `Task_Fishing.cs`, `Task_Repair.cs`, `Task_TurninMission.cs`,
`Utilities/Cosmic_Helper/CosmicMoonRegistry.cs`, and `Ui/MainUi/HelpFolder/helpSelect_Required.cs`.
