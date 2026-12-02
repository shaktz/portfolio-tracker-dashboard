# Portfolio Tracker (template)

A single-page portfolio dashboard for Indian equities, with risk analytics, CAPM and rebalancing tools. It is plain HTML, CSS and JavaScript, with no build step and no server.

**All data in this repository is made up.** The companies (`DEMOBANK`, `DEMOTECH` and so on), prices, news items and even the index series are fictional.

## Screenshots

### Overview
![Overview tab](docs/screenshots/01-overview-light.png)

### Holdings
![Holdings tab](docs/screenshots/02-holdings-light.png)

### Risk
![Risk tab](docs/screenshots/03-risk-light.png)

### CAPM
![CAPM tab](docs/screenshots/04-capm-light.png)

### Rebalance
![Rebalance tab](docs/screenshots/05-rebalance-light.png)

### Dark mode
![Overview tab in dark mode](docs/screenshots/06-overview-dark.png)

## Run it

Download or clone the repository and open `index.html` in a browser. The page loads its fonts from Google Fonts, so offline it falls back to system fonts.

## What is in it

| Tab | Contents |
|---|---|
| Overview | Value and profit or loss, your mix against the index, key risk figures, sector allocation, market notes, signals, things to consider |
| Holdings | Positions table, what-if prices, profit and loss by stock, add / edit / remove holdings |
| Risk | Beta, volatility, R², drawdown, value at risk, expected shortfall, risk contribution, correlation grid, stress test |
| CAPM | Required return, Jensen's alpha, Sharpe, Sortino, Treynor, information ratio, security market line |
| Rebalance | Target-weight calculator and efficient frontier |

Light and dark mode follow your system setting.

## Use your own data

Replace the contents of `sample-data.js`, keeping this shape:

```js
window.PORTFOLIO_DATA = {
  history: {
    dates: ["2026-11-26", "2026-11-27"],          // YYYY-MM-DD, oldest first
    series: {
      NIFTY:    [24950.0, 25000.0],               // the benchmark; must be named NIFTY
      DEMOBANK: [641.6, 640.0]                    // one price per date, same order
    }
  },
  holdings: [
    { symbol: "DEMOBANK", name: "Demo Bank", theme: "Banking",
      qty: 90, inv: 63180, brokers: "Demo broker" }   // inv = total amount invested
  ],
  days: [        // newest first
    { date: "2026-11-27", updated_label: "27 Nov", brief: "...",
      top3: [{ title: "...", tag: "risk", detail: "..." }],       // risk | watch | info | good
      macro: { nifty: "", sensex: "", usdinr: "", crude: "", fii: "", dii: "", text: "" },
      events: [{ date: "2 Dec", text: "..." }],
      considerations: [{ title: "...", points: ["..."] }] }
  ],
  signals: [
    { date: "2026-11-27", symbol: "DEMOBANK", tag: "watch",
      headline: "...", body: "...", why: "..." }
  ]
};
```

Notes:

- `theme` is the sector. The list is `SECTORS` near the top of the script in `index.html`.
- Holdings with the theme `Micro positions` are left out of the risk calculations.
- A stock needs at least 60 trading days of prices, covering 80% of the chosen window, to appear in the risk numbers.
- Adjust prices for splits and bonuses, or the risk figures will be wrong.
- The subtitle under the page title says the data is made up. Change that line (search for `Demo data` in `index.html`) when you use real figures.
- Holdings edited on the page are **not saved**; they reset on reload. For permanent changes, edit `sample-data.js` or replace `init()` in `index.html` with calls to your own database.
- The browser remembers your look-back window, risk-free rate, expected market return and target weights.

Do not commit your real holdings to a public repository.

## Formulas

Daily simple returns, 252 trading days a year. `Rp` is the portfolio return, `Rm` the index return, `Rf` the risk-free rate.

| Measure | Formula |
|---|---|
| Beta | cov(Rp, Rm) / var(Rm) |
| CAPM required return | Rf + β × (expected Rm − Rf) |
| Jensen's alpha | (Rp − Rf) − β × (Rm − Rf) |
| Sharpe | (Rp − Rf) / volatility |
| Sortino | (Rp − Rf) / downside deviation |
| Treynor | (Rp − Rf) / β |
| Information ratio | annualised excess over index / tracking error |
| Concentration (HHI) | sum of squared weights; effective holdings = 1 / HHI |

The Risk and CAPM tabs have a "How this is calculated" section that shows each formula with the numbers filled in.

The portfolio history applies **today's weights** to past prices. It is not your actual past performance.

The default risk-free rate (7.27%) and expected market return (12%) are assumptions; change them on the CAPM tab.

## Disclaimer

For research and tracking only. This is not investment, tax or legal advice. Past price behaviour does not forecast returns. Check prices with the exchange or your broker before trading.

## Licence

MIT. See [LICENSE](LICENSE). You can use, change and share this freely; keep the copyright notice.
