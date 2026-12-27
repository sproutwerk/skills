# Source provenance and snapshot use

The curated files track [FFXIVClientStructs `9965027`](https://github.com/aers/FFXIVClientStructs/tree/996502744f041bcdef47e3b57498bca4a8fe7518)
on `main` (2026-12-24). The executable version in `ida/data.yml` is
`2026.11.25.0000.0000` and the assembly version is `7.58.1.$(GitCommits)`.

Check the submodule in the target Dalamud build before using a layout.
[Dalamud master `c55be22`](https://github.com/goatcorp/Dalamud/tree/c55be22c6a93166b6b234d20a465e26eb595ddf6)
(15.0.5.0) pins [`1f97c64`](https://github.com/aers/FFXIVClientStructs/tree/1f97c64bc2a89ffae4b64cb3eb19551c1b2a708e).
Only `ida/ffxiv_structs.yml` differs between that pin and this snapshot.
[Dalamud 15.0.4.3](https://github.com/goatcorp/Dalamud/tree/15.0.4.3) pins
[`8de5337`](https://github.com/aers/FFXIVClientStructs/tree/8de5337fa4288a68ff049247619d52a4c92fbaaa).

The upstream MIT notice is preserved in
[licenses/FFXIVClientStructs-MIT.txt](licenses/FFXIVClientStructs-MIT.txt).
`ecommons/Callback.cs` is identical to `ECommons/Automation/Callback.cs` at
ECommons [534c249](https://github.com/NightmareXIV/ECommons/tree/534c249d04c91e868351115afa7758184c8c3fdf)
(2026-12-26); upstream last changed that file in `d435e12`. The ECommons MIT
notice is in [licenses/ECommons-MIT.txt](licenses/ECommons-MIT.txt).

## Review on 2026-12-26

The type index covers 1702 C# files. The address excerpt selects globals,
functions and three classes from 2643 entries. Use the new
`AtkComponentList.RebuildRendererNodes(uint newNodeCount, uint categoryNodeId = 0, uint startingNodeId = 0)`
signature only if the target build provides it. This was a source review.
No runtime addresses, callbacks or game behavior were tested.

See [refresh criteria](guide-conventions-and-version-hygiene.md#when-to-refresh-this-skill)
for when a newer upstream commit calls for another refresh.

Copied upstream documentation retains repository-relative links to omitted
files. Resolve Ghidra/IDA links against the
[pinned upstream tree](https://github.com/aers/FFXIVClientStructs/tree/996502744f041bcdef47e3b57498bca4a8fe7518).
The full `ida/data.yml` and tools are not bundled.
