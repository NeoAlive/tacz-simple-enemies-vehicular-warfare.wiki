# Vehicles and Crew

Combined Arms does not add its own tanks. It teaches Simple Enemy Mod units to drive and fight Superb Warfare ones (and Limitless Vehicles, if you installed that).

Your PMCs wait for orders. RU and US crews decide for themselves, and whether they are your enemies is up to Simple Enemy Mod's own faction settings.

Lock a hull with the **Vehicle Lock** if you do not want the other factions stealing it.

***

## Who can use your vehicles

Your vehicles are yours. Players on your scoreboard team can also get in, open them and order your PMCs into them. Players you are allied with through [[Compat and Addons|diplomacy]] can too, but only if the server turns on **Vehicle sharing with allies** and both of you have declared the alliance. Until the other side declares it as well, you are told your vehicles stay locked to them.

Assigning a vehicle to a FOB or packing an emplacement away is always for the owner only.

***

## Ground

Ground crews drive on land, fight at a sensible range, and flank or fall back when they are getting wrecked. They read the ground: they pick firing spots, go hull-down behind ridges where they can, and prefer routes that keep them out of sight of known anti-tank weapons. A badly damaged vehicle drives slower.

They also drive like crews. When the place they need to be is behind them and close, they back up instead of turning round, and a wheeled vehicle (which turns slowly) does this more than a tank (which pivots on the spot). When they fall back from a threat they reverse away with the front armour still facing it, and when an enemy gets too close they back off or hold nose-on rather than turning tail.

Gunners use the weapon meant for the target. Infantry gets the coaxial machine gun, or canister up close. Tanks get a round that actually penetrates them, then a missile, then HEAT. Light vehicles and tough creatures get HE. A crew does not waste a reload swapping rounds when the gun is already loaded with something that works, and they skip rounds that would do nothing against that particular vehicle.

Smoke works. A crew cannot see or shoot through a smoke screen once it has spread, so popping smoke really does break contact.

**PMC.** Board them from the wheel, then move, hold, follow, patrol, search, escort or put them in formation. Hurt crews still listen to you.

**RU / US.** They spawn already crewed from events and camps, and idle infantry claims any empty healthy hull it walks past.

### IFV / APC

Against enemy armour, the squad in the back gets out and the driver and gunner stay. Some of them come out with anti-tank launchers. An IFV that meets a tank is in trouble, so it puts more firepower on the ground.

They do not all pop out at once. The driver stops first, then the squad climbs out of the rear corners every half second: an even squad in pairs from both corners, an odd one in single file from the corner facing away from the enemy. RU and US dismounts run for cover as soon as their boots touch the ground. Your PMCs keep whatever order you gave them. A vehicle in water waits until it is out, since nobody wants to swim.

Against infantry the squad stays aboard.

### Troop trucks and carriers

Unarmed troop carriers (trucks, M113-style carriers and similar) are different from IFVs: they have nothing to fight with, so the squad gets out on **any** contact, not only armour. Anti-tank launchers still only come out when the enemy rides armour.

Once the fight is over, an RU or US carrier waits and calls its squad back aboard, then drives on. If they do not come within a while, it leaves without them. Your PMCs are never called back; they keep your orders.

Unarmed helicopters and planes carrying troops do the airborne version: high enough over enemy armour, the passengers jump with parachutes. A helicopter flying lower ropes them down instead. A transport plane does not make attack runs; it flies to the target and drops its troops.

Which vehicles count as carriers is set in `/sewv pool misc`, on the **Carrier** tab.

### Tank riders

Some tanks have seats for soldiers hanging on the outside. When the tank starts fighting, those riders jump off. Nearby idle infantry can climb back onto an empty rider seat later.

Both of these can be turned off in the settings.

***

## Helicopters

Helicopters take off, cruise at a set height and fight from a distance while your PMCs (or anybody, really) get turned into Swiss cheese.

They steer around terrain and buildings, bank into turns, and choose how to fight from what they carry and what they are shooting at. Guided missiles against armour come from a steady hover. A nose-mounted gun, or a fast target, gets a proper gun run: dive in, break off, come back around. With no line of sight they circle until they find an angle. A badly hurt helicopter backs off instead of trading shots to the end, and if the engine dies in the air it autorotates down instead of dropping like a brick.

Patrol and Search & Destroy work for helicopters too. A parked helicopter takes off on its own when given one.

**Landing.** Helicopters want a **cleared helipad**. Craft one or find one in an outpost, open it, press **Check Clearance**, then use **Land at Helipad** from the wheel's Air group. Runways are for planes. **Emergency Land** puts them down on nearby flat ground if there is no pad.

**Rappel** and **Paratroop** drop the passengers who are not needed to fly. Pilot and gunners stay. RU and US helicopters do the same drop on their own when they carry troops.

More on pads: [[Runway Blocks]].

***

## Planes

Planes need a **cleared runway** to take off and park cleanly. Without one they still fly, but landing gets sloppy and dangerous.

**Landing** on the wheel sends them to a cleared strip. Aim at a distant airfield if you want that one instead.

**Airplane Mode** on the wheel decides what your planes hunt: **CAS** for anything on the ground or water plus helicopters, **Fighter** for other planes only, **Auto** to let the pilot choose.

Radio **AIR** is how you tell a friendly plane what to hit. See [[Emplacements and Radio]].

When a plane crew bails out, an aircraft with ejection seats fires them clear, and everyone gets a parachute. A parked plane strafed by an enemy aircraft puts its crew out to take cover.

There is an experimental flight model for AI planes in the Flight settings (**Fixed-Wing Flight Model**). It is off by default.

***

## Boats and ships

Boats come from the **surface** pool. They only steer while moving, so they cannot pivot like a tank. They slow down through tight turns and stay in deep water, because a boat that runs aground is stuck for good. Idle ones wander on water. A follow order aimed at you on a beach becomes "hold the water off that beach" rather than driving onto the sand.

Naval events only fire on open ocean. See [[World Events]].

***

## Crew radio

Crews talk while they fight: hits taken, damaged tracks or engine, targets spotted, reloads, kills, a friendly vehicle lost, and what they are about to do (advancing, holding, flanking, falling back). Your doctrine colours it: a bold crew calls its push sooner and does not announce falling back unless it is really broken. One voice speaks per vehicle so a loaded carrier does not turn into a choir, and aircraft get cockpit warnings for missiles, lock-ons and low altitude. RU crews speak Russian, US crews American English, and your PMC crews use whatever language you picked on the terminal.

Turn it off with **Vehicle Voicelines Enabled** if it is not your thing.

***

## Small arms against vehicles

TaCZ guns are tuned for soldiers, so on their own they barely scratch a tank. Combined Arms scales TaCZ bullet damage against Superb Warfare vehicles to match a similar Superb Warfare weapon: a heavy machine gun or an anti-materiel rifle is a real threat to light vehicles, and a TaCZ RPG hits like one. Rifles still do little to armour.

This is turned off automatically when Doggie's New Vehicle or Frontline Combat Pack is installed, since both change vehicle damage themselves.

***

## Capturing vehicles

Clear the last enemy crew out of an RU or US vehicle and a fair load of ammo is added to its storage, so a captured tank is worth driving. A soldier climbing into a captured hull may repaint it in their own colours. Destroyed vehicles drop about a quarter of what they carried (adjustable with **Vehicle Death Drops**).

Superb Warfare's hover label over a vehicle is tinted by who is crewing it.

***

## Limitless Vehicles

If you installed **Limitless Vehicles**, its vehicles go in the same ground, surface and rotor pools. Crews drive and shoot them and follow move orders. They do **not** get:

* the tactical ground AI described above
* IFV squad drops
* FOB routing, patrols, idle wander or tow recovery
* plane or drone crews

They are extra vehicles that move and shoot, not a full Combined Arms tank.

## Doggie's New Vehicle

Its vehicles cannot take NPC crews, so board orders refuse them. You can still drive them yourself.

***

## Related

- [[Quick Command Wheel]] for the orders
- [[RU-US Units]] for how the other factions treat a hull
- [[Runway Blocks]] for pads, strips and carriers
- [[Emplacements and Radio]] for guns that do not drive
