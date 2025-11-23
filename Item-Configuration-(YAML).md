# Item Configuration

While we recommend using the **In-Game GUI (`/bi menu`)**, power users may prefer editing `items.yml` manually.

## Structure Breakdown

Here is a complete example of a complex item:

```yaml
mjolnir:
  display_name: '&#F4D03F&lMjölnir'
  material: MACE
  lore:
    - '&7The weapon of Thor.'
    - '&eRight-Click to strike lightning!'
  glow: true
  # Custom Texture (Optional)
  custom-model-data: 1001 
  # Or integrate with plugins:
  # custom-model-data: itemsadder:namespace:name
  
  # --- PROTECTIONS ---
  flags:
    UNBREAKABLE: true
    PREVENT_DROP: true
    
  # --- PASSIVE EFFECTS ---
  # Applied when holding/wearing the item.
  effects:
    MAIN_HAND:
      potion_effects:
        - INCREASE_DAMAGE;2  # Strength II
      attributes:
        - GENERIC_ATTACK_SPEED;ADD_NUMBER;100.0 # Fast attack
        
  # --- ACTIVE ABILITY (Right-Click) ---
  active-mode:
    enabled: true
    cooldown: 30
    duration: 5 # Duration for temporary active effects
    
    # Requirements to use
    costs:
      - type: EXPERIENCE
        amount: 50
        
    # What happens when clicked?
    commands:
      - '[console] smite %player%'
      - '[delay:20] [message] &eThe gods are pleased!'
      
    # Visual Feedback
    visuals:
      boss-bar: true
      boss-bar-color: BLUE
      boss-bar-style: SEGMENTED_10

```

⚠️ Important Notes

    Colors: Use & for legacy colors and &#RRGGBB for HEX colors.

    Slots: Valid slots for passive effects are: MAIN_HAND, OFF_HAND, HELMET, CHESTPLATE, LEGGINGS, BOOTS, INVENTORY.