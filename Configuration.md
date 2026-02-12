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
