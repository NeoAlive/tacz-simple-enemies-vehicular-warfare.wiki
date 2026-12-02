# Compat and Addons

None of these are required. Each one adds something when it is installed.

| Mod                                                 | What you get                                                                                                                                     |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Xaero's World Map**                               | Markers, orders from the map, cruise routes, pathways. Strongly recommended. See [[World Map]].                                                  |
| **Xaero's Minimap**                                 | The same markers on your minimap.                                                                                                                |
| **Open Parties and Claims**                         | Party diplomacy, and with Xaero's World Map the [[Territory and Advance]] tools. Scavenging units respect claims.                                |
| **PlayerRevive**                                    | You and your PMCs get knocked down instead of dying. Adds **Revive Call** to the wheel.                                                          |
| **First Aid**                                       | Fixes a clash with PlayerRevive, so being revived in singleplayer no longer kills you.                                                           |
| **Simple Voice Chat**                               | Talk to allies over the Handheld Radio, on the same net.                                                                                         |
| **VoskLib**                                         | Voice orders with push to talk, recognised offline. See [[Quick Command Wheel]].                                                                 |
| **Berezka** with `berezka_api`                      | Army and PMC camps can field crewed vehicles.                                                                                                    |
| **Limitless Vehicles** (0.6.0+)                     | Its vehicles join the spawn pools and can be crewed. See below.                                                                                  |
| **Frontline Combat Pack** (2.0.0+ for 0.1.8 and up) | Its vehicles are fully crewable, including its engine start-up and fuel. See [[Vehicles and Crew]].                                              |
| **Neo Arms**                                        | Aircraft carrier flight ops. See [[Runway Blocks]]. (this pack is unreleased to the public)                                                      |
| **Enhanced Falling Trees**                          | Vehicles knock down whole trees instead of stopping at every trunk.                                                                              |
| **Corpse**                                          | Dead soldiers leave a lootable body. Old bodies are cleared after a while and past a cap per dimension. Scavenge searches bodies too.            |
| **MineColonies**                                    | Colony guards leave your PMCs alone, events stay out of colony land, citizens react to being shot by vehicles, and raid nights can bring armour. |
| **Tripod Invasion**                                 | RU and US actually fight the tripods. See below.                                                                                                 |
| **Spore** and **Phayriosis Two**                    | Soldiers rank those mods' creatures above ordinary monsters, so they shoot the dangerous ones first.                                             |
| **Komodo**                                          | Faster Superb Warfare vehicle rendering. Parked AI-crewed vehicles can rest on the GPU like empty ones.                                          |
| **Coltan + GemRender**                              | A different, faster renderer for Superb Warfare vehicles and armor. Use this or Komodo, not both.                                                |
| **Embeddium**                                       | Soldiers and vehicles hidden behind terrain are no longer drawn.                                                                                 |
| **EntityCulling**                                   | Works alongside it, and never hides a unit you have selected.                                                                                    |
| **TaCZ:Accel**                                      | Supported. Combined Arms steps back from its own TaCZ render tweaks so the two do not clash.                                                    |

Superb Warfare vehicle packs (`fcp`, `mcsp`, `vvp`, `ashvehicle` and others) work as long as they do not rewrite how vehicles behave compared to SBW. Add their vehicles to the pools with `/sewv pool`. Some packs have a ready-made preset in the pool editor: Frontline Combat Pack, Ultima Ratio, Neo Arms, Limitless Vehicles, and DragonRise: Reforge, which is split into Modern and Historical so you do not get a Tiger parked next to an Abrams.

**Doggie's New Vehicle** vehicles cannot take NPC crews, so board orders refuse them. You can still drive them yourself. With it installed, the TaCZ damage scaling against vehicles is switched off.

***

## Limitless Vehicles

Its vehicles go in the regular ground, surface and rotor pools like any other.

Crews drive and shoot the ground vehicles, the boats and the helicopters. They follow PMC move orders, and RU and US crews chase targets. What they do not get: the tactical ground AI, IFV squad drops, FOB routing, patrols and idle wander, tow recovery, plane crews or drones.

Fine as extra vehicles. Do not expect a T-90's full personality.

***

## Berezka

Needs `berezka_api` and **Structure Vehicles** turned on. Matching army camps field crewed, fuelled ground vehicles outside their buildings, and PMC camps get ownerless PMC defenders if ambient PMC spawns are on. The number of vehicles grows with the age of the world, up to a cap.

The grace period, the ambient spawn switch and Easy Mode all apply.

***

## PlayerRevive

PMCs bleed out instead of dying at once, and you or another PMC can revive them. Your PMCs also come to revive you. RU and US soldiers still die normally. While you are down, the wheel's **General** group has **Revive Call** to send the nearest PMC.

In singleplayer this needs **PMC Revive Force Singleplayer** turned on.

***

## Diplomacy

Diplomacy decides whether PMC companies shoot each other. It works between **players**, and with Open Parties and Claims also between **parties**. You do not need OpenPAC just to ally with another player.

```
/sewv diplomacy list
/sewv diplomacy add <ally|enemy> player <name>
/sewv diplomacy add <ally|enemy> faction <party>
/sewv diplomacy remove player <name>
/sewv diplomacy remove faction <party>
/sewv diplomacy pair <ally|enemy|neutral> <player|faction> <a> <player|faction> <b>
```

`add` and `remove` are always about you, so run them as a player. `pair` sets any two names against each other and works from the console, which is handy for setting up a server; `neutral` clears a pair. By default these need operator permission, which the server can turn off.

If the server turns on **Vehicle sharing with allies**, allied players can use each other's vehicles, but only once both of you have declared the alliance. Scoreboard teammates always share. See [[Vehicles and Crew]].

During an [[Invasion Mode|invasion]] match, teammates are allies and enemy teams are enemies whatever you set here.

***

## Tripod Invasion

RU and US treat a tripod as the most important thing on the field. They can shoot through its shield (their rounds still hit the shield, which is how it is meant to be worn down), and they keep their distance: a unit closer than **70** blocks backs off and fights from beyond that, leaving any fixed weapon it was sitting on. If a tripod walks over a crew, or the shield rebuilds around one, that crew can drive out through the shield instead of grinding against an invisible wall forever. It still cannot get back in from outside. Players are not affected. The standoff distance has its own setting.

***

## Related

- [[Getting Started]]
- [[World Map]] for everything Xaero
- [[Territory and Advance]] for the map table
- [[Configuration]] for the compat toggles
