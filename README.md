# VOLA TradingView-MCP — Installation Guide

> A verified, battle-tested installation guide for connecting Claude Code (or Claude Desktop) to TradingView Desktop via the [tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp) MCP server.

This guide documents the working setup. The MCP server code lives at **[tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp)** — this repo is the installation reference.

---

> [!WARNING]
> **Not affiliated with TradingView Inc.** This tool controls your *locally running* TradingView Desktop app via Chrome DevTools Protocol (CDP) — a standard Chromium debug interface. No TradingView servers are contacted. Review the [Disclaimer](#disclaimer) before use.

> [!IMPORTANT]
> **Requires a valid TradingView subscription** and the TradingView Desktop app installed. This does not bypass any paywall or access restriction.

---

## What It Does

Gives Claude eyes and hands on your TradingView Desktop charts:

- **Pine Script development** — write, inject, compile, debug, and iterate with AI
- **Chart control** — change symbols, timeframes, zoom to dates, manage indicators
- **Read chart data** — indicator values, price levels, Pine drawings (lines, labels, tables)
- **Draw on charts** — trend lines, horizontal lines, rectangles, text annotations
- **Manage alerts** — create, list, delete price alerts
- **Replay mode** — step through history, practice entries/exits
- **Screenshots** — capture chart state for visual analysis
- **Multi-pane layouts** — set up 2×2, 3×1 grids with different symbols
- **CLI access** — every MCP tool is also a `tv` CLI command, JSON output, pipe-friendly
- **Streaming** — monitor live price changes, bar updates, indicator values from your local chart

---

## Prerequisites

| Requirement | Notes |
|---|---|
| **TradingView Desktop** | Paid subscription required for real-time data |
| **Node.js 18+** | `node --version` to check |
| **Claude Code** or **Claude Desktop** | MCP support required |
| **macOS, Windows, or Linux** | All platforms supported |

---

## Installation

### Step 1 — Clone and install

```bash
git clone https://github.com/tradesdontlie/tradingview-mcp.git ~/tradingview-mcp
cd ~/tradingview-mcp
npm install
```

> ⚠️ **Do not install `tradingview-mcp-server` from PyPI via pip/uvx.** That is a different, unrelated package that does not work for this purpose. Use the GitHub clone above.

---

### Step 2 — Add to your MCP config

Pick the config that matches your client.

#### Claude Code (recommended)

Add to `~/.claude/.mcp.json` (global) — create the file if it doesn't exist:

```json
{
  "mcpServers": {
    "tradingview": {
      "command": "node",
      "args": ["/Users/YOUR_USERNAME/tradingview-mcp/src/server.js"]
    }
  }
}
```

Replace `/Users/YOUR_USERNAME/tradingview-mcp` with your actual path. On Windows use backslashes or forward slashes — both work in JSON.

**Or let Claude Code do it for you** — paste this prompt into Claude Code:

> Install the TradingView MCP server. Clone https://github.com/tradesdontlie/tradingview-mcp.git, run npm install, add it to my MCP config at ~/.claude/.mcp.json, and launch TradingView with the debug port. Then verify the connection with tv_health_check.

---

#### Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "tradingview": {
      "command": "node",
      "args": ["/Users/YOUR_USERNAME/tradingview-mcp/src/server.js"]
    }
  }
}
```

If the file already has other MCP servers, merge the `tradingview` entry into the existing `mcpServers` object — don't overwrite.

After editing: **Cmd+Q** (macOS) or fully exit Claude Desktop, then relaunch. Closing the window is not enough.

---

### Step 3 — Launch TradingView in debug mode

The MCP communicates with TradingView via Chrome DevTools Protocol on port 9222. TradingView must be launched with the debug flag — it does **not** run this way by default.

#### macOS

```bash
# Using the included launch script (auto-detects your install):
bash ~/tradingview-mcp/scripts/launch_tv_debug_mac.sh

# Or manually:
/Applications/TradingView.app/Contents/MacOS/TradingView --remote-debugging-port=9222
```

Or use the `scripts/launch_tv_mac.sh` from this repo (see [`scripts/`](scripts/)).

#### Windows

```bat
REM Using the included launch script:
~/tradingview-mcp/scripts/launch_tv_debug.bat

REM Or manually — common locations:
"%LOCALAPPDATA%\TradingView\TradingView.exe" --remote-debugging-port=9222

REM Windows Store / MSIX install:
"%PROGRAMFILES%\WindowsApps\TradingView...\TradingView.exe" --remote-debugging-port=9222
```

#### Linux

```bash
# Using the included launch script:
bash ~/tradingview-mcp/scripts/launch_tv_debug_linux.sh

# Or manually — common locations:
/opt/TradingView/tradingview --remote-debugging-port=9222
~/.local/share/TradingView/TradingView --remote-debugging-port=9222
```

#### Verify the debug port is live (any platform)

```bash
curl http://localhost:9222/json/version
```

You should get a JSON response with TradingView's Electron version info. If you get `ECONNREFUSED`, TradingView isn't running with the flag.

#### Auto-launch via MCP tool

Once the MCP is connected for the first time, you can use the `tv_launch` tool in future sessions — it auto-detects TradingView on all platforms:

> "Use tv_launch to start TradingView in debug mode"

---

### Step 4 — Restart your Claude client

**Claude Code:** Exit with `Ctrl+C` and relaunch. The MCP server connects on startup.

**Claude Desktop:** **Cmd+Q** (macOS) / fully exit on Windows, then relaunch.

---

### Step 5 — Verify the connection

In Claude Code or Claude Desktop, ask:

> "Use tv_health_check to verify TradingView is connected"

Expected response:

```json
{
  "success": true,
  "cdp_connected": true,
  "chart_symbol": "BTCUSD",
  "api_available": true
}
```

If `cdp_connected: false` → TradingView is not running with `--remote-debugging-port=9222`.

---

## Optional: Install the `tv` CLI globally

Every MCP tool is also available as a `tv` command in your terminal:

```bash
cd ~/tradingview-mcp
npm link
```

Then from anywhere:

```bash
tv status                        # connection check
tv quote                         # current price
tv symbol AAPL                   # change chart symbol
tv screenshot -r chart           # capture chart image
tv pine compile                  # compile Pine Script
tv stream quote | jq '.close'    # live price monitoring
```

Full command list:
```
tv status / launch / state / symbol / timeframe / type / info / search
tv quote / ohlcv / values
tv pine get/set/compile/analyze/check/save/new/open/list/errors/console
tv draw shape/list/get/remove/clear
tv alert list/create/delete
tv pane list/layout/focus/symbol
tv replay start/step/stop/status/autoplay/trade
tv stream quote/bars/values/lines/labels/tables/all
tv ui click/keyboard/hover/scroll/find/eval/panel
tv screenshot / range / scroll
```

---

## Common Use Cases

Once connected, just talk to Claude naturally:

| What you say | What Claude does |
|---|---|
| "What's on my chart?" | Reads symbol, timeframe, all indicator values |
| "What levels are showing?" | Reads Pine lines and labels |
| "Switch to AAPL daily" | Changes symbol and timeframe |
| "Write a Pine Script for a 20/50 EMA cross" | Injects, compiles, shows errors |
| "Start replay at 1 March 2025" | Enters replay mode at that date |
| "Take a screenshot of the chart" | Captures and returns image |
| "Set up a 4-chart grid" | Configures 2×2 pane layout |
| "Draw a horizontal line at 24500" | Draws on the chart |
| "Create an alert when price crosses 100" | Creates a TradingView alert |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `cdp_connected: false` | Launch TradingView with `--remote-debugging-port=9222` |
| `ECONNREFUSED 127.0.0.1:9222` | TradingView isn't running or the flag wasn't passed |
| MCP not showing in Claude Code | Check `~/.claude/.mcp.json` syntax — validate with `node -e "require('fs').readFileSync(process.env.HOME+'/.claude/.mcp.json','utf8')" \| node -e "JSON.parse(require('fs').readFileSync('/dev/stdin','utf8'))"` |
| MCP not showing in Claude Desktop | Fully quit (Cmd+Q) and relaunch — closing the window leaves the process running |
| Pine Editor tools fail | Open the Pine Editor panel first in TradingView UI |
| Tools return stale data | TradingView may still be loading — wait a few seconds |
| `tv` command not found | Run `npm link` from `~/tradingview-mcp` |
| Node version error | Upgrade to Node.js 18+: `node --version` |

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for more detail.

---

## Architecture

```
Claude Code / Desktop  ←→  MCP Server (node src/server.js, stdio)  ←→  CDP port 9222  ←→  TradingView Desktop (Electron)
```

- Transport: MCP over stdio (78 tools)
- Connection: Chrome DevTools Protocol on `localhost:9222`
- All communication is local — nothing leaves your machine

---

## Updating

```bash
cd ~/tradingview-mcp
git pull
npm install
```

Restart Claude Code / Claude Desktop after updating.

---

## Credits

MCP server code: **[tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp)** — MIT licensed.

This guide is maintained by **[elwinpietersz](https://github.com/elwinpietersz)** — a verified working installation as of May 2026.

---

## Disclaimer

This project is provided for personal, educational, and research purposes only. It uses Chrome DevTools Protocol — a standard debugging interface built into all Chromium/Electron apps (including VS Code, Slack, and Discord). It does not connect to TradingView's servers, modify any TradingView files, or bypass any access controls.

By using this software you are solely responsible for ensuring compliance with [TradingView's Terms of Use](https://www.tradingview.com/policies/). Do not use this to redistribute, resell, or commercially exploit TradingView data.

TradingView is a trademark of TradingView Inc. This project is not affiliated with or endorsed by TradingView Inc. or Anthropic, PBC.
