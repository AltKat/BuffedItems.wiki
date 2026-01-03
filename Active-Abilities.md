# Active Abilities

Active Abilities allow players to **Right-Click** their custom items to trigger special actions. This turns simple items into magic wands, consumables, or powerful artifacts.

## ⚙️ Enabling Active Mode

By default, items are "Passive Only". To enable active abilities:

1. Open the Item Editor (`/bi menu`).
2. Click the **Clock** icon (`Active Abilities`).
3. Click the **Lever** (`Active Mode: OFF`) to toggle it **ON**.

---

## ⏱️ Timers & Cooldowns

Manage how often the item can be used.

| Setting | Description |
| :--- | :--- |
| **Cooldown** | The time (in seconds) a player must wait before using the item again. |
| **Effect Duration** | Controls how long **Temporary Effects** (Potions/Attributes) last. *Does not affect commands.* |

---

## 🔋 Usage Limits (Custom Durability)

You can limit how many times an item's ability can be used before it depletes. This works independently of vanilla durability.

### 1. Max Usage
Set the total number of charges (e.g., `50`). Set to `-1` for unlimited uses.

### 2. Depletion Actions
What happens when the usage reaches 0?

| Action | Result | Use Case |
| :--- | :--- | :--- |
| **DISABLE** | The item remains in the inventory, but the ability **stops working**. | Rechargable batteries, empty wands. |
| **DESTROY** | The item is removed from the inventory. | Consumables, one-time scrolls. |
| **TRANSFORM** | The item is instantly replaced by another BuffedItem. | *Charged Staff* -> *Empty Staff*. |

> **Note:** For `TRANSFORM`, you must specify the **Target Item ID** in the usage menu.

### 3. Dynamic Lore & Messages
The plugin automatically updates the item's lore to show remaining uses.

* **Usage Lore:** The line shown while the item has charges (e.g., `Charges: {remaining_uses}/{total_uses}`).
* **Depleted Lore:** The line shown when it reaches 0 (e.g., `&c[EMPTY]`).
* **Depletion Notification:** Message sent to chat at the exact moment it breaks/depletes.
* **Denial Message:** Message sent if a player tries to click an empty item.

---

## 🎨 Visual Feedback

When an item is on cooldown, the player needs to know when it will be ready. You can toggle these indicators in the **Visual Settings** menu (`Painting` icon).

> **New in v1.7.0:** You can now configure advanced Particles and Sounds! Check out the **[Visuals and Particles](Visuals-and-Particles)** page.

| Visual | Description |
| :--- | :--- |
| **💬 Chat** | Sends a message: *"You must wait X seconds."* |
| **📺 Title** | Shows a big title/subtitle on screen. |
| **➖ Action Bar** | Shows a compact timer above the hotbar (`Cooldown: 3.5s`). |
| **👿 Boss Bar** | Shows a progress bar at the top of the screen. |

### Boss Bar Customization
Match the bar to your item's theme:
* **Color:** `RED`, `BLUE`, `GREEN`, `PINK`, `PURPLE`, `YELLOW`, `WHITE`.
* **Style:** `SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20`.

---

## 🔊 Sound Effects

Configure audio cues in the **Sound Settings** menu (`Jukebox` icon).

| Event | Trigger | Default Sound |
| :--- | :--- | :--- |
| **✅ Success** | Ability used successfully. | `ENTITY_EXPERIENCE_ORB_PICKUP` |
| **⏳ Cooldown** | Clicked while on cooldown. | `ENTITY_VILLAGER_NO` |
| **❌ Cost Fail** | Player couldn't afford the cost. | `BLOCK_NOTE_BLOCK_HARP` |
| **💥 Depletion** | Item ran out of charges/broke. | `ENTITY_ITEM_BREAK` |
| **🚫 Depleted Try** | Clicked an empty/disabled item. | `BLOCK_DISPENSER_FAIL` |

---

## ⚡ Temporary Effects

Unlike Passive Effects (which are permanent), these apply only for the **Effect Duration** when the item is used.

* **Potion Effects:** Give `SPEED`, `REGENERATION`, etc. for X seconds.
* **Attributes:** Give a temporary stat boost (e.g., `+50 Attack Damage` for 5 seconds).

---

## 🎮 Scripting & Costs

The true power of Active Items lies in Commands and Costs.

* **[Scripting Guide](active-commands-scripting):** Learn how to use `[chance]`, `[delay]`, and `[console]` to run commands.
* **[Cost System](cost-system):** Learn how to require Money, XP, Health, or Items to use the ability.