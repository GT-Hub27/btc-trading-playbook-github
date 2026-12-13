# BTC Atlas — visual BTC trading desk

A static GitHub Pages site with TradingView-hosted BTC chart, crypto news timeline, USD economic calendar, a local news-impact journal, strategy library and trade-quality checklist.

## Publish with GitHub Pages
1. Create a GitHub repository, e.g. `btc-atlas`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/(root)`, then Save.
5. Open `https://YOUR-USERNAME.github.io/btc-atlas/`.

## Important data and indicator limitations
- The embedded chart, news and calendar are hosted TradingView widgets. Their symbols, data coverage, latency and availability are controlled by TradingView.
- The website embed cannot load a private/custom Pine indicator. Add `BTC SR Playbook V2.pine` to TradingView separately to see the script's pivot support/resistance lines, zones, labels and alerts.
- The Pine script must be run on a 5-minute chart. It uses the chart's selected BTC symbol feed; choose the exchange/symbol closest to the instrument you monitor.
- Pine V2 uses 1D/1H/15M completed-candle EMA trend alignment, 5M pivot levels, rejection, short-term structure break and retest. The 1M entry-timing check is manual in V2.
- The news journal and strategy library are stored in browser localStorage. They do not sync between browsers/devices and do not establish causation between headlines and price moves.
- No trade execution or TradingView-to-Headway MT5 bridge is included. Check Headway's own quote, spread, contract specifications and order size before any manual trade.
- Educational tool only; no strategy is guaranteed profitable. Backtest and forward-test on demo first.
