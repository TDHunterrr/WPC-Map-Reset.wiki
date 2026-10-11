# Saving & Loading Structures

WPC Map Reset allows saving your clipboards directly into persistent disk files and loading them back at any time.

---

## 💾 Saving a Clipboard

```text
/save <filename> <extension>
```
* `<filename>`: The name of the file (e.g. `castle`, `pvp_arena`, `spawn`).
* `<extension>`: Supported format extension: `nbt` or `schem`.

**Example:**
```text
/save spawn_hub nbt
```
This saves the current clipboard to:
```
<world_directory>/WPC MAPS/spawn_hub.nbt
```

---

## 📂 Loading a Structure

```text
/load <filename>
```
* Automatically looks up `<filename>`, `<filename>.nbt`, or `<filename>.schem` inside the `<world>/WPC MAPS/` directory.
* Includes auto-completion on Paper/Bukkit servers.

**Example:**
```text
/load spawn_hub
```
Once loaded, you will receive a success message in chat. You can then immediately run `/paste` to place the structure.

---

## 📁 Storage Locations by Platform

| Platform / Server Type | Path to `WPC MAPS` Folder |
| :--- | :--- |
| **Singleplayer (Client)** | `.minecraft/saves/<WorldName>/WPC MAPS/` |
| **Dedicated Server (Fabric / NeoForge)** | `<ServerRoot>/<world_folder>/WPC MAPS/` |
| **Paper / Purpur / Folia** | `<ServerRoot>/<world_folder>/WPC MAPS/` |

---

## 🔄 Cross-Compatibility
Because files are saved in Mojang's native compressed **Structure Template NBT** format:
* You can save a structure in a singleplayer Fabric game and copy the `.nbt` file directly to a dedicated Paper or Folia server!
* You can open `.nbt` files using Minecraft's vanilla **Structure Blocks** (`minecraft:structure_block`).
