# The Bud Roster and Ecology

The creature ecosystem of Wildbuds is defined by strict anatomical rules, elemental typing, and a dynamic, stat-driven food web. There are exactly 25 Stage 1 species in the baseline game. Each species has a dedicated profile page with its full biology, breeding, [[trait|Bud Traits]], and evolution details.

## Core Anatomy and Typing
- **The 7 Elemental Types:** Neutral, Fire, Water, Electric, Grass, Ground, and Ice. Neutral is strictly reserved for Buds with no elemental manipulation.
- **Stage 1 Rules:** Every Stage 1 Bud has exactly *one* elemental type and exactly *two* [[job specializations|Job Specializations]].
- **Stage 2 Rules (Blooming):** Stage 2 evolutions are visibly larger, structurally different, and lean into a dominant job, gaining a *third* job specialization. Every species has exactly 3 Stage 2 paths (Job A focus, Job B focus, and a dedicated Combat focus). See [[Evolution (Blooming)]].
- **The Crafting Exception:** Crafting is reserved for Stage 2 evolutions only, with one specific Core exception: Astraloom.

## The 25 Species Roster

### Neutral (No Elemental Manipulation)
- [[Duskrags]] (Virginia Opossum) — Neutral — Harvesting, Doctoring
- [[Chitterfrond]] (Garden Dormouse) — Neutral — Scouting, Planting
- [[Splinterpeck]] (Pileated Woodpecker) — Neutral — Logging, Harvesting
- [[Astraloom]] (The Bloom's Child) — Neutral — Crafting, Planting — *Core Entity*

### Ground
- [[Tunnelgrub]] (Mole Cricket) — Ground — Mining, Hauling
- [[Tuskroot]] (Feral Pig) — Ground — Logging, Mining
- [[Riftclaw]] (Monitor Lizard) — Ground — Mining, Scouting — *Medium Saturation*

### Fire
- [[Scorchstrider]] (Sahara Silver Ant) — Fire — Heat Generation, Mining
- [[Blastwick]] (Bombardier Beetle) — Fire — Heat Generation, Mining
- [[Cinderbore]] (Horntail Wood Wasp) — Fire — Heat Generation, Logging
- [[Pyrekit]] (Black Kite) — Fire — Heat Generation, Scouting
- [[Blastsnap]] (Pistol Shrimp) — Fire — Mining, Heat Generation — *Medium Saturation*
- [[Ash-Spire]] (Rhinoceros) — Fire — Heat Generation, Logging — *Heavy Saturation*

### Water
- [[Puddlefin]] (Mudskipper) — Water — Water Generation, Harvesting
- [[Glowmaw]] (Anglerfish) — Water — Water Generation, Doctoring
- [[Wickleech]] (Medicinal Leech) — Water — Doctoring, Water Generation
- [[Riftgill]] (Axolotl) — Water — Doctoring, Water Generation

### Electric
- [[Murkprobe]] (Peters' Elephantnose Fish) — Electric — Scouting, Electricity Generation
- [[Voltquill]] (Short-Beaked Echidna) — Electric — Electricity Generation, Planting
- [[Tunbear]] (Tardigrade) — Electric — Electricity Generation, Hauling — *Heavy Saturation*

### Grass
- [[Cloverhoof]] (Draft Horse) — Grass — Hauling, Planting
- [[Crownfall]] (Moose) — Grass — Logging, Hauling
- [[Bramblewing]] (Fruit Bat) — Grass — Harvesting, Planting

### Ice
- [[Drudgeox]] (Musk Ox) — Ice — Hauling, Cooling
- [[Rimeplume]] (Snowy Owl) — Ice — Cooling, Scouting

## Wild Ecology and Simulation
- **The Dynamic Food Web:** Wild Bud interactions are not hardcoded predator/prey relationships. Instead, interactions are driven by rolled [[traits|Bud Traits]] and base combat stats.
- **Trait-Driven Behavior:** A Bud's wild behavior is dictated by its Temperament and Appetite traits (see [[Bud Traits]]). *Aggressive* Buds actively hunt nearby Buds; *Cannibal* Buds hunt their own species; *Wary* Buds flee from larger threats.
- **Stat-Driven Survival:** Whether a hunt or conflict succeeds is determined by the combat stats of the individuals involved. A small, high-[[Agility|Base Stats]] Chitterfrond can realistically survive and escape an encounter with a high-[[Strength|Base Stats]] Tunnelgrub.
- **Omnivorous Ecology:** All Buds are opportunistic omnivores. There is no biological distinction between "carnivores" and "herbivores"; they eat whatever their traits and stats allow them to successfully acquire.
- **Spawning and Saturation:** Wild spawn locations are evaluated using Base Biome + Bloom Saturation + Elevation. See [[Map Generation and Biomes]].
- **Population Floor:** The ecology simulation enforces a 5-10% population floor to prevent permanent extinction of any species in a given biome.
- **Inheritance:** Traits and Stock are passed down via breeding. See [[Breeding and Genetics]].