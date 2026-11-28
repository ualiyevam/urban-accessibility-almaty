# Reproducibility and Quality Assurance

**Project:** Urban Accessibility & Service Equity in Almaty  
**GIS environment:** ArcGIS Pro (analysis completed in 2026)  
**Population reference:** WorldPop 2025  
**Spatial reference:** WGS 1984 UTM Zone 43N (EPSG:32643)

## Purpose and reproducibility status

This document describes the analytical logic, principal parameters, exported tables, and numerical checks supporting the six maps and research report. It is a **methods and quality-assurance record**, not a fully executable reproduction package. The exact input dataset versions, source-item IDs, original ArcGIS Pro processing history, and full geoprocessing settings have not yet been independently verified. Results can be checked from the supplied tables, but rebuilding every GIS layer from raw sources would require those records and the original spatial datasets.

## Study inputs

| Input | Role | Documented scope |
| --- | --- | --- |
| General schools | School proximity | 202 reviewed point locations from an ArcGIS Online-derived working dataset |
| Clinics | Clinic proximity | 38 reviewed OpenStreetMap-derived point locations |
| Hospitals | Hospital proximity | 8 reviewed OpenStreetMap-derived point locations |
| Almaty boundary | Study area / clipping | The municipal boundary used in the ArcGIS project |
| WorldPop 2025 | Population estimation | Population surface used in the analysis |
| Analysis grid | Spatial comparison | 1 km grid, 832 unique cells |

**WorldPop provenance:** The population input was identified in ArcGIS Pro Geoprocessing History as `kaz_pop_2025_CN_100m_R2025A_v1.tif`. It was clipped using the Clip Raster tool on 6 November 2026, producing `Almaty_Population_2025` (EPSG:4326, 0.000833° cell size).

**Administrative boundary provenance:** The Almaty boundary was extracted from the `KAZ_OSM_BORDER_LVL2` layer of the OpenStreetMap-derived Administrative boundaries of Kazakhstan ArcGIS Feature Service using Export Features on 31 October 2026. The resulting `Almaty_city_boundaries` feature class was projected to EPSG:32643 using the Project tool, producing `Almaty_Boundary_UTM43N`.

These facility inventories are **analytical samples**, not verified citywide registers. Source record IDs, extraction dates, licensing, and exact population raster metadata must be confirmed from the original project before redistributing source or derivative GIS layers.

## Analytical workflow (documented logic)

1. **Prepare input geometry.** Check the school, clinic, hospital, and administrative-boundary layers; review facility classification and location quality; use a common metre-based projected coordinate reference system (EPSG:32643).
2. **Construct service proximity areas.** Use straight-line (Euclidean) buffers around point features. The main analysis uses **1,000 m for schools**, **1,000 m for clinics**, and **3,000 m for hospitals**. Combine overlaps within each facility category and clip to the study boundary.
3. **Identify category-specific gaps.** Define the gap for a category as the area inside the Almaty study boundary but outside that category's selected proximity zone.
4. **Identify joint gaps.** Intersect school-gap polygons with clinic-gap polygons to obtain the **school–clinic gap**; intersect school-gap polygons with hospital-gap polygons to obtain the **school–hospital gap**. These two joint populations can overlap and **must not be added** as if they were disjoint.
5. **Summarize population.** Aggregate the WorldPop 2025 estimates within the boundary, healthcare proximity areas, and corresponding gap areas. The exported scenario summaries report `POP_TOTAL`, `POP_IN`, `POP_OUT`, `COVER_PCT`, and `GAP_PCT`.
6. **Summarize joint gaps in a 1 km grid.** Compute the grid's estimated population (`POP_TOTAL`) and the estimated population in each joint gap (`SC_GAP_POP`, `SH_GAP_POP`). Exclude cells without a valid positive population denominator from percentage and index calculations.
7. **Compute combined proximity-deficit indicators.** Calculate `SC_GAP_PCT`, `SH_GAP_PCT`, and `PRIORITY_SCORE` using the equations below. The priority score is an exploratory screening measure, **not** an official accessibility index or a validated infrastructure-investment ranking.
8. **Screen high-score cells.** Flag cells where `PRIORITY_SCORE >= 80` **and** `POP_TOTAL > 0`. Report separately (a) their number and (b) their **total estimated resident population**.
9. **Test alternative healthcare distances.** Compare clinic scenarios of **500 m vs 1,000 m** and hospital scenarios of **2,000 m vs 3,000 m**, keeping the same study-area population denominator.

The steps above describe the verified *analytical design*. They do not claim to be an exact export of the ArcGIS geoprocessing history or a record of each tool setting (for example, raster resampling, processing extent, snap raster, polygon-to-raster conversion, or overlap allocation).

## Formulas and null handling

For each healthcare scenario, with a shared study-area population denominator:

```text
POP_OUT   = POP_TOTAL - POP_IN
COVER_PCT = 100 * POP_IN / POP_TOTAL
GAP_PCT   = 100 * POP_OUT / POP_TOTAL
```

For each grid cell with `POP_TOTAL > 0`:

```text
SC_GAP_PCT    = 100 * SC_GAP_POP / POP_TOTAL
SH_GAP_PCT    = 100 * SH_GAP_POP / POP_TOTAL
PRIORITY_SCORE = 0.5 * SC_GAP_PCT + 0.5 * SH_GAP_PCT
```

The input grid has **832 cells**: **655** have valid population denominators and **177** lack them. Missing denominators are **No data**, not a measured population of zero. Do not convert blank fields to zero when calculating exposure percentages or composite scores.

## Exported numerical evidence

All three files below are included in [`../tables/`](../tables/):

| File | Contents / QA purpose |
| --- | --- |
| [`Healthcare_Coverage_Summary_2025.csv`](../tables/Healthcare_Coverage_Summary_2025.csv) | Four clinic/hospital distance scenarios, totals and inside/outside counts, percentage shares, arithmetic check |
| [`Sensitivity_Analysis_2025.csv`](../tables/Sensitivity_Analysis_2025.csv) | Comparison of the same two distance choices for each healthcare category |
| [`Equity_Grid_Sum_Check_2025.csv`](../tables/Equity_Grid_Sum_Check_2025.csv) | 832 grid records, population-gap fields, percentages, and combined index |

The exported summary tables record **2,264,519.61 estimated residents** in the study boundary. The main scenarios give **74.96% beyond 1 km of clinics** and **52.84% beyond 3 km of hospitals**. Grid-level joint-gap estimates sum to approximately **587,312 residents** for school–clinic gaps and **420,118 residents** for school–hospital gaps.

A filter on `PRIORITY_SCORE >= 80` with `POP_TOTAL > 0` returns **299 grid cells**, containing approximately **291,128 residents in total**. This last number is **the total population of the selected cells**, not a direct count of residents with both proximity deficits.

## Checks to repeat on the exported CSV files

- Confirm that `Healthcare_Coverage_Summary_2025.csv` contains **four scenarios** and the same `POP_TOTAL` in every scenario.
- Check `POP_IN + POP_OUT = POP_TOTAL` and `COVER_PCT + GAP_PCT = 100` within normal floating-point rounding.
- Confirm that `Equity_Grid_Sum_Check_2025.csv` contains **832 rows** and **832 distinct `GRID_ID` values**.
- Recalculate the two grid percentages from `SC_GAP_POP`, `SH_GAP_POP`, and valid `POP_TOTAL`; compare with the saved `SC_GAP_PCT` and `SH_GAP_PCT`.
- Recalculate `PRIORITY_SCORE` from the equal-weight formula and check its range is 0–100 for valid rows.
- Select `PRIORITY_SCORE >= 80` and `POP_TOTAL > 0`; verify **299 rows** and a population sum of approximately **291,127.79**.
- Ensure `No data` remains distinct from numeric zero, and compare key results with the six maps and the report.

## Limitations and outstanding records

- **Straight-line distance is not network access.** The maps omit actual travel times, crossings, terrain, public transport, eligibility, facility operating status, quality, and capacity.
- **Population estimates are model based.** Results depend on the exact WorldPop raster, administrative boundary, grid placement, and aggregation settings.
- **Equal-weight index.** The 0.5/0.5 weighting and the score cutoff of 80 are exploratory choices; the indicators share a school-gap component.
- **Missing provenance.** Before declaring full computational reproducibility, record the school feature-service item URL, healthcare extraction method and date, municipal-boundary source, exact WorldPop 2025 product/version, data licences, ArcGIS Pro version, geoprocessing history and environment settings.
- **Map files are outputs, not original data.** The PDF and PNG exports in [`../maps/`](../maps/) and the research report in [`../report/`](../report/) support inspection of findings but do not independently regenerate the spatial analysis.

## Official provider links

- [WorldPop data portal](https://hub.worldpop.org/)
- [OpenStreetMap copyright and attribution](https://www.openstreetmap.org/copyright)
- [ArcGIS documentation](https://pro.arcgis.com/)

This repository is intended as a transparent **GIS portfolio research project**. Its numerical QA is documented, while external replication of the source-to-map processing workflow remains subject to the outstanding provenance and processing metadata above.
