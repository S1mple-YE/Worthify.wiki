# Worthify Wiki (Copy/Paste Ready)

This file is a ready-to-paste wiki pack for the **Worthify** project.
You can paste each section into a separate GitHub Wiki page (or keep it as one page).

---

## Page: Home

# Worthify

Worthify is a lightweight Paper plugin that gives items a configurable **worth** and lets players sell items for in-game currency.

## Highlights
- Sell items from hand or sell all sellable items.
- GUI support for worth browsing and sell history.
- Optional worth multipliers (global/category/material).
- Works with Vault economy, or falls back to internal balances.
- Optional update checker + opt-in auto-updater.
- Optional ProtocolLib item lore hook for live worth display.

## Compatibility
- Platform: Paper / Spigot-compatible
- API version: `1.21`
- Folia supported: `true`

## Optional Integrations
- Vault
- PlaceholderAPI
- ProtocolLib

## Links
- Source: https://github.com/s1mple-ye/Worthify
- Modrinth: https://modrinth.com/plugin/worthify
- Issues: https://github.com/S1mple-ye/Worthify/issues

---

## Page: Installation

# Installation

1. Download the latest Worthify JAR from Modrinth.
2. Put the jar into `plugins/`.
3. (Optional) Install **Vault** + an economy plugin to use server economy.
4. Restart the server.

## Economy behavior
- If Vault is available, Worthify uses Vault economy.
- If Vault is missing, Worthify can use its internal economy store.

---

## Page: Commands

# Commands

| Command | Description | Permission |
|---|---|---|
| `/sell [hand\|all]` | Sell items for money | `worthify.sell` |
| `/multiplier` (`/mult`) | View/edit worth multipliers (when enabled) | `worthify.sell` |
| `/balance` (`/bal`) | View your balance | `worthify.sell` |
| `/topbal [limit]` (`/top`) | View richest players (internal economy) | `worthify.sell` |
| `/deleteworth <player>` | Reset a player's internal balance | `worth.delete` |
| `/pay <player> <amount>` | Pay another player | `worthify.sell` |
| `/paytoggle` | Toggle receiving payments | `worthify.sell` |
| `/setworth <number>` | Set worth for item in your main hand | `worthify.admin` |
| `/worth [page]` | View item worth values | `worthify.sell` |
| `/sellhistory [page]` | View your sell history | `worthify.sell` |
| `/worthify <help\|version\|reload>` | Admin command group | `worthify.admin` |

---

## Page: Permissions

# Permissions

| Permission | Default | Notes |
|---|---|---|
| `worthify.sell` | `true` | Basic player commands |
| `worthify.admin` | `op` | Admin actions (`/setworth`, `/worthify`) |
| `worthify.update` | `op` | Update notifications |
| `worth.delete` | `op` | `/deleteworth` |
| `worthify.*` | `op` | Includes sell/admin/update/delete |

---

## Page: Configuration

# Configuration

Worthify stores configuration in `plugins/Worthify/`.

## Main settings (`config.yml`)

```yml
worth_lore:
  enabled: true
  require_protocollib: true
  add_to_unsellable_items: false
  line: "&7Worth: &a${worth}"

language: en

update_checker:
  enabled: true
  modrinth_project: "worthify"
  interval_minutes: 360
  notify_on_join: true

auto_updater:
  enabled: false

worth_multiplier:
  enabled: false
  value: 1.0
  categories:
    ores: 1.0
    food: 1.0
    seeds: 1.0
  materials: {}

economy:
  internal:
    enabled: true
    starting_balance: 0.0

pay:
  enabled: true
  cooldown_seconds: 0
  receive_toggle:
    op_bypass: true
```

## Prices (`prices.yml`)
- Item values are under the `prices:` section.
- Supports decimal values.
- Use valid Bukkit material names (e.g., `DIAMOND`, `OAK_LOG`).

## Languages
Available language files in `lang/`:
- `en.yml`
- `ar.yml`
- `tr.yml`
- `es.yml`
- `fr.yml`
- `de.yml`

---

## Page: Worth Multiplier

# Worth Multiplier

Worth multiplier changes both displayed worth and sell payout.

It is only active when:

```yml
worth_multiplier:
  enabled: true
```

## Formula
Final multiplier per item:

`global value × category multiplier × optional material multiplier`

## Example

```yml
worth_multiplier:
  enabled: true
  value: 1.0
  categories:
    ores: 2.0
    food: 1.0
    seeds: 0.5
  materials:
    DIAMOND: 3.0
```

## GUI
- Open with `/multiplier` or `/mult`.
- Everyone with `worthify.sell` can open.
- Editing multipliers requires `worthify.admin`.

---

## Page: Update Checker & Auto-Updater

# Update Checker & Auto-Updater

## Update Checker
- Enabled by default.
- Checks Modrinth periodically.
- Can notify OPs / users with `worthify.update` on join.

## Auto-Updater
- Disabled by default.
- If enabled, downloads update jar to `plugins/update/Worthify.jar`.
- Update is applied on next restart.

---

## Page: Building from Source

# Building from Source

```bash
./gradlew clean build
```

Build output:
- `build/libs/`

---

## Page: FAQ

# FAQ

## Does Worthify require Vault?
No. Vault is optional. Without Vault, Worthify can use internal balances.

## Why does worth lore not appear on items?
If `worth_lore.require_protocollib: true`, install ProtocolLib and keep lore enabled.

## Why does `/multiplier` not open?
Set `worth_multiplier.enabled: true` in `config.yml`.

## How do I reload after config edits?
Run `/worthify reload` (requires `worthify.admin`).

---

## Page: License

# License

Worthify is licensed under the MIT License.
