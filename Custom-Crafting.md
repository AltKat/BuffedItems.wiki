# Custom Crafting

BuffedItems features a fully integrated **Custom Crafting System**. This allows you to create shaped recipes for your custom items using the vanilla Crafting Table.

This system supports **BuffedItems** as ingredients, **Exact NBT** matching, and integrates with the vanilla **Recipe Book**.

## 🛠️ The Crafting Editor

You can create and manage recipes entirely in-game without touching config files.

1.  Open the main menu: `/bi menu`.
2.  Click the **Crafting Table** icon (`Custom Crafting`).
3.  Click the **Anvil** (`Create New Recipe`) to start.

### Recipe Settings

Once you create a recipe, the editor allows you to configure:

| Setting | Description |
| :--- | :--- |
| **Result Item** | The BuffedItem that players will craft. |
| **Result Amount** | How many items are crafted (e.g., 1, 64). |
| **Permission** | (Optional) A specific permission required to craft this recipe. |
| **Shape** | The 3x3 grid pattern. |

---

## 🧩 Grid Logic (ABC - GHI)

The crafting system uses a **Positional Key** logic. Each slot in the 3x3 crafting grid corresponds to a specific, unique letter key from **A** to **I**.

**The Grid Layout:**
```yaml
[A] [B] [C]
[D] [E] [F]
[G] [H] [I]
```
### 💡 Editor Advantage (Read This!)
**You do NOT need to worry about this structure!**
While the underlying config uses complex A-B-C mapping, the **In-Game Editor** (`/bi menu`) handles 100% of this work for you. You simply **click the slots in the GUI** to place your items visually, and the plugin generates the complex YAML configuration automatically.

### ⚠️ Critical Rule: No Re-using Keys
Every slot is unique. You **CANNOT** define one ingredient (e.g., `X = Diamond`) and paint it multiple times on the grid.

* **Scenario:** You want a row of 3 Diamonds.
* **❌ Wrong:** Define `A = Diamond` and try to make the shape `A A A`. (This is not possible in the editor).
* **✅ Correct:** You must set **Slot A** to Diamond, **Slot B** to Diamond, and **Slot C** to Diamond individually.

In the config, this will look like:
```yaml
ingredients:
      A: 
        type: MATERIAL
        value: DIAMOND
      B:
        type: MATERIAL
        value: DIAMOND
      C:
        type: MATERIAL
        value: DIAMOND
```

## 🧪 Ingredient Types

When editing the 3x3 grid, you can click a slot to set an ingredient. The plugin supports three advanced matching modes:

### 1. 🌿 Material (Vanilla)
* **Description:** Requires a standard Minecraft item (e.g., DIAMOND, STICK).
* **Behavior:** Ignores item names, lore, or enchantments. Any "Diamond" will work.
* **How to Set:** Click "Vanilla Material" in the selector or scan an item from your hand.

### 2. ⚔️ Buffed Item (Custom)
* **Description:** Requires a specific **BuffedItem** created in this plugin.
* **Behavior:** Checks for the unique `buffeditem_id` NBT tag. Players cannot bypass this by renaming a normal item.
* **How to Set:** Click "Buffed Item" in the selector and choose from your list.

### 3. 👁️ Exact Item (Base64)
* **Description:** Requires a very specific item with exact NBT data.
* **Behavior:** The ingredient must match the saved item **perfectly** (Name, Lore, Enchantments, Custom Model Data, etc.).
* **Use Case:** "Key" items from other plugins, specific quest books, or very rare artifacts.
* **How to Set:** Hold the exact item in your hand and click **"Scan as EXACT"** in the ingredient menu.

---

## 📖 Recipe Book Integration

By default, BuffedItems registers your custom recipes to the vanilla **Recipe Book** (the green book in the crafting table).

* **Auto-Discovery:** When a player joins, they automatically "discover" the recipes so they appear in the book.
* **Click-to-Fill:** Players can click the recipe in the book to automatically move ingredients into the grid.
* **Toggle:** You can disable this feature globally in `recipes.yml` if you want "secret" recipes.

> **⚠️ IMPORTANT WARNINGS:**
> 1.  **Visual Quantity Limit:** The Vanilla Recipe Book UI **ALWAYS** displays ingredients as **1x** amount, even if your recipe requires more (e.g., 5 Diamonds).
      >     * *Example:* If you set a recipe to require **10 Diamonds**, the book will show **1 Diamond**. However, the crafting will correctly **FAIL** if the player puts less than 10.
> 2.  **Permission Visibility:** If you set a `permission` for a recipe, the recipe will **still appear** in the Recipe Book for everyone. However, players without the permission will **not be able to craft it** (the result slot will be empty).

### 🤖 Auto-Crafter (1.21+) Restriction
For safety and balancing reasons, the vanilla **Crafter** block is **COMPLETELY BLOCKED** for custom recipes.

* **BuffedItems as Ingredients:** If any ingredient in the Crafter's grid is a BuffedItem, the craft will be cancelled.

---

## 📝 Configuration Example

Recipes are stored in `recipes.yml`.

```yaml
settings:
  enabled: true
  register-to-book: true

recipes:
  # Unique Recipe ID
   elemental_staff_craft:
    result:
      item: "elemental_staff"
      amount: 1
    
    # Permission (Optional)
    permission: "my.server.craft.staff"

    # The 3x3 Shape (Space = Empty)
    shape:
      - ' B '
      - ' E '
      - ' H '
      
    # Ingredient Definitions
    ingredients:
      B:
        type: BUFFED_ITEM
        value: "orb_of_elements"
      E:
        type: MATERIAL
        value: BLAZE_ROD
      H:
        type: MATERIAL
        value: BLAZE_ROD