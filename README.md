# WPF — RouteTS and Other Baseline Models

Wind Power Forecasting (WPF) research: a PyTorch implementation of **RouteTS (frequency-time routing)** for long-term time series forecasting, benchmarked against five baseline models — **Linear, NLinear, DLinear, FITS and a compact Autoformer** — on the ETTh1 dataset under one common protocol.

**Headline result:** RouteTS (K=3) achieved the lowest test MSE on all 7 channels (**10.3613**, R² **0.6573**) and on OT alone (**7.8627**, R² **0.3335**), ahead of every baseline. Full tables are in [`results.md`](results.md).

![Baseline forecasts — first test window, OT](ETTh1_baseline_forecasts.png)

## Models

| Model | Idea | Notebook |
|---|---|---|
| **RouteTS (K=3)** | RevIN normalisation, then FFT: the top-K frequency components by amplitude go through a shared complex-valued linear predictor, the remaining spectrum returns to the time domain and passes through an MLP (96 → 128 → 96, GELU, dropout 0.1); both routes are summed and de-normalised | `RouteTS_ETTh1.ipynb`, `ETTh1_Baseline_Comparison.ipynb` |
| Linear | One shared `Linear(96, 96)` per channel | `ETTh1_Baseline_Comparison.ipynb` |
| NLinear | Subtract the last observed value, apply `Linear(96, 96)`, add it back | `ETTh1_Baseline_Comparison.ipynb` |
| DLinear | Moving-average trend/seasonal decomposition (kernel 25), separate linear layers, summed | `ETTh1_Baseline_Comparison.ipynb` |
| FITS | rFFT, keep the lowest 24 frequency bins, complex linear map, inverse FFT | `ETTh1_Baseline_Comparison.ipynb` |
| Autoformer (compact) | Small educational adaptation (d_model 32, 4 heads, 1 encoder + 1 decoder layer) — not the official implementation | `ETTh1_Baseline_Comparison.ipynb` |

RouteTS routes by spectral amplitude: dominant periodic components are forecast in the frequency domain, where they are compact, while the residual is handled in the time domain. K was selected from {0, 1, 3, 5, full} by validation MSE; **K = 3** won (validation MSE 0.342743, standardised).

## Dataset

`ETTh1.csv` — hourly Electricity Transformer Temperature data, **17,420 rows**, 2016-07-01 00:00 to 2018-06-26 19:00, no missing values.

- Channels: `HUFL`, `HULL`, `MUFL`, `MULL`, `LUFL`, `LULL`, `OT` (oil temperature)
- All 7 channels are forecast; OT is also reported separately and used for the forecast plots
- Chronological split: **70% train (12,194 rows) / 10% validation (1,742) / 20% test (3,484)**
- Windows: 12,003 train / 1,647 validation / 3,389 test
- Scaling uses training-row mean and standard deviation only; test metrics are reported back in original units

## Experiment Setup

Common protocol for the baseline comparison (`ETTh1_Baseline_Comparison.ipynb`):

- Lookback **96**, horizon **96**
- Batch size 256, max 30 epochs, early stopping patience 7 on validation MSE, best-validation weights restored before test scoring
- Adam optimiser (RouteTS lr 5e-3; Linear/NLinear/DLinear/FITS lr 1e-3; Autoformer lr 1e-4), MSE loss
- Seed 42, reset before training each model; runs on GPU if available, otherwise CPU

RouteTS notebook (`RouteTS_ETTh1.ipynb`) uses batch size 32, max 100 epochs, patience 12, hidden size 128, dropout 0.1, lr 5e-3, seed 42.

## Results

Saved results from [`ETTh1_baseline_results.csv`](ETTh1_baseline_results.csv), ranked by MSE. See [`results.md`](results.md) for MAE, RMSE, R², best epochs, the K-selection table and the notebooks' stored-output tables.

| Rank | Model | MSE (all channels) | MSE (OT) |
|---:|---|---:|---:|
| 1 | **RouteTS (K=3)** | **10.3613** | **7.8627** |
| 2 | Linear | 11.0936 | 8.1742 |
| 3 | DLinear | 11.1157 | 8.2213 |
| 4 | NLinear | 11.3122 | 7.9054 |
| 5 | FITS | 11.7154 | 8.0270 |
| 6 | Autoformer (compact) | 33.8293 | 74.0787 |

![MSE comparison, all 7 channels](images/mse-comparison-all-channels.png)

![MSE comparison, OT only](images/mse-comparison-ot.png)

## Repository Structure

```text
WPF-ROUTE-TS-and-other-baseline-models/
├── RouteTS_ETTh1.ipynb              # RouteTS implementation + K selection
├── ETTh1_Baseline_Comparison.ipynb  # RouteTS vs Linear/NLinear/DLinear/FITS/Autoformer
├── ETTh1.csv                        # Dataset (17,420 hourly rows, 7 channels)
├── ETTh1_baseline_results.csv       # Saved test results for all six models
├── ETTh1_baseline_forecasts.png     # Actual vs forecast plot (first test window, OT)
├── images/
│   ├── mse-comparison-all-channels.png
│   └── mse-comparison-ot.png
├── results.md                       # Full results tables and how to read them
├── SETUP.md                         # VS Code / environment setup guide
├── requirements.txt
├── README.md
└── .gitignore
```

## How to Run

Full step-by-step instructions are in [`SETUP.md`](SETUP.md). In short:

1. Create and activate a virtual environment:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate
```

2. Install PyTorch (CPU build shown; use a CUDA build if you have a compatible NVIDIA GPU), then the project requirements:

```bash
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
```

3. Open the folder in VS Code, select the `.venv` interpreter/kernel, keep `ETTh1.csv` beside the notebooks (or in a `data/` folder), and run the notebooks top to bottom in this order:
   - `RouteTS_ETTh1.ipynb` — trains RouteTS and selects K by validation MSE
   - `ETTh1_Baseline_Comparison.ipynb` — trains all six models under the common protocol and saves `ETTh1_baseline_results.csv` and `ETTh1_baseline_forecasts.png`

Requirements: Python with PyTorch ≥ 2.3, NumPy, pandas, Matplotlib and ipykernel (see `requirements.txt`). Keras/TensorFlow and Dask are not needed.

## Notes

- The compact Autoformer is an educational adaptation for comparison inside this notebook, not the official Autoformer implementation; its scores here should be reported as this implementation's results.
- The saved CSV and the notebooks' stored outputs come from separate runs, so their numbers differ slightly; [`results.md`](results.md) keeps both, labelled by source.

## Author

**Muhammad Bilal** — Final-year Computer Engineering student at COMSATS University.
Final Year Project: Wind Power Forecasting using a hybrid AI/ML + WAsP model.
GitHub: [@muhammadbilal1010](https://github.com/muhammadbilal1010)
