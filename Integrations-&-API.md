# Integrations & API

BuffedItems works perfectly on its own, but it becomes even more powerful when combined with other plugins. Here is how to set up integrations.

## 🔌 PlaceholderAPI (PAPI)

This allows you to use dynamic variables in your items and messages.

* **Where can I use placeholders?**
    * Item Display Name & Lore (Parsed when the item is given/created).
    * Active Ability Messages (Chat, Title, Action Bar, Boss Bar).
    * Active Commands.

* **Examples:**
    * `%player_name%` - Shows the player's name.
    * `%vault_eco_balance%` - Shows the player's money.
    * `%server_online%` - Shows online player count.

> **Note:** Placeholders in the **Lore** are static. They do not update automatically while the item is in the inventory. They are set to the values at the moment the item is crafted or given.

---

## 💰 Economy Integrations

You can require players to pay money or custom currencies to use items or upgrades.

### 1. Vault (Economy)
* **Requirement:** Vault + An Economy Plugin (EssentialsX, CMI, etc.).
* **Usage:** Use the `MONEY` cost type in the editor.

### 2. CoinsEngine (Custom Currencies)
* **Requirement:** CoinsEngine plugin.
* **Usage:** Use the `COINSENGINE` cost type in the editor.
* **Configuration:** You will need the **Currency ID** (e.g., `mob_coins`) from CoinsEngine.

---

## 🎨 Resource Pack Plugins (ItemsAdder & Nexo)

BuffedItems has native support for **ItemsAdder** and **Nexo**. You don't need to look up magic numbers for Custom Model Data manually; just tell BuffedItems which custom item you want to mimic.

### How to use it:
In the Item Editor (`/bi menu` -> Edit -> **Model Data**), you can type special formats instead of numbers.

| Plugin | Format | Example |
| :--- | :--- | :--- |
| **ItemsAdder** | `itemsadder:item_id` | `itemsadder:firesword_sword` |
| **Nexo** | `nexo:item_id` | `nexo:forest_sword` |

**What happens?**
BuffedItems will automatically find the correct `CustomModelData` integer from that plugin and apply it to your BuffedItem.

> **Important:** This only applies the **Texture/Model**. It does not copy the stats or behaviors of the ItemsAdder/Nexo item. You must configure the stats in BuffedItems.

---

## 👨‍💻 Developer API

If you are a developer, you can hook into BuffedItems to check custom items or cooldowns.

### Maven Dependency
*(Coming soon)*

### Accessing the API
First, get the plugin instance:
```java
import io.github.altkat.BuffedItems.BuffedItems;

BuffedItems api = BuffedItems.getPlugin(BuffedItems.class);