# Configuration

## Easiest path: in-game menu

Press **ESC**, then **Combined Arms Configuration** at the top of the pause menu. `/sewv configui` opens the same thing.

The home screen has search, **Essentials**, Server Settings, Client Settings as well as (for operator players) **Tools**.

**Essentials** is the page most people want. Difficulty and firing, units, world and events, display. Easy Mode lives here. So does the grace period length.

**Advanced** on a category page unhides the performance knobs and the debug switches. Leave it off unless you are hunting lag or a bug.

**Tools** (ops) opens the vehicle pools, the misc/armor lists, and the target-priority editor. Unit loadouts are a separate command: `/sewv pool weapons`.

Server values need operator permission. Everyone can edit their own client options.

***

## Easy Mode

One master switch designed for players who prefer a more chill experience. Off leaves your difficulty alone. On applies the options underneath (Balancing category, also mirrored on Essentials).

This option is designed for players that want a more survival friendly experience instead of a sandbox-oriented one. The game essentially gets slower and enemy behavior gets much more stupid. on your side you will also get buffs.

You can leave the master on and flip individual options if some of them are bugging you off.

***

## Gathering Storm (grace period)

Your enemies are giving you time to prepare, how thoughtful, but not much. you will have a very short amount of days to round up your forces and fight back, because unless you disabled events, they *will* start spawning around you.

New worlds start with a few in-game days of peace. Default is **5**. Sleeping and `/time add` eat the clock. `/time set` backwards does not give the days back.

While it is active, automatic ambient spawns stay off. Events, village tanks, Berezka garrisons. Spawn eggs and `/sewv spawn` still work. You can still recruit and prepare for the event.

Commands for operators:

```
/sewv graceperiod query
/sewv graceperiod start 5
/sewv graceperiod stop
```

***

## Config files

Files still exist. `tacz_sewv-server.toml` under the world's `serverconfig/`, `tacz_sewv-client.toml` under `config/`. Prefer the menu. Files remain useful for modpack defaults.

If you still have `tacz_sewv-common.toml`, it is leftover from an older build. Current Combined Arms counts SERVER and CLIENT only.

Vehicle spawn **pools** are edited with `/sewv pool`, not the old toml lists. Armor lists live under `/sewv pool misc`.

***

## What the server sections actually mean

You do not need to open the toml. If you do:

| Section | Description |
| --- | --- |
| **`events`** | Master enable and chances for world fights |
| **`resources`** | Infinite RU/US energy and ammo. Death drops. |
| **`npc_armor`** | Equip armor on SEM units |
| **`crew_ai`** | Fire rate, smoke, IFV and rider dumps, auto-board, drones, cover |
| **`command` / `platoon`** | Command range. Formation cohesion. |
| **`flight_ai`** | Helicopter and plane heights. Rappel. Decoys. |
| **`mortar_ai`** | Mortar timing. Chunk loading. |
| **`chunk_tickets`** | How long-range chunk loading behaves near players |
| **`unit_lod`** | Distance AI throttling |
| **`structures`** | World-generated outposts on or off |
| **`voicelines` / overlay** | In-vehicle voice lines. Order feedback. Notifications. |
| **`map`** | Xaero sync. Spot radius. Fog of war. |
| **`invasion`** | Invasion mode knobs |
| **`doctrine`** | How bold or cautious crews feel |
| **`fob`** | FOB sizes and threat |
| **`balancing`** | Easy Mode and its children |

***

## Gamerules (World rules in the menu)

| Rule | Default idea |
| --- | --- |
| `sewvAmbientSpawns` | Master switch for ambient events and garrisons. Spawn eggs and `/sewv spawn` still work. |
| `sewvRuSpawns` / `sewvUsSpawns` / `sewvPmcAmbientSpawns` | Per-faction ambient |
| `canMobsDamageVehicles` | Mob damage to vehicles |

Whether ground vehicles and helicopters show up inside events used to be a gamerule. It is a setting now: **Ground Vehicles In Events** and **Helicopters In Events**.

***

## Pools, armor, loadouts

`/sewv pool` (or **Tools > Vehicle Pools**) is the per-world list of what each faction can spawn.

Categories: **Ground**, **Surface**, **Rotor**, **Planes**, **TOW / AT**, **Mortars**, **Grenades**. Grenades are item ids for on-foot throws. They are not a spawn type.

The left rail has pack presets (Superb Warfare, Limitless Vehicles, DragonRise Modern and Historical, others that are detected). **None / Add / Replace** picks how a preset lands on the current list.

`/sewv pool misc` is the name-hint lists plus **Armor RU / Armor US / Armor PMC**. Each id goes in the slot that item already uses, and only if that slot is empty. If a faction list holds two pieces from a known set, the mod will try to issue the matching set instead of a random mix. Commanders keep their own uniform.

`/sewv pool weapons` is the SEM loadout editor. Export per faction if you want a file.

***

## A slow server?

The mod can get heavy. If you are not using a feature, turn it off.

* Keep **Distance AI Throttling** on (the default). Soldiers far from every player think less often. Inside 128 blocks they run at full rate, past 256 they run slowest. Distant fights play out a bit slower for both sides, which nobody is around to notice anyway. Mounted crews, your PMCs, mortar crews and anybody boarding or escorting are never throttled, and a throttled soldier wakes up to full rate the moment it gets hurt or spots someone new.
* Turn off command system / platoon if you do not use coordinated plays.
* Raise the map sync interval. Turn off map infantry markers if you do not need them.
* Raise vehicle target-scan intervals.
* Disable unused world events. Easy Mode does a lot of this in one click.
* Turn off mortar / heli / plane chunk loading if you do not need long-range sim. If you keep it, the **Chunk tickets** settings already drop a ticket while a player is close enough to keep that chunk running, and let a circling aircraft hold onto the chunk it just left instead of loading and saving it again every pass.
* On flat or open maps, set `enableLadderFallback = false` in `config/sem-common.toml`. Simple Enemy Mod's ladder searches get expensive in big battles. The mod prints this tip in chat when you join while it is still on (turn off **Join Lag Tip** if it bugs you).

***

## Related

- [[Home]] for “config will not save”
- [[Commands]] for `/sewv debug StartConfigFix` and `dump`
- [[World Events]] for which switches gate which fights
- [[Getting Started]] for the first-session grace window
