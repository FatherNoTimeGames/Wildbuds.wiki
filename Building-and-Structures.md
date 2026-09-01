# Building and Structures

Building in Wildbuds relies on a player-defined local grid, a dynamic piece-boundary territory, and partitioned management zones.

## Snapping and Anchors
- Placing an initial Foundation or Pillar creates a Build Anchor. Subsequent pieces snap to this local grid, allowing angled and diagonal structures independent of the world grid.
- Foundations are strictly for raising or lowering floor elevation and do not provide vertical structural support.

## Structural Integrity (Soft Support)
- **The 6-Tile Cantilever Rule:** Floor and Roof pieces can extend up to 6 tiles horizontally from a valid Wall or Pillar support piece. Since a standard floor/wall piece is 2 tiles long, this allows three full pieces of overhang, enabling wide, open-concept interiors without pillar clutter.
- **Vertical Drop-Line Requirement:** Players can place a Pillar at the edge of an existing roof to extend the grid, but cannot place additional Floor or Roof pieces from that new pillar until a continuous vertical stack of support pieces connects it to the ground or a foundation.
- **Collapse Mechanics:** Removing critical support instantly flags connected, unsupported pieces. Unsupported pieces collapse into physical falling resources (RigidBody3D) rather than entering a static ruined state. A 1-second anti-jank fallback pops resources out to the nearest empty adjacent coordinate if they become wedged in collision meshes.

## The Home Territory (Boundary Union System)
To eliminate the performance cost of calculating hundreds of overlapping radii every frame, the base area is defined by a dynamic union of piece boundaries that only recalculates on build or destroy events. See [[Grid-Based 3D Architecture]] for the voxel and Z-level rules.
- **The 50-Block Boundary:** Every valid building piece emits a boundary with a 50-block radius (a 100-block diameter footprint), large enough to comfortably fit a farm or orchard around a single piece.
- **Vertical Cylinder:** The boundary is a vertical cylinder (infinite on the Y-axis) rather than a sphere. A surface base automatically claims the sky above and all subterranean caves directly beneath it, so players can designate underground mining nodes without building pillars down shafts.
- **Dormancy Rule:** If a piece's boundary is fully overlapped by the combined boundaries of other pieces, it goes dormant and stops contributing to the calculation. Only boundary pieces with an unoverlapped sliver remain active. The Home Territory is the union of all active boundaries.
- **No Center Required:** The territory has no fixed center point; it is purely the union of active piece boundaries.
- **Merging and Splitting:** A new piece whose boundary does not overlap any existing territory starts a separate colony. A connecting piece whose boundary bridges two territories merges them into one. Deleting an active piece re-checks nearby dormant pieces (within 2x radius) and can split a colony back into two.
- **Performance:** All checks are local and only run when a piece is placed or deleted, so even a 100-piece house only calculates its outer perimeter.
- **Territory Rules:**
  - Wild Buds and enemy raids cannot spawn inside the Home Territory.
  - Trees inside the Home Territory behave exactly like trees in the wild: they convert to materials and fall as physics objects, automatically caught by the player's or Hauling Buds' loot magnet.
  - **Passive Wood:** Trees inside the Home Territory respawn naturally unless their ground block is altered (paved over, dug up, replaced) or covered by a designated zone (Farm, Orchard, Patrol).

## The Base Core and Management Bisectors
The **Base Core** is a dedicated management structure required to assign Buds, route storage, and enforce job boundaries.
- **Colony Merging:** If two Base Cores are built near each other, their physical territories merge into a single contiguous Colony Zone (sharing environmental rules like spawn prevention and tree behavior).
- **The Management Bisector:** To prevent cross-base interference, a midpoint line (bisector) is drawn between the two Cores. For job routing and AI pathing, the territory is split at this line. Buds assigned to Core A will not travel to job zones on Core B's side of the line.
- **Unified Management:** If the player wants Buds from one side to work on the other, they delete one Base Core. The bisector vanishes and the remaining Core's boundaries absorb the orphaned pieces into a single managed territory.
- **Bud Caps:** This system naturally supports a cap on how many Buds can be assigned to a single Base Core. To manage a massive, sprawling colony, the player builds multiple Cores and manages them across the bisectors.

## Work Zones and Job Boundaries
- **Zone Binding:** Job zones (Mining, Logging, Orchards) can *only* be painted inside an active Home Territory.
- **Bud Boundaries:** A Bud assigned to a specific Base Core will *only* travel to job zones within that Core's side of the Management Bisector. It will never cross into another Colony to fulfill a job, preventing cross-base interference.
- **Subterranean Mining:** Players can designate Mining Zones on any Z-level (underground caves) as long as it falls within the Home Territory's vertical cylinder. Buds path down player-built stairs or ramps to reach the nodes.
- **Gathering (Designated Zones):** Mining, Logging, and Orchards use designated zones (RimWorld/Necesse style). Buds with the correct job priority travel to the zone to do the work. There are no material-gathering workstations.
  - *Orchard Zones:* Planting Buds plant the designated tree seed (no Watering Bud required). Once fully grown, Logging Buds automatically chop the base node to trigger the full-tree break.
- **Processing (Physical Workstations):** Smelters, Anvils, Looms, and Incubators require physical workstations because they convert Material A into Material B at a specific coordinate. See [[Base Management and Operations]].