# Bud Traits

Traits are the passive genetic layer of a Bud. They are strictly positive stat modifiers (with optional attached trade-offs), rolled at generation, inherited through breeding, and editable at a specialized workbench. They apply last in the stat calculation.

## Trait Slots and Generation
- Every Bud has 4 passive trait slots.
- Stage 1 Buds have 3 active slots. The 4th is a **Dormant Bloom Node** that unlocks on Blooming (Stage 2 evolution), allowing one additional passive trait. See [[Evolution (Blooming)]].
- A Bud can never hold two copies of the same trait.
- **Species-Exclusive Baseline:** If a species has an exclusive trait (e.g., Burrower for Tunnelgrubs), it permanently occupies one active slot as a biological baseline.
- **Generation Roll:** The random generation roll (1-3) determines the number of *additional* random traits a Bud spawns with. A Bud is never generated with 0 random traits. Total active traits at capture = Exclusive Trait (if any) + Rolled Traits (1-3).

## Tags and the Exclusion List
- Each trait carries one or more tags. Tags group related traits and define the exclusion list.
- Neither the wild generator nor breeding inheritance can place two traits with the same tag on a single Bud (prevents contradictory combinations).
- Independent traits have no tags and may coexist with anything.
- This tag/exclusion pattern is the same system mirrored by the player's proficiency passives. See [[Combat and Synergy]].

## Wild Behavior vs. Captured Stats
- Behavioral descriptors on traits (attacks on sight, avoids the player, cannibalizes local prey) drive the ecology simulation for wild Buds only.
- On capture, wild behavior is nullified and hidden from the player UI. The trait's stat modifier persists on the captured Bud. Captured Buds eat from the standard base Feed Box regardless of their wild diet.

## The Trait Workbench
- **Scope:** Specialized workbenches allow adding traits to empty slots or replacing existing traits.
- **Cost:** Manipulating traits costs **Bloom Resin** (the base material harvested from the wild to craft Capture Crystals). The cost increases based on the tier/rarity of the trait being added.
- **Stripping Exclusive Traits:** Species-exclusive traits *can* be replaced at the workbench. However, doing so removes the Bud's inherent biological function (e.g., replacing Airborne means the Bud can no longer fly or path over obstacles; replacing Burrower means it can no longer dig down a Z-level). 

## Inheritance
- Traits are passed down via breeding: offspring have a chance to inherit each parent's traits, with remaining slots filled from the species' random pool. All rolls respect the tag and exclusion list. See [[Breeding and Genetics]].

## Trait Categories and Catalog

### Circadian (Max 1)
- **Nocturnal (Rare):** 15% Speed buff at night; hunger drains faster during the day.
- **Diurnal (Rare):** 15% Speed buff by day; hunger drains faster at night.

### Social (Max 1)
- **Packbound (Rare):** 10% Def buff, stacking with each party member sharing its type.
- **Solitary (Rare):** 20% Str buff when only one of its type is in the party; 5% HP debuff.

### Appetite (Max 1)
- **Plump (Rare):** 15% HP buff; 5% Agility debuff.
- **Voracious (Rare):** 20% HP buff; requires 20% more food.
- **Cannibal (Very Rare):** 20% Str buff; 5% Agility debuff. *Wild Behavior:* Apex predator that hunts all local Buds, including its own species, clearing out local food sources and making it naturally rare.
- **Exclusive Cannibal (Incredibly Rare):** 40% Str buff; 10% Agility debuff. *Wild Behavior:* Apex predator that hunts *only* its own species, making it exceptionally rare and highly localized.

### Temperament (Max 1)
- **Aggressive (Common):** 10% Str buff. Attacks on sight (wild only).
- **Wary (Common):** 10% Def buff; 5% Speed debuff. Avoids the player (wild only).
- **Curious (Common):** 10% HP buff; 5% Def debuff. Approaches the player (wild only).
- **Territorial (Rare):** 15% Str buff near home; 10% Speed debuff.

### Independent (No Tags)
- **Sturdy (Common):** 10% Def buff.
- **Robust (Common):** 10% HP buff.
- **Nimble (Common):** 10% Agility buff.
- **Swift (Common):** 10% Speed buff.
- **Diligent (Rare):** 10% Utility buff.
- **Well-Built (Rare):** 15% Str buff; 10% Agility debuff.

### Species-Exclusive (Guaranteed Baseline, Replaceable at Workbench)
- **Armored:** Increases physical defense, reduces speed.
- **Airborne:** Grants evasion buff, allows flight over obstacles.
- **Burrower:** 15% Def buff; 10% Speed debuff. Moves by digging 1 z-level down.
- **Aquatic (Design Pending):** Allows the Bud to swim and path through deep water bodies. Land Buds cannot cross deep water without bridges.

## Stat Calculation
- Trait bonuses are applied last in the formula: FinalStat = (SpeciesBase x Stock x (1 + Conditioning)) x square root of Level x (1 + sum of TraitBonus). See [[Leveling, Conditioning, and Stock]].