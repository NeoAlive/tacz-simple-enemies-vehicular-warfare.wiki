<img width="1000" height="500" alt="RU/US units" src="https://github.com/user-attachments/assets/831310fe-ad7b-4cc3-9551-45926b35febf" />

# RU/US Units

These two factions are normal Simple Enemy Mod soldiers at heart. Combined Arms teaches them to use Superb Warfare vehicles and adds a few specialists.

They do not take orders from players. They come from world events, village garrisons, outposts, Berezka camps (if you run that pack) and `/sewv spawn`. What they drive comes from the spawn pools (`/sewv pool`).

They dress for where they spawn. Helmet, vest, uniform and hull all pick a camo that fits the biome, so a desert patrol and a forest patrol look different. Soldiers who spawn at night sometimes wear night vision, and their vehicles shoot better in the dark for it. If you preferred the old random mix of camo, turn off **Biome Camo Selection**.

## Combat engineers

<img width="1000" height="500" alt="Combat engineer" src="https://github.com/user-attachments/assets/a7ff8319-f712-42b4-9d0c-ada03519b751" />

Combat engineers dig **foxholes** for their squad from time to time. They usually wear a helmet and fight with a pistol when pressed. A PMC holding a **military shovel** counts as one too.

## Mechanical engineers

<img width="1000" height="500" alt="Mechanical engineer" src="https://github.com/user-attachments/assets/b1c39e65-61b5-4e12-8d84-96e0d7f8efb6" />

Mechanical engineers repair badly damaged friendly vehicles. They also fly **kamikaze drones**: a drone spots for its side and then dives on a target. Drones can be turned off in the settings, and any already flying will park. PMC engineers repair but never get drones.

A PMC holding a **repair tool** (plus a pistol if you want it to defend itself) counts as a mechanical engineer.

## Medics

<img width="1000" height="500" alt="Medic" src="https://github.com/user-attachments/assets/34e350cb-da08-48be-b6a3-c36dce176d3c" />

Medics heal hurt friendlies and run from fights rather than join them. They are not invulnerable. A PMC holding a medical kit counts as a medic.

***

## How they use vehicles

<img width="1000" height="550" alt="Crewed vehicles" src="https://github.com/user-attachments/assets/16100e85-7aac-455b-95ae-dc825c3b5617" />

Idle RU and US infantry climb into any empty, healthy vehicle they walk past, and will crew an empty mortar the same way. **Lock your hulls** if you do not want that. A parked tank next to these guys is a crewed tank about ten seconds later.

### IFV / APC

Against enemy armour, an IFV stops and drops its squad while the driver and gunner stay aboard. The first man out always carries an anti-tank launcher, and a second one might. RU squads sometimes hand that second man an **Igla** instead, so if you are flying over a BMP as it unloads, the dismounts are not only a tank problem. The squad is not called back into the vehicle afterwards.

### Troop trucks

Unarmed trucks and carriers drop their squad on any contact, wait for the fight to end, call the squad back aboard and drive on.

### Helicopters

They fight from the air. When carrying troops they may rope them down, the same way an IFV unloads. An unarmed transport high over enemy armour parachutes its troops instead.

### Anti-air

AA vehicles prefer helicopters and planes but will shoot ground targets if they have to. They are rare, and most come from addon packs.

### Planes

Planes are uncommon. When they show up they dive and bomb. If you meet one, say a prayer, or don't. Either way you are about to be smoked ham. Cheers.

### Stuck vehicles

An idle RU or US driver will hook up a friendly hull that is stuck or sinking and drag it out.

***

## Battle behaviour

<img width="1000" height="550" alt="Doctrine battle" src="https://github.com/user-attachments/assets/671e1694-3f5d-4fcd-a8a6-b51ce47b835d" />

RU and US groups pick leaders and run coordinated plays: frontal fix and flank, envelopments, bounding advances where one half covers while the other moves, fighting withdrawals. You will not see the names, but you will see pushes that hang together.

What you will notice up close:

* **They take a moment to spot you.** Longer at range, in the dark, or when you are standing still or sneaking. Firing your gun makes them notice you much faster.
* **Fire pins them down.** Tank shells, explosions and your near misses all suppress infantry, not only rifle hits.
* **Riflemen respect armour.** A soldier facing a tank looks for cover and stops advancing. One carrying a launcher does the opposite and closes in.
* **Tanks fight from positions.** In contact a crew picks a spot at its preferred range, hull-down where the ground allows, and moves to another when the fire gets heavy.
* **Losing them is not the end.** When you break line of sight, a crew machine gun rakes the spot where you vanished for a few seconds.
* **Smoke blinds them.** Nobody sees or shoots through a settled smoke screen.
* **They pick targets in order.** Each faction has a target priority list (by default armour first, then other vehicles, then troops). A closer target lower on the list can still win. Operators can change it with `/sewv targetpriority`, see [[Configuration]].

When they are not fighting they do not just stand around. A group that has held one spot for a while forms up and **marches** somewhere else: vehicles in a column down a road they scouted, infantry squads trailing behind, the whole thing at walking pace so nobody is left behind. If someone falls back, the column waits. The moment any of them makes contact, the march is over and everyone fights.

Infantry from events spawns as **squads**. Members walk in a wedge behind their leader (or in file while the leader is on the move) as long as nobody is shooting. Once they have a target they break off and fight like normal Simple Enemy Mod soldiers. If the leader dies, the next man takes over.

A group that clearly outnumbers you, with riflemen to spare, may advance as a **cohesive line**: hulls side by side, each with a file of infantry walking behind it. Get closer than about 35 blocks and they drop the parade and go back to the usual plays.

Idle crews also **investigate what they hear**. Gunfire and cannon fire draw their attention, and so does anything they only half saw through leaves. Careful with that automatic rifle, chief.

They also take free sandbags, trenches and emplacements when nothing else is going on. Leave a fighting position empty near them and it will not stay empty.

***

## More detail

- [[Vehicles and Crew]] for IFV drops and aircraft behaviour
- [[World Events]] for how these factions appear in the wild
- [[Invasion Mode]] for match play and diplomacy
- [[Configuration]] for ammo, fuel, drones and event rates
