# Visuals and Particles

BuffedItems features a powerful **Visual Engine** that allows you to attach stunning effects to your items. This system is unified across both **Passive Effects** (always on/on equip) and **Active Abilities** (on cast/cooldown).

---

## 🎨 The Visual Engine

The visual engine is divided into 5 main categories. You can mix and match any of these for any item.

| Visual Type | Description |
| :--- | :--- |
| **Particles** | Spawns Minecraft particles in complex shapes (Circles, Helix, Wings, etc.). |
| **Boss Bar** | Shows a custom Boss Bar at the top of the screen. |
| **Action Bar** | Sends a text message above the hotbar. |
| **Title** | Displays a large title/subtitle on the screen. |
| **Sound** | Plays a custom sound effect. |

---

## ✨ Particle Engine

The Particle Engine is the core of the visual system. You can create complex shapes without writing a single line of code.

### 1. Particle Shapes
When adding a particle effect, you must choose a **Shape**.

| Shape | Description |
| :--- | :--- |
| **POINT** | Spawns a single particle at a specific location (or offset). |
| **OFFSET** | Spawns multiple particles randomly within a radius (like vanilla explosion effects). |
| **CIRCLE** | Creates a 2D circle around the player. |
| **HELIX** | Creates a rising spiral (DNA shape) around the player. |
| **SPHERE** | Creates a 3D sphere of particles. |
| **BURST** | An explosion of particles moving outwards. |
| **VORTEX** | A complex double-helix funnel shape (tornado-like). |
| **WING** | Creates angel/demon wings on the player's back. |

### 2. Common Settings
Most shapes share these settings:

*   **Particle:** The type of particle (e.g., `FLAME`, `REDSTONE`, `VILLAGER_HAPPY`).
*   **Color:** (Only for `REDSTONE`, `SPELL_MOB`, `NOTE`) The RGB color of the particle.
*   **Radius:** How big the shape is.
*   **Count:** How many particles to spawn per tick (density).
*   **Period:** (For animated shapes like Helix/Circle) How fast the animation spins.
*   **Height:** (For 3D shapes) How tall the shape is.
*   **Speed:** How fast the individual particles move (or their "data" value).

### 3. Special Particles
Some particles require extra data:
*   **DUST (Redstone):** Requires **Color** and **Size**.
*   **ITEM / BLOCK / FALLING_DUST:** Requires a **Material** (e.g., `STONE`, `DIAMOND_SWORD`).

---

## 🛡️ Passive Visuals

Passive visuals are attached to items held or worn by the player.

### Triggers
You can choose **WHEN** the visual appears:
1.  **ON_EQUIP:** Triggered **once** when the player puts on the item.
    *   *Best for:* Sounds, Titles, Quick Flashy Particles.
2.  **CONTINUOUS:** Loops forever while the item is equipped.
    *   *Best for:* Auras, Trails, Permanent Boss Bars.

### Conflict Handling
If a player wears multiple items with **CONTINUOUS** effects (e.g., a Helmet and a Chestplate both with particles), the plugin uses a **Priority System**:
`MAIN_HAND > OFF_HAND > HELMET > CHESTPLATE > LEGGINGS > BOOTS`

*   Only **one** item's continuous particles are shown at a time to prevent lag and visual clutter.
*   *Example:* If you hold a Sword (Main Hand) with a Flame Aura, it will override your Helmet's Water Aura.

---

## ⚔️ Active Visuals

Active visuals are tied to **Abilities**.

### 1. Cast Visuals
Triggered instantly when the player **successfully casts** the ability.
*   *Usage:* Explosion effects, "Charging" sounds, Message saying "Ability Used!".

### 2. Cooldown Visuals
Triggered while the item is **on cooldown**.
*   *Usage:* A looping particle effect that indicates the item is "recharging".
*   *Note:* Cooldown visuals stop automatically when the cooldown is ready.

---

## 📊 Bars & Titles

> **💡 Tip:** All text fields (Titles, Messages, Boss Bar Names) support **PlaceholderAPI** placeholders (e.g., `%player_name%`, `%server_time%`).

### Boss Bar
*   **Title:** The text displayed above the bar.
*   **Color:** Pink, Blue, Red, Green, Yellow, Purple, White.
*   **Style:** Solid, Segmented (6, 10, 12, 20).
*   **Mode:**
    *   `ON_EQUIP`: Shows for X seconds then disappears.
    *   `CONTINUOUS`: Stays on screen as long as you hold the item.

### Action Bar
*   **Message:** Supports hex colors and placeholders.
*   **Duration:** How long the message stays (for `ON_EQUIP` mode).

### Sound
*   **Sound:** Minecraft sound name (e.g., `ENTITY_PLAYER_LEVELUP`, `BLOCK_ANVIL_LAND`).
*   **Pitch/Volume:** Customize the audio.
*   **Delay:** Wait X seconds before playing.
