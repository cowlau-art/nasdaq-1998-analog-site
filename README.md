# Nasdaq 1998 Analog

**Live site: https://cowlau-art.github.io/nasdaq-1998-analog-site/**

An interactive, single-page study of the popular "2026 looks like 1998" market analog. It rebuilds the overlay chart, replays the 1998 and 2018 recoveries forward from late 2026 for the Nasdaq and six ETFs, and tracks whether the conditions behind the 1998 rally are showing up.

![Main chart](screenshots/page-top.png)

## What it does

- **Rebuilds the analog chart** from daily Nasdaq Composite closes (1994–2001 against 2022–2026), aligned by calendar the way the original viral chart was.
- **Replays history in three ways:**
  - 1998 (green): the 8 Oct 1998 low, 10 Mar 2000 top and 2001 crash, starting from the 25 Nov 2026 close. A second tab lines up 1998's two lows with 20 Nov and 15 Dec 2026 instead.
  - 2018–21 (orange): the 24 Dec 2018 low placed on 25 Nov 2026, including the 2020 COVID crash.
  - 2018–19 (purple): the 19 Dec 2018 Fed hike placed on the 9 Dec 2026 decision.
- **Translates the replay to each fund** (QQQ, SPY, SOXX, SOXL, DRAM, RAM) using the matching 1998 index (Nasdaq-100, S&P 500, PHLX Semiconductor), with daily-reset leverage simulated day by day (3× and 2×, net of fees and financing). Multiplying the end result would be wrong.
- **Memory ETF proxy fitted from data:** DRAM did not exist in 1998, so its replay uses 0.74 × Micron + 0.31 × SOX, a weighting estimated by regressing DRAM's 2026 weekly returns (R² 0.93, 34 weeks).
- **Scenario scorecard:** eight conditions the replay needs (Fed direction, 10-year yield, oil and inflation, liquidity, AI earnings, AI financing, positioning, price), each marked On, Off, Mixed or Pending. All but price link to a source.
- **Fed path check:** a sourced log of Fed and Treasury steps since December 2025, scored against what the 1998 rally needed (an easing kick-off).
- **Chart tooling:** one zoom shared by every chart (presets, scroll, drag to pan, Shift-drag to select), crosshair tooltips with every fund's value for the hovered day and the 1998 date it maps to, peak and quarter-end labels, light and dark themes, and a phone layout.

## Findings

- The 0.97 correlation behind the analog is on price *levels*; weekly *returns* in the two periods correlate at about −0.07. The match is the shared uptrend, not a repeating pattern.
- The 1998 rally came with three Fed cuts; in December 2026 the Fed hiked, to 4.00–4.25%. That trigger is missing so far.
- Daily-reset leverage changes the answer a lot: a 6.2× Micron move becomes 13.6× at 2× leverage, not ~38×, because of volatility decay.

## How it's built

| Part | Details |
|---|---|
| Page | One HTML file: inline CSS, SVG charts drawn in plain JavaScript, no libraries and no build step. The typeface loads from Google Fonts |
| Data | Daily closes from Yahoo Finance's chart API; 1994–2001 indexes ^IXIC, ^NDX, ^GSPC, ^SOX and MU. The rounded series are embedded in `index.html` |
| Analysis | Python (NumPy): analog alignment and correlation, leverage simulation, OLS fit for the memory proxy. The scripts and the Micron series are not in this repo, so the memory-proxy fit cannot be re-run from it |
| Hosting | GitHub Pages, served straight from `index.html` |

See [docs/methodology.md](docs/methodology.md) for assumptions, data choices and known limitations.

## Limitations

This is a curve fit to one or two past episodes, not a forecast. SOXX and SOXL now track the NYSE Semiconductor Index rather than the 1998-era SOX; Micron is the only memory company with 1998–99 data on the source; leveraged results depend heavily on the path taken. Nothing here is investment advice.

## Data note

Prices come from Yahoo Finance and appear only as rounded daily series for research and illustration.

---

Built by James.
