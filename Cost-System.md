# Cost System

BuffedItems features a robust **Cost System** that integrates with both vanilla mechanics and external economy plugins. You can set requirements for:

1.  **Active Abilities:** Using an item's special ability (Right-Click).
2.  **Upgrades:** Crafting a better version of an item at the Upgrade Station.

If a player cannot afford the cost, the action is blocked, a failure sound plays (`BLOCK_NOTE_BLOCK_HARP`), and they receive a customized warning message.

## 🎮 Managing Costs In-Game

You don't need to touch config files. You can add and edit costs directly via the GUI.

1.  **For Active Abilities:**
    * `/bi menu` -> Edit Item -> **Active Abilities** -> **Usage Costs**.
2.  **For Upgrades:**
    * `/bi menu` -> **Configure Upgrades** -> Edit Recipe -> **Ingredients**.

---

## 💲 Supported Cost Types

Below is the complete list of requirements you can enforce.

| Cost Type | Description | Input Format (Chat) | Requirement |
| :--- | :--- | :--- | :--- |
| **MONEY** | Withdraws money from the player's balance. | `500` (Amount) | **Vault** + Economy Plugin |
| **COINSENGINE** | Withdraws a specific custom currency. | `100;mob_coins` (Amount;CurrencyID) | **CoinsEngine** Plugin |
| **AURASKILLS_MANA** | Withdraws **Mana** from the player. | `50` (Amount) | **AuraSkills** Plugin |
| **ITEM** | Requires a specific **Vanilla Item**. | `5;DIAMOND` (Amount;Material) | None |
| **BUFFED_ITEM** | Requires another **Custom BuffedItem**. | `1;magic_stone` (Amount;ItemID) | None |
| **EXPERIENCE** | Takes raw **XP Points**. | `100` (Points) | None |
| **LEVEL** | Takes full **XP Levels**. | `5` (Levels) | None |
| **HUNGER** | Reduces food saturation (20 = Full Bar). | `4` (Drumsticks) | None |
| **HEALTH** | Damages the player (2.0 = 1 Heart). | `6.0` (Hearts) | None |

### 💡 Specific Details

* **Vanilla Item Safety:** When using the **ITEM** cost, the plugin will **ONLY** consume "pure" vanilla items. If an item has custom names, lore, or NBT data (like other BuffedItems), it will be ignored to prevent accidental loss of valuable gear.
* **Buffed Item Cost:** This checks the specialized `buffeditem_id` NBT tag. Players cannot bypass this by renaming a vanilla item.
* **Health Safety:** The plugin performs a "Safe Check" for health costs. If paying the health cost would kill the player, the action is blocked instead of killing them.
* **CoinsEngine Default:** If you just type a number for `COINSENGINE` without a currency ID, it defaults to the main currency (`coins`).

---

## ⚙️ Configuration Examples

While the GUI is recommended, here is how costs are structured in `items.yml` or `upgrades.yml`.

### 1. Hybrid Economy (Money + XP)
*Requires $100 and 1 XP Level.*
```yaml
costs:
  - type: MONEY
    amount: 100.0
    message: "&cYou need $100 to use this!"
  - type: LEVEL
    amount: 1
```
### 2. Crafting Ingredient (Vanilla + Custom)
*Requires 5 Diamonds and 1 Custom "Magic Core".*
```yaml
costs:
  - type: ITEM
    material: DIAMOND
    amount: 5
  - type: BUFFED_ITEM
    item_id: "magic_core"
    amount: 1
    message: "&cYou are missing the Magic Core!"
```
### 3. Blood Magic (Health + Hunger)
*Sacrifice life force to cast a spell.*
```yaml
costs:
  - type: HEALTH
    amount: 4.0  # 2 Hearts
  - type: HUNGER
    amount: 2    # 1 Food Drumstick
```
### 4. Custom Currency (CoinsEngine)
*Withdraws 50 'Mob Coins'.*
```yaml
costs:
  - type: COINSENGINE
    currency_id: "mob_coins"
    amount: 50.0
```

### ❌ Failure Messages
Every cost has a "Failure Message" sent to the player if they can't afford it.

* **Default**: Defined globally in config.yml (e.g., active-items.costs.messages.money).
* **Custom**: You can override this per item in the editor.

**Placeholders**
You can use these placeholders in your custom failure messages:

* `{amount}` - The required amount.

* `{material}` - The item type (for ITEM cost).

* `{item_name}` - The display name of the required BuffedItem.

* `{currency_name}` - The display name of the CoinsEngine currency.

* **PlaceholderAPI** is also fully supported here!