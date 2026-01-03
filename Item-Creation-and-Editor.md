# Item Creation & Editor

The core of BuffedItems is its powerful **In-Game GUI Editor**. You can create, edit, duplicate, and manage all your custom items visually without ever touching a config file.

## 🖥️ Main Menu

To open the main menu, run the following command:
> `/bi menu`

This menu lists all your existing items. Items are sorted alphabetically by ID.

### Managing Items
In the main menu, you can interact with items using specific clicks:

| Interaction | Action | Description |
| :--- | :--- | :--- |
| **Left-Click** | 📝 **Edit** | Opens the **Item Editor** for this item. |
| **Shift + Left-Click** | 🎒 **Get** | Gives a stack of this item to your inventory. |
| **Right-Click** | 🗑️ **Delete** | Deletes the item (requires confirmation in a separate menu). |
| **Shift + Right-Click** | 📑 **Duplicate** | Creates an exact copy of the item. You will be asked to type a **New ID** in chat. |

---

## 🆕 Creating a New Item

1. Open the menu (`/bi menu`).
2. Click the **Anvil** icon (`Create New Item`) at the bottom center.
3. Type a unique **ID** for your item in the chat (e.g., `fire_sword`, `super_cookie`).
    * *Note: IDs must be unique, lowercase, and use underscores instead of spaces.*
4. The plugin will create the item and immediately open the **Item Editor**.

---

## 🛠️ The Item Editor

The Editor Menu is the control center for your item.

### 🔍 Live Preview (Slot 4)
The item shown at the top center is a **real-time preview** of your custom item as it would appear in-game.
* **Left-Click:** Toggles **"Preview Details"** mode. This reveals hidden stats, flags, and NBT tags in the lore for debugging.
* **Right-Click:** Prints a detailed **Item Report** to your chat (ID, Material, Perms, etc.).

### ⚙️ Basic Settings

| Icon | Setting | Description |
| :--- | :--- | :--- |
| 🏷️ **Name Tag** | **Display Name** | Set the name of the item. Supports **Hex Colors** (e.g., `&#FF0000Fire Sword`). |
| 🌿 **Grass Block** | **Material** | Change the item type (e.g., `DIAMOND_SWORD`, `STICK`). Opens a searchable material selector. |
| 📖 **Book** | **Lore** | Add or edit the item's description text. Supports pagination for long descriptions. |
| 📄 **Paper** | **Permissions** | Configure the 3-Layer Permission System (Main, Active, Passive). |
| 🛡️ **Armor Stand** | **Model Data** | Set **Custom Model Data** for resource packs. (See below). |
| 🎨 **Cyan Dye** | **Armor Color** | *(Leather Armor Only)* Set the dye color using **Hex Codes** (e.g., `#FF0000`). |

### 🔧 Toggles & Sub-Menus

| Icon | Setting | Description |
| :--- | :--- | :--- |
| 🔆 **Beacon** | **Glow** | Toggles the enchantment glint (glowing effect) on/off. |
| 📘 **Ench. Book** | **Enchantments** | Add/Remove enchantments. Supports custom enchantments registered on the server. |
| 🚩 **Redstone Torch** | **Item Flags** | Toggle behavioral flags like `Unbreakable`, `Prevent Drop`, `Hide Attributes`, etc. |
| 🛒 **Chest Minecart** | **Passive Effects** | Manage permanent stats (Potion Effects & Attributes) based on slots. |
| ⏰ **Clock** | **Active Abilities** | Configure Right-Click abilities, cooldowns, scripts, and costs. |

---

## 🎨 Custom Model Data (Resource Packs)

BuffedItems has native integration for **ItemsAdder** and **Nexo**. You don't need to manually look up integer IDs.

When editing **Model Data** (Armor Stand Icon), you can type:

1.  **Direct Integer:** `10001` (Standard resource pack usage).
2.  **ItemsAdder ID:** `itemsadder:namespace:item_id` (e.g., `itemsadder:my_pack:ruby_sword`).
3.  **Nexo ID:** `nexo:item_id` (e.g., `nexo:viking_helmet`).

> The plugin will automatically resolve these IDs to the correct integer `CustomModelData` defined by those plugins.

---

## 📑 How to Duplicate an Item

If you want to create a "Level 2" version of a sword, don't start from scratch!

1. Go to the Main Menu (`/bi menu`).
2. Hold **Shift** and **Right-Click** the item you want to copy.
3. Type a **NEW ID** in the chat (e.g., `fire_sword_lvl2`).
4. Done! You now have an exact copy to edit.