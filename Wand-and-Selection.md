# Wand & Selection Guide

The **WPC Wand** is the primary tool used to define a 3D rectangular cuboid area for copying.

---

## 🪄 Obtaining the Wand
To get the wand, run:
```text
/wpc
```
*Note: You must have OP permission or `wpc.use` permission.*

You will receive a special Stick named **WPC Wand** in bold red lettering with custom internal metadata tags (`wpc_wand`).

---

## 📍 Setting Selection Points

Hold the WPC Wand in your main hand and interact with blocks in the world:

| Action | Control | Effect |
| :--- | :--- | :--- |
| **Set Position 1** | **Left-Click** a block | Marks the first corner of your selection box (`pos1`). |
| **Set Position 2** | **Right-Click** a block | Marks the opposite corner of your selection box (`pos2`). |

* **Cooldown Protection:** A built-in 200ms debounce prevents accidental double-clicking.
* **Block Protection:** Left-clicking with the wand will NOT break blocks, and right-clicking will NOT open containers or interact with blocks.

---

## 📦 How Boundaries Work
When both `pos1` and `pos2` are set, the mod calculates a bounding box covering all blocks from:
```
min = (minX, minY, minZ)
max = (maxX, maxY, maxZ)
```
The total volume is inclusive, meaning all blocks within and including the two selected corners will be copied into your clipboard when you execute `/copy`.
