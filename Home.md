# Home
Welcome to the **SBW: Combined Arms** Wiki! I realized during development this project is feature-heavy and should have required a Wiki to help overwhelmed users out there.

If you have any questions that were left unaswered after reading this wiki, you can either reach out in the youtube comments of the Youtube tutorial or reach out on our [Discord](https://discord.gg/Kpaw2AHDzq)!

<img width="1200" height="500" alt="2026-07-23_14 35 51" src="https://github.com/user-attachments/assets/6d4b922f-c56b-40ce-b9c4-7f48bc87ff74" />


***

## Q&A

**I don't like X thing about the mod!**: Refer to the config section of this wiki! usually most features that are deemed user preference can be handled through the config.

**This mod makes me lag a lot!**: The project is roughly 70% Combat calculations ran to make battles more realistic. While I did everything i could to make it as efficient as possible some rigs may struggle. If you wish to improve performance there are different options within the server config that allow cuts in quality at the cost of performance. Everything by default is set for the average player. If you're having problems i suggest tuning these values until they're a bit more tolerable.

**My config values won't save!**: This is a big issue within the mod, which is why I've migrated many options to in game commands rather than config. Before reporting the issue please try the following:
1. Make sure your game is completely closed (even the launcher for safety), use Task Manager if needed
2. Ensure the values in your field are correctly put
3. Verify that after editing and closing the text editor, the values that you modified are still there and are not reverting back
3. If you've updated from an older version, make sure to **delete** `tacz_sewv-common.toml` as well as `tacz_sewv-client.toml` and finally `tacz_sewv-server.toml`
4. if none of these steps have helped after saving and loading in the world run the /sewv debug fixConfig for an automated attempt of a config fix.
**If none of these have helped please run /sewv debug dump and send me latest.log, the dump and if possible the config too.**

**Is it possible to add X addon compat?**: It should work with ALL addons by default that do not add native edits. If you found an incomaptibility use the Issue Tracker!

**Is it possible to add CustomNPC/Recruits compat?**: Unlikely. The mod is explicitly made to work on SimpleEnemyMod because it provides a **simple** foundation to build upon all the complexities Combined Arms runs on.  

**Downgrade/Upgrade!!**: I'm sorry to disappoint but the project depends on many mods that need to co-exist together to function correctly and that is not always the case. 