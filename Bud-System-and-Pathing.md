# Bud System and Pathing

Pathing and navigation in Wildbuds are designed to accommodate a massive variance in creature size without causing the AI to get stuck on player-built architecture. 

## The Size Stat (Recommended Clearance)
- **The Math:** Every Bud form has a "Size" stat that represents its *Recommended Clearance* for pathing, calculated as **Actual Collision Footprint + 2 tiles of buffer**. (e.g., A 1-tile Tunnelgrub has a Size of 3; a 6-tile combat evolution has a Size of 8; an 8-tile behemoth has a Size of 10). Range is roughly 3 to 10.
- **UI Visibility:** This Size stat is clearly displayed on the individual Bud Info screen, the Bud Encyclopedia, and the Blooming UI (next to the evolution silhouette).
- **Single Value:** Even if a Bud is taller than it is wide, it uses a single Size number to represent the required cubic clearance, keeping the UI clean and intuitive.

## Doorways, Gaps, and Z-Levels
- **Doorway Sizes:** Players craft and place dedicated Doorway building pieces, available in 4 distinct sizes to accommodate different Bud Sizes. 
- **Doorway Build UI:** When placing a doorway, the placement ghost/hover text explicitly displays the max Bud Size (clearance) it accommodates.
- **Organic Gaps:** There is no "magic code" forcing Buds through doors. If a player prefers to leave a massive, unroofed gap in their wall for large Buds to walk through, the NavMesh handles it naturally.
- **Z-Level Transitions:** Ramps and stairs follow the exact same clearance rules. Massive Buds cannot use player-sized stairs or ladders; they require appropriately sized ramps that fit their Size stat. 

## The Blooming Failsafe
To prevent Buds from evolving into massive forms inside narrow hallways and becoming permanently wedged, the game employs a spatial failsafe.
- **The Warning:** When a Bud is ready to Bloom, the UI displays a warning: *"The resulting Bud may not fit through areas smaller than [Evolution Size] tiles tall and wide."*
- **The Soft Area:** Upon confirming the evolution, the Bud will automatically path to a "soft area" large enough to accommodate its new Size stat before triggering the physical transformation. 
- **Visual Cue:** If the base is too cramped, the player will see the Bud wandering around looking for space, providing a clear, diegetic indication of why the evolution is delayed.

## Pathing Alerts and Emergency Recall
- **Clean UI Alerts:** If a Bud's AI cannot find a valid path to its assigned job zone, workstation, or feedbox, it halts. A persistent icon floats above its head, and a notification pops up in the corner of the screen (which collapses to the Colony UI button).
- **Manual Recall (Return to Core):** The Bud Info screen features a "Return to Core" button. This allows the player to manually recall a stuck Bud to the Base Core, letting them see exactly where it was trapped before it vanishes.
- **Emergency Auto-Recall:** Buds should never starve to death inside the base due to pathing errors. If a Bud's hunger reaches 99% (having failed to path to a feedbox since 85%), it automatically triggers the Emergency Recall.
- **Temporary Storage:** Recalled Buds are placed in a temporary "Emergency Storage" slot at the Base Core. The tooltip explicitly states the reason for the recall (e.g., *"Tunnelgrub was recalled. It was starving while trying to find a path to the nearest feed box"*).

## Specialized Navigation Traits
Certain Species-Exclusive Traits fundamentally alter how a Bud interacts with the NavMesh, walls, and Z-levels:
- **Airborne:** Grants an evasion buff and allows the Bud to path directly over obstacles, walls, and Z-level drops without needing stairs or ramps.
- **Burrower:** Allows the Bud to path by digging exactly 1 Z-level down through terrain, creating subterranean paths. (If stripped at the Trait Workbench, it loses this ability).
- **Aquatic (Design Pending):** Allows Water-type Buds to swim and path through deep water bodies. Land Buds must path around water or use player-built bridges.