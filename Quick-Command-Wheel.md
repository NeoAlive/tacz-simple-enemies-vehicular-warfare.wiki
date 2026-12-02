# Quick Command Wheel

Every order you give your PMCs lives on this wheel. It needs a **Tactical Data Terminal** somewhere in your inventory.

Hold **comma** (`,`) to open it. Point at a group and left-click to open it, left-click an order to give it, right-click to go back. Let go of comma to close. It works from a vehicle seat too.

The bottom-right corner always lists what each input does on the page you are looking at, so you do not have to memorise this page. Hold **Ctrl** over any entry for a short description of what it does.

***

## Who gets the order

With nothing selected, an order goes to your PMCs near you. Once you select someone, orders go to exactly those units instead, however far away they are. The bar on the wheel always tells you which of the two is about to happen.

While the wheel is open:

* **A** selects everyone. Press it again to clear.
* **N** clears the selection.
* **L** starts **Live Select**. The wheel closes; left-click your units or crewed vehicles in the world, then right-click to confirm.
* The **Select** group picks whole groups at once, one entry per platoon and one per kind of vehicle or unit around you (armour, helicopters, medics and so on). It stays open while you click, so you can tick several and then back out to give the order.

Selecting a gunner or a passenger orders the vehicle they ride in. You do not have to hunt for the driver.

***

## Values and the queue

Some orders carry a value, like a radius or an altitude. Hover them and **scroll** to change it. **Shift + scroll** takes bigger steps where that makes sense.

**Tab** or a middle click turns the queue on. Orders then line up and run one after another instead of replacing each other. While the queue has something in it, scrolling down over an order with no value skips the step that is running. Support calls never wait in line.

Units you posted on a [[Territory and Advance|territory front]], or that are under [[Forward Operating Base|FOB command]], do not answer the wheel. They belong to those systems until you pull them off.

***

## General

| Order | What happens |
| --- | --- |
| **Follow** | They stay on you and fight from where they stand instead of chasing every contact across the map. |
| **Hold** | They stop and hold that ground. They shoot whatever comes into view, but nobody leaves. |
| **Move To** | Close the wheel and click a spot. They go there and wait. |
| **Attack That** | Close the wheel and click a target. Everyone turns their fire on it until it is down. |
| **Suppress There** | They pour fire on the block under your crosshair for about 15 seconds, even if they cannot see anyone. Works for PMCs on foot with a gun and for vehicles with a machine gun. You get one report at the end with the rounds fired. |
| **Cease Fire** | Weapons tight. Nobody shoots, not even back. Scroll to set a time (10 to 120 seconds) after which they go back to their previous order, or leave it until you say otherwise. |
| **Free Fire** | Weapons free. They pick their own targets. |
| **Escort** | Close the wheel and click a vehicle. Your infantry walks beside it as bodyguards and fights from there. |
| **Set Guard** | Close the wheel and click a block. Your vehicles remember it as their guard post. |
| **Reach Guard** | Your vehicles drive back to their guard post and hold it. |
| **Revive Call** | Only with PlayerRevive. While you are down, the nearest PMC on foot comes to get you up. |

Right-click cancels any order that is waiting for a click.

## Crew

| Order | What happens |
| --- | --- |
| **Board** | Look at a vehicle and they climb in. Look at nothing and they spread across the free seats nearby, mortars and launchers included. |
| **Board as Passenger** | They walk up to the vehicle you are looking at and wait beside it, so you get first pick of seat. |
| **Board Queued** | Once you are seated, this waves in the squad waiting outside. |
| **Dismount** | Everyone climbs out and stands by. |
| **Bail Out** | Not a calm dismount. Crews abandon their vehicles at once, and anyone in the air takes a parachute. |
| **Tow** | Close the wheel, click the stuck or wrecked vehicle, then click the one that will pull it. Emplacements, aircraft, mortars and artillery cannot tow or be towed. |

## Land

| Order | What happens |
| --- | --- |
| **Entrench** | They take the trench or sandbags under your crosshair. Aim at nothing and they fill the nearest trench line. |
| **Scavenge** | Units on foot restock from what is lying around. See below. |
| **Route to FOB** | Everyone assigned to your FOB heads home. |
| **Search Equipment** | Scroll to pick a role. They go looking for that role's gear on the ground or in nearby chests and pick it up. |
| **Swap To** | Scroll to pick a role. They switch to it using the gear they already carry. |
| **Deploy Equipment** | Units carrying a packed mortar or TOW set it down where they stand, facing the enemy. Scroll to choose whether they also crew it. |
| **Deploy Minefield** | Combat engineers (shovel in hand) lay the mines they carry between you and where the enemy is likely to come from. Scroll to pick the mine, **Alt + scroll** for the shape. See [[Fortifications]]. |

### Scavenge

Scavenge works in stages. Your units first look for ammunition for their own guns, then for emplacements and mines, then for grenades, medical kits, shovels, repair tools and radios. They search chests, your FOB stockpile, items on the ground and bodies (with the Corpse mod), and they pack up unmanned mortars and TOWs into items they can carry. A dropped gun gives up the rounds left in its magazine.

They split the sources between them, so the whole squad does not pile onto one chest. They never take from another player's claim or from a locked emplacement, and anyone whose pockets are already full stays put. You get one summary at the end listing what was found.

Swapping worn armor for better pieces is a fourth stage, off by default (**Scavenge Armor** in the settings).

## Air

| Order | What happens |
| --- | --- |
| **Takeoff / Retrim** | Helicopters and planes take off and climb to the altitude you scroll in (30 to 50 blocks, default 35). Use it again on aircraft already flying to change their height. |
| **Landing** | Planes land on the nearest cleared runway. Aim at a distant airfield to pick that one. |
| **Land at Helipad** | Helicopters set down on the nearest free, cleared helipad. |
| **Emergency Land** | They put down right now, wherever they can. |
| **Rappel Crew** | A hovering helicopter lowers its passengers on ropes. Pilot and gunners stay aboard. |
| **Rappel Self** | You slide down a rope from the helicopter you are in. |
| **Paratroop** | The troops in the back jump with parachutes. Pilot and gunners stay with the aircraft. |
| **Airplane Mode** | Scroll to pick, click to apply. **CAS** goes after ground units, ships, helicopters and emplacements. **Fighter** goes after other planes only. **Auto** lets the crew decide. It stays set until you change it. |

Do not send a helicopter to a runway or a plane to a helipad. They will refuse.

## Procedures

| Order | What happens |
| --- | --- |
| **Evacuation** | Your helicopters fly in, land near your infantry, take everyone aboard and lift off. |
| **Search & Destroy** | They sweep the area around you once, each taking a slice. The first contact pulls the whole group onto it. |
| **Patrol** | They patrol the area around you until you call them off. |
| **Cover and Hold** | They find cover near your crosshair and fire from it. Scroll to set how long (10 to 120 seconds), or leave it at "until the next order". |
| **Dismiss** | They drop their current task (patrol, search, entrench, cruise and so on) and wait. This is not a dismount. |

Patrol and Search & Destroy work for infantry, ground vehicles and helicopters. Scroll to set the radius (48 to 1024 blocks, default 256). A parked helicopter takes off on its own when given one. Planes do not take part.

## Formation

Wedge, Column, Line, Echelon Left and Echelon Right. Hover one and a white outline shows where everyone will stand.

* **Scroll** changes the length, **Shift + scroll** the width.
* **Ctrl + scroll** picks what to form: infantry, ground vehicles or ships. Everyone in the order has to be the same kind. Aircraft cannot form up.
* **Alt + scroll** switches who leads. **PLYR.** forms around you. **UNIT.** forms around a leader chosen from the selected units (a Commander if there is one).
* **Hold Alt** (player-led only) plants the formation where you stand instead of having it follow you.

The formation faces where you are looking. When someone dies or climbs out, the rest close the gap.

A unit-led formation keeps going through your orders. Tell any member to move and the whole formation moves with its leader. Only **Cancel** or **Dismiss** breaks it up.

## Platoon

**Join Platoon** asks you to click one of your Commanders, and the units join that Commander's platoon. **Exit Platoon** takes them out again. **Toggle Orders** lets a Commander give its platoon orders on its own, or takes that back.

## Support

Shown only while you carry a **Handheld Radio** (or play in creative). These call the same missions as the radio, at whatever is under your crosshair.

* **Air: Carpet Bomb**, **Air: Anti Ground Missile** and **Air: Cannon** need a friendly aircraft already flying nearby.
* **Artillery: Fire** needs an artillery crew in range.
* **Mortar: Shelling** needs a mortar crew. Scroll to delay the first rounds.

With a bound **Signal Relay** in your inventory, the **Signal** orders appear here too. See [[Spawn Zones and Radar]].

## Cancel

Everyone it reaches drops what they are doing and goes back to Free Fire: tasks, boarding, entrenching, escort, tows and fire missions. Units posted on a territory front are taken off it too. Nobody is dismounted. With nothing selected it also calls off every fire mission you started within radio range, so a battery still shelling a grid you no longer care about actually stops.

***

## Voice orders

With **VoskLib** installed you can speak your orders instead of picking them. Speech is recognised on your own computer; nothing is sent anywhere.

The first time you start the game with VoskLib, a **Voice Order Setup** screen offers to download a small speech model for your game language (once, from alphacephei.com), lets you pick a microphone and check it with a level bar, and asks for a push to talk key. You can reopen it later from the settings home screen.

Hold the **Voice Order** key, say the order, and let go. What it heard and the order it became show on screen. A few examples:

* "follow me", "hold position", "dig in", "take cover", "mount up", "bail out"
* "tanks, move there" or "infantry, attack that": naming a group selects it first, and "here" or "there" aims at your crosshair
* "red platoon, wedge formation"
* "mortar strike", "artillery strike", "gun run" (needs a radio, like the Support group)
* "cancel" or "disregard"

Groups you can name include everyone, selected, tanks, infantry, helicopters, planes, boats, artillery, medics, engineers, and platoons by colour. Orders given by voice work exactly like the wheel, queue included.

Phrase lists exist for English, Italian, German, French, Spanish, Portuguese, Polish, Russian and Chinese. The list follows the language of the speech model you installed.

With **Simple Voice Chat** as well, the order uses Voice Chat's microphone, and other players do not hear you while you speak an order (unless you turn that on). You can also let orders be taken from whatever you say on a Handheld Radio, no key needed.

***

## Related

- [[PMC Units]] for roles and the radio
- [[World Map]] for the same orders from Xaero's map
- [[Emplacements and Radio]] for fire missions
