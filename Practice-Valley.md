# Practice Valley

A beginner-friendly 128x128 Folktails map, generated entirely from `maptools/practice_valley_generator.py`. It exists to make the first few cycles about learning the game rather than fighting the terrain.

![Practice Valley thumbnail](images/practice-valley.jpg)

## Design targets

Every one of these is asserted by the validator, so the map cannot drift away from them silently.

- **The valley slopes north to south, so the river actually flows.** The datum runs from 12 in the north to 6 in the south, about one step every 21 tiles, with the riverbed at 10 near the sources and 4 at the outlet.
- **A braided network of tributaries** keeps about two thirds of the land inside irrigation range. A single straight river would irrigate a band about 20 tiles wide and nothing else.
- **A large clear, level building zone around spawn**, at least 28x28 tiles. Currently 32x32.
- **The supply depot is pushed clear of that zone**, between 12 and 40 tiles away, on its own levelled yard with a clear perimeter around every cache.
- **Two reservoirs** that together hold at least 900 blocks of water when the sources shut off during drought. The reservoir floor sits 3 below the inlet sill so the water stays trapped.
- **A natural choke point downstream** makes a cheap first dam.
- **Every bank is a single step**, so beavers reach water without any construction.
- **Resources within reach of spawn**: berries, trees, and scrap ruins are all checked for proximity.

## Starting supplies

The map cannot change a faction's starting goods. The only map-level lever is the `Reserve*` caches, which are placed finished and cost the player nothing. Practice Valley ships with:

| Good | Amount |
|---|---|
| Water | 1800 |
| Berries | 800 |
| Log | 640 |
| Plank | 640 |
| Dirt | 320 |
| ScrapMetal | 320 |
| Gear | 200 |

Capacity is hard-capped per building, so more goods means more caches, not bigger numbers: ReserveWarehouse holds 200 box goods, ReserveTank 300 liquid, ReservePile 160 pileable. To change the stock, edit the `RESERVES` table in the generator. The depot pads are claimed before trees and ruins are scattered, so raising the counts consumes more pads from the same grid and the script asserts if it runs out.

## Numbers

| Measure | Value |
|---|---|
| Map size | 128 x 128 |
| Water tiles | about 4,200 |
| Arable land | 67% of land (version 2 of the map was 25%) |
| Dry high ground kept for building | 33% of land |
| Trees | 520 Pine, 420 Birch, 340 Oak |
| Blueberry bushes | 240 |
| Scrap ruins | 80 |
| Water sources | 20 |

## Install

Copy `maps/Practice Valley.timber` into your Timberborn maps folder. The map's name key is left empty on purpose, so the in-game list shows the file name.

## Regenerate

```sh
python3 maptools/practice_valley_generator.py "maps/Practice Valley.timber"
python3 maptools/validate_map.py "maps/Practice Valley.timber"
```

The rules the generator follows, and the traps it had to avoid, are on [Map Design Rules](Map-Design-Rules).
