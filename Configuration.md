# Configuration

## Easiest path: in-game menu

Press **ESC**, then **Combined Arms Configuration** at the top of the pause menu, detailed info on the menu below.

***

## Config files

Config files still exist for any eventuality, *tacz_sewv-server.toml* under your world's serverconfig/ and `tacz_sewv-client.toml` under config/. 
Prefer the in-game menu. Files remain useful for modpack defaults (for example armor lists via the misc editor).

*NOTE FOR OLD PLAYERS:If you still have `tacz_sewv-common.toml`, it is leftover from an older build. Current Combined Arms counts SERVER and CLIENT only.*

***

## Major server sections (when reading the toml)

| Section | Description |
| --- | --- |
| **`events`** | Master enable and chances for world fights |
| **`resources`** | Infinite RU/US energy and ammo. Death drops. |
| **`npc_armor`** | Equip armor on SEM units |
| **`crew_ai`** | Fire cooldown. Smoke. IFV and climb dismounts. Auto-board. Organic comms. Cover / individual tactics. |
| **`command` / `platoon`** | Command range. Formation cohesion. |
| **`flight_ai`** | Helicopter and plane altitudes. Rappel. Decoys. |
| **`mortar_ai`** | Mortar timing. Chunk loading. |
| **`voicelines` / `orderFeedback`** | In-vehicle voice lines. Order feedback. |
| **`map`** | Xaero sync interval. Spot radius. |
| **`invasion`** | Invasion mode knobs |
| **`doctrine`** | How bold or cautious crews feel |
| **`fob`** | FOB sizes and threat |
| **`tacz_ballistics`** | How TaCZ bullets translate onto Superb Warfare vehicle damage |
| **`extermination` / `tree_felling`** | Soft compat when those mods are present |

Vehicle spawn **pools** are edited with `/sewv pool`, not the old toml pool lists.

***

## Gamerules (also under World rules)

| Rule | Default idea |
| --- | --- |
| `sewvAmbientSpawns` | Master switch for ambient events and garrisons. Spawn eggs and `/sewv spawn` still work. |
| `sewvRuSpawns` / `sewvUsSpawns` / `sewvPmcAmbientSpawns` | Per-faction ambient |
| `sewvTanksInEvents` | Allow tanks in events |
| `canMobsDamageVehicles` | Mob damage to vehicles |
| `sewvInvasionOverrides` | Only if Extermination is loaded |

***

## Datapacks

Ground combat weights, define how sensitive vehicle units are to specific conditions that determine battle outcomes:

`data/tacz_sewv/sewv/ai/weights.json`

Ballistic translation, added to make TaCZ guns used by SimpleEnemyMod deal an amount to vehicles:

`data/tacz_sewv/sewv/ballistics/translation.json`

***

## Some configuration tips if you own a large (and potentially slow) server.

The mod can be potentially heavy on some servers, and you may not use some features present in the project. if so i suggest doing the following:
* Turn off outer-ring long-range bands if you enabled them.
* Turn off command system / platoon if you do not use coordinated plays.
* Raise map sync interval. Turn off map infantry markers if present.
* Raise vehicle target-scan and utility refresh intervals.
* Disable unused world events.
* Turn off mortar / heli / plane chunk loading if you do not need long-range sim.

***

## Related

- [[Home]] for “config will not save”
- [[Commands]] for `/sewv debug StartConfigFix` and `dump`
- [[World Events]] for which switches gate which fights
- [[Forward Operating Base]] for FOB-specific knobs
