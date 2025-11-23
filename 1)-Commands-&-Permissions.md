# Commands & Permissions

This page lists all available commands and permissions for **BuffedItems**.

## ⚡ Main Command

The main command for the plugin is `/buffeditems`.
You can also use the shorter aliases:
* `/bi`
* `/buffitems`

---

## 📜 Command List

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/bi menu` | Opens the main **GUI Editor**. This is where you create and edit items. | `buffeditems.command.menu` |
| `/bi give <player> <item> [amount]` | Gives a custom item to a specific player. | `buffeditems.command.give` |
| `/bi list` | Lists all loaded items. Shows a **green check (✓)** for valid items and a **red cross (✗)** for items with errors. | `buffeditems.command.list` |
| `/bi upgrade` | Opens the **Upgrade Station** menu manually. Useful for allowing players to access upgrades remotely. | `buffeditems.command.upgrade` |
| `/bi reload` | Reloads `config.yml`, `items.yml`, and `upgrades.yml` from the disk. Use this if you edited files manually. | `buffeditems.command.reload` |

---

## 🛡️ Admin Permissions

If you want to give full access to an administrator, you can use the wildcard permission:

* **`buffeditems.admin`**
    * Grants access to **ALL** commands listed above.
    * Default: `OP` (Operators have this automatically).

---

## 🔑 Custom Item Permissions

BuffedItems features a unique **3-Layer Permission System** for individual items. You can configure these inside the Item Editor (`/bi menu` -> Edit Item -> Permissions).

This allows you to create items that everyone can hold, but only VIPs can use active abilities for, or vice versa.

### 1. Main Permission
* **What it does:** This is the base permission for the item.
* **Behavior:** If set, the player needs this permission to benefit from the item at all.
* **Example:** `my.custom.sword`

### 2. Active Permission (Override)
* **What it does:** Controls **Active Abilities** (Right-Click actions).
* **Behavior:** If set, it overrides the Main Permission for right-clicking.
* **Use Case:** A player can hold the item and get stats, but cannot use the special ability without this permission.

### 3. Passive Permission (Override)
* **What it does:** Controls **Passive Effects** (Potion effects, Attributes).
* **Behavior:** If set, it overrides the Main Permission for stats.
* **Use Case:** A player can use the item's ability, but the stats (e.g., +Health) only apply if they have this permission.

> **Note:** If you leave Active or Passive permissions as `NONE`, they will simply inherit the **Main Permission**.