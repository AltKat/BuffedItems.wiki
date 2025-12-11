# Configuration

BuffedItems generates three main configuration files. While the **In-Game Editor** handles most tasks automatically, you can edit these files manually if you prefer.

> **⚠️ Important:** If you edit files manually, you must run `/bi reload` to apply changes.

---

## 📄 config.yml

This file contains **global settings** and **language/messages**. It does not store items.

### 1. General Settings
```yaml
# Controls console log verbosity.
# 0 = OFF (Errors only), 1 = INFO, 2 = TASK, 3 = DETAILED, 4 = VERBOSE
debug-level: 0

# Should potion effects from items show the vanilla icon in the top-right corner?
show-potion-icons: true
```
### 2. Messages & Localization
*You can translate the plugin into your language here.*
```yaml
messages:
  prefix: "&#FFD700[&#FF6347BuffedItems&#FFD700] "
  
  # Protection Messages
  protection-prevent-drop: "&#FF0000You cannot drop this item."
  protection-prevent-place: "&#FF0000You cannot place this."
  # ... and many more protection messages.
  
  # Upgrade Messages
  upgrade-success: "&aUpgrade Successful!"
  upgrade-failure-lose-everything: "&cUpgrade Failed! Item lost."
```
### 3.Active Item Globals
*These settings define the default visuals and sounds for Active Abilities.*
```yaml
active-items:
  visuals:
    chat: true        # Default: Send chat message on cooldown?
    title: true       # Default: Show title on cooldown?
    action-bar: true  # Default: Show action bar?
    boss-bar: true    # Default: Show boss bar?

  boss-bar-settings:
    color: "RED"      # Default BossBar color
    style: "SOLID"    # Default BossBar style

  sounds:
    success: "ENTITY_EXPERIENCE_ORB_PICKUP;1.0;1.0"
    cooldown: "ENTITY_VILLAGER_NO;1.0;1.0"
    cost-fail: "BLOCK_NOTE_BLOCK_HARP;1.0;0.5"
    depletion: "ENTITY_ITEM_BREAK;1.0;1.0"
    depleted-try: "BLOCK_DISPENSER_FAIL;1.0;1.2"
```

## ⚔️ items.yml

This is the database where all your custom items are stored.
- **Recommendation**: Use /bi menu to edit items. Manual editing is prone to YAML formatting errors.

Structure Example:
```yaml
items:
  # UNIQUE ITEM ID (Use this in /bi give)
  god_slayer_sword:
    # BASIC SETTINGS
    display_name: "&#FF0000Human Slayer"
    material: NETHERITE_SWORD
    lore:
      - "&7A sword forged in chaos."
      - "&7"
      - "&eRight-Click to unleash power!"
    glow: true
    
    # CUSTOM MODEL DATA (For Resource Packs)
    # Supports: Integer (1001), 'itemsadder:item_id', or 'nexo:item_id'
    custom-model-data: 1005

    # PERMISSIONS
    # permission: Required to use the item at all.
    # active_permission: Override required specifically for Right-Click ability.
    # passive_permission: Override required specifically for Passive Stats.
    permission: "my.server.humanslayer"
    active_permission: "my.server.humanslayer.active"
    passive_permission: "NONE"

    # ENCHANTMENTS
    # Format: NAME;LEVEL
    enchantments:
      - "SHARPNESS;10"
      - "UNBREAKING;5"

    # ITEM FLAGS (Protections & Visuals)
    # Set to 'true' to enable the flag.
    flags:
      UNBREAKABLE: true             # Item never breaks
      PREVENT_DROP: true            # Cannot drop (Q) or store in chests
      PREVENT_DEATH_DROP: false     # If true, keeps item on death
      LOST_ON_DEATH: false          # If true, item is DELETED on death
      PREVENT_CRAFTING_USE: true    # Cannot use in crafting grid
      PREVENT_ANVIL_USE: true       # Cannot use in Anvil
      PREVENT_ENCHANT_TABLE: true   # Cannot use in Enchanting Table
      PREVENT_SMITHING_USE: true    # Cannot use in Smithing Table
      PREVENT_PLACEMENT: true       # Cannot place (for blocks)
      PREVENT_INTERACT: false       # Prevents vanilla right-click interactions
      PREVENT_CONSUME: false        # Prevents eating/drinking
      HIDE_ATTRIBUTES: true         # Hides vanilla "+7 Attack Damage" text
      HIDE_ENCHANTS: true           # Hides enchantment list
      HIDE_UNBREAKABLE: true        # Hides "Unbreakable" text
      HIDE_ADDITIONAL_TOOLTIP: true # Hides potion/map details

    # --- PASSIVE EFFECTS ---
    # Permanent stats based on where the item is held/worn.
    # Slots: MAIN_HAND, OFF_HAND, HELMET, CHESTPLATE, LEGGINGS, BOOTS, INVENTORY
    effects:
      MAIN_HAND:
        potion_effects:
          - "SPEED;2"               # Effect;Level
        attributes:
          - "GENERIC_ATTACK_DAMAGE;ADD_NUMBER;15.0"  # Attribute;Operation;Amount
      INVENTORY:
        attributes:
          - "GENERIC_MAX_HEALTH;ADD_NUMBER;4.0"      # +2 Hearts just for having it

    # ACTIVE ABILITIES (Right-Click)
    active-mode:
      enabled: true
      cooldown: 30                  # Seconds
      duration: 10                  # Seconds (For active effects below)

      # USAGE LIMIT (Custom Durability)
      usage-limit:
        max-usage: 50               # Total uses (-1 for unlimited)
        action: TRANSFORM           # Options: DESTROY, DISABLE, TRANSFORM
        transform-item: "empty_sword" # Required if action is TRANSFORM
        commands:                   # Run when depleted
          - "[sound] ENTITY_ITEM_BREAK;1;1"
      
      # COMMANDS
      # Supports prefixes: [console], [chance:X], [delay:X], [else]
      commands:
        - "[console] effect give %player% strength 1 10"
        - "[delay:20] [message] &cYou feel powerful!"
      
      # USAGE COSTS
      costs:
        - type: MONEY
          amount: 500.0
          message: "&cYou need ${amount}!"
        - type: HEALTH
          amount: 2.0
        - type: ITEM
          material: DIAMOND
          amount: 1
        - type: BUFFED_ITEM
          item_id: orb_of_elements
          amount: 3

      # ACTIVE EFFECTS (Temporary, lasts for 'duration')
      effects:
        potion_effects:
          - "REGENERATION;2"
        attributes:
          - "GENERIC_MOVEMENT_SPEED;ADD_SCALAR;0.5"

      # VISUALS (Override global settings)
      visuals:
        chat: true
        title: true
        action-bar: true
        boss-bar: true
        boss-bar-color: "BLUE"
        boss-bar-style: "SEGMENTED_10"
        messages:
          cooldown-chat: "&cNot yet! Wait {time}s"
          cooldown-title: "&cCOOLDOWN"
          cooldown-subtitle: "&7Wait {time}s"
          cooldown-action-bar: "&eReady in: {time}s"
          cooldown-boss-bar: "&bRecharging... {time}s"

      # SOUNDS (Format: NAME;VOL;PITCH)
      sounds:
        success: "ENTITY_LIGHTNING_BOLT_THUNDER;1.0;1.0"
        cooldown: "BLOCK_FIRE_EXTINGUISH;1.0;1.0"
        cost-fail: "ENTITY_VILLAGER_NO;1.0;1.0"
        depletion: "ENTITY_ITEM_BREAK;1.0;1.0"
        depleted-try: "BLOCK_DISPENSER_FAIL;1.0;1.2"
```

## 🛡️ sets.yml
This file stores Item Sets and their bonuses.

Global Settings:
```yaml
settings:
  # Enable or disable the entire Item Set system.
  # If false, set bonuses will not be calculated and the menu will be inaccessible.
  enabled: true
```

Sets Structure:
```yaml
sets:
  # Example Set: Warrior's Gear
  # Combined items: Helmet, Chestplate, Sword, Boots
  warrior_set:
    display_name: "&cWarrior Set"
    
    # List of BuffedItem IDs in this set
    items:
      - warrior_helmet
      - warrior_chestplate
      - warrior_sword
      - warrior_boots

    # Bonuses based on equipped count
    bonuses:
      # 2 Piece Bonus
      2:
        potion_effects:
          - INCREASE_DAMAGE;1 # Strength I
        attributes:
          - GENERIC_MAX_HEALTH;ADD_NUMBER;2.0 # +1 Heart
      
      # 4 Piece Bonus
      4:
        potion_effects:
          - REGENERATION;1
          - DAMAGE_RESISTANCE;1
```

## 🔨 upgrades.yml

This file stores all Upgrade Recipes and station settings.

Global Settings:
```yaml
settings:
  # Enable or disable the Upgrade system.
  enabled: true
  # Should the "Browse All Recipes" button appear in the Upgrade Station?
  # Players can click this to see a list of all available upgrades.
  browser-button: true
```
Recipe Structure:
```yaml
upgrades:
  my_upgrade_recipe:
    display_name: "&eUpgrade to Tier 2"
    success_rate: 50.0
    
    # Actions: LOSE_EVERYTHING, KEEP_BASE_ONLY, KEEP_EVERYTHING
    failure_action: LOSE_EVERYTHING
    
    base: "tier1_sword"  # Input Item ID
    
    result:
      item: "tier2_sword" # Output Item ID
      amount: 1
      
    ingredients:
      - type: MONEY
        amount: 1000.0
      - type: EXPERIENCE
        amount: 500
```

## 📜 recipes.yml

Stores Custom Crafting recipes (Workbench).

```yaml
settings:
  # Enable or disable the Custom Crafting system.
  enabled: true
  # Should custom recipes be registered to the vanilla Recipe Book (Green Book)?
  # true:  Recipes are added to the book. Players can click to autofill.
  #        (Note: Visual limitation causes ingredients to show as '1' amount in book).
  # false: Recipes are HIDDEN from the book but still work perfectly.
  #        Useful to avoid visual confusion or for secret recipes.
  register-to-book: true

recipes:
  # Example Recipe: Crafting the Elemental Staff
  # Pattern: Emerald on top of two Blaze Rods
  elemental_staff_craft:
    result:
      item: "elemental_staff"
      amount: 1
    shape:
      - ' B '
      - ' E '
      - ' H '
    ingredients:
      B:
        type: MATERIAL
        value: EMERALD
      E:
        type: MATERIAL
        value: BLAZE_ROD
      H:
        type: MATERIAL
        value: BLAZE_ROD
```
