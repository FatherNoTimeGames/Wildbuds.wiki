# Base Stats

Every entity in the game (the Player and Buds) shares the same 6 base stats, but they apply differently depending on the entity's role in combat or the base economy.

## The 6 Base Stats

### 1. Strength (Brute Force & Impact)
- **Combat:** Raw damage. Scales all damage-dealing attacks and skills.
- **Player Actions:** Mining and Logging node damage.
- **Bud Jobs:** Mining/Logging node damage. Generator output (Heat).

### 2. Defense (Mitigation)
- **Combat:** Pure damage reduction.
- **Player:** Gained via armor.
- **Buds:** Gained via Stock (modified by conditioning, general level, and traits). Does *not* govern stagger resistance.
- **Bud Jobs:** Cooling (thermal reduction).

### 3. Vitality (Bulk, Stability & Sustain)
- **Combat (Sustain):** Governs the base HP Pool.
- **Combat (Stability):** Governs Stagger Resistance (Poise). High Vitality allows you to take hits without attack or skill animations being interrupted.
- **Combat (Support):** The primary scaling stat for Support Skills (Healing, Buff strength, and Bubble Shields/Temporary HP).
- **Logistics (Player & Buds):** Governs Carry Capacity (inventory encumbrance for the player, hauling capacity per trip for Buds).
- **Logistics (Player Only):** Governs Equip Load (Weight Class thresholds for gear).
- **Bud Jobs:** Water Generation output.

### 4. Agility (Precision, Speed & Evasion)
- **Combat (Offense):** Attack speed. Scales debuff (Crowd Control (CC) and Damage Over Time (DoT)) application and multi-hit skills.
- **Combat (Defense):**
  - *Player:* Extends i-frame duration during manual dodges.
  - *Buds:* Grants passive Evasion (Dodge Chance).
- **Player Actions:** Crafting and Doctoring quality/speed.
- **Bud Jobs:** Crafting, Doctoring, Harvesting (delicate gathering), Scout stealth/evasion (Chance to trigger a base raid).

### 5. Speed (Mobility & Transit)
- **Combat:** Movement speed and kiting ability.
- **Bud Jobs:** Hauling transit speed, Scouting range/coverage. Electricity Generation output.

### 6. Utility (Efficiency & Flow)
- **Combat:** Active Skill Cooldown Reduction (for both Player weapon skills and Bud active skills).
- **Capture Efficiency:** Scales the player's baseline capture chance when using Capture Crystals.
- **Player & Bud Actions:** Universal Work Speed multiplier (swinging tools, crafting queues, performing jobs).
- **Bud Jobs:** Scouting POI discovery chance.

## Key Stat Decisions

- **The Death of Stamina:** Stamina is completely removed from gathering. The player gathers until the node breaks or inventory is full. Utility scales work speed and skill cooldown efficiency. Combat evasion is gated by i-frames, cooldowns, and Gear Weight.
- **Strength Scales All Damage:** Strength is the primary damage-scaling stat for all damage-dealing attacks and skills. It does not exclusively own heavy attacks—heavy attacks are a weapon/skill behavior. Strength provides the raw damage behind every hit.
- **Agility Scales Tempo, Multi-Hit, Debuffs, and Evasion:** *(consistency tweak)* Agility governs attack speed for both the player and Buds. It also scales debuff application (Crowd Control and Damage Over Time) and multi-hit skill behavior. For the player, Agility slightly extends dodge i-frame duration. For Buds, Agility contributes passive Evasion/dodge chance.
- **Defense = Damage Reduction:** *(consistency tweak)* Defense handles pure damage reduction. It is provided by armor for the player, and by inherent growth (Stock modified by conditioning, general level, and traits) for Buds. Defense no longer governs stagger resistance.
- **Vitality Replaces HP and Governs Stability:** Vitality governs the HP pool, Stagger Resistance, Equip Load, Carry Capacity, and Support scaling. Baseline stagger resistance comes from Vitality; true hyper-armor remains reserved for specific active skills. Equip Load determines how much gear weight the player can wear before suffering weight-class penalties. Carry Capacity determines player inventory encumbrance and Bud hauling capacity per trip.
- **Utility as Efficiency, Not Burden:** Utility governs work speed across all jobs and reduces active/weapon skill cooldowns. For Buds, it also governs Scouting POI discovery. Utility no longer governs Equip Load or Hauling carry capacity.

## The Stat Calculation
The final value of a stat is calculated in a specific order to ensure Conditioning, Stock, and Traits apply correctly. See [[Leveling, Conditioning, and Stock]] for the exact formula.