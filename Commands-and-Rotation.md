# Commands & 3D Rotation

All commands require administrative privileges (OP / Gamemaster permission on mods, or `wpc.use` on Paper/Bukkit).

---

## ⌨️ Command Reference

### `/wpc`
Gives the executing player the WPC Wand.

---

### `/copy`
Copies the selected cuboid region between `pos1` and `pos2` into the player's personal clipboard.
* Calculates relative offset from the player's standing position to the minimum corner of the structure.
* Captures all blocks, tile entities (block entities like chests, signs, furnaces), and states.

---

### `/paste`
Pastes the clipboard at your current position using the relative offset captured when you copied the structure.

#### Advanced Syntax:
```text
/paste <x> <y> <z> <rotX> <rotY> <rotZ>
```
* `<x> <y> <z>`: The destination coordinates (supports relative tilde syntax `~ ~ ~` on Paper/Bukkit).
* `<rotX>`: Rotation around the **X axis** (Pitch) in degrees.
* `<rotY>`: Rotation around the **Y axis** (Yaw) in degrees.
* `<rotZ>`: Rotation around the **Z axis** (Roll) in degrees.

---

## 🔄 Understanding 3D Rotation Math

Unlike basic Minecraft commands which only support 90-degree increments along the Y axis, **WPC Map Reset** utilizes full 3D rotation matrices:

$$\begin{aligned}
y_1 &= y \cos(\theta_x) - z \sin(\theta_x) \\
z_1 &= y \sin(\theta_x) + z \cos(\theta_x) \\
x_2 &= x \cos(\theta_y) + z_1 \sin(\theta_y) \\
z_2 &= -x \sin(\theta_y) + z_1 \cos(\theta_y) \\
x_3 &= x_2 \cos(\theta_z) - y_1 \sin(\theta_z) \\
y_3 &= x_2 \sin(\theta_z) + y_1 \cos(\theta_z)
\end{aligned}$$

### Common Rotation Examples:
* **Rotate 90° Clockwise (Horizontal):**
  `/paste ~ ~ ~ 0 90 0`
* **Rotate 180° (Flip around Y):**
  `/paste ~ ~ ~ 0 180 0`
* **Tilt 45° around X axis:**
  `/paste ~ ~ ~ 45 0 0`
* **Full 3D Diagonal Tilt:**
  `/paste ~ ~ ~ 45 45 0`
