# Map Generation and Biomes

The world of Wildbuds is a massive, procedurally generated, seamless map defined by a central cataclysm and a radiating environmental hazard. The sheer scale of the map requires dedicated expedition planning, mounts, and ships to traverse.

## Map Topology and Structure
- **Toroidal Wrap-Around:** The map uses seamless tiling with a wrap-around topology. Crossing the right edge places the player on the left edge; crossing the top appears on the bottom.
- **The Impact Site:** The Asteroid Impact Site is statically placed at the exact center of every generated map. The center crater is the source of all Bloom contamination and remains permanently at Core saturation.

## The Base Biomes (The Canvas)
The world generator first creates a varied, natural landscape. 
- **Temperate Forest:** Rolling hills, mixed woodlands, dappled light. (Common starting area).
- **Arid Badlands:** Red rock canyons, sparse vegetation, high visibility, towering mesas.
- **Boreal Taiga:** Snowy pine forests, frozen lakes, deep snowdrifts.
- **Tropical Jungle:** Dense canopy, massive verticality, high humidity.
- **Coastal Wetlands:** Shallow water, mangroves, mudflats, reeds.
- **Alpine Steppe:** High elevation, windswept grass, rocky outcroppings, sheer cliffs.
- **Oceans:** Deep water Z-levels, coral reefs, and underwater cave networks.

## The Bloom Overlay Matrix
Outside of the absolute Core crater, the Bloom is *not* its own biome. It is an adaptive, extraterrestrial terraformer that overlays and modifies the base biomes.
- **The Prismatic Spore-Filter (Lighting):** The Bloom in the air does not block out sunlight; it modifies it. Airborne spores act as a volumetric prism, casting vibrant magenta, cyan, and gold god-rays. Flat, open areas in saturated zones remain brightly lit, but the light feels iridescent and alien. Gloom only occurs in dense biomes (like Jungles) where the mutated canopy physically weaves together to block the sky.
- **Fringe Overlay (Early Invasion):** The biome retains its natural beauty but introduces alien flora. Bioluminescent moss creeps up tree bark, and faint, glowing pollen drifts in bright sunbeams. 
- **Heavy Overlay (Deep Mutation):** The Bloom fully integrates with the local flora. Trees calcify into crystalline resin structures; desert sand fuses into jagged, pastel-colored glass dunes; wetlands become highly conductive and glow with static arcs. 
- **Biome-Specific Tones:** The Bloom adapts to the environment. A Heavy Jungle feels claustrophobic, strobing, and terrifying (Horror). A Heavy Badland feels like a breathtaking, brightly-lit desert of singing glass (Beauty). 

## Extreme Biome Repellents
Certain extreme biomes naturally repel or alter the Bloom's spread, creating unique invasion rings:
- **Frozen Tundra:** The deep center is too cold for the Bloom to take root (Clean). The thawing edges form a Fringe Battleground ring where the Bloom actively invades.
- **Volcanic Caldera:** A massive, recently active volcano. The caldera's intense heat sterilizes the immediate peak (Clean but hazardous). The Bloom clusters heavily around the base and flanks, creating a Heavy saturation invasion ring.

## The Bloom Saturation Gradient
The Bloom spreads via a weighted flood-fill algorithm radiating from the Impact Site, creating four distinct saturation tiers: **Clean** -> **Fringe** -> **Heavy** -> **Core**.
- **Cost-Distance Spread:** Each step outward has a cost modifier based on terrain type, creating organic, asymmetrical saturation rings.
- **Waterways as Conduits:** Rivers and oceans act as highways for Bloom spread with low cost.
- **Mountains as Barriers:** High elevation acts as a filter. `Final Saturation = Base Distance Saturation - (Elevation Height x Bloom Resistance Multiplier)`. Mountain peaks near the Core can harbor end-game sanctuary cities.
- **Prevailing Winds:** A subtle global wind vector creates a directional bias, pushing the Fringe boundary further in one cardinal direction. (Strictly a world-generation modifier).

## Oceans and Water Systems
- **Heightmap Generation:** A 3D heightmap determines ocean vs land via a Sea Level Threshold. Oceans wrap seamlessly with the toroidal map.
- **Ocean Gameplay:** Water-type Buds traverse oceans freely. Non-water Buds require player-built bridges or ships. 
- **Ships and Traversal:** Ships serve as a dedicated traversal mechanic for crossing vast oceans and transporting Buds/resources. They are a core part of the exploration loop and are not strictly gated to the late-game.

## Settlements and Points of Interest
NPCs and settlements are static; their locations, inventories, and dialogue are baked during world generation based on saturation.
- **Towns (Safe Havens):** Generated exclusively in Clean zones, often nestled behind mountain barriers. 
- **Outposts (The Frontier):** Generated in early Fringe zones. Small, fortified scavenger camps.
- **Ruined Cities (Dungeons):** Generated in Fringe or Heavy zones. Abandoned human settlements overtaken by the Bloom. High-risk dungeons containing rare Grafts and stage 2 Buds.
- **Research Stations:** Neutral Researcher facilities holding Armature upgrade schematics.

## Spawning: Buds and Resources
- **Weighted Bud Spawns:** Spawns are evaluated using Base Biome + Bloom Saturation + Elevation. 
- **The 5 Dedicated Bloom Species:** Blastsnap, Riftclaw, Ash-Spire, Tunbear, and Astraloom naturally spawn in Heavy/Core zones.
- **Bloom-Touched (Shiny):** A flat 1/4000 spawn rate globally.
- **Resource Nodes:** Clean zones hold standard resources. Fringe/Heavy zones hold mutated variants (e.g., Glowing Copper, Mycelial Iron) guarded by high-level Buds.

## World Generation Variables
The player can customize the world via sliders and presets in the World Settings menu.
- **Land/Water:** Sea level, continent size, coastline complexity.
- **Terrain:** Mountain frequency, max elevation, valley depth.
- **Bloom:** Impact site location, spread rate, waterway multiplier, safe zone size.
- **Presets:** Balanced (Default), Archipelago, Pangea, Hardcore, and Creative.