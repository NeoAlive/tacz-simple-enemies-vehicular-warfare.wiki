# PMC Units

Your player-owned army. For install order see [[Getting Started]]. For map orders see [[Compat and Addons]] and [[Territory and Advance]].

## Recruitment

Craft a **Recruitment Bench** from [TACZ: Simple Enemy Mod](https://github.com/NekoYuni/Simple-Enemy-Mod-Public). Spend emeralds. Recruit at least one PMC.

<img width="1920" height="500" alt="2026-07-23_14 38 26" src="https://github.com/user-attachments/assets/752989e3-240d-47b3-978f-89eb67c5be3f" />

## Items

Different items, different jobs. Use them for what they are actually for.

| Item | What it is for |
| --- | --- |
| **Tactical Data Terminal** | Carry it and the Quick Command Wheel opens. Left-click it for your company identity. |
| **Handheld Radio** | Call fire missions. Planes need this if you want them to bomb on command. |
| **Doctrine Ledger** | Nudge your company toward aggressive or cautious. |
| **Medal of Honor** | Promote a PMC into a **PMC Commander**. |
| **Lock** | Tag a vehicle so RU and US infantry will not hijack it. Players and PMC units still can. |
| **PMC Helmet MICH** | A helmet. Looks the part. |

***

## Tactical Data Terminal (TDT)

<img width="333" height="540" alt="SEM Command Menu" src="https://github.com/user-attachments/assets/e5c3f4db-6c08-47f3-994c-02ee99d76c50" />

_SEM Command Menu_

Simple Enemy Mod's menu (often **Ctrl + C**) still works up close. Combined Arms keeps those compatible.

The terminal used to be a big order screen with tabs. Every one of those orders moved to the **Quick Command Wheel**, so the terminal is now two things: the key that unlocks the wheel, and your **PMC Identity** screen. No terminal in your inventory, no wheel.

<!-- Old order-screen screenshot, kept for reference until a new Identity screenshot is uploaded.
<img width="555" height="800" alt="TDT GUI" src="https://github.com/user-attachments/assets/b02365dc-6c08-47f3-994c-02ee99d76c50" />
-->

Press **G**, or left-click the item, to open Identity. It works while you are seated in a vehicle.

* Set a **PMC Company** name (second name line). Apply updates existing units.
* Pick a **Logo Pool** and logo. Captured vehicles can get that stamp.
* Full-name pools affect **future** recruits only.

***

## Quick Command Wheel

Hold **comma** (`,`) with a terminal in your inventory. Left-click confirms. Right-click backs out. Let go of comma to close. It works from a vehicle seat too.

This is where every order lives now, so it is worth learning the wedges:

* **General** - Follow, Hold, Move To, Attack That, Cease Fire, Free Fire, Escort, Set Guard, Reach Guard. **Revive Call** shows up if PlayerRevive is installed.
* **Crew** - Board, Board as Passenger, Board Queued, Dismount, Bail Out, Tow.
* **Land** - Entrench, Refill, Route to FOB.
* **Air** - Takeoff / Retrim, Landing (planes), Land at Helipad, Emergency Land, Rappel Crew, Rappel Self, Paratroop.
* **Procedures** - Evacuation, Search & Destroy, Patrol, Dismiss.
* **Formation** - Wedge, Column, Line, Echelon L, Echelon R.
* **Platoon** - Join Platoon, Exit Platoon, Toggle Orders.
* **Support** - Carpet Bomb, Anti Ground Missile, Cannon, Artillery Fire, Mortar Shelling. Only appears if you have a radio (or you are in creative).
* **Select** - Only appears when there is somebody to pick. See below.
* **Cancel**

### Who gets the order

With nothing selected, an order goes to the PMCs near you. That is how the wheel always worked. The moment you select someone, the order goes to exactly those units instead, however far away they are.

While the wheel is open, **A** selects everyone (press it again to clear), **N** clears the selection, and **L** starts **Live Select**. Live Select closes the wheel. Left-click your units or crewed vehicles in the world, then right-click to confirm. Open the wheel again and your orders go to them. The **Select** wedge picks whole groups instead, one entry per platoon and one per kind of vehicle around you. It stays open when you click, so you can tick several groups and then back out to give the order. The selection bar on the wheel always tells you which of the two you are about to order: your selection, or whoever is nearby.

<!-- Old TDT selection ribbon screenshot. The ribbon is gone (A / N / L and the Select wedge replace it).
<img width="708" height="166" alt="TDT selection ribbon" src="https://github.com/user-attachments/assets/3b9f68cb-ad24-44f4-8927-22f5cda639d0" />
-->

Selecting a gunner or a passenger orders the vehicle they are riding in. You do not have to hunt for the driver.

### Crew orders

**Board** sends on-foot PMCs into the vehicle you are looking at (a mortar or a TOW works too). **Board as Passenger** does the same but leaves the driver seat alone, which is what you want if you plan to drive. **Board Queued** is the "look at several hulls, then send people" version. **Dismount** gets them out. **Bail Out** is not a calm dismount: everyone grabs a parachute and jumps clear.

**Tow** arms a pick. Left-click the stuck vehicle, then left-click the one that will pull it. Emplacements and aircraft cannot tow.

### Orders that need a click

**Escort** and **Set Guard** arm a pick too. For Escort, left-click the vehicle they should stick beside. For Set Guard, left-click the block the vehicle crews should remember as their guard post. **Reach Guard** sends them back there later and they hold. Right-click cancels any pick. Guard posts are for vehicle crews.

### Area tasks

**Patrol** wanders a radius around you. **Search & Destroy** hunts hostiles inside a radius, each unit taking its own slice, and the first contact pulls the whole group onto that target. Both now work for infantry on foot, ground vehicles and helicopters. Helicopters fly the same waypoints and hover at each one, and a parked helicopter takes off by itself. Planes stay out of it.

Hover Patrol or Search & Destroy and **Ctrl + scroll** to change the radius. Default is **256** blocks, anywhere from 48 to 1024. Hold Shift as well for bigger steps.

**Dismiss** clears patrol, search, entrench, and cruise. This is **not** vehicle dismount.

Cruise is a route you plot on [[Compat and Addons|Xaero's World Map]], for ground crews only.

### Air

**Takeoff / Retrim** works for helicopters and planes. Hover it and **Ctrl + scroll** to set the cruise height, between 30 and 50 blocks (default **35**). Press it again to retrim someone already flying.

**Landing** sends planes to the nearest cleared runway. Aim at a distant airfield if you want that one instead. **Land at Helipad** does the same for helicopters with a cleared pad. **Emergency Land** puts them down on nearby flat ground. Ugly, but they get down.

**Rappel Crew** has a helicopter drop the passengers who are not the crew (or everyone aboard your own helicopter, if you fly it and the setting allows). **Rappel Self** is you going down the rope. **Paratroop** drops the same seats with parachutes while the pilot and gunners stay aboard.

Do not send a helicopter to a runway. Do not send a plane to a helipad. They will refuse.

### Platoon

**Join Platoon** asks you to click a Commander after picking the units. **Exit Platoon** takes them out. **Toggle Orders** lets the Commander start handing out its own standing orders, or stops it.

### Cancel

**Cancel** drops whoever it reaches back to Free Fire. Area tasks, boarding, entrenching, escort, tows and fire missions all get cleared. Nobody is dismounted. With nothing selected it also stands down every fire mission you called within radio range, so an artillery battery that is still shelling a grid you no longer care about actually stops.

### Queue

Middle-click or Tab turns queue mode on. Orders line up instead of firing one at a time. Scroll down skips the current step. Support shots do not wait in line. They go out immediately.

Units you posted on a [[Territory and Advance|territory front]] will not answer the wheel. That is on purpose. They belong to the map tools until you pull them off.

### Formations

Open the Formation wedge. A white outline shows how the group will sit.

* **Scroll** stretches length.
* **Shift + Scroll** stretches width.
* **Ctrl + Scroll** filters Infantry / Ground / Ship.
* **Hold Alt** plants the formation where you stand instead of following you.

They line up on the way you are looking, snapped to the nearest 45 degrees. Everyone in the order has to be the same kind of thing. All on foot. All ground vehicles. All ships. Mix them and it fails. Helicopters and planes cannot join this. If bodies overlap, grow width or length.

When someone dies or hops out, the rest close the gap on their own.

***

## Handheld Radio

<img width="500" height="500" alt="Handheld Radio" src="https://github.com/user-attachments/assets/49643c9e-ebe2-420c-8f15-e23076e802fa" />

Pick a **frequency**:

* **MORTAR**
* **TOW**
* **ARTILLERY**
* **AIR**

Then pick a target mode:

* **ENTITY** works for every band.
* **POSITION** works for mortar, artillery, and air.
* **DELAY** is mortar only. On the wheel, hover Mortar Shelling and **Ctrl + scroll** to change the wait.
* **ORDNANCE** is air only (or leave AUTO).

Press **Call Mission**. Follow the action-bar prompts. Sneak-use stands the mission down.

Hold **Z** with the radio out to zoom and rangefind. Scroll to change magnification.

A PMC carrying a radio will phone in contacts on its own. More detail: [[Emplacements and Radio]].

***

## Support roles

PMC roles come from what they are holding. They are not separate unit types. A "medic" who picks up a rifle is a rifleman again.

| Holding | Role |
| --- | --- |
| Medical kit | **Medic**. Heals allies when nobody is in a fight. |
| Repair tool | **Mechanical engineer**. Repairs vehicles. Shoots infantry if they have a sidearm. |
| Military shovel | **Combat engineer**. Digs foxholes. Fights with a sidearm. |
| Handheld Radio | Can designate fire missions. |

With **PlayerRevive** installed, PMCs can go **downed** instead of dying. Allied medics or you can revive them. While **you** are downed, the wheel's **Revive Call** sends the nearest owned PMC to help.

***

## Notifications

Tickets stack near the top of the screen. Newest on top. Older ones peek out underneath.

You will see PMC deaths, vehicles dying, ammo running out, and world events with a name and coordinates. Event tickets are blue for the usual fights and red for the ones that come at you (shelling, invasion, a derelict sitting on your lawn).

Order replies are short now. They name who you ordered and what they are doing, and a refusal tells you why nobody moved.

How long they stay and how many show at once is under Overlay in [[Configuration]]. There is a **Dismiss HUD Notification** key. It starts unbound.

***

## Also useful

- [[Vehicles and Crew]] once they are mounted
- [[Fortifications]] for digging in
- [[Forward Operating Base]] for a private base
- [[Commands]] for `/sewv spawn pmc …`
