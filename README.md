# 🛠️ JyuuTech Datapacks

A datapack designed to make nearly **every item renewable or farmable** in **Survival Mode**, while somewhat preserving game balance with a minimal performance impact.

> This branch is for **Minecraft 26.4**. See **Compatibility** below for older versions.

## 📦 Included Datapack

| Datapack              | Description                                                                                                                                   |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **`renewables_base`** | Adds recipes, mob drops, mob spawns, villager gifts, and a wandering trader offer to make formerly non-renewable items renewable in survival. |

`renewables_base` replaces `some_renewable_resources`, `discs_pattern_crafting`, and `lightning_conversion` from older versions.

---

## 🧰 Installation

1. Download this branch (**Code → Download ZIP**) and extract it.
2. Place the `renewables_base` folder in your world save under:
   `/.minecraft/saves/YourWorld/datapacks/`
3. Open the world. If it was already open, close and reopen it.
   (`/reload` is not enough, because trades and structure spawns only load when the world starts)

---

## ⚙️ Compatibility

* ✅ Minecraft Java Edition: 26.4 and 26.4.1
* ❌ Does not load on 26.3 or older. For older versions, use the [`1.21.11`](https://github.com/notJyuu/datapacks/tree/1.21.11) or [`main`](https://github.com/notJyuu/datapacks/tree/main) branch
* ❌ May not work for modded environments that change vanilla gameplay interactions
* ⚠️ May conflict with other datapacks that modify villager gifts, loot tables, or the bastion remnant and ocean monument structures

---

## 📜 Feature Overview

### 🧱 Blocks & Items

* **Spore Blossoms** – May appear in wandering trader offers (3 Emeralds each, about a 6% chance per trader)
* **Tall Grass & Large Ferns** – Can be collected via shears from the bottom block
* **Dead Bushes** – Smelt from tall flowers (Peony, Lilac, Rose Bush)
* **Suspicious Blocks** – 1 Suspicious Sand/Gravel + 1 Sand/Gravel + 1 Brick → 2 Suspicious Sand/Gravel
  (Initial source: bubble columns or cobweb delay)
* **Raw Ores** – 2 Ingots + 1 Flint → 2 Raw Ore (Copper, Iron, Gold)
* **Ore Blocks** – Craftable with Stone, or with Deepslate for the deepslate variants
  * Coal, Iron, Gold, Diamond, Emerald: 4 Coal/Raw Ore/Gems + 5 Stone
  * Lapis, Redstone: 4 Lapis/Redstone Blocks + 5 Stone
  * Copper: 2 Raw Copper + 2 Blocks of Raw Copper + 5 Stone
  * Nether Gold, Nether Quartz: 4 Raw Gold/Quartz + 5 Netherrack
* **Deepslate** – Smelt from smooth stone
* **General Blocks**
  * Tuff: 2 Andesite + 2 Cobbled Deepslate → 4 Tuff
  * Calcite: 2 Dripstone Blocks + 2 Quartz → 4 Calcite
  * Cinnabar: 2 Redstone Blocks + 2 Sulfur → 4 Cinnabar
  * Netherrack: 2 Nether Wart Blocks + 2 Deepslate → 4 Netherrack
  * Gilded Blackstone: 1 Blackstone + 8 Gold Nuggets
  * Chiseled Soulshale: 1 Sculk Catalyst + 8 Soul Sand → 8 Chiseled Soulshale
* **Budding Amethyst** – Blast an Amethyst Block (takes over 8 minutes)
* **Horse Armor** – Craftable (Copper, Iron, Gold, Diamond) using 6 ingots/gems + 1 Saddle
* **Nautilus Armor** – Craftable (Copper, Iron, Gold, Diamond) using 8 ingots/gems + 1 Nautilus Shell
* **Echo Shards** – 1 Sculk Catalyst + 8 Amethyst Shards → 8 Echo Shards
* **Disc Fragments** – 9 from a Music Disc "5"
* **Heart of the Sea** – 1 Nether Star + 4 Buckets of Fish (Cod, Salmon, Tropical, Pufferfish)
* **Heavy Core** – Blast a Netherite Block (takes over 16 minutes)
* **Enchanted Golden Apple** – Crafted from Golden Apple + 4 Gold Blocks + 4 Diamond Blocks
  *(Endgame content; encourages automated wither & gold farming)*

### 🎁 Hero of the Village Gifts

* **Librarians** – May gift enchanted books, including rare ones like *Swift Sneak* & *Wind Burst*
* **Masons** – May gift pottery sherds, based on the biome they are in

| Biome                                                                             | Sherds                                               |
| --------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Desert                                                                            | Archer, Arms Up, Brewer, Miner, Prize, Skull         |
| Warm Ocean                                                                        | Angler, Shelter, Snort                               |
| Cold Ocean, Deep Cold Ocean                                                       | Blade, Explorer, Mourner, Plenty                     |
| Jungle, Taiga, Snowy Taiga, Old Growth Birch Forest, Old Growth Pine/Spruce Taiga | Burn, Danger, Friend, Heart, Heartbreak, Howl, Sheaf |
| Any other biome                                                                   | Flow, Guster, Scrape                                 |

### 🐉 Mob Drops & Spawns

* **Piglin Brutes** – Rarely spawn in **Bastion Remnants**, with a 5% chance to drop **Ancient Debris** when killed by a player (up to 20% with Looting III)
* **Elder Guardians** – Rarely spawn in **Ocean Monuments**, making **Sponges** and the **Tide Armor Trim** renewable
* **Ender Dragon** – 50% chance for a **Dragon Head**, 10% for **Elytra**, and 10% for a **Dragon Egg**
* **Wither** – May drop **Diamonds** in addition to Nether Star (Looting increases the amount)
* **Husks** – May drop **Sand** on death (alternative to gravity duping, still available)

### 🏳️ Banner Patterns

* **Flow** – 1 Paper + 1 Nautilus Shell
* **Guster** – 1 Paper + 1 Wind Charge
* **Snout** – 1 Paper + 1 Piglin Head

The **Globe** recipe is disabled, since cartographers already sell it.

### 🎵 Music Discs (Craftable)

Each recipe is 8 of one item around 1 of another.

| Disc                           | Recipe                              | Vanilla source                            |
| ------------------------------ | ----------------------------------- | ----------------------------------------- |
| `music_disc_5`                 | 8 Flint + 1 Echo Shard              | Disc fragments                            |
| `music_disc_bounce`            | 8 Flint + 1 Sulfur                  | Mineshaft chests                          |
| `music_disc_creator`           | 8 Raw Copper + 1 Glowstone Dust     | Ominous vaults                            |
| `music_disc_creator_music_box` | 8 Copper Ingots + 1 Glowstone Dust  | Trial chamber pots                        |
| `music_disc_flurry`            | 8 Ice Balls + 1 Ice Crystal         | Igloo chests                              |
| `music_disc_otherside`         | 8 Flint + 1 Blue Orchid             | Dungeon, stronghold & ancient city chests |
| `music_disc_pigstep`           | 8 Nether Brick items + 1 Gold Ingot | Bastion chests                            |
| `music_disc_precipice`         | 8 Flint + 1 Raw Copper              | Vaults                                    |
| `music_disc_relic`             | 8 Brick items + 1 Diamond           | Brushing suspicious gravel                |

**Note:** Discs already obtainable through vanilla survival means were intentionally excluded from crafting recipes.

---

## 🧪 Known Issues

* These items need one found copy before you can make more:
  * **Smithing Templates** (except Tide) – duplicated with the vanilla recipe
  * **Abandoned Camp, Buried Ancient City, Buried Mineshaft, Buried Treasure, Desert Pyramid, and Warm Ocean Ruins Maps** – can be cloned, but every clone leads to the same place
  * **Suspicious Blocks**
* Suspicious blocks placed by players do **not** drop loot when brushed (vanilla behavior)
* Several items are technically renewable with 129+ players in the vanilla game through the use of vaults. The focus of this datapack is for everything to be possible in singleplayer.
