# Using the MTR client

The [typed client](source/IPC/MappingTheRealmIpc.cs) and
[MovementOptions](source/IPC/MovementOptions.cs) share the namespace
`MappingTheRealm.Ipc`. Upstream supplies both files for consumers. Check
[their terms](../NOTICE.md) before including them. A consumer can also bind
the gates it needs through `IDalamudPluginInterface`.

## Binding and readiness

Read the constructor for wire types. The client adds overloads, version
checks and cancellation behavior.

| Client call | Gate after `MappingTheRealm.` | Inputs on the wire | Result |
| --- | --- | --- | --- |
| `IsAvailable` | `ApiVersion` | Check `HasFunction` | Presence only |
| `ApiVersion` | `ApiVersion` | None | `int` |
| `CalculatePathAsync` | `CalculatePath` | `Vector3, Vector3, bool, CancellationToken` | `Task<Vector3[]>` |
| `MoveToAsync` | `MoveTo` | `Vector3, bool` | `Task` |
| `MoveToAsync` with options | `MoveToWithOptions` | `Vector3, bool, MovementOptions?` | `Task` |
| `PathToAsync` | `PathTo` | `uint, Vector3, MovementOptions?` | `Task` |
| `Stop()` | `Stop` | None | Action via `InvokeAction()` |
| `StopAsync()` | `StopAsync` | None | Function returning `Task` |

Check the particular gate on builds that differ from the pin. The version
probe alone cannot establish that every method exists. Catch IPC errors
around invocation as well as faults from awaiting the task.

`IsReady` checks navigator initialization, login, territory, player and zoning
flags. For local work read `GetMeshStatus()` on the framework thread.
Match `TerritoryId` and check `GroundReady` for walking or `FlightReady` for
flying. Also check `CanFly` for the player. `JumpsReady` depends on ground
data and the jump setting. A build can continue while part of the mesh is
usable. `Progress` can be negative. Treat a null floor, flag, nearest point
or landability result as unknown.

## Local example

Call this helper on the framework thread from a serialized movement
controller. Pass its cancellation token and a finite positive budget. The
caller handles faults and checks arrival after the await. A failed readiness
check lets the caller defer the request within its existing deadline.

```csharp
using System;
using System.Numerics;
using System.Threading;
using System.Threading.Tasks;
using MappingTheRealm.Ipc;

internal static class LocalRoute
{
    internal static async Task WalkAsync(MappingTheRealmIpc mtr, uint territory,
        Vector3 goal, TimeSpan budget, CancellationToken lifetime)
    {
        lifetime.ThrowIfCancellationRequested();
        if (!mtr.IsAvailable || mtr.ApiVersion < 1 || !mtr.IsReady)
            throw new InvalidOperationException("MTR is unavailable.");
        var mesh = mtr.GetMeshStatus();
        if (mesh.TerritoryId != territory || !mesh.GroundReady)
            throw new InvalidOperationException("Ground mesh unavailable for this zone.");

        using var request = CancellationTokenSource.CreateLinkedTokenSource(lifetime);
        request.CancelAfter(budget);
        await mtr.MoveToAsync(goal, fly: false, token: request.Token);
    }
}
```

## Ownership and cancellation

The provider identifies the caller through Dalamud's source plugin internal
name. Scripts sharing one host can therefore share an owner. The
[queue](source/MappingTheRealm/Travel/ActiveRoute.cs) rejects contention
with `Busy` by default. `QueueIfBusy = true` waits. `ReplaceOwnRoute = true`
cancels the owner's older entries on acceptance. If another owner has work
in the queue, replacement alone can still fail with `Busy`.

The client passes tokens to path queries. For movement, it registers a
callback that invokes `Stop()` if the route is incomplete and cancels its
own wait. A raw `Task.WaitAsync(token)` alone leaves the provider running.
Both stop gates target the caller's active and queued routes. `StopAsync()`
waits for those entries to finish. Before starting a replacement, drain a
cancelled route with a separate bounded wait on `StopAsync()` while you
still hold the controller's slot. If cleanup times out, surface that state
and defer new movement. A late stop can cancel the replacement.

`IsPathing` tracks the queue head. `IsPathingForCaller` checks its owner,
so it can be false while your request waits in the queue. `IsMoving` and
`IsPathfinding` describe local work. Use the route task for completion.
The [host](source/MappingTheRealm/Travel/TravelHost.cs) records non-cancellation
failures per owner. `GetLastRouteFailure()` returns `(Code, Message, Report)`
and can refer to a previous request. Correlate it with the fault before
retrying. Check reports for private game data before sharing them.

## Travel and targets

- `SimulateRouteAsync(territory, point, token)` returns JSON. Read `Status`
  (`Route`, `AtDestination`, `NoRoute`), `Reason`, `EstimatedSeconds`, `Gil`,
  `Steps` and `Requirements`. The preview has no per-call options argument.
  Use `CanReachAsync` to test reachability with specific movement options.
  `FindClosestDestinationAsync` returns an index. Check its bounds before
  indexing, including the `-1` case.
- Use `PathToAreaAsync` for a radius and choose whether height counts.
  `PathToAllowPartialAsync` can finish short. Inspect `ReachedDestination`,
  `TerritoryId` and `Position` before treating it as success.
- For a known base ID use `PathToInteractableAsync` with a territory and
  optional position hint. The overload without a point binds
  `PathToInteractableById`. Verify the target and range before interacting.
  `FollowObjectAsync` takes a live `ulong` object ID and supports
  `approachOnly`. `FollowNpcAsync` takes a `uint` base ID.
- Use `PathToHousingPlotAsync` for a territory, ward and plot. Set
  `EnterHouse` only for entry. Apartments have their own subdivision and
  room arguments. `VisitWorldAsync` takes a world ID. Keep these distinct
  from a territory ID or saved address ID.
- Leave nullable options unset to inherit settings. A named profile applies
  before explicit overrides. `StayInZone` limits transitions. To rule out
  paid teleports set `UseAetherytes = false`. To reserve gil use
  `MinimumGilReserve`. Disabling mounts also disables flight in the resolved
  [travel configuration](source/MappingTheRealm/Travel/MappingConfiguration.cs).
  The local `MoveToAsync` overload still takes an explicit `fly` argument.
