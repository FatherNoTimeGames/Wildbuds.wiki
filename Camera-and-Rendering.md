# Camera and Rendering

The visual and camera systems of Wildbuds balance tight, action-tactical combat with the wide, legible survey framing required for a complex colony-simulation game. The entire presentation is designed third-person-first.

## Third-Person Perspective
- **Orbit and Pitch:** The camera is a standard third-person camera with free horizontal orbit and vertical pitch controlled by the right stick.
- **Dynamic Zoom:** Easy zoom is available on all input methods, transitioning smoothly between tight, over-the-shoulder combat framing and wide, top-down survey framing.
- **Aim Locking:** The player character always faces the cursor/aim direction during movement and always attacks toward the aim point. The camera orbits freely, but movement and attack direction remain locked to the aim point.
- **No First-Person Toggle:** The game is designed exclusively around third-person. This keeps the animation budget in a single presentation layer (no separate first-person arm/weapon animations) and preserves the creature-companion framing central to the game's identity.

## Ranged Aiming (Zoom Replaces Weapon Skill)
- **No Ranged Weapon Skills:** Ranged weapons do not use the Right-Click/L-Trigger weapon skill slot. Instead, the aim input triggers a **zoom**.
- **Time Slowdown:** Aimed zoom can include a slight time slowdown (intensity tunable). Since the game is built around weapon skills, this gives ranged combat the same deliberate, tactical tempo as melee and helps balance ranged against melee builds.
- **Scoped Weapons:** Weapons with scopes use a stronger, tighter zoom (scope view). This is a deeper zoom, not a first-person toggle.

## Camera Collision Policy
- **No Hard-Clipping:** The camera does not hard-clip into walls, terrain, or base structures.
- **Cutaway Resolution:** Geometry between the camera and the player focal point is resolved by the Z-Level Cutaway system, never by shoving the camera into the player's model.

## Z-Level Cutaways
- **Pure Cutaway (Default):** Geometry between the camera and the player is cut away with a wide, soft, vignette-shaped falloff around the camera-to-player line of sight, rather than a hard binary hide of the full mesh. This keeps underground structures and multi-level bases readable without visual popping.
- **Selectable Modes:** Opacity Fade and Wireframe remain selectable alternatives in the settings menu.
- **Dollhouse Cutaway (Build Mode):** In build mode, an optional pure cutaway hides all geometry above a chosen Z-threshold, presenting multi-level bases as clean floor plates for planning.

## Build Mode (Flying Camera)
- **Free-Fly Camera:** A togglable build mode detaches the camera into a No Man's Sky-style free-fly view. The camera moves freely around, above, and through the base, passing through walls and terrain to inspect any angle.
- **Player Tether:** The player character stays in place during flying-camera build mode and turns to face the cursor. Players who prefer can build in third person by walking around instead.
- **Active UI:** Snapping, Build Anchors, and structural placement UI remain fully active in build mode. Exiting returns the third-person camera to its last gameplay position.
- **Projector Range:** The Armature's Projector emits a short-range beam toward the cursor regardless of camera position. The beam range is fixed and does not increase with camera distance; placement remains tethered to the player character's position. See [[The Armature]].

## Photo Mode
- A dedicated Photo Mode detaches the camera for free composition.
- Features include depth of field, filters, FOV control, UI hiding, and image sharing.
- Photo Mode showcases the Bloom Overlay lighting, bioluminescent environments, and large Buds.

## Rendering and Atmosphere
- **Art Direction:** Low-poly PS1-style 3D models with pixel-art textures, built in BlockBench. Inspired by Digimon World (PS1) and Valheim.
- **The Prismatic Spore-Filter:** In Fringe and Heavy Bloom zones, airborne spores act as a volumetric prism. Sunlight is modified rather than blocked, casting vibrant magenta, cyan, and gold god-rays. Flat, open areas remain brightly lit but hue-shifted.
- **Fungal Bioluminescence:** Underground and dense-canopy zones rely on glowing flora and mycelial networks for illumination.
- **Performance Targets:** Low-end hardware is the primary benchmark — Steam Deck first, mobile second, with PC and consoles scaling upward. The PS1 aesthetic doubles as the optimization strategy. Advanced lighting (volumetrics, real-time GI) is aspirational and must be performance-budgeted; it is never a requirement.

## Post-Processing and Screen Effects
- **Bloom Sickness Vignette:** Exposure to high saturation triggers a 3-stage screen effect (faint dusty smudge -> thickened pulsing vignette -> heavy tunnel vision with microsecond screen stutters). See [[Bloom Saturation and Sickness]].
- **No Hallucinations:** Screen effects are strictly physiological (vignette, color desaturation, stutter). There are no visual hallucinations.