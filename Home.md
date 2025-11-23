# Welcome to BuffedItems Wiki!

**BuffedItems** is a plugin designed to enhance standard Minecraft items by attaching permanent effects, attributes, and command-based abilities. It provides a comprehensive **In-Game GUI** to create and manage these items without needing to edit configuration files manually.

It stays true to vanilla mechanics while allowing server owners to create unique gear, consumables, or functional tools easily.

## 🌟 What does it do?

BuffedItems allows you to take any vanilla item (sword, armor, stick, etc.) and "buff" it with additional properties that are normally hard to configure.

### Key Features

* **🛡️ Passive Stats & Effects:**
    * Apply permanent **Potion Effects** (e.g., Speed, Night Vision) or **Attribute Modifiers** (e.g., +Max Health, +Attack Damage).
    * Effects are applied automatically based on where the item is:
        * **Hands:** `MAIN_HAND`, `OFF_HAND`
        * **Armor:** `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`
        * **Global:** `INVENTORY` (Applies if the item is anywhere in your inventory!)

* **⚡ Active Abilities (Right-Click):**
    * Execute **Commands** (Console or Player) when the item is used.
    * Supports logic prefixes like `[delay]` and `[chance]` to create varied outcomes.
    * Features a built-in **Cooldown** system with visual feedback (BossBar, ActionBar, etc.).

* **💎 Cost & Requirement System:**
    * Set strict requirements to use items or abilities.
    * Supports **Vault (Money)**, **CoinsEngine**, **Experience (Points/Levels)**, **Health**, **Hunger**, **Vanilla Items**, and **Custom BuffedItems**.

* **🆙 Upgrade Station:**
    * Create progression paths for your items (e.g., *Iron Sword Lvl 1* -> *Iron Sword Lvl 2*).
    * Configurable success rates and failure risks via the `/bi upgrade` menu.

* **✨ Smart Validation:**
    * The plugin includes a strict validation system to prevent configuration errors.
    * It proactively checks for typos, negative values, or invalid IDs, preventing the item from loading and logging the exact error to the console.

* **🎨 Customization:**
    * Full **HEX Color** support for names and lore.
    * **Custom Model Data** support (works with resource packs, ItemsAdder, or Nexo).
    * Toggleable Item Flags (Unbreakable, Hide Attributes, Prevent Drop, etc.).

## 🔗 Useful Links

* **Discord Support:** [Join our Server](https://discord.gg/nxY3fc7xz9)
* **Source Code:** [GitHub Repository](https://github.com/altkat/BuffedItems)
* **Download:** [SpigotMC Resource Page](https://www.spigotmc.org/resources/129550/)