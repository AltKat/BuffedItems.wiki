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

* **⚡ Active Abilities & Scripting:**
    * Turn items into wands or consumables with **Right-Click** actions.
    * **Advanced Scripting:** Use logic prefixes like `[delay]`, `[chance]`, and `[else]` to create complex mechanics (e.g., gambling items or spells that can backfire).
    * Built-in **Cooldowns** with visual feedback (BossBar, ActionBar, Title).

* **🔐 3-Layer Permission System:**
    * Control exactly who can use what.
    * **Main Permission:** Required to hold/use the item.
    * **Active Permission:** Required specifically for the Right-Click ability.
    * **Passive Permission:** Required specifically to get the stats/effects.

* **💎 Cost & Requirement System:**
    * Set strict requirements to use items or upgrades.
    * Supports: **Money (Vault)**, **CoinsEngine**, **Experience**, **Health**, **Hunger**, **Vanilla Items**, and **Custom BuffedItems**.

* **🆙 Upgrade Station:**
    * Create progression paths (e.g., *Iron Sword Lvl 1* -> *Iron Sword Lvl 2*).
    * Configure **Success Rates** and **Risk Factors** (Lose item on fail, keep item but lose ingredients, etc.).

* **🚩 Item Flags & Protections:**
    * Create **Soulbound** items (`PREVENT_DEATH_DROP`) that stay with players when they die.
    * Create **Cursed** items (`LOST_ON_DEATH`) that vanish permanently on death.
    * Prevent dropping, placing, or crafting with specific items.

* **✨ Smart Validation:**
    * The plugin includes a strict validation system.
    * It checks for typos, negative values, or invalid IDs automatically, preventing errors from breaking the plugin.

* **🎨 Customization:**
    * Full **HEX Color** support for names and lore.
    * **Custom Model Data** support (works with resource packs, **ItemsAdder**, or **Nexo**).

## 📋 Requirements

To run this plugin, your server must meet these requirements:

* **Server Software:** You **should** use **Paper**, Purpur, Pufferfish, or any paper based software.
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
* **Download:** [SpigotMC Resource Page](https://www.spigotmc.org/resources/129550/)