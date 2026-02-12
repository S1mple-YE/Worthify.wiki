# Commands & Permissions

Manage Worthify in-game with these simple commands. All commands are designed to be intuitive for both players and administrators.

### 🛠 Player Commands
These commands allow players to check item values.

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/worth` | Displays the value of the item currently in your hand. | `worthify.worth` |
| `/worth inventory` | Calculates the total value of your entire inventory. | `worthify.worth.all` |
| `/worth help` | Displays a list of available Worthify commands. | `worthify.help` |

---

### 👑 Admin Commands
Commands used for managing the plugin and setting prices.

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/worth set <price>` | Sets the sell price for the item in your hand. | `worthify.admin.set` |
| `/worth reload` | Reloads the `config.yml` and price list. | `worthify.admin.reload` |

---

### 🔑 Permission Nodes Summary
If you are using a plugin like **LuckPerms**, you can use these nodes to control access:

* **`worthify.*`** - Grants access to every feature of the plugin.
* **`worthify.player`** - A shortcut (recommended for players) that includes `.worth` and `.help`.
* **`worthify.admin`** - Access to reload and price setting commands.

---
[← Back to Home](Home) | [Go to Configuration →](Configuration)