# Mechanics Notes

Observations from instrumenting a real 600-day Folktails colony, cycle 31, about 660 beavers across two districts, on game version 1.1.2.4. Numbers come from the save file and from live game memory, not from guides. Where the official wiki is the source it is named.

## Building geometry

Every building declares a `BlockObjectSpec` with a footprint `Size` and an **entrance offset**. The entrance is the tile a beaver must stand on, and for most buildings it sits outside the footprint.

| Building | Size (x,y,z) | Entrance offset | Flippable |
|---|---|---|---|
| Lodge | 2 x 2 x 1 | **(+1, -1, 0)** | yes |
| Mini Lodge | 1 x 2 x 1 | (0, -1, 0) | no |
| Triple Lodge | 3 x 2 x 2 | (+1, -1, +1) | no |
| Medium Warehouse | 3 x 2 x 1 | (+1, -1, 0) | no |
| Path | 1 x 1 x 1 | none | no |
| Platform | 1 x 1 x 1 | none | no |
| Double / Triple Platform | 1 x 1 x 2 / x3 | none | no |
| Spiral Stairs | 1 x 1 x 2 | none | yes |

"Next to a path" is not the requirement. One specific tile has to be walkable. For an unrotated Lodge whose origin is `(x,y,z)`, the doorstep is `(x+1, y-1, z)`. To put a Lodge's door onto an existing path tile `(px,py,pz)`, place its origin at `(px-1, py+1, pz)`.

Getting this wrong produces buildings that construct normally, look fine, and are never used, flagged only by a small red icon you have to notice yourself.

## Foundations and stacking

Read from the game's own enums. The wiki does not document this.

```
BlockStackable    None | BlockObject | UnfinishedGround
MatterBelow       Ground | GroundOrStackable | Air | Any | Stackable
BlockOccupations  None | All | Floor | Bottom | Top | Corners | Path | Middle
```

Every building's `BlockObjectSpec.Blocks` carries a `BlockSpec` per block with `MatterBelow` (what it needs underneath), `Stackable` (whether anything may be built on its top face), `Occupations`, `OccupyAllBelow` and `Underground`.

**Anything whose block is `Stackable = BlockObject` is a foundation.** Platforms are not special; they are simply cheap, 1x1, and stackable. A house, a warehouse or a workshop with a stackable top face works exactly as well. Building on existing rooftops is the correct way to densify a built-out core rather than hunting for empty ground.

A building placed above needs `MatterBelow` of `GroundOrStackable`, `Stackable` or `Any`. One requiring `Ground` will refuse to sit on a rooftop.

### Vertical building

- Platforms rest on solid ground, on other platforms, or on buildings that support stacking. **Deleting a support destroys everything above it.**
- Beavers cannot climb. Vertical access needs stairs or, for Iron Teeth, tubeways.
- **Spiral Stairs are 1x1 per level and stack directly on each other**: the cheapest vertical access by footprint, and the key to dense housing.
- Rule of thumb: one stair column per 8 to 10 tiles of floor per level.
- Sensible vertical zoning: gathering at ground level, workshops in the middle near power, housing and storage on top.
- **Build wide before tall.** Tall single-access towers create pathfinding bottlenecks that cost more than the space they save.

## Districts, labour and housing

The three numbers that govern a district:

1. **Adults versus filled jobs**: the idle pool.
2. **Desired versus assigned workers**: the unfilled demand.
3. **Free beds**: the hard cap on everything else.

The colony at cycle 31 showed the classic failure: one district with 174 jobs all filled and 62 adults with nothing to do, the neighbouring district 52 workers short with 13 buildings completely unstaffed.

**The trap:** migrating the idle beavers straight over makes them homeless, because both districts sat at 8 free beds. Homelessness costs wellbeing and eventually lives. Housing is the binding constraint, always. The working loop:

```
place housing  ->  ensure builders' huts are staffed and High priority
               ->  migrate only as many adults as there are free beds
               ->  repeat as lodges complete
```

Run that and the imbalance closes. In practice it moved about 52 beavers from idle to employed and took the second district from 326/378 staffed to 378/378.

**Builders are the hidden bottleneck.** Queued construction does nothing if the builders' huts are unstaffed, and in a labour-short district they will be, because they compete with everything else. Setting them to High priority is what makes the rest of the plan execute. Priority visibly works: a gear workshop at 0/1 picked up a worker right after a bump to High while its identical neighbour at Normal stayed empty.

### District boundaries and builder range

- A district extends from its District Center along **connected paths**, until it meets a District Crossing. Path networks of two districts may not touch.
- **Builders work up to 10 blocks from a path.** A site further than 10 blocks from connected path is never built, with no warning. The queue simply never moves.
- Workers do not cross District Crossings on their own. Moving them is a manual migration from the district center panel.
- District Crossings staff up to 10 haulers per side to move goods between districts.
- Since Update 6 paths may extend indefinitely. The colouring, green to red past about 70 blocks, is guidance about walking distance, not a hard limit.

## Wellbeing is the biggest lever in the game

Source: the official wiki at https://timberborn.wiki.gg/.

Wellbeing is not a comfort stat. It multiplies output:

| Wellbeing score | Work speed | Life expectancy | Movement |
|---|---|---|---|
| 5 to 6 | +20% | | +5% (from 2 to 4) |
| about 30 | mid-scale | mid-scale | mid-scale |
| 67 to 71 | **+260%** | **+120%** | +70% |

Growth speed for kits scales from +5% to +70%. Score 15 unlocks Iron Teeth for a Folktails player.

A colony sitting at single-digit wellbeing is leaving a multiple of its labour on the table. The instrumented colony's high score was 14, with adults averaging 5 to 6 satisfied needs, meaning most beavers worked at a fraction of their possible rate.

### Wellbeing points per need

| Need | Satisfied | Unsatisfied |
|---|---|---|
| Hunger | +1 | **-10** |
| Thirst | +1 | **-10** |
| Shelter | +1 | -3 |
| Sleep | +1 | -1 |
| Wet fur | +1 | |
| Contamination (ailment) | | **-10** |
| Injury (ailment) | | -2 |
| Chipped teeth / bee sting | | -1 |
| Social life (campfire, terrace, contemplation spot) | +1 to +5 | |
| Fun (lido, carousel, mud pit, exercise plaza) | +1 to +5 | |
| Aesthetics (shrub, lantern, statue, bell) | +1 to +2 | |
| **Awe (monuments)** | **+3 to +10** | |

**Monuments are the densest source of wellbeing in the game.** The colony already owned a Farmer Monument and a Brazier of Bonding, and 92 to 94% of its adults sat below 0.25 satisfaction on both. The buildings existed but their effect was not reaching the population. Fixing monument coverage is worth more than any number of new workshops.

The asymmetry on Hunger and Thirst is worth internalising: satisfied is worth +1, unsatisfied is -10. Food and water are not where you optimise for wellbeing; they are where you avoid catastrophe. Everything above subsistence comes from social, fun, aesthetics and awe.

## Power

| Generator | Output |
|---|---|
| Power Wheel (FT/IT) | 50 hp, scaling 35 to 85 with movement speed, 1 beaver |
| Large Power Wheel (IT) | 75 hp per beaver x 4, up to 510 hp |
| Water Wheel (FT) | **270 hp per m³/s of current** |
| Compact Water Wheel (IT) | 120 hp per m³/s |
| Large Water Wheel (IT) | 540 hp per m³/s |
| Wind Turbine (FT) | 150 hp peak, about 68 hp average |
| Large Wind Turbine (FT) | 300 hp peak, about 144 hp average, 1400 science |
| Steam Engine (IT) | 400 hp, burns logs |

Water wheels scale with **current**, not with being in water. A wheel in still water produces nothing. Shortage slows powered buildings rather than stopping them; a disconnected building stops entirely. Paused buildings, unstaffed buildings and buildings outside working hours draw no power at all.

Gravity batteries are rated 1500 and large gravity batteries 6000 in the bridge's spec table, for both factions.

## Weather and water

- Drought and badtide durations grow with cycle number. The recent history is a better planning input than any fixed number. The colony's last ten droughts ran 2 to 4 days.
- Water is stored per map column with a contamination fraction. Total volume, contaminated share and depth by elevation are all computable from a save.
- Badwater sources can be map-scripted to activate after N cycles. Check for sources with `CurrentStrength` at 0 but a nonzero `SpecifiedStrength`. They are armed, not dead.

## What the save does and does not store

`world.json` holds `Singletons` (map, water, weather, science, per-district sampling registries) and `Entities` (every object, as a component bag).

- Buildings do **not** store their district. The game derives it from path connectivity. You can recover it exactly for any staffed or inhabited building because citizens carry `Citizen.AssignedDistrict`. Everything else needs a nearest-centre approximation.
- Housing capacity is not in the save either, but it is derivable: group dwellers by home and take the maximum observed per template. That yields Lodge 3, Mini Lodge 1, Triple Lodge 9, which the wiki confirms.
- The game samples per-day statistics per district and settlement-wide: stock, capacity, production and consumption for all 40 goods, about 500 days of history. That is the fastest honest read on a colony. The [Save Bridge](Save-Bridge) is built on it.
