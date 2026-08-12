<img width="1000" height="500" alt="immagine" src="https://github.com/user-attachments/assets/831310fe-ad7b-4cc3-9551-45926b35febf" />

# RU/US Units

These NPCs will work exactly like base SimpleEnemyMod, except they'll be able to interact seamlessly with SBW and often tweaks added natively with the project.

## Engineers and Medics
Firstly, Combined Arms adds three new NPCs that makes the gameplay a bit more interesting.

### Combat Engineers

<img width="1000" height="500" alt="immagine" src="https://github.com/user-attachments/assets/a7ff8319-f712-42b4-9d0c-ada03519b751" />

Combat Engineers will have a random chance of digging Foxholes (placeable only by NPCs) providing ground support for allies. these units will spawn by default with helmets alone and attack with their provided handgun if threatened.

### Mechanical Engineers

<img width="1000" height="500" alt="immagine" src="https://github.com/user-attachments/assets/b1c39e65-61b5-4e12-8d84-96e0d7f8efb6" />

Mechanical Engineers have different tasks that will occour situationally. They will of course attack if threatened by an enemy unit, but they also may repair allied vehicles when heavily damaged or deploy Kamikaze drones at a random chance and just like Combat Engineers spawn with only an helmet by default. 

PMCs are also marked as Mechanical Engineers when equipped with a "Repair tool" and optionally an Handgun.

### Medics

<img width="1000" height="500" alt="immagine" src="https://github.com/user-attachments/assets/34e350cb-da08-48be-b6a3-c36dce176d3c" />

Unlike the Engineers, Medics do not have an offensive role and may not be attacked by enemy units (because they are medics), but they heal their own faction units when in low health. 

PMCs are also marked as Medics when equipped with a medic.

# Vehicle Types

<img width="1000" height="550" alt="2026-08-12_14 03 17" src="https://github.com/user-attachments/assets/16100e85-7aac-455b-95ae-dc825c3b5617" />

At first it may not be noticeable, but these NPCs (sometimes PMCs for non-order entries) have very different behaviors depending on the vehicle they are driving. Non-PMC units in general have vehicle-specific behaviors that regular tanks may not have, here's some:

### Infantry Fighting Vehicle / Armored Personnel Carrier
Vanilla SBW examples may be Bradleys and BMPs, these vehicles will behave differently when engaging, they may drop their passengers when engaging with any vehicle and deploy units equipped with AT weapons.
### Helicopters
Helicopters led with NPCs will automatically rapple and deploy units with AT weapons just like IFV/APCs
### Anti-Air
AA vehicles will simply target Helicopters and Planes as their primary target, but may also attack ground vehicles if threatened.
### Planes
Planes may be extremely rare and hard to encounter, they will engage and nose dive/bomb accordingly.

# Doctrine & Battle Behavior
<img width="1000" height="550" alt="2026-08-12_14 15 42" src="https://github.com/user-attachments/assets/671e1694-3f5d-4fcd-a8a6-b51ce47b835d" />

Because RU/US/PMC battle behavior uses an extremely complex algorithm to dynamically value weighted battle choices depending on various factors such as ally presence, vehicle count, height, biome, temperature, AT support, morale, vehicle health, etc. it may be complex to document in detail each of these functions. However in short they may arbitrarily elect a leader, and use real battle strategies such as withdrawal, envelopments, flanking, and so on to fend off enemy units.
For player-specific doctrines, These values can be tweaked depending on how you configure your Doctrine Ledger for PMC units.

