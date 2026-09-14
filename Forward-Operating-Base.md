# USE FOBs WITH CAUTION, THEY'RE W.I.P. (make sure to save your world if you're going to use them)

A **Forward Operating Base (FOB)** is your private survival base. It is separate from invasion capture points, you can put it anywhere, and only one per player can own it.
Since they're still Work in Progress, FOB blocks are not on the creative tab yet. They're only obtainable with `/give` until their code has been completed.

***

## Pieces

| Piece | Description |
| --- | --- |
| **Quarters Bench** | The main block, Creates and manages the FOB and its units. Can assign INFANTRY to FOB |
| **Parking Field** | Handles what VEHICLE entities are assigned to the FOB, so INFANTRY can use them in case of an emergency. |
| **Ammo Stockpile** | Units stationed in a FOB will automatically supply themselves with ammo from this block. |

***

## Setup

1. To start pick a large area where your units can move around, place down a **Quarters Bench**. That creates your FOB.
2. Place a **Parking Field** and an **Ammo Stockpile** close to the **Quarters Bench**, should be in a default radius of ~50 blocks, Only the owner can place or break FOB pieces.
3. Open the Quarters Bench and press the **Check Layout** to confirm your placement. Both sub-blocks must be present and inside the 50x50 area or it won't form and ensure The FOB must not overlap another player's FOB.

***

## How to use

In a Quarter bench, you can Assign or unassign owned **PMC Infantry** that are inside the FOB, you can toggle **FOB Command: ON / OFF**, which means units will be self-sufficient within the FOB, meaning they will become autonomous and not dependent on your micromanagement. they will resupply and guard and usually patrol around the sector.
When a threat comes nearby they will go alert (an alarm will play), and will scramble to board vehicles assigned in a **Parking Field** automatically engaging in a fight. 
Once the fight is over, units will park their vehicles and go back to patrolling.
When they run out of ammo and are still within FOB command, tanks/infantry with the provided ammunition will resupply automatically once they run out of ammo. (You can quickly order your units to refill using the Quick Wheel command)

If your units are far away, you can redirect them to your FOB using **'Route to FOB'** to automatically make them park the vehicle and patrol. 

***

## Related

- [[PMC Units]] for Route to FOB on the Quick Wheel
- [[Configuration]] for FOB size and threat settings
- [[Commands]] if you need `/give` examples
