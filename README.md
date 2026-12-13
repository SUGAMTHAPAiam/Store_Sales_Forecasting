# Store Sales Forecasting with Weather, Holidays and Promotions
**AIM 402 Group Project – Group 3**

We forecast daily sales **7 days ahead** for every store and product family of Corporación Favorita (Ecuador),
and turn the forecast into a weekly **re-order and discount advisor**.

## Team
| Role | Member | Notebooks |
|---|---|---|
| R1 Coordinator | Sugam Thapa | README, report |
| R2 Data & EDA | Sunil Shrestha | `01_weather`, `02_merge`, `03_eda` |
| R3 Modelling | Ajit Shrestha | `04_baseline`, `05_models` |
| R4 Evaluation & Statistics | Munni Khan | `06_evaluation`, `07_stock_advisor` |
| R5 Repo & Reproducibility | everyone | each member commits their own notebooks |

## Data
| Source | Licence | In this repo? |
|---|---|---|
| [Store Sales – Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data) (Kaggle, 2021) | Kaggle competition rules: academic, non-commercial use only | **No** – rule 7.B forbids redistribution. Download it yourself. |
| [Open-Meteo Historical Weather API](https://open-meteo.com) | CC BY 4.0 | Yes – `data/external/weather.csv` |

## How to run
1. Join the Kaggle competition, download the zip and unzip it into `data/kaggle/`.
2. Create the environment:
   ```bash
   python -m venv .venv          # or: uv venv .venv
   .venv/bin/pip install -r requirements.txt
   ```
3. Run the notebooks **in order** (each one saves what the next one needs):

| Notebook | What it does | Time* |
|---|---|---|
| `01_weather.ipynb` | Downloads daily weather for the 22 store cities (already saved, re-run optional) | ~1 min |
| `02_merge.ipynb` | Joins sales, stores, holidays, oil and weather → `data/processed/merged.parquet` | ~15 s |
| `03_eda.ipynb` | Exploratory analysis, 14 charts in `results/figures/` | ~25 s |
| `04_baseline.ipynb` | Time split + seasonal naive baseline | ~5 s |
| `05_models.ipynb` | Ridge, Random Forest, LightGBM | ~2 min |
| `06_evaluation.ipynb` | Test scores, Diebold–Mariano test, bootstrap, hypothesis tests | ~10 s |
| `07_stock_advisor.ipynb` | Stock simulation and re-order / discount advisor | ~30 s |

\*on a 16 GB laptop; peak memory ~4 GB (notebook 05).

## Split
| Part | Dates |
|---|---|
| Train | 2014-04-01 → 2017-04-25 |
| Validation | 2017-04-26 → 2017-06-20 |
| Test | 2017-06-21 → 2017-08-15 (8 weeks) |

## Main results (test period)
| Model | RMSLE | MAE (units) |
|---|---|---|
| Seasonal naive (baseline) | 0.531 | 85.1 |
| Ridge | 0.453 | 106.7 |
| Random Forest | 0.413 | 60.1 |
| **LightGBM** | **0.411** | **59.9** |

- LightGBM is 23% better than the baseline and better on all 56 test days (Diebold–Mariano p < 0.001).
- In the stock simulation, the LightGBM forecast needs ~11% less stock for almost the same fill rate.

## Limitations
- Data is from 2013–2017 (the only well-documented open dataset we found with stores, promotions and holidays, and explicit academic-use permission).
- Stock levels are simulated; zero sales may hide stock-outs.
- Weather is for city centres; Random Forest is trained on a 300,000-row sample.
