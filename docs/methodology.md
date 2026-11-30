# Methodology

## Alignment
- **Calendar overlay (dashed green):** weekly Nasdaq closes from 3 Oct 1994 placed on 3 Oct 2022 (a 28-year shift) and rescaled so the two series start at the same level. This reproduces the original viral chart.
- **Replay (dotted green):** each index's 1998 closing low is placed on the 25 Nov 2026 close, and its weekly path afterwards is scaled by `anchor / 1998 low`. Nasdaq, NDX, S&P and SOX use the 8 Oct 1998 week; Micron and the memory proxy use their 31 Aug 1998 low.
- **Second analog (orange):** the 24 Dec 2018 closing low placed on 25 Nov 2026; Aug 2018 → Dec 2021 weekly path scaled by `anchor / 24 Dec 2018 close`.

## Fit statistics
- Correlation of log price levels, 2022-10 → 2026-11 vs the same weeks from 1994-10: 0.969.
- Correlation of weekly log returns over the same windows: −0.074.
- Weekly volatility ratio (2022–26 vs 1994–98): 1.15.

## Leverage simulation
Daily-reset products are simulated day by day: `v *= 1 + L × r_daily − cost/252`.
- SOXL: L = 3 on SOX, cost ≈ 0.95% fee + 10% financing on the borrowed 2× (≈5% rates in 1998–2000). SOXL's current net expense ratio is 0.75%; the difference is negligible over the window.
- RAM: L = 2 on the memory proxy, cost ≈ 6%/yr (fee + financing on the borrowed 1×).

## Memory proxy (DRAM)
DRAM holds Samsung, SK hynix and Micron at roughly a quarter each plus smaller memory and storage names. Samsung and SK hynix history on the data source starts in 2000. Regressing DRAM's weekly log returns (Apr–Nov 2026, 34 weeks) on Micron and SOX gives 0.742 (s.e. 0.087) and 0.311 (s.e. 0.148), R² 0.925. Micron alone: beta 0.90, R² 0.915. KOSPI improves the 2026 fit (R² 0.943) but its 1998 path is dominated by the Asian-crisis rebound, so it is excluded.

## Targets
Analog top = 25 Nov 2026 close × (index peak ÷ index 1998 low). "Half-strength" = half the log move (square root of the multiple). Leveraged half-strength values are rough.

## Known limitations
- One analog among many possible windows; the level correlation mostly reflects trend.
- SOXX/SOXL track the NYSE Semiconductor Index (since 2021), not the 1998 SOX.
- Weekly data understates intraweek extremes.
- The 2020 COVID crash on the orange path was an outside shock.
