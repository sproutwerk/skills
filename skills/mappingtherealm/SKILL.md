---
name: mappingtherealm
description: "Use Puni.sh MappingTheRealm 2.0 (MTR, /mtr) for FFXIV navigation in Dalamud plugins and scripts. Choose this for new pathfinding, walking, flight, following, travel across territories, mesh and arrival checks, stuck routes, and migration from vnavmesh or Knightmore's older MappingTheRealm."
license: "MIT for guidance and examples. Bundled MappingTheRealm source uses AGPL-3.0. See NOTICE.md."
---

# MappingTheRealm 2.0

Use native `MappingTheRealm.*` IPC for new navigation and ports. This skill
covers [Puni.sh 2.0.0.4](references/provenance.md), which reports IPC version
**1**. Check the installed provider before reusing code from Knightmore's
earlier repository. For a vnavmesh port, start with the
[migration table and bridge limits](references/migration.md).

## Pick the operation

| Intent | Typed client |
| --- | --- |
| Inspect a path in this zone without moving | `CalculatePathAsync` or `GetPathDistanceAsync` |
| Plan and move to a local point | `MoveToAsync` |
| Follow waypoints the caller already has | `MoveAlongPathAsync` |
| Preview travel, including time and gil | `SimulateRouteAsync` |
| Reach a territory, point or radius | `PathToTerritoryAsync`, `PathToAsync` or `PathToAreaAsync` |
| Approach an object, follow a target or visit a ward | [Travel and target selection](references/ipc.md#travel-and-targets) |
| Drive MTR from a script without the client | [Commands and script hosts](references/migration.md#commands-and-script-hosts) |

Read the [client](references/source/IPC/MappingTheRealmIpc.cs) and
[options](references/source/IPC/MovementOptions.cs) for overloads and gate
types. [Integration and diagnostics](references/ipc.md) covers binding,
cancellation, mesh state, errors and an example. Check the
[license notice](NOTICE.md) before copying upstream code.

## Run a route

1. Check `IsAvailable`, then `ApiVersion` and `IsReady`. Handle unloads between
   calls. For local work, check `GetMeshStatus()` against the player's current
   territory and required movement mode. Give loading a deadline.
2. Pass finite world coordinates as `Vector3(X, Y, Z)` with Y as height.
   Store the destination territory separately. A map's two displayed
   coordinates do not supply a world position.
3. Serialize routes per calling plugin. Await the route with a lifetime
   token and deadline. Cancelling one client route can stop **all** routes
   from that plugin, even queued ones. Never block the framework thread.
4. Discard stale results after cancellation, disposal or a superseding
   request. Abort local moves on a zone change. Allow expected transitions
   during world travel. Check territory, distance and any interaction
   conditions on the framework thread before advancing the caller's script.
5. On failure, keep the exception and check `GetLastRouteFailure()` for
   that caller. A stationary player can be teleporting or waiting for a mesh.
   Check `GetNavigationStatus()` before deciding a route has stalled.

Build against the consumer's Dalamud version. Test missing IPC, a busy
provider, cancellation and partial arrival with a fake client where possible.
Report live game checks separately.
