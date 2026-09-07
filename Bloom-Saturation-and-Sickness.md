# Bloom Saturation and Sickness

Bloom saturation is the game's tiered, radiation-like environmental hazard. The player is biologically susceptible to the Bloom and must manage exposure through gear, food, harnesses, and serums. Buds are immune.

## The Saturation Gradient
- The world is divided into four saturation tiers radiating from the Impact Site: Clean -> Fringe -> Heavy -> Core. See [[Map Generation and Biomes]].
- Saturation is a per-tile environmental value baked at world generation; it does not flow or spread in real time.
- **Player Susceptibility:** The player has no natural immunity. Sickness is an environmental exposure hazard (inhalation of heavy spores), not an infection transmitted by Bud bites, scratches, or physical contact.
- **Bud Immunity:** The Bloom mutates animals but is never lethal to them. Buds suffer no sickness, operate freely at any saturation tier, and are entirely immune to environmental temperature extremes.
- **Safe Consumption:** Cooking and stomach acid denature the active viral agent. Bud meat, eggs, and byproducts are safe for human consumption.

## Exposure Math
- **Delta = Saturation % - Bloom Resistance %.**
- If Delta is zero or negative, the player is effectively protected and accumulates no sickness.
- As Delta increases, debuffs ramp faster and the time before the HP drain phase shortens.
- **Tuning Example:** 60% Saturation vs 50% Resistance creates a slow ramp (roughly 10 minutes before Sickness). 70% Saturation vs 50% Resistance ramps faster.

## Resistance Sources
- **Crafted Gear (Primary):** Bloom-touched armor variants carry innate Bloom resistance (slightly weaker base stats in exchange); dedicated single-purpose resistance gear also exists. See [[Gear, Weapons, and Grafts]].
- **Resistance Grafts:** [Armor]- or [All]-tagged Grafts stack on top of variant resistance.
- **Food Buffs:** Temporary resistance from prepared meals.
- **Symbiosis Harness:** Strapping a Doctoring Bud (e.g., Duskrags) to the player's back provides a passive Bloom-Resistance aura.
- **Faction Serums:** The Chosen of the Bloom's Serum Project synthesizes temporary resistance from the God Figure's blood.
- **Stacking:** All resistance sources stack additively up to a hard cap of 100%.

## Ramping Debuffs
- **Early Exposure:** Proportional penalties to work speed ([[Utility|Base Stats]]), movement speed ([[Speed|Base Stats]]), and damage ([[Strength|Base Stats]]).
- **Sickness (HP Drain):** Continued exposure escalates into the HP drain phase, accompanied by the Stage 3 vignette.
- **Rapid Decay:** Sickness is an immediate punishment for being under-prepared, not a lingering problem. Once the player retreats to a Clean zone, the sickness debuff decays rapidly (e.g., clearing within a few minutes).
- **World Settings:** The sickness ramp rate is exposed as a slider in the World Settings menu. See [[Coding Design Principles]].

## Vignette Progression
- No visual hallucinations at any stage.
- **Stage 1 (Mild Exposure):** Faint dusty purple/black smudge at screen edges. Slightly muffled audio.
- **Stage 2 (Moderate Exposure):** Vignette thickens, creeps inward, pulses with the heartbeat. Edges lose color saturation.
- **Stage 3 (Severe Exposure / HP Drain):** Heavy tunnel vision, fast pulsing, microsecond screen stutters to simulate neurological misfires. Gameplay remains readable.

## Bloom Scarring and the Clinic
- **Scarring:** Permanent visual changes to the player character (bloodshot eyes, pale skin, faint mycelial veining) ramp up based on cumulative time spent in the HP drain phase.
- **Treatment:** Scarring does not naturally decay. It must be actively treated and reversed at the base **Clinic**. This makes the Clinic a valuable "decontamination" stop after long expeditions into Heavy/Core zones.
- Scarring is a cosmetic record of exposure and never locks the player out of progression or applies mechanical debuffs.

## Indoor Shelter and Air Filtration
Because the building system allows for free-form enclosed structures, players can establish forward operating bases in saturated zones.
