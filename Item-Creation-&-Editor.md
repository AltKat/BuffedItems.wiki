# Item Creation & Editor

The core of BuffedItems is its powerful In-Game GUI Editor. You can create, edit, duplicate, and manage all your custom items without ever touching a config file.

## 🖥️ Main Menu

To open the main menu, run the following command:
> `/bi menu`

This menu lists all your existing items.

### Managing Items
In the main menu, you can interact with items using specific clicks:

| Interaction | Action | Description |
| :--- | :--- | :--- |
| **Left-Click** | 📝 **Edit** | Opens the **Item Editor** for this item. |
| **Shift + Left-Click** | 🎒 **Get** | Gives a stack of this item to your inventory. |
| **Right-Click** | 🗑️ **Delete** | Deletes the item (requires confirmation). |
| **Shift + Right-Click** | 📑 **Duplicate** | Creates a copy of the item with a new ID. Useful for creating variations! |

---

## 🆕 Creating a New Item

1. Open the menu (`/bi menu`).
2. Click the **Anvil** icon (`Create New Item`) at the bottom.
3. Type a unique **ID** for your item in the chat (e.g., `fire_sword`, `super_cookie`).
    * *Note: IDs must be unique and use English characters/underscores.*
4. The plugin will create the item and immediately open the **Item Editor**.

---

## 🛠️ The Item Editor

When you edit an item, you will see a menu with various options.

### 🔍 Live Preview (Slot 4)
The item shown at the top center is a **real-time preview** of your custom item.
* **Left-Click:** Toggle "Preview Details" mode (shows active stats/flags in lore).
* **Right-Click:** Print the item's raw report to your chat.

### ⚙️ Basic Settings

| Icon | Setting | Description |
| :--- | :--- | :--- |
| 🏷️ **Name Tag** | **Display Name** | Set the name of the item. Supports Hex colors (`&#FF0000`). |
| 🌿 **Grass Block** | **Material** | Change the item type (e.g., `DIAMOND_SWORD`, `STICK`). Opens a selector menu. |
| 📖 **Book** | **Lore** | Add or edit the item's description text. |
| 📄 **Paper** | **Permissions** | Set usage permissions (See [Commands & Permissions](commands-and-permissions) page). |
| 🛡️ **Armor Stand** | **Model Data** | Set **Custom Model Data** for resource packs. Supports `1001` (int), `itemsadder:id`, or `nexo:id`. |

### 🔧 Toggles & Sub-Menus

| Icon | Setting | Description |
| :--- | :--- | :--- |
| 🔆 **Beacon** | **Glow** | Toggles the enchantment glint (glowing effect) on/off. |
| 📘 **Ench. Book** | **Enchantments** | Add vanilla enchantments (e.g., Sharpness 10, Protection 5). (Custom enchantment plugins supported!) |
| 🚩 **Redstone Torch** | **Item Flags** | Toggle special properties like `Unbreakable`, `Hide Attributes`, `Prevent Drop`, etc. |
| 🛒 **Chest Minecart** | **Passive Effects** | Manage permanent stats like Potion Effects and Attributes. |
| ⏰ **Clock** | **Active Abilities** | Configure right-click abilities, cooldowns, commands, and costs. |

---

## 📑 How to Duplicate an Item

If you want to create a "Level 2" version of a sword, don't start from scratch!

1. Go to the Main Menu (`/bi menu`).
2. Hold **Shift** and **Right-Click** the item you want to copy.
3. Type a **NEW ID** in the chat (e.g., `fire_sword_lvl2`).
4. Done! You now have an exact copy to edit.