# Grid-Based 3D Architecture

The world operates on a strict 3D logic grid for pathfinding, building snapping, and save serialization, while visuals utilize dynamic mesh smoothing to maintain an organic, low-poly PS1 aesthetic.

## Logic vs Visuals
- **Canonical Scale:** 1 tile = 1 z-level of vertical height. Player height = 2 tiles (so 1 tile = 0.5x player height). A 2-tile piece is a full wall or door; a 1-tile piece is a half-wall, step, or low cover.
- **Procedural Clearance:** Underground carved areas compensate for the largest possible Bud in the roster (roughly 4x player size), ensuring main thoroughfares provide sufficient vertical and horizontal clearance.
- **Visual Smoothing:** When a block is mined, adjacent block vertices and normals are recalculated to create organic, sloped, low-poly facets, avoiding harsh cuboid holes while preserving the PS1 aesthetic.

## Trees as Block Nodes (Hytale-Style)
Trees are not single physics entities; they are composed of voxel block nodes (trunk and canopy). See [[The Armature]] for the Axe Mode interaction.
- **Base Chop:** Chopping the base trunk node, or the terrain node directly beneath the tree, causes the *entire* tree to instantly convert into loose materials that fall to the ground.
- **Mid-Trunk Chop:** Chopping a block higher up the trunk causes only the nodes above it to detach, convert to materials, and fall.
- **Tree Drops:** Trees drop only **Wood** and the specific **Seed** required for replanting. (Additional drops like sap or plant matter may be added later, but are not currently in the baseline.)

## Physics Objects and Loot Cleanup
When trees or terrain are broken, the resulting materials become RigidBody3D physics objects.
- **Loot Magnet:** The player and Hauling Buds possess a generous loot magnet radius. Felled materials automatically fly into their carrying inventory.
- **The 10-Minute Rule:** To preserve performance without punishing the player, loose items left on the ground outside of a designated Storage Zone persist for 10 real-time minutes. After 10 minutes, they vanish.

## Cave-Ins and Terrain Gravity
- **Natural Terrain:** Dirt, stone, and ore are voxel blocks that ignore gravity. Mining a cave underneath a forest does not cause cave-ins; the terrain floats.
- **Structural Gravity:** Player-built structures obey the 6-Tile Cantilever Rule and collapse into falling resources when unsupported. See [[Building and Structures]].