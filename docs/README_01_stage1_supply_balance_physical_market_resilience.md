# Agricultural Market Resilience in Germany
### A Comparative Analysis of Soft Wheat, Barley and Potato Markets

> **Status:** Stage 1 (supply balance and physical market resilience) is complete. Stage 2 (price stability) is in preparation.

This repository contains a Jupyter notebook for a descriptive, event-based analysis of German agricultural supply-balance indicators around historical crises. *Resilience* is used as an adapted analytical concept (resistance and recovery); the notebook does not apply an established, validated agricultural-market resilience measure and does not estimate causal crisis effects.

## Problem
Agricultural markets in Germany have been exposed to droughts, price spikes, input-cost shocks, trade disruptions and geopolitical events since 1990. How these shocks affected supply, and how quickly markets returned to their earlier state, differs by product and is rarely compared systematically.

## Goal
To describe, for soft wheat, barley and potatoes, how availability, supply, trade and (in Part 2) prices behaved before, during and after a set of documented crises, and whether these deviations exceed ordinary year-to-year fluctuation.

## Approach
Event study on annual BLE supply balances (agricultural year, 1 July to 30 June, labelled by its first calendar year; 34 years, 1991–2024; 3 products; 102 product-years).

**Three dimensions**

| Dimension | Content | Status |
|---|---|---|
| 1. Availability and supply balance | Production, imports, exports, domestic use, self-sufficiency | Done (Part 1) |
| 2. Price stability | Price levels, volatility, transmission | Not yet (Part 2) |
| 3. Adjustment and recovery | Return to pre-crisis level, via quantities | Done for quantities; prices follow in Part 2 |

**Phases:** pre-crisis (3 years), crisis (2 years), post-crisis staggered into short (+1 to +2), medium (+3 to +5) and long term (+6 to +10 years after the last crisis year).

**Risk categories:** production; market and price; input cost; trade and supply chain; financial; policy and institutional; geopolitical and systemic.

**Events:** 12 events (EV01–EV12) from 1990 to 2026. Events beginning in the same agricultural year (EV08–EV10) are treated as one independent episode in all counts and averages.

**Indicators (7):** usable production, domestic use (standardised), self-sufficiency rate, imports, exports, import share, export share. Net exports and an implied residual (production − domestic use − net exports) are used in the channel analysis.

**Methods (Modules A–J):** placebo tests against ordinary years (A, H); mean vs trend reference (B, I, J); dating sensitivity for droughts (C); adjustment channels (D); independent-episode correction (E); staggered recovery phases (F); risk categories, reported only with at least two independent episodes (G); sensitivity to trend window and corridor (J).

## Event-year conventions and overlapping events
Two event-year conventions are kept side by side rather than treated as interchangeable:
- **Chronology mapping:** the BLE agricultural year containing the event's start month (Steps 9–12, Modules A–E and G; droughts also get a harvest-aligned check in Module C).
- **Phase design:** the first agricultural year in which the shock acts on the balance (Module F).

The 2021/22 events EV08, EV09 and EV10 share one agricultural year and identical balance observations. Module E counts them as one episode; the older cross-event averages in Step 11.2 count them separately, and the episode-corrected results take precedence. An event can be part of the chronology without being eligible for a calculation (outside the data period or without a complete reference or follow-up window).

## Data
| Source | Use |
|---|---|
| BLE open data supply balances, 1991–2025 (tables: *Versorgungsbilanz Getreide, Versorgungsbilanz Kartoffeln*), last access: 25.10.2026 | Dimension 1 and 3 |
| BMELH open data supply balances, 2011-2025 (tables: *Versorgungsbilanz für Getreide insgesamt und verschiedene Getreidearten, Versorgungsbilanz Kartoffeln*), last access: 25.10.2026

Data quality: 17 balance positions per year for barley and wheat (578 records), 14 for potatoes (490 records).

## Key findings (Part 1)
The analysis is descriptive and does not identify causal effects.

1. **Three-year mean deviations are mostly not distinguishable from ordinary fluctuation.** Supply indicators: 5 of 54 tests (mean reference) and 6 of 45 (trend) unusual at p < 0.10, against 5.4 and 4.5 expected by chance. Trade indicators: 7 of 72 and 3 of 60, against 7.2 and 6.0.
2. **Single-year drops in supply are more visible.** 13 of 63 tests are unusual (6.3 expected). In both droughts usable production of soft wheat falls by 11 % and 23 % (p = 0.07), of potatoes by 18 % and 13 % (p = 0.07 and 0.14), of barley by 19 % and 15 % (p = 0.21). For trade indicators 11 of 84 (8.4 expected), not clearly above chance.
3. **Direction depends on the reference model.** Sign flips between mean and trend reference: 20 % (barley), 20 % (potatoes), 27 % (soft wheat) for supply indicators; 10 %, 15 % and 5 % for trade indicators.
4. **Dating matters.** For droughts the deepest drop falls in t0 under harvest-aligned dating and in t1 under start-month dating.
5. **Markets adjusted through different channels.** Barley mainly through production and domestic use; potatoes through domestic use and exports; soft wheat through net exports (−5.9 % of pre-event domestic use).
6. **Counting overlapping events once matters.** For barley, the average export deviation is +15.3 % naive and +5.2 % per independent episode.
7. **Recovery depends on the benchmark.** Share of indicators within ±5 % of the pre-crisis level after crises: 30 / 19 / 9.5 % (short / medium / long); in ordinary periods 27 / 29 / 11 %. With an 8-year trend: 29 / 14 / 5 % vs 23 / 18 / 8 %. Across six benchmark variants the sign differs; medium and long-term results rest on one crisis (2007/08). No general statement on faster or slower recovery is supported.
8. **Categories:** only two categories have two independent episodes; no category differences are reported.

## Limitations
- 34 annual observations, overlapping crises, short follow-up for recent events.
- No stock levels: the implied residual is consistent with stock changes in cereals but is not a reported stock.
- Trade is analysed as quantities; partner countries are not included (different commodity groups in Destatis foreign trade).
- 126 tests (about 12 to 13 chance findings expected); indicators are not independent (shares derive from the same quantities); percentages of small bases can be large.
- Steps 9 to 12 of the notebook cover the three supply indicators only; Modules A to J use all seven indicators.
- Stock levels are not part of the processed data file.
- Stage boundaries (2/5/10 years) are a convention. Linear trends are a simple reference model.

## Repository structure
*[adapt to actual structure]*
```
data/processed/    processed BLE file
notebooks/         01_stage1_supply_balance_physical_market_resilience.ipynb
outputs/           figures and tables
README.md
```

## How to run
Requires Python 3 with pandas, numpy, matplotlib, scipy, openpyxl and jupyter (`python -m pip install pandas numpy matplotlib scipy openpyxl jupyter`). The notebook expects `ble_supply_balance_final_1991-2025.xlsx`. Step 2 searches the working directory, `data/` and `data/processed/`, up to three parent folders and their subfolders; alternatively set `MANUAL_PATH` in Step 2. Run all cells from top to bottom. The notebook prints a reproduction check (reference run) and a consistency check; both should report PASSED. If data or specifications change, rerun and compare the narrative in Section 14.1 with the printed numbers.

## Reproducibility and transparency
Keep the original data source and version, record the access date, document changes to event dates or operationalisation, and report the event-year convention and reference period used. Placebo windows are few and may overlap, so comparisons with ordinary periods are indicative rather than formal inference. This README describes the notebook's design and limitations; it does not independently verify the BLE workbook or the historical event references.

## References
- Martin, R. (2012). Regional economic resilience, hysteresis and recessionary shocks. *Journal of Economic Geography*, 12(1), 1–32. https://doi.org/10.1093/jeg/lbr019
- Martin, R., & Sunley, P. (2015). On the notion of regional economic resilience: conceptualization and explanation. *Journal of Economic Geography*, 15(1), 1–42. https://doi.org/10.1093/jeg/lbu015

The distinction between resistance and recovery is adapted from this literature; the operationalisation is the author's own.

## Author
*[name]*
