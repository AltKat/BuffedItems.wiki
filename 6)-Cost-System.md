# Cost System

BuffedItems features a flexible **Cost System**. You can set requirements for:
1.  **Active Abilities:** Using an item (Right-Click).
2.  **Upgrades:** Crafting a better version of an item.

If a player cannot afford the cost, the action is blocked, and they receive a warning message.

## 🎮 Managing Costs In-Game

You don't need to edit config files. You can manage costs directly via the GUI.

1.  **For Active Abilities:**
    * Go to `/bi menu` -> Edit Item -> **Active Abilities** -> **Usage Costs**.
2.  **For Upgrades:**
    * Go to `/bi menu` -> **Configure Upgrades** -> Edit Recipe -> **Ingredients**.

---

## 💲 Supported Cost Types

Here is a list of all requirements you can set.

| Cost Type | Description | Requirement |
| :--- | :--- | :--- |
| **MONEY** | Withdraws money from the player's balance. | Requires **Vault** + Economy Plugin. |
| **EXPERIENCE** | Takes raw **XP Points**. | None. |
| **LEVEL** | Takes **XP Levels**. | None. |
| **HUNGER** | Reduces the food bar (20 = Full Bar). | None. |
| **HEALTH** | Damages the player (2 Points = 1 Heart). *Safe Check: The plugin prevents usage if it would kill the player.* | None. |
| **ITEM** | Requires a specific **Vanilla Item** (e.g., 5 Diamonds). | None. |
| **BUFFED_ITEM** | Requires another **Custom Item** made with this plugin. | None. |
| **COINSENGINE** | Withdraws a custom currency. | Requires **CoinsEngine** plugin. |

---

## ⚙️ Configuration Examples

While the GUI is recommended, you can also configure costs manually in `items.yml` or `upgrades.yml`.

### 1. Money & XP Cost
*Simple cost for a magic wand.*
```yaml
costs:
  - type: MONEY
    amount: 100.0
    message: "&cYou need $100 to cast this spell!"
  - type: LEVEL
    amount: 1
```
### 2. Item Ingredients (Crafting Style)
*Requires 5 Diamonds and 1 Custom "Magic Stone".*
```yaml
costs:
  - type: ITEM
    material: DIAMOND
    amount: 5
  - type: BUFFED_ITEM
    item_id: "magic_stone"
    amount: 1
    message: "&cYou are missing a Magic Stone!"
```
### 3. Sacrificial Cost (Health & Hunger)
*Uses life force to power the item.*
```yaml
costs:
  - type: HEALTH
    amount: 4.0  # 2 Hearts
  - type: HUNGER
    amount: 2    # 1 Food Drumstick
```
### 4. CoinsEngine Currency
*Uses a specific currency ID from CoinsEngine.*
```yaml
costs:
  - type: COINSENGINE
    currency_id: "mob_coins"
    amount: 50
```

## ❌ Failure Messages

Every cost has a "Failure Message".

- Default: Defined in config.yml (Global).

- Custom: You can override it per item in the editor.

Placeholders in Messages:

- {amount} - The required amount.

- {material} - The item type (for ITEM cost).

- {item_name} - The custom item name (for BUFFED_ITEM cost).

- {currency_name} - The currency name (for COINSENGINE cost).

Example: `"&cYou need {amount}x {material} to upgrade this!" Output: "You need 5x DIAMOND to upgrade this!"`