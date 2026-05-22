# Troubleshooting

Common issues and fixes for the TradingView MCP setup.

---

## MCP server won't connect

### `cdp_connected: false` in tv_health_check

TradingView is running but **not** with the debug port flag.

**Fix:** Kill TradingView completely and relaunch with the flag:

```bash
# macOS
pkill -f TradingView
/Applications/TradingView.app/Contents/MacOS/TradingView --remote-debugging-port=9222

# Or use the launch script:
bash ~/tradingview-mcp/scripts/launch_tv_debug_mac.sh
```

Verify the port is live:
```bash
curl http://localhost:9222/json/version
```
If that returns JSON, CDP is ready. If `ECONNREFUSED`, the flag wasn't passed.

---

### MCP server not appearing in Claude Code

1. Check your config file exists:
   ```bash
   cat ~/.claude/.mcp.json
   ```
2. Validate the JSON syntax:
   ```bash
   node -e "JSON.parse(require('fs').readFileSync(process.env.HOME+'/.claude/.mcp.json','utf8')); console.log('JSON valid')"
   ```
3. Confirm the path to `server.js` is correct and the file exists:
   ```bash
   ls ~/tradingview-mcp/src/server.js
   ```
4. Exit Claude Code fully (`Ctrl+C`) and relaunch.

---

### MCP server not appearing in Claude Desktop

Claude Desktop **must be fully quit** — not just the window closed. The process keeps running otherwise.

- **macOS:** `Cmd+Q` (not the red close button)
- **Windows:** Right-click the system tray icon → Quit, or use Task Manager

Then relaunch.

---

## Do not use the PyPI package

If you see errors like `ModuleNotFoundError: No module named 'secedgar'` or `No module named 'mcp'` after running `uvx sec-edgar-mcp` or similar — you've hit a different, broken PyPI package.

**The only working source is the GitHub repo:**
```bash
git clone https://github.com/tradesdontlie/tradingview-mcp.git
```

Do not `pip install tradingview-mcp-server` or use `uvx tradingview-mcp` — those point to a different package entirely.

---

## Node.js version errors

The server requires Node.js 18+.

```bash
node --version   # should be v18.x or higher
```

Install via:
- **macOS:** `brew install node` or [nodejs.org](https://nodejs.org)
- **Windows:** [nodejs.org](https://nodejs.org) installer
- **Linux:** `sudo apt install nodejs` / `nvm install 18`

---

## Pine Editor tools not working

The `pine_set_source`, `pine_smart_compile`, etc. tools require the Pine Editor panel to be open in TradingView.

Open it manually: **TradingView → Pine Editor** (bottom panel), or ask Claude:
> "Open the Pine Editor panel"

---

## Tools returning stale / empty data

TradingView may still be loading chart data after launch. Wait 5–10 seconds after the chart appears before running tools.

If data looks stale, try:
```bash
tv status   # confirm CDP is connected
tv quote    # check if price is live
```

---

## `tv` CLI command not found

Run `npm link` from the tradingview-mcp directory:

```bash
cd ~/tradingview-mcp
npm link
```

Then `tv status` should work from any directory.

---

## Port 9222 already in use

Another Chromium-based app (Chrome, VS Code) may be using port 9222 for its own debug interface.

Use a different port:
```bash
/Applications/TradingView.app/Contents/MacOS/TradingView --remote-debugging-port=9223
```

Then update your MCP server — or just close the other app and use 9222.

---

## Windows MSIX / Store install location

The Windows Store version of TradingView installs under `WindowsApps`, which has restricted access. Try:

```bat
dir /s /b "%PROGRAMFILES%\WindowsApps\TradingView*\TradingView.exe" 2>nul
```

Use that path in your launch command. If access is denied, use the standalone installer from [tradingview.com/desktop](https://www.tradingview.com/desktop/) instead.

---

## Updating broke something

If a `git pull` breaks the server:

```bash
cd ~/tradingview-mcp
git log --oneline -5   # see what changed
npm install            # re-install in case dependencies changed
```

If it still fails, check [tradesdontlie/tradingview-mcp issues](https://github.com/tradesdontlie/tradingview-mcp/issues).
