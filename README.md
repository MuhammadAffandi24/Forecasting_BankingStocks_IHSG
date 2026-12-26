# Forecasting the IHSG and Four Banking Stocks with LSTM and GRU

Code and data for the article "LSTM and GRU Architectures for Multi-Horizon Stock Forecasting Under Shifting Market Regimes in Indonesia" (Indonesian Journal of Data and Science, under revision).

The study compares LSTM and GRU models across four feature scenarios (S1 baseline, S2 global market, S3 technical, S4 regime) for the Indonesia Composite Index (IHSG) at horizons of 1, 5, 22, and 65 trading days. Each model is tested against the random walk, the historical mean, and an AR model. It also compares top-down and bottom-up forecasts for BBCA, BBRI, BMRI, and BBNI.

## Contents

| File | Description |
|---|---|
| `samespace-false.ipynb` | Main run. LSTM and GRU use different search ranges for dropout and learning rate (Table V of the article). All results in the article come from this run. |
| `samespace-true.ipynb` | Sensitivity run. LSTM and GRU share one search range (dropout 0.1–0.4, learning rate 1e-4 to 1e-2). Its results are compared with the main run in Table IX. |
| `data/dataset_IJODAS_IHSG_bank_global_2015-2026.csv` | Daily adjusted closing prices of the IHSG, BBCA, BBRI, BMRI, BBNI, VIX, WTI, DXY, and gold, 5 January 2015 to 23 October 2026, from Yahoo Finance (yfinance, `auto_adjust=True`, downloaded on 24 October 2026). |

The two notebooks run the same pipeline. The only difference is the `SAME_SPACE` setting.

## Data split

| Part | Period |
|---|---|
| Tuning (10-fold walk-forward) | 5 January 2015 to 1 October 2024 |
| Early stopping for the final models | 2 October to 31 December 2024 |
| Holdout (not used for tuning or early stopping) | 1 January 2025 to 23 October 2026 |

## How to run

The notebooks were run on Kaggle with two NVIDIA Tesla T4 GPUs. The main run took about 3.1 hours.

1. Upload the CSV in `data/` to Kaggle as a dataset, then attach it to the notebook with **Add Input**. The notebook searches `/kaggle/input` for the file name.
2. In the notebook settings, choose **GPU T4 x2** and turn on **Internet** so that `hmmlearn` can be installed.
3. Select **Save Version → Save & Run All**.
4. If the log ends with "BELUM SELESAI" (not finished), add the output of that version as an input (**Add Input → Your Work**) and run it again. Finished steps are skipped.

The run writes `tabel_revisi.xlsx`, the CSV tables under `tabel/`, the figures under `gambar/`, and `config_reproduksi.json`, which records the settings, seeds, and library versions.

## Settings

- TPE (Optuna) with 50 trials per scenario–architecture pair, sampler seed 42
- Final models trained with five seeds (42, 7, 123, 2024, 31415), and the holdout forecast is their mean
- AdamW with weight decay 0.01, at most 100 epochs, early stopping with patience 10
- Three-state Gaussian HMM per horizon, fitted only on training data

## Software

Python 3.13.16, PyTorch 2.11.0, NumPy 2.1.3, pandas 2.3.3, Optuna 5.1.0, hmmlearn 0.3.3, statsmodels 0.15.0, scikit-learn 1.6.1, SciPy 1.16.3.

## Authors

Muhammad Muflih Affandi, Muhammad Fahmy Nadhif, and Dewi Wisnu Wardani, Data Science Study Program, Faculty of Information Technology and Data Science, Sebelas Maret University.
