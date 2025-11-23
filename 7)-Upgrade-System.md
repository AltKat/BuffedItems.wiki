# Upgrade System

The Upgrade System allows players to evolve their items into stronger versions using a specialized GUI called the **Upgrade Station**. This creates a sense of progression on your server (e.g., upgrading a *Novice Sword* into a *Master Sword*).

## 🔨 The Upgrade Station

Players can open the upgrade menu using the following command:
> `/bi upgrade`

### How it works for players:
1.  The player places a valid **BuffedItem** into the input slot.
2.  The menu automatically scans for available recipes for that item.
3.  It displays the **Requirements** (Money, XP, Items) and the **Success Chance**.
4.  If the player has enough resources, they click the output button to attempt the upgrade.

---

## ⚙️ Creating Upgrade Recipes

You can create unlimited upgrade paths using the In-Game Editor.

1.  Open the main menu: `/bi menu`.
2.  Click the **Smithing Table** (`Configure Upgrades`).
3.  Click **Anvil** (`Create New Recipe`) and give it a unique ID (e.g., `sword_to_lvl2`).

### Recipe Settings

Inside the recipe editor, you can configure:

| Setting | Description |
| :--- | :--- |
| **Display Name** | The name of the recipe shown in the station. |
| **Success Rate** | The percentage chance (0-100%) for the upgrade to succeed. |
| **Failure Action** | What happens if the upgrade fails? (See below). |
| **Base Item** | The item the player must put in (Input). *Must be a BuffedItem.* |
| **Ingredients** | The costs required to upgrade (Money, XP, Items, etc.). |
| **Result Item** | The item the player receives if successful (Output). |

---

## 💥 Failure Actions (Risk System)

You can decide how risky an upgrade should be.

| Action | Risk Level | Behavior on Failure |
| :--- | :--- | :--- |
| **LOSE_EVERYTHING** | 🔴 **Hardcore** | The Base Item and all Ingredients are **destroyed**. |
| **KEEP_BASE_ONLY** | 🟡 **Medium** | Ingredients are lost, but the player **keeps their Base Item**. |
| **KEEP_EVERYTHING** | 🟢 **Safe** | Nothing is lost. The player can try again immediately. |

---

## 📝 Example Configuration

While the GUI is recommended, here is how a recipe looks in `upgrades.yml`:

```yaml
upgrades:
  warrior_upgrade_tier2:
    display_name: "&cUpgrade to Tier 2"
    success_rate: 75.0
    failure_action: KEEP_BASE_ONLY
    
    # The input item ID
    base: "warrior_sword_tier1"
    
    # The output item ID
    result:
      item: "warrior_sword_tier2"
      amount: 1
      
    # Requirements
    ingredients:
      - type: MONEY
        amount: 5000.0
      - type: ITEM
        material: NETHERITE_INGOT
        amount: 1
```
### 🌐 Recipe Browser

The Upgrade Station includes a "Browse All Recipes" book icon.
- Function: Allows players to see all available upgrades on the server and what they require.
- Configuration: You can disable this button in upgrades.yml if you want recipes to be secret.