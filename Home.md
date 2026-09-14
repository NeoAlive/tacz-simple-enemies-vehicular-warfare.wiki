# SBW: Combined Arms

Welcome to the **SBW: Combined Arms** wiki.

This mod lets Simple Enemy Mod soldiers fight from Superb Warfare vehicles. You can command your own PMC company. You can dig in with field works. You can call long-range support. The world can also throw RU and US fights at you on its own.

If the feature list feels big, start with [[Getting Started]]. Then open the page that you're looking for depending what you are doing in-game.

Questions left unanswered? Reach out in the YouTube tutorial comments or on [Discord](https://discord.gg/Kpaw2AHDzq).

<img width="1200" height="500" alt="Combined Arms battlefield" src="https://github.com/user-attachments/assets/6d4b922f-c56b-40ce-b9c4-7f48bc87ff74" />

***

## Wiki map

| Page | Description |
| --- | --- |
| [[Getting Started]] | Install, first PMC, first vehicle |
| [[PMC Units]] | Your army, TDT, radio, quick wheel |
| [[RU-US Units]] | Enemy and ally factions, engineers, medics |
| [[Vehicles and Crew]] | Tanks, helis, planes, ships |
| [[Emplacements and Radio]] | Mortars, TOWs, fire missions |
| [[Fortifications]] | Trenches, foxholes, sandbags |
| [[Runway Blocks]] | PMC airfields, clearance, deploy plane |
| [[Forward Operating Base]] | Your private base (WIP) |
| [[World Events]] | Convoys, shelling, derelicts |
| [[Invasion Mode]] | Capture matches, team bases, diplomacy |
| [[Compat and Addons]] | Xaero map and other optional mods |
| [[Configuration]] | Settings menu and config files |
| [[Commands]] | `/sewv` spawn and admin tools |

***

## Quick answers

**I do not like how something plays.**  
Most of that is a toggle. Open [[Configuration]] or press ESC and use **Combined Arms Configuration**.

**The game lags a lot with this mod.**  
Big fights cost CPU. Defaults aim at an average machine. On the Server tab of the config UI you can turn down events and long-range awareness. See [[Configuration]] for the usual performance levers.

**My settings will not stick.**  
Known headache. Try this before filing a bug:
1. Fully close Minecraft (and the launcher if needed).
2. Make sure the value you edited is valid.
3. Check the file still has your edit after you quit.
4. After a mod update, delete **`tacz_sewv-server.toml`** (world `serverconfig/`) and **`tacz_sewv-client.toml`** so fresh defaults regenerate. This mod uses SERVER and CLIENT configs only. There is no `tacz_sewv-common.toml` on current builds.
5. In-world, try `/sewv debug StartConfigFix`.

If that fails, run `/sewv debug dump`. Send `latest.log`. Include the dump file and the config file too.

**Can you add compat for my vehicle addon?**  
Most Superb Warfare vehicle packs work if they do not rewrite core vehicle behaviour. Report broken ones on the Issue Tracker.

**Will this work with CustomNPC or Recruits?**  
Unlikely. Combined Arms is built around Simple Enemy Mod units. Other recruit mods are a different foundation.

**Will this get ported?**  
The only realistic port discussed so far is 1.21.1 NeoForge, after the 1.20.1 version is in a better place.
