# Item Flags & Protections

Item Flags allow you to control the **behavior** and **appearance** of your custom items. You can hide specific tooltip lines or prevent players from doing certain things with the item (like dropping or crafting it).

## 🚩 Managing Flags

You can toggle flags easily using the In-Game Editor.

1.  Open the main menu: `/bi menu`.
2.  Edit an item and click the **Redstone Torch** icon (`Edit Item Flags`).
3.  Click any flag to toggle it **Enabled** or **Disabled**.

---

## 🛡️ Protection Flags (Behavior)

These flags restrict how the item can be used. Useful for creating "Soulbound" or special quest items.

| Flag | Description | Use Case |
| :--- | :--- | :--- |
| **UNBREAKABLE** | The item will never lose durability. | Legendary weapons. |
| **PREVENT_DROP** | Prevents **dropping** (Q), putting in **containers** (Chests/Hoppers), or placing in **Item Frames**. | Soulbound items. |
| **PREVENT_DEATH_DROP** | If the player dies, this item **will not drop**. It stays with them when they respawn. | VIP items, Starter gear. |
| **LOST_ON_DEATH** | If the player dies, this item is **permanently destroyed** (it disappears). It does not drop on the ground. | Cursed items, Hardcore mode gear. |
| **PREVENT_CONSUME** | Prevents eating or drinking the item (if it's food/potion). | Artifacts that look like food. |
| **PREVENT_PLACEMENT** | Prevents placing the item as a block or entity (Boats, Armor Stands). | Special blocks meant for trade only. |
| **PREVENT_INTERACT** | Blocks standard right-click interactions (e.g., stripping logs, tilling dirt). | Creating "Wands" that shouldn't act like tools. |

### 🔨 Crafting & Station Protections

Prevent players from modifying or using your items in vanilla stations.

| Flag | Station Blocked |
| :--- | :--- |
| **PREVENT_CRAFTING_USE** | Cannot be used as an ingredient in a **Crafting Table**. |
| **PREVENT_ANVIL_USE** | Cannot be renamed, repaired, or combined in an **Anvil**. |
| **PREVENT_ENCHANT_TABLE** | Cannot be enchanted in an **Enchanting Table**. |
| **PREVENT_SMITHING_USE** | Cannot be upgraded or trimmed in a **Smithing Table**. |

---

## 👁️ Visual Flags (Appearance)

These flags hide standard vanilla text from the item's tooltip (lore). This helps keep your custom items looking clean.

| Flag | Hides... |
| :--- | :--- |
| **HIDE_ATTRIBUTES** | The default attribute stats (e.g., `+7 Attack Damage`). |
| **HIDE_ENCHANTS** | The list of enchantments (e.g., `Sharpness V`). |
| **HIDE_UNBREAKABLE** | The blue `Unbreakable` text. |
| **HIDE_DESTROYS** | The `Can Destroy:` block list (Adventure Mode). |
| **HIDE_PLACED_ON** | The `Can Be Placed On:` block list (Adventure Mode). |
| **HIDE_ADDITIONAL_TOOLTIP** | Extra info on Potions, Maps, Fireworks, etc. |

> **Tip:** If you add custom Passive Attributes, it is recommended to enable **HIDE_ATTRIBUTES** so the vanilla text doesn't clutter your custom lore.