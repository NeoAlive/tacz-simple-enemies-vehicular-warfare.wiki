# PMC Units

Your own army. For install order see [[Getting Started]]. Every order you can give them is on the [[Quick Command Wheel]] page.

## Recruitment

Craft a **Recruitment Bench** from [TACZ: Simple Enemy Mod](https://github.com/NekoYuni/Simple-Enemy-Mod-Public), spend emeralds, and recruit at least one PMC.

<img width="1920" height="500" alt="2026-07-23_14 38 26" src="https://github.com/user-attachments/assets/752989e3-240d-47b3-978f-89eb67c5be3f" />

Every PMC gets a first and last name. Pick which name pool new recruits draw from in the terminal (below).

## Items

| Item | What it is for |
| --- | --- |
| **Tactical Data Terminal** | Carry it and the Quick Command Wheel opens. Use it to set your company identity. |
| **Handheld Radio** | Fire missions, radio comms, and the HUD notifications. |
| **Doctrine Ledger** | Sets how your whole company fights. You get one the first time you join a world. |
| **Medal of Honor** | Use it on one of your PMCs to promote them to **PMC Commander**. Get them out of their vehicle first. |
| **Vehicle Lock** | Right-click a hull so RU and US infantry will not board it. Sneak and right-click to take the lock off. See [[Vehicles and Crew]] for who else can use your vehicles. |
| **Signal Relay** | Binds to an FPAS radar and unlocks the Signal orders. See [[Spawn Zones and Radar]]. |
| **PMC MICH Helmet** | A helmet that carries your company logo. |

***

## Tactical Data Terminal

<img width="333" height="540" alt="SEM Command Menu" src="https://github.com/user-attachments/assets/e5c3f4db-6c08-47f3-994c-02ee99d76c50" />

_Simple Enemy Mod's own command menu_

Simple Enemy Mod's menu (usually **Ctrl + C**) still works up close, and Combined Arms stays compatible with it.

The terminal has two jobs. Carrying it is what unlocks the [[Quick Command Wheel]], and opening it shows the **PMC Identity** screen. Press **G** or left-click with the terminal in hand. It also opens while you sit in a vehicle.

* **Company** is a name shown on a second line under every PMC you own.
* **Recruit names** picks the name pool for future recruits. Units you already have keep their names.
* **Logo** goes on your PMC helmets and on the vehicles they crew. Pick one from the built-in library, or paste a direct link to an image (PNG, JPEG, GIF or BMP) and press **Load**. The server downloads it once and everyone sees the same logo. Square images on a transparent background look best.
* **Crew Language** is the language your PMC crews speak on the radio. The default is Commonwealth English, and there are about twenty others.

Press **Apply** to save. Esc with unsaved changes asks you twice before throwing them away.

***

## Handheld Radio

<img width="500" height="500" alt="Handheld Radio" src="https://github.com/user-attachments/assets/49643c9e-ebe2-420c-8f15-e23076e802fa" />

Use the radio to open its panel.

**Fire missions.** Pick a band (**MORTAR**, **TOW**, **ARTILLERY** or **AIR**), set a delay for mortars or the ordnance for aircraft, then aim at the target and press **Call Mission**. Whatever is under your crosshair becomes the target: a unit or vehicle gets tracked, a spot on the ground gets shelled. A TOW needs an actual vehicle or soldier in your sights. Sneak and use the radio to call every crew off. More on this in [[Emplacements and Radio]].

**Comms.** The same panel has four switches:

* **Alerts** sends HUD notifications to you while you carry this radio. On most servers this is the only way to get them.
* **Chatter** plays background radio traffic.
* **Voice** lets allies with a radio on the same net hear you talk (needs Simple Voice Chat).
* **Net** picks your channel. Only allies on the same net hear each other.

A PMC **Commander** carrying a radio calls in what it sees on its own. A regular PMC holding one does nothing with it.

***

## Support roles

A PMC's role is whatever it is holding, not a separate unit type. A medic who picks up a rifle is a rifleman again.

| Holding | Role |
| --- | --- |
| Medical kit | **Medic**. Heals allies when nobody is fighting. Never shoots. |
| Repair tool | **Mechanical engineer**. Repairs vehicles. Shoots infantry if it also has a pistol. |
| Military shovel | **Combat engineer**. Digs foxholes and lays minefields. Fights with a pistol. |

You do not have to hand the kit over yourself. **Swap To** on the wheel changes a unit's role with gear it already carries, and **Search Equipment** sends it off to find the gear first.

***

## Doctrine Ledger

The ledger decides how your company fights: when your tanks press an attack, how far back they stand, when a crew breaks contact or abandons its vehicle, whether they call for support, and what they shoot first. It applies to every PMC you own, on foot, in vehicles and in the air. You get one on your first join, and you can craft another from a book, paper and green dye. Using it does not use it up, so change your doctrine whenever you like.

Set each of the eight traits from -5 to 5. Every point away from zero costs one point of your budget:

| Trait | Raising it means |
| --- | --- |
| **Aggression** | Fights closer, presses attacks, breaks off later. |
| **Preservation** | Keeps a longer standoff, breaks off and bails out earlier. |
| **Cohesion** | Stays with allies and falls back on friends. |
| **Initiative** | Re-plans and reacts faster, chases contacts. |
| **Support Reliance** | Calls mortars, TOWs and air support more often. Needs a radio in the company. |
| **Target Priority** | Positive goes for armour first, negative for infantry first. |
| **Maneuver** | Flanks more and repositions sooner when stuck. |
| **Risk Tolerance** | Ignores bad odds, incoming fire and exposure. |

You start with a budget of **20**. You have to spend at least 20, and you can spend up to whatever your budget has grown to (see Veterancy below), up to **30**.

If you would rather not fiddle, pick a preset: **Combined Arms**, **Shock Action**, **Static Defence**, **Mobile Raid** or **Anti-Armour**.

The side panel shows what your numbers actually do: armour engagement range, the health at which crews break contact and bail, reaction time, how often they call support, and so on. The **In combat** preview shows what a tank of yours would choose in a few typical fights (an even duel, outnumbered three to one, badly hurt, lost contact), so you can see the effect before you confirm.

Doctrine never makes a unit disobey you. Under a move, follow or formation order it only changes how they go about it, such as popping smoke when hit.

`/sewv doctrine show` prints your current doctrine in chat.

***

## Veterancy

PMCs gain experience by fighting: kills, vehicle kills, and surviving combat. They rank up from **Green** to **Regular**, **Veteran** and **Elite**, and you get a message when one is promoted. Veterans spot targets sooner, are more confident, and waste less time on fights they cannot win. A unit's rank shows in the unit bar on the [[World Map]].

Everything your units earn also counts toward your **command rating**, which adds points to your ledger budget over time.

***

## Getting knocked down

With **PlayerRevive** installed, PMCs go **down** instead of dying and can be revived by you or another PMC. Your PMCs also come to pick you up when you go down. If you are downed and nobody is coming, use **Revive Call** on the wheel's General group to send the nearest one.

In singleplayer this only works with **PMC Revive Force Singleplayer** turned on, since PlayerRevive does not bleed out in singleplayer otherwise.

***

## Notifications

Tickets stack near the top of the screen, newest on top. You will see PMC deaths and downs, vehicles dying, units out of ammo or fuel, radar contacts, and world events with a name and coordinates. Event tickets are blue for ordinary fights and red for the ones coming at you (shelling, invasions, a derelict on your lawn).

By default these only reach you while you carry a **Handheld Radio**. Order replies are short: who you ordered and what they are doing, or why nobody moved.

How long tickets stay and how many show at once is in the Overlay settings. The **Dismiss HUD Notification** key starts unbound.

***

## Also useful

- [[Quick Command Wheel]] for every order
- [[Vehicles and Crew]] once they are mounted
- [[Fortifications]] for digging in
- [[Forward Operating Base]] for a base that runs itself
