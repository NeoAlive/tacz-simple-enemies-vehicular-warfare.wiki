# Configuration

## The settings menu

Press **ESC** and click **Combined Arms Settings**, just under Back to Game. `/sewv configui` opens the same screen.

The home screen has a search bar, **Essentials**, **Server Settings**, **Client Settings** and, for operators, **Tools**.

* **Essentials** gathers the settings most people change: difficulty and firing, units, world and events, and display. Easy Mode and the grace period length are here.
* **Server Settings** is split into categories (Events, Crew AI, Flight, Indirect fire, FOB, Map, Spawn Zones, Balancing and so on). Changing these needs operator permission.
* **Client Settings** are yours alone: overlay, map markers, sounds, rendering.
* **Advanced** on a category page shows the performance and debug options. Leave it off unless you are chasing lag or a bug.
* **Tools** opens the vehicle pools, the misc lists, the target priority editor and the spawn zone map.

Hover any setting to see what it does, its default and its range.

***

## Easy Mode

One switch for a more relaxed game. Off, nothing changes. On, it applies the options under it (Balancing category, also on Essentials). You can leave it on and turn individual options off if some of them bother you.

Every option is aimed at a side: the hostile side gets weaker, and you and your own PMC company get tougher. Your own crews are never slowed down.

**The world calms down.** No mortar shelling of your base, no large multi-vehicle battles, distant fights stay infantry only, and no village or Berezka tanks. Events come about half as often, field smaller squads and ramp up more slowly.

Enemy vehicles' shots scatter about three times wider and they fire about a third as often. They wait a few seconds after spotting a new target before shooting, their turrets turn at about half speed, their vehicles drive slower, and they look for you less often and over a shorter range. They are also less sure of themselves, so expect more retreating, smoke and cover and less flanking. Mortars, TOWs, missile systems and artillery reload slower and scatter wider. RU and US vehicles use real fuel and ammo, and the crew bails once it runs dry. Dismounting squads carry at most one anti-tank gunner, with a shorter range and a shakier aim. No drones, no built-in radio for RU and US, and fewer support calls from closer in.

Hostile riflemen react slower, fire short, slow, wide bursts, rarely throw grenades, have less health and do less damage.

Hostile damage to you is cut to a quarter by default, with explosions halved again. Vehicles crewed by you or your PMCs take half damage from hostiles. Your PMCs get 50% more health and take less damage. Enemies who are targeting you glow, so you can see who is about to ruin your day. The AI prefers other targets over you, and for a minute after you respawn they leave you alone (shooting at them ends that early).

***

## Gathering Storm (grace period)

New worlds start with a few in-game days of peace, **5** by default, to give you time to prepare before events start. Spawn eggs and `/sewv spawn` still work, and you can recruit and prepare as normal.

Operators can also control it with `/sewv graceperiod` (see [[Commands]]).

***

## Config files

The files are still there: `tacz_sewv-server.toml` in the world's `serverconfig/` folder and `tacz_sewv-client.toml` in `config/`. The menu is easier, but the files are useful for modpack defaults. A `tacz_sewv-common.toml` is left over from an older version and is no longer read.

Changing a default in a new version does not change a file that already exists. Delete the file if you want the new defaults.

Vehicle **pools** are not in the files; they are edited with `/sewv pool` and saved per world.

***

## World rules

These are gamerules, also shown in the settings menu.

| Rule                                                   | What it does                                                                                                                 |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `sewvAmbientSpawns`                                    | Master switch for everything that spawns on its own: events, garrisons, camp crews. Spawn eggs and `/sewv spawn` still work. |
| `sewvRuSpawns`, `sewvUsSpawns`, `sewvPmcAmbientSpawns` | The same, per faction.                                                                                                       |
| `canMobsDamageVehicles`                                | Whether mobs can damage vehicles.                                                                                            |

Whether ground vehicles, helicopters and planes show up in events are settings, not gamerules: **Ground Vehicles In Events**, **Helicopters In Events** and **Planes In Events**.

***

## Pools, armor and loadouts

`/sewv pool` (or **Tools**, then **Vehicle Pools**) is the per-world list of what each faction can spawn, in these categories: **Ground**, **Surface**, **Rotor**, **Planes**, **TOW / AT**, **Mortars**, **Grenades** and **Mines**. Grenades and mines are items the soldiers carry, not things that spawn on their own.

Spawns work through the whole list before repeating anything, so with eight tanks in a pool you see all eight before the first one comes back.

The left side has pack presets (Superb Warfare, Frontline Combat Pack, Limitless Vehicles, DragonRise Modern and Historical, and others that are detected). **None / Add / Replace** decides whether a preset adds to the current list or replaces it.

`/sewv pool misc` holds the name clues that tell the mod which vehicles are IFVs, troop carriers, anti-air, missile systems or artillery, and which aircraft weapons are missiles, bombs, rockets or guns. It also holds **RU / US / PMC Armor**: each piece goes on whichever slot it belongs to, and only if that slot is empty. Pieces for the same slot are alternatives picked at random.

`/sewv pool weapons` is the soldier loadout editor, with an export per faction if you want a file.

There is also a **Vehicle Pool Clipboard** item for operators that opens the same editor.

***

## Target priority

`/sewv targetpriority` (or **Tools**, then **Target Priority**) sets who each faction shoots first. Every faction has two lists:

* **Priority**: targets in order, top row first. A target lower down still wins when it is much closer; **Target Priority Weight** sets how much closer. Anything not listed comes last.
* **Excluded**: never targeted. Soldiers, players and crewed vehicles always follow faction rules, so they cannot be excluded.

A row can be a single entity, a whole mod (`@modid`), a mob category (`cat:`), a tag (`#`) or one of the built-in groups: **Hard armour**, **Light armour**, **Unarmoured vehicles**, **Emplacements**, **Aircraft**, **Heavy creatures**, **Troops** and **Players**. The armour groups are judged by the shooter's own weapons, so "hard armour" means a vehicle its machine gun cannot scratch. A row shown in yellow matches nothing installed right now and starts working once that mod is added.

By default Tripods and the nastiest Spore creatures come first, then armour, other vehicles, emplacements and big creatures, then troops and players, then aircraft. Direct orders, returning fire and fire missions still come before the list.

***

## A slow server?

The mod can get heavy in big fights. If you do not use a feature, turn it off.

* Keep **Unit AI LOD** on (the default). Soldiers far from every player think less often: full rate within 128 blocks, slowest past 256. Distant fights play out a little slower for both sides, which nobody is around to notice. Vehicle crews, your PMCs, mortar crews and anyone boarding or escorting are never slowed, and a slowed soldier wakes up the moment it gets hurt or spots someone new.
* Turn off the command system or platoons if you do not use coordinated plays.
* Raise the map sync interval, and turn off map infantry markers if you do not need them.
* Raise the vehicle target scan interval.
* On the client, **Embeddium** also skips drawing soldiers and vehicles hidden behind terrain (on by default, in the Compat settings).
* Disable world events you do not care about. Easy Mode does a lot of this in one click.
* Turn off mortar, helicopter, plane or artillery chunk loading if you do not need long-range missions to keep running. If you keep it, the **Chunk tickets** settings already skip it while a player is close enough to keep the chunk running anyway.
* On flat or open maps, set `enableLadderFallback = false` in `config/sem-common.toml`. Simple Enemy Mod's ladder search gets expensive in big battles. The mod reminds you in chat when you join while it is on (turn off **Join Lag Tip** to stop that).

***

## Related

- [[Home]] for "my settings will not stick"
- [[Commands]] for `/sewv debug StartConfigFix` and `dump`
- [[World Events]] for which switches control which fights
- [[Spawn Zones and Radar]] for zone settings
