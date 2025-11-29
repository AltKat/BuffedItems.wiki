# Integrations

BuffedItems works perfectly on its own, but it becomes even more powerful when combined with other plugins.

## 🔌 PlaceholderAPI (PAPI)

Support for PlaceholderAPI allows you to use dynamic variables in your items and messages.

### Supported Locations
You can use placeholders (e.g., `%player_name%`, `%vault_eco_balance%`) in:
1.  **Item Display Names & Lore:**
    * *Note:* These are parsed **once** when the item is crafted or given. They do not update automatically in the inventory (to prevent lag).
    * *Example:* "Sword of %player_name%" becomes "Sword of AltKat".
2.  **Active Ability Messages:**
    * Chat, Title, Action Bar, and Boss Bar messages support live placeholders.
3.  **Active Commands:**
    * You can use placeholders in console/player commands (e.g., `give %player_name% diamond`).

---

## 💰 Economy Integrations

You can require players to pay money or custom currencies to use items or upgrade them.

### 1. Vault (Economy)
* **Requirement:** Vault + An Economy Plugin (EssentialsX, CMI, etc.).
* **Usage:** Select the `MONEY` cost type in the Usage Costs or Upgrade Ingredients menu.

### 2. CoinsEngine (Custom Currencies)
* **Requirement:** [CoinsEngine](https://www.spigotmc.org/resources/84121/) plugin.
* **Usage:** Select the `COINSENGINE` cost type.
* **Setup:** You will need to provide the **Currency ID** (e.g., `mob_coins`) defined in your CoinsEngine config.

---

## 🎨 Resource Pack Plugins (ItemsAdder & Nexo)

BuffedItems has **native support** for custom textured items from ItemsAdder and Nexo. You do not need to manually look up integer IDs.

### How to use it:
In the Item Editor (`/bi menu` -> Edit -> **Model Data**), you can type special formats instead of raw numbers.

| Plugin | Format | Example |
| :--- | :--- | :--- |
| **ItemsAdder** | `itemsadder:namespace:item_id` | `itemsadder:my_pack:ruby_sword` |
| **Nexo** | `nexo:item_id` | `nexo:viking_helmet` |

### How it works?
The plugin automatically looks up the `CustomModelData` integer assigned to that ID by the respective plugin and applies it to your BuffedItem.

> **⚠️ Important:** This integration only copies the **Texture/Model** (Visuals). It does not copy the stats, abilities, or behaviors of the ItemsAdder/Nexo item. You must configure the stats within BuffedItems.

---

## 👨‍💻 Developer API

BuffedItems provides access to its internal managers for developers who want to hook into the system.

### Accessing the API
You can access the main instance and managers via the `BuffedItems` class.

```java

// Get the main instance
BuffedItems plugin = BuffedItems.getPlugin(BuffedItems.class);

// Access Managers
ItemManager itemManager = plugin.getItemManager();
BuffedItem item = itemManager.getBuffedItem("my_custom_sword");

if (item != null) {
    // Do something with the item data
}
```

### Maven Dependency

(Artifact details coming soon)

## 💡 Missing an Integration?
Do you need support for a specific plugin? Feel free to request it on our [Discord Server](https://discord.gg/nxY3fc7xz9)! We are always open to suggestions.