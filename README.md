# delhi_pm_forecasting
# Multi-horizon PM2.5 and PM10 forecasting across Delhi's monitoring network

Code for the paper *"Multi-horizon PM2.5 and PM10 forecasting across Delhi's monitoring network"* (submitted to *Environmental Monitoring and Assessment*).

The notebook forecasts daily PM2.5 and PM10 at **day+1, day+3 and day+7** for the Delhi air-quality monitoring network (38 CPCB / DPCC / IMD stations, 2019–2023) from past pollutant and weather observations plus two external drivers: boundary-layer height (ERA5) and crop-residue fire counts (NASA FIRMS).

## What the pipeline does

1. Loads the 38 daily station files and cleans them (unit fixes, impossible values, stuck sensors). Stations with less than 75 % PM2.5 data are dropped (35 remain).
2. **NC-STI** (neighbour-consensus spatio-temporal imputation), the proposed gap-filling step, plus a benchmark against KNN and seasonal-mean imputation.
3. VIF check of the exogenous inputs (NO2, CO, O3, SO2, NOx, NH3, AT, WS, RH, RF, SR, BP).
4. External drivers: ERA5 boundary-layer height, NASA FIRMS fire counts, and a COVID-19 lockdown analysis.
5. Models: persistence, Random Forest, SVR, Extra Trees, XGBoost, LightGBM, CatBoost, LSTM, BiGRU, CNN-LSTM, the graph model **MT-STGAT-BiGRU**, and a **LightGBM–BiGRU residual hybrid**.
6. **Regime-aware stacked ensemble** (proposed), with combiner and weights chosen on the validation year only.
7. Evaluation on a held-out test year: R², RMSE, MAE, Diebold–Mariano tests, per-station errors, a "realistic forecast" test with noisy weather inputs, SHAP importance, repeated runs over 3 random seeds, and all paper figures.

Only past-day inputs are used for each forecast, so there is no look-ahead leakage.

## Repository contents

| Path | What it is |
|---|---|
| `notebooks/delhi_pm_forecasting_kaggle.ipynb` | Full pipeline, set up for Kaggle (also runs locally). |
| `notebooks/delhi_pm_forecasting_colab.ipynb` | The same pipeline set up for Google Colab (Google Drive paths, package install). |
| `data/station_coordinates.csv` | Station ID, name, agency, latitude and longitude for the 38 stations. |
| `data/delhi_blh_daily_2019_2023.csv` | Daily ERA5 boundary-layer height over Delhi (daily mean, night-time minimum, afternoon maximum, in metres). |
| `requirements.txt` | Python packages. |

The raw station data are **not** redistributed here. Download them from the official portal as described below.

## Data sources

### 1. Station air-quality and weather data (CPCB / DPCC / IMD)

Source: Central Pollution Control Board (CPCB), Central Control Room for Air Quality Management, <https://airquality.cpcb.gov.in/ccr/>.

1. Open the portal and go to **Advanced Search** (Data → Advanced Search).
2. Choose State **Delhi**, City **Delhi**, and one station.
3. Select the parameters PM2.5, PM10, NO, NO2, NOx, NH3, SO2, CO, Ozone, Benzene, Toluene, AT, RH, WS, WD, SR, BP and RF.
4. Set the period **01-01-2019 to 31-12-2023** and the report type / averaging to **24 hours (daily)**, then download the Excel/CSV file.
5. Repeat for all 38 stations listed in `data/station_coordinates.csv`, saving each as CSV.

The notebook expects **one CSV per station** covering the whole period, with the original portal file name (it contains `site_<id>_<Station_Name>_Delhi_<Agency>` and `_1Day`), a `Timestamp` column in `DD-MM-YYYY` format, and the portal's column names (e.g. `PM2.5 (µg/m³)`). Put all 38 files in one folder.

### 2. Boundary-layer height (ERA5)

Already included as `data/delhi_blh_daily_2019_2023.csv`. It was computed from ERA5 hourly reanalysis (Hersbach et al., 2020; Copernicus Climate Change Service) as the mean of the 0.25° grid cells covering Delhi (28.25–29.0 °N, 76.75–77.5 °E), aggregated to the Indian (IST) day. If the file is missing, the notebook rebuilds it from the public ARCO-ERA5 archive on Google Cloud (`gcp-public-data-arco-era5`, no account needed, about 10 minutes; needs `gcsfs`).

### 3. Fire counts (NASA FIRMS)

Nothing to download by hand. The notebook reads the public MODIS country archive (`https://firms.modaps.eosdis.nasa.gov/data/country/modis/<year>/modis_<year>_India.csv`), keeps detections over Punjab and Haryana (28.5–32.6 °N, 73.8–77.6 °E, confidence ≥ 30) and counts them per day. To run offline, save the result once as `firms_fire_daily_2019_2023.csv` (columns `date, fire_count, fire_frp`) next to the BLH file and the notebook will use it.

## How to run on Kaggle (recommended)

1. Create a Kaggle **Dataset** and upload the 38 station CSV files plus `data/station_coordinates.csv` and `data/delhi_blh_daily_2019_2023.csv`.
2. Create a new Kaggle **Notebook**, choose **File → Import Notebook**, and upload `notebooks/delhi_pm_forecasting_kaggle.ipynb`.
3. Click **Add Input** and add your dataset. The notebook finds the files anywhere under `/kaggle/input/`.
4. In **Settings**, turn on **Internet** (for the FIRMS fire data) and choose a **GPU** accelerator (T4 or P100).
5. Click **Run All** (or *Save Version → Save & Run All* so it runs in the background). Results and figures are written to `/kaggle/working/`.

**Run time:** about **3 hours** on a free Kaggle GPU for the full run with 3 random seeds.

## How to run on Google Colab

Open `notebooks/delhi_pm_forecasting_colab.ipynb` in Colab and follow the instructions in its first cell: create a `delhi_pm` folder in Google Drive containing the folder `air pollution delhi data` (the 38 station CSVs), `delhi_blh_daily_2019_2023.csv` and `station_coordinates.csv`; choose **Runtime → Change runtime type → T4 GPU**; choose the test year in the setup form; then **Runtime → Run all**. Results are saved to `delhi_pm/outputs_<test year>` in Drive.

## How to run locally

```bash
pip install -r requirements.txt
cd notebooks
DATA_DIR="/path/to/station_csvs" jupyter notebook delhi_pm_forecasting_kaggle.ipynb
```

The notebook reads `station_coordinates.csv` and the BLH file from `../data/` automatically (or from the folder in the `EXT_DIR` variable). Outputs go to `notebooks/outputs/`. A GPU is strongly recommended.

## Settings

All settings are in the configuration cell (section 0) and can also be given as environment variables.

| Setting | Default | Meaning |
|---|---|---|
| `TEST_YEAR` | `2023` | Test year. `2023`: train 2019–2021, validate 2022, test 2023 (main results). `2022`: train 2019–2020, validate 2021, test 2022 (second, independent test). After validation, every model is refitted on train + validation before forecasting the test year. |
| `N_SEEDS` | `3` | Number of repeated runs with different random seeds (42, 7, 2023) for mean ± std. `1` skips the repeats and makes the run much shorter. |
| `QUICK` | `0` | `1` runs a fast smoke test with fewer epochs and tuning trials (results not meaningful). |
| `FUTURE_BLH` | `1` | Use boundary-layer height and weather of the target day as a known future input (standing in for a weather forecast). |
| `USE_EXTERNAL` | `True` | Set to `False` in the config cell to run without BLH and fire inputs. |

On Kaggle, change `TEST_YEAR` directly in the configuration cell, for example `TEST_YEAR = 2022`.

## Main outputs

Written to the output folder: `test_results_<year>.csv` (all models, all targets and horizons), `test_results_<year>_realistic_forecast.csv`, `diebold_mariano.csv`, `imputation_benchmark.csv`, `stack_combiner_choice.csv`, `station_rmse_pm25_day1.csv`, `tuned_hyperparameters.csv`, `test_results_mean_std.csv` (over seeds), the NC-STI-imputed daily panel, and all figures in `figures/` (PNG at 300 dpi and PDF).

## Citation

If you use this code, please cite the paper:

```
[Authors]. Multi-horizon PM2.5 and PM10 forecasting across Delhi's monitoring network.
Environmental Monitoring and Assessment (year). https://doi.org/[DOI]
```

and the archived code: `[Authors] (2026). delhi_pm_forecasting (v1.0). Zenodo. https://doi.org/[Zenodo DOI]`

## Acknowledgements

Air-quality and meteorological data: Central Pollution Control Board (CPCB), Delhi Pollution Control Committee (DPCC) and India Meteorological Department (IMD). Boundary-layer height: ERA5, Copernicus Climate Change Service. Fire data: NASA FIRMS (MODIS Collection 6.1). Delhi boundary for the maps: DataMeet Municipal Spatial Data.

## License

Code: MIT License (see `LICENSE`). The data files keep the terms of their original providers.

