# Leveling, Conditioning, and Stock

This page covers how the player and Buds grow over time: general levels, job and combat XP, trainable Conditioning, and the inherited Stock roll — and how all of it combines into a final stat.

## General Levels
- The player has an uncapped general level.
- Every Bud possesses its own individual general level.
- General level scales base stats via the level curve (see The Stat Calculation).
- **The Level Ceiling:** A Bud's level can never exceed the player's current level. If the player captures a wild Bud with a higher level, it immediately scales down.
- **Exponential Decay Scaling:** Each level-up increases base stats by an amount that drops off steeply (power-law curve).
- **Endgame Balancing:** The game is balanced around a level 80-100 late/endgame ceiling.

## Earning General XP
- **The Player:** Earns general XP from world activities (excluding structure building).
- **Party Buds (Party XP Sync):** General XP gained by the player is mirrored and granted to all active Buds in the party.
- **Base-Assigned Buds (Worker XP):** Buds assigned to base jobs earn general XP while they work — the worker-side mirror of Party XP Sync — so a Bud that stays in the base still grows and gets better at its jobs over time. The player's level remains the ceiling.

## Job XP and the Combat Track
- Every job specialization has its own independent, exclusive XP pool.
- Job specializations cap at Level 10.
- Evolution thresholds are species-specific (tentatively level 4-6) and sit within this curve; levels beyond a threshold are pure efficiency scaling. See [[Evolution (Blooming)]] for how thresholds gate the three branches.
- Combat is tracked like a job specialization: its own XP pool, a cap of Level 10, and a species-specific evolution threshold. Combat XP is earned by being in the active party during combat, or at the base's dedicated combat training workstation. See [[Job Specializations]] for the combat track and the full job list.

## Conditioning (Training)
- The nurture layer: trainable stat growth at buildable Conditioning Facilities.
- A finite training budget forces meaningful build choices — you cannot max every stat on every Bud.
- Conditioning modifies the base stat before the level curve is applied.
- Not to be confused with the combat training workstation: Conditioning raises base stats (a training budget), while the workstation raises the combat track (XP).

## Stock
- Stock is the +/-20% generation roll applied at birth. It is fixed at birth and inheritable through breeding.
- Stock maps to visual scale (Size) via a damped/clamped multiplier (0.90x-1.12x), so a max-Stock Bud is visibly larger without becoming absurd.
- **Bloom-Touched (Shiny):** Rare (1/4000) max-Stock individuals with a species-specific reskin. A pure genetic lottery, not tied to biome or saturation.

## Weapon & Gear Proficiency (Player Progression)
- Instead of a rigid Talent Tree, player roles and combat passives are defined organically through a Valheim-style proficiency system. 
- Using weapons, armor, and shields levels them up, granting global, toggleable passives at specific thresholds. 
- See [[Combat and Synergy]] for the full breakdown of weapon identities, threshold passives, and the exclusion tag system.

## The Stat Calculation
FinalStat = (SpeciesBase x Stock x (1 + Conditioning)) x square root of Level x (1 + sum of TraitBonus)

Order of operations:
1. **SpeciesBase** — the species' base value for the stat.
2. **x Stock** — the inherited generation roll.
3. **x (1 + Conditioning)** — the trainable nurture layer.
4. **x square root of Level** — the general-level curve (power-law, p = 0.5).
5. **x (1 + sum of TraitBonus)** — passive traits applied last. See [[Bud Traits]].