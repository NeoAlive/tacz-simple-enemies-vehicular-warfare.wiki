# Commands

Most Combined Arms tools live under **`/sewv`**. You do not need this page for normal play; settings are under ESC, **Combined Arms Settings**, or `/sewv configui`.

`/sewv status` is the one regular players actually use. It lists your nearby PMCs and what each is doing (escorting, manning a mortar, patrolling, holding formation and so on).

***

## Spawn

Operators only.

```
/sewv spawn <faction> <type> [pos] [vehicleId]
```

Factions: `ru`, `us`, `pmc`.

| Type | What it spawns |
| --- | --- |
| `ground` | Tanks, IFVs, trucks. Placed on the ground. |
| `surface` | Boats. Finds water on its own. |
| `rotor` | Helicopters. |
| `plane` | Planes. |
| `mortar` | A mortar and its crew. |
| `tow` | A TOW and its crew. |

The last argument suggests ids from that faction's pool, and the id has to be in the pool.

```
/sewv spawn us ground
/sewv spawn us ground superbwarfare:lav_150
/sewv spawn ru mortar ~ ~ ~
```

Support units take no vehicle id:

* `ru` and `us`: `medic`, `engineer`, `combatengineer`
* `pmc`: `commander` (owned by you if you run it as a player)

PMC medics and engineers are not spawn types. Hand a PMC the tool instead (see [[PMC Units]]).

This command ignores the grace period and the ambient spawn switch, but it does respect no-spawn zones. If a spawn fails, it tells you why: no room, no water, chunk not loaded, a no-spawn zone, the vehicle does not take NPC crews, and so on.

***

## Pools and targeting

Operators only.

```
/sewv pool
/sewv pool vehicles
/sewv pool misc
/sewv pool weapons
/sewv pool weapons export <ru|us|pmc>
/sewv targetpriority
```

`pool` and `pool vehicles` open the per-world vehicle editor. `misc` is the vehicle class clues and the armor lists. `weapons` is soldier loadouts. `targetpriority` sets who each faction shoots first and who it never shoots (see [[Configuration]]). It replaces the old `targetingAllow`.

***

## Doctrine

```
/sewv doctrine show
/sewv doctrine show <player>
/sewv doctrine set <player> <values>
```

`show` prints your own doctrine and ledger budget; anyone can run it. Showing someone else's, or setting one, is for operators. `set` takes the eight trait values from -5 to 5, separated by commas, in the ledger's order. See [[PMC Units]].

***

## Grace period

```
/sewv graceperiod query
/sewv graceperiod start <days>
/sewv graceperiod start <amount> ticks
/sewv graceperiod stop
```

`query` is open to everyone, the rest are for operators. See [[Configuration]].

***

## Spawn zones

Operators only. Stand in the chunk you want to change.

```
/sewv zones add <prioritization|nozone>
/sewv zones remove <prioritization|nozone>
/sewv debug removeSpawnZones <all|nearby|all_prioritization|all_nozones>
```

These only touch hand-made zones. Zones from a powered FPAS stay until the FPAS is broken or loses power. See [[Spawn Zones and Radar]].

***

## Diplomacy

Sets whether PMC companies shoot each other. Player entries work on their own; party entries need **Open Parties and Claims**. Needs operator permission unless the server turns that off.

```
/sewv diplomacy list
/sewv diplomacy add <ally|enemy> player <name>
/sewv diplomacy add <ally|enemy> faction <party>
/sewv diplomacy remove player <name>
/sewv diplomacy remove faction <party>
/sewv diplomacy pair <ally|enemy|neutral> <player|faction> <a> <player|faction> <b>
```

`add` and `remove` set you against someone else, so run them as a player. `pair` sets any two names and works from the console. Put names with spaces in quotes. More in [[Compat and Addons]].

***

## Invasion mode

```
/sewv invasion start
/sewv invasion start <seconds>
/sewv invasion stop
/sewv invasion status
```

`<seconds>` (30 to 86400) gives the match a time limit; leave it out for none. `status` shows the time left. See [[Invasion Mode]] for how a timed match is decided.

If a match gets stuck:

```
/sewv debug InvasionForceEnd
/sewv debug InvasionResetTeamBlockCounter
/sewv debug InvasionResetAllPoints
```

***

## Cleanup

Operators only. Removes Superb Warfare, Simple Enemy Mod and addon combat entities. Players are never removed.

```
/sewv debug cleanup all
/sewv debug cleanup nearby
/sewv debug cleanup target
```

`all` covers every loaded dimension, `nearby` four chunks around you, and `target` whatever you are looking at. Useful after a stuck event or a test world that got noisy, not as a survival tool.

***

## Broken lighting

Superb Warfare's muzzle flashes and explosions can occasionally leave light stuck in the world.

```
/sewv relight [radius]
/sewvc relight [radius]
```

`/sewv relight` fixes saved light in the chunks around you (operators, or the owner of a singleplayer world). `/sewvc relight` only refreshes what your own client shows.

***

## Bug reports

When filing an issue, please include the file from **`/sewv debug dump`**, your `latest.log`, and the config file if it looks settings-related. It helps a lot.

`/sewv debug StartConfigFix` tries to clear out old config files that stop settings from saving. `/sewv debug perf` prints a quick performance summary, useful when reporting lag.

***

## SEM events

Combined Arms events also show up in Simple Enemy Mod's own event commands, because they are added to SEM's event list.

***

## Related

- [[Getting Started]]
- [[Configuration]]
- [[Invasion Mode]]
- [[Territory and Advance]] (its tools are on the map, not in this list)
