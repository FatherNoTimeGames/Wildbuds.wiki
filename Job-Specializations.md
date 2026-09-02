# Job Specializations

Jobs are the tasks Buds perform for the colony. Every job is exclusive to Buds — the player can always perform the same work manually with the [[The Armature]], but Buds automate and accelerate it. Each job is governed by a Primary Stat (quality/power), a Job Level (base output), and [[Utility|Base Stats]] (universal speed multiplier).

## The 12 Jobs
There are 12 job specializations. 11 are available at Stage 1; **Crafting** is reserved for Stage 2 evolutions (Astraloom is the sole species exception).

## The Combat Track
- Every Bud also progresses a universal combat track that behaves like a job specialization: independent XP pool, cap of Level 10, and a species-specific evolution threshold (tentatively 4-6).
- Combat is not a base-economy job and produces no workstation output. Its progression gates the Combat evolution branch and reflects the Bud's fighting experience.
- Combat XP is earned by fighting in the active party. A base-assigned Bud can raise it without joining the party via the dedicated combat training workstation.
- This creates a natural separation: working Buds raise job and general levels, party Buds raise combat and general levels, and the training workstation is the intentional bridge for working a Bud toward its combat evolution.

### Generalist Jobs (No Type Restriction)
- **Mining** — [[Strength|Base Stats]] — node damage
- **Logging** — [[Strength|Base Stats]] — node damage (trees)
- **Planting** — [[Utility|Base Stats]] — work speed
- **Harvesting** — [[Agility|Base Stats]] — yield (delicate gathering, less crop damage)
- **Hauling** — [[Speed|Base Stats]] + [[Vitality|Base Stats]] — transit speed ([[Speed|Base Stats]]) + carry capacity per trip (Vitality)
- **Doctoring** — [[Agility|Base Stats]] — treatment quality + Medicine Production
- **Scouting** — [[Speed|Base Stats]] + [[Utility|Base Stats]] + [[Agility|Base Stats]] — range/coverage ([[Speed|Base Stats]]), POI discovery ([[Utility|Base Stats]]), stealth ([[Agility|Base Stats]]; reduces chance of attracting raids/predators)

### Elemental Generation Jobs (Type-Restricted)
- **Heat Generation** — [[Strength|Base Stats]] — Fire only — thermal output
- **Water Generation** — [[Vitality|Base Stats]] — Water only — water output
- **Electricity Generation** — [[Speed|Base Stats]] — Electric only — electrical output
- **Cooling** — [[Defense|Base Stats]] — Ice only — thermal reduction

### Stage 2-Only Job
- **Crafting** — [[Agility|Base Stats]] — Stage 2 evolutions only (Astraloom is the sole species exception; see [[The Bud Roster Index]])

## Job Slots and Evolution
- Every Stage 1 Bud has exactly two job specializations and three possible Stage 2 evolutions (Blooming):
  - Two job-focused evolutions, each unlocked by reaching a species-specific level threshold in one of the Bud's Stage 1 jobs.
  - One combat-focused evolution, unlocked by reaching a species-specific combat level threshold.
- On Blooming, every evolution — including the combat evolution — grants a tertiary (third) job specialization drawn from the standard job list, chosen to fit the evolved form thematically. A Bud built for the active party therefore remains a useful worker in the base economy when it is benched.
- Some evolutions may additionally grant a new passive ability specific to or thematic for that evolution. Passives are not universal; they are decided per-creature as each Bud is designed.
- Evolution is irreversible. See [[Evolution (Blooming)]] for anatomy, typing, and threshold details.

## Job XP and Leveling
- Every job specialization has its own independent, exclusive XP pool.
- Job specializations cap at **Level 10**.
  - **Levels 1-4:** Unlocking the specialization and reaching the evolution threshold. (Level 4 is not universal. The evolution threshold level will be specific to each Bud)
  - **Levels 5-10:** Pure efficiency scaling.

## Job Throughput Formula
- **Output per Second = (Job Level x Primary Stat) x (1 + [[Utility|Base Stats]] Work Speed Bonus)**
- Primary Stat determines quality/power/effectiveness.
- [[Utility|Base Stats]] provides the universal work speed multiplier.
- Job Level (1-10) scales base output.

### Cooperative Throughput (Player + Bud at a Workstation)
- **Job Level x (Bud Stat + Player Stat) x (1 + Bud Util) x (1 + Player Util)**
- Workstations are one-worker-at-a-time (Necesse-style queues). See [[Base Management and Operations]] for crafting queues and the discovery mechanic.

## Assignment
- Buds are assigned to jobs via RimWorld-style priority ranking (1 to 4). A Bud commits to one task at a time; workstation thresholds (eg. x10 ingots at all times) act as overrides.
- Patrol/Defense is a zone designation with an assignment, not a job priority. A Bud on Patrol/Defense cannot perform another job.
- See [[Base Management and Operations]] for the full assignment UI and farming loops.