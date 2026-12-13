# Flood Inundation Mapping and Cropland Impact Assessment in Bhadrak District, Odisha Using Sentinel-1 SAR Backscatter (July-August 2026)

**Author:** Adarsh Kumar Sahu, M.Tech Remote Sensing and GIS, BIT Mesra

## Question
Which parts of Bhadrak district were flooded in August 2026, and how much cropland was exposed?

## Data (all free, accessed through Google Earth Engine)
| Data | Use |
|---|---|
| Sentinel-1 GRD, VV, IW mode, orbit 85 (10 m) | Flood detection |
| JRC Global Surface Water | Remove permanent water |
| SRTM slope and MERIT Hydro height above drainage | Terrain filter |
| ESA WorldCover 2021 and Dynamic World | Cropland |
| Sentinel-2 SR (MNDWI) | Optical wetness check |
| CHIRPS daily rainfall | Rainfall context |
| FAO GAUL 2015 | District boundary |

## Method
```mermaid
flowchart TD
    A[Sentinel-1 VV images<br/>23 Jul, 4 Aug, 16 Aug, 28 Aug] --> B[Speckle filter<br/>50 m median]
    B --> C[Flag pixel if darker than -18 dB<br/>AND 3 dB darker than 23 Jul]
    C --> D[Remove permanent water<br/>JRC occurrence 50% or more]
    D --> E[Terrain filter<br/>slope under 5 degrees, near drainage]
    E --> F[Compare with 2024 and 2025<br/>normally wet vs exceptional]
    F --> G[Overlay cropland<br/>WorldCover and Dynamic World]
    F --> H[Checks: time series, second orbit,<br/>Sentinel-2, rainfall, sensitivity tests]
    G --> I[Maps and area statistics]
    H --> I
```

Flood water is flat, so it looks dark in radar. A fixed dark limit was used because the automatic Otsu threshold flagged about 40% of the district as water (water is a small share of the scene).

## Main results
| Measure | Result |
|---|---|
| District area | 245,425 ha |
| Flagged on 4 Aug 2026 | 21,079 ha (8.6%) |
| Exceptional to 2026 (not dark in 2024/2025) | 16,007 ha (6.5% of district) |
| Flagged on 16 Aug (largest) | 23,524 ha |
| Flagged on 28 Aug | 8,947 ha |
| Flagged on at least one date | 32,320 ha (13.2%) |
| Flagged on all three dates | 4,606 ha (1.9%) |
| Cropland share of flagged area | 96 to 98% |
| Cropland in exceptional 4 Aug area | 15,439 to 15,750 ha (8.6 to 9.1% of district cropland) |

Rainfall (CHIRPS) in the 12 days before each date: 159 mm, 348 mm and 83 mm. The ranking of dates (16 Aug largest, 28 Aug smallest) held in every setting tested.

### Maps
![Flood frequency](Figuers/frequency_map_bhadrak.png)
![Maximum extent and cropland](Figuers/max_extent_cropland_map_bhadrak.png)
![Flood on 16 August](Figuers/flood_16_august_map_bhadrak.png)

### Charts
![Time series](Figuers/flagged_area_time_series.png)
![Same pixels in three years](Figuers/flagged_pixels_by_year.png)
![Optical wetness gap](Figuers/optical_gap_by_year.png)
![Rainfall](Figuers/rainfall_july_august_2026.png)

## How the result was checked
- Radar time series of the flagged pixels, and the same pixels in 2024 and 2025.
- Sentinel-2 wetness in September 2026 compared with 2019 to 2025. The 2026 gap was higher than in every earlier year.
- Nine threshold settings and two baseline dates (flagged-at-least-once area ranges from about 12,000 to 74,600 ha; the dark limit drives most of this).
- A second orbit (121), which covers only 32% of the district, so it could not confirm the main area.

## Limitations
- **No field data.** The result is not validated against ground observations, so no accuracy figure (F1, IoU) is claimed.
- Results show **flood-exposed cropland, not crop damage or loss**.
- The flooded area depends strongly on the dark limit chosen.
- Only two earlier years were used to find normally wet land.
- Cropland maps are from other periods than 2026.
- No cloud-free Sentinel-2 image exists near the flood dates.
- Radar passes are 12 days apart, so the true peak may fall between them. Heavy rain around 30 August is after the last radar date.
- Flooded fields with tall crops and flooded built-up areas can be missed by radar.

## Repository contents
- `bhadrak_flood_analysis.ipynb` : full analysis, run top to bottom
- `data/` : result tables (CSV), GeoTIFF layers and district boundary
- `Figuers/` : charts and QGIS maps

## How to run
1. Install Python and run `pip install earthengine-api geemap pandas numpy matplotlib`.
2. Register a Google Cloud project for Earth Engine and put its ID in `EARTH_ENGINE_PROJECT` in section 1.
3. Open the notebook and run all cells. Sign in to Earth Engine when asked.

## Next steps
Compare with an official flood layer (for example from Bhuvan or NDEM) if one becomes available, and add field or high-resolution validation.
