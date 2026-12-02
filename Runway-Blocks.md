# Runway Blocks

Planes want a runway. Helicopters want a helipad. Mix those up and they will refuse.

The blocks are only control points. The actual strip or pad is the flat ground you mark out.

***

## Runway Marker

Without a cleared strip, planes still fly, but landing and parking get messy fast. With one they know where to touch down, where to park and where to roll.

### Marking the strip

1. Flatten a long rectangle. The long side needs to be at least **64** blocks and about **3 times** the short side. Keep the air one block above it clear; anything sitting on the strip fails the check.
2. Place the **Runway Marker** next to it. It does not have to sit on the centre line.
3. Right-click the marker to open the **Airport** screen.
4. Type in two opposite corners of the strip (**X1/Z1** and **X2/Z2**). The strip's height is the marker's height. Turn on **Preview** to see the outline in the world: green is the runway, orange is where parking starts.
5. Press **Check Clearance**. If it passes, the dish on the marker starts spinning and the strip is live. With Xaero's World Map it shows on the map too.

If the check fails, it tells you why:

| Message | What to do |
| --- | --- |
| Not runway-shaped | Make it longer compared to its width. |
| Long side is too short | Stretch the long side. |
| Footprint exceeds the limit | Shrink it. Huge typos are refused on purpose. |
| Blocked at (coordinates) | Clear whatever is in the air above the strip at that spot. |

**Flip Start End** swaps which end planes use for parking and approach. If one end runs into a hill, the check picks the clearer end when it can.

Editing the corners later voids the clearance, so press Check Clearance again afterwards.

### Parking and takeoff

A cleared strip is split into parking slots plus a takeoff and landing run, drawn in the screen's diagram. Three sliders apply to this runway only:

| Slider | Effect |
| --- | --- |
| **Parking slot length** | Bigger slots, fewer planes. |
| **Gap between slots** | More space between parked planes. |
| **Extra takeoff run** | More rolling room at the far end, at the cost of parking space. |

They exist because an AC-130 is not a Cessna. Pressing Check Clearance on a strip that already has planes on it shuffles them into free slots so they are not stacked on each other.

### Deploy Plane

Hold a vehicle container with a plane in it, open the Airport screen of a cleared strip and press **Deploy Plane**. The plane comes out empty, lined up in the next free slot, ready for your PMCs to board. It has to be in the PMC plane pool (`/sewv pool`) or the deploy is refused.

***

## Helipad

Helicopters use this instead of the runway.

Craft a **Helipad** from seven yellow concrete (an H shape) or take it from the creative tab, and place it on flat ground. It takes up **3x3** blocks and tells you where it is blocked if something is in the way.

Right-click the **centre** block and press **Check Clearance**. It needs the 3x3 footprint plus **50 blocks** of open air above. Until it passes, AI pilots ignore it. Helipads in generated outposts need that click too.

Then use **Land at Helipad** from the wheel's Air group. The nearest free, cleared pad wins, and you get a message if they are all taken. A helicopter that lands on a pad is pulled onto its centre, and the screen shows whether the pad is occupied.

With Xaero's World Map, cleared pads show on the map. A helipad has nothing to do with your FOB, though you can of course put one next to it.

***

## Aircraft carrier

Needs **Neo Arms**. Sit in the carrier and open **Carrier Flight Ops** (its own key, **U** by default, only listed when Neo Arms is installed).

The carrier has two modes, switched with Neo Arms' own key:

* **STATIC**: the deck works as a runway. Deploy packed planes onto its slots, and PMC planes can land on it.
* **DYNAMIC**: the ship sails. Flight ops stay closed until you switch back.

You have to be seated and holding a packed plane container to deploy. Helicopters still want a helipad; the deck is for planes.

***

## Related

- [[Quick Command Wheel]] for Takeoff and Landing
- [[Vehicles and Crew]] for what happens after takeoff
- [[World Map]] for landing orders from the map
- [[Commands]] for `/sewv pool` if Deploy Plane says the aircraft is not in the pool
