# *Core Ecosystem Two-Tier Benchmarks (Per-Dataset & Per-Model)

- **Central Benchmark Portal:** [https://chatchawich-c.github.io/CoreHub/benchmarks/](https://chatchawich-c.github.io/CoreHub/benchmarks/)
- **Dataset Catalog (with DOIs):** [https://chatchawich-c.github.io/CoreHub/datasets/](https://chatchawich-c.github.io/CoreHub/datasets/)

## Ecosystem Summary

| Spoke | Version | Peak RSS | Zenodo DOI | Z3 Verification |
| :--- | :--- | :--- | :--- | :--- |
| [anemocore](https://chatchawich-c.github.io/AnemoCore) | `v0.3.5` | `278.5 MiB` | `10.5281/zenodo.24495520` | `PASS` |
| [aetiocore](https://chatchawich-c.github.io/AetioCore) | `v0.1.6` | `195.9 MiB` | `10.5281/zenodo.24568459` | `PASS` |
| [stromacore](https://chatchawich-c.github.io/StromaCore) | `v0.1.2` | `241.7 MiB` | `10.5281/zenodo.24572199` | `PASS` |
| [invariacore](https://chatchawich-c.github.io/InvariaCore) | `v0.2.2` | `284.1 MiB` | `10.5281/zenodo.24570209` | `PASS` |

> **Peak RSS Note:** **Standalone Engine Footprint (`28.86 – 30.13 MiB`)** reflects pure-Rust `*Core` execution (5x below the `150.0 MiB` budget), whereas **Comparative Harness Footprint (`196.1 – 281.7 MiB`)** reflects process-level Peak RSS when co-loading Python baselines (`pandas`, `pyarrow`, `xgboost`, `lightgbm`, `catboost`, `ngboost`) in the same Two-Tier comparative harness.


---

# Benchmark Dataset Catalog

All benchmarks follow a **Two-Tier Evaluation Protocol** with a **Zero-Duplication Data Policy** (Tier II datasets are read-only from their original local paths; CI environments without external files gracefully skip Tier II).

## AnemoCore (`10.5281/zenodo.24495520`)
| Dataset / Suite | Tier | DOI / Source | Rows | Key Features / Schema | Notes |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `Weibull-MLE` & `PowerCurve-Proxy` | Tier I (Synthetic) | `SEED=42` | 2,000 / 1,500 | `ws`, `turbulence`, `power_pu` | Warm-up=3, repeats=15 |
| `DB3_Kelmarsh_2021_2022.parquet` | Tier II (Real-World) | [`10.5281/zenodo.16807551`](https://doi.org/10.5281/zenodo.16807551) | 630,720 | `ws`, `power_kw`, `t_amb`, `pitch`, `rpm` | Sampled `max_rows=4000` |
| `DB4_Penmanshiel_2021_2022.parquet` | Tier II (Real-World) | [`10.5281/zenodo.5946808`](https://doi.org/10.5281/zenodo.5946808) | 1,471,680 | `ws`, `power_kw`, `t_amb`, `pitch`, `rpm` | Sampled `max_rows=4000` |
| `Cleaned 10-min Per-Unit SCADA` | Tier II (Real-World) | [`10.5281/zenodo.23646100`](https://doi.org/10.5281/zenodo.23646100) | — | `kelmarsh.csv`, `penmanshiel.csv`, `edp.csv` | Harmonized 3-farm |
| `SMARTEOLE Wake Steering (1-min)` | Tier II (Real-World) | [`10.5281/zenodo.7342466`](https://doi.org/10.5281/zenodo.7342466) | — | `SMARTEOLE_WakeSteering_SCADA_1minData.csv` | Wake steering & Lidar |

## AetioCore (`10.5281/zenodo.24568459`)
| Dataset / Suite | Tier | DOI / Source | Rows | Key Features / Schema | Notes |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `do(LX)-Intervention` | Tier I (Synthetic) | `SEED=42` | 1,500 | 6 Gaussian features, `do(X0 += 2.0)` | PLSc-SEM `conv=1e-6` |
| `Industry 4.0 Logistics Triads` | Tier II (Real-World) | [`10.17632/wwsxxbgxtw.2`](https://data.mendeley.com/datasets/wwsxxbgxtw/2) | — | `Original DataBase.csv` (numeric indicators) | Sampled `max_rows=3000` |
| `Extended IMF WEO Forecasts` | Tier II (Real-World) | [`10.17632/259h4x738v.1`](https://data.mendeley.com/datasets/259h4x738v/1) | — | `Extended_WEO_MFPD_Forecasts.xlsx` / `Outturns` | Macro causal proxy |
| `CAIR-CVD-2025` | Tier II (Real-World) | [`10.17632/d9scg7j8fp.1`](https://doi.org/10.17632/d9scg7j8fp.1) | 1,529 | `CVD Dataset.csv` (22 features) | Clinical tabular causal |

## StromaCore (`10.5281/zenodo.24572199`)
| Dataset / Suite | Tier | DOI / Source | Rows | Key Features / Schema | Notes |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `Oblique+OOD+ACI` | Tier I (Synthetic) | `SEED=42` | 1,500 | 10 features + Laplace OOD shift | Online ACI `alpha=0.1` |
| `ENTSO-E / Nordpool Prices` | Tier II (Real-World) | [`transparency.entsoe.eu`](https://transparency.entsoe.eu) | 17,520 | 85 bidding zones (`BZN|*`) | Sampled `max_rows=3000` |
| `EcoIrrigate Soil Moisture` | Tier II (Real-World) | [`10.17632/8x4v7yy3ds.1`](https://doi.org/10.17632/8x4v7yy3ds.1) | — | `kolkata_unified_dataset.csv` | Multi-sensor IoT |
| `customer_features (Gold ETL)` | Tier II (Real-World) | [`10.17632/krt74v58kt.1`](https://data.mendeley.com/datasets/krt74v58kt/1) | — | `customer_features.csv` (625 KB) | E-commerce tabular |

## InvariaCore (`10.5281/zenodo.24570209`)
| Dataset / Suite | Tier | DOI / Source | Rows | Key Features / Schema | Notes |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `StealthID+HeavyUser` | Tier I (Synthetic) | `SEED=42` | 1,600 | 20% Pos, 25% Heavy Neg, 55% Normal | `H1`, `adv_payoff` in `[0,1]` |
| `CARE Wind Farm A Anomalies` | Tier II (Real-World) | [`10.5281/zenodo.10958774`](https://doi.org/10.5281/zenodo.10958774) | 1,196,747 | `wind_speed_3_avg`, `power_30_avg`, `delta_T_bearing_oil`, `thermal_stress_ratio`, `status_type_id` | Sampled `max_rows=4000` |
| `DB5_LaHauteBorne_2014_2015.parquet` | Tier II (Real-World) | [`10.17632/vmyg4yp3s8.2`](https://doi.org/10.17632/vmyg4yp3s8.2) | 335,058 | `ws`, `power_kw`, `t_bearing`, `t_oil`, `is_fault` | Shaft failure R80721 |
| `RED-BASIS-2026 (.jsonl)` | Tier II (Real-World) | [`10.5281/zenodo.21211414`](https://doi.org/10.5281/zenodo.21211414) | — | OKX BTC/ETH/SOL spot-perp basis | Skips 1,004 blank rows; 2026-06-29 shift |
| `Wild Fire Samen Meten API` | Tier II (Real-World) | [`10.21945/ff07401a-5945-4d80-96bd-b90e3e4fe573`](https://doi.org/10.21945/ff07401a-5945-4d80-96bd-b90e3e4fe573) | — | `sensor_data_2026-04-29.csv` | Environmental sensor |


---

# AnemoCore `v0.3.5` Benchmark Summary

- **Zenodo DOI:** [`10.5281/zenodo.24495520`](https://doi.org/10.5281/zenodo.24495520)
- **Comparative Harness Peak RSS:** `278.5 MiB` (includes co-loaded Python baselines: `pandas`, `pyarrow`, `xgboost`, `lightgbm`, `catboost`, `ngboost`)
- **Standalone Pure-Rust Engine Footprint:** `28.86 – 30.13 MiB` (~5x below the `150.0 MiB` budget)

## 1. Breakdown by Dataset

### [Tier I: Synthetic] Weibull-MLE

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `AnemoCore` | `0.000` | `0.072` | `1.210` | `k~2.10, Warmup=3 (stable p99)` |

### [Tier I: Synthetic] PowerCurve-Proxy

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `AnemoCore` | `0.000` | `0.022` | `0.023` | `RMSE=6.051, MAE=4.364, R2=0.9804` |
| `LightGBM` | `46.132` | `1.350` | `2.595` | `RMSE=1.662, MAE=1.327, R2=0.9985` |
| `NGBoost` | `609.911` | `18.699` | `22.068` | `RMSE=19.378, MAE=18.285, R2=0.7988` |

### [Tier II: Real-World] Kelmarsh-SCADA

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `AnemoCore` | `0.000` | `0.038` | `0.039` | `RMSE=567.566, MAE=458.291, R2=0.0029` |
| `LightGBM` | `23.849` | `2.572` | `6.356` | `RMSE=42.624, MAE=23.404, R2=0.9944` |
| `NGBoost` | `732.339` | `20.341` | `23.361` | `RMSE=270.400, MAE=232.671, R2=0.7737` |

### [Tier II: Real-World] Penmanshiel-SCADA

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `AnemoCore` | `0.000` | `0.039` | `0.135` | `RMSE=315.872, MAE=217.095, R2=0.8064` |
| `LightGBM` | `26.724` | `2.468` | `4.523` | `RMSE=28.528, MAE=15.864, R2=0.9984` |
| `NGBoost` | `656.234` | `20.768` | `22.819` | `RMSE=333.537, MAE=270.540, R2=0.7842` |

### [Tier II: Real-World] LaHauteBorne-PW-AD

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `AnemoCore (A2_PW)` | `0.000` | `0.158` | `0.560` | `A2_PW=35.8275` |

## 2. Breakdown by Model / Engine

### `AnemoCore`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Weibull-MLE | `0.000` | `0.072` | `1.210` | `k~2.10, Warmup=3 (stable p99)` |
| [Tier I: Synthetic] PowerCurve-Proxy | `0.000` | `0.022` | `0.023` | `RMSE=6.051, MAE=4.364, R2=0.9804` |
| [Tier II: Real-World] Kelmarsh-SCADA | `0.000` | `0.038` | `0.039` | `RMSE=567.566, MAE=458.291, R2=0.0029` |
| [Tier II: Real-World] Penmanshiel-SCADA | `0.000` | `0.039` | `0.135` | `RMSE=315.872, MAE=217.095, R2=0.8064` |

### `LightGBM`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] PowerCurve-Proxy | `46.132` | `1.350` | `2.595` | `RMSE=1.662, MAE=1.327, R2=0.9985` |
| [Tier II: Real-World] Kelmarsh-SCADA | `23.849` | `2.572` | `6.356` | `RMSE=42.624, MAE=23.404, R2=0.9944` |
| [Tier II: Real-World] Penmanshiel-SCADA | `26.724` | `2.468` | `4.523` | `RMSE=28.528, MAE=15.864, R2=0.9984` |

### `NGBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] PowerCurve-Proxy | `609.911` | `18.699` | `22.068` | `RMSE=19.378, MAE=18.285, R2=0.7988` |
| [Tier II: Real-World] Kelmarsh-SCADA | `732.339` | `20.341` | `23.361` | `RMSE=270.400, MAE=232.671, R2=0.7737` |
| [Tier II: Real-World] Penmanshiel-SCADA | `656.234` | `20.768` | `22.819` | `RMSE=333.537, MAE=270.540, R2=0.7842` |

### `AnemoCore (A2_PW)`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier II: Real-World] LaHauteBorne-PW-AD | `0.000` | `0.158` | `0.560` | `A2_PW=35.8275` |



## Converged Physical Validation: SMARTEOLE + WindCube Lidar (`10.5281/zenodo.7342466`)

- **Protocol:** Strict Out-of-Sample (`N_cal = 182`, `N_test = 183`, `SEED = 42`), `96 x 48 x 40` 3D LBM-LES (`1,600` convective flush-through steps, `tau0 = 0.54`, `u_inlet = 0.08`, Trilinear Interpolation)
- **Formal Certificates (`emit_smt2` / `emit_lean4`):** `PASS` | **Process Peak RSS:** `199.99 MiB` | **Yaw Steering Deficit Delta (Obs vs LBM-3D):** `-0.0297` vs `-0.0054`

| Engine | Out-of-Sample `Deficit_MAE` | Out-of-Sample `L2 / RMSE` | Wall-Clock (ms) | `MLUPS` |
| :--- | ---: | ---: | ---: | ---: |
| `AnemoCore (Analytic-Wake)` | `0.0316` | `0.0880` | `15.03` | — |
| `AnemoCore (Parabolic-ROM)` | `0.0726` | `0.0906` | `25.73` | — |
| `AnemoCore (LBM-3D-LES Converged)` | `0.0896` | `0.1035` | `235950.02` | `2.50` |

![anemocore Latency](synced/anemocore/figures/latency.svg)

---

# AetioCore `v0.1.6` Benchmark Summary

- **Zenodo DOI:** [`10.5281/zenodo.24568459`](https://doi.org/10.5281/zenodo.24568459)
- **Comparative Harness Peak RSS:** `195.9 MiB` (includes co-loaded Python baselines: `pandas`, `pyarrow`, `xgboost`, `lightgbm`, `catboost`, `ngboost`)
- **Standalone Pure-Rust Engine Footprint:** `28.86 – 30.13 MiB` (~5x below the `150.0 MiB` budget)

## 1. Breakdown by Dataset

### [Tier I: Synthetic] do(LX)-Intervention

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `aetiocore-sem` | `5.625` | `0.006` | `0.007` | `Intervention_RMSE=0.1470, ATE_Error=0.0000, conv=1e-6` |
| `aetiocore-sem-dl` | `17.482` | `0.006` | `0.006` | `Intervention_RMSE=0.1470, ATE_Error=0.0000` |
| `XGBoost` | `47.232` | `0.723` | `1.404` | `Intervention_RMSE=1.0990, ATE_Error=0.5208` |
| `NGBoost` | `528.434` | `18.719` | `21.983` | `Intervention_RMSE=4.4899, ATE_Error=3.4525` |

### [Tier I: Synthetic] Chatterjee-Rank-DAG

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `AetioCore (Chatterjee-xi)` | `0.000` | `0.422` | `0.475` | `xi=0.9851, Delta_xi=0.7004, MonotoneErr=0.0e+00` |

## 2. Breakdown by Model / Engine

### `aetiocore-sem`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] do(LX)-Intervention | `5.625` | `0.006` | `0.007` | `Intervention_RMSE=0.1470, ATE_Error=0.0000, conv=1e-6` |

### `aetiocore-sem-dl`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] do(LX)-Intervention | `17.482` | `0.006` | `0.006` | `Intervention_RMSE=0.1470, ATE_Error=0.0000` |

### `XGBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] do(LX)-Intervention | `47.232` | `0.723` | `1.404` | `Intervention_RMSE=1.0990, ATE_Error=0.5208` |

### `NGBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] do(LX)-Intervention | `528.434` | `18.719` | `21.983` | `Intervention_RMSE=4.4899, ATE_Error=3.4525` |

### `AetioCore (Chatterjee-xi)`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Chatterjee-Rank-DAG | `0.000` | `0.422` | `0.475` | `xi=0.9851, Delta_xi=0.7004, MonotoneErr=0.0e+00` |



![aetiocore Latency](synced/aetiocore/figures/latency.svg)

---

# StromaCore `v0.1.2` Benchmark Summary

- **Zenodo DOI:** [`10.5281/zenodo.24572199`](https://doi.org/10.5281/zenodo.24572199)
- **Comparative Harness Peak RSS:** `241.7 MiB` (includes co-loaded Python baselines: `pandas`, `pyarrow`, `xgboost`, `lightgbm`, `catboost`, `ngboost`)
- **Standalone Pure-Rust Engine Footprint:** `28.86 – 30.13 MiB` (~5x below the `150.0 MiB` budget)

## 1. Breakdown by Dataset

### [Tier I: Synthetic] Oblique+OOD+ACI

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `StromaCore` | `577.526` | `0.443` | `0.511` | `RMSE=0.264, OOD_RMSE=1.049, SeqRMSE=0.264, Cov=0.89, CRPS=0.150, ACI=21.97ms (98.0%)` |
| `XGBoost` | `94.883` | `0.355` | `0.387` | `RMSE=0.901, OOD_RMSE=1.412, SeqRMSE=0.901, Cov=0.90, CRPS=0.514, ACI=29.57ms (98.8%)` |
| `LightGBM` | `136.580` | `2.051` | `4.328` | `RMSE=1.001, OOD_RMSE=1.521, SeqRMSE=1.001, Cov=0.89, CRPS=0.558, ACI=23.32ms (91.9%)` |
| `CatBoost` | `154.424` | `0.706` | `1.236` | `RMSE=0.703, OOD_RMSE=1.151, SeqRMSE=0.703, Cov=0.90, CRPS=0.412, ACI=20.28ms (96.6%)` |
| `NGBoost` | `548.984` | `18.156` | `172.767` | `RMSE=2.568, OOD_RMSE=2.646, SeqRMSE=2.568, Cov=0.89, CRPS=1.556, ACI=20.55ms (53.1%)` |

### [Tier I: Synthetic] Born-ACI-Step

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `StromaCore (Born-ACI)` | `0.000` | `2.778` | `4.329` | `Cov=1.00, PerStep=0.0556ms (vs 817.349ms)` |

### [Tier II: Real-World] ENTSO-E-SpectralGap

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `StromaCore (FP-Gap)` | `0.000` | `0.028` | `0.059` | `DeltaE=3.3620, Tau=0.30` |

## 2. Breakdown by Model / Engine

### `StromaCore`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Oblique+OOD+ACI | `577.526` | `0.443` | `0.511` | `RMSE=0.264, OOD_RMSE=1.049, SeqRMSE=0.264, Cov=0.89, CRPS=0.150, ACI=21.97ms (98.0%)` |

### `XGBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Oblique+OOD+ACI | `94.883` | `0.355` | `0.387` | `RMSE=0.901, OOD_RMSE=1.412, SeqRMSE=0.901, Cov=0.90, CRPS=0.514, ACI=29.57ms (98.8%)` |

### `LightGBM`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Oblique+OOD+ACI | `136.580` | `2.051` | `4.328` | `RMSE=1.001, OOD_RMSE=1.521, SeqRMSE=1.001, Cov=0.89, CRPS=0.558, ACI=23.32ms (91.9%)` |

### `CatBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Oblique+OOD+ACI | `154.424` | `0.706` | `1.236` | `RMSE=0.703, OOD_RMSE=1.151, SeqRMSE=0.703, Cov=0.90, CRPS=0.412, ACI=20.28ms (96.6%)` |

### `NGBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Oblique+OOD+ACI | `548.984` | `18.156` | `172.767` | `RMSE=2.568, OOD_RMSE=2.646, SeqRMSE=2.568, Cov=0.89, CRPS=1.556, ACI=20.55ms (53.1%)` |

### `StromaCore (Born-ACI)`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Born-ACI-Step | `0.000` | `2.778` | `4.329` | `Cov=1.00, PerStep=0.0556ms (vs 817.349ms)` |

### `StromaCore (FP-Gap)`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier II: Real-World] ENTSO-E-SpectralGap | `0.000` | `0.028` | `0.059` | `DeltaE=3.3620, Tau=0.30` |



![stromacore Latency](synced/stromacore/figures/latency.svg)

---

# InvariaCore `v0.2.2` Benchmark Summary

- **Zenodo DOI:** [`10.5281/zenodo.24570209`](https://doi.org/10.5281/zenodo.24570209)
- **Comparative Harness Peak RSS:** `284.1 MiB` (includes co-loaded Python baselines: `pandas`, `pyarrow`, `xgboost`, `lightgbm`, `catboost`, `ngboost`)
- **Standalone Pure-Rust Engine Footprint:** `28.86 – 30.13 MiB` (~5x below the `150.0 MiB` budget)

## 1. Breakdown by Dataset

### [Tier I: Synthetic] StealthID+HeavyUser

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `InvariaCore` | `0.014` | `0.008` | `0.012` | `Prec=0.821, Rec=0.981, F1=0.894, AUC=0.996, FAR=0.055` |
| `InvariaCore-DL` | `0.014` | `0.031` | `0.103` | `Prec=0.448, Rec=0.971, F1=0.613, AUC=0.951, FAR=0.310` |
| `SQL Rule-Based` | `0.000` | `0.008` | `0.009` | `Prec=0.390, Rec=0.709, F1=0.503, AUC=0.781, FAR=0.287` |
| `XGBoost` | `45.845` | `0.446` | `0.625` | `Prec=0.889, Rec=0.932, F1=0.910, AUC=0.994, FAR=0.030` |
| `LightGBM` | `48.100` | `2.671` | `4.404` | `Prec=0.905, Rec=0.922, F1=0.913, AUC=0.995, FAR=0.025` |
| `CatBoost` | `156.178` | `0.403` | `0.431` | `Prec=0.906, Rec=0.932, F1=0.919, AUC=0.995, FAR=0.025` |
| `NGBoost` | `255.657` | `9.877` | `13.293` | `Prec=0.922, Rec=0.922, F1=0.922, AUC=0.993, FAR=0.020` |

### [Tier I: Synthetic] Rank-eProcess-Stream

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `InvariaCore (Rank-eProcess)` | `0.000` | `0.002` | `0.010` | `Triggered=False, Wealth=0.006, AnytimeFAR<=0.05` |

### [Tier II: Real-World] CARE-Rank-Sheaf-15pct-FDIA

| Engine | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| `InvariaCore (Rank-Sheaf)` | `1.127` | `0.001` | `0.001` | `L1_Energy=0.07 (15% FDIA)` |

## 2. Breakdown by Model / Engine

### `InvariaCore`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] StealthID+HeavyUser | `0.014` | `0.008` | `0.012` | `Prec=0.821, Rec=0.981, F1=0.894, AUC=0.996, FAR=0.055` |

### `InvariaCore-DL`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] StealthID+HeavyUser | `0.014` | `0.031` | `0.103` | `Prec=0.448, Rec=0.971, F1=0.613, AUC=0.951, FAR=0.310` |

### `SQL Rule-Based`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] StealthID+HeavyUser | `0.000` | `0.008` | `0.009` | `Prec=0.390, Rec=0.709, F1=0.503, AUC=0.781, FAR=0.287` |

### `XGBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] StealthID+HeavyUser | `45.845` | `0.446` | `0.625` | `Prec=0.889, Rec=0.932, F1=0.910, AUC=0.994, FAR=0.030` |

### `LightGBM`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] StealthID+HeavyUser | `48.100` | `2.671` | `4.404` | `Prec=0.905, Rec=0.922, F1=0.913, AUC=0.995, FAR=0.025` |

### `CatBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] StealthID+HeavyUser | `156.178` | `0.403` | `0.431` | `Prec=0.906, Rec=0.932, F1=0.919, AUC=0.995, FAR=0.025` |

### `NGBoost`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] StealthID+HeavyUser | `255.657` | `9.877` | `13.293` | `Prec=0.922, Rec=0.922, F1=0.922, AUC=0.993, FAR=0.020` |

### `InvariaCore (Rank-eProcess)`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier I: Synthetic] Rank-eProcess-Stream | `0.000` | `0.002` | `0.010` | `Triggered=False, Wealth=0.006, AnytimeFAR<=0.05` |

### `InvariaCore (Rank-Sheaf)`

| Dataset / Suite | Fit (ms) | Infer p50 (ms) | Infer p99 (ms) | Metric (Accuracy / Error / Guarantee) |
| :--- | ---: | ---: | ---: | :--- |
| [Tier II: Real-World] CARE-Rank-Sheaf-15pct-FDIA | `1.127` | `0.001` | `0.001` | `L1_Energy=0.07 (15% FDIA)` |



![invariacore Latency](synced/invariacore/figures/latency.svg)

---


---
Copyright &copy; 2026 Chatchawich Chaihong (ORCID: 0009-0000-7379-5738) &mdash; EU Erasmus+ CBHE ECO-WIND (Grant No. ERASMUS-EDU-2025-CBHE-101177220)
