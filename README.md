# Project: Blockwatch

A live Bitcoin on-chain dashboard. Surfaces real-time market data, network health, and sentiment in a single page that auto-refreshes every 60 seconds.

**Live: [btcblockwatch.netlify.app](https://btcblockwatch.netlify.app)**

- **Market** — price, market cap, 24h volume, ATH (CoinGecko)
- **Bitcoin vs. Gold** — live gold spot price (via PAX Gold), gold market cap (~6.835B oz × price), the BTC price required for parity with gold's market cap, and the multiple of current price needed to get there
- **Bitcoin vs. US Debt** — the rolling pace at which the US adds another $1 trillion in debt (year-over-year), total US national debt (TreasuryDirect), the BTC price required to cover it, and the multiple of current price
- **Network** — block height, mempool size, recommended fees, hash rate, difficulty adjustment ETA, mempool fee histogram (mempool.space), circulating supply (CoinGecko)
- **Sentiment** — Fear &amp; Greed gauge with 30-day history (alternative.me)
- **History** — 90-day price chart

All data sources are keyless and CORS-friendly — no backend, no API keys, pure client-side JavaScript. See [`info.html`](info.html) for plain-English explanations of every metric on the dashboard.

## Running it

There's no build step and nothing to install. Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

[Chart.js](https://www.chartjs.org/) is the only third-party dependency, loaded from a CDN at runtime. Everything else is hand-written HTML, CSS, and JavaScript in two files. Deployed as a static site on Netlify.

The interface follows the [Observation Deck](https://observation-deck.netlify.app/) design language — a dark "mission control" theme shared across the wider project family.
