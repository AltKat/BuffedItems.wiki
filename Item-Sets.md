# Item Sets

BuffedItems v1.4.0 introduces the **Item Set System**, allowing you to create RPG-style equipment collections. Players receive special bonuses based on how many pieces of a set they are currently using.

## 🎮 Managing Sets In-Game

You can create and configure sets entirely through the GUI.

1.  Open the main menu: `/bi menu`.
2.  Click the **Golden Chestplate** icon (`Item Sets`).
3.  Click the **Anvil** (`Create New Set`) to start.

---

## 🧩 How It Works

### 1. Defining a Set
A set is a collection of **BuffedItem IDs**. You can group any items together (e.g., a Helmet, a Sword, and a Talisman).

> **⚠️ Single Set Rule:** An item can only belong to **one** set at a time. If you try to assign the same Item ID to multiple sets, the plugin will report a configuration error.

* **Display Name:** The friendly name of the set (e.g., *"Paladin's Oath"*).
* **Items:** The specific custom items that belong to this set.

### 2. Equipment Logic (Important!)
The plugin is smart about checking player equipment:

* **Armor Items:** (Helmets, Chestplates, Leggings, Boots, Elytra).
    * **Requirement:** MUST be worn in the correct armor slot.
    * *Note:* Holding a chestplate in your hand does **not** count towards the set.
* **Hand Items:** (Swords, Tools, Wands, etc.).
    * **Requirement:** MUST be held in the **Main Hand** or **Off-Hand**.
* **Inventory Items:**
    * Currently, items sitting passively in the inventory grid do not count towards sets.

### 3. Tiered Bonuses
You can define effects that unlock at specific piece counts.

* **Example:**
    * **2 Pieces:** Grants `Speed I`.
    * **4 Pieces:** Grants `Strength II` + `+10 Health`.

> **Cumulative Logic:** Bonuses stack. If a player has 4 pieces, they receive **BOTH** the "2 Piece" and "4 Piece" bonuses.

---

## 🛠️ Creating a Set (Step-by-Step)

1.  **Create:** In the Set Menu (`/bi menu` -> Sets), click the Anvil and type an ID (e.g., `magma_set`).
2.  **Add Items:** Click **"Manage Items"** (Diamond Chestplate icon).
    * Click **"Add Item"** and select your custom items from the list.
3.  **Add Bonuses:** Click **"Manage Bonuses"** (Enchanting Table icon).
    * Click **"Add Bonus Tier"** and type the required number (e.g., `2`).
    * Click the new `2 Pieces Bonus` icon to add **Potion Effects** or **Attributes** to it.

---

## 📝 Configuration Example

Sets are stored in `sets.yml`.

```yaml
sets:
  guardian_set:
    display_name: "&bGuardian Set"
    items:
      - guardian_helmet
      - guardian_chestplate
      - guardian_shield
    bonuses:
      2:
        attributes:
          - GENERIC_ARMOR;ADD_NUMBER;2.0
      3:
        potion_effects:
          - DAMAGE_RESISTANCE;1
```