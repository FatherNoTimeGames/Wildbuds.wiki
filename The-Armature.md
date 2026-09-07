# The Armature

The Armature is the player's single, multi-purpose survival tool, replacing the axe, mining pick, and watering implement. It is a tool, a launcher, and a base-building interface — never a weapon.

## Overview and Form Factor
- **Acquisition:** Found in the farmhouse during the opening sequence; already clamped to the player's wrist when full control begins.
- **Form Factor:** Dormant, it resembles a heavy, geometric handled device. When activated it clamps over the wrist as a bracer and physically transforms between modes.
- **UI, Projector & Budpedia:** The UI and building projector are emitted from a screen on the top side of the bracer. This UI also integrates with the player's helmet/goggles to provide the passive **Budpedia Scanning** overlay, displaying wild Bud Stock and Traits at a glance once a species is registered.
- **Equip Load:** The Armature has zero weight. It is treated as part of the player's body and does not count toward the player's Equip Load or Weight Class thresholds.

## Modes and Automatic Switching
The Armature automatically switches modes based on the crosshair target. There is no manual toggle required.
- **Axe Mode:** Triggered automatically when aiming at trees. Trees are composed of voxel block nodes (trunk and canopy) rather than single physics entities. 
  - **Base Chop:** Chopping the base trunk node, or the terrain node directly beneath the tree, causes the *entire* tree to instantly convert into loose materials (logs, leaves, saplings) that fall to the ground as physics objects.
  - **Mid-Trunk Chop:** Chopping a block higher up the trunk causes only the nodes above it to detach, convert to materials, and fall.
  - **Loot Magnet:** Felled tree materials are automatically caught by the player's or Hauling Buds' loot magnet, preventing base clutter regardless of where the tree is chopped.
- **Pick Mode:** Triggered automatically when aiming at terrain, dirt, or resource nodes. Default action mines a single block. Holding the secondary input expands to an area-of-effect radius brush. A contextual secondary action on soil or crops waters them.
- **Hammer Mode:** Specific to crafting at a workbench. The Armature transforms visually during crafting animations.
- **Projector Mode:** Specific to building. Building placement is instant. The Armature emits a short-range beam of light toward the cursor, projecting a holographic ghost of the building piece. In build mode (flying camera), the beam range stays fixed and placement remains tethered to the player's position.
- **Capture Mode:** Loads and launches Capture Crystals. See [[Capture System]] for the full sequence.

## Terraforming and Material Economy
- Mining a terrain block yields its material. Raising terrain consumes one unit of the matching material per block raised. Digging and filling are economically linked.
- The area-of-effect brush radius applies to terrain blocks. Trees remain single-target to preserve the deliberate, block-by-block timber scatter.

## Combat, Threat, and Synergy
- **Not a Weapon:** The Armature deals fixed, low damage against Buds and humans that never increases with upgrades. It has no weapon skills and cannot apply elemental Primer states. - It functions only as an early-game fallback until the player crafts or finds a real weapon. It accepts no Combat Grafts and has no weapon skills.
- **Baseline Threat:** Swinging the Armature at an enemy generates a small amount of baseline Threat (slightly higher than a level 1-5 Bud's basic attack) so enemies do not completely ignore the player, but it cannot generate the high Threat required to tank.

## Armature Grafts
The Armature does not accept standard Combat or Resource Grafts. Instead, it accepts a specific sub-category of roughly 10 **Armature Grafts** (slotted at workstations).
- **Utility Focused:** These Grafts provide negligible or zero combat application. They are strictly for gathering, scanning, and terraforming utility (e.g., increasing AOE brush radius, or granting the "Chain Lightning" x-ray scan to mark rare nodes).
- **Strict Targeting:** Armature Grafts only trigger when the player is targeting a valid mining/terrain node. If the crosshair is hovering over a tree, Bud, NPC, structure, or empty air, the Graft effect will not trigger.

## Progression (Research Stations)
- The Armature has no tech tree or talent tree. It is upgraded physically at Research Stations.
- Three upgrade tiers exist beyond the baseline. The schematics are held by the Head Researchers at the Fringe, Heavy, and Core Research Stations.
- **Diplomatic Route:** Complete Researcher quests or objectives to receive the schematic.
- **Murderous Route:** Kill the Researcher, loot the schematic, and apply it yourself. Progression is never locked.
- Each Research Station upgrade grants: one additional Graft slot (up to 4 total in the endgame), one increase to the maximum terraforming radius, and a base work-speed multiplier increase.
- Base work tick rate scales with [[Utility|Base Stats]]. Node damage scales with [[Strength|Base Stats]].

## Discovery Encyclopedia
- The Armature acts as the encyclopedia and database for the discovery-based crafting progression, displaying and driving recipe discovery as the player picks up new materials. See [[Base Management and Operations]].