# SBW: Combined Arms

This wiki is for **SBW: Combined Arms**. The short version: Simple Enemy Mod soldiers can crew Superb Warfare vehicles. You run a PMC company. The world can also throw RU and US fights at you on its own.

If the feature list feels big, start with [[Getting Started]]. Open the other pages when you actually need them.

Questions left unanswered? YouTube tutorial comments or [Discord](https://discord.gg/Kpaw2AHDzq).

<img width="1200" height="500" alt="Combined Arms battlefield" src="https://github.com/user-attachments/assets/6d4b922f-c56b-40ce-b9c4-7f48bc87ff74" />

***

## Wiki map

| Page | What it is for |
| --- | --- |
| [[Getting Started]] | Install, first PMC, first vehicle, first quiet days |
| [[PMC Units]] | Commanding your own company |
| [[RU-US Units]] | The other two factions and their specialists |
| [[Vehicles and Crew]] | What happens once they mount up |
| [[Emplacements and Radio]] | Mortars, TOWs, fire missions |
| [[Fortifications]] | Digging in |
| [[Runway Blocks]] | Airfields and carrier decks |
| [[Forward Operating Base]] | A private base that can scramble on its own |
| [[World Events]] | Fights the world starts on its own |
| [[Invasion Mode]] | Capture matches for servers |
| [[Territory and Advance]] | Map frontline and claiming (needs extra mods) |
| [[Compat and Addons]] | Optional mods that change how this plays |
| [[Configuration]] | Settings, Easy Mode, the quiet start |
| [[Commands]] | `/sewv` spawn and admin tools |

***

## Quick answers

**I do not like how something plays.**  
Most of that is a toggle. Press ESC and open **Combined Arms Configuration**, or see [[Configuration]]. **Easy Mode** is the one-switch version if you want the world to hit softer.

**The game lags a lot with this mod.**  
Big fights cost CPU. Defaults aim at an average machine. On the Server tab you can turn down events and long-range awareness. [[Configuration]] has the usual levers.

**Where did all the buttons on the Tactical Data Terminal go?**  
They moved to the **Quick Command Wheel** (hold comma with the terminal in your inventory). The terminal itself only keeps your company name and logo now. See [[PMC Units]].

**A new world started and nothing is attacking me.**  
That is the **Gathering Storm** window. A few in-game days of peace so you can recruit and build. When it ends, events start. You can change the length or shut it off in settings. See [[Getting Started]].

**My settings will not stick.**  
Known headache. Try this before filing a bug:
1. Fully close Minecraft (and the launcher if needed).
2. Make sure the value you edited is valid.
3. Check the file still has your edit after you quit.
4. After a mod update, delete **`tacz_sewv-server.toml`** (world `serverconfig/`) and **`tacz_sewv-client.toml`** so fresh defaults regenerate. Current builds use SERVER and CLIENT files only. There is no `tacz_sewv-common.toml` anymore.
5. In-world, try `/sewv debug StartConfigFix`.

If that fails, run `/sewv debug dump`. Send `latest.log`. Include the dump file and the config file too.

**Can you add compat for my vehicle addon?**  
Most Superb Warfare vehicle packs work if they do not rewrite how vehicles behave. Report broken ones on the Issue Tracker. **Limitless Vehicles** has its own page section on [[Compat and Addons]].

**Will this work with CustomNPC or Recruits?**  
Unlikely. Combined Arms is built around Simple Enemy Mod units. Other recruit mods are a different foundation.

**Will this get ported?**  
The only realistic port discussed so far is 1.21.1 NeoForge, after the 1.20.1 version is in a better place.
