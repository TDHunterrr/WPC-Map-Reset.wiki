# Server Setup & Permissions

This guide explains how to install WPC Map Reset on different server software and configure player permissions.

---

## 🛠️ Server Installation

### 1. Paper / Purpur / Spigot / Bukkit / Folia
1. Download `wpc_map_reset-paper-1.21.11-0.1.0+beta-1.jar`.
2. Place the jar directly into your server's **`plugins/`** directory.
3. Restart the server.

> [!NOTE]
> **Folia Compatibility:** WPC Map Reset is 100% Folia-compatible (`folia-supported: true`). Structure block placement tasks are automatically mapped to regional chunk schedulers, preventing thread access violations.

---

### 2. Fabric Dedicated Server
1. Ensure your server has **Fabric Loader** and **Fabric API** installed.
2. Download `wpc_map_reset-fabric-1.21.11-0.1.0+beta-1.jar` (or the universal jar).
3. Place the jar into your server's **`mods/`** directory.
4. Restart the server.

---

### 3. NeoForge Dedicated Server
1. Ensure your server is running **NeoForge 21.x+**.
2. Download `wpc_map_reset-neoforge-1.21.11-0.1.0+beta-1.jar` (or the universal jar).
3. Place the jar into your server's **`mods/`** directory.
4. Restart the server.

---

## 🔐 Permissions

### Paper / Bukkit Permissions
On Paper/Bukkit platforms, permissions are managed via permission managers such as **LuckPerms**:

| Node | Description | Default |
| :--- | :--- | :--- |
| `wpc.use` | Grants access to `/wpc`, `/copy`, `/paste`, `/save`, `/load`, and wand selection. | OP only |

#### Example LuckPerms Command:
```text
/lp group admin permission set wpc.use true
```

### Fabric & NeoForge Permissions
On Fabric and NeoForge, commands are protected with vanilla Minecraft permission level **2 (Gamemaster / OP)**. Players with `/op` status can execute all commands.
