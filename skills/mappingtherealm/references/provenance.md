# Source snapshot

Reviewed 2026-12-26 against [Puni.sh release 2.0.0.4](https://github.com/PunishXIV/MappingTheRealm/releases/tag/2.0.0.4),
commit `de0eb5150345ee93ffcaa7306f05341e80ebdc8bf4e86bcbce2403ea96e9d143`.
The [project file](source/MappingTheRealm/MappingTheRealm.csproj) declares
version `2.0.0.0` and Dalamud.NET.Sdk 15.0.0. The
[endpoint registration](source/MappingTheRealm/Travel/TravelHost.Endpoints.cs)
reports IPC version 1. Use the release tag and commit to identify this build.

The [snapshot](source/) contains selected files for inspection. The client
pair and the local walk example compiled together with .NET 10 against
Dalamud 15.0.4.3. Offline tests exercised queue contention, cancellation,
owner isolation and the client's stop callback. No in-game routes were run.

| Check | Source |
| --- | --- |
| Wire types, overloads and token handling | [Client](source/IPC/MappingTheRealmIpc.cs), [options](source/IPC/MovementOptions.cs) |
| Readiness, queries, local movement and completion | [Navigation gates](source/MappingTheRealm/Travel/TravelHost.NavigationEndpoints.cs), [local navigation](source/MappingTheRealm/Travel/LocalNavigation.cs), [mesh queries](source/MappingTheRealm/Runtime/TerritoryNavigation.cs) |
| Ownership, failures and stopping | [Host](source/MappingTheRealm/Travel/TravelHost.cs), [queue](source/MappingTheRealm/Travel/ActiveRoute.cs) |
| Profiles, previews and destination selection | [Profiles](source/MappingTheRealm/Travel/TravelHost.Profiles.cs), [simulation](source/MappingTheRealm/Travel/TravelHost.Simulation.cs), [executor](source/MappingTheRealm/Travel/RouteExecutor.cs) |
| Exploration, fishing, jumps and avoidance | [Session bindings](source/MappingTheRealm/Runtime/), [unlocks](source/MappingTheRealm/Travel/TravelHost.Unlocks.cs) |
| Command parsing and compatibility | [Commands](source/MappingTheRealm/Commands/), [bridge](source/MappingTheRealm/Compatibility/) |

When refreshing, compare the client subscribers with provider registrations
and check their handlers before changing examples. Preserve upstream paths
and the [license](source/LICENSE). Update the pin in the [notice](../NOTICE.md)
and repository source inventory.
