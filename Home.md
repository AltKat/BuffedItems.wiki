# Welcome to BuffedItems Wiki!

**BuffedItems** is a powerful item engine designed to enhance standard Minecraft items by attaching permanent effects, persistent attributes, and scripted abilities.

It features a comprehensive **In-Game GUI Editor**, allowing you to create, manage, and fix your custom items entirely inside the game without editing configuration files manually. It stays true to vanilla mechanics while enabling you to create unique RPG gear, magic wands, consumables, or functional tools.

## 🌟 What does it do?

BuffedItems allows you to take any vanilla item (sword, armor, stick, etc.) and "buff" it with sophisticated properties, creating items that feel alive and dynamic.

### Key Features

* **🛡️ Passive Stats & Effects:**
    * Apply permanent **Potion Effects** (e.g., Speed, Night Vision) or **Attribute Modifiers** (e.g., +Max Health, +Attack Damage).
    * Effects are slot-sensitive and apply automatically:
        * **Hands:** `MAIN_HAND`, `OFF_HAND`
        * **Armor:** `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`
        * **Global:** `INVENTORY` (Applies if the item is anywhere in your inventory!)
    * **Dynamic vs Static Modes:** Choose between performance-heavy NBT attributes or permission-based dynamic application.
<br></br>
* **🎨 Advanced Visuals Engine:**
    * **New in v1.7.0!** Bring items to life with the built-in Particle Engine.
    * **Shapes:** Helix, Vortex, Wings, Sphere, Burst, and more.
    * **Triggers:** Play effects when casting abilities OR passively while wearing/holding the item.
    * **Full Control:** Customize colors, offsets, delays, and durations entirely in-game.
<br></br>
* **⚡ Active Abilities & Scripting:**
    * Turn items into functional tools or spells with **Right-Click** actions.
    * **Advanced Scripting:** Use logic prefixes like `[delay]`, `[chance]`, and `[else]` to create complex mechanics (e.g., RNG-based gambling items or spells that can backfire).
    * **Visual Feedback:** Built-in Cooldowns with BossBar, ActionBar, and Title indicators.
<br></br>
* **🆕 Item Set Bonuses:**
    * Create RPG-style armor sets by grouping your custom items.
    * **Tiered Bonuses:** Grant effects based on how many pieces the player has equipped (e.g., "2 Pieces: Speed I", "4 Pieces: +10 Health").
    * **Smart Detection:** Automatically distinguishes between armor (must be worn) and tools (must be held).
<br></br>
* **🔨 Custom Crafting System:**
    * Create custom shaped recipes (3x3) for your items directly in-game.
    * **Advanced Ingredients:** Supports Vanilla materials, other BuffedItems, and **Exact NBT** items (Base64).
    * **Recipe Book:** Automatically registers your custom recipes to the vanilla green Recipe Book for easy crafting.
<br></br>
* **🔄 Live Item Updates:**
    * Never worry about "legacy" items breaking your game.
    * If you edit an item (e.g., nerf damage or change lore), all existing items in players' inventories will **automatically update** to the new stats the moment they are used or clicked.
<br></br>
* **🔋 Smart Usage Limits (Custom Durability):**
    * Create items with a specific number of uses independent of vanilla durability.
    * **Depletion Actions:** Configure what happens when an item runs out of uses:
        * **DESTROY:** The item disappears.
        * **DISABLE:** The item remains but its ability stops working.
        * **TRANSFORM:** The item morphs into another item (e.g., *Charged Staff* -> *Empty Staff*).
<br></br>
* **🔐 3-Layer Permission System:**
    * Control exactly who can use what.
    * **Main Permission:** Required to hold/benefit from the item.
    * **Active Permission:** Required specifically for the Right-Click ability.
    * **Passive Permission:** Required specifically to gain the passive stats/effects.
<br></br>
* **💎 Cost & Requirement System:**
    * Set strict requirements to use items or upgrades.
    * Supports: **Money (Vault)**, **CoinsEngine**, **Experience**, **Levels**, **Health**, **Hunger**, **Vanilla Items**, and **Custom BuffedItems**.
<br></br>
* **🆙 Upgrade Station:**
    * Create progression paths (e.g., *Iron Sword Lvl 1* -> *Iron Sword Lvl 2*).
    * Configure **Success Rates** and **Risk Factors** (Lose item on fail, keep item but lose ingredients, etc.).
<br></br>
* **🚩 Item Flags & Protections:**
    * **Soulbound:** Keep items on death (`PREVENT_DEATH_DROP`).
    * **Cursed:** Items vanish permanently on death (`LOST_ON_DEATH`).
    * **Restrictions:** Prevent dropping, placing, crafting, or modifying items in Anvils/Smithing Tables.
    * **Visuals:** Hide specific vanilla tooltips like Armor Trims, Attributes, or Enchants.
<br></br>
* **🎨 Customization:**
    * Full **HEX Color** support for names and lore (`&#RRGGBB`).
    * **Custom Model Data** support (Native support for **ItemsAdder** and **Nexo** IDs).

## 📋 Requirements

To run this plugin, your server must meet these requirements:

* **Server Software:** You **must** use **Paper**, Purpur, Pufferfish, or any Paper-based fork. (Spigot is not supported due to API limitations).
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