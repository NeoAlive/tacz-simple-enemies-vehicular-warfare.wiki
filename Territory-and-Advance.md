# Territory and Advance

This is the map-table version of commanding. If you're familiar with Hearts of Iron IV you will also be familiar with the functions below. TLDR: You post infantry on a front, then push that front across chunks.

It needs **both** [Xaero's World Map](https://www.curseforge.com/minecraft/mc-mods/xaeros-world-map) and [Open Parties and Claims](https://www.curseforge.com/minecraft/mc-mods/open-parties-and-claims). Missing either one means no panel and functions.

***

## Open the panel

Open Xaero's world map. Press **Y** (default) to toggle the **RTS Panel**. Turn **Territory Mode** ON. The tools stay grey until that switch is on.

**U** (default) arms the **Frontline Tool**.

Posted units disappear from the terminal, the wheel, and the FOB lists because they can't commit to everything. They belong to this panel until you pull them off. meaning you can't dispatch orders manually unless you turn the tool off.
Infantry markers have to be on if you want those units on the map if you've disabled them.

***

## Frontline Tool

Pick people in the roster first.

* **Left-click a chunk you own.** They post along the existing front, nearest that chunk first.
* **Right-drag across front chunks.** They post along the line you drew, in drag order.

Only the units you selected move. People already posted and not selected stay where they are. Esc cancels a drag, then disarms the tool.
You can clear a hand-drawn line for any reason.

***

## Advance Plan

Paint the ground you want next to the front, but The drawing function is still experimental, which is why selection only accept a very strict criteria of boxes you can draw. if "accept" for whatever reason does nothing, it's because the selection you drew was impossible

* Left-drag paints chunks.
* Right-drag erases.
* Confirm bakes the plan. Esc cancels.

Press **Start**. The posted units walk the plan layer by layer. They clear hostiles. They claim each layer (OpenPAC limits still apply). The panel tells you why a layer is held: hostiles inside, area not loaded, claim limit, cannot claim here, units still moving up.

**Stop** halts the walk. Claims and posts stay. A new bake replaces the plan.
If a layer is stuck and you do not care, hold right-click on the skip control. That claims the current layer now. Unloaded chunks and the claim cap still win.

***

## Related

- [[Compat and Addons]] for the rest of the Xaero features
- [[PMC Units]] for the terminal and wheel (the everyday command tools)
- [[Forward Operating Base]] for a backyard that runs itself
- [[Commands]] for the op-only territory debug commands (you do not need those)
