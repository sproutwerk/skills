# Sproutwerk Skills - write better FFXIV plugins

[![skills.sh](https://skills.sh/b/sproutwerk/skills)](https://skills.sh/sproutwerk/skills)

Agent skills for FFXIV plugin development, plugin integration, game-data
queries, and scripting. Skills pair task guidance with pinned upstream source
references or snapshots, so an agent can look up exact signatures instead of
guessing.

## Skills

**Plugin development**

- **[dalamud](skills/dalamud/SKILL.md)**: build, port, debug, and review Dalamud plugins
- **[clientstructs](skills/clientstructs/SKILL.md)**: native structs, offsets, signatures, and unsafe interop
- **[ecommons](skills/ecommons/SKILL.md)**: ECommons helpers, TaskManager, AddonMaster, EzIPC, and config
- **[punishlib](skills/punishlib/SKILL.md)**: the Puni.sh About tab, API-key dialog, and widgets

**Plugin UI**

- **[dalamudimgui](skills/dalamudimgui/SKILL.md)**: stock Dalamud ImGui windows, scopes, tables, fonts, and textures
- **[ottergui](skills/ottergui/SKILL.md)**: OtterGui selectors, tables, combos, and fork differences
- **[luna](skills/luna/SKILL.md)**: Luna services and the ImSharp UI binding
- **[nightmareui](skills/nightmareui/SKILL.md)**: NightmareUI settings pages and its OtterGui wrapper

**Game data**

- **[xivapi](skills/xivapi/SKILL.md)**: sheet queries, game IDs, shops, and map coordinates through XIVAPI v2
- **[allagantools](skills/allagantools/SKILL.md)**: inventory counts, ownership, and craft lists over Allagan Tools IPC

**Splatoon**

- **[splatoonpresets](skills/splatoonpresets/SKILL.md)**: layout JSON, import strings, triggers, and phases
- **[splatoonscripts](skills/splatoonscripts/SKILL.md)**: C# Splatoon scripts and their plugin integrations

**Automation**

- **[artisan](skills/artisan/SKILL.md)**: crafting lists, HQ production, repairs, and Artisan IPC
- **[ice](skills/ice/SKILL.md)**: Cosmic Exploration leveling, mission control, and repair readiness
- **[gatherbuddy-reborn](skills/gatherbuddy-reborn/SKILL.md)**: bounded gathering, downtime supplies, leveling, and AutoGather IPC
- **[somethingneeddoing](skills/somethingneeddoing/SKILL.md)**: SND Lua scripts and native macros
- **[autoretainer](skills/autoretainer/SKILL.md)**: AutoRetainer IPC, venture plans, and MultiMode
- **[questionable](skills/questionable/SKILL.md)**: Questionable IPC and quest-path JSON
- **[lifestream](skills/lifestream/SKILL.md)**: Lifestream travel IPC and the `/li` command grammar
- **[mappingtherealm](skills/mappingtherealm/SKILL.md)** for new navigation, world travel and vnavmesh migration
- **[vnavmesh](skills/vnavmesh/SKILL.md)** for existing awgil vnavmesh integrations
- **[bossmod](skills/bossmod/SKILL.md)**: BossMod (VBM) IPC, encounter modules, and replays
- **[wrathcombo](skills/wrathcombo/SKILL.md)**: WrathCombo leases, combo overrides, and auto-rotation

**Doman Mahjong**

- **[doman-mahjong](skills/doman-mahjong/SKILL.md)**: Doman Mahjong rules, scoring, and solver design

What each one covers, and what to know before using it, is under
[Skill details](#skill-details).

## Install

Install with the [skills CLI](https://skills.sh/docs/cli). It runs through
`npx`, so the only requirement is [Node.js](https://nodejs.org) 22.20 or newer.

```sh
npx skills add sproutwerk/skills --list                              # see what is available
npx skills add sproutwerk/skills --skill dalamud --skill ecommons    # pick some
npx skills add sproutwerk/skills --skill '*'                         # install everything
```

The CLI asks which agents to install for and whether to install for the
project or for your user. Its [README](https://github.com/vercel-labs/skills)
lists the supported agents and every option.

> [!TIP]
> **Let your agent do it.** Paste this into your agent:
>
> *Install the dalamud and ecommons skills from sproutwerk/skills with
> `npx skills add`, for this project. Check that Node.js 22.20 or newer is
> available first.*

Each folder under `skills/` also works on its own: copy it to
`.agents/skills/<name>` in a plugin repository, keep its references and
notices with it, and record the revision you copied.

## Use

Name the library in your request, or invoke the skill with your agent's skill
command.

| Ask for | Skill |
| --- | --- |
| "Find the shop and currency for this item." | `xivapi` |
| "Fix the table layout in this plugin window." | `dalamudimgui` |
| "Check this layout's actor matching and triggers." | `splatoonpresets` |
| "Move this plugin from vnavmesh to MappingTheRealm." | `mappingtherealm` |
| "Port this old SND script to the current Lua API." | `somethingneeddoing` |

> [!IMPORTANT]
> Check each skill's provenance for its upstream revision, review date and
> validation limits. Match your plugin's dependency pins and the running game
> build before relying on a signature, offset, or IPC channel. Source review
> does not by itself establish runtime behavior.

## Skill details

Pinned revisions are in [sources.json](sources.json), and licenses are in
[NOTICE.md](NOTICE.md).

### Plugin development

| Skill | Use it for | Good to know |
| --- | --- | --- |
| **[dalamud](skills/dalamud/SKILL.md)** | SDK setup, plugin lifecycle, services, threading, hooks, IPC, SeString, Lumina sheets, addon events, publishing rules, and API migrations (9 to 16) | Dalamud 15.0.5.0, API 15. API 16 notes are provisional. Bundles the plugin API source, official docs, and sample plugin. |
| **[clientstructs](skills/clientstructs/SKILL.md)** | Explicit-layout structs, vtables, generator attributes, singleton pointers, `AtkUnitBase` and `AtkValue` callbacks, and `data.yml` | Game build 2026.11.25. Layouts change with every patch, so match the runtime's ClientStructs commit before trusting an offset. |
| **[ecommons](skills/ecommons/SKILL.md)** | `Svc`, `ImGuiEx`, TaskManager, AddonMaster and callbacks, EzIPC, EzHook, EzConfig, throttlers, and game and Excel helpers | `master` at 3.2.1.31. NuGet 3.2.1.31 lacks the dictionary `AddOrUpdate` extension. |
| **[punishlib](skills/punishlib/SKILL.md)** | `PunishLibMain.Init/Dispose`, `AboutTab.Draw`, `IconTextButton`, `InfoBox`, and ECommons init-order problems | 2.0.0.1. The About tab hard-codes Puni.sh branding. |

### Plugin UI

| Skill | Use it for | Good to know |
| --- | --- | --- |
| **[dalamudimgui](skills/dalamudimgui/SKILL.md)** | Plugin windows, `ImRaii` scopes, tables, fonts, textures, SeString rendering, notifications, file dialogs, and porting `ImGuiNET` code | Dalamud 15.0.5.0, Dear ImGui 1.88. A few helpers need 15.0.3.8 or later. |
| **[ottergui](skills/ottergui/SKILL.md)** | Item selectors, filterable tables, the folder-tree selector, filtered combos, and submodule or fork mismatches | Pinned by commit; there are no releases. The Limiana fork, upstream, and the older Artisan pin differ in API. |
| **[luna](skills/luna/SKILL.md)** | Luna services and the plugin loader, ImSharp strings, scopes, widgets, tables, and moving from OtterGui | Luna `main` at `9fc2bfe`; older pins have different service signatures. Adopting Luna makes a plugin AGPL. |
| **[nightmareui](skills/nightmareui/SKILL.md)** | `NuiBuilder` settings pages, button tabs, `WorldSelector`, `Censor`, and the file-system selector wrapper | Upstream marks both libraries as internal-use. Add them only to a plugin that already uses ECommons. |

### Game data

| Skill | Use it for | Good to know |
| --- | --- | --- |
| **[xivapi](skills/xivapi/SKILL.md)** | Items, actions, quests, NPC shops and currencies, territories, aetherytes, and map coordinates, with no game client | Needs network access. The optional helper CLI needs Go 1.26 or newer. |
| **[allagantools](skills/allagantools/SKILL.md)** | Item counts, character and retainer ownership, cached inventories, change events, saved filters, and craft lists | Allagan Tools 15.1.1. Results are cached, so a zero does not prove absence. No item transfers. |

### Splatoon

| Skill | Use it for | Good to know |
| --- | --- | --- |
| **[splatoonpresets](skills/splatoonpresets/SKILL.md)** | Raid presets, duty overlays, arena and safespot markers, triggers, phases, and presets that fail to import | Splatoon 3.9.2.34. Bundled examples are untested format demonstrations. |
| **[splatoonscripts](skills/splatoonscripts/SKILL.md)** | Duty scripts, vendor runs, auto-teleports, reminders, and plugin integrations written as `SplatoonScript` classes | Scripts compile against the ECommons that the installed Splatoon ships. |

### Automation

| Skill | Use it for | Good to know |
| --- | --- | --- |
| **[artisan](skills/artisan/SKILL.md)** | Crafting lists, Endurance, HQ solvers, consumables, repairs, and IPC handoffs | Artisan 5.0.3.0, API 15. A paused list remains busy; verify output quantities and settled crafts. |
| **[ice](skills/ice/SKILL.md)** | Cosmic mission leveling, agendas, repair readiness, and bounded IPC control | ICE 1.0.0.7, API 15. Requires unlocked jobs and missions; stopping ICE does not prove its dependent plugins stopped. |
| **[gatherbuddy-reborn](skills/gatherbuddy-reborn/SKILL.md)** | Resource batches, downtime supplies, gatherer leveling, and AutoGather IPC | GBR 7.5.8.33, IPC 2, automation API 1. Select MappingTheRealm explicitly for MTR travel. List quantities are stock targets; fallback lists do not schedule independent downtime routes. |
| **[somethingneeddoing](skills/somethingneeddoing/SKILL.md)** | Writing and reviewing SND Lua scripts and native macros, porting pre-rewrite scripts, and debugging frozen or silent scripts | SND v15.20. Lua scripts can reach `os`, `io`, and .NET, so read third-party scripts before running them. |
| **[autoretainer](skills/autoretainer/SKILL.md)** | AutoRetainerAPI and `PluginState` IPC, venture overrides, postprocessing, venture plans, MultiMode, and stalled automation | AutoRetainer 4.6.2.30. Upstream publishes non-commercial usage guidelines beside its license. |
| **[questionable](skills/questionable/SKILL.md)** | Quest start and stop, state and completion queries, the priority list, and quest-path JSON | Questionable 16.1.0.3 uses MappingTheRealm, quest schema v2 and bundle format 3. |
| **[lifestream](skills/lifestream/SKILL.md)** | Teleports, world and data-center visits, housing, inns, instances, login, and the `/li` grammar | Covers the public source; releases after 2.6.0.8 include unpublished changes, so probe IPC at runtime. |
| **[mappingtherealm](skills/mappingtherealm/SKILL.md)** | Local paths, flight, travel across territories, route ownership and migration from vnavmesh | Puni.sh 2.0.0.4 reports IPC version 1. Its legacy bridge implements only some vnavmesh gates. |
| **[vnavmesh](skills/vnavmesh/SKILL.md)** | Mesh readiness, path queries, path following, flight, cancellation, and stuck navigation | vnavmesh 1.2.3.15. There is no IPC version handshake. |
| **[bossmod](skills/bossmod/SKILL.md)** | VBM IPC, encounter modules and components, state machines, AI hints, rotation presets, and replay debugging | BossMod 7.5.8.29, awgil's repository. Forks share the `BossMod.*` IPC prefix with different channels. |
| **[wrathcombo](skills/wrathcombo/SKILL.md)** | Revocable leases, PvE combo and option overrides, auto-rotation control, action requests, and positional hints | WrathCombo 1.0.4.29 with API 0.5.8. The lease API covers PvE only. |

### Doman Mahjong

| Skill | Use it for | Good to know |
| --- | --- | --- |
| **[doman-mahjong](skills/doman-mahjong/SKILL.md)** | Waits, shanten, yaku, fu, payments, furiten, calls, and designing a Riichi rules engine | Research from the official guide. Supplies no memory offsets, addon callbacks, or plugin. |

## Security audits

skills.sh runs three independent audits on every skill. Each result links to
its findings. The audits read the bundled upstream source as well as the
guidance, so a warning can describe what a plugin's own code does.

<!-- audits:start -->
Results from [skills.sh](https://skills.sh/sproutwerk/skills), checked 2026-11-14.

| Skill | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| [dalamud](https://skills.sh/sproutwerk/skills/dalamud) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/dalamud/security/agent-trust-hub) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/dalamud/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/dalamud/security/snyk) |
| [clientstructs](https://skills.sh/sproutwerk/skills/clientstructs) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/clientstructs/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/clientstructs/security/socket) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/clientstructs/security/snyk) |
| [ecommons](https://skills.sh/sproutwerk/skills/ecommons) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/ecommons/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/ecommons/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/ecommons/security/snyk) |
| [punishlib](https://skills.sh/sproutwerk/skills/punishlib) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/punishlib/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/punishlib/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/punishlib/security/snyk) |
| [dalamudimgui](https://skills.sh/sproutwerk/skills/dalamudimgui) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/dalamudimgui/security/agent-trust-hub) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/dalamudimgui/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/dalamudimgui/security/snyk) |
| [ottergui](https://skills.sh/sproutwerk/skills/ottergui) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/ottergui/security/agent-trust-hub) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/ottergui/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/ottergui/security/snyk) |
| [luna](https://skills.sh/sproutwerk/skills/luna) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/luna/security/agent-trust-hub) | pending | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/luna/security/snyk) |
| [nightmareui](https://skills.sh/sproutwerk/skills/nightmareui) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/nightmareui/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/nightmareui/security/socket) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/nightmareui/security/snyk) |
| [xivapi](https://skills.sh/sproutwerk/skills/xivapi) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/xivapi/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/xivapi/security/socket) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/xivapi/security/snyk) |
| [allagantools](https://skills.sh/sproutwerk/skills/allagantools) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/allagantools/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/allagantools/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/allagantools/security/snyk) |
| [splatoonpresets](https://skills.sh/sproutwerk/skills/splatoonpresets) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/splatoonpresets/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/splatoonpresets/security/socket) | [![Fail](https://img.shields.io/badge/Fail-ef4444)](https://skills.sh/sproutwerk/skills/splatoonpresets/security/snyk) |
| [splatoonscripts](https://skills.sh/sproutwerk/skills/splatoonscripts) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/splatoonscripts/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/splatoonscripts/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/splatoonscripts/security/snyk) |
| [somethingneeddoing](https://skills.sh/sproutwerk/skills/somethingneeddoing) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/somethingneeddoing/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/somethingneeddoing/security/socket) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/somethingneeddoing/security/snyk) |
| [autoretainer](https://skills.sh/sproutwerk/skills/autoretainer) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/autoretainer/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/autoretainer/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/autoretainer/security/snyk) |
| [questionable](https://skills.sh/sproutwerk/skills/questionable) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/questionable/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/questionable/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/questionable/security/snyk) |
| [lifestream](https://skills.sh/sproutwerk/skills/lifestream) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/lifestream/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/lifestream/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/lifestream/security/snyk) |
| [vnavmesh](https://skills.sh/sproutwerk/skills/vnavmesh) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/vnavmesh/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/vnavmesh/security/socket) | [![Warn](https://img.shields.io/badge/Warn-f59e0b)](https://skills.sh/sproutwerk/skills/vnavmesh/security/snyk) |
| [bossmod](https://skills.sh/sproutwerk/skills/bossmod) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/bossmod/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/bossmod/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/bossmod/security/snyk) |
| [wrathcombo](https://skills.sh/sproutwerk/skills/wrathcombo) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/wrathcombo/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/wrathcombo/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/wrathcombo/security/snyk) |
| [doman-mahjong](https://skills.sh/sproutwerk/skills/doman-mahjong) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/doman-mahjong/security/agent-trust-hub) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/doman-mahjong/security/socket) | [![Pass](https://img.shields.io/badge/Pass-22c55e)](https://skills.sh/sproutwerk/skills/doman-mahjong/security/snyk) |
<!-- audits:end -->

## Choose a framework

Six of the skills cover libraries a plugin can be built on. They overlap, and
each one you add is a pin to keep in step with the Dalamud API level and a
license to carry in every release. Start with what Dalamud provides and add a
library when it replaces code you would otherwise write and maintain yourself.
An agent should follow the plugin's existing references first; the table is for
new plugins and for requests to add a dependency.

| Library | Add it when | Leave it out when | License |
| --- | --- | --- | --- |
| Stock Dalamud ImGui ([dalamudimgui](skills/dalamudimgui/SKILL.md)) | Always. Windows, `ImRaii` scopes, tables, fonts, textures, notifications and file dialogs need nothing else. | Never; Dalamud supplies it and nothing is shipped with the plugin. | Dalamud is AGPL-3.0-only, its ImGui bindings MIT. |
| ECommons ([ecommons](skills/ecommons/SKILL.md)) | The plugin drives game windows or works with other plugins: `AddonMaster` and `Callback` for addons, `EzIPC` for call gates, `TaskManager` for queued steps, throttlers, `EzConfig`, `ImGuiEx`. | The plugin only draws a window and reads game state, or the code is a game-independent library with tests. | MIT. A few files state other terms; see [NOTICE.md](NOTICE.md#library-licenses). |
| OtterGui ([ottergui](skills/ottergui/SKILL.md)) | The plugin already uses it, or it needs the folder tree selector, filtered combo caches or item selectors and can follow a fork's pin. | A new plugin needs scopes and tables only (stock `ImRaii` has them), or would start on OtterGui when Luna is its successor. | Apache-2.0; the nested OtterGuiInternal is BSL-1.0. |
| Luna and ImSharp ([luna](skills/luna/SKILL.md)) | The plugin already uses them, as Penumbra and Glamourer do, or the owner asks for them. ImSharp replaces the stock bindings with its own UTF-8 API; Luna adds services and source generators. | Any other case. It changes how every window in the plugin is written. | Luna is AGPL-3.0-only, ImSharp MIT. |
| NightmareUI ([nightmareui](skills/nightmareui/SKILL.md)) | An ECommons plugin wants `NuiBuilder` settings pages, the world selector or name censoring, and accepts an API that upstream marks as internal and may break between pins. | The plugin does not use ECommons, or has a handful of settings. | MIT. The OtterGui wrapper also needs OtterGui and keeps Apache-2.0 code from it. |
| PunishLib ([punishlib](skills/punishlib/SKILL.md)) | The plugin belongs to the Puni.sh family and needs its About tab or shared API key. | Any plugin outside that family: the About tab has fixed Puni.sh branding. Copy the one widget you want instead. | BSD-3-Clause. |

A plugin that walks an NPC dialogue and calls two other plugins is a typical
case: stock ImGui for its window, ECommons for `AddonMaster` and `EzIPC`, and
nothing else.

### Dependencies between them

- NightmareUI and PunishLib need ECommons. PunishLib takes it from NuGet, so
  check which copy the plugin ends up with.
- A plugin must contain one copy of ECommons: the NuGet package or a pinned
  submodule, never both. Two copies give two sets of static state.
- OtterGui, Luna, ImSharp and NightmareUI are consumed as git submodules, some
  nested. Pin each one, record the commit, and move the pins together with the
  Dalamud API level.
- OtterGui exists as several forks with different APIs. Match the fork the
  plugin already pins before using an example.

## Requests

A request for a new skill should name the upstream project and the
integration work the skill would cover.

## Sources and licenses

These are independent references, with no affiliation to Square Enix or the
upstream plugin projects. Original guidance, examples, and tooling use the
[MIT license](LICENSE). Bundled upstream files keep their own terms, and some
have no recorded license grant: [NOTICE.md](NOTICE.md) lists every skill's
bundled sources and their licenses.
