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
  
  # Give command feedback
  give-success-receiver: "&#00FF00You have received &#FFD700{amount}x &#00FF00{item_name}&#00FF00."

  # Protection Messages
  protection-prevent-interact: "&#FF0000You cannot use this special item."
  protection-prevent-placement: "&#FF0000You cannot place this special item."
  protection-prevent-placement-entity: "&#FF0000You cannot place this special entity item."
  protection-prevent-placement-block: "&#FF0000You cannot place this special block."
  protection-prevent-enchant-table: "&#FF0000You cannot enchant this special item."
  protection-prevent-drop: "&#FF0000You cannot drop this item."
  protection-prevent-anvil-use: "&#FF0000This special item cannot be used in an anvil."
  protection-prevent-container-store: "&#FF0000You cannot store this special item in a container."
  protection-prevent-itemframe-store: "&#FF0000You cannot place this special item in an item frame."
  protection-prevent-consume: "&#FF0000You cannot consume this item."
  protection-prevent-use-no-permission: "&#FF0000You do not have permission to use this item."
  protection-lost-on-death: "&#FF0000Your buffed item got lost because you have died."
  
  # Upgrade System
  upgrade-success: "&aUpgrade Successful!"
  upgrade-failure-lose-everything: "&cUpgrade Failed! Item and ingredients lost."
  upgrade-failure-keep-base: "&eUpgrade Failed! Ingredients lost, but item kept."
  upgrade-failure-keep-everything: "&bUpgrade Failed! Nothing was lost."
```
### 3. Active Item Globals
*These settings define the default visuals, messages, and sounds **specifically for Cooldowns**.*
*Note: New visual features (Particles, Cast Visuals) are configured per-item in the editor.*
```yaml
active-items:
  visuals:
    chat: true        # Send a chat message when clicked during cooldown.
    title: true       # Show a big title on screen when clicked during cooldown.
    action-bar: true  # Show a countdown on the action bar.
    boss-bar: true    # Show a progress bar at the top of the screen.

  boss-bar-settings:
    color: "RED"      # Default BossBar color
    style: "SOLID"    # Default BossBar style

  messages:
    cooldown-chat: "&cYou must wait &e{time}s &cbefore using this item again."
    cooldown-title: "&cOn Cooldown!"
    cooldown-subtitle: "&e{time}s &7remaining."
    cooldown-action-bar: "&fCooldown: &e{time}s"
    cooldown-boss-bar: "&c&lCooldown: &e{time}s"
    usage-limit-lore: "&7Remaining Uses: &e{remaining_uses}&7/&6{total_uses}"
    usage-limit-depleted-lore: "&cItem Depleted - No Uses Left"
    usage-limit-depleted-message: "&cThis item is depleted! You can't use its ability anymore."
    usage-limit-depletion-notification: "&cYour item has run out of charges!"
    usage-limit-depletion-transform: "&eYour item transformed!"

  sounds:
    success: "ENTITY_EXPERIENCE_ORB_PICKUP;1.0;1.0"
    cooldown: "ENTITY_VILLAGER_NO;1.0;1.0"
    cost-fail: "BLOCK_NOTE_BLOCK_HARP;1.0;0.5"
    depletion: "ENTITY_ITEM_BREAK;1.0;1.0"
    depleted-try: "BLOCK_DISPENSER_FAIL;1.0;1.2"
```

## ⚔️ items.yml

This is the database where all your custom items are stored.
- **Recommendation**: Use `/bi menu` to edit items. Manual editing is prone to YAML formatting errors.

### Structure Example (v1.7.0+)

```yaml
items:
  # 1. PASSIVE ARMOR EXAMPLE (With Visuals)
  phantom_kings_breastplate:
    material: LEATHER_CHESTPLATE
    # Hex Color for Leather Armor
    color: '#0A0E14'
    display:
      name: "&#9932CCPhantom King's Breastplate"
      lore:
        - ''
        - '&7A relic from the fallen kingdom.'
        - '&7Bound to the soul of its wearer.'
        - ''
        - '&3&lPASSIVE AURA:'
        - '&7- &fResistance II'
        - '&7- &bSpeed I'
      glow: true
    
    # FLAGS (Appearance & Protection)
    flags:
      HIDE_ENCHANTS: true
      HIDE_DYE: true          # Hides "Dyed" and Hex Color info
      HIDE_ATTRIBUTES: true   # Hides vanilla armor stats
      PREVENT_DROP: true      # Soulbound-like protection

    # PASSIVE EFFECTS (Stats & Potions)
    passive_effects:
      attribute_mode: STATIC
      slots:
        CHESTPLATE:
          potion_effects:
            - RESISTANCE;2
            - SPEED;1
            - NIGHT_VISION;1
          attributes:
            - GENERIC_ARMOR;ADD_NUMBER;12.0
            - GENERIC_ARMOR_TOUGHNESS;ADD_NUMBER;5.0

      # VISUALS (New in v1.7.0)
      visuals:
        # Boss Bar shown while wearing
        boss-bar:
          enabled: true
          mode: CONTINUOUS
          title: '&#9932CCPhantom King''s Protection'
          color: PURPLE
          style: SEGMENTED_6
        
        # Action Bar message
        action-bar:
          enabled: true
          mode: CONTINUOUS
          message: '&5The spirits guard you...'
          delay: 100
        
        # Particles (Aura)
        particles:
          - type: SOUL_FIRE_FLAME
            mode: CONTINUOUS
            shape: HELIX
            count: 2
            radius: 0.9
          - type: FLASH
            mode: ON_EQUIP
            shape: BURST
            count: 1
        
        # Sound on Equip
        sound:
          sound: ENTITY_WITHER_SPAWN;0.4;0.5
          enabled: true

  # 2. ACTIVE ITEM EXAMPLE (Scroll/Wand)
  identify_scroll:
    material: PAPER
    display:
      name: '&bIdentify Scroll'
      lore:
        - '&7Right-Click to identify items.'
        - '&cCost: $500'
      glow: true
    
    active_ability:
      enabled: true
      cooldown: 0
      
      # Requirements to use
      costs:
        - type: MONEY
          amount: 500.0
          message: '&cYou need $500 to use this!'

      # What happens when clicked
      actions:
        commands:
          # [chance], [console], [delay], and [else] logic
          - '[delay:70] [chance:50] [console] give %player% diamond_sword 1 ;; [title] &aSUCCESS!|&7Item Identified.'
          - '[else][title] &cFAILED!|&7The scroll crumbled to dust.'

      # Visual feedback during cast
      visuals:
        cast:
          sound:
            sound: BLOCK_NOTE_BLOCK_PLING;2.0;2.0
            enabled: true
            delay: 70
          particles:
            - type: WITCH
              shape: BURST
              count: 40

      # Usage Limit (Consumable)
      usage:
        limit: 1
        action: DESTROY
        depletion_sound: NONE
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
