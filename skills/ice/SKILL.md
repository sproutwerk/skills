---
name: ice
description: Operate, integrate, and troubleshoot Ice's Cosmic Exploration (ICE), the FFXIV Dalamud plugin for cosmic mission automation. Use for crafting or gathering leveling, Cosmic Agenda job goals, relic or mission selection, Artisan handoffs, and repair or stop behavior inside Cosmic Exploration. Ordinary market-material gathering belongs to Gatherbuddy Reborn; ordinary crafting lists belong to Artisan.
license: MIT for authored guidance; upstream source is linked, not bundled. See NOTICE.md.
---

# Ice's Cosmic Exploration

Reference: ICE 1.0.0.7, Dalamud API 15, source commit
`6c214cc820d63f8f1df4565dff2d5fd4a83a8d55`. Probe `ICE.ApiVersion` before using relic runs. The older installed build
shared this version number. The provenance reference records short gathering trials on that build. They do not
establish an unattended 8–16 hour run.

Use ICE for work inside Cosmic Exploration. It coordinates mission selection,
movement, crafting through Artisan, and fishing through AutoHook; it is not an
ordinary open-world materials gatherer or a class-unlock quest runner.

## Choose the reference

- [Leveling and repair readiness](references/leveling.md): prerequisites,
  single-job Leveling Grind, multi-job Cosmic Agenda, equipment and self-repair.
- [IPC and commands](references/control.md): exact signatures, supported settings,
  mission selection, graceful stop and downstream cleanup.
- [Operation and diagnosis](references/operations.md): dependencies, short trials,
  bounded sessions, stalls, consumables and repair choices.
- [Provenance and source map](references/provenance.md): version checks, inspected
  implementation paths, installed DLL evidence and license discrepancy.

## Working sequence

1. Identify the installed ICE version and active character. Match it to the
   source pin before applying internal configuration or native details. Check
   current ICE, Artisan, AutoHook and navigation activity before taking control.
2. Define the actual goal: a job level, repair readiness across equipment, relic
   stage, mission completion or currency amount. Player level, relic experience,
   and cosmic score are different progress measures.
3. Read the relevant reference, confirm prerequisites and configure only the
   intended jobs, mode and stop conditions. ICE's public settings IPC does not
   expose every UI setting.
4. Start a short authorized trial. Verify a mission result and the intended
   progress change, then extend the run within its time and resource budget.
   Loaded plugins or an accepted start command do not prove progress.
5. Stop at a mission boundary when handing the character back to production.
   Verify that downstream crafting, fishing and movement have settled before
   switching controllers or equipment.

For leveling toward self-repair, keep vendor repair available until every
relevant equipped item can actually be repaired by that character. Owning dark
matter or reaching a high level in one crafting class does not establish that.
Do not select relic mode merely because cosmic tools are involved.

These instructions document capabilities; they do not authorize travel, purchases,
quest progression, plugin installation, or interruption of another job beyond the
user's task. Use the host's audited controls when available. An IPC listed here
may still be absent from a particular host's allowlist.
