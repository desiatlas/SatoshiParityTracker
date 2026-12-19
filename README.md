# Satoshi Parity Tracker

A live dashboard that shows how close world currencies are to **Bitcoin satoshi parity**: the point where one unit of a currency is worth about one satoshi (0.00000001 BTC).

**Live site:** [satoshiparitytracker.com](https://www.satoshiparitytracker.com/)

![Dashboard preview](https://github.com/desiatlas/SatoshiParityTracker/blob/c720cf9fc5f07a7a8205a99cd8cf9335ea930549/Image/Homepage1.png)

> Not financial advice. This project is for education and curiosity.

---

## What is satoshi parity?

A satoshi is the smallest unit of Bitcoin: 1 BTC = 100,000,000 sats. Parity happens when one unit of a local currency is worth about one satoshi or less. As Bitcoin's price rises against a currency, that currency moves closer to parity.

## Features

- **Global parity map:** countries are colored by parity status. Hover over one to see its details.
- **Currency table:** shows units per USD, BTC price in each currency, sats per unit, and the USD value of 100,000,000 units.
  ![Currency Table](https://github.com/desiatlas/SatoshiParityTracker/blob/c720cf9fc5f07a7a8205a99cd8cf9335ea930549/Image/Table.png)
- **Search, filter, and sort:** find a currency by name or code, filter by status, and sort any column.
- **Status categories:**
  - **Reached parity:** 1 unit ≤ 1 sat
  - **Moderate:** 1–100 sats per unit
  - **Far from parity:** more than 100 sats per unit
- **Dark mode:** toggle with the button at the top. Your choice is saved in the browser.
- **Auto-refresh:** data reloads every 30 minutes.
- **No build step:** a single `index.html` file with no framework or dependencies to install.

## How it works

For each currency:

```
Sats per unit = 100,000,000 ÷ (BTC price in USD × units per USD)
```

- **BTC price in USD** comes from the CoinGecko API.
- **Units per USD** comes from the open.er-api.com exchange-rate API.
- If a request fails, the page uses a built-in fallback value. The BTC fallback is labeled on the page. The fiat fallback rates are approximate placeholders.

## Data sources

| Data | Source | Refresh |
|---|---|---|
| Bitcoin price (USD) | [CoinGecko](https://www.coingecko.com/) | Every 30 minutes |
| Fiat exchange rates | [open.er-api.com](https://www.exchangerate-api.com/) | Every 30 minutes |

Figures may differ from your local market feed. Exchange rates and Bitcoin prices can change between refreshes.

## Running locally

No installation is needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/desiatlas/SatoshiParityTracker.git
   cd SatoshiParityTracker
   ```
2. Open `index.html` in your browser.

The page loads its libraries (D3, TopoJSON, Datamaps) and fonts from CDNs, so you need an internet connection.

## Deploying to GitHub Pages

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and `/ (root)`, then save.
4. To use a custom domain, add it under **Custom domain**. This repo includes a `CNAME` file for `www.satoshiparitytracker.com`.

## Project structure

```
SatoshiParityTracker/
├── index.html      # The entire app: markup, styles, and scripts
├── CNAME           # Custom domain for GitHub Pages
├── robots.txt      # Crawler rules
├── sitemap.xml     # Sitemap for search engines
└── README.md
```

## Customizing

Settings are at the top of the `<script>` section in `index.html`:

- **`FALLBACK`:** the BTC price and exchange rates used when live data is unavailable. Update these periodically.
- **`REFRESH_MS`:** the refresh interval. The default is 30 minutes.
- **`PARITY_LOW` / `PARITY_HIGH`:** the range of the log-scale bar in the table. The default is 0.0001 to 2000 sats.
- **`ISO`:** maps each currency code to its country codes so the map can be colored. Add an entry to include another currency on the map.

## Limitations

- Prices are fetched from public APIs and are not real-time tick data.
- Some currencies share a country code or cover several countries, so the map shows the same color for all of them.
- Currency names come from the browser's `Intl.DisplayNames` and depend on browser support.

## Contributing

Issues and pull requests are welcome. For larger changes, open an issue first to discuss the idea.

## Contact

Feedback: [desiatlas1@proton.me](mailto:desiatlas1@proton.me)

## Disclaimer

This project is provided for informational and educational purposes only. It is not financial advice, and the author is not responsible for decisions made based on its data.

## Stay Humble Stack Sats!
