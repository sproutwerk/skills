# Source provenance

Bundled sources were refreshed and the authored guidance re-read against them on 2026-12-26.

| Source | Pin | Version | Used for |
| --- | --- | --- | --- |
| [PunishXIV/Splatoon](https://github.com/PunishXIV/Splatoon/tree/f1b2d94cd41fb49b9745f1c461a414162b5edbdf) | `f1b2d94cd41fb49b9745f1c461a414162b5edbdf` (`main`, 2026-12-25) | `Splatoon.csproj` 3.9.2.34, Dalamud API level 15, `net10.0-windows7.0` | `host/`, `scripts/` |
| [NightmareXIV/ECommons](https://github.com/NightmareXIV/ECommons/tree/534c249d04c91e868351115afa7758184c8c3fdf) | `534c249d04c91e868351115afa7758184c8c3fdf` (`master`, 2026-12-26) | untagged | `ecommons/` |
| [NightmareXIV/Lifestream](https://github.com/NightmareXIV/Lifestream/tree/d4780877826ab1042f6a587f94236bbd523a7aa0) | `d4780877826ab1042f6a587f94236bbd523a7aa0` (`main`, 2026-11-18) | tag 2.6.2.2 | `lifestream/` |

Upstream license texts are in [licenses/Splatoon-AGPL-3.0.txt](licenses/Splatoon-AGPL-3.0.txt)
and [licenses/ECommons-MIT.txt](licenses/ECommons-MIT.txt). Lifestream has no
license file at the pin. `NOTICE.md` in the skill root lists the terms per file.

Splatoon's git tags stop at 3.8.4.3 and do not track releases; read the version
from `Splatoon/Splatoon.csproj`.

## Which ECommons a script compiles against

Splatoon compiles scripts against the ECommons build it ships, which is its
`ECommons` submodule and not ECommons `master`. At the Splatoon pin the
submodule is `26d30b9ec14c3d3c18e335a9e4c7a5421dd134db`. The independent ECommons snapshot includes newer
`Player` and `NeoTasks` members. Verify those against the shipped gitlink
before using them in a script.

## Upstream paths

- `host/Controller.cs`, `Extensions.cs`, `Metadata.cs`, `SplatoonScript.cs`,
  `ActionEffectResult.cs`: `Splatoon/SplatoonScripting/`.
- `host/BannedSymbols.txt`, `blacklist.csv`, `SplatoonScriptsOfficial.csproj`:
  `SplatoonScripts/`. `host/update.csv.head` is the first 40 lines of
  `SplatoonScripts/update.csv`.
- `scripts/*.cs`: `SplatoonScripts/Generic/`.
  `Duty_Maps_Auto_Target_Numbers.cs` is
  `SplatoonScripts/Duties/Universal/Maps Auto Target Numbers.cs` and
  `Duty_P8S2_Limitless_Desolation.cs` is
  `SplatoonScripts/Duties/Endwalker/P8S2 Limitless Desolation.cs`.
- `ecommons/TaskManagerConfiguration.cs`, `NeoTasks.cs`:
  `ECommons/Automation/NeoTaskManager/` and its `Tasks/` folder.
  `Chat.cs`, `Callback.cs`: `ECommons/Automation/`. `EzThrottler.cs`:
  `ECommons/Throttlers/`. `ProperOnLogin.cs`: `ECommons/Events/`.
  `AddonHelpers.cs`: `ECommons/GenericHelpers/`. `Player.cs`:
  `ECommons/GameHelpers/`. `EzIPC.md`, `EzIPCAttribute.cs`:
  `ECommons/EzIpcManager/`.
- `ecommons/AddonMaster/*.cs`: `ECommons/UIHelpers/AddonMasterImplementations/`.
  `AddonMasterBase.cs` is `!AddonMasterBase.cs` upstream.
- `lifestream/IPCProvider.cs`: `Lifestream/IPC/`. The three `CustomAlias*.cs`
  files: `Lifestream/Data/`.

## Generated listings

The listings are filtered lines of upstream files at the ECommons pin, in the
file order given. They show declarations only; open the source for bodies,
attributes such as `[Obsolete]`, and members declared across several lines.

| Listing | Lines kept | Source files |
| --- | --- | --- |
| `ecommons/TaskManager-public-api.txt` | starting with `public` | `Automation/NeoTaskManager/TaskManager.cs`, `TaskManager.Enqueue.cs`, `TaskManager.Insert.cs`, `TaskManager.Delay.cs`, `TaskManager.Stack.cs` |
| `ecommons/GenericHelpers-public-api.txt` | starting with `public` | `GenericHelpers/GenericHelpers.cs` |
| `ecommons/DalamudReflector-public-api.txt` | starting with `public static` | `Reflection/DalamudReflector.cs`, then `Reflection/ReflectionHelper/ReflectionHelper.cs`, `Call.cs`, `CallStatic.cs`, `Utils.cs` |
| `ecommons/misc-public-api.txt` | containing `public static` | `ImGuiMethods/ThreadLoadImageHandler.cs`, `ExcelServices/ExcelItemHelper.cs`, `ImGuiMethods/Notify.cs`, `Logging/DuoLog.cs`, `Configuration/EzConfig.cs` |
| `ecommons/Svc-services.txt` | containing `public static I`, with indentation and the `[PluginService]` attribute removed | `DalamudServices/Svc.cs` |
| `ecommons/AddonMaster/all-addon-masters.txt` | file names without `.cs` | `UIHelpers/AddonMasterImplementations/` |
| `scripts/generic-scripts-list.txt` | file names | `SplatoonScripts/Generic/` in Splatoon |

## Changes since the previous pins

Splatoon adds `DisplayAttentionWindowRaw(string name, Action action)` and
the `DisplayAttentionWindowLineAction` and `DisplayAttentionWindowLineText`
IPC calls. Lifestream adds alias lookup and kinds 14 through 19, including
command execution and chat. The ECommons comparison above applies to the
newer standalone snapshot.

## Limits

Nothing here was compiled or run in the game for this refresh, and no travel,
purchase or duty action was performed. The earlier XIVAPI examples have separate validation dates; see [xivapi.md](xivapi.md). Scripts still need the
installed dependency set and in-game validation of lifecycle, IPC and addon
behavior.
