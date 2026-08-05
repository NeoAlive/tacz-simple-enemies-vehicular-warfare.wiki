# Basics
## Recruitment
To start building your own army you need to craft a **Recruitment Bench** from [TACZ: Simple Enemy Mod](https://github.com/NekoYuni/Simple-Enemy-Mod-Public), interact with a handful of emeralds and recruit at least one PMC, or install [PMC Structures](https://www.curseforge.com/minecraft/mc-mods/pmc-structures) to have PMC units spawn naturally in your world! (see more in compat section)

<img width="1920" height="500" alt="2026-07-23_14 38 26" src="https://github.com/user-attachments/assets/752989e3-240d-47b3-978f-89eb67c5be3f" />

## Items
All items in this mod (except for the Vehicle Pool Clipboard for debugging purposes) exist to dispatch controls to your units

### Tactical Data Terminal (TDT)

<img width="333" height="540" alt="immagine" src="https://github.com/user-attachments/assets/e5c3f4db-6c08-47f3-994c-02ee99d76c50" /> 

_SEM Command Menu_

You can use the SEM menu which works perfectly fine (Default: CTRL + C) to dispatch orders in a close distance. All commands should be compatible. The native way to dispatch command is using the Tactical Data Terminal (TDT) item which adds more orders on top of the existing ones.

<img width="1110" height="930" alt="immagine" src="https://github.com/user-attachments/assets/544c5852-4838-49f0-9611-ef9bd63915ee" />

_Tactical Data Terminal GUI in version 1.1.0, to be updated!_

The TDT is divided in various columns ordered by type.
* **Ground Column** is for Ground vehicles (e.g. Tanks, Cars, IFVs, Anti Air etc.)
* **Air Column** is dedicated to Air vehicles (Helicopters, Planes, Jets etc.)
* **Formations Column** is self-described and adds new formation on top of existing ones.

***
Orders description:

* Board Vehicle: Units recruited by the player are dispatched to board the vehicle you are pointing at
* Board As Passenger: Units will board the vehicle after you 
* Dismount: Self-Described, units within range will dismount from the vehicle.
* Escort: Allows you to point to another entity and let your units follow it.
* Patrol: Units selected will patrol a radius of blocks around you and will round robin after a while.
* Search & Destroy: Similiar to Patrol, but your units will actively seek and scan for enemies around a configurable range. 
* Dismiss: for persistent tasks (e.g. patrol, cruise, etc.) your units will stop doing what they were tasked.

* Takeoff/Refresh Altitude: Orders selected units seated in an helicopter/plane to takeoff. if it's an helicopter that has already took off it will refresh the altitude they are cruising in. This will have no effects on planes.
* Land: orders your units to land in the block you are pointing at. If you are having issues order to land multiple times.
* Rappel: Orders your helicopter to heave down and fastrope/rappel the passengers in the block you are pointing at.

* Wedge/Column/Line etc.: Self-described, Units will form in the opposite direction you're looking at. If you're looking north units will form south.

For more orders see Compat section.

### Handheld Radio

You may use the Handheld Radio to order attacks from emplacements/CAS, for example:

* **Mortars**
* **TOWs**
* **Mortars/FCP Mortars**
* **Artillery (e.g. PLZ 05)**
* **Aircraft**

To order an attack simply right-click on an **Entity** and your units, depending on their conditions (remember to refill ammo and check health/state) they will fire an attack until it is dead or you explicitly stop targeting with Shift+Right-click.




