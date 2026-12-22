![Banner](images/readme_banner_github.png)

# Agricultural Market Resilience in Germany

### A Comparative Analysis of Soft Wheat, Barley and Potato Markets

## 1 Project Overview

**Problem.**<br> Agricultural markets are exposed to external shocks that can disrupt supply chains, increase price volatility, and affect domestic production and trade. However, the effects of these shocks may differ across agricultural commodities, as markets vary in their vulnerability and capacity to adjust to changing conditions. Comparing soft wheat, barley, and potato markets in Germany can provide insights into these differences and their implications for market resilience.

**Goal.**<br> Analyze the economic mechanisms of selected agricultural commodities across three dimensions and throughout the pre-crisis, crisis, and post-crisis phases to answer the following research questions.

1. Availability and Supply Balance. How do domestic production, imports, exports, stocks, and domestic use change?
2. Price Stability. How do the three agricultural markets differ in their vulnerability to external shocks and their capacity to adapt?
3. Adjustment and Recovery. How do supply balances and prices evolve during and after crises, and how quickly do they return toward pre-crisis conditions?

**Approach.**<br> Data collection and preparation, exploratory analysis, and visualisation of market and price dynamics, as well as international trade dependencies, to investigate shock magnitude, response timing, shock duration, and recovery patterns.

## 2 Conceptual Framework: Agricultural Market Risks

Agricultural market resilience is influenced by several interconnected risk categories. The following framework provides the conceptual basis for the analysis.

| Risk category | Description |
|---|---|
| Production risks | Weather extremes, droughts, floods, plant diseases, and fluctuations in agricultural yields. |
| Market and price risks | Price volatility, changing demand, market imbalances, and uncertainty in commodity markets. |
| Input cost risks | Changes in the costs of energy, fertilizers, fuel, seeds, and other agricultural inputs. |
| Trade and supply chain risks | Trade restrictions, transport disruptions, logistical bottlenecks, and dependence on international suppliers. |
| Financial risks | Interest rate changes, liquidity constraints, debt exposure, and limited access to financing. |
| Policy and institutional risks | Changes in agricultural policy, subsidies, regulations, and trade agreements. |
| Geopolitical and systemic risks | Wars, international conflicts, economic crises, and other disruptions affecting interconnected markets. |

This classification is an analytical synthesis based on established research and institutional publications. It is not intended to represent an official risk taxonomy issued by a single institution.

Relevant conceptual references include publications by the OECD and the Food and Agriculture Organization of the United Nations (FAO).

## 3 Historical Context: Selected Events Affecting Agricultural Markets

The following events provide historical context for the analysis. They illustrate different types of shocks that may influence agricultural production, prices, trade, and input costs.

| Period | Event | Potential relevance to agricultural markets |
|---|---|---|
| 1990 | German reunification | Structural changes in agricultural production, markets, and institutions in Germany. |
| 1992 | Reform of the Common Agricultural Policy (CAP) | Changes in European agricultural support mechanisms and market regulation. |
| 1994–1996 | Tight cereal markets | International supply and demand developments affecting grain markets and prices. |
| 2003 | European drought | Adverse weather conditions affecting agricultural production and yields. |
| 2007–2008 | Global food price crisis | Strong international food price movements and increased market uncertainty. |
| 2018–2019 | Drought in Central and Northern Europe | Weather-related production losses and pressure on agricultural supply. |
| 2020–2021 | COVID-19 pandemic | Disruptions to supply chains, logistics, labour availability, and international trade. |
| 2021–2022 | Energy and fertilizer price increases | Higher agricultural production costs and increased pressure on farm profitability. |
| 2022 onward | Russia's full-scale invasion of Ukraine | Disruptions and uncertainty in international grain, energy, and fertilizer markets. |
| 2022–2024 | High inflation and elevated input costs | Increased production costs and pressure on agricultural value chains. |
| 2023–2024 | Disruptions to shipping routes in the Red Sea region | Longer transport routes, higher shipping costs, and additional uncertainty in international supply chains. |

These events are included as contextual reference points. Their effects on individual commodities are not assumed to be identical and must be assessed using the relevant market data.

## 4 Data Sources

The analysis uses data from official statistical and institutional sources wherever possible.

The principal sources include:

| Institution / database | Data and information |
|---|---|
| Federal Ministry responsible for agriculture (BMEL) | Agricultural statistics, market information, and producer price data. |
| Federal Office for Agriculture and Food (BLE) | Agricultural market information and relevant sector statistics. |
| Federal Statistical Office (Destatis) | Harvest statistics, agricultural production, trade data, and price indices. |
| FAOSTAT | International agricultural production, trade, and price statistics. |
| OECD | Conceptual and methodological publications on agricultural risk management and resilience. |
| FAO | Publications on agricultural markets, food security, and agricultural risk. |

Data availability, definitions, and reporting periods vary between sources. Therefore, individual indicators are interpreted in the context of their respective statistical methodologies.

## 5 Data Preparation and Quality

The prepared dataset contains **1,646 records** across the three agricultural commodities:

| Commodity | Number of records |
|---|---:|
| Barley | 578 |
| Potatoes | 490 |
| Soft wheat | 578 |
| **Total** | **1,646** |

The dataset contains commodity-specific statistical positions. The number of available positions differs between commodities.

- Barley: 17 statistical positions per year.
- Soft wheat: 17 statistical positions per year.
- Potatoes: 14 statistical positions per year.

The following data preparation principles are applied:

- Retention of the original observations.
- No removal of records during the described preparation stage.
- No imputation of missing values.
- Consideration of commodity-specific statistical positions.
- Consistent preparation of data for subsequent analysis.

Missing values and differences in statistical coverage must be considered when interpreting the results. The absence of imputation does not imply that the dataset is free of missing observations.

## 6 Analytical Approach

The project follows a structured analytical workflow:

1. **Data collection** – retrieval of agricultural, market, price, and trade data from institutional sources.
2. **Data preparation** – organization, cleaning, and transformation of the collected datasets.
3. **Exploratory data analysis (EDA)** – examination of distributions, trends, relationships, and potential anomalies.
4. **Market analysis** – comparison of supply, price developments, and trade dependencies across commodities.
5. **Visualization** – presentation of relevant findings through charts and other analytical visualizations.
6. **Interpretation** – assessment of market developments in the context of selected historical and external shocks.

The objective is to identify differences in the way the three commodity markets respond to changing economic and environmental conditions.

## 7 Repository Structure

The repository is organized into separate directories for analysis, documentation, visualization, and source code.

```text
Agriculture_Crisis_Resilience/
│
├── analysis/          # Analytical notebooks and exploratory analysis
├── dashboard/         # Dashboard-related files
├── docs/              # Project documentation
├── images/            # Images used in the project and README
├── pipelines.py/      # Pipeline-related project files
├── src/               # Source code
│
├── .gitignore         # Git exclusion rules
├── .python-version    # Python version configuration
├── pyproject.toml     # Project metadata and dependencies
├── README.md          # Project documentation
├── Test.ipynb         # Test notebook
└── uv.lock            # Locked dependency versions
```

**Local directories not included in the Git repository:**

- `.venv/` – local Python virtual environment.
- `data/` – local data directory, excluded from version control.

These directories may exist on the local development machine but are not part of the tracked repository structure.

## 8 Technologies and Tools

The project uses the following tools and technologies:

- **Python** – data processing and analysis.
- **Pandas** – data manipulation and preparation.
- **NumPy** – numerical operations.
- **Matplotlib / Seaborn** – data visualization.
- **Jupyter Notebook** – exploratory analysis and documentation.
- **Git and GitHub** – version control and project hosting.
- **uv** – Python project and dependency management.

The exact dependencies and project configuration are maintained in `pyproject.toml` and `uv.lock`.

## 9 Project Status

The repository contains the project documentation, analytical notebooks, source code, and supporting materials.

The analysis is intended to provide a comparative assessment of soft wheat, barley, and potato markets in Germany.

Further development may include:

- Additional statistical analysis of price volatility.
- More detailed examination of international trade dependencies.
- Comparative analysis of market responses to selected external shocks.
- Further development of interactive visualizations and dashboard components.

Results and conclusions should be interpreted in relation to the data coverage, definitions, and limitations of the underlying sources.

## 10 Author

**Agricultural and Food Economist**

This project combines agricultural economics, data analysis, and applied research to examine the resilience of agricultural commodity markets in Germany.
