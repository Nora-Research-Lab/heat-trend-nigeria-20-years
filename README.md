<p align="center">
  <a href="https://github.com/Nora-Research-Lab">
    <img src="https://img.shields.io/badge/GitHub-NORA%20Research%20Lab-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://huggingface.co/NoraResearchLab">
    <img src="https://img.shields.io/badge/Hugging%20Face-NoraResearchLab-FFD21E?style=for-the-badge&logo=huggingface&logoColor=yellow" alt="Hugging Face"/>
  </a>
  <a href="https://www.linkedin.com/company/nora-research-lab">
    <img src="https://img.shields.io/badge/LinkedIn-NORA%20Research%20Lab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://x.com/noraresearchlab">
    <img src="https://img.shields.io/badge/X-@noraresearchlab-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/>
  </a>
</p>

<p align="center">
  🌐 <a href="https://www.noraresearchlab.site">www.noraresearchlab.site</a>
</p>

# Heat Trend Over Nigeria Over the Last 20 Years

> Dataset and analysis of ERA5-Land skin temperature anomalies for Nigeria from 2006 to 2025.

## 🔗 Quick Links

- [🌐 Website](https://www.noraresearchlab.site)
- [📰 Project update](https://www.noraresearchlab.site/#/publication/heat-trend-nigeria-20-years)
- [🤗 Hugging Face](https://huggingface.co/datasets/NoraResearchLab/heat-trend-nigeria-20-years)
- [💻 GitHub](https://github.com/Nora-Research-Lab/heat-trend-nigeria-20-years)
- [💼 LinkedIn](https://www.linkedin.com/company/nora-research-lab)

## Overview
This repository contains the full data, visualisations, and analysis results for the study *Heat Trend Over Nigeria Over the Last 20 Years*. The analysis uses ERA5‑Land monthly skin temperature (2 m air temperature) for the period 2006‑01‑01 to 2025‑12‑31, with a 20‑year mean (2006‑2025) as the climatology baseline.

The key finding is an area‑mean temperature of 26.85 °C (299.99 K) with a standard deviation of 1.80 °C across the study area.

## Contents
| File | Description |
|------|-------------|
| `heat-trend-over-nigeria-over-the-last-20-years-research-report.pdf` | Full PDF report with executive summary, methodology, and figures |
| `heat-trend-over-nigeria-over-the-last-20-years-report.json` | Structured JSON record of the analysis |
| `assets/map_last_year.png` | Map of the last year’s temperature |
| `assets/map_mean.png` | Map of the mean temperature over the period |
| `assets/map_study_area.png` | Map of the study area bounding box |
| `assets/chart_timeseries.png` | Time‑series plot of monthly temperatures |
| `assets/chart_anomaly.png` | Anomaly plot |
| `assets/chart_annual_trend.png` | Annual trend plot |
| `assets/chart_monthly_climatology.png` | Monthly climatology plot |
| `assets/chart_distribution.png` | Distribution plot |
| `datasets/csv/anomaly_timeseries.csv` | Monthly temperature, climatology, anomaly, standardised anomaly |
| `datasets/csv/grid_statistics.csv` | Per‑grid‑cell statistics |
| `datasets/csv/original_pixel_sample.csv` | Sample pixel values |
| `datasets/csv/derived_pixel_sample.csv` | Derived pixel values |
| `datasets/csv/timeseries.csv` | Full monthly time‑series with statistics |
| `datasets/geojson/analysis_grid.geojson` | Grid used for analysis |
| `datasets/geojson/study_area.geojson` | Study area polygon |
| `datasets/geotiff/raster_composite.tif` | Raster composite of the study area |
| `datasets/json/analysis_result.json` | Analysis result metadata |
| `datasets/json/analysis_statistics.json` | Analysis statistics |
| `datasets/json/final_answer.json` | Final answer JSON |
| `datasets/json/manifest.json` | Manifest of the dataset |
| `datasets/manifest.json` | Repository manifest |
| `datasets/tables/annual-summary-statistics.csv` | Annual summary statistics |

## Data structure
The primary data files are CSVs and GeoJSONs. The time‑series CSV contains columns:
- `timestamp`
- `value` (K)
- `pixel_count`
- `stddev`
- `min`
- `max`
- `units`
- `band`
- `dataset`
- `dataset_id`
- `reducer`
- `observation_scope`

The anomaly CSV adds `monthly_climatology`, `anomaly`, and `standardised_anomaly`.

## Usage
```python
import pandas as pd

# Load the monthly anomaly time‑series
anomaly_df = pd.read_csv('datasets/csv/anomaly_timeseries.csv')
print(anomaly_df.head())
```

## Methodology and sources
- Data source: ERA5‑Land monthly skin temperature (2 m air temperature) from ECMWF, dataset ID `ECMWF/ERA5_LAND/MONTHLY_AGGR`.
- Baseline: 20‑year mean (2006‑2025) computed from the same record.
- Anomaly calculation: observation minus the mean of all observations in the same calendar month across the retrieved record.
- Confidence interval for the area‑mean: 26.62 °C to 27.07 °C (95 % CI).

## Limitations
- The analysis uses a 20‑year mean from the same record as the climatology; it does not incorporate an external long‑term baseline.
- No trend test was performed as it was not requested in the analysis plan.
- Land‑cover change could not be quantified because the dataset is a continuous variable.

## Figures
![Map of last year](assets/map_last_year.png)
![Map of mean temperature](assets/map_mean.png)
![Study area map](assets/map_study_area.png)
![Time‑series plot](assets/chart_timeseries.png)
![Anomaly plot](assets/chart_anomaly.png)
![Annual trend plot](assets/chart_annual_trend.png)
![Monthly climatology plot](assets/chart_monthly_climatology.png)
![Distribution plot](assets/chart_distribution.png)

---

<p align="center">Published by <a href="https://www.noraresearchlab.site">NORA Research Lab</a></p>
