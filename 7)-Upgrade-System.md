# Upgrade System

The Upgrade System allows players to evolve their items into stronger versions using a specialized GUI called the **Upgrade Station**. This creates a sense of progression on your server (e.g., upgrading a *Novice Sword* into a *Master Sword*).

## 🔨 The Upgrade Station

Players can open the upgrade menu using the following command:
> `/bi upgrade`

### How it works for players:
1.  **Input:** The player places a valid **BuffedItem** into the left slot (Input).
2.  **Detection:** The menu automatically scans for available recipes for that specific item.
3.  **Info:** The center icon displays the **Requirements** (Money, XP, Items) and the **Success Chance**.
4.  **Action:** If the player has enough resources in their inventory, they click the **Output Item** (Right Slot) to attempt the upgrade.

### 🌐 Recipe Browser
Inside the Upgrade Station, there is a **Book** icon ("Browse All Recipes").
* **Function:** Clicking this opens a list of *all* upgrade recipes available on the server.
* **Benefit:** Players can see what end-game items exist and what they need to collect to craft them.
* **Config:** You can disable this button in `upgrades.yml` if you want recipes to remain secret.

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
| **Display Name** | The name of the recipe shown in the station (e.g., *"Upgrade to Tier 2"*). |
| **Success Rate** | The percentage chance (0-100%) for the upgrade to succeed. |
| **Failure Action** | What happens if the upgrade fails? (See Risk System below). |
| **Base Item** | The item the player must put in (Input). *Must be a BuffedItem.* |
| **Ingredients** | The costs required to upgrade (Money, XP, Items, etc.). |
| **Result Item** | The item the player receives if successful (Output). |

---

## 💥 Risk System (Failure Actions)

You can decide how risky an upgrade should be by setting the **Failure Action**.

| Action | Risk Level      | Behavior on Failure |
| :--- |:----------------| :--- |
| **LOSE_EVERYTHING** | 🔴 **Hardcore** | The Base Item AND all Ingredients are **destroyed**. |
| **KEEP_BASE_ONLY** | 🟡 **Medium**   | Ingredients are lost (consumed), but the player **keeps their Base Item**. |
| **KEEP_EVERYTHING** | 🟢 **Safe**     | Nothing is lost. The player keeps their item and ingredients to try again later. |

---

## 📝 Configuration Example

While the GUI is recommended, here is how a recipe looks in `upgrades.yml`:

```yaml
upgrades:
  warrior_upgrade_tier2:
    display_name: "&cUpgrade to Tier 2"
    success_rate: 75.0
    
    # Risk Setting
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