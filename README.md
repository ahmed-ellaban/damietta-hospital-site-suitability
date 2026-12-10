# Hospital Site Suitability Analysis Using QGIS – Old Damietta City, Egypt

Prepared by **Ahmed Ellban, Amr Elsaed and Belal Elbably**, Damietta University, December 2026.

A beginner-level GIS course project built with QGIS 3.44 LTR and free, real data. It answers one question:
which parts of Old Damietta City (Kism Awal and Kism Thani) are poorly served by existing hospitals, and where could a
new hospital be considered?

> **Preliminary geographic suitability assessment.** Land availability, ownership, zoning and land prices were not analysed.
> The result shows where to look first; it does not show where a hospital can legally or physically be built.

## Folder structure

```
Hospital_Site_Selection/
├── 01_Raw_Data/              downloaded data, unchanged (clipped to the Damietta area)
│   ├── osm/                  osm_damietta_extract.gpkg  (OpenStreetMap: points, lines, multipolygons)
│   ├── overture/             overture_places_damietta.geojson  (Overture Maps places)
│   ├── worldpop/             egy_pop_2025_CN_100m_damietta_extract.tif  (WorldPop 2025, 100 m)
│   └── gadm/                 gadm41_EGY.gpkg  (GADM 4.1 boundaries; download it yourself, see below)
├── 02_Processed_Data/
│   ├── damietta_analysis.gpkg            all processed and result layers (EPSG:32636)
│   ├── population_2025_study_area.tif    WorldPop clipped to the study area
│   ├── analysis_results.json             every number used in the report and maps
│   └── tables/                           CSV tables (open in Excel)
├── 03_QGIS_Project/
│   ├── Damietta_Hospital_Site_Suitability.qgz   FINAL project (styled layers + 7 print layouts)
│   └── Hospital_Site_Selection.qgz              student's own practice project from Phase 2 (not needed)
├── 04_Maps/                  Maps 1-7 as PNG (200 dpi) and PDF (A4 landscape)
├── 05_Reports/               Report (PDF + editable DOCX) and the student guide with professor Q&A
├── 06_Presentation/          PowerPoint presentation (13 slides, speaker notes included)
└── README.md
```

## How to open the project

1. Install QGIS 3.44 LTR (or newer) from https://qgis.org.
2. Keep the folder structure exactly as it is. The project uses **relative paths**, so the whole
   `Hospital_Site_Selection` folder can be copied or moved (USB stick, another PC) as long as the folders stay together.
3. **Download the GADM file** (it is not in the GitHub repository because the GADM licence does not allow
   redistribution): get https://geodata.ucdavis.edu/gadm/gadm4.1/gpkg/gadm41_EGY.gpkg (about 6 MB, also linked on
   https://gadm.org/download_country.html, Egypt, GeoPackage) and save it as `01_Raw_Data/gadm/gadm41_EGY.gpkg`.
   It is only used for the Egypt inset in Map 1 and for the boundary comparison in Map 7. Without it QGIS shows a
   'Handle Unavailable Layers' window: you can click **Keep Unavailable Layers** and everything else still works.
4. Double-click `03_QGIS_Project/Damietta_Hospital_Site_Suitability.qgz`.
5. The maps are under **Project ▸ Layout Manager**. The OpenStreetMap basemap needs an internet connection; all other layers work offline.

The team names and university are already in each layout's footer label, on the report cover and on slide 1. To change them,
edit the footer label in each layout, then export again (**Layout ▸ Export as PDF / Export as Image**).

## Data sources

| Dataset | Source | Date / version | Licence | Used for |
|---|---|---|---|---|
| Roads, Nile, neighbourhood (sheyakha) polygons | OpenStreetMap via Geofabrik, https://download.geofabrik.de/africa/egypt.html | extract of 2026-12-09 | ODbL, © OpenStreetMap contributors | study-area boundary, road access, map base |
| Hospitals | Overture Maps Foundation, places theme, https://overturemaps.org | release 2026-11-18 | CDLA-Permissive-2.0 | existing hospitals (cleaned: 71 records → 18 hospitals) |
| Population 2025 | WorldPop R2025A constrained 100 m, DOI 10.5258/SOTON/WP00839, https://hub.worldpop.org | 2025 estimate | CC BY 4.0 | population density (relative only) |
| Census population | CAPMAS 2017 census and 2023 estimate, via https://citypopulation.de/en/egypt/admin/ | 2017 / 2023 | – | checking WorldPop totals |
| Administrative boundaries | GADM 4.1, https://gadm.org | 4.1 | GADM licence (non-commercial, no redistribution): **not included in the repository** | Egypt inset map; comparison only (rejected, too simplified) |
| Basemap | OpenStreetMap standard tiles | live | ODbL | display only |

Coordinate reference system for all analysis: **WGS 84 / UTM zone 36N (EPSG:32636)**, units in metres.

## Main layers (`02_Processed_Data/damietta_analysis.gpkg`)

| Layer | Content |
|---|---|
| `study_area`, `districts`, `sheyakhat_osm` | Old Damietta City (14.91 km²), Kism Awal and Kism Thani, neighbourhood polygons |
| `hospitals`, `hospitals_general`, `hospitals_review_log` | 18 cleaned hospitals, the 10 general / multi-specialty ones, and the decision log for all 71 Overture records |
| `roads_main`, `roads_all`, `water` | OSM roads and water bodies clipped to the area (+3 km) |
| `hospital_service_zones` | 0-1, 1-2, 2-3 km straight-line zones around all hospitals, with population |
| `outside_1km_of_general_hospital` | Part of the city more than 1 km from a general hospital |
| `road_access_zones` | 0-250, 250-500, 500-1000 m from a main road |
| `suitability_grid_250m` | 270 grid cells with population, distances, scores (`s_pop`, `s_hosp`, `s_road`), `score` and `suitability` class |
| `candidate_areas`, `priority_cells`, `priority_search_area` | Connected highly suitable areas and the 7 top-score cells |

## Method summary

Weighted overlay on a 250 m grid: **score = 0.4 × population-density score + 0.4 × distance-to-general-hospital score + 0.2 × main-road score**
(each scored 1-4). Classes: Highly suitable ≥ 3.0, Moderately 2.0-2.99, Less < 2.0, Unsuitable = no residents.
The weights are a stated assumption, not a standard; a sensitivity test with equal weights and with distance to any hospital
is reported. All distances are straight-line (Euclidean), not road-network travel distances.

## Key results

- 18 hospitals in and around the city (10 general, 8 specialised); Nearest Neighbour Index 0.93 (not significantly clustered).
- 96.8% of residents are within 1 km of some hospital; 14.9% are more than 1 km from a general hospital.
- Highly suitable: 61 cells (3.59 km²). Priority search area: 7 cells with score 3.6 in the Al-Thalith sheyakha (Kism Thani),
  along Al-Shahabiya Street, around 31.423° N, 31.820° E.
- WorldPop (525,944) is about 1.7× the CAPMAS 2023 estimate (312,863), so it is used only for relative density.

## Licences

The data in this repository keep their original licences: OpenStreetMap data © OpenStreetMap contributors (ODbL 1.0),
Overture Maps places (CDLA-Permissive-2.0), WorldPop (CC BY 4.0). GADM data are not redistributed here; download them
from gadm.org as described above. The maps in `04_Maps` and the reports were made with these data for an academic project.
