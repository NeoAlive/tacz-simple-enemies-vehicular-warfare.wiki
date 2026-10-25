# Runway Blocks

Planes benefit from a runway. Helicopters benefit from a helipad instead. Mix those up and they will refuse naturally,

The blocks themselves are only the control points. The actual strip or pad is the flat ground you mark.

***

## Runway Marker

Without a cleared strip, aircraft still fly. Landing and parking get messy very quickly. With one they know where to touch down, where to park, where to roll and so on.

### Defining the strip

1. Flatten a long rectangle. The long side should be at least **64** blocks. It should also be about **3 times** longer than it is wide. Clear the air one block above the pad. Anything sitting on the strip fails clearance. Turn on the preview if you want to see the shape.
2. Place the **Runway Marker** next to that pad. It does not have to sit on the center line.
3. Right-click the marker to open the **Airport** screen.
4. Type the two opposite corners of the strip (**X1/Z1** and **X2/Z2**). Think of them as the far corners of a flat rectangle. Both corners use the marker's height for the pad level.
5. Press **Check Clearance**. If it passes, the dish starts spinning. The strip is live. With Xaero installed you can see it on the map.

If Check Clearance fails, read what it says.

| Message | What to do |
| --- | --- |
| Not runway-shaped | Make it longer relative to its width (about 3:1 by default). |
| Too short | Stretch the long side (64 blocks by default). |
| Too large | Shrink the footprint. Huge typos get refused on purpose. |
| Blocked at … | Clear whatever is sitting in the air column above the pad at that spot. |

**Flip Start End** swaps which end they prefer for parking and approaches. If one end is a hillside, the check will pick the clearer one when it can.

### Parking and takeoff

Once cleared, the strip splits into parking slots plus a takeoff and landing run. The diagram in the GUI shows this. Sliders on **this** runway only:

| Slider | Effect |
| --- | --- |
| **Parking slot length** | Bigger slots mean fewer aircraft fit. |
| **Gap between slots** | Extra space between parked planes. |
| **Extra takeoff run** | Leaves more rolling room at the far end. Costs parking space. |

These exist for clipping (an AC-130H is not a Cessna). When you press Check Clearance on a strip that already has planes sitting on it, nearby aircraft get shuffled into free slots so they are not piled on each other.

### Deploy Plane

Hold a **vehicle container** that holds a plane in your main hand. Open the airport GUI on a **cleared** strip. Press **Deploy Plane**.

The plane comes out empty and parks in the next free slot, lined up with the strip. Board your PMCs after that. The aircraft has to be in the **PMC plane pool** (`/sewv pool`) or deploy refuses it.

***

## Helipad

Helicopters do not use the runway. They use this.

Craft a **Helipad** (yellow concrete pattern) or grab it from the Combined Arms creative tab. Place it on flat ground. It occupies a **3×3**. If something is in the way you get the blocked coordinates.

Right-click the **center** block. Press **Check Clearance**. It wants the 3×3 footprint plus **50 blocks** of open air above. Until you check it, AI pilots will not treat it as a landing spot. World-generated pads (forest, desert) still need that click.

Then **Land at Helipad** from the wheel's Air wedge. Nearest cleared, free pad in range wins. If every pad is occupied you get a message.

With Xaero, a cleared pad shows on the map.

A helipad has nothing to do with your FOB. You can put one next to a base. You do not have to.

***

## Aircraft carrier

Needs **Neo Arms**. Sit in the carrier. Open **Carrier Flight Ops** (own keybind, listed when Neo Arms is present).

The carrier has two modes from Neo Arms itself (default **J**):

* **STATIC** - deck is a runway. Deploy packed planes onto slots. PMC planes can land here.
* **DYNAMIC** - the ship is a ship. Flight ops stay closed until you switch back.

You have to be seated. You have to hold a packed plane container to deploy. The deck strip has to exist.

Helicopters still want a helipad. The deck is for planes.

***

## Related

- [[PMC Units]] for Landing and Takeoff on the wheel
- [[Vehicles and Crew]] for what happens after they are airborne
- [[Compat and Addons]] for map landing orders
- [[Configuration]] for strip size and landing search range
- [[Commands]] for `/sewv pool` if Deploy Plane says the aircraft is not pooled
