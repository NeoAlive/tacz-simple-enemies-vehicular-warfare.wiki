# SBW: Combined Arms

This wiki is for **SBW: Combined Arms**. The short version: Simple Enemy Mod soldiers can crew Superb Warfare vehicles. You run a PMC company, and the world throws RU and US fights at you on its own.

If the feature list feels big, start with [[Getting Started]] and open the other pages when you need them.

Questions left unanswered? YouTube tutorial comments or [Discord](https://discord.gg/Kpaw2AHDzq).

<img width="1200" height="500" alt="Combined Arms battlefield" src="https://github.com/user-attachments/assets/6d4b922f-c56b-40ce-b9c4-7f48bc87ff74" />

***

## Wiki map

| Page | What it is for |
| --- | --- |
| [[Getting Started]] | Install, first PMC, first vehicle, first quiet days |
| [[PMC Units]] | Your company: recruiting, items, roles, the radio |
| [[Quick Command Wheel]] | Every order you can give |
| [[RU-US Units]] | The other two factions and their specialists |
| [[Vehicles and Crew]] | What happens once they mount up |
| [[Emplacements and Radio]] | Mortars, TOWs, artillery, fire missions |
| [[Fortifications]] | Trenches, sandbags, minefields |
| [[Runway Blocks]] | Airfields, helipads and carrier decks |
| [[Forward Operating Base]] | A private base that can scramble on its own |
| [[World Events]] | Fights the world starts on its own |
| [[Spawn Zones and Radar]] | Keeping spawns away from your base, and the FPAS radar |
| [[Invasion Mode]] | Capture matches for servers |
| [[World Map]] | Markers and orders on Xaero's maps |
| [[Territory and Advance]] | Frontlines and claiming (needs extra mods) |
| [[Compat and Addons]] | Optional mods that change how this plays |
| [[Configuration]] | Settings, Easy Mode, the quiet start |
| [[Commands]] | `/sewv` spawn and admin tools |

***

## Quick answers

**I do not like how something plays.**
Most of it is a toggle. Press ESC and click **Combined Arms Settings**, or see [[Configuration]]. **Easy Mode** is the one-switch version if you want the world to hit softer.

**The game lags a lot with this mod.**
Big fights cost CPU. The defaults aim at an average machine. You can turn down events and long-range awareness in the settings, and [[Configuration]] lists the usual levers.

**I am not getting any notifications.**
By default notifications only reach you while you carry a **Handheld Radio**. Keep one anywhere in your inventory, or ask the server to turn off **Notifications Require Radio**.

**Where did all the buttons on the Tactical Data Terminal go?**
They moved to the [[Quick Command Wheel]] (hold comma with the terminal in your inventory). The terminal itself only holds your company identity now.

**My crews keep retreating, or never retreat.**
That is your doctrine. Open the **Doctrine Ledger** and move the traits or pick a preset; the preview shows how a tank of yours would act. See [[PMC Units]].

**Can I give orders by voice?**
Yes, with **VoskLib** installed. See [[Quick Command Wheel]].

**A new world started and nothing is attacking me.**
That is the **Gathering Storm**: a few in-game days of peace so you can recruit and build. When it ends, events start. You can change the length or turn it off in the settings. See [[Getting Started]].

**My settings will not stick.**
Try this before filing a bug:
1. Fully close Minecraft (and the launcher if needed).
2. Make sure the value you edited is valid.
3. Check the file still has your edit after you quit.
4. After a mod update, delete **`tacz_sewv-server.toml`** (in the world's `serverconfig/` folder) and **`tacz_sewv-client.toml`** so fresh defaults are written. There is no `tacz_sewv-common.toml` any more; if you still have one, it is left over from an old version.
5. In a world, try `/sewv debug StartConfigFix`.

If that fails, run `/sewv debug dump` and send `latest.log` along with the dump file and your config file.

**Can you add compat for my vehicle addon?**
Most Superb Warfare vehicle packs work as long as they do not rewrite how vehicles behave. Report broken ones on the issue tracker. See [[Compat and Addons]] for the packs that have special handling.

**Will this work with CustomNPC or Recruits?**
Unlikely. Combined Arms is built around Simple Enemy Mod units, and other recruit mods are a different foundation.

**Will this get ported?**
The only port being considered is 1.21.1 NeoForge, once the 1.20.1 version is in a better place.