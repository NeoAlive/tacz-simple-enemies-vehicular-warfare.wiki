# Invasion Mode

Invasion Mode is a capture match in the style of War Thunder's ground battles: two sides, two team bases, capture points between them, and vehicles fielded for the fight. It is not a [[Forward Operating Base]], and it is not the world event called "Invasion force".

Operators build the layout, players join scoreboard teams, and someone with permission runs `/sewv invasion start`.

***

## Setting up

You need:

* Exactly **two Team Base** blocks in the dimension. Placing more is refused unless **Unlimited Team Bases** is on (handy while building a map), but a match still needs exactly two.
* At least **one Capture Point**.
* Two scoreboard teams, made with `/team add <name>`, with players put on them using `/team join`.
* Each Team Base assigned to one of those teams, with something to field on its **Forces** tab.
* At least one base marked **player-owned**, with at least one option ticked on its **Deploy** tab.
* Enemy teams ticked on each base so its units know who to shoot.

Operators right-click a Team Base or Capture Point to edit it, and save when done. Regular players cannot open these screens.

***

## Team Base

A side's home. It can also be a capturable objective if you want. Its screen has four tabs.

**Base** is who lives here: the **assigned team**, whether it is **player-owned** or AI only, which **crew faction** its units wear, the **PMC owner** if that faction is PMC, and the **enemy teams** it fights. At least one enemy is required, and your own team cannot be one. **Invisible** hides the block but the zone still works.

**Zone** is how the base plays as an objective. **Capture time** and **radius** work like on a Capture Point, and units spawn inside that radius. **Spawn delay** is the wait before fielding, both at the start and before every replacement. **Need all points** (on by default) stops enemies capturing this base until they hold every Capture Point. **Ends match** finishes the invasion the moment this base falls.

**Forces** is what the AI fields from here:

* **Ground** vehicles drive to the next point and capture it.
* **Helicopters** take off from the base and fly over the team's objective.
* **Planes** start in the air above the base, facing the front, and work over the objective too.
* **Infantry** walks to the points on foot. Choose off, a **fixed** headcount, or a **random** one rolled once per match between a minimum and a maximum, and whether they can capture.

Ground, helicopters and planes each have their own vehicle list and AI count, kept topped up all match. **Fill from world pool** copies the matching `/sewv pool` list in. A vehicle in the wrong list (a tank in the helicopter list, say) is flagged and skipped, so it never shows up as a "helicopter" that cannot fly.

**Deploy** is what players on this base can spawn as: a ground vehicle, a helicopter, a plane (already in the air) or on foot. A vehicle option needs a list on the Forces tab first. There is also a toggle to fill the free seats of player vehicles with a PMC crew. Only player-owned bases deploy players.

***

## Capture Point

The objectives between the bases. Capture time, radius and an optional starting owner work the same as on a Team Base. Points do not end the match on their own. They matter when a Team Base needs all points first, and when the clock runs out.

To capture, one team has to hold the zone alone. Empty zones lose progress, and two teams inside freeze the bar.

Not everyone counts. Players, ground vehicle crews and infantry with capture on can take and contest points. Infantry with capture **off** still walks to the points and fights there, but it neither captures nor stops the enemy capturing. Aircraft count for nothing: a helicopter or plane over a point cannot take it or block it, players inside included. Troops a helicopter ropes down do not count either. If you want the point, put boots or tracks on it.

***

## Deploying

Players choose how to go in at the start and after every death. With one option ticked they deploy straight away. With several, a **Deploy** screen gives you 20 seconds to pick before it chooses the first one. A plane is put in the air before you are seated in it, so you start flying, not falling. If a vehicle cannot be placed (no room, nothing valid in the list) you go in on foot and are told why.

During a match, players on the same team are allies and players on enemy teams are enemies, whatever your own diplomacy says. Your diplomacy comes back as it was when the match ends.

***

## Starting and stopping

```
/sewv invasion start
/sewv invasion start <seconds>
/sewv invasion stop
/sewv invasion status
```

**Start** checks the layout first and says clearly what is wrong: missing teams, empty lists, the same team on both bases, no capture points, an AI base with nothing to field, a player base nobody can deploy from. Some problems only warn and still let the match begin, such as a list holding the wrong class of vehicle or a team that fields nothing able to capture.

Add a number of seconds (30 to 86400) for a **time limit**, or leave it out to play until someone wins. The clock starts once forces are fielded, so a long spawn delay does not eat into it. Time left is on the HUD and in `/sewv invasion status`.

When time runs out:

1. A side that **occupies** ground wins. That means holding a point it took from the enemy, or holding the enemy's base.
2. If both sides or neither occupies, the side with more capture points wins.
3. Equal points (including all neutral) is a draw.

A base with **Ends match** still ends everything the moment it falls, clock or not.

If both bases have a spawn delay of 0, players teleport to their bases and vehicles appear at once. If either base has a delay, players wait at world spawn until it runs out.

**Stop** removes the match's spawns and ends it. If something got stuck after a crash, `/sewv debug InvasionForceEnd` cleans up.

While a match runs, the usual unit orders are locked; you fight through the fielded forces and the capture rules. Easy Mode also switches itself off for the length of a match so nobody gets an edge in PvP.

***

## Related

- [[Commands]] for `/sewv invasion` and diplomacy
- [[Compat and Addons]] for diplomacy
- [[Configuration]] for HUD colours
- [[Fortifications]] for the capture point and team base blocks
