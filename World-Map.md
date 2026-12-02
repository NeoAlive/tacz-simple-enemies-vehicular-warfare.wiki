# World Map

With **Xaero's World Map** installed, the map becomes a command table. Your units stay on it even when they are far outside your view distance, and you can order them from there. **Xaero's Minimap** shows the same markers in the corner of your screen.

Both are optional. Everything here can also be done from the [[Quick Command Wheel]], just not from across the map.

***

## Markers

Units are drawn as military map symbols: a frame for the side, a symbol inside for the type (armour, mechanized infantry, helicopter, artillery, medic and so on), and a short line showing which way it is heading. The fill is the faction colour (PMC, RU or US, all changeable in the settings), and unidentified contacts are grey.

* **Your own** vehicles and soldiers always show, however far away. Turn off **Map Infantry Enabled** if you only want vehicles.
* **Other sides** show only when they are within 128 blocks of you or of one of your own crews, so a tank you send forward scouts for you. Another player's PMCs are never shown.
* **Fog of war** (on by default) shows a distant contact as **Unknown** until you get close enough to identify it.
* Claimed mortars, FOBs, cleared runways and helipads have their own markers. Your vehicles can also show health and fuel bars.
* Your own ground vehicles carry a small extra icon for what the crew is doing right now: attacking, advancing, holding, flanking, falling back or laying smoke.

Press **]** to hide or show all markers.

In singleplayer the game keeps running while the map is open (**Map Live** in the settings), so markers do not freeze while you plan.

***

## Selecting units

* **Left-click** a marker to select it.
* **Middle-drag** draws a box and selects everything inside.
* The **unit bar** along the bottom lists your units near the view, plus anything selected. Click a unit to select it, **Shift + click** to add or remove it, **double-click** to centre the map on it. Hovering a unit shows its health and rank. Brackets above the bar group units that share a platoon, a formation or the same order.

The box in the bottom-right corner always lists what each click does right now.

***

## Giving orders

With units selected, **right-click** the map. Orders are grouped the same way as on the wheel (General, Crew, Land, Air, Procedures, Platoon, plus a Map group); hover a group to open it and click an order.

| Group | Orders |
| --- | --- |
| **General** | Follow me, Hold position, Move here, Attack this unit (when you right-click an enemy), Suppress here, Cease fire, Free fire, Set and Return to guard post |
| **Crew** | Bail out |
| **Land** | Entrench here, Route to FOB |
| **Air** | Take off, Land at nearest airport, Land at Helipad, Emergency land, Paratroop |
| **Procedures** | Search and destroy here, Patrol here, Cover and Hold, Dismiss area task |
| **Platoon** | Exit Platoon, Toggle Orders |
| **Map** | Plot a cruise route, Preferred pathways |

Orders with a value (radius, altitude, hold time) change it when you **scroll** over them. Hold **Ctrl** for a description. **Cancel** sits at the bottom of the menu on its own.

**Line move.** With two or more units selected, **left-drag** a line on the map. They spread out along it.

**Moving a waypoint.** Move, patrol and cruise orders leave a handle on the map. **Drag** it and everyone on that order follows. **Shift + drag** moves only the units on that one point. Esc or the other mouse button puts it back.

***

## Cruise routes

**Plot a cruise route** (Map group) lets you click out a path for ground vehicles. Left-click adds a waypoint, right-click removes the nearest, then confirm. The crews drive it leg by leg, and a cruise is the one job a contact does not interrupt: they fight from the route while they keep moving. A badly damaged crew still breaks off.

***

## Pathways

**Preferred pathways** (Map group) lets you draw a route your PMCs prefer to use, like a road through a pass. Left-click adds or selects a node, right-click removes one, then Confirm. You need at least two nodes. Saved pathways can be edited or deleted later.

A pathway works like a tube with two entrances. A PMC near either end takes it when where you sent them lies further along the same line. It travels the route, then carries on to where you ordered it. Units never join halfway, so one that only crosses a path is never dragged onto it. Idle Free Fire infantry already walking that way will hop on too. **Funnel ground units** sends every ground unit nearby onto the path right now.

***

## Xaero's Minimap

Install it next to the World Map and the same picture shows on the minimap: your units, spotted contacts, standing orders, saved pathways and runways. Your own units pin to the rim when they are out of range, so you always know which way they went. Xaero's own radar dot is hidden under a marked unit so a tank does not get two icons.

The minimap is for looking only. Orders still come from the big map or the wheel. Icon size, overlays, rim pins and the radar dots each have a setting, and the map markers key turns everything off on both maps.

***

## Related

- [[Territory and Advance]] for frontlines and claiming (needs Open Parties and Claims too)
- [[Quick Command Wheel]] for the same orders without a map
- [[Spawn Zones and Radar]] for the operator zone map
