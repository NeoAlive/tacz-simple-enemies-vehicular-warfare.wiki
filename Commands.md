# Commands

Most Combined Arms tools hang under **`/sewv`**. You do not need this page for a normal session. Settings are `/sewv configui` or ESC > **Combined Arms Configuration**.

`/sewv status` is the one regular players actually use. It lists your nearby PMCs and what they are doing.

***

## Spawn

for OPed players

```
/sewv spawn <faction> <type> [pos] [vehicleId]
```

Factions: `ru` | `us` | `pmc`

Types:

| Type | What it spawns |
| --- | --- |
| `ground` | Tanks, IFVs, trucks. Snaps to the ground. |
| `surface` | Boats. Finds water. |
| `rotor` | Helicopters. |
| `plane` | Fixed-wing. |
| `mortar` | A mortar and its crew. |
| `tow` | A TOW and its crew. |

The old words (`tank` / `ship` / `heli`) are gone. Use the table.

Tab-complete on the last argument suggests ids from that faction's world pool. The id has to be in the pool.

```
/sewv spawn us ground
/sewv spawn us ground superbwarfare:lav_150
/sewv spawn ru mortar ~ ~ ~
```

Support units (no vehicle id):

* `ru` / `us`: `medic`, `engineer`, `combatengineer`
* `pmc`: `commander` (owned by you if you are a player)

PMC medic / engineer / combat engineer are not spawn types. Hand them the tool.

This command ignores grace period and the ambient spawn switch.

***

## Pools and targeting

```
/sewv pool
/sewv pool vehicles
/sewv pool misc
/sewv pool weapons
/sewv pool weapons export <ru|us|pmc>
/sewv targetingAllow
```

`pool` and `pool vehicles` open the per-world vehicle editor. `misc` is class cues and armor lists. `weapons` is unit loadouts. `targetingAllow` is who each faction is allowed to shoot.

***

## Grace period

```
/sewv graceperiod query
/sewv graceperiod start 5
/sewv graceperiod start 12000 ticks
/sewv graceperiod stop
```

`query` is for anyone. The rest are ops. See [[Configuration]].

***

## Diplomacy

Ops. Marks whether PMC companies shoot each other. Player entries work on their own. Faction (party) entries need **Open Parties and Claims**.

```
/sewv diplomacy list
/sewv diplomacy add <ally|enemy> player <name>
/sewv diplomacy add <ally|enemy> faction <party…>
/sewv diplomacy remove player <name>
/sewv diplomacy remove faction <party…>
/sewv diplomacy pair <ally|enemy|neutral> <player|faction> <a> <player|faction> <b>
```

`add` and `remove` set you against someone else, so run them as a player. `pair` sets any two names and works from the console. Names with spaces go in quotes. More on how it plays: [[Compat and Addons]].

***

## Invasion mode

```
/sewv invasion start
/sewv invasion start <seconds>
/sewv invasion stop
/sewv invasion status
```

`<seconds>` (30 to 86400) gives the match a time limit. Leave it out for no limit. `status` shows the time left. See [[Invasion Mode]] for how a timed match is decided.

Debug leftovers if a match wedges:

```
/sewv debug InvasionForceEnd
/sewv debug InvasionResetTeamBlockCounter
/sewv debug InvasionResetAllPoints
```

***

## Cleanup

Ops. Removes Combined Arms fight entities (Superb Warfare, SEM, the usual addons). Players are never removed.

```
/sewv debug cleanup all
/sewv debug cleanup nearby
/sewv debug cleanup target
```

`all` is every loaded dimension. `nearby` is four chunks around you. `target` is whatever you are looking at (player only).

Useful after a stuck event or a test world that got noisy. Not a survival tool.

***

## Config repair and dumps

When filing issues: include **`/sewv debug dump`**, `latest.log`, and the relevant toml if the bug looks config-related. I'd appreciate them very much.

`/sewv debug StartConfigFix` tries to unstick leftover config files.

***

## SEM events

Combined Arms events also appear in Simple Enemy Mod's event tools (for example `/sem event [EVENT NAME] spawn`) because they register through SEM's event system.

***

## Related

- [[Getting Started]]
- [[Configuration]]
- [[Invasion Mode]]
- [[Territory and Advance]] (the player tools are on the map, not in this command list)
