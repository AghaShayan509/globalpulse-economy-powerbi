# Global Economy & Development
Native Power BI portfolio project • World Bank WDI • 217 economies • 2010–2024 • eight indicators

![Approved overview design concept](Documentation/Previews/01-Overview-DESIGN-PREVIEW.png)

The image is a **design preview using actual World Bank data**, not a Power BI runtime screenshot. The PBIP is editable and uses native report pages, visual selections and DAX-driven SVG cards.

## Desktop and phone previews

| Countries | Development |
| --- | --- |
| ![Countries](Documentation/Previews/02-Countries-DESIGN-PREVIEW.png) | ![Development](Documentation/Previews/03-Development-DESIGN-PREVIEW.png) |

[Native mobile layout design preview](Documentation/Previews/05-Phone-DESIGN-PREVIEW.png) · [Data model page design preview](Documentation/Previews/04-Data-Model-DESIGN-PREVIEW.png)

## Report pages
- Overview: GDP with dynamic historical sparkline and prior-year change, regional metric switch, dual development rings, coverage, macro momentum and country comparison.
- Countries: selected country with GDP, growth, per-capita benchmark, development profile and country comparisons. Right-click a country on the Overview table to drill through; a Back button returns to the previous view.
- Development: global and selected country internet adoption, labour market and development comparisons.
- Data model: fact/dimension model and selector architecture.

## Interactive design
Select snapshot year for point-in-time metrics. Regional metric switch supports GDP, population, annual real GDP growth and CPI inflation. Standard native visual tooltips provide additional real indicator values. Country selector defaults to Germany if none is chosen. Drillthrough context overrides the country-selector default when a country is passed. Historical trends keep the full 2010–2024 axis; the GDP sparkline ends at selected year. Native phone layouts are included on all pages.

## Data model
![Semantic model diagram](Documentation/Previews/Data-Model-Diagram.png)

The WDI fact table contains one observation row per economy or aggregate/year. Economy and Year dimensions provide many-to-one relationships; disconnected year, country, region and metric selectors control measures. World and region aggregates are official World Bank published rows; overlapping aggregates are not summed. Source nulls are retained without imputation.

## Data and license
The World Bank: World Development Indicators ([WDI](https://datatopics.worldbank.org/world-development-indicators/)). API last updated 16 December 2026; snapshot retrieved 23 December 2026. Data use subject to [World Bank dataset terms](https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets); see [data attribution and metric dictionary](Documentation/README.md). Direct official data was used rather than an older Kaggle copy of the collection.

[Source rows](Documentation/WDI_observations.csv) · [Economy metadata](Documentation/WDI_economies.csv) · [Audit](Documentation/audit.json)

## Open
Download the full repository. Keep the Report and SemanticModel directories together. Open GlobalEconomy.pbip in current Power BI Desktop for Windows, then Refresh. No absolute data source paths or credentials. Verify interactive drillthrough, gradient image rendering and phone layouts in your Power BI installation; schema validation cannot substitute for a live render.

## Verification
Microsoft report-authoring CLI: **0 errors and 0 warnings**. Independently checked 56 desktop visual bounds and field references, 51 native mobile placements, model relationships, static SVG syntax and source values. [Validation](Documentation/validation.json) · [V2 audit](Documentation/V2-audit.json). The PBIP has not been rendered in Desktop or Power BI Service in this environment, and live DAX evaluation and interactions still require Power BI runtime verification.

## Stack
Power BI Desktop • PBIP/PBIR • TMSL model • Power Query M • DAX • native visuals and SVG cards • official public data.
