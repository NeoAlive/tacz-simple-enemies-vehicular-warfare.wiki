# Basics
## Recruitment
To start building your own army you need to craft a **Recruitment Bench** from [TACZ: Simple Enemy Mod](https://github.com/NekoYuni/Simple-Enemy-Mod-Public), interact with it using a handful of emeralds, and recruit at least one PMC, or install [PMC Structures](https://www.curseforge.com/minecraft/mc-mods/pmc-structures) to have PMC units spawn naturally in your world! (see more in the compat section)

<img width="1920" height="500" alt="2026-07-23_14 38 26" src="https://github.com/user-attachments/assets/752989e3-240d-47b3-978f-89eb67c5be3f" />

## Items
All items in this mod (except the Vehicle Pool Clipboard, used for debugging) exist to dispatch controls to your units.

### Tactical Data Terminal (TDT)
<img width="333" height="540" alt="immagine" src="https://github.com/user-attachments/assets/e5c3f4db-6c08-47f3-994c-02ee99d76c50" />
_SEM Command Menu_

You can use the SEM menu (Default: CTRL + C), which works perfectly fine, to dispatch orders at close distance, all commands should be compatible. The native way to dispatch commands is using the Tactical Data Terminal (TDT) item, which adds more orders on top of the existing ones.

<img width="555" height="800" alt="immagine" src="https://github.com/user-attachments/assets/b02365dc-8257-491f-b7b7-61bf4f9b331f" />
_Tactical Data Terminal GUI_

The TDT is divided into several columns, ordered by type.
* **ORDERS** - For regular SEM orders.
* **CREW** - For collective, generic vehicle orders.
* **AREA** - For area control.
* **AIR** - Self-descriptive, controls for air.
* **FORM** - Vehicle/infantry formations.

***

Orders description:

**ORDERS**
* _Hold Position_ - Stops the unit from moving completely and holds position until **Free Fire** is ordered.
* _Move To..._ - Lets you define a position for units to travel to.
* _Cease Fire_ - Stops aggroing.
* _Free Fire_ - Self-descriptive; also used to undo some persistent orders.
* _Attack That_ - Manually define targets to aggro.
* _Follow Me_ - Follows the player.

**CREW**
* _Board Vehicle_ - Selected units will board a vehicle.
* _Dismount_ - Selected units will dismount a vehicle.
* _Set Guard_ - Lets you DEFINE a position your units will remember and automatically engage Hold Position at.
* _Reach Guard_ - Lets your guards REACH the position set by Set Guard.
* _Escort_ - Same as Follow Me, but delegated to other entities (e.g. selected tanks will follow an entity).
* _Board as Passenger_ - Units will travel to a vehicle and board after you.

**AREA**
* _Patrol_ - Units patrol a defined radius (default 256 blocks) around a set point and roll position after a random amount of time.
* _Search & Destroy_ - Units actively search and engage hostiles within a defined radius (default 256 blocks).
* _Entrench_ - Allows you to select built trenches or foxholes and assign your units there.
* _Dismiss_ - Dismiss units from persistent orders (e.g. Search and destroy, Entrench, Patrol, Cruise, etc.)

**AIR**
* _Takeoff/Refresh altitude_ - Triggers Take off sequences for Helicopters and Planes and defines Altitude (HELICOPTERS ONLY, Default 35 blocks)
* _Land_ - Orders Helicopters/Airplanes to land
* _Rappel_ - Orders helicopters to quickly dismount all passenger units into the ground.

**FORM**
* _Self Descriptive Entries_

For more orders, see the Compat section.

For selecting units, you may use the distinctive ribbon at the bottom of the GUI

<img width="708" height="166" alt="immagine" src="https://github.com/user-attachments/assets/3b9f68cb-ad24-44f4-8927-22f5cda639d0" />

"All" button allows you to select ALL the individual units within range (deselect with NONE), you may also click the unit icon (note: icon depends on what type of vehicle they're driving/piloting, x1 means there are 1 units assigned to the vehicle; it does NOT mean there is 1 plane). Click "Live Sel" to visually select your units in-world.  

### Handheld Radio
<img width="500" height="500" alt="immagine" src="https://github.com/user-attachments/assets/49643c9e-ebe2-420c-8f15-e23076e802fa" />

You may use the Handheld Radio to call in attacks from emplacements or CAS at a configurable distance, for example:
* **Mortars**
* **TOWs**
* **FCP Mortars**
* **Artillery (e.g. PLZ-05)**
* **Aircraft**

To use a Handheld Radio, select the **frequency** _(defines which category of emplacements/units you want to communicate with)_ and define the TARGET, ENTITY lets you select tanks, vehicles, infantry, or entities in general. POSITION is exclusive to AIR and MORTAR, and lets you select a block instead. You may also optionally define DELAY (exclusive to MORTAR, the amount of time a mortar waits before firing shells). "Call Mission" confirms your configuration and selects the block you're pointing at (for POSITION targets), or lets you select entities (for ENTITY targets) by following the Action Bar instructions:

<img width="1044" height="100" alt="immagine" src="https://github.com/user-attachments/assets/e14e347f-99f6-4912-8eab-381190fc7d2f" />

For AIR vehicles, ORDNANCE will allow you to select the specific ordnance the air vehicle will engage with. leave AUTO for a random roll.

TIP: vehicles can also call for mortar/TOW support if they have a Handheld Radio in inventory
