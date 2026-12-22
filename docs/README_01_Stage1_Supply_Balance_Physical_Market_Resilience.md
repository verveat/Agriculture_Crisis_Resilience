# Agricultural Market Resilience in Germany
## Comparative analysis of soft wheat, barley and potatoes

### Stage 1 – Supply Balance & Physical Market Resilience

This repository contains a Jupyter notebook for a descriptive, event-based analysis of German agricultural supply-balance indicators around historical crises. It examines soft wheat, barley and potatoes using annual supply-balance data from the German Federal Office for Agriculture and Food (Bundesanstalt für Landwirtschaft und Ernährung, BLE).

The notebook explores crisis-related deviations, adjustment channels and post-event developments. The term *resilience* is used as an adapted analytical concept; the notebook does not apply an established, validated agricultural-market resilience measure and does not estimate causal crisis effects.

## Research scope

- **Products:** soft wheat, barley and potatoes
- **Data period:** agricultural years 1991/92–2024/25 (34 annual observations per series, subject to availability)
- **Temporal unit:** BLE agricultural year, running from 1 July to 30 June
- **Historical chronology:** twelve events (EV01–EV12), documented separately from empirical eligibility
- **Main empirical reference:** mean of the three agricultural years preceding an event
- **Sensitivity reference:** five-year pre-event mean where a complete period is available
- **Main event trajectory:** event year through up to ten subsequent agricultural years

The historical event chronology and empirical market observations are kept separate. An event may be included in the chronology without being eligible for a particular empirical calculation because it falls outside the data period or lacks a complete reference/follow-up window.

## Indicators

### Core supply indicators (Steps 9–12)
- **Usable production** (`Verwendbare_Erzeugung`)
- **Standardised domestic use** (`Inlandsverwendung_standardisiert`)
- **Self-sufficiency rate** (`Selbstversorgungsgrad_in_%`)

### Trade indicators (Modules A–J)
- Imports (`Einfuhr`)
- Exports (`Ausfuhr`)
- Import share (`Importquote_in_%`)
- Export share (`Exportquote_in_%`)

The economic interpretation is indicator-specific. For example, domestic use or a self-sufficiency rate moving up or down is not automatically a positive or negative market outcome.

## Notebook structure

The notebook is organised into the following analytical blocks:

1. **Setup and data inspection (Steps 1–7):** imports Python libraries, loads the BLE workbook, checks the data structure, products, years and missingness, and prepares the analysis dataset.
2. **Historical crisis chronology (Step 8):** defines twelve events, their date conventions, source notes, operationalisation and risk categories/event roles. The notebook includes validation checks and documents unresolved source gaps.
3. **Event trajectories (Step 9):** maps event start months to BLE agricultural years and calculates indicator trajectories relative to a three-year pre-crisis mean, subject to data-coverage rules.
4. **Visualisation and resilience metrics (Step 10):** plots annual deviations and calculates descriptive metrics such as deepest deviation, timing, recovery duration, cumulative and mean deviations. Recovery is operationalised using a ±5% corridor and consecutive-year requirements as specified in the notebook.
5. **Consolidation and standardised comparison (Step 11):** combines chronology and empirical results and compares event-year to t+2 developments using a common three-year window where data permit.
6. **Statistical diagnostics and robustness checks (Step 12):** descriptive statistics, linear trends, autocorrelation diagnostics, outlier/structural-break screening and comparison of three- and five-year pre-event reference periods.
7. **Additional analyses (Modules A–J, Section 13):**
   - A: compare crisis deviations with ordinary-period fluctuations (placebo benchmark)
   - B: compare pre-event-mean and trend-adjusted deviations
   - C: test alternative event-year mapping for harvest-driven droughts
   - D: examine adjustment through production, domestic use, trade and an implied residual
   - E: treat overlapping events as one independent episode in cross-event averages/counts
   - F: compare pre-crisis, crisis and staggered post-crisis phases, including trade indicators
   - G: compare results by risk category, subject to the number of independent episodes
   - H: placebo checks for deepest annual drops and the recovery corridor
   - I: assess recovery relative to a pre-crisis linear trend
   - J: test sensitivity to trend-fitting window and recovery-corridor definition
8. **Key findings and limitations (Section 14):** presents selected results, interprets them cautiously, states what the analysis can and cannot establish, and outlines a possible future price-data dimension.

## Event-year conventions and overlapping events

The notebook retains two event-year conventions rather than silently treating them as interchangeable:

- **Chronology mapping:** assigns the BLE agricultural year containing the event’s recorded start month. Used in Steps 9–12 and Modules A–E and G; droughts also receive a harvest-aligned sensitivity check in Module C.
- **Phase design:** assigns the first agricultural year in which the shock is considered to act on the balance. Used in Module F and documented alongside the chronology mapping.

The 2021/22 events EV08, EV09 and EV10 share the same chronology-mapped agricultural year and identical balance observations. Module E collapses them into one episode for counts and averages across events. Earlier cross-event summaries in Step 11.2 count them separately; the notebook explicitly flags this distinction and the episode-corrected analysis takes precedence for those averages.

## Methods and interpretation

The primary approach is descriptive event-window analysis:

1. Establish an event date independently of the observed agricultural indicators.
2. Map the event to the BLE agricultural-year convention.
3. Calculate a pre-event reference from the preceding three years (or five years for sensitivity analysis).
4. Express annual observations as deviations from that reference.
5. Examine the event and post-event trajectory, with coverage and exclusion rules documented in the notebook.
6. Compare event deviations with ordinary periods and alternative reference models in the additional modules.

The notebook also uses a linear trend fitted to pre-event years as an alternative reference, tests drought event-year mapping, examines supply/trade adjustment channels, and compares recovery classifications under alternative trend windows and corridor widths.

**Interpretive caution:** the analyses are not causal identification strategies. Annual data do not establish exact within-year response timing. Crisis events overlap with one another and with wider structural changes; recent events have limited post-event follow-up. Placebo windows are few and may overlap, so their empirical comparisons are indicative rather than formal inference. A return to a ±5% corridor around the old mean is not necessarily a meaningful recovery benchmark when a series has a long-term trend or ordinary variability wider than that corridor.

The adjustment-channel residual is an implied accounting residual and may be consistent with stock changes in cereal balances; it is **not a reported stock level or an exact stock-change measure**. The notebook does not identify trade partner countries. Imports and exports are analysed as quantities.

Until price data are added, the notebook recommends describing the results as **“adjustment of the supply balance”** rather than making an unqualified claim about overall market resilience. Quantity data alone cannot capture price-based adjustment, within-year timing, or welfare and market outcomes.

## Results of the completed reference run

The completed notebook run reports the following results in Section 14.1:

- **Crisis deviations vs. ordinary fluctuation (Module A):** under the mean reference, 12 of 126 episode-level comparisons have p < 0.10 (about 12.6 expected by chance); under the trend reference, 9 of 105 do (about 10.5 expected). For trade indicators alone, the corresponding counts are 7 of 72 and 3 of 60.
- **Trade resistance benchmark (Module H):** 11 of 84 trade-indicator tests are unusual at p < 0.10, compared with about 8.4 expected by chance.
- **Reference sensitivity (Module B):** the direction of trade-indicator deviations changes between mean and trend references in 10 % of barley, 15 % of potato and 5 % of soft-wheat comparisons.
- **Recovery benchmark sensitivity (Module J):** conclusions differ across trend windows and corridor definitions. In the medium term, five of six variants show a lower share inside the corridor after crises (−19.0 to −3.6 percentage points), while one shows a small positive difference (+2.4 points).

These are descriptive results from this notebook run, not causal estimates. Section 14.1 contains the detailed interpretation and the remaining product- and indicator-specific findings. If the underlying BLE data or analytical specifications change, rerun the notebook and review the narrative against the new outputs.

## Data requirements

The notebook expects the following Excel file:

`ble_supply_balance_final_1991-2025.xlsx`

The data-loading cell searches the current working directory, its `data/` and `data/processed/` subfolders, up to three parent directories, and then subfolders beneath the notebook’s working directory. Alternatively, set `MANUAL_PATH` in Step 2 to the file’s full path.

The expected dataset contains BLE supply-balance records for the three products and the variables used in the notebook, including year/product identifiers, the three core indicators, imports, exports and trade shares. Step 2–7 inspect and validate the available structure. The raw workbook is not embedded in this notebook and must be obtained and stored separately.

**Data source to document:** Federal Office for Agriculture and Food (BLE), supply balances for soft wheat, barley and potatoes, agricultural years 1991/92–2024/25. The notebook’s reference section notes that the exact table name and access date should be added.

## Software and execution

The notebook uses Python and the following libraries in its code:

- `pandas`
- `numpy`
- `matplotlib`
- `scipy` (statistical diagnostics and tests)

A typical environment can be prepared with:

```bash
python -m pip install pandas numpy matplotlib scipy openpyxl jupyter
```

Run the notebook in Jupyter Notebook or JupyterLab. Place the required Excel file in a location found by Step 2 or update `MANUAL_PATH`. Execute cells in order from top to bottom, since later sections rely on dataframes and results created earlier (including `df`, `analysis_df`, `crisis_df` and the trajectory/module outputs).

The notebook includes validation, coverage summaries and diagnostic outputs. Re-run the result-printing cells after changing the data or specifications; the narrative key findings in Section 14.1 identify themselves as reference-run text and may need updating if newly printed values differ.

## Limitations

- Only 34 annual observations are available across the stated period.
- The analysis is descriptive and cannot establish that a crisis caused a deviation.
- Multiple crises overlap, and events sharing an agricultural year require episode-level handling.
- Some event dates and source documentation are preliminary or have documented gaps; consult the chronology and its source-gap notes.
- Recent crises have short follow-up periods; unavailable medium- or long-term recovery is not evidence that recovery did not occur.
- Annual BLE balance data cannot reveal exact monthly timing or price dynamics.
- Linear trend extrapolation and recovery corridors are analytical choices, not established universal criteria.
- Risk-category comparisons are limited by the small number of independent episodes in several categories.
- The resilience concept is adapted from regional economics to agricultural supply balances and should not be presented as a validated sector-specific method.

## References

- Martin, R. (2012). Regional economic resilience, hysteresis and recessionary shocks. *Journal of Economic Geography*, 12(1), 1–32. https://doi.org/10.1093/jeg/lbr019
- Martin, R. and Sunley, P. (2015). On the notion of regional economic resilience: conceptualization and explanation. *Journal of Economic Geography*, 15(1), 1–42. https://doi.org/10.1093/jeg/lbu015
- Data: Federal Office for Agriculture and Food (BLE), supply balances for soft wheat, barley and potatoes, agricultural years 1991/92–2024/25. Add the exact table name and date of access before publication.

## Reproducibility and scientific transparency

For reproducible use, retain the original data source and version, record the data-access date, document any changes to event dates or operationalisation, and execute the notebook from beginning to end. Report both the chosen event-year convention and the reference-period specification. Distinguish results based on individual listed events from results based on independent episodes, and state when follow-up is insufficient.

This README describes the notebook’s stated design and limitations; it does not independently verify the BLE source workbook or the historical event references.
