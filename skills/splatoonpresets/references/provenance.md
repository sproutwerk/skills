# Source provenance

Curated serializables, behavior excerpts and upstream docs track
[Splatoon f1b2d94](https://github.com/PunishXIV/Splatoon/tree/f1b2d94cd41fb49b9745f1c461a414162b5edbdf),
the `main` head on 2026-12-25. `Splatoon/Splatoon.csproj` at that commit
declares plugin version 3.9.2.34 and `Splatoon/Splatoon.json` declares
Dalamud API level 15. Upstream's newest git tag is the much older `3.8.4.3`,
so the pin is a commit, not a tagged release.

The upstream AGPL-3.0 text is preserved in
[licenses/Splatoon-AGPL-3.0.txt](licenses/Splatoon-AGPL-3.0.txt).
This preserves the source notice; it does not assign a new license to the
whole skill or establish that the curated excerpts alone satisfy all
redistribution requirements.

## Bundled files

| Destination | Upstream path |
| --- | --- |
| `serializables/{CastAnimationKind,DisplayStyle,Element,EnumerationType,InternationalString,Layout,LayoutSubconfiguration,LineEnd,MapEffectData,MechanicType,PairingMode,TargetAlteration,Trigger}.cs` | `Splatoon/Serializables/` |
| `serializables/{CachedTetherInfo,Point2,PointerLineStyle}.cs` | `Splatoon/Structures/` |
| `serializables/{ExportedScriptConfiguration,OverrideData}.cs` | `Splatoon/SplatoonScripting/` |
| `upstream-docs/{CONTRIBUTING,INFORMATION,WALKTHROUGH}.md` | `Presets/` |
| `upstream-docs/PRESETS-README.md` | `Presets/README.md` |
| `upstream-docs/WebAPI.md` | `docs/help/WebAPI.md` |
| `licenses/Splatoon-AGPL-3.0.txt` | `LICENSE` |

Every bundled file is byte-identical to its upstream path at the pin.

Copied upstream docs retain repository-root links such as `/Presets/...` and
`/docs/images/...`. Those assets are not bundled; resolve them against the
[pinned upstream tree](https://github.com/PunishXIV/Splatoon/tree/f1b2d94cd41fb49b9745f1c461a414162b5edbdf).
Their presence is not a claim that the source mirror is a complete offline manual.

## Source review on 2026-12-26

In 3.9.2.34, `Element.CastFractionOverride` changed from internal to public.
No plugin build, import, rendering or HTTP request against a game client was
part of this review. Other changes since 3.9.2.25 (`b6b10c4`) include the following.

- `SplatoonScript.OnActionEffectApplied(ActionEffectSet, int, ActionEffectResult)`
  is new; see [scripts and configurations](scripts-and-configurations.md).
- `Config.ExperimentalStatusHooks` (Experimental tab, off by default, applied
  on plugin load) raises status events from hooks instead of a per-frame
  comparison. The `[buff+]`, `[buff-]` and `[buff*]` message formats that
  triggers match are the same in both modes.
- `Config.OverlayFontScale` scales overlay text globally. It is a user
  setting, not a preset field.
- `InternalData.Overrides` is now publicly readable.

## Snapshot behavior

At the pin, `ProjectionState` serializes but has no reader.
`ResetOnTChange` resets triggers on both zone change and combat end;
`ResetOnCombatExit` has no effect. `FreezeResetTerr` clears freeze snapshots
on both events and `FreezeResetCombat` is not read. Recheck those fields in
the installed version before depending on them.

## Refreshing the snapshot

Choose explicit full commit IDs before fetching source. Record each exact
upstream path and its destination; do not search by basename across a checkout.
Fetch those commits, stage replacements in a temporary directory, and compare
hashes and license notices before replacing the snapshot. Missing or ambiguous
paths stop the refresh and leave the existing copy intact. Update source pins,
file mappings, and verification notes together with the accepted replacement.
