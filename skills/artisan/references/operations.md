# Crafting operations

Primary sources: [list processing](source/Artisan/Artisan/CraftingList/CraftingList.cs),
[list startup](source/Artisan/Artisan/CraftingList/CraftingListUI.cs),
[Endurance](source/Artisan/Artisan/Autocraft/Endurance.cs),
[recipe config](source/Artisan/Artisan/CraftingLogic/RecipeConfig.cs),
[consumable checks](source/Artisan/Artisan/Autocraft/ConsumableChecker.cs) and
[preparation](source/Artisan/Artisan/GameInterop/PreCrafting.cs).

## Choose a mode and count the right thing

A saved list is useful for multiple recipes and job changes. Endurance is useful
for repeating one recipe; `CraftItem` can bound it by a craft count. Enabling
Endurance without a configured count can continue until supplies or another
condition stops it. Do not use it as an implicit finite order.

For each recipe, calculate:

- Crafts needed = ceiling of required result units divided by recipe yield.
- Each ingredient requirement = crafts × that recipe ingredient's amount.
- Expected production = crafts × yield, recorded separately by requested quality.

Traverse the complete ingredient arrays. Crystal and cluster entries are often
after the six ordinary ingredient slots, and they can be the limiting resource.
Resolve item IDs to current sheet names; do not label a slot from memory. Check
which ingredients can be HQ instead of requiring HQ for every input.

Compute the net shortage after usable owned stock and reserved inputs. Cached
inventory on another character is not available in the crafter's bags. Reserve
materials for urgent outputs before splitting surplus among workers. Record
transfers independently so a moved stack is not purchased or gathered again.

Check bag capacity for the output shape. Ninety gear pieces need many more free
slots than ninety stackable intermediates. Do not count on every consumed input
freeing a slot: partially consumed stacks remain. Split work into batches that
can be handed off without filling the bags.

## List fields that change the plan

A `NewCraftingList` stores `ID`, `Name`, `Recipes`, repair and skip settings.
A `ListItem` stores recipe `ID`, `Quantity` (crafts), and `ListItemOptions`.
`StartList` rebuilds `ExpandedList` from non-skipped recipe entries; editing only
an expanded array does not change the saved recipe plan.

| Setting | Consequence |
|---|---|
| Per-entry `Skipping` | The recipe is omitted at startup. |
| `SkipIfEnough` / `SkipLiteral` | Inventory-based skipping changes how much is crafted. Inspect the list's intended restock semantics; turn off skipping for an exact additional-output batch. |
| Per-entry `NQOnly` | Permits quick synthesis when the recipe supports it and has previously been crafted. False does not guarantee HQ. |
| `AddAsQuickSynth` | A list creation/editor preference; verify resulting entry options rather than relying on the label alone. |
| `Repair`, `RepairPercent` | List-specific repair behavior; separate from global Endurance repair options. |
| `Materia` | Spiritbond materia extraction. This is not materia melding or pentamelding. |
| `TidyAfter` | A separate post-list behavior; do not assume that it distributes outputs. |

Recipe processing can advance past locked secret recipe books, inadequate
materials or low level. Those skips may leave a cleanly ended list with missing
outputs. Check logs and compare expected inventory gains, rather than retrying
the whole batch merely because the index returned to zero.

## Job, solver and consumables

Before the first craft, verify the recipe's job, usable gearset, equipped item
requirements, book unlock, relevant stats and effective solver. The list can
queue job/equipment changes; possessing materials does not establish readiness.
A solver configured on another character is a starting point, not evidence that
the current character can meet the quality target.

`RecipeConfig` resolves temporary overrides first, then per-recipe values, then
`DefaultConsumables` for a zero/default setting. One/disabled is distinct from
zero/inherit. HQ flags also follow that precedence. Inspect effective values;
serialized display strings with a quantity are not fresh inventory observations.

Provision required food and potions by their actual buff duration and observed
craft time, with margin for travel or retries. They are not normally one item
per craft. If the plan depends on HQ food/potions, NQ inventory does not satisfy
that requirement. `AbortIfNoFoodPot` changes what happens when consumables run
out; silently continuing without them can invalidate a planned solver outcome.
Do not turn that guard off just to make a queue advance.

Validate one real craft before extending a new setup: success, HQ/NQ or
collectability as applicable, material consumption and elapsed time. Trial or
simulation results are useful diagnostics but do not establish live bag gains.
If quality is wrong, pause and check effective stats, solver, recipe target,
consumables and initial quality before spending the rest of the materials.

A single HQ result below maximum quality is probabilistic evidence. Inspect the
finished quality as well as the bag result before calling a solver reliable.
A fixed Raphael macro can lose quality when Excellent is spent on a buff and
the following touch lands on Poor. Standard solver selection alone is not proof
that the current stats can reach maximum quality either.

In the pinned 4.0.5.27 source, Raphael has one solver flavour. Reliability uses
both global `AllowEnsureReliability` and `EnsureReliability`, excludes expert
recipes, changes the cache key, and adds CLI `--adversarial`. Changing solver
selection does not enable it. There is no per-recipe temporary reliability IPC.
The UI warns about heavy CPU/RAM use; verify a newly generated solution and keep
a finite generation deadline because failed generation can be retried at
`WaitStart`. See pinned [Raphael source](https://github.com/PunishXIV/Artisan/blob/071c58f48c056d7ee4b22cd9bfc96d9e645ff8a2/Artisan/CraftingLogic/Solvers/RaphaelSolver.cs).

Keep the requested quality contract explicit. Reconciled NQ intermediate
materials may still be usable when the downstream recipe permits them, but
must remain separate from HQ inventory. Do not silently count them toward an
HQ-only output target, discard them, or replay completed crafts to repair a
counter. A resumed batch needs the preserved index and reconciled quality
baselines; finished sale stock retains its own quality requirement.

## Observe and recover

Record a starting HQ/NQ count, expected delta, list/recipe identity and start
time. During production, monitor output gains, remaining materials, bag slots,
condition and pause/stop state. Keep an elapsed-time or no-progress deadline.
After a disconnect, reload or uncertain start, reread those facts before issuing
another action; a transport timeout does not mean no crafts occurred.

Common diagnoses:

| Observation | Next check |
|---|---|
| List ends much sooner than expected | Skips, missing ingredients, recipe book or level, then HQ/NQ inventory delta. |
| Paused list reports busy forever | Expected `Processing` semantics; use the settlement checks in [IPC](ipc.md). |
| Stops with food or potion in bags | Correct item ID, HQ requirement, inherited/temporary settings and buff check. |
| Stops at repair threshold despite dark matter | Actual repair job/level for every worn piece; see [repairs](repairs.md). |
| Jobs change repeatedly or materials move unexpectedly | Competing ICE, gathering, script or list owner. Stop the owned workflow before handing over control. |
| Batch has inputs but skips anyway | Full recipe including clusters, current bags rather than cached remote stock, required item and book. |

A supervisor can choose the next bounded batch after reconciliation. Merely
saving a second Artisan list does not arrange an automatic transition to it.
