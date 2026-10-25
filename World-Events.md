# World Events

Combined Arms registers its own world events through Simple Enemy Mod's event system. It can also add vehicles when SEM rolls a distant fight.

These only fire on their own after the **Gathering Storm** window ends. During grace, the world stays quiet unless you spawn something yourself. See [[Getting Started]].

Toggles live under the **Events** category in Combined Arms Configuration (or in `tacz_sewv-server.toml`). **Easy Mode** can shut off the nastier ones without you hunting each slider.

A ticket pops on screen when one of these starts, with a name and coordinates.

***

## Events

| Event | Description |
| --- | --- |
| **Far Combat** | SEM's own distant fight. Combined Arms may add a crewed tank and, separately, a helicopter. Rarely a plane. |
| **Convoy** | Vehicles on the move, usually with infantry walking alongside. |
| **Large combat** | A bigger scrap. Ground vehicles, rotors, a chance of mortar, TOW, plane. |
| **Naval battle** | Ships on open ocean. Frozen water and swamps do not count. |
| **Asymmetric invasion** | A few vehicles versus a defended infantry position with TOWs and mortars. Not the same thing as [[Invasion Mode]]. |
| **Mortar shelling** | A battery sets up near a player who is at their **bed / respawn home** and shells it for a while. |
| **Derelict vehicle** | A knocked-out hull with a few wanderers on foot. Too wrecked to steal. Do not raise the health or they will climb back in. |
| **Overflight** | Planes pass overhead. RU or US only. They spawn already in the air. |

Village garrisons can park one crewed tank with the infantry. Berezka camps can do the same if that pack is installed. Both respect the ambient spawn switch and the grace window.

Infantry from these events arrives in **squads** with a leader, not as a loose crowd. See [[RU-US Units]] for how they move.

SEM's own event commands (for example `/sem event …`) can force these when available.

***

## Structures

Not everything waits for an event. Small outposts generate with the world in forests and deserts: watchtowers, RU and US comms posts, helipads, PMC airdrops and a sniper nest. Each one belongs to a faction, comes with its garrison already inside, and the chests only hold loot for the side that owns it. The helipads still need a **Check Clearance** before AI pilots will use them (see [[Runway Blocks]]).

Turn off **Generate Structures** if you do not want them. Existing ones stay, new chunks just stop getting them.

***

## Related

- [[Configuration]] for the switches and Easy Mode
- [[Commands]] for `/sewv spawn` if you just want to test a vehicle
- [[RU-US Units]] for who shows up inside these fights
