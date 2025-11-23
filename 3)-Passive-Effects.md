# Passive Effects

Passive effects are permanent bonuses that players receive simply by **holding**, **wearing**, or **carrying** a BuffedItem. Unlike active abilities, players do not need to click anything; the effects apply automatically.

## 📍 The Slot System

When you add an effect to an item, you must choose **WHERE** the item needs to be for the effect to work.

| Slot Name | Requirement | Best Used For |
| :--- | :--- | :--- |
| **MAIN_HAND** | Player must hold the item in their **Main Hand**. | Weapons, Tools, Wands. |
| **OFF_HAND** | Player must hold the item in their **Off Hand**. | Shields, Totems, Artifacts. |
| **HELMET** | Player must wear the item on their **Head**. | Custom Helmets, Hats. |
| **CHESTPLATE** | Player must wear the item on their **Chest**. | Chestplates, Elytra. |
| **LEGGINGS** | Player must wear the item on their **Legs**. | Leggings, Pants. |
| **BOOTS** | Player must wear the item on their **Feet**. | Boots, Shoes. |
| **INVENTORY** | Player just needs to have the item **anywhere** in their inventory. | Talismans, Charms, RPG Quest Items. |

> **⚠️ Important:** Effects are removed instantly if the player moves the item out of the required slot.

---

## 🧪 Potion Effects

You can apply any vanilla potion effect permanently. The plugin intelligently refreshes these effects so they never run out and don't flicker.

* **Examples:** `SPEED`, `NIGHT_VISION`, `JUMP_BOOST`, `WATER_BREATHING`.
* **Configuration:** You only need to set the **Level** (Amplifier).
    * Level 1 = Normal
    * Level 2 = Stronger (e.g., Speed II)

---

## ⚔️ Attributes (Stats)

Attributes modify the player's base stats. This is how you create "RPG-style" items like *"+100 Max Health"* armor.

### Supported Attributes
BuffedItems supports all vanilla attributes, including:
* `GENERIC_MAX_HEALTH` (Health Points, 2 points = 1 Heart)
* `GENERIC_ATTACK_DAMAGE` (Melee Damage)
* `GENERIC_MOVEMENT_SPEED` (Walking Speed)
* `GENERIC_ARMOR` (Defense Points)
* `GENERIC_LUCK` (Luck for fishing/loot)
* `GENERIC_KNOCKBACK_RESISTANCE` (Anti-knockback)

### Operations (How math works)
When adding an attribute, you must select an **Operation**:

1.  **ADD_NUMBER (Flat Bonus)**
    * Simply adds the number to the stat.
    * *Example:* `GENERIC_MAX_HEALTH` with `10.0` adds **5 Hearts**.
2.  **ADD_SCALAR (Percentage Bonus)**
    * Adds a percentage of the base value.
    * *Example:* `GENERIC_MOVEMENT_SPEED` with `0.2` adds **+20% Speed**.

---

## 🎮 How to Add Passive Effects (In-Game)

1.  Open the editor: `/bi menu`.
2.  Edit your item and click **Chest Minecart** (`Passive Effects`).
3.  **Select a Slot** (e.g., click Iron Chestplate for `CHESTPLATE`).
4.  Choose the type:
    * **Potion** (Potion Icon)
    * **Attribute** (Iron Sword Icon)
5.  Click **Anvil** (`Add New`) and follow the chat instructions.

---

## 🛡️ Stacking & Logic

* **Potion Stacking:** If a player has two items giving `SPEED`, the plugin will apply the **highest level**. They do not stack (e.g., Speed 1 + Speed 2 = Speed 2).
* **Attribute Stacking:** Attributes **DO** stack from different items.
    * *Example:* A helmet giving `+10 Health` and boots giving `+5 Health` will give the player `+15 Health` total.
* **Duplicate Prevention:** You cannot stack the *exact same item* twice to double the stats. The plugin uses a smart UUID system to prevent this exploit.