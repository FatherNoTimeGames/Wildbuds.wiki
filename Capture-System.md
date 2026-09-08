# Capture System

Capturing wild Buds is the primary method of expanding the player's roster. The system relies on reusable, environmentally harvested technology (Capture Crystals), a premium delivery system (the Armature), and a comprehensive scanning mechanic (the Budpedia).

## The Capture Crystal Economy
- **Reusable Tools:** Capture Crystals are permanent inventory items. They are never consumed on use and **never despawn** if dropped or missed. 
- **Success:** On a successful capture, the crystal reforms and magnetically snaps back into the Armature's loading slot.
- **Failure or Miss:** If the Bud breaks out, or if the player misses their shot, the crystal shatters into dormant shards and drops to the ground as a physical physics object. The player (or a Hauling Bud) must physically walk over and pick it up to reuse it.
- **Ammunition Persistence:** This rule also applies to arrows and other physical projectiles. Arrows stick in enemies and can be looted from corpses, or retrieved from the "captured loot" drop if the Bud is successfully caught.

## Crystal Tiers
Crystals are crafted from Bloom Resin and zone-specific mutated materials. Higher tiers are required to capture higher-level or Stage 2 Buds.
1. **Capture Crystal:** Basic tier, crafted from early-game Clean zone resin.
2. **Fringe Crystal:** Mid-tier, requires Fringe-specific mutated materials.
3. **Heavy Crystal:** High-tier, requires Heavy-zone materials.
4. **Core Crystal:** Endgame tier, required to capture Stage 2 apex predators or Core entities.

## The Budpedia and Scanning
Instead of mass-catching creatures to check their stats, players use a scanning mechanic to cherry-pick the best Buds in the wild.
- **The First Scan:** When encountering an unseen species, the player aims at the Bud (as if to throw a crystal) and presses an alternate input to **Scan** instead of catch. This registers the species to the Budpedia.
- **Passive HUD Scanning:** Once a species is registered, the player's helmet/goggles (or Armature UI) passively displays the wild Bud's **Stock values** and **Traits** at a glance when looking at them. 
- **The Budpedia:** Accessible via the Armature menu, the Budpedia is a comprehensive database. It includes lore, passive abilities, Pod Types (for breeding compatibility), elemental types, and drop tables.
- **Drop Table Registration:** Scanning a species registers its full drop table in the Budpedia details UI and immediately discovers all crafting schematics dependent on those drops — no kill or capture required. (Passive scanner overlay display of drop tables is TBD pending UI window sizing.)
- **No Capture Materials:** Capturing a Bud grants no materials; materials come from kills and Ranch production only. See [[Materials and the Crafting Economy]]. 
- **Researcher Incentives:** The neutral Researcher faction actively requests help with field research, offering high-tier rewards and schematics for reaching completion thresholds in the Budpedia. This incentivizes exploration and scanning over mass-catching.

## The Armature Capture Sequence
1. **Load:** The player loads a Capture Crystal into the front slot of the Armature.
2. **Aim:** The camera zooms in. A laser sight appears.
3. **Fire:** The player presses the fire button, launching the crystal.
4. **Impact:** The crystal makes contact, bounces slightly, and shatters. (If it misses, it drops to the ground here).
5. **Beam:** A beam of light shines from the shattered shards onto the Bud.
6. **Capture Check:** The Bud is mechanically captured based on probability. Visually, it struggles within the beam.
7. **Resolution:** 
   - *Success:* The Bud dissolves. The beam retracts, the crystal reforms, and snaps back to the Armature.
   - *Failure:* The Bud breaks free. The crystal shards drop to the ground as physical loot.
8. **Routing:** Captured Buds materialize on the player's belt (if party space is open) or route to Bud Storage.

## Capture Math and Synergy
Base capture chance is determined by the **Crystal Tier** and the **Target's remaining HP** (lower HP = higher chance). This base chance is then modified by player stats and combat synergy:
- **Utility Scaling:** The player's [[Utility|Base Stats]] stat provides a baseline "Capture Efficiency" multiplier, representing the player's attunement and focus.
- **Crowd Control (CC) Multiplier:** Hard CC states (Root, Frozen, Stunned/Paralyzed) provide a massive multiplier to capture chance by physically incapacitating the target. 
  - *Stacking CC:* Ice applies "Chilled" stacks that build into "Frozen". Electric applies "Shocked" stacks that build into "Stunned". Grass applies "Root".
- **Elemental Resonance (Weaknesses):** Applying a Bud's specific elemental weakness provides a large "Resonance Bonus" multiplier by disrupting its biology.
  - *Fire* is weak to **Wet/Soaked** (Water).
  - *Water* is weak to **Shocked** (Electric).
  - *Electric* is weak to **Grounded** (Ground).
  - *Grass* is weak to **Burned** (Fire).
  - *Ground* is weak to **Chilled/Frozen** (Ice).
  - *Ice* and *Neutral* are weak to **Shattered** (Armor Shred/Strength).
- **General Debuffs:** Non-specific debuffs (Slowed, Blinded, Silenced) provide minor capture chance bonuses.

## Faction Capture Methods
- **The Player:** Uses the Armature. Precise, versatile, and ranged.
- **The Researchers / Bloom Authority:** Use standard-issue, utilitarian capture devices.
- **The Frontier Syndicate:** Use industrial capture rigs or mounted systems to farm Buds at scale.
- **The Chosen of the Bloom:** Use ritualistic methods to "receive" Buds, reinforcing their theology.