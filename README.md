# Urban Accessibility & Service Equity in Almaty

**A GIS-based study of proximity to general schools and healthcare facilities in Almaty, Kazakhstan**  
**Tools:** ArcGIS Pro | **Population reference:** WorldPop 2025 | **Analysis:** 2026

![Combined Service Gap Priority Index in Almaty](maps/Map_06_Priority_Areas.png)

## Project overview

How are essential public services distributed relative to Almaty's estimated population, and where are residents located beyond selected school and healthcare proximity thresholds?

This project examines **straight-line proximity** to selected general schools, clinics, and hospitals, identifies areas beyond specified distances, and combines the results with population estimates to highlight locations for **further investigation**. It does **not** measure travel times, service capacity, or actual individual access.

## Data and study design

| Input | Scope / purpose |
| --- | --- |
| General schools | 202 selected schools from a reviewed ArcGIS Online-derived working dataset |
| Clinics | 38 reviewed OpenStreetMap-derived locations |
| Hospitals | 8 reviewed OpenStreetMap-derived locations |
| Population | WorldPop 2025 estimates, aggregated within the Almaty study boundary |
| Analysis grid | 1 km spatial grid; 832 cells (655 with a valid population denominator) |
| Coordinate reference system | WGS 1984 UTM Zone 43N (EPSG:32643) |

**Population data source:** WorldPop, Kazakhstan 2025 constrained population counts (R2025A v1), approximately 100 m resolution, EPSG:4326. Source file: `kaz_pop_2025_CN_100m_R2025A_v1.tif`. The raster was clipped to the Almaty study area using ArcGIS Pro on 6 November 2026.

**Administrative boundary source:** Administrative boundaries of Kazakhstan, an OpenStreetMap-derived dataset published on ArcGIS Online (2025). The `KAZ_OSM_BORDER_LVL2` layer was used to extract the Almaty study boundary on 31 October 2026 and subsequently projected to WGS 1984 UTM Zone 43N (EPSG:32643).

Source: https://www.arcgis.com/home/item.html?id=e7c6ab14781c4729a1cb20ffef9cde0d

The facility counts refer to this study's selected analytical sample, **not** a complete official register of operating services.

## Methods

1. **Data preparation and quality assurance:** inspect, classify, and review facility locations; align spatial reference systems and the study boundary.
2. **Euclidean proximity:** create 1 km buffers for schools and clinics and 3 km buffers for hospitals; dissolve and clip coverage zones to the study area.
3. **Gap identification:** derive areas outside buffers and intersect school gaps with clinic or hospital gaps.
4. **Population exposure:** estimate population inside and outside proximity zones using WorldPop 2025 and summarise combined gaps in a 1 km grid.
5. **Composite indicator:** for each grid cell with a valid population denominator, compute:

   `SC_GAP_PCT = 100 × SC_GAP_POP / POP_TOTAL`  
   `SH_GAP_PCT = 100 × SH_GAP_POP / POP_TOTAL`  
   `PRIORITY_SCORE = 0.5 × SC_GAP_PCT + 0.5 × SH_GAP_PCT`

6. **Priority screening:** select cells with `PRIORITY_SCORE ≥ 80` and `POP_TOTAL > 0`.
7. **Sensitivity analysis:** compare clinic proximity radii of 500 m and 1,000 m, and hospital radii of 2,000 m and 3,000 m.

## Key results

| Indicator | Estimated result |
| --- | ---: |
| Population within the study boundary | 2,264,520 |
| Population beyond 1 km of reviewed clinics | 74.96% |
| Population beyond 3 km of reviewed hospitals | 52.84% |
| Residents in school + clinic proximity-gap zones | ~587,312 |
| Residents in school + hospital proximity-gap zones | ~420,118 |
| High-score cells (combined index ≥80) | 299 |
| Estimated population living in high-score cells | ~291,128 |

**Interpretation:** The ~291,128 figure is the *total estimated population residing in the selected high-score grid cells*, not a verified count of residents lacking both services. The two combined gap populations may overlap and must not be added together.

## Maps

| Map | Description |
| --- | --- |
| [01 — School proximity gaps](maps/Map_01_School_Proximity_Gaps.pdf) | Selected schools and areas beyond 1 km |
| [02 — Healthcare proximity](maps/Map_02_Healthcare_Proximity.pdf) | Clinic and hospital locations with 1 km / 3 km buffers |
| [03 — Healthcare coverage gaps](maps/LAYOUT_03_Healthcare_Gaps.pdf) | Areas beyond the main healthcare thresholds |
| [04 — Combined service gaps](maps/Map_04_Combined_Service_Gaps.pdf) | School + clinic and school + hospital gap zones |
| [05 — Population equity grid](maps/LAYOUT_05_Population_Equity_Grid.pdf) | Grid-cell shares of residents in combined gap zones |
| [06 — Priority index](maps/Map_06_Priority_Areas.pdf) | Combined score and high-score cells |

### Selected map outputs

![Combined school and healthcare proximity gaps](maps/Map_04_Combined_Service_Gaps.png)

![Population exposure in the 1 km analysis grid](maps/LAYOUT_05_Population_Equity_Grid.png)

## Research report and tables

- [Full research report (PDF)](report/Almaty_Urban_Accessibility_Report_2026_Reviewed.pdf)
- [Healthcare coverage summary (CSV)](tables/Healthcare_Coverage_Summary_2025.csv)
- [Sensitivity analysis (CSV)](tables/Sensitivity_Analysis_2025.csv)
- [Grid-based QA summary (CSV)](tables/Equity_Grid_Sum_Check_2025.csv)

## Limitations

- Straight-line distance is **not** equivalent to walking, driving, or public transport accessibility.
- The reviewed facility sample may be incomplete or out of date; capacity, eligibility, opening hours, and service quality were not analysed.
- WorldPop values are modelled estimates, and aggregated grid statistics depend on the chosen boundary and grid definition.
- Grid cells without a valid population estimate are shown as **No data**, not zero.
- The priority index uses exploratory, equally weighted indicators and is **not** a validated investment ranking.

## Reproducibility and data attribution

[View methodology and reproducibility documentation](documentation/REPRODUCIBILITY.md)

The report, map PDFs and aggregate result tables document the analytical outputs. The project does not yet include a fully automated, independently reproducible pipeline: the exact source-item identifiers, acquisition dates and versions should be checked against the original ArcGIS Pro project before source data or derivative spatial files are redistributed.

**Data providers:** [WorldPop](https://hub.worldpop.org/) · [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · ArcGIS Online-derived school data · Esri Light Gray Canvas basemap (map attributions appear on exported figures).

**Author:** [@ualiyevam](https://github.com/ualiyevam)  
**Project type:** GIS spatial analysis / portfolio research
