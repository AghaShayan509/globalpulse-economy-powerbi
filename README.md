# Global Pulse | Global Economy & Development

**Power BI portfolio project • World Bank WDI • 217 economies • 2010–2024 • Eight indicators**

Global Pulse presents economic output, inflation, real GDP growth, country comparisons and development indicators in a dark navy/cyan dashboard. Its data comes directly from the official World Bank API rather than a synthetic dataset. The report consists of four editable native Power BI pages with phone-specific layouts.

## Dashboard preview

The images below are **design previews computed from the actual source values**, not Power BI Desktop or Service captures. Open the PBIP project and refresh the semantic model to explore the live native visuals.

![World dashboard](Documentation/Previews/01-World-dashboard-DESIGN-PREVIEW.png)

| Country explorer | Development signals |
| --- | --- |
| ![Country explorer](Documentation/Previews/02-Country-explorer-DESIGN-PREVIEW.png) | ![Development signals](Documentation/Previews/03-Development-DESIGN-PREVIEW.png) |

## What's included
- **World dashboard:** official world GDP, population, real GDP growth, CPI inflation, historical trends, official regional GDP comparison and reporting coverage.
- **Country explorer:** choose an economy, review its GDP, GDP per capita, real growth and inflation; compare economies in the snapshot table.
- **Development signals:** internet usage, life expectancy, unemployment and regional comparisons.
- **Data model:** native fact/dimension relationships, disconnected selectors for snapshot year and economy, metric notes.
- **Mobile:** dedicated PBIR phone visual placements; all four pages have native mobile.json layouts.

[Phone layout preview](Documentation/Previews/05-phone-DESIGN-PREVIEW.png) · [Data model page](Documentation/Previews/04-Data-model-DESIGN-PREVIEW.png)

## Data model

![Data model and selector architecture](Documentation/Previews/Data-Model-Diagram.png)

The fact table has exactly one row per economy or official aggregate and year. The Economy dimension and Year dimension provide one-to-many relationships. The snapshot-year selector is disconnected so historical charts do not collapse to a single year. World and regional statistics use official WDI aggregates, not sums of overlapping data. Missing source observations remain null.

## Source and data quality

The World Bank: World Development Indicators ([WDI](https://datatopics.worldbank.org/world-development-indicators/)). API release last updated 16 December 2026; snapshot retrieved 23 December 2026. Data use subject to the [World Bank dataset terms](https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets); see [data attribution and metric dictionary](Documentation/README.md). Kaggle's World Bank WDI collection was considered, but direct upstream data provided the current official values.

At the 2024 snapshot, world nominal GDP is approximately **USD 111.93 trillion**, population **8.14 billion**, annual real GDP growth **3.0%**, and CPI inflation **3.1%**. GDP was available for 200 of the 217 nonaggregate economies (92%). These are published observations, not estimates created for the portfolio.

[Source rows](Documentation/WDI_observations.csv) · [Economy metadata](Documentation/WDI_economies.csv) · [Audit](Documentation/audit.json)

## Open the project

1. Download or clone the full repository. Keep the Report and SemanticModel directories together.
2. Open **GlobalPulse.pbip** using an up-to-date Power BI Desktop for Windows.
3. Refresh the semantic model. The Power Query source data are embedded; no local absolute path or credentials are required.
4. Select a year and economy, and use report navigation or View → Mobile layout to inspect the phone version.

Report-authoring CLI validation returned **0 errors and 1 schema retrieval warning** (the top-level PBIP schema endpoint was unreachable); this is not a DAX engine/rendering test. See [validation](Documentation/validation.json). Desktop and phone runtime rendering require verification in Power BI. No third-party custom visuals.

## Technical stack

Power BI Desktop • PBIP / PBIR • TMSL semantic model • Power Query M • DAX • native charts and SVG image cards • CSV source snapshot • World Bank API
