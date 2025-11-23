# Installation

1.  Download `BuffedItems.jar`.
2.  Ensure you have **Paper** (or a fork like Purpur) installed. **Spigot is NOT supported.**
3.  Install optional dependencies if needed:
    * **Vault** (For economy costs)
    * **PlaceholderAPI** (For message variables)
    * **CoinsEngine** (For custom currencies)
    * **ItemsAdder / Nexo** (For custom textures)
4.  Drop the jar into `/plugins/` and restart.

# Commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/bi menu` | `buffeditems.command.menu` | Opens the main GUI Editor (Recommended way to edit). |
| `/bi give <player> <item_id> [amount]` | `buffeditems.command.give` | Gives a custom item to a player. |
| `/bi upgrade` | `buffeditems.command.upgrade` | Opens the Upgrade Station GUI. |
| `/bi list` | `buffeditems.command.list` | Lists all loaded items and their validity status. |
| `/bi reload` | `buffeditems.command.reload` | Reloads `config.yml`, `items.yml`, and `upgrades.yml`. |

**Admin Permission:** `buffeditems.admin` (Grants all above).