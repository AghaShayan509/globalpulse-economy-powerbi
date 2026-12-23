# Global Economy & Development

Four-page native Power BI portfolio project. Open GlobalEconomy.pbip in current Power BI Desktop, extract the complete project first, then Refresh. No HTML clone or third-party visual. Native line/bar charts, tables, slicers, and page navigation; SVG measures are shown inside native image cards. Data embedded as portable Power Query snapshot, no local file path.

## Source and attribution
The World Bank: World Development Indicators: World Bank and OECD national accounts, population sources, IMF/World Bank CPI, ILO estimates, ITU internet data, and UN demographic sources. Snapshot retrieved 2026-12-23; indicators and exact API URLs in audit.json. The official upstream source was preferred over the older Kaggle copy of the same WDI collection (https://www.kaggle.com/theworldbank/world-development-indicators). WDI terms and dataset attribution apply: https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets and https://datatopics.worldbank.org/world-development-indicators/. CC BY 4.0 unless indicator-specific terms apply. No endorsement implied.

## Metric dictionary
GDP: NY.GDP.MKTP.CD, nominal current USD. Population: SP.POP.TOTL, people. CPI inflation: FP.CPI.TOTL.ZG, annual %. Real GDP growth: NY.GDP.MKTP.KD.ZG, annual %. GDP per capita: NY.GDP.PCAP.CD, current USD per person. Unemployment: SL.UEM.TOTL.ZS, modeled ILO %, Internet use: IT.NET.USER.ZS, % of population, Life expectancy: SP.DYN.LE00.IN, total years at birth.
All indicators annual 2010–2024; 2024 default as-of year. Missing values are not imputed. World KPI values are WLD official aggregates; regional chart uses WDI aggregate observations, not summed country values. Note that WDI group classifications may change: region aggregates can overlap under changing classifications, so they are not summed or shown as shares. Country explorer uses selected economy (Germany if none selected). Country comparisons remain country rows in selected snapshot year, not an aggregate.

## Model / verification
WDI fact at economy/year grain related many-to-one to Economy and Year dimensions. Disconnected snapshot, country and region selectors apply controlled DAX filtering; prevents year slicer collapsing historical trend. Coverage numerator counts non-aggregate economy rows with available GDP. No private information. Native Power BI Desktop rendering must be verified on Windows after refresh; schema validation is not a DAX engine/render test.

## Mobile layout
All four pages have native per-visual PBIR mobile.json phone positions and mobile formatting overrides based on the public PBIR mobile schema, not a separate fake phone page. The primary metrics, interactive slicers, charts, model and navigation are laid out vertically for 360-unit phone width. Open View → Mobile layout in Desktop to verify rendering.

## V2 design and interactivity
Premium mixed dark/light palette; top navigation; SVG dynamically generated sparkline, coverage and true 0–100 percentage rings. Employment ring is (100 − unemployment) of labour force. Dynamic regional metric selector uses explicit units in labels; percent metrics are percentage points. Country drillthrough uses native pageBinding/filterConfig with Economy[Economy] as context. Native tooltip fields on regional chart provide GDP, population, growth, inflation and GDP per capita. A country drillthrough page filter takes precedence over disconnected country selector. Phone metadata is included; Desktop/SaaS rendering still requires live verification.
