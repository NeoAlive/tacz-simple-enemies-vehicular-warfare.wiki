# Invasion Mode

Invasion Mode is a War Thunder inspired game mode with Capture points. It currently hosts a fixed number of two sides/bases for Vehicles fielded for the fight. It is separate from a [[Forward Operating Base]]. It is also separate from random world events that also happen to be named “invasion”.

OP-ed players can place the layout. Players join vanilla scoreboard teams. Then someone with permission runs `/sewv invasion start` and everyone gets thrown in the battle as soon as it starts.

***

## How to set up the invasion

You can only have TWO team blocks per dimension to avoid severe bugs. 

* Exactly **two Team Base** blocks.
* At least **one Capture Point**.
* Two different scoreboard teams created with `/team add <name>`. Put players on those teams with `/team join`.
* Each Team Base assigned to one of those teams, with a vehicle pool filled in the base GUI.
* At least one of the two bases marked **player-owned**.
* Enemy teams toggled on each base so Units knows who to shoot.

Right-click a Team Base or Capture Point as an operator to edit it. Save when you are done. Regular players cannot open those config screens.

***

## Team Base

This is a side’s home. During a match it also acts as a capturable zone if you configure it to do so.

Important options in the GUI:

| Setting | Meaning |
| --- | --- |
| **Assigned team** | Which scoreboard team lives here. |
| **Player-owned** | Human side vs pure AI side. |
| **Enemy teams** | Click to mark who this base fights. At least one enemy is required. |
| **Vehicle pool** | Which vehicles can spawn for this side. |
| **AI tanks** | How many AI-crewed hulls to keep in the field. Pure AI bases need at least one. |
| **Spawn with PMC crew** | Optional crews for player-side spawns. |
| **Crew faction** | RU, US, or PMC flavour for those crews. |
| **PMC Owner** | Who owns PMC crews if you use the PMC crew faction. |
| **Time / Radius** | How long and how wide capture is at this base. |
| **Spawn delay** | Seconds to wait at world spawn before fielding. The match uses the higher delay of the two bases. |
| **Need all points** | If on, enemies cannot start capturing this base until they own every Capture Point in the dimension. On by default. |
| **Ends match** | If on, capturing this base finishes the invasion for everyone. |
| **Invisible** | Hides the block visuals while still working as a zone. |

When an enemy fully captures a base that has **Ends match** enabled, the session ends.

***

## Capture Point & Capture Mechanics

Capture Points are the configurable objectives between the two bases.
You can set capture time, radius, optional starting owner etc. the same way as on a Team Base. Points do not end the match by themselves. They matter most when a Team Base requires all points first.
Capture only works while an invasion session is **active**.
Someone from one team has to hold the zone alone. Empty zones lose progress. Two teams inside the radius freezes the bar  causing it to be contested. Naturally the holding team does not capture its own base.

***

## Starting and stopping

```
/sewv invasion start
/sewv invasion stop
/sewv invasion status
```

**Start** checks the layout first. Bad setup prints a clear failure. That can mean missing teams, empty pools, duplicate teams, or no capture points. Warnings can still let the match begin.

If both bases use spawn delay **0**, players teleport to their bases and vehicles appear right away. If either base has a delay, assigned players wait at **world spawn** until the timer ends, then field.

**Stop** clears invasion spawns. It also releases chunk tickets and unpins the match. Use `/sewv debug InvasionForceEnd` if something got stuck after a crash.

While a match is running, normal unit order flow is locked for invasion play. Fight through the fielded forces and capture rules instead of micromanaging like a free roam session.

## Related

- [[Commands]] for `/sewv invasion` and diplomacy
- [[Compat and Addons]] for OpenPAC and map markers
- [[Configuration]] for HUD colours and the separate world-event invasion toggles
- [[Forward Operating Base]] if you wanted a personal base instead of a match map
- [[Fortifications]] for the capture / team-base block listing
