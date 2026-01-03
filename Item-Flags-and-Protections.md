# Item Flags & Protections

Item Flags allow you to control the **behavior** and **appearance** of your custom items. You can hide specific tooltip lines to keep items clean or prevent players from doing certain actions (like dropping valuable gear).

## 🚩 Managing Flags

You can toggle flags easily using the In-Game Editor.

1.  Open the item editor: `/bi menu`.
2.  Edit an item and click the **Redstone Torch** icon (`Edit Item Flags`).
3.  Click any flag to toggle it **Enabled** or **Disabled**.

---

## 🛡️ Protection Flags (Behavior)

These flags restrict how the item can be used. Useful for creating "Soulbound" items, quest items, or special tools.

### 🚫 Restriction Flags

| Flag | Description | What it blocks |
| :--- | :--- | :--- |
| **PREVENT_DROP** | Prevents the item from leaving the player's inventory manually. | • Dropping (Q Key)<br>• Putting in Chests/Hoppers<br>• Placing in Item Frames |
| **PREVENT_CONSUME** | Prevents eating or drinking the item. | • Eating Food<br>• Drinking Potions/Milk |
| **PREVENT_PLACEMENT** | Prevents placing the item into the world. | • Blocks<br>• Armor Stands<br>• Boats & Minecarts<br>• Paintings |
| **PREVENT_INTERACT** | Blocks generic right-click interactions tailored for tools. | • Stripping Logs (Axe)<br>• Tilling Dirt (Hoe)<br>• Creating Paths (Shovel)<br>*(Does not block eating or placing blocks)* |
| **UNBREAKABLE** | The item will never lose durability. | • Item Damage/Breaking |

### 💀 Death Behaviors

Control what happens to the item when the player dies.

| Flag | Effect | Use Case |
| :--- | :--- | :--- |
| **PREVENT_DEATH_DROP** | **(Soulbound)** The item stays in the player's inventory when they respawn. It does not drop on the ground. | VIP Items, Starter Kits. |
| **LOST_ON_DEATH** | **(Cursed)** The item is **permanently destroyed** on death. It does not drop and cannot be recovered. | Hardcore Items, Temp Gear. |

### 🔨 Station Protections

Prevent players from modifying your custom items in vanilla workstations.

| Flag | Station Blocked |
| :--- | :--- |
| **PREVENT_ANVIL_USE** | Cannot be renamed, repaired, or combined in an **Anvil**. |
| **PREVENT_ENCHANT_TABLE** | Cannot be enchanted in an **Enchanting Table**. |
| **PREVENT_SMITHING_USE** | Cannot be upgraded or trimmed in a **Smithing Table**. |

### 🌍 Global Protections
Some protections are always active to prevent exploits and cannot be disabled:
*   **Grindstone:** All BuffedItems are **automatically blocked** from being placed in a Grindstone to prevent accidental disenchanting or item loss.
*   **Ender Chests:** `PREVENT_DROP` does **NOT** block placing items in Ender Chests (as they are part of the player's personal storage).

---

## 👁️ Visual Flags (Appearance)

These flags hide standard vanilla text from the item's tooltip (lore). This creates a cleaner look for your custom RPG items.

| Flag | Hides... |
| :--- | :--- |
| **HIDE_ATTRIBUTES** | The vanilla attribute stats (e.g., `+7 Attack Damage`, `+2 Armor`). |
| **HIDE_ENCHANTS** | The list of enchantments (e.g., `Sharpness V`). *The item still glows.* |
| **HIDE_UNBREAKABLE** | The blue `Unbreakable` text. |
| **HIDE_ARMOR_TRIM** | The armor trim upgrade details. |
| **HIDE_DESTROYS** | The `Can Destroy:` block list (Adventure Mode). |
| **HIDE_PLACED_ON** | The `Can Be Placed On:` block list (Adventure Mode). |
| **HIDE_ADDITIONAL_TOOLTIP** | Extra info on specific items (Potion effects, Map IDs, Firework stars). |
| **HIDE_DYE** | Hides the **'Dyed'** tag and **'Color:'** hex information on leather armor. |

> **Pro Tip:** If you add custom Passive Attributes (like +Health), it is highly recommended to enable **HIDE_ATTRIBUTES**. Otherwise, the item will show both your custom lore AND the vanilla attribute text, which looks messy.