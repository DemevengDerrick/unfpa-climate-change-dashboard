# UNFPA Population Hazard Exposure Explorer

Interactive dashboard for the UNFPA Population Hazard Exposure Database (2025 baseline and SSP1–5 projections to 2100), plus exposure of pregnant women (2020).

**Live site:** https://demevengderrick.github.io/unfpa-climate-change-dashboard/

The explorer has two linked pages. Each one has a button that opens the other on the same hazard, population group and country.

- **`index.html`: map (main page, about 6.9 MB).** A full-screen map of country exposure for the population groups (2025), pregnant women (2020) and SSP futures to 2100. It has a "Focus on" zoom to any region or country group, a profile for each country (top hazards, urban and rural split, several hazards at once), the highest values, a choice of background (grey by default, OpenStreetMap or satellite imagery) and a globe view. It loads the MapLibre GL map library from the web, so it needs an internet connection. Gridded hazard and population layers from Google Earth Engine will be added later.
- **`charts.html`: charts and tables (about 4.5 MB).** The full dashboard described below. It is a single self-contained file that needs no server or internet connection.

Open either page in a current version of Chrome, Edge, Firefox or Safari. Keep the two files in the same folder so the links between them work.

## Charts and tables: sections
- **Population groups** (9 age and sex groups, 2025): Map (% exposed, people exposed, rural share, ≥ N hazards), Compare country groups (UNFPA regions, World Bank income FY26/FY27, demographic dividend phase, OECD fragility, LLDC/SIDS), Profile, Demographic groups, Urban & rural (Degurba), Multi-hazard (including 8-layer combinations).
- **Pregnant women** (2020): the same views as Population groups, except Demographic groups, built from the pregnant-women sheets.
- **Futures (SSP)** (total population, 2025–2100): Trends under SSP1–5 and a map of the % change in people exposed.
- **Data & notes**: sortable country tables for either dataset, CSV downloads, notes, metadata, hazard taxonomy and the database README.

The hazard and geography selections carry across sections, and the maps zoom to each UNFPA region.

Group values are population-weighted: total people exposed divided by total population.

Pregnant women come from WorldPop 2020 estimates at 1 km, while the population groups use WorldPop 2025 at 100 m, so they are shown separately from the population groups. The pregnancy estimates cover 107 countries and areas, mostly low- and middle-income countries. Other countries are shown as no data and are left out of group totals.

The charts page maps use the Robinson projection; the map page uses Web Mercator, or a globe. Both use UN boundaries.

*The boundaries and names shown and the designations used on the maps do not imply official endorsement or acceptance by the United Nations.*
