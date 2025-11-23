# Active Abilities

Active Abilities allow players to **Right-Click** their custom items to trigger special actions. This turns simple items into magic wands, consumables, or powerful artifacts.

## ⚙️ How to Enable Active Mode

By default, items are "Passive Only". To enable abilities:

1. Open the Item Editor (`/bi menu`).
2. Click the **Clock** icon (`Active Abilities`).
3. Click the **Lever** (`Active Mode: OFF`) to toggle it **ON**.

---

## ⏱️ Core Settings

Inside the **Active Abilities** menu, you need to configure two main timers:

### 1. Cooldown
* **What is it?** The time (in seconds) a player must wait before using the item again.
* **Visuals:** The plugin automatically handles cooldown countdowns (see Visual Feedback below).

### 2. Effect Duration
* **What is it?** If your item gives temporary stats (like `Strength II` for 5 seconds), this setting controls how long they last.
* **Note:** This does not affect commands (commands run instantly). It only affects **Active Potion Effects** and **Active Attributes**.

---

## 🎨 Visual Feedback (Cooldowns)

When an item is on cooldown, the player needs to know when it will be ready. BuffedItems provides 4 visual indicators. You can enable/disable them individually in the **Visual Settings** menu (`Painting` icon).

| Visual Type | Description | Customizable? |
| :--- | :--- | :--- |
| **💬 Chat** | Sends a message: *"You must wait X seconds."* | ✅ Yes, fully editable message. |
| **📺 Title** | Shows a big title on screen with the remaining time. | ✅ Yes, supports Title & Subtitle. |
| **➖ Action Bar** | Shows a compact timer just above the hotbar. | ✅ Yes. |
| **👿 Boss Bar** | Shows a progress bar at the top of the screen that drains as the cooldown passes. | ✅ **Highly Customizable!** |

### Boss Bar Customization
You can change the Boss Bar style to match your item's theme:
* **Color:** `RED`, `BLUE`, `GREEN`, `PINK`, `PURPLE`, `YELLOW`, `WHITE`.
* **Style:** `SOLID` (Continuous bar), `SEGMENTED_6`, `SEGMENTED_10`, etc.

---

## 🔊 Sound Effects

Audio cues are crucial for game feel. You can configure sounds for specific events in the **Sound Settings** menu (`Jukebox` icon).

| Event | When it plays... | Default Sound |
| :--- | :--- | :--- |
| **✅ Success** | When the item is used successfully. | `ENTITY_EXPERIENCE_ORB_PICKUP` |
| **⏳ Cooldown** | When clicking while on cooldown. | `ENTITY_VILLAGER_NO` |
| **❌ Cost Fail** | When the player can't afford the cost (money/mana). | `BLOCK_NOTE_BLOCK_HARP` |

### Using Custom Sounds
You can use vanilla sounds (e.g., `ENTITY_GENERIC_EXPLODE`) or custom sounds from your **Resource Pack**.
* **Format:** `SOUND_NAME;VOLUME;PITCH`
* **Example:** `custom:magic_wand_cast;1.0;1.5`

---

## ⚡ Temporary Effects

Unlike Passive Effects (which are permanent), Active Effects are temporary.

* **Potion Effects:** Apply `SPEED`, `REGENERATION`, etc., for the duration set in **Effect Duration**.
* **Attributes:** Give temporary stats like `+50 Attack Damage` for a short burst.

> **Tip:** Use this to create "Ultimate Abilities" or temporary power-ups!

---

## 🎮 Commands (Brief Overview)

The most powerful part of Active Abilities is the **Command System**. You can execute console or player commands when the item is used.

* Run as **Console** (Admin commands).
* Add **Delays** (Wait 2 seconds, then strike lightning).
* Add **Chances** (50% chance to succeed).

*(For a full guide on scripting commands, see the next page: [Active Commands Scripting](active-commands-scripting))*