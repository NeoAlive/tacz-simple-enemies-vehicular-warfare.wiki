# Commands

Most Combined Arms tools hang under **`/sewv`**. It's most commonly used for debug and is not needed in most cases.

Players who only need settings can use:

```
/sewv configui
```

Or press ESC and open **Combined Arms Configuration**.

***

## Spawn

You can decide to spawn specific roots: `ru` | `us` | `pmc`

```
/sewv spawn <faction> tank [pos] [vehicleId]
/sewv spawn <faction> ship [pos] [vehicleId]
/sewv spawn <faction> plane [pos] [vehicleId]
/sewv spawn <faction> heli [pos] [vehicleId]
/sewv spawn <faction> mortar [pos] [vehicleId]
/sewv spawn <faction> tow [pos] [vehicleId]
```

though `medic`, `engineer`, `combatengineer` remain only for RU/US, Commander, of course, remains for PMC only

***

## Status and pools

```
/sewv status
/sewv pool
/sewv pool vehicles
/sewv pool misc
/sewv targetPriority …
/sewv targeting …
```

`/sewv pool` opens the per-world vehicle pool editor. `targetPriority` and `targeting` open the same target priority editor.

***

## Diplomacy

For the following commands **Open Parties and Claims** is required. It is a native tool that lets you define wether or not PMCs should attack each other or not. 

```
/sewv diplomacy list 
/sewv diplomacy add <ally|enemy> <faction…>
/sewv diplomacy remove <faction…>
```

***

## Invasion mode

Invasion mode serves as an utility tool for servers, it allows you to run a War Thunder style match.

```
/sewv invasion start
/sewv invasion stop
/sewv invasion status
```

The following tools are to be used for debugging purposes and do exactly what they say. 

```
/sewv debug InvasionForceEnd 
/sewv debug InvasionResetTeamBlockCounter 
/sewv debug InvasionResetAllPoints
```

***

When filing issues: include **`/sewv debug dump`**, `latest.log`, and the relevant toml if the bug looks config-related, i'd appreciate them very much.

***

## SEM events

Combined Arms events also appear in Simple Enemy Mod's event tools (for example `/sem event [EVENT NAME] spawn`) because they register through SEM's event system.

***

## Related

- [[Getting Started]]
- [[Configuration]]
- [[Forward Operating Base]] for `/give` of FOB blocks
- [[Invasion Mode]]
