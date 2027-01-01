# Renewables Datapack

`renewables_base` is a datapack that makes non-renewable survival items renewable through recipes, mob drops, mob spawns, villager gifts, and trades.

## Compatibility

- Minecraft Java Edition 26.4 and 26.4.1
- Does not load on 26.3 or older. For older versions, use the [1.21.11](https://github.com/notJyuu/datapacks/tree/1.21.11) branch or the [archive-1.21](https://github.com/notJyuu/datapacks/tree/archive-1.21) branch (1.21 to 1.21.8).
- May conflict with datapacks that change villager gifts, loot tables, bastion remnants, or ocean monuments.

## Installation

1. Download this branch (Code > Download ZIP) and extract it.
2. Copy the `renewables_base` folder into `.minecraft/saves/<world>/datapacks/`.
3. Open the world, or close and reopen it if it is already open. `/reload` does not load trades or structure spawns.

## Recipes

### Blocks

| Result | Ingredients |
| --- | --- |
| 4 Tuff | 2 Andesite, 2 Cobbled Deepslate |
| 4 Calcite | 2 Dripstone Block, 2 Quartz |
| 4 Cinnabar | 2 Redstone Block, 2 Sulfur |
| 4 Netherrack | 2 Nether Wart Block, 2 Deepslate |
| 1 Gilded Blackstone | 1 Blackstone, 8 Gold Nugget |
| 8 Chiseled Soulshale | 8 Soul Sand, 1 Sculk Catalyst |
| 2 Suspicious Sand | 1 Suspicious Sand, 1 Sand, 1 Brick |
| 2 Suspicious Gravel | 1 Suspicious Gravel, 1 Gravel, 1 Brick |

### Smelting

| Result | Input | Method |
| --- | --- | --- |
| Deepslate | Smooth Stone | Furnace |
| Dead Bush | Lilac, Peony, or Rose Bush | Furnace |
| Budding Amethyst | Amethyst Block | Blast furnace, 8 min 20 s |
| Heavy Core | Netherite Block | Blast furnace, 16 min 40 s |

### Ores

Use Deepslate instead of Stone for the deepslate variants.

| Result | Ingredients |
| --- | --- |
| 2 Raw Iron, Gold, or Copper | 2 matching Ingot, 1 Flint |
| Coal Ore | 4 Coal, 5 Stone |
| Iron Ore | 4 Raw Iron, 5 Stone |
| Gold Ore | 4 Raw Gold, 5 Stone |
| Copper Ore | 2 Raw Copper, 2 Block of Raw Copper, 5 Stone |
| Diamond Ore | 4 Diamond, 5 Stone |
| Emerald Ore | 4 Emerald, 5 Stone |
| Lapis Ore | 4 Lapis Block, 5 Stone |
| Redstone Ore | 4 Redstone Block, 5 Stone |
| Nether Gold Ore | 4 Raw Gold, 5 Netherrack |
| Nether Quartz Ore | 4 Quartz, 5 Netherrack |

### Items

| Result | Ingredients |
| --- | --- |
| Horse Armor (Copper, Iron, Gold, Diamond) | 6 matching Ingot or Diamond, 1 Saddle |
| Nautilus Armor (Copper, Iron, Gold, Diamond) | 8 matching Ingot or Diamond, 1 Nautilus Shell |
| 8 Echo Shard | 8 Amethyst Shard, 1 Sculk Catalyst |
| 9 Disc Fragment | 1 Music Disc 5 |
| Heart of the Sea | 1 Nether Star, 1 each of Cod, Salmon, Tropical Fish, and Pufferfish Bucket |
| Enchanted Golden Apple | 1 Golden Apple, 4 Gold Block, 4 Diamond Block |
| Flow Banner Pattern | 1 Paper, 1 Nautilus Shell |
| Guster Banner Pattern | 1 Paper, 1 Wind Charge |
| Snout Banner Pattern | 1 Paper, 1 Piglin Head |

### Music Discs

| Disc | Ingredients |
| --- | --- |
| 5 | 8 Flint, 1 Echo Shard |
| Bounce | 8 Flint, 1 Sulfur |
| Creator | 8 Raw Copper, 1 Glowstone Dust |
| Creator (Music Box) | 8 Copper Ingot, 1 Glowstone Dust |
| Flurry | 8 Ice Ball, 1 Ice Crystal |
| Otherside | 8 Flint, 1 Blue Orchid |
| Pigstep | 8 Nether Brick (item), 1 Gold Ingot |
| Precipice | 8 Flint, 1 Raw Copper |
| Relic | 8 Brick (item), 1 Diamond |

## Drops

| Source | Drop |
| --- | --- |
| Ender Dragon | Dragon Head (50%), Elytra (10%), Dragon Egg (10%) |
| Wither | 0-1 Diamond, more with Looting |
| Piglin Brute | Ancient Debris (5%, up to 20% with Looting III), player kills only |
| Husk | 0-2 Sand, more with Looting |
| Tall Grass, Large Fern | Drops itself when the bottom half is sheared |

## Spawns

- Piglin Brutes rarely spawn in bastion remnants.
- Elder Guardians rarely spawn in ocean monuments. This makes Sponges and the Tide armor trim renewable.

## Trades and Gifts

- Wandering traders can sell a Spore Blossom for 3 Emeralds (about 6% of traders).
- Librarians can gift enchanted books, including Swift Sneak and Wind Burst.
- Masons can gift pottery sherds based on their biome:

| Biome | Sherds |
| --- | --- |
| Desert | Archer, Arms Up, Brewer, Miner, Prize, Skull |
| Warm Ocean | Angler, Shelter, Snort |
| Cold Ocean, Deep Cold Ocean | Blade, Explorer, Mourner, Plenty |
| Jungle, Taiga, Snowy Taiga, Old Growth Birch Forest, Old Growth Pine Taiga, Old Growth Spruce Taiga | Burn, Danger, Friend, Heart, Heartbreak, Howl, Sheaf |
| Any other | Flow, Guster, Scrape |

Gifts require the Hero of the Village effect.

## Limitations

These items need one found copy before more can be made:

- Smithing templates, except Tide. Duplicate them with the vanilla recipe.
- Abandoned Camp, Buried Ancient City, Buried Mineshaft, Buried Treasure, Desert Pyramid, and Warm Ocean Ruins maps. Cloned maps lead to the same location.
- Suspicious Sand and Suspicious Gravel. They drop as items after falling for 30 seconds, for example through cobwebs or in a bubble column.

Suspicious blocks placed by players give no loot when brushed.
