# Materials and the Crafting Economy

Every progression path in Wildbuds flows through a deliberately consolidated material set. There is no tech tree: the economy runs on the discovery mechanic, zone-tiered sourcing, and crafting chains that teach themselves as you produce.

## The Core Material Set
- **Six cores:** Wood, Stone, Hide, Metal, Herbs, and Bloom Resin.
- **No fiber drops:** Fiber is never harvested from the world. It is produced by a shaving/conversion recipe that costs Wood.
- **Metals:** The Metal category contains typed metals (Copper, Iron, and later zone metals). Ores smelt into ingots; ingots are the crafting currency of metalwork.
- **Zone-tiered variants:** Fringe zones mix standard resources with early mutated variants (e.g., Glowing Copper). Heavy/Core zones hold concentrated rares (e.g., Mycelial Iron, Core Shards), guarded by high-level Buds and requiring resistance gear to mine safely.
- **Bloom-touched materials:** Rare ingredients found in saturated zones (foraging, rare nodes, ecological drops). They are used exclusively as variant-schematic ingredients, never as structural base components.
- **Bloom Resin:** The universal sink material, harvested from crystallized Bloom-matter nodes using the [[The Armature|Armature]]. Crafts all four Capture Crystal tiers and fuels the Trait Workbench. See [[Capture System]] and [[Bud Traits]].

## The Discovery Mechanic
- **Pickup discovery:** Picking up any new material for the first time registers it in the Armature database and teaches the baseline recipes that use it. The Armature is the encyclopedia for all discovered crafting knowledge. See [[The Armature]].
- **Smelt-chain discovery (Valheim-style):** Finding an ore teaches its ingot recipe. Smelting that ingot for the first time unlocks every recipe that uses it. Amalgam recipes unlock once *all* of their component ingots have been smelted at least once — so copper alone teaches only pure-copper recipes, while the first iron smelt reveals the copper+iron amalgam.
- **Scan-chain discovery:** Scanning a wild Bud registers its drop table in the Budpedia, and all crafting schematics dependent on those drops are discovered immediately — no kill or capture required. See [[Capture System]].
- **Variant discovery:** Variant schematics unlock when any one of their required materials is found (typically the Bloom-touched ingredient).
- **Graft discovery:** Grafts register their pattern on first pickup, unlocking workbench crafting; duplicates serve as socket fuel or salvage. See [[Gear, Weapons, and Grafts]].

## Crafting Infrastructure
- **Smelter:** Ore in, ingots out. Nothing else.
- **Forge:** Amalgams and metal gear are crafted here.
- **Station roster:** Smelter, Forge, Loom, Cooking station, Incubator, Breeding Station, Clinic, Conditioning Facility, Trait Workbench, Wardrobe, Ranch, and utility stations (Furnace, Pump, Generator).
- **Workstation rules:** One-worker-at-a-time with Necesse-style crafting queues; no shared assembly lines. See [[Base Management and Operations]].
- **Cooperative Throughput:** `Job Level x (Bud Stat + Player Stat) x (1 + Bud Util) x (1 + Player Util)`.
- **Terraforming Economy:** Mining a terrain block yields its material; raising terrain consumes one unit of the matching material per block. Digging and filling are economically linked. See [[The Armature]].
- **Comfort Furniture:** Cosmetic structures (chairs, rugs, lighting, statues) are crafted from materials and generate Comfort, scaling the Bud cap and Colony Threat. See [[Base Management and Operations]].

## Amalgams and Variants
- **Amalgams:** Combinations of base materials — classically two metals fused into a stronger one, but not exclusive to metals. Amalgam tiers map 1:1 to gear tiers (Tier 1-4). Higher-tier components are sourced from saturated zones but are thematically clean (not Bloom-touched). Crafted at the Forge.
- **Base versions:** Gear crafted purely from amalgams carries full raw stats and no elemental properties.
- **Variants as standalone schematics:** Variants are separate recipes (like standard arrows vs. fire arrows), not modifiers applied to a base craft. Each variant type requires its specific Bloom-touched material as an ingredient.
- **Variant loadout:** A gear piece may carry one variant modifier or several, per schematic design; variant types always require their specific materials.
- **Variant trade-off:** Variants carry slightly weaker base stats in exchange for an elemental bonus or effect (weapons), or an elemental bonus/effect **or innate Bloom resistance** (armor and shields). See [[Gear, Weapons, and Grafts]].

## Bud-Derived Materials and The Ranch
- **Drop tables:** Every species has a drop table (materials, meats, eggs). Scanning registers it in the Budpedia details UI (passive scanner overlay display TBD pending UI window sizing).
- **Killing yields drops; capturing yields none.** Capture grants no materials, keeping the anti-mass-catching philosophy intact.
- **The Ranch:** Any Bud can be assigned to a Ranch, where it passively produces the items on its drop table over time. **Assigning a Bud to a Ranch occupies it** (similar to Patrol/Defense); it cannot perform other base jobs while ranching. There is no dedicated ranching job; assignment is per-Bud.
- **Safe consumption:** Bud meats, eggs, and byproducts are safe to eat; cooking denatures the viral agent. See [[Bloom Saturation and Sickness]].
- **No breeding byproducts:** Breeding generates no secondary materials. It is an optimization option, never an economic gate.

## Faucets and Sinks
- **Faucets:** Resource nodes, terrain mining, Bud kills, Ranch production, foraging, and faction vendors.
- **Sinks:** Gear/amalgam/variant crafting, Capture Crystals, Graft crafting, terraforming fill, Comfort furniture, and Trait Workbench costs.

## Carry Weight
- [[Vitality|Base Stats]] governs carry capacity (player inventory encumbrance and Bud hauling capacity per trip).
- Every item type carries a defined weight value, set within category norms: a shield weighs more than gloves, a tower shield more than a buckler, ore more than herbs.