# Welcome to BuffedItems Wiki!

**BuffedItems** is a plugin designed to enhance standard Minecraft items by attaching permanent effects, attributes, and command-based abilities.

It provides a comprehensive **In-Game GUI Editor**. You can create, manage, and fix your custom items entirely inside the game without editing configuration files manually. It stays true to vanilla mechanics while allowing you to create unique gear, consumables, or functional tools.

## 🌟 What does it do?

BuffedItems allows you to take any vanilla item (sword, armor, stick, etc.) and "buff" it with additional properties.

### Key Features

* **🛡️ Passive Stats & Effects:**
    * Apply permanent **Potion Effects** (e.g., Speed, Night Vision) or **Attribute Modifiers** (e.g., +Max Health, +Attack Damage).
    * Effects apply automatically based on the slot:
        * **Hands:** `MAIN_HAND`, `OFF_HAND`
        * **Armor:** `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`
        * **Global:** `INVENTORY` (Applies if the item is anywhere in your inventory!)

* **⚡ Active Abilities (Right-Click):**
    * Execute **Commands** (Console or Player) when the item is used.
    * Supports logic prefixes like `[delay]` and `[chance]` to create varied outcomes.
    * Includes a built-in **Cooldown** system with visual feedback (BossBar, ActionBar, Title).

* **💎 Cost & Requirement System:**
    * Set strict requirements to use items or abilities.
    * Supports: **Money (Vault)**, **CoinsEngine**, **Experience**, **Health**, **Hunger**, **Vanilla Items**, and **Custom BuffedItems**.

* **🆙 Upgrade Station:**
    * Create progression paths for your items (e.g., *Iron Sword Lvl 1* -> *Iron Sword Lvl 2*).
    * Configure success rates, ingredients, and failure risks via the `/bi upgrade` menu.

* **✨ Smart Validation:**
    * The plugin includes a strict validation system.
    * It checks for typos, negative values, or invalid IDs automatically, preventing errors from breaking the plugin.

* **🎨 Customization:**
    * Full **HEX Color** support for names and lore.
    * **Custom Model Data** support (works with resource packs, **ItemsAdder**, or **Nexo**).
    * Toggleable Item Flags (Unbreakable, Hide Attributes, Prevent Drop, etc.).

## 📋 Requirements

To run this plugin, your server must meet these requirements:

* **Server Software:** You **should** use **Paper**, Purpur, Pufferfish, or any other paper based software.
* **Minecraft Version:** 1.21 or newer.
* **Java Version:** Java 17 or newer.

## 🚀 Installation

1.  Download the `BuffedItems.jar` file.
2.  Stop your server.
3.  Place the file into your server's `plugins` folder.
4.  Start your server.
5.  Use `/bi menu` to start creating items!

## 🔗 Useful Links

* **Discord Support:** [Join our Server](https://discord.gg/nxY3fc7xz9)
* **Source Code:** [GitHub Repository](https://github.com/altkat/BuffedItems)
* **Download:** [SpigotMC Resource Page](https://www.spigotmc.org/resources/129550/) | [GitHub Releases](https://github.com/altkat/BuffedItems/releases/)