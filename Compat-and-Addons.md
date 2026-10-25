# Compat and Addons

| Mod | What you get |
| --- | --- |
| **Xaero's World Map** | Markers, map orders, cruise routes. Strongly recommended. With OpenPAC, also unlocks [[Territory and Advance]]. |
| **Open Parties and Claims** | Claims, diplomacy, Sweep and Claim, the territory panel. |
| **PlayerRevive** | Downed players and PMCs. Revive Call on the wheel. |
| **Berezka** + `berezka_api` | Army camps that can spawn crewed vehicles. |
| **Limitless Vehicles** | Whilst the project is based on SBW, LV is also included in basic compatibility. |
| **Neo Arms** | Aircraft carrier flight ops. See [[Runway Blocks]]. |
| **Komodo** | Smoother Superb Warfare vehicle rendering. Parked AI crews can go idle on the GPU. |
| **Coltan + GemRender** | W.I.P compat reserved to Discord Testers and dev, draw path that gains at LEAST 30% more FPS |
| **Configured** | Extra config UI if you like that style. Combined Arms already has its own menu. |
| **Enhanced Falling Trees** | Vehicles knock whole trees instead of eating a trunk and stopping. |
| **Corpse** | Dead units leave a lootable body when that mod is present. |
| **MineColonies** | A few tweaks related to events and targeting |

Superb Warfare vehicle packs (`fcp`, `mcsp`, `vvp`, `ashvehicle`, and friends) work if they do not rewrite how vehicles behave. Add their ids with `/sewv pool`. Combined Arms will not invent them for you.

NOTE: **Doggie's New Vehicle** hulls cannot take NPC crews due to a technical limitation which is why Board orders refuse them. You can still drive those yourself of course.

***

## Xaero's World Map

Install it and you get reach. Orders from the map, markers that stay when the vehicle is outside your view distance, cruise routes you plot by clicking.

### Markers

* Your owned crewed vehicles show as **OWN** even when far away.
* Hostile and friendly hulls appear when spotted (near you, or near one of your own crews).
* Mortars show when a crew has claimed them.
* FOB command posts can show.
* Cleared helipads and runways can show.

Symbols stay upright. A short line on the icon is the heading. If fog of war is on, a distant contact starts as **Unknown** until your people get a better look.

Toggle drawing with **]** (default).

Right-click an owned marker for move, hold, free fire, cease fire, takeoff, patrol, search. Cruise is a plotted route: left-click lays nodes, right-click drops the nearest one, then confirm. A cruise is the one job a contact does not steal. They fight from the route.

See [[Territory and Advance]] for the frontline panel.

***

## Berezka

Supported in the latest versions, as long as `berezka_api` is installed and **structure vehicles** are on.

Matching camps can spawn crewed, fuelled ground vehicles **outside** the building. PMC structures get ownerless PMC defenders if ambient PMC spawns are on. The count grows with world age up to a cap.

Grace period and the ambient spawn switch both block this. Easy Mode also affects this.

***

## Limitless Vehicles

Ids go in the regular **ground / surface / rotor** pools. There is a pack preset that fills the 0.6.0 set.

LV use is supported but not recommended since it has not been tested, do not expect great things.

***

## PlayerRevive

Install it if you want bleed-out instead of instant death for PMCs. RU and US still die normally. While you are downed, open the wheel **General** wedge and use **Revive Call**.

***

## Diplomacy

With OpenPAC you can mark other players' PMC companies as ally or enemy:

```
/sewv diplomacy list
/sewv diplomacy add <ally|enemy> <faction…>
/sewv diplomacy remove <faction…>
```

***

## Related

- [[Getting Started]]
- [[PMC Units]] for the terminal and the wheel
- [[Territory and Advance]] for the map table
- [[Forward Operating Base]] for the FOB marker
- [[Configuration]] for map sync and the compat toggles
