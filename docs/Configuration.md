# Configuration Guide

RelishEconomy uses multiple YAML files under `plugins/RelishEconomy/`.

## Main Config (`config.yml`)

Key settings:

```yaml
config-version: 5
license-key: ""
debug-mode: false
check-for-updates: true
metrics:
  enabled: true
language: en
```

### Database

```yaml
database:
  type: sqlite            # sqlite | mysql
  real-time-read: false   # enable only if balances change externally
  mysql:
    host: localhost
    port: 3306
    database: relisheconomy
    username: root
    password: password
    use-ssl: false
  pool:                   # HikariCP (MySQL). Times are milliseconds.
    maximum-pool-size: 20
    max-lifetime: 1500000 # keep ~30s+ below MySQL wait_timeout / proxy idle timeout
    connection-test-query: ""  # set to "SELECT 1" if a proxy drops idle connections
  schema:                 # advanced (optional)
    balances:
      table: balances
      columns:
        uuid: uuid
        player_name: player_name
        discord_id: discord_id
        currency: currency
        balance: balance
        last_modified: last_modified
```

If the console warns `Failed to validate connection ... No operations allowed after connection closed`, lower `database.pool.max-lifetime` so it is shorter than the MySQL `wait_timeout` or any proxy idle timeout in front of the database. If you are behind a proxy that does not forward the JDBC keepalive ping, set `database.pool.connection-test-query: "SELECT 1"` so HikariCP runs a real query to keep connections alive.

### Item Price Lore

Show sell/buy prices directly on item lore. Prices come from `prices.yml`.

```yaml
item-price-lore:
  enabled: false
  # Render lore client-side via packets (requires PacketEvents) so real items
  # stay clean for other plugins. Falls back to server-side lore without it.
  client-side: true
  # Bump lore-version after changing lore lines to refresh existing items
  lore-version: 1
  show-sell-price: true
  show-buy-price: false
  lore:
    - ""
    - "<dark_gray>┃ <gray>Sell: <green>{sell_price} <dark_gray>({currency})"
    - "<dark_gray>┃ <gray>Buy: <gold>{buy_price} <dark_gray>({currency})"
```

When `enabled` is `false`, any leftover price lore on items in player inventories is automatically stripped on join, startup, and `/re reload`.

With `client-side: true` (default) and [PacketEvents](https://github.com/retrooper/packetevents) installed, the lore is only rendered on the player's screen — the real `ItemStack` keeps no lore, so items stack normally and other plugins never see the price lines. This covers inventory slots, chest GUIs, the cursor, entity equipment (armor stands, mobs), item frames, dropped items, bundles, and villager trade results. Without PacketEvents the plugin falls back to writing lore into the item itself.

### Limits and Cooldowns

```yaml
baltop-cache-duration: 300
pay-cooldown: 3
max-balance: 999999999999.99
min-transaction: 0.01
```

### Block Interactions (Premium GUIs)

```yaml
sell-gui-block: COMPOSTER
shop-gui-block: EMERALD_BLOCK

composter-selling:
  enabled: true
  cooldown: 500

atm:
  enabled: true
  block:
    material: LOOM
    require-sneak: true
  deposit:
    manual-confirm: true

# PREMIUM: Personal Vault
vault:
  enabled: true
  require-sneak: false
  # Show a floating hologram above the vault block when a player looks at it.
  # Displays stored currency balances in {symbol} {name}: {amount} format.
  show-hologram: true
  crafting:
    enabled: true
    amount: 1
    shape:
      - "NNN"
      - "NCN"
      - "NNN"
    ingredients:
      N: NETHERITE_INGOT
      C: CHEST
  item-name: "<#fdb833><bold>Personal Vault"
  item-lore:
    - "<gray>Place and right-click to open your vault"
    - "<dark_gray>Stores physical currency · Password protected"
```

GUI layout for the vault is in `gui.yml` under `vault-gui` and `vault-password-gui`.

### REST API

```yaml
rest-api:
  enabled: false
  port: 8765
  bind-address: "127.0.0.1"   # 0.0.0.0 to expose externally (use behind a proxy)
  token: ""                    # set a strong secret — blank = all requests denied
```

Example request:
```bash
curl -H "Authorization: Bearer your-token" \
     http://localhost:8765/api/v1/player/PLAYER-UUID/balance

# Set balance
curl -X POST -H "Authorization: Bearer your-token" \
     -d '{"currency":"dollars","amount":1000}' \
     http://localhost:8765/api/v1/player/PLAYER-UUID/balance/set
```

Available endpoints: `GET /status`, `GET /currencies`, `GET|POST /player/{uuid}/balance[/{currency|action}]`. Actions: `set`, `add`, `subtract`, `clear`, `refresh`.

### Exchange

Exchange rates are configured per currency:

```yaml
exchange-fee-percentage: 2.5
currencies:
  dollars:
    exchange-rates:
      coins: 0.01
```

### Currencies

Each currency supports per-currency formatting, permissions, exchange rates, and physical currency templates.

```yaml
currencies:
  dollars:
    enabled: true
    name: "dollars"
    symbol: "$"
    display-name: "Dollars"
    color: "<green>"
    default: true
    starting-balance: 100.0
    payments-enabled: true
    permission: ""
    decimals-enabled: true
    exchange-rates:
      coins: 0.01
    physical-item:
      material: PAPER
      value-per-item: 1.0
      deposit-enabled: true
      atm-deposit: true
      deposit-action:
        enabled: true
        require-sneak: true
        click: RIGHT
      withdraw-enabled: true
      owner-enabled: true
      name: "<green>$ Dollar Bill"
      lore:
        - "<gray>$ Dollars: {formatted_amount}"
        - "<gray>Owner: <white>{owner}"
      custom-model-data: -1
      glow: false
      unbreakable: false
      natural-source:
        enabled: false
        match-any-meta: false
        materials: {}
    crafting:
      enabled: false
      value: 100.0
      amount: 1
      shape:
        - "PPP"
        - "PIP"
        - "PPP"
      ingredients:
        P: PAPER
        I: INK_SAC
```

Notes:
- Physical currency (`/withdraw`, deposit) is a Premium feature, but its per-currency templates and crafting recipes are configured here.
- `custom-model-data` is applied to the physical currency item meta when `>= 0`.
- Deposit instructions are added automatically (from `lang/*.yml`) based on `physical-item.deposit-action`; you do not need to hardcode them in the currency item lore.
- When `name` and `lore` are omitted, the item defaults to `{color}{symbol} {displayName}` as the display name and `{symbol} {name}: {formatted_amount}` as the lore value line.

### Custom Model Data (Resource Pack Example)

RelishEconomy does not require any extra plugin for custom models. It simply sets `CustomModelData` on the currency item.

![Physical Currency (Custom Model)](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/PhysicalCoin.gif)

To make it render as a custom coin/note, you must:
- Set `custom-model-data` to a number (>= 0) for the currency
- Provide a resource pack override for the chosen `material`
- Make sure players use the resource pack (server resource pack recommended)

Bundled defaults enable a `CustomModelData` value for the coins currency. If you don't use a resource pack, it will still render as the normal item material.

```yaml
currencies:
  coins:
    physical-item:
      material: GOLD_NUGGET
      custom-model-data: 2001  # set to -1 to disable
```

To change the model, set `custom-model-data` to your resource pack value, then update your resource pack.

Minecraft 1.21+ item model override example (`assets/minecraft/items/gold_nugget.json`):

```json
{
  "model": {
    "type": "range_dispatch",
    "property": "custom_model_data",
    "index": 0,
    "entries": [
      {
        "threshold": 1234.0,
        "model": {
          "type": "model",
          "model": "minecraft:item/custom/coin_1234"
        }
      }
    ],
    "fallback": {
      "type": "model",
      "model": "minecraft:item/gold_nugget"
    }
  }
}
```

Tip: Always keep a valid `fallback` model (like `minecraft:item/gold_nugget`) so normal gold nuggets keep their texture when `CustomModelData` does not match.

## Prices (`prices.yml`)

Sell system toggle and sell prices:

```yaml
sell:
  enabled: true
target-currency: "dollars"
prices:
  STONE: 0.5
  DIAMOND: { price: 100.0, currency: "coins" }
```

## Shop (`shop.yml`) (Premium)

Shop settings + categories + optional custom/NBT items.

```yaml
shop:
  enabled: true
  buy-currency: "dollars"     # legacy/default
  buy-multiplier: 2.0
  items-per-page: 28
  categories-enabled: true
  search-enabled: true
  show-unpriced-items: false  # show unpriced items as disabled

custom-items: {}

categories:
  building_blocks:
    display-name: "Building Blocks"
    icon: STONE
    description: "Core structural materials and masonry"
    enabled: true
    slot: "1:0"               # page:slot
    items:
      - STONE
      - COBBLESTONE
      - BRICKS
```

Custom shop items:
- Stored under `custom-items` with a Base64 `ItemStack` payload.
- Referenced from categories using `custom:<id>`.

## GUI (`gui.yml`) (Premium)

GUI layout and sounds are configured in `gui.yml`, including:
- `shop-gui` (categories, items, favorites button)
- `shop-purchase-gui` (quantity picker + confirm/cancel + favorite toggle)
- `sell-gui`
- `logs-gui`
- batch add GUIs and dialogs
- `sounds.*` (GUI + transaction sounds)

## Config Updater / Validation

On startup and `/re reload`, RelishEconomy validates configs and can:
- restore missing bundled files (`config.yml`, `shop.yml`, `prices.yml`, `gui.yml`, `lang/*.yml`)
- merge missing keys into existing files without wiping your edits
- back up files before overwriting: `*-backup-YYYYMMDD-HHMMSS.yml`

If you intentionally reset configs by deleting `plugins/RelishEconomy/`, the validator will recreate missing files and may log warnings like `*.recreated` to make it obvious defaults were restored.
