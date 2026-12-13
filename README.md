<div align="center">

## 🪙 Multi-Currency Economy • Shop • Sell GUI • Physical Currency • ATM • Natural Source Currency • Personal Vault ⭐

![RelishEconomy](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/RelishEconomyBanner.png)

<p>
  <a href="https://relishes.studio/"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/website.png" alt="Relish Plugins" height="56"></a>
  <a href="https://papermc.io/"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/paper.png" alt="Paper" height="56"></a>
  <a href="https://purpurmc.org/"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/purpur.png" alt="Purpur" height="56"></a>
  <a href="https://papermc.io/downloads/folia"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/folia.png" alt="Folia" height="56"></a>
  <a href="https://adoptium.net/"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/java21.png" alt="Java 21" height="56"></a>
  <a href="https://relishes.studio/RelishEconomy/#/README.md"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/gitbook.png" alt="Documentation" height="56"></a>
  <a href="https://modrinth.com/plugin/relisheconomy"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/modrinth.png" alt="Modrinth" height="56"></a>
  <a href="https://discord.gg/AdUjAtCsy6"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/discord-plural.png" alt="Discord" height="56"></a>
  <a href="https://github.com/iM5LB/RelishEconomy"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/github.png" alt="GitHub" height="56"></a>
  <a href="https://github.com/iM5LB/RelishEconomy/issues"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/issues.png" alt="Issues" height="56"></a>
  <a href="https://www.paypal.com/paypalme/m5lb"><img src="https://raw.githubusercontent.com/iM5LB/RelishEconomy/main/assets/badges/paypal.png" alt="Donate with PayPal" height="56"></a>
</p>

</div>

---

## 🌟 **Why Choose RelishEconomy?**

RelishEconomy is a complete economy suite — balances, currencies, a shop, an ATM, physical money items, and password-protected vaults — built for modern Paper, Purpur, and Folia servers with performance and reliability in mind.

### ✨ **Key Highlights**

💱 **Multi-currency economy** — symbols, colors, permissions, decimals, and exchange rates per currency  
🪙 **Physical currency** — withdraw balances into notes/coins, deposit them back, craft them, or earn them from configured natural sources  
🏪 **Shop & sell GUIs** — creative-style shop categories, favorites, drag-and-drop selling, composter selling  
🏧 **ATM** — deposit/withdraw physical currency from a configured block  
🔐 **Personal vault** — PIN-protected storage block with a native dialog keypad and hover hologram  
🧵 **Folia supported** — fully region-scheduler compatible  
🏛️ **Vault + PlaceholderAPI** — economy provider for other plugins, balances/baltop/rank placeholders  
💾 **SQLite or MySQL** — plus data migration from EssentialsX, CMI, and more  

---

## 📋 **Requirements**

| Component | Requirement |
|-----------|-------------|
| **Minecraft** | 1.21+ |
| **Server** | Paper, Purpur, or Paper-based forks — **Folia supported** |
| **Java** | 21+ |
| **Soft Dependencies** | Vault (recommended), PlaceholderAPI (optional) |

---

## 🚀 **Features Overview**

### 💱 **Currencies & Exchange**

- Multi-currency system with symbols, colors, per-currency permissions, and decimal control
- Per-currency formatting, exchange rates, and exchange fees
- Data migration from EssentialsX, CMI, TokenManager, PlayerPoints, CoinsAPI, GemsEconomy
- Player username storage alongside UUID balances
- Towny and Vault economy compatibility
- SQLite and MySQL support
- Config validation, backup, and auto-recovery for bundled files

### 💰 **Commands & Selling**

- `/balance`, `/pay`, `/baltop`, `/eco` and full admin economy commands
- Command-based selling (`/sellhand`, `/sellhotbar`, `/sellall`)
- Sold-item hover breakdowns for sell commands
- Baltop leaderboard and balance placeholders

### 🏪 **Premium GUIs** ⭐

- **Shop GUI** with category browsing, favorites, and search
- **Sell GUI** for item selling with quick-grab and history
- **Transaction Logs GUI** for sell history navigation
- **Block interactions** (shop/sell/ATM/vault blocks)

### 🪙 **Physical Currency & ATM** ⭐

- Physical currency withdraw, deposit, crafting, and custom model data
- Natural-source currency conversion for configured item sources
- Composter selling — throw items on composter to sell them
- ATM GUI for physical currency deposit and withdraw

### 🔐 **Personal Vault** ⭐

- PIN-protected physical currency storage with dialog keypad and hologram

⭐ = premium feature (license key required)

---

## 💱 **Currencies & Exchange**

Multiple currencies with per-currency symbol, color, display name, decimals, payments toggle, permission, and starting balance:

```yaml
currencies:
  dollars:
    symbol: "$"
    display-name: "Dollars"
    color: "<green>"
    default: true
    starting-balance: 100.0
    payments-enabled: true
    decimals-enabled: true
    exchange-rates:
      coins: 0.01
```

- `/exchange <from> <to> <amount>` converts with a configurable `exchange-fee-percentage`
- `k`/`m`/`b` amount shortcuts on commands (`5k` = 5,000)
- `p:`/`player:` prefix disambiguates names that collide with `all`/`online`/currency names
- Vault economy provider — any Vault plugin can read/write balances, including Towny bank deposits

---

## 🏪 **Shop System** ⭐

![Shop GUI](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/ShopGUI.png)

![Shop search dialog](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/ShopSearch.gif)

- **11 creative-style categories** — building blocks, colors, nature, redstone, combat, food, spawn eggs, and more (operator utilities disabled by default)
- **Favorites system** — favorite items, a dedicated favorites view, optional glow highlight (`favorites.yml`)
- **Purchase GUI** — quantity `+/-` controls, confirm/cancel, back-to-category paging
- **Dynamic pricing** — buy prices from sell prices via `buy-multiplier`
- **Search + paging**, per-category icons/slots, `show-unpriced-items` toggle
- Configured in `shop.yml` — categories map `page:slot` layout

---

## 💰 **Sell System**

![Sell GUI](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/SellGUI.png)

**Free command selling:**

```bash
/sellhand        # Sell the item in your hand
/sellhotbar      # Sell all sellable hotbar items
/sellall         # Sell all sellable inventory items
/sellall confirm # Confirm bulk selling with safety check
```

**⭐ Premium Sell GUI:**

- Drag-and-drop zones, **quick grab** auto-collect, live total calculator
- Confirmation prompt with sale summary, multi-currency payouts
- Sell history / transaction logs GUI
- **Composter selling** — throw items on a composter to sell instantly (`composter-selling` config)
- Configurable sell/shop GUI blocks (`sell-gui-block`, `shop-gui-block`)
- 500+ sellable items in `prices.yml` — stone, woods, ores, mob drops, food, and more

![Sell hover preview](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/hover_items_prices.png)

---

## 🪙 **Physical Currency & ATM** ⭐

![Physical coin](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/PhysicalCoin.gif)

- `/withdraw <currency> <amount>` turns balances into physical items with **owner metadata** and per-currency `custom-model-data`
- `Shift + Right-Click` deposits them back (configurable per currency via `physical-item.deposit-action`)
- **Craftable** — recipe per currency in `config.yml`; crafted items are stamped with the crafter as owner
- **Natural sources** — configured drops/blocks mint physical currency (`physical-item.natural-source`)

![ATM overview](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/ATM-Overview.gif)

**ATM GUI:** deposit tray for supported items, currency switching, guided withdraw amounts, confirm flow — opened from a configured block (`atm.block.material`, optional `require-sneak`).

![Natural currency](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/Natural-currency.gif)

---

## 🔐 **Personal Vault** ⭐

A password-protected `VAULT` block for physical currency storage:

![Vault PIN setup](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/VaultSet.gif)

![Vault unlock](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/VaultOpen.gif)

- **Native dialog number pad** on Paper 1.21.7+ (clients 1.21.6+) — digits, `✗ ᴄʟᴇᴀʀ`, `🔙 ᴅᴇʟ`, `🔓 ᴜɴʟᴏᴄᴋ`/`🔑 ꜱᴇᴛ ᴘɪɴ` (skull-head inventory keypad is the automatic fallback on older servers; Bedrock players get plain-text dialogs)
- **Hover hologram** — look at the vault to see stored balances (`vault.show-hologram`)
- **PIN change** via the key button; vault item lore tracks contents
- **Craftable** — 8× netherite ingot around a chest by default, or `/re give <player> vault`
- `/re vault unregister` (admin) returns a block to pure vanilla — fixes hijacked trial-chamber vaults

```yaml
vault:
  enabled: true
  require-sneak: false
  show-hologram: true
  crafting:
    enabled: true
```

---

## 🎮 **Commands**

### Player Commands

| Command | Description | Permission |
|---|---|---|
| `/balance [player] [currency]` | Check balance — full numbers, no K/M/B | `relish.economy.balance` |
| `/bal` | Shortcut for `/balance` | `relish.economy.balance` |
| `/baltop [currency] [page]` | Balance leaderboard | `relish.economy.baltop` |
| `/pay <player> <amount>` | Send money | `relish.economy.pay` |
| `/currency <list\|info>` | View currencies | — |
| `/exchange <from> <to> <amount>` | Convert currencies | — |
| `/sellhand` `/sellhotbar` `/sellall` | Command selling (free) | — |
| `/shop` ⭐ | Open shop GUI | premium |
| `/shop search <query>` ⭐ | Search shop items (dialog without args) | premium |
| `/sell [subcommands]` ⭐ | Open sell GUI | premium |
| `/re atm` ⭐ | Open ATM GUI | premium |
| `/withdraw <currency> <amount>` ⭐ | Get physical currency | `relish.economy.withdraw` |

### Admin Commands

| Command | Description | Permission |
|---|---|---|
| `/eco <give\|take\|set> <player\|all\|online> <amount> [currency]` | Manage balances | `relish.economy.eco` |
| `/eco clear <player\|all\|online> [currency]` | Zero balances (offline-safe) | `relish.economy.eco.clear` |
| `/eco info <player> [currency]` | View balances (offline-safe) | `relish.economy.eco.info` |
| `/re give <player> <vault\|atm> [amount]` | Give vault or ATM block item | `relish.economy.admin` |
| `/re vault unregister` | Unregister the looked-at vault | `relish.economy.admin` |
| `/re shop price/remove/add/setprice/category` ⭐ | Shop item management | `relish.economy.admin` |
| `/re migrate <plugin> <currency>` | Import from other plugins | `relish.economy.admin` |
| `/re reload` | Reload configuration | `relish.economy.admin` |
| `/re version` `/re help` | Info & help | `relish.economy.use` |

---

## ⚙️ **Configuration**

### **Currency Setup**

```yaml
currencies:
  dollars:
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
      deposit-enabled: true
      withdraw-enabled: true
      name: "<green>$ Dollar Bill"
      lore:
        - "<gray>$ Dollars: {formatted_amount}"
        - "<gray>Owner: <white>{owner}"
        - ""
        - "<yellow>Shift + Right-Click to deposit"
    crafting:
      enabled: false
      value: 100.0
      amount: 1

  coins:
    symbol: "◎"
    display-name: "Coins"
    color: "<gold>"
    decimals-enabled: false
    physical-item:
      material: GOLD_NUGGET
      custom-model-data: 2001
      natural-source:
        enabled: true
        value-per-item: 1.0
```

### **Database Options**

```yaml
database:
  type: sqlite    # or mysql for networks

  mysql:
    host: localhost
    port: 3306
    database: relisheconomy
    username: root
    password: password
    pool:
      maximum-pool-size: 10
      max-lifetime: 1800000
```

### **Misc**

```yaml
exchange-fee-percentage: 2.5
composter-selling:
  enabled: true
  cooldown: 500
sell-gui-block: COMPOSTER
shop-gui-block: EMERALD_BLOCK
atm:
  enabled: true
  block:
    material: LOOM
    require-sneak: true
item-price-lore:
  enabled: false   # sell/buy price lore on items — opt-in
```

### 📦 **Data Migration**

`/re migrate <plugin> <currency>` imports balances from **EssentialsX, CMI, TokenManager, PlayerPoints, CoinsAPI, and GemsEconomy** — automatic detection, UUID conversion, offline player support, async processing with progress reports.

---

## 🔌 **Integrations**

### 🏛️ **Vault API**

Full economy provider — `getBalance()`, `depositPlayer()`, `withdrawPlayer()`; compatible with any Vault plugin, including Towny bank deposits.

### 📊 **PlaceholderAPI**

**Balance Placeholders:**

```
%relisheconomy_balance_[currency]%                     # Raw balance (e.g. 1000.50)
%relisheconomy_balance_[currency]_[type]_[style]%      # Formatting options (e.g. full_plain)
%relisheconomy_formatted_[currency]%                   # Formatted balance (e.g. $1,000.50)
```

**Leaderboard Placeholders:**

```
%relisheconomy_baltop_[position]_[currency]_name%      # Player name at position
%relisheconomy_baltop_[position]_[currency]_balance%   # Formatted balance at position
%relisheconomy_baltop_[position]_[currency]_raw%       # Raw balance at position
%relisheconomy_rank_[currency]%                        # Player's rank
```

**Currency Information:**

```
%relisheconomy_currency_[currency]_symbol%       # Currency symbol
%relisheconomy_currency_[currency]_display%      # Display name
%relisheconomy_currency_[currency]_starting%     # Starting balance
%relisheconomy_currency_[currency]_default%      # Is default currency
```

**Utility Placeholders:**

```
%relisheconomy_hasenough_[amount]_[currency]%    # true/false if player has enough
%relisheconomy_exchangerate_[from]_[to]%         # Exchange rate between currencies
```

**Server Statistics:**

```
%relisheconomy_stats_currencies%    # Number of currencies
%relisheconomy_stats_accounts%      # Number of cached accounts
%relisheconomy_stats_dbtype%        # Database type (sqlite/mysql)
%relisheconomy_stats_dbhealthy%     # Database health status
```

![PlaceholderAPI](https://github.com/iM5LB/RelishEconomy/raw/main/docs/assets/PlacholdersAPI.png)

---

## 📄 **License**

**RelishEconomy is proprietary software. All rights reserved.**

### License Types

#### ⏳ Trial Version
- 14-day free trial, requested automatically on first boot — one per device
- Full feature set during the trial

#### ⭐ Premium Version
- Requires a valid license key from [Relish Store](https://relishes.studio/?buy=relish-economy)
- Pasted into `license-key` in `config.yml`
- Validated on startup and every 30 minutes; license responses are RSA-signed
- Free features (multi-currency, exchange, baltop, migration, command selling) remain available without a key

For full license terms, see the [LICENSE](https://github.com/iM5LB/RelishEconomy/blob/main/LICENSE) file.

---

<div align="center">

**Made with ❤️ by M5LB**

</div>
