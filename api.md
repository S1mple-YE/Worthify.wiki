# Worthify API

Worthify exposes a small public API for other plugins via Bukkit `ServicesManager`, and also fires a Bukkit event whenever Worthify performs a sell.

## Getting the API

```java
import dev.simpleye.worthify.api.WorthifyAPI;
import org.bukkit.Bukkit;

WorthifyAPI api = Bukkit.getServicesManager().load(WorthifyAPI.class);
if (api == null) {
    // Worthify not installed or not enabled
    return;
}
```

## Worth lookup

```java
import org.bukkit.Material;

double unitPrice = api.getUnitPrice(Material.DIAMOND);
```

If an item has no price, `getUnitPrice(...)` returns `0.0`.

You can also snapshot all prices:

```java
var prices = api.getPricesSnapshot(); // Map<Material, Double>
```

## Selling helpers

WorthifyAPI also exposes sell helper methods that use Worthify's sell logic.

```java
import org.bukkit.entity.Player;

Player player = ...;
var result = api.sellAll(player);

if (result.economyMissing()) {
    // Economy is disabled/unavailable
}
if (result.success()) {
    int amount = result.soldAmount();
    double total = result.total();
}
```

Available helpers:

- `sellHand(Player)`
- `sellAll(Player)`
- `sellFromInventorySlots(Player, Inventory, List<Integer>)`
- `sellAllFromInventory(Player, Inventory)`

## Sell event

Worthify fires `WorthifySellEvent` for sell attempts from:

- `/sell hand`
- `/sell all`
- Sell GUI button
- Sell-on-close GUI
- SellWand / SellAxe
- API calls (`WorthifyAPI` sell helpers)

### Listening

```java
import dev.simpleye.worthify.api.WorthifySellEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public final class MyListener implements Listener {

    @EventHandler
    public void onWorthifySell(WorthifySellEvent event) {
        var player = event.getPlayer();
        var result = event.getResult();
        var source = event.getSource();
        int unsellableCount = event.getUnsellableCount();

        if (!result.success()) {
            return;
        }

        // result.soldAmount(), result.total()
        // source indicates where the sell came from
    }
}
```

### SellSource

`event.getSource()` is one of:

- `COMMAND_HAND`
- `COMMAND_ALL`
- `GUI_BUTTON`
- `GUI_CLOSE`
- `TOOL_WAND`
- `TOOL_AXE`
- `API`
- `OTHER`

## Notes / compatibility

- The API package is: `dev.simpleye.worthify.api`
- Worthify registers the service on enable and unregisters it on disable.
- If you want Worthify to be optional in your plugin, **check for null** when loading the service.
