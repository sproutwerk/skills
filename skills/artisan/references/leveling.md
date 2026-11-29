# Leveling and coordination

Artisan executes eligible crafts. It does not unlock professions, grant missing
recipe books, prove zone access, or choose a complete leveling campaign for every
character. Build those prerequisites into the plan before starting a long queue.

## Level for a concrete capability

For self-repair, use the [per-item repair calculation](repairs.md), rather than
assuming every profession must be capped. Record the current and target level
for each required repair class, then check the equipped set again after leveling.
If the user wants all professions leveled as well, retain that broader target
separately from the first self-repair milestone.

For each job and stage, identify an unlocked recipe or supported activity,
current gear/stats, required supplies and a measurable stopping condition such
as a target level or bounded number of crafts. Reevaluate recipes and gear as
levels change. A higher-level recipe being present in a list does not prove it
is craftable; list processing can skip it.

## ICE owns its mission workflow

When Ice's Cosmic Exploration is the chosen leveling route, check that plugin's
installed version, mission/zone unlocks, selected job and mode using the separate
`ice` skill when available. Do not treat an Artisan production list as an ICE
mission command, or start a standalone Endurance/list while ICE controls crafting.
ICE decides mission selection and mission completion; Artisan supplies the craft
execution requested by that workflow.

Before a handoff, pause the owner and wait for its tasks to settle as well as the
current craft. An Artisan stop flag alone may not stop the parent workflow from
queuing another craft. Preserve mission-specific state and verify completion
through ICE's own observations; ordinary output bags may not be the mission's
success evidence.

A finite list can be a fallback leveling method when its recipes and materials
are available, but a source review of IPC is not proof that a particular leveling
route is unlocked or reliable. Separate tested stages from proposed ones.

## Gather before buying when time permits

If the user prefers downtime gathering, pass only the unreserved gatherable
shortage to GatherBuddy Reborn. Use its separate skill for list quantities,
node access, timed-node behavior, flight/navigation and stopping semantics.
Tomestone, vendor-only or otherwise ungatherable inputs need another source;
do not turn every ingredient into a gathering assignment.

Record ingredient ID, usable quantity already held, quantity reserved for other
orders, target additional quantity, which worker will gather, and the deadline.
Account for the crafter's full recipe requirements including clusters. Check
whether GatherBuddy's quantity means an absolute inventory target or additional
units in the installed mode before translating the order.

Gathering ends at a bounded target or deadline, then the supervisor verifies
inventory gains and any transfer to the crafter. A route stopping does not prove
the requested materials reached the right bags. Reconcile before falling back
to an approved purchase so partial gathering does not cause duplicate buying.

## Keep workers useful without competing controllers

Apply the user's priorities explicitly: required intermediate work, deliveries
or materia work may precede surplus crafts. Allocate distinct recipe quantities
and supplies across workers. At batch boundaries, reassess higher-priority work,
repair needs and stock instead of appending unlimited surplus.

An 8–16 hour operating plan needs an external owner that survives client restarts,
records progress and uncertain operations, verifies repair recovery and bounds
retries. Artisan's saved lists and Endurance controls are building blocks, not
that scheduler. Do not promise automatic next-list dispatch or resource routing
merely because multiple lists were prepared.
