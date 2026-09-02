# Core Systems

This pillar covers the mathematical and mechanical rules that govern survival, progression, and creature management in Wildbuds.

## 1. Core Stats & Progression Framework
Every entity in the game (Player and Buds) shares the same 6 base stats, but they apply differently depending on the entity's role.

## 1. [[Base Stats]]
Every entity in the game (Player and Buds) shares the same 6 base stats: Strength, Defense, Vitality, Agility, Speed, and Utility. 

- **Key Decisions:** Stamina is removed (Utility handles work speed/i-frames). Vitality governs Poise, Equip Load, and Carry Capacity. Strength scales all raw damage.

*Deep Dives:*
- [[Job Specializations]] (The 12 Bud Jobs and Throughput Formula)
- [[Leveling, Conditioning, and Stock]] (XP curves, stat variance, and training)

## 2. [[Bloom Saturation and Sickness]]
The player is biologically susceptible to the Bloom. There is no natural immunity for the player; survival relies on crafted gear, food buffs, Symbiosis Harnesses, and faction serums. Buds are not susceptible to Bloom Saturation and do not suffer from any kind of debuff or sickness related to the Bloom, or temperature.

- **Exposure Math:** `Delta = Saturation % - Bloom Resistance %`. If Delta is positive, debuffs ramp.
- **Ramping Debuffs:** Early exposure applies proportional penalties to work speed, movement speed, and damage. Continued exposure escalates into Sickness (HP drain).
- **Vignette Progression:** 
  - *Stage 1:* Faint dusty purple smudge at screen edges, slightly muffled audio.
  - *Stage 2:* Vignette thickens, pulses with heartbeat, edges lose color.
  - *Stage 3:* Heavy tunnel vision, fast pulsing, microsecond screen stutters.
- **Bloom Scarring:** Permanent cosmetic visual changes (bloodshot eyes, pale skin, mycelial veining) based on cumulative time spent in the HP Drain phase.

## 3. The Bud System
- **Evolution (Blooming):** Two-stage branching evolution. Stage 1 (base form, 2 jobs) evolves into Stage 2 (irreversible specialization based on accumulated job activity, gaining a 3rd job). A third branch exists for combat-specific evolutions.
- **Ecology:** Wild populations are driven by a simulated food web and trait-driven behavior. There is a 5-10% population floor to prevent permanent extinction.

*Deep Dives:*
- [[Breeding and Genetics]] (Bloom-Pods, Incubators, and Inheritance)
- [[Bud Traits]] (Genetics, Tags, and the Exclusion List)

## 4. The Armature & Capture System
The Armature is the player's single, multi-purpose survival tool (Axe, Pick, Hammer, Projector, and Capture Launcher). It is not a weapon and deals fixed, low damage. 

*Deep Dives:*
- [[The Armature]] (Modes, Terraforming, and Research Station Upgrades)
- [[Capture System]] (Crystals, the Armature Launcher Sequence, and Faction Methods)

## 5. Base Management & Operations
Base management relies on RimWorld-style priority rankings (1 to 4) and Necesse-style granular storage. 

*Deep Dives:*
- [[Base Management and Operations]] (Job Assignment, Farming, Crafting Queues, and the Clinic)

## 6. Combat and Synergy
Combat is action-tactical, relying on a hidden MMO-style Threat (Aggro) meter, weight classes, and an interchangeable Primer/Detonator elemental synergy system.

*Deep Dives:*
- [[Combat and Synergy]] (Movement, The Hand System, Weapons, Threat, and Bud AI)