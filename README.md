# Rainfall Extreme Analysis

Statistical analysis of daily precipitation extremes, trends, and tropical-cyclone-associated rainfall.

## 1. Overview

This repository contains a statistical analysis of daily precipitation extremes using gridded precipitation data over the period 1981–2025. The analysis examines the frequency, intensity, seasonal distribution, duration, and temporal trends of extreme rainfall events. It also assesses the relationship between extreme precipitation and tropical cyclone activity.

## 2. Objectives

The analysis aims to:

1. Identify extreme precipitation events using percentile-based thresholds.
2. Examine the frequency and intensity of extreme rainfall across different percentile levels.
3. Assess the seasonal and annual distribution of extreme precipitation.
4. Examine the duration and temporal trends of extreme rainfall events.
5. Compare precipitation characteristics on days associated with tropical cyclone activity and those without such activity.
6. Estimate the spatial extent of precipitation exceeding selected rainfall thresholds.

## 3. Data

The analysis uses two primary data sources:

- **PRISM daily precipitation:** Gridded precipitation data used to identify extreme rainfall events, calculate percentile thresholds, examine temporal trends, and estimate precipitation footprint areas.
- **HURDAT2 tropical cyclone database:** Historical tropical cyclone track data from the National Hurricane Center, used to identify rainfall days associated with nearby tropical cyclone activity.

The PRISM data are not included in this repository. Users should obtain the dataset from its provider and update the file path in the notebook before running the analysis. HURDAT2 data are retrieved directly from the National Hurricane Center by the notebook.

## 4. Methods

The analysis includes the following procedures:

- **Extreme precipitation identification:** Percentile-based thresholds are used to identify extreme rainfall events at the 90th, 95th, 99th, and 99.9th percentiles.
- **Temporal analysis:** Annual and seasonal distributions of extreme rainfall are examined, including event frequency, intensity, and duration.
- **Trend analysis:** Statistical methods are applied to assess long-term changes in extreme precipitation characteristics.
- **Tropical cyclone association:** Historical tropical cyclone tracks are used to identify precipitation days associated with nearby tropical cyclone activity. Extreme rainfall characteristics are then compared between tropical-cyclone-associated and non-associated days.
- **Precipitation footprint analysis:** The spatial extent of rainfall exceeding selected precipitation thresholds is estimated to characterize the geographical footprint of heavy precipitation.

## 5. Repository Contents

- `Extreme_Rainfall_Analysis.ipynb` – Jupyter Notebook containing the data processing, statistical analysis, and visualizations.

## 6. Requirements

The notebook uses Python and scientific computing libraries for data processing, statistical analysis, and visualization.

The main packages include:

- NumPy
- Pandas
- Xarray
- SciPy
- Matplotlib
- Cartopy
- Dask

## 7. Running the Analysis

1. Clone or download this repository.
2. Ensure that Python and the required packages are installed.
3. Obtain the PRISM daily precipitation dataset and place it in the appropriate working directory.
4. Open `Extreme_Rainfall_Analysis.ipynb` using Jupyter Notebook or JupyterLab.
5. Update the `PRISM_FILE` path in the notebook to match the location of the downloaded dataset.
6. Run the notebook cells sequentially.

An internet connection is required for the notebook to retrieve the HURDAT2 tropical cyclone data from the National Hurricane Center.

## 8. Notes

The precipitation dataset is not distributed with this repository. Results may vary if a different dataset, spatial coverage, or analysis period is used. The notebook is provided to document the analysis workflow and facilitate reproducibility.
