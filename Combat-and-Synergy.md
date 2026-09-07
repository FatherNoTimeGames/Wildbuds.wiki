# Combat and Synergy

Combat in Wildbuds is action-tactical and build-defining. The player acts as a direct participant (Tactician, Tank, DPS, or Support) alongside a party of Buds, utilizing a hidden Threat system and an interchangeable Primer/Detonator elemental synergy system.

## Core Movement and Weight Classes
- **Weight Classes (Light, Medium, Heavy):** Dictated by total equipped weight (Armor + Weapon + Offhand). Weight class determines movement speed and dodge animation (e.g., quick step vs. long roll).
- **The Armature:** The Armature has zero weight. It is treated as part of the player's body and does not count toward equipped weight or Weight Class thresholds. See [[The Armature]].
- **Facing and Direction:** The player character always faces the cursor/aim direction during movement and always attacks toward the cursor/aim direction. The camera orbits freely, but movement and attack direction remain locked to the aim point.
- **[[Vitality|Base Stats]] = Poise:** High Vitality provides a massive stagger threshold, allowing players to take hits without interrupting their attack animations. True hyper-armor (swinging through heavy hits unflinching) is strictly reserved for specific active skills.
- **Vitality = Equip Load:** High Vitality allows players to wear heavier gear while maintaining the dodge speed and movement penalties of a lower weight class.

## Player Progression: Weapon & Gear Proficiency
Instead of a rigid Talent Tree, player roles are defined organically through a Valheim-style proficiency system. Using gear levels it up, and hitting level thresholds grants passive bonuses specific to that gear's identity.
- **Global Passives:** Proficiency passives are not conditional on the gear that earned them. Leveling shields grants "+10% Threat Generation" as a permanent character bonus that applies at all times (unless toggled off), not "while using a shield." Proficiency represents learned muscle memory, so growth persists across gear swaps and role changes.
- **Thresholds:** Each weapon, armor, shield, and off-hand category has its own proficiency level. Hitting thresholds (e.g., every 5 levels) unlocks a passive tied to that category's identity.
- **Weapon & Gear Identities:**
  - *Swords:* Attack speed, tempo, multi-hit.
  - *Axes:* Raw damage, armor shred.
  - *Daggers:* Crit, precision.
  - *Maces/Hammers:* Stagger, poise, threat.
  - *Staves/Scepters:* Healing, bubble shields, support.
  - *Heavy Armor/Tower Shields:* Poise, mitigation, threat generation.
  - *Light Armor/Bucklers:* Evasion, i-frame extension, [[Agility|Base Stats]], debuff application.
- **Toggles & Exclusion Tags (No Hard Cap):** Players own every passive they unlock, with no cap on ownership. Each passive can be toggled on/off freely. To preserve role identity and prevent contradictory stacking, passives carry exclusion tags (mirroring the Bud trait tag system): for example, [Aggro] passives conflict with [Stealth] passives, so only one can be active at a time. Conflicting passives are the primary limiter; a hard slot cap can be added later if playtesting reveals over-stacking.
- **Loadouts:** Toggle configurations can be saved as named loadouts (e.g., "Tank," "Duelist," "Support") for one-click role swapping.
- **The Duelist Hybrid:** Because passives are global and bucklers grant Agility-flavored bonuses, a sword + buckler build stacks tempo and debuff application, giving Support/hybrid players a fast, proactive way to apply Primers and Crowd Control.

## The Hand System and Weapon Skills
Combat depth is achieved through hand-slot combinations and Right-Click contextual actions. Left-Click is always Basic Attack / Heavy Attack (Hold).
- **1H Weapon + Empty/Stat-Stick Offhand:** R-Click triggers the Weapon Skill.
- **1H Weapon + Shield:** R-Click holds to Block. L-Click while blocking executes a Shield Bash (generates high threat/stagger and triggers shield-slotted Imprints). Weapon skill disabled.
- **Shield (Main) + 1H Weapon (Offhand):** Shield provides defensive stats. Offhand takes over L-Click attacks and dictates the R-Click Weapon Skill.
- **Dual Wield (1H + 1H):** Main-hand dictates basic/heavy attacks and deals the regular attack damage; off-hand dictates the Weapon Skill. The animation may show both weapons striking at once, but only the main-hand's damage applies. (TBD)
- **2-Handed Weapon:** R-Click triggers the Weapon Skill.
- **Ranged Weapons:** R-Click triggers a Zoom (with optional time slowdown to match melee tactical tempo). L-Click fires. Hold L-Click for Heavy/Charged Shot. Weapons with scopes use a tighter, stronger zoom. No weapon skills.

## Weapons, Tools, and The Armature
- **Melee:** Swords, Axes, Spears, Maces/hammers, Daggers, Scythes.
- **Special Weapons:** Late-game weapons can mirror Bud skills (e.g., a Magmawick Hammer replicating a Boiling Spray active skill).
- **Ranged:** Bows, Pistols, Rifles, Shotguns, Missile Launchers. Magazine size dictates shots before reload animation.
- **Grenades and Launchers:** Elemental hazards, Glue, EMP, Frag, Sticky Frag. Lob over obstacles.
- **Bud Combat:** Buds do not use guns. Bud combat remains strictly biological, elemental, and skill-based.
- **The Armature:** The Armature is explicitly *not* a weapon. It deals fixed, low damage, has no weapon skills, and cannot apply elemental Primer states. It functions only as an early-game fallback. See [[The Armature]].

## The Threat (Aggro) System
Combat uses a hidden, MMO-style Threat meter. Enemies target the entity with the highest Threat in their range.
- **Shields:** Provide [[Defense|Base Stats]] (Damage Reduction). The player's [[Vitality|Base Stats]] provides the Stagger Resistance needed to Shield Bash without flinching. Shields generate *zero* innate passive threat, but leveling Heavy Armor/Tower Shields increases the player's passive Threat generation.
- **Shield Primers:** Shields can apply elemental Primer states via slotted Combat Imprints when executing a Shield Bash. Equipping a Buckler (which grants [[Agility|Base Stats]] bonuses) allows a "Debuff Tank" to scale their Crowd Control and DoT application effectively.
- **The Armature:** Swinging the Armature generates a tiny amount of baseline Threat (slightly higher than a level 1-5 Bud's basic attack) so enemies don't completely ignore the player, but it cannot generate the high Threat required to tank.
- **Active Skills:** Aggro dumping, threat transfer, and taunts are strictly Active Skill effects used by the player or Buds in real-time.

## Bud AI: Cascade Priority, Stances, and Directives
- **Cascade Priority (1 to 4):** A strict hierarchy for active skills. Priority 1 is spammed whenever off cooldown. Priority 2 fires only when P1 is on cooldown, and so on.
- **Queue Override:** Using the Command Wheel, the player can Queue a specific situational skill. The Bud will basic-attack until that skill comes off cooldown, cast it immediately, and then return to the Cascade Priority.
- **Stances (Aggressive, Defensive, Passive):** Global behavior toggles that are static across summoned Buds unless manually changed by the player via the Command Wheel.
- **Directives (Focus, Flank, Evade):** These have per-species default behaviors based on the Bud's natural design (e.g., a heavy tank defaults to Focus, a high-agility scout defaults to Flank). The player can permanently override and customize these defaults per individual Bud.
- **Evade (Recall):** Recalling a Bud drops it from the threat table *locally*. The enemy simply looks for the next highest threat in its range. It does not artificially snap to the support player, making it a safe "panic button" to save a Bud from lethal damage. The Bud goes on a 15-second Recall Cooldown to prevent spamming.
- **Command Wheel:** Slows time to a crawl in Single Player. In Multiplayer, it functions as a quick-access radial menu without pausing the game.

## Synergy: Primers, Detonators, and Timers
Elemental synergy relies on tactical states rather than rigid mathematical recipes. The player and Buds can interchangeably act as Primers (applying a state) or Detonators (exploiting a state).
- **[[Agility|Base Stats]] Scaling:** The application rate and effectiveness of Crowd Control (CC) and Damage Over Time (DoT) debuffs scale with the attacker's Agility stat.
- **Crowd Control (Stuns, Roots, Knockups):** Shortest timers (3 to 5 seconds). Requires immediate follow-up.
- **Stat Shreds (Armor Break, Weakness, Shatter):** Medium timers (10 to 15 seconds). Gives automated Bud AI time to recognize and exploit the debuff.
- **Damage Over Time (Burn, Poison, Bleed):** Longest timers (Up to 20 seconds).