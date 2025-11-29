# Passive Effects

Passive effects are permanent bonuses that players receive simply by **holding**, **wearing**, or **carrying** a BuffedItem. Unlike active abilities, players do not need to click anything; the effects apply automatically and persist as long as the item remains in the correct slot.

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
| **INVENTORY** | Player just needs to have the item **anywhere** in their inventory (Hotbar or Storage). | Talismans, Charms, RPG Quest Items. |

> **⚠️ Important:** Effects are checked and removed instantly if the player moves the item out of the required slot.

---

## 🧪 Potion Effects

You can apply any vanilla potion effect permanently. The plugin uses a smart refresh system (checking duration every few seconds) to ensure the effect never runs out and doesn't flicker on the screen.

* **Examples:** `SPEED`, `NIGHT_VISION`, `JUMP_BOOST`, `WATER_BREATHING`, `INVISIBILITY`.
* **Configuration:** You only need to set the **Level** (Amplifier).
    * Level 1 = Normal
    * Level 2 = Stronger (e.g., Speed II)

---

## ⚔️ Attributes (Stats)

Attributes modify the player's base stats. This is how you create "RPG-style" items like *"+100 Max Health"* armor or *"+10% Movement Speed"* boots.

### Supported Attributes
BuffedItems supports all vanilla attributes. Common examples:
* `GENERIC_MAX_HEALTH` (Health Points, 2 points = 1 Heart)
* `GENERIC_ATTACK_DAMAGE` (Melee Damage)
* `GENERIC_MOVEMENT_SPEED` (Walking Speed)
* `GENERIC_ARMOR` (Defense Points)
* `GENERIC_ARMOR_TOUGHNESS` (Diamond/Netherite toughness)
* `GENERIC_LUCK` (Luck for fishing/loot)
* `GENERIC_KNOCKBACK_RESISTANCE` (Anti-knockback, 1.0 = 100%)

### Operations (Math Logic)
When adding an attribute, you must select an **Operation** to determine how the math is calculated:

1.  **ADD_NUMBER (Flat Bonus)**
    * Simply adds the number to the stat.
    * *Example:* `GENERIC_MAX_HEALTH` with `10.0` adds **5 Hearts** (10 HP).
2.  **ADD_SCALAR (Percentage Bonus)**
    * Adds a percentage of the base value.
    * *Example:* `GENERIC_MOVEMENT_SPEED` with `0.2` adds **+20% Speed**.
3.  **MULTIPLY_SCALAR_1**
    * Multiplies the total value (advanced usage, similar to ADD_SCALAR but calculates differently in the vanilla formula order).

---

## 🛡️ Smart Stacking Logic

BuffedItems uses a deterministic UUID system to manage attribute stacking. This prevents exploits while allowing fair progression.

### 1. Same Item = No Stack
If a player has two copies of the **exact same item** (same Item ID) in their inventory, the effects **WILL NOT** stack.
* *Scenario:* Player has 2x "Warrior Ring" (+10 Health).
* *Result:* Player gains **+10 Health** total. (Not +20).

### 2. Different Items = Yes Stack
If a player has two **different items** (different Item IDs), the effects **WILL** stack.
* *Scenario:* Player has 1x "Warrior Ring" (+10 Health) and 1x "Berserker Amulet" (+10 Health).
* *Result:* Player gains **+20 Health** total.

> **Technical Detail:** The UUID for the attribute modifier is generated using the formula: `UUID("buffeditems." + ItemID + "." + Slot + "." + AttributeName)`. This ensures uniqueness per item definition.

---

## 🎮 How to Add Passive Effects (In-Game)

1.  Open the editor: `/bi menu`.
2.  Edit your item and click **Chest Minecart** (`Passive Effects`).
3.  **Select a Slot** (e.g., click Iron Chestplate for `CHESTPLATE` or Chest for `INVENTORY`).
4.  Choose the type:
    * **Potion** (Potion Icon)
    * **Attribute** (Iron Sword Icon)
5.  Click **Anvil** (`Add New`) and follow the chat instructions to enter the Level or Amount.