# Active Commands Scripting

BuffedItems features a smart scripting engine for Active Abilities. You can add **delays**, **probabilities**, and **conditional logic** (if/else) to create complex items like gambling tokens, magic wands, or loot boxes.

## 🧩 The Basics

You can add commands in the In-Game Editor (`/bi menu` -> Active Abilities -> Commands).
A simple command looks like this:
> `give %player% diamond 1`

But you can make it smarter using **Prefixes**.

---

## 🏷️ Logic Prefixes

Add these tags to the start of any command line to change how it works.

| Prefix | Description | Example |
| :--- | :--- | :--- |
| **`[console]`** | Runs the command as the **Console** (Admin). Essential for `give`, `effect`, or `kill` commands. | `[console] kill %player%` |
| **`[chance:X]`** | Sets a **success percentage** (0-100). If it fails, the command counts as "Failed". | `[chance:50] give %player% diamond 1` |
| **`[delay:X]`** | Waits **X ticks** before running the command. (20 ticks = 1 Second). | `[delay:60] say Hello!` |
| **`[else]`** | Runs this command **ONLY IF** the immediately preceding command **failed** (e.g., due to chance). | `[else] [message] &cYou failed!` |

---

## ⚡ Internal Command Tags

These tags allow you to perform plugin-specific actions without using heavy vanilla commands. They are much faster and support colors natively.

| Tag | Description | Example |
| :--- | :--- | :--- |
| **`[message]`** or **`[msg]`** | Sends a private chat message to the player. | `[message] &aYou used a magic item!` |
| **`[actionbar]`** or **`[ab]`** | Sends a message above the player's hotbar. | `[ab] &eRecharging...` |
| **`[title]`** | Displays a title and optional subtitle (use `\|` to separate). | `[title] &6Level Up!\|&eYou are now stronger.` |
| **`[sound]`** | Plays a sound at the player's location. Format: `SOUND;VOL;PITCH` | `[sound] ENTITY_EXPERIENCE_ORB_PICKUP;1.0;1.2` |

---

## 🔀 The "Else" Logic (Success vs Failure)

BuffedItems executes commands from top to bottom. The plugin "remembers" if the last command was successful or failed.

**How it works:**
1. **Line 1:** `[chance:50] (Reward Command)`
    * **Result A:** Player gets lucky. Command runs. Status = **SUCCESS**.
    * **Result B:** Player gets unlucky. Command skipped. Status = **FAILURE**.
2. **Line 2:** `[else] (Failure Message)`
    * If Line 1 was **SUCCESS**: This line is **SKIPPED**.
    * If Line 1 was **FAILURE**: This line **RUNS**.

> **Important:** `[else]` must be placed on a **NEW LINE**, directly after the command that can fail.

---

## ⛓️ Chaining & Timing

### 1. The Chain Operator (`;;`)
Use `;;` to separate multiple actions on the **same line**.
> `[message] &aHealing... ;; [console] effect give %player% regeneration 1 5`

### ⚠️ Critical Limitation: No [else] in Chains
You **CANNOT** use `[else]` inside a chain. `[else]` works only between separate lines.

* ❌ **WRONG:**
    `[chance:50] give diamond ;; [else] kill %player%`
    *(The plugin will try to run a command literally named "[else]" and fail)*

* ✅ **CORRECT:**
    **Line 1:** `[chance:50] give diamond`
    **Line 2:** `[else] kill %player%`

### 2. Smart Timing
Delays are cumulative. If you list commands with delays, they run strictly in order.

**Example (Lightning Strike):**
1. `[title] &eCHARGING...` *(Instant)*
2. `[delay:40] [message] &e3...` *(Waits 2s)*
3. `[delay:20] [message] &e2...` *(Waits 1s more -> Total 3s)*
4. `[delay:20] [console] smite %player%` *(Strikes at 4s)*

---

## 📦 Placeholders

* **Built-in:** `%player%`, `%player_x%`, `%player_y%`, `%player_z%`, `%player_yaw%`, `%player_pitch%`.
* **PlaceholderAPI:** Fully supported (e.g., `%vault_eco_balance%`, `%player_ping%`).

---

## 💡 Advanced Examples

### 🎰 1. The "Tiered" Loot Box (Weighted Chances)
*1% Legendary, 20% Rare, 79% Common.*

1. **(Try Legendary - 1%)**
   `[chance:1] [console] give %player% netherite_ingot 1 ;; [title] &6&lLEGENDARY!\|&eNetherite Ingot`
2. **(If NOT Legendary -> Try Rare - 20%)**
   `[else] [chance:20] [console] give %player% diamond 1 ;; [title] &b&lRARE!\|&fDiamond`
3. **(If NOT Rare -> Give Common)**
   `[else] [console] give %player% coal 1 ;; [title] &7COMMON\|&8Coal`

---

### ⚔️ 2. The "Critical Strike" (Bonus Damage)
*Always deal 5 damage. 25% chance to deal 10 EXTRA damage (Total 15).*

1. **(Base Damage - Always runs)**
   `[console] damage %player% 5`
2. **(Bonus Crit - 25% Chance)**
   `[chance:25] [console] damage %player% 10 ;; [actionbar] &c&lCRITICAL HIT!`

---

### 🧪 3. The "Identify" Scroll (Native Cost + Risk)
*This item requires paying **$500** to use. It has an **80% chance** to give a reward, and a **20% chance** to fail (wasting the money).*

**Step 1: Configure Cost**
* Go to `/bi menu` -> **Active Abilities** -> **Usage Costs**.
* Add a **Money** cost of `500`.
* *(The plugin automatically handles taking the money before running any commands.)*

**Step 2: Configure Commands**
1. **(Try Identify - 80% Chance)**
   `[chance:80] [console] give %player% diamond_sword 1 ;; [title] &aSUCCESS!\|&7Item Identified.`
2. **(If Failed - 20% Chance)**
   `[else] [title] &cFAILED!\|&7The scroll crumbled to dust.`