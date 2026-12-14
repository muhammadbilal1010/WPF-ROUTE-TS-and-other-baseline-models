# Results — RouteTS and Baseline Models on ETTh1

All numbers below are taken from files already in this repository — the saved results file `ETTh1_baseline_results.csv` and the stored outputs inside the two notebooks. Nothing here was re-run or estimated for this page.

## Headline results (saved results file)

Source: [`ETTh1_baseline_results.csv`](ETTh1_baseline_results.csv). Test metrics are in original units; validation MSE is on standardised data. Lookback = 96, horizon = 96, chronological 70% / 10% / 20% train-validation-test split.

### All 7 channels

| Rank | Model | MSE | MAE | RMSE | R² | Best epoch | Validation MSE (standardised) |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | **RouteTS (K=3)** | **10.3613** | 1.7745 | **3.2189** | **0.6573** | 7 | **0.3371** |
| 2 | Linear | 11.0936 | **1.7741** | 3.3307 | 0.6330 | 28 | 0.3500 |
| 3 | DLinear | 11.1157 | 1.7757 | 3.3340 | 0.6323 | 23 | 0.3491 |
| 4 | NLinear | 11.3122 | 1.8011 | 3.3634 | 0.6258 | 29 | 0.3458 |
| 5 | FITS | 11.7154 | 1.8543 | 3.4228 | 0.6125 | 28 | 0.3474 |
| 6 | Autoformer (compact) | 33.8293 | 3.5407 | 5.8163 | -0.1190 | 1 | 0.9899 |

### OT (oil temperature) only

| Rank | Model | MSE | MAE | RMSE | R² | Best epoch |
|---:|---|---:|---:|---:|---:|---:|
| 1 | **RouteTS (K=3)** | **7.8627** | 2.1692 | **2.8041** | **0.3335** | 7 |
| 2 | NLinear | 7.9054 | **2.1668** | 2.8117 | 0.3299 | 29 |
| 3 | FITS | 8.0270 | 2.1936 | 2.8332 | 0.3196 | 28 |
| 4 | Linear | 8.1742 | 2.1690 | 2.8591 | 0.3071 | 28 |
| 5 | DLinear | 8.2213 | 2.1732 | 2.8673 | 0.3031 | 23 |
| 6 | Autoformer (compact) | 74.0787 | 7.7252 | 8.6069 | -5.2793 | 1 |

**Reading the table:** RouteTS (K=3) has the lowest MSE, RMSE and highest R² on both all channels and OT. Linear (all channels) and NLinear (OT) have marginally lower MAE. The compact Autoformer — an educational adaptation, not the official implementation — performs worst in this setup and should not be read as a verdict on the original Autoformer.

![MSE comparison, all 7 channels](images/mse-comparison-all-channels.png)

![MSE comparison, OT only](images/mse-comparison-ot.png)

![Baseline forecasts, first test window (OT)](ETTh1_baseline_forecasts.png)

## RouteTS K selection (stored notebook output)

Source: stored outputs in [`RouteTS_ETTh1.ipynb`](RouteTS_ETTh1.ipynb). K was selected by validation MSE, keeping the test set for final evaluation only.

| K | Best epoch | Validation MSE (standardised) |
|---:|---:|---:|
| **3** | 1 | **0.342743** |
| 0 | 5 | 0.343895 |
| 5 | 1 | 0.344828 |
| 1 | 2 | 0.345904 |
| full | 1 | 0.346298 |

Selected **K = 3**. Stored test metrics in that notebook run: all 7 channels MSE 10.747235, MAE 1.795426; OT MSE 7.900503, MAE 2.163934 (3,389 test windows).

## Baseline notebook stored output

Source: stored outputs in [`ETTh1_Baseline_Comparison.ipynb`](ETTh1_Baseline_Comparison.ipynb) (batch size 256, max 30 epochs, patience 7, seed 42). These stored values differ slightly from the saved CSV above, which comes from a separate run; both are kept here so the record matches the files in the repo.

| Model | Series | MSE | MAE | Best epoch | Validation MSE (standardised) |
|---|---|---:|---:|---:|---:|
| RouteTS | All channels | 10.744724 | 1.793612 | 1 | 0.342743 |
| RouteTS | OT | 7.898942 | 2.162798 | 1 | 0.342743 |
| DLinear | All channels | 10.859215 | 1.802234 | 30 | 0.350669 |
| DLinear | OT | 8.106319 | 2.172468 | 30 | 0.350669 |
| FITS | All channels | 11.060652 | 1.842564 | 22 | 0.368676 |
| FITS | OT | 8.309547 | 2.230341 | 22 | 0.368676 |
| NLinear | All channels | 11.139570 | 1.850979 | 21 | 0.371268 |
| NLinear | OT | 8.358652 | 2.240724 | 21 | 0.371268 |
| Linear | All channels | 11.340085 | 1.862453 | 30 | 0.378021 |
| Linear | OT | 8.549617 | 2.263116 | 30 | 0.378021 |
| Autoformer (compact) | All channels | 16.423088 | 2.276404 | 7 | 0.447085 |
| Autoformer (compact) | OT | 11.614174 | 2.741752 | 7 | 0.447085 |

In this stored run too, RouteTS has the lowest MSE and MAE on both all channels and OT, with DLinear second.
