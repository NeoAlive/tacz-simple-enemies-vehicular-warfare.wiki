# Spawn Zones and Radar

By default units can spawn anywhere. Spawn zones let you change that per chunk, and the **FPAS** is the block that lets survival players protect their own ground and watch it on radar.

***

## Zone types

Every chunk is **neutral** unless someone marks it.

| Zone | Effect |
| --- | --- |
| **No-zone** | Nothing spawns here at all: events, garrisons, outposts, spawn eggs, `/sewv spawn`, invasion forces. Units already standing in it are left alone. |
| **Prioritization** | Events prefer to start here. With **Only Spawn In Prioritization** on, these become the only places anything spawns. |

A no-zone always wins over prioritization. Vehicle spawns that land in a no-zone get moved just outside it rather than failing.

***

## Fixed Phased Array System (FPAS)

The FPAS is a large radar block that survival players can build. It runs on Forge Energy and covers a square of chunks around itself, from 5x5 up to 21x21 chunks, you can look up its crafting in JEI, or jsut put two blaze rods and a compass on top, copper plates around a Superb Warfare battery in the middle, three steel plates on the bottom.

it takes energy from any side, so a Superb Warfare charging station placed next to it fills it on its own. You can also put a charged battery in its slot. The bigger the area, the more it consumes. When it runs out of power you get a notification and its function no longer works.

this block has two modes to choose from: **ECM** stops the spawning of events and units around that radius, you can use this to turn your base in a "safe zone" **MTI**: no spawn protection. Instead it runs a radar over the same area, tracking ground vehicles, helicopters, planes, ships, infantry, etc. at twice the power cost. New contacts show up as notifications with their type and distance and, if anything comes up you can order your nearby units to attack them

### Signal orders

If your radars under MTI mode detect anything, they can relay orders to your units, meaning you can order your units to attack the detected enemies by using the Signal Relay tool without your units needing direct line of sight.

The **Signal Relay** turns an MTI radar into orders. the recipe is an ender pearl, two copper plates, a Handheld Radio and an amethyst shard, then use it on an FPAS to bind it (use again to unbind). One relay holds up to eight arrays.

While you carry a bound relay and at least one of its arrays is powered in MTI mode, the **Support** category on the quick wheel gets five extra entries: **Signal: Attack Ground**, **Rotor**, **Plane**, **Ship**, **Infantry** and so on.

Each one sends your units within about 150 blocks of the radar's contacts of that type after them. Units pair up with the contacts closest to them and move to a firing position on their own side of the target. Once they make contact they go back to fighting on their own. A unit that arrives and finds nothing, or cannot get there within about a minute and a half, gives up and goes back to Free Fire. Aircraft fly straight onto their contact. Riflemen without a launcher are not sent against vehicles unless you turn that on in the settings.

You get one report when it is over: how many units made contact and how many found nothing.

## Marking zones by hand (operators)

This feature may be useful for server and events.

Operators can paint zones directly affecting where events can and can't spawn. Open **Combined Arms Settings**, go to **Tools**, and click **Zones** (or use the dedicated keybind from the keybind settings). This opens Xaero's World Map with every zone drawn on it (needs Xaero's World Map of course). 

On that map you get a small toolbar: **Prioritization**, **No-zone**, **Erase** and a brush size. Left-drag to paint. Hand-painted zones and FPAS zones are separate layers, so erasing never removes an FPAS zone.

The same thing from chat, standing in the chunk you want if you do not want to install Xaero's World Map:

```
/sewv zones add <prioritization|nozone>
/sewv zones remove <prioritization|nozone>
/sewv debug removeSpawnZones <all|nearby|all_prioritization|all_nozones>
```

The last one clears hand-painted zones only. **Spawn Zones Enabled** in the settings turns the whole system off without deleting anything.

***

## Related

- [[Forward Operating Base]] for a base that defends itself
- [[World Events]] for what the zones are keeping out
- [[Quick Command Wheel]] for the Support group
- [[Commands]] for the full command list
