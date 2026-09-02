# Coding Design Principles

This page outlines the foundational architectural rules for Wildbuds. All mechanics, systems, and UI elements must be designed and coded with these two principles in mind.

## 1. Multiplayer-First Architecture
Even though Wildbuds is heavily focused on a solo-viable experience, all mechanics must be designed and coded with multiplayer and server replication in mind from Day 1.
- **State Replication:** Systems like the hidden Threat meter, Bud AI Cascade Priorities, and Bloom Sickness vignettes must be structured so they can easily be replicated across clients or handled server-authoritatively if needed.
- **Time Dilation:** Mechanics like the Command Wheel (which slows time to a crawl in Single Player) must be coded so that in Multiplayer, it functions as a quick-access radial menu without pausing the game or desyncing the server.
- **Physics and Loot:** The 10-Minute Loot Cleanup rule and RigidBody3D physics objects (falling trees, collapsing structures) must be optimized for network performance to prevent lag in shared instances.

## 2. Extreme Player Customization (World Settings)
The player must have granular control over their experience. The game should include a robust World Settings menu (accessible on world creation and via the world menu before loading into the world) that allows players to edit sliders for literally everything we can think of.
- **Progression Sliders:** General XP gain, Job XP gain, Weapon/Gear Proficiency gain, and Conditioning budgets.
- **Combat Sliders:** Player damage output, Player damage taken, Bud damage output, Bud damage taken, and Threat generation multipliers.
- **Economy & Survival Sliders:** Job work speed, crafting queues, hunger drain, and Bloom Sickness ramp rates.
- **Ecology Sliders:** Wild Bud spawn rates, resource node abundance, and the Bloom-Touched (Shiny) spawn rate (default 1/4000).
- **Modding Support:** The code should be modular enough (via the Imprint and Trait systems) that community modders can easily inject new variables into these sliders.