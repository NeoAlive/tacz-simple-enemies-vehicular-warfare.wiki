# Runway Blocks

A **Runway Marker** is how you give PMC planes a real airfield. Without a cleared strip aircraft still fly but landing and parking get messy very quickly. with one they know where to touch down and and they know where to park and takeoff.

Place the marker near a VERY flat area you want to use. The block itself is only the control point where you can manage everything whilst the runway is the flat area you mark with two corners.

***

## Defining the Runway

Setting it up can be overwhelming at first but once you understand what each option does it will become very easy, to start:
1. Flatten a long rectangle of ground where you want your planes to land and takeoff, it should be abundantly large. the long side should be a minimum of at least **64** blocks. It should also be about **3 times** longer than it is wide. Clear the air one block above the pad too. Trees or fences or random junk sitting on the strip will fail clearance. **You can check what's blocking or the shape of your runway by turning on the preview button.**
2. Place the **Runway Marker** somewhere sensible next to that pad (it does not have to sit on the center line).
3. Right-click the marker to open the **Airport** screen.
4. Type the two opposite corners of the strip (**X1/Z1** and **X2/Z2**). Think of them as the far corners of a flat rectangle on the ground. Both corners use the marker's height for the pad level.
6. Press **Check Clearance**. If it passes, the dish on the marker starts spinning. That means the strip is live and the runway is defined, if you have Xaero's map installed you can see the runway appear on the map.

If Check Clearance fails, read what it says. Common fixes:

| Message | What to do |
| --- | --- |
| Not runway-shaped | Make it longer relative to its width (about 3:1 by default). |
| Too short | Stretch the long side (64 blocks by default). |
| Too large | Shrink the footprint. Huge typos get refused on purpose. |
| Blocked at … | Clear whatever is sitting in the air column above the pad at that spot. |

You can press **Flip Start End** if you want parking and approaches to prefer the other end of the same strip. If one approach is ugly (hillside, tall trees and so on), the check still prefers the clearer end when it can.

***

## Parking and takeoff

Once cleared, the strip is split into parking slots plus a takeoff / landing run. The diagram in the GUI shows this. Sliders let you tune **this** runway only:

| Slider | Effect |
| --- | --- |
| **Parking slot length** | Bigger slots mean fewer aircraft fit. |
| **Gap between slots** | Extra space between parked planes. |
| **Extra takeoff run** | Leaves more rolling room at the far end. Costs parking space. |

These are mostly tunable for cosmetic purposes or clipping issues (if for example you're using a large plane like a AC-130H).
When you press Check Clearance on a strip that already has planes sitting on it, nearby aircraft get shuffled into free slots so they are not piled on each other.

***

## Deploy Plane

Hold a **vehicle container** that holds a plane in your main hand. Open the airport GUI on a **cleared** strip. Press **Deploy Plane**.

The plane comes out empty (no crew, naturally) and parks in the next free slot, lined up with the strip. Board your PMCs as usual after that. The aircraft must be allowed in the **PMC plane pool** (`/sewv pool`), or deploy refuses it.

There is a debug config that can spawn a crewed plane instead. Leave that off for normal play.

***

## Related

- [[PMC Units]] for Land / Takeoff on the TDT and Quick Wheel
- [[Compat and Addons]] for map landing orders with Xaero
- [[Configuration]] for strip size rules and landing search range
- [[Commands]] for `/sewv pool` if Deploy Plane says the aircraft is not pooled
