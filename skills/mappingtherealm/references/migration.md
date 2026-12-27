# Moving from vnavmesh to MTR

Search the consumer for `vnavmesh`, `vnav.PathIsRunning`, `SimpleMove`,
`/vnav`, plugin presence checks and wrapper names. Trace who starts each
operation, how it ends and what runs next. Replace bindings, dependency
checks, stop paths and tests together. A client that insists on a loaded
plugin named `vnavmesh` can reject MTR even when the old gates are present.

## Native replacements

The left column omits the `vnavmesh.` prefix. The right column uses
[client members](source/IPC/MappingTheRealmIpc.cs), which can differ from
the raw IPC names and parameters.

| Previous use | Port to MappingTheRealm |
| --- | --- |
| `Nav.IsReady`, `Nav.BuildProgress` | Check `IsReady` and the territory, mode flags and progress in `GetMeshStatus()`. |
| `Nav.Pathfind`, `Nav.PathfindCancelable` | `CalculatePathAsync(from, to, fly, token)` returns a position array. Handle an empty array. For distance only, `GetPathDistanceAsync` can return null. |
| `Nav.PathfindWithTolerance` | For movement to a radius use `PathToAreaAsync` with an explicit height rule. The native point query lacks a tolerance argument. Preserve query-only behavior. |
| `Nav.PathfindAvoid` | A one-query exclusion has no direct equivalent. MTR avoidance areas affect shared navigation and can stop an existing route. |
| `Query.Mesh.NearestPoint`, `Query.Mesh.NearestPointReachable` | `GetNearestPointOnMesh` allows unreachable points in this build. Test reachability separately. |
| `Query.Mesh.PointOnFloor`, `Query.Mesh.FlagToPoint` | `GetFloor` takes `allowUnreachable`. `GetMapFlagPosition()` resolves a flag in the current territory. `PathToMapFlagAsync` actually travels. |
| `SimpleMove.PathfindAndMoveTo` | Await `MoveToAsync(point, fly, token)` for local movement. The old acceptance boolean becomes a task that can fault or cancel. |
| `SimpleMove.PathfindAndMoveCloseTo` | Use `PathToAreaAsync` for a radius or `PathToInteractableAsync` for a known object. Review transport options before replacing a local move with travel. |
| `Path.MoveTo` | `MoveAlongPathAsync(points, fly, token)` takes a nonempty `Vector3[]`. Prefer `MoveToAsync` when MTR should plan the path and retain ground route details. |
| `Path.IsRunning`, `SimpleMove.PathfindInProgress` | Keep the task. Use `IsMoving`, `IsPathfinding` and `IsPathingForCaller` for status. Check the destination before the next interaction. |
| `Path.Stop`, `Nav.PathfindCancelAll` | Cancel individual queries by token. For native movement use [caller-owned cancellation](ipc.md#ownership-and-cancellation). |

If a feature depends on a missing channel, identify the required behavior
before choosing a fallback. For bitmap consumers, compare the required
format with `GetWalkableGridAsync` before attempting a conversion. Do not silently start a second provider.

## Transitional bridge

MTR can publish a subset of the old gates when vnavmesh is absent or disabled.
Check `/mtr vnavipc` for session status. The optional `on` and `off` arguments
change that session. A loaded copy of vnavmesh, a profile reserving it
or an occupied gate can prevent registration. Probe actual gates after plugin changes.
A successful `vnavmesh.*` call alone does not identify the provider.

Check [LegacyNavigationIpc.Bind](source/MappingTheRealm/Compatibility/LegacyNavigationIpc.cs)
for the full list. The bridge supports local queries, waypoint operations
and SimpleMove. It omits `Nav.Reload`, `Nav.Rebuild`, `Nav.PathfindCancelAll`,
bitmap exports and `Path.SetTolerance`. Legacy moves require the framework
thread, a ready current mesh and no active travel route. Legacy `Path.Stop`
only acts on the framework thread while travel is idle. Native stop gates
operate on the caller's route queue. Keep each start and stop on the same
interface.

## Commands and script hosts

For a Dalamud plugin, use the typed client or verified raw gates. For
Splatoon or SomethingNeedDoing, inspect the target host's exported API.
An `IPC.vnavmesh` wrapper does not imply an `IPC.MappingTheRealm` wrapper.
Check whether it tests the plugin name before binding. If only commands
are available, use the [registered verbs](source/MappingTheRealm/Commands/RealmCommands.cs)
and bound the wait for an observable result.

| Command | Effect |
| --- | --- |
| `/mtr travelplan <territory> [X Y Z]` | Preview without moving. |
| `/mtr travel <territory> [X Y Z]` | Start travel. Housing needs `/mtr travelward <territory> <ward> [plot]`. |
| `/mtr moveto X Y Z`, `/mtr flyto X Y Z` | Local world coordinates. `movedir` and `flydir` take offsets instead. |
| `/mtr moveflag`, `/mtr flyflag`, `/mtr flag` | The first two are local. The last requests travel to the flag. |
| `/mtr stop` | Stop travel and local movement globally. Reserve this for an explicit user stop. |

Format numbers with invariant culture. A submitted command gives no route
task. Verify player state, territory and proximity within a deadline.
