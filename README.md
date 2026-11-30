# Nasdaq 1998 Analog

**Live site: https://cowlau-art.github.io/nasdaq-1998-analog-site/**

An interactive, single-page dashboard that tests the popular "2026 looks like 1998" market analog. It rebuilds the overlay chart from raw data, replays the 1998 → 2000 path (and a second, 2018 → 2021 path) forward from the November 2026 low for the Nasdaq and six ETFs, and tracks whether the conditions behind the 1998 rally are actually showing up.

![Main chart](screenshots/page-top.png)

## What it does

- **Rebuilds the analog chart** from weekly Nasdaq Composite closes (1994–2001 against 2022–2026), aligned by calendar the way the original viral chart was.
- **Replays two historical paths** from the 25 Nov 2026 close:
  - the 8 Oct 1998 low → 10 Mar 2000 top → 2001 crash (green), and
  - the 24 Dec 2018 low → end of 2021 (orange), including the 2020 COVID crash.
- **Translates the replay to each fund** (QQQ, SPY, SOXX, SOXL, DRAM, RAM) using the matching 1998 index (Nasdaq-100, S&P 500, PHLX Semiconductor), with **daily-reset leverage simulated day by day** (3× and 2×, net of fees and financing) instead of multiplying the end result.
- **Memory ETF proxy fitted from data:** DRAM did not exist in 1998, so its replay uses 0.74 × Micron + 0.31 × SOX, a weighting estimated by regressing DRAM's 2026 weekly returns (R² 0.93, 34 weeks).
- **Scenario scorecard:** eight levers that made 1998 work (Fed direction, 10-year yield, oil and inflation, liquidity, AI earnings, AI financing, positioning, price), each marked On / Off / Mixed with a source.
- **Fed path check:** a sourced log of Fed and Treasury actions since 2025, scored against what the 1998 rally needed (an easing kick-off).
- **Chart tooling:** shared zoom (presets plus drag-to-zoom), TradingView-style crosshair tooltips showing every fund's value for the hovered week and the 1998 date it maps to, peak and quarter-end callouts, light and dark themes, mobile layout.

## Findings worth knowing

- The 0.97 correlation behind the analog is on price *levels*; weekly *returns* in the two periods correlate at about −0.07. The match is the shared uptrend, not a repeating pattern.
- The 1998 rally came with three Fed cuts; as of late Nov 2026 the Fed was expected to hike. That missing trigger is tracked explicitly.
- Daily-reset leverage changes the answer a lot: a 6.2× Micron move becomes 13.6× at 2× leverage, not ~38×, because of volatility decay.

## How it's built

| Part | Details |
|---|---|
| Page | One self-contained HTML file: inline CSS, SVG charts drawn in vanilla JavaScript, no libraries or build step needed to view |
| Data | Weekly and daily closes from Yahoo Finance's chart API; 1994–2001 indexes ^IXIC, ^NDX, ^GSPC, ^SOX and MU |
| Analysis | Python (NumPy): analog alignment and correlation, leverage simulation, OLS fit for the memory proxy |
| Hosting | GitHub Pages, served straight from `index.html` |
| QA | Headless Chromium (Playwright) screenshots at desktop and phone widths |

See [docs/methodology.md](docs/methodology.md) for assumptions, data choices and known limitations.

## Limitations

This is a single-analog curve fit, not a forecast. SOXX and SOXL now track the NYSE Semiconductor Index rather than the 1998-era SOX; Micron is the only memory company with 1998–99 data on the source; leveraged results depend heavily on the path taken. Nothing here is investment advice.

## Data note

Prices come from Yahoo Finance and appear only as derived, rounded weekly paths for research and illustration.

---

Built by James.
