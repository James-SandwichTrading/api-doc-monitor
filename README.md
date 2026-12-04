# Exchange API Documentation Monitors

Monitor cryptocurrency exchange API documentation for changes and receive Telegram notifications.

## Supported Exchanges

| Exchange | Monitor Type | Description |
|----------|--------------|-------------|
| **Binance** | Changelog | Spot & Derivatives changelog |
| **Bitget** | Changelog | UTA Update Preview + UTA & Classic changelog (current and previous year) |
| **BitMEX** | Changelog | API changelog |
| **Bybit** | Full site + announcements | Crawls entire V5 API docs plus the newest announcements (current and previous year) |
| **Coinbase** | Changelog | API changelog |
| **Deribit** | Full site + changelog | Crawls API reference; JSON-RPC, FIX and Starbase changelogs plus the newest announcements (current and previous year) |
| **HTX** | Changelog | API update record (current and previous year) |
| **Hyperliquid** | Full site | API, Trading, and HyperCore docs |
| **Kraken** | Changelog | API changelog |
| **Lighter** | Full site | Crawls API docs |
| **OKX** | Changelog | Upcoming changes |

## Directory Structure

```
scraper/
├── monitors/                 # Monitor implementations
│   ├── __init__.py
│   ├── base_monitor.py       # Base class with common functionality
│   ├── selenium_monitor.py   # Base class for monitors that render pages with Selenium
│   ├── binance.py
│   ├── bitget.py             # Update Preview + monthly changelog pages
│   ├── bitmex.py
│   ├── bybit.py
│   ├── coinbase.py
│   ├── deribit.py
│   ├── htx.py                # API update record (JSON feed)
│   ├── hyperliquid.py
│   ├── kraken.py
│   ├── lighter.py
│   └── okx.py
├── state/                    # State files (auto-generated)
│   ├── binance_docs_state.json
│   ├── bitget_docs_state.json
│   ├── bitmex_docs_state.json
│   ├── bybit_docs_state.json
│   ├── coinbase_docs_state.json
│   ├── deribit_docs_state.json
│   ├── htx_docs_state.json
│   ├── hyperliquid_docs_state.json
│   ├── kraken_docs_state.json
│   ├── lighter_docs_state.json
│   └── okx_docs_state.json
├── config.json               # Telegram configuration
├── logger_config.py          # Shared logging setup
├── requirements.txt
├── run_all.py                # Master script to run all monitors
└── README.md
```

## Installation

```bash
pip install -r requirements.txt
```

Requirements:
- `requests` - HTTP requests
- `beautifulsoup4` - HTML parsing
- `selenium` - JS rendering (for Binance)
- `webdriver-manager` - Chrome driver management

## Configuration

Create a `config.json` file with your Telegram credentials:

```json
{
  "telegram": {
    "bot_token": "YOUR_BOT_TOKEN",
    "chat_id": "YOUR_CHAT_ID",
    "admin_chat_id": "YOUR_ADMIN_CHAT_ID"
  }
}
```

To get these:
1. Create a bot via [@BotFather](https://t.me/BotFather) to get the bot token
2. Send a message to your bot, then visit `https://api.telegram.org/bot<TOKEN>/getUpdates` to find your chat ID
3. For group chats, add the bot to the group and look for the negative chat ID in getUpdates

`admin_chat_id` is optional. Notifications list at most 10 sections per group (new, modified, deleted). When a group is cut off and `admin_chat_id` is set, the complete list is sent to that chat (split over several messages if needed) and the main notification says the full list was sent to the admin, so people know who to ask. Without `admin_chat_id` the cut-off groups just end with "... and N more".

Pages that need a browser to render (Binance and Lighter) are attempted up to 3 times. If the browser cannot start, or 3 pages in a row fail, rendering stops for that run. Pages that were not rendered are listed in one warning sent to `chat_id`.

## Usage

### Run All Monitors

```bash
# Run all exchanges (saves content by default)
python run_all.py

# Run without Telegram notifications
python run_all.py --no-telegram

# Run without saving content (smaller state files)
python run_all.py --no-save-content

# Run specific exchanges only
python run_all.py --exchanges binance bybit deribit
```

### Run Individual Monitors

```bash
python -m monitors.binance
python -m monitors.bitget
python -m monitors.bitmex
python -m monitors.bybit
python -m monitors.coinbase
python -m monitors.deribit
python -m monitors.htx
python -m monitors.hyperliquid
python -m monitors.kraken
python -m monitors.lighter
python -m monitors.okx
```

### Command Line Arguments

#### run_all.py

| Argument | Description |
|----------|-------------|
| `--config` | Path to config file (default: `config.json`) |
| `--telegram-token` | Bot token (overrides config) |
| `--telegram-chat-id` | Chat ID (overrides config) |
| `--telegram-admin-chat-id` | Admin chat ID for full lists (overrides config) |
| `--no-telegram` | Disable Telegram notifications |
| `--no-save-content` | Don't save page content (reduces storage) |
| `--exchanges` | Which exchanges to run: `binance`, `bitget`, `bitmex`, `bybit`, `coinbase`, `deribit`, `htx`, `hyperliquid`, `kraken`, `lighter`, `okx`, or `all` |

#### Individual Monitors

All monitors support:

| Argument | Description |
|----------|-------------|
| `--config` | Path to config file |
| `--storage-file` | Path to state file |
| `--telegram-token` | Bot token (overrides config) |
| `--telegram-chat-id` | Chat ID (overrides config) |
| `--telegram-admin-chat-id` | Admin chat ID for full lists (overrides config) |
| `--no-telegram` | Disable notifications |
| `--save-content` | Save full page content |

Some monitors have additional options (e.g., `--max-pages`, `--max-announcement-pages`, `--no-docs` and `--no-announcements` for Bybit; `--max-announcement-pages`, `--no-docs`, `--no-changelogs` and `--no-announcements` for Deribit).

## State Files

State files store:
- Section hashes (for change detection)
- Last checked timestamps
- Page content (when `--save-content` or default in run_all.py)

Content is stored to help debug false positive change detections. Whitespace is normalized before hashing to prevent formatting differences from triggering false changes.

## How It Works

1. **Discovery** - Each monitor discovers sections/pages to track
2. **Fetch** - Downloads page content and extracts text
3. **Hash** - Generates SHA-256 hash of normalized content
4. **Compare** - Compares against previous state
5. **Notify** - Sends Telegram alert if changes detected
6. **Save** - Updates state file with new hashes/content
