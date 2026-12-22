![Banner](images/readme_banner_github.png)


# Agricultural Market Resilience in Germany

*A Comparative Analysis of Soft Wheat, Barley and Potato Markets*

# Project Overview

**Problem.**<br> Agricultural markets are exposed to external shocks that can disrupt supply chains, increase price volatility, and affect domestic production and trade. However, the effects of these shocks may differ across agricultural commodities, as markets vary in their vulnerability and capacity to adjust to changing conditions. Comparing soft wheat, barley, and potato markets in Germany can provide insights into these differences and their implications for market resilience.

**Goal.**<br> Analyze the economic mechanisms of selected agricultural commodities across three dimensions and throughout the pre-crisis, crisis, and post-crisis phases to answer the following research questions.

1. Availability and Supply Balance. How do domestic production, imports, exports, stocks, and domestic use change?
2. Price Stability. How do the three agricultural markets differ in their vulnerability to external shocks and their capacity to adapt?
3. Adjustment and Recovery. How do supply balances and prices evolve during and after crises, and how quickly do they return toward pre-crisis conditions?

**Approach.**<br> Data collection and preparation, exploratory analysis, and visualisation of market and price dynamics, as well as international trade dependencies, to investigate shock magnitude, response timing, shock duration, and recovery patterns.


## Conceptual Framework: Risk Categories and Transmission Mechanisms

There is no single universally applicable classification of all crises affecting agricultural markets. This overview draws on established institutional frameworks, particularly the OECD's agricultural risk management framework and the FAO's work on agricultural supply chains. The categories below provide a structured synthesis rather than a verbatim reproduction of one official taxonomy.

| **Risk Category**                   | **Examples of Risk Drivers**                                          | **Potential Transmission Mechanisms**                                     |
| ----------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **Production Risks**                | Droughts, heatwaves, floods, pests and diseases                       | Crop yields, production volumes and domestic supply                       |
| **Market and Price Risks**          | Shifts in supply and demand, global commodity price shocks and market disruptions              | Transmission of international price changes to domestic producer prices, changes in farm revenues and production incentives                     |
| **Input Cost Risks**                | Energy, fertiliser, fuel and other input price increases              | Production costs, input use and production decisions                      |
| **Trade and Supply Chain Risks**    | Export restrictions, transport disruptions and logistical bottlenecks | Import availability, trade flows, delivery times and transport costs      |
| **Financial Risks**                 | Interest rate changes, credit constraints and liquidity shortages     | Financing costs, investment and farm liquidity                            |
| **Policy and Institutional Risks**  | Changes in agricultural, trade or environmental policies              | Market incentives, trade conditions and production decisions              |
| **Geopolitical and Systemic Risks** | Armed conflicts, pandemics and major cross-border economic disruptions     | Disruptions to energy and input supplies and prices; labour shortages, interruptions to international trade, shifts in aggregate demand |

*Sources: OECD (2020), [Strengthening Agricultural Resilience in the Face of Multiple Risks](https://doi.org/10.1787/2250453e-en); FAO, [Guidelines to Increase the Resilience of Agricultural Supply Chains](https://www.fao.org/markets-and-trade/areas-of-work/emerging-trends-challenges-and-opportunities/guidelines-to-increase-the-resilience-of-agricultural-supply-chains/); [FAO – Agricultural Commodity Markets](https://www.fao.org/publications/fao-flagship-publications/the-state-of-agricultural-commodity-markets/); [European Commission – Fertiliser Markets](https://agriculture.ec.europa.eu/data-and-analysis/markets/overviews/market-observatories/fertilisers_en); [UNCTAD – Review of Maritime Transport 2024](https://unctad.org/system/files/official-document/rmt2024_en.pdf).*

*Note: The categories represent an analytical synthesis of established institutional frameworks, not a universally standardised classification. Risk drivers and transmission mechanisms are illustrative and may overlap. Their relevance and effects on the German soft wheat, barley and potato markets are examined empirically in this project.*


## Historical Events and Potential Market Transmission (1990–2026)

For a detailed overview of historical events, risk categories, potential transmission mechanisms and methodological considerations, see [Historical Events and Potential Market Transmission](docs/historical_events.md).

## Data Sources

The project uses publicly available statistical data from official national and international institutions.

| Institution | Data Source | Coverage |
|---|---|---|
| BLE | [Agricultural Supply Balances](https://open-data.ble.de/dataset/versorgungsbilanz-getreide) · [Potatoes](https://open-data.ble.de/dataset/versorgungsbilanz-kartoffeln) | 1991–2025 |

*Note: Data availability and reporting periods vary by source and indicator. All sources are publicly accessible through the respective institutions.*


## Project Structure

```text
Portfolio_Project_Agriculture/
├── analysis/
├── dashboard/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── images/
├── reports/
├── src/
├── pipelines.py
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
└── uv.lock
```

### Directory and File Descriptions

| Directory / File | Description |
|---|---|
| `analysis/` | Jupyter notebooks and scripts for exploratory data analysis, statistical analysis, visualizations, and investigation of relationships between variables. |
| `dashboard/` | Files and resources for developing an interactive dashboard to present key metrics and analytical findings. |
| `data/` | Directory for downloaded source datasets and processed data used throughout the project, subject to data licensing and privacy restrictions. |
| `docs/` | Project documentation, including data sources, data processing steps, methodological decisions, metric definitions, and database structure. |
| `images/` | Images and visual resources used in the project documentation, README, and dashboard. |
| `reports/` | Analytical reports presenting key findings, visualizations, interpretations, limitations, and conclusions. |
| `src/` | Reusable Python modules and helper functions for data processing, metric calculation, validation, and other project functionality. |
| `pipelines.py` | Contains the implementation of data processing pipelines, including preprocessing steps and a `ColumnTransformer` example. |
| `.gitignore` | Specifies files and directories that Git should exclude from version control, such as virtual environments, temporary files, and local configuration files. |
| `.python-version` | Specifies the Python version used by the project (3.14). |
| `pyproject.toml` | Project configuration file defining package metadata, dependencies, and development tools. |
| `README.md` | Main project documentation, providing an overview of the project, its objectives, structure, progress, and key findings. |
| `uv.lock` | Lock file generated by `uv` to ensure reproducible dependency installation. |

### Project Workflow

The project follows a structured workflow from data collection to analysis and presentation:

1. **Data Collection:** Obtain and organize the relevant source datasets.
2. **Data Preparation:** Clean, transform, and validate the data.
3. **Metric Calculation:** Calculate and verify the key metrics used in the project.
4. **Database Integration:** Transfer the validated metrics into the final database.
5. **Data Analysis:** Investigate trends, patterns, and relationships between relevant variables.
6. **Data Visualization:** Present the findings through charts and, where appropriate, an interactive dashboard.
7. **Reporting:** Interpret the results, discuss limitations, and summarize the main conclusions.

The `docs/` directory documents the data, methods, and technical decisions, while `reports/` presents the analytical results and conclusions.


# Author

Agricultural and Food Economist. 



