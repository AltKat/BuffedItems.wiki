# Commands & Permissions

This page lists all available commands and permissions for **BuffedItems**.

## ⚡ Main Command

The main command for the plugin is `/buffeditems`.
You can also use the shorter aliases:
* `/bi`
* `/buffitems`

---

## 📜 Command List

| Command | Description                                                                                                        | Permission |
| :--- |:-------------------------------------------------------------------------------------------------------------------| :--- |
| `/bi menu` | Opens the main **GUI Editor**. This is where you create and edit items.                                            | `buffeditems.command.menu` |
| `/bi give <player> <item> [amount]` | Gives a custom item to a specific player.                                                                          | `buffeditems.command.give` |
| `/bi list` | Lists all loaded items. Shows a **green check (✓)** for valid items and a **red cross (✗)** for items with errors. | `buffeditems.command.list` |
| `/bi upgrade` | Opens the **Upgrade Station** menu manually. Useful for allowing players to access upgrades remotely.              | `buffeditems.command.upgrade` |
| `/bi recipes` | Opens a public menu showing all custom crafting recipes available on the server.                                   | `buffeditems.command.recipes` |
| `/bi sets` | Opens a public menu listing all Item Sets and their bonuses.                                                       | `buffeditems.command.sets` |
| `/bi reload` | Reloads all configuration files from the disk.                                                                     | `buffeditems.command.reload` |
| `/bi update` | Checks GitHub for the latest version of the plugin.                                                                | `buffeditems.command.update` |
| `/bi wiki` | Prints the link to this Wiki in the chat.                                                                          | `buffeditems.command.wiki` |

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
* **Config Key:** `permission`
* **What it does:** This is the base permission for the item.
* **Behavior:** If set, the player needs this permission to use or benefit from the item at all.
* **Example:** `my.custom.sword`

### 2. Active Permission (Override)
* **Config Key:** `active_permission`
* **What it does:** Controls **Active Abilities** (Right-Click actions).
* **Behavior:** * If set to a permission (e.g., `sword.skill`), the player **MUST** have this specific permission to use the Right-Click ability.
    * If set to `NONE` (default), it inherits the **Main Permission**.
* **Use Case:** A player can hold the item and get stats, but cannot use the special ability without this permission.

### 3. Passive Permission (Override)
* **Config Key:** `passive_permission`
* **What it does:** Controls **Passive Effects** (Potion effects, Attributes).
* **Behavior:**
    * If set to a permission (e.g., `sword.stats`), the player **MUST** have this specific permission to receive the stats (Health, Speed, etc.).
    * If set to `NONE` (default), it inherits the **Main Permission**.
* **Important:** Passive permissions are strictly enforced when **Attribute Mode** is set to `DYNAMIC`. In `STATIC` mode, attributes are NBT-based and apply to anyone holding the item (ignoring permissions).