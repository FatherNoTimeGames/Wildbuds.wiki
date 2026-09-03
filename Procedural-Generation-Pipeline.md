# Procedural Generation Pipeline

The world of Wildbuds is generated via a strict, 5-pass procedural pipeline. The generation is entirely camera-agnostic, operating on raw data layers independent of the rendering perspective to ensure performance and consistency.

## Pass 1: Base Terrain
- **Heightmap Generation:** The engine generates a 3D heightmap using layered Simplex or Perlin noise.
- **Sea Level Threshold:** A global threshold determines ocean vs. land. Everything below is water (with Z-level depth); everything above is land (with elevation for mountains and valleys).
- **Base Biomes:** Temperature and Moisture noise maps are combined to paint the base biomes (Temperate Forest, Arid Badlands, Boreal Taiga, Tropical Jungle, Coastal Wetlands, Alpine Steppe).
- **Hydrology and Water Physics:** Mountain ranges, valleys, and river networks are carved into the terrain. Water operates on a Minecraft-style fluid dynamics system (source blocks, gravity, flowing). This allows players to physically dam, redirect, drain, and create rivers via terraforming.

## Pass 2: Bloom Overlay
- **The Impact Site:** The Asteroid Impact Site is statically placed at the exact center of the map.
- **Cost-Distance Flood-Fill:** The Bloom spreads outward from the center via a weighted flood-fill algorithm.
- **Natural Modifiers:** The spread applies cost modifiers based on terrain:
  - *Waterways:* Act as low-cost conduits, carrying Heavy saturation far downstream.
  - *Mountains:* Act as high-cost filters. The Elevation Gradient Formula reduces saturation at higher altitudes.
  - *Prevailing Winds:* A global wind vector pushes the Fringe boundary in one cardinal direction.
- **Baked Saturation:** Bloom saturation is permanently baked into the terrain during world generation. It is an immutable environmental layer; player terraforming (such as damming a river) alters the physical water flow but does not change the underlying Bloom saturation of the area.

## Pass 3: Biome x Saturation Matrix (The Overlay)
- **The Overlay Matrix:** The engine combines the base biome with the Bloom saturation. Outside of the absolute Core crater, the Bloom does not replace biomes; it overlays and modifies them (e.g., a Clean Temperate Forest vs. a Heavy, bioluminescent, crystalline Temperate Forest).
- **Extreme Biome Repellents:** The engine places the Frozen Tundra and Volcanic Caldera extreme biomes, calculating their unique "invasion rings" where the Bloom clusters at the thawing edges or volcanic base.

## Pass 4: Content Placement
- **Settlements:** Towns are placed in Clean zones (often behind mountains). Outposts are placed in early Fringe zones. Ruined Cities (dungeons) are placed in Fringe/Heavy zones.
- **Research Stations:** Placed according to saturation progression to gate Armature upgrades.
- **Bud Populations:** Spawns are evaluated using weighted tables (Base Biome + Bloom Saturation + Elevation).
- **The 5 Dedicated Bloom Species:** Blastsnap, Riftclaw, Ash-Spire, Tunbear, and Astraloom are explicitly scattered in Heavy/Core zones.
- **Bloom-Touched (Shiny):** The engine applies a flat 1/4000 spawn rate globally, independent of biome or saturation.
- **Resource Nodes:** Distributed based on saturation tier (Standard in Clean, mutated variants in Fringe, highly concentrated/rare in Heavy/Core).

## Pass 5: Finalization and Caves
- **Cave Generation (Minecraft-Style):** Caves are fully integrated into the world (not instanced). They cover roughly 1/5 of the surface area, centralized under geologically appropriate biomes, forming 1-3 large interconnected networks per region.
- **Underground Micro-Climates:** Cave environments and Bloom penetration are influenced by the surface terrain above them. Dense rock acts as a barrier, while dirt and water allow the Bloom to seep deeper.
- **Fungal Bloom Caves:** Because sunlight does not reach the depths, Bloom-infested underground areas manifest as bioluminescent, fungal-heavy micro-climates.
- **Underground Hydrology:** The fluid physics system naturally carves and fills underground rivers and subterranean lakes.
- **NavMesh Baking:** The engine bakes the Navigation Mesh for Bud pathing, explicitly carving larger corridors for massive Buds and applying the Size Stat clearance rules.
- **Procedural Clearance:** Underground carved areas compensate for the largest possible Bud in the roster, ensuring main thoroughfares provide sufficient vertical and horizontal clearance.
- **Visual Smoothing:** Adjacent block vertices and normals are recalculated to create organic, sloped, low-poly facets, avoiding harsh cuboid holes while preserving the PS1 aesthetic.
- **LODs and Impostors:** Terrain Level of Detail and impostors are generated for the far horizon to support the third-person draw distance.
- **Seed Sharing:** The world seed and all generation parameters are saved. The UI includes a prominent "Copy Seed" feature to easily share world generation strings with other players.