# ECO-WIND Benchmarks (`ecowind-benchmarks`)

Reproducible multi-scale benchmark suite and empirical evaluation archive for the Pure-Rust `*Core` scientific ecosystem (`CoreHub v0.1.3`, `AnemoCore v0.3.5`, `AetioCore v0.1.6`, `StromaCore v0.1.2`, `InvariaCore v0.2.2`).

## Portal & Artifact Links

- **Central Benchmark Portal:** [https://chatchawich-c.github.io/CoreHub/benchmarks/](https://chatchawich-c.github.io/CoreHub/benchmarks/)
- **Dataset Catalog (with DOIs):** [https://chatchawich-c.github.io/CoreHub/datasets/](https://chatchawich-c.github.io/CoreHub/datasets/)
- **Full Two-Tier Results (Per-Dataset & Per-Model):** [docs/benchmarks/CORE_ECOSYSTEM_BENCHMARKS.md](docs/benchmarks/CORE_ECOSYSTEM_BENCHMARKS.md)

## Ecosystem Matrix

| Spoke | Version | Peak RSS | Zenodo DOI | Z3 Verification |
| :--- | :--- | :--- | :--- | :--- |
| [anemocore](https://chatchawich-c.github.io/AnemoCore) | `v0.3.5` | `278.5 MiB` | `10.5281/zenodo.24495520` | `PASS` |
| [aetiocore](https://chatchawich-c.github.io/AetioCore) | `v0.1.6` | `195.9 MiB` | `10.5281/zenodo.24568459` | `PASS` |
| [stromacore](https://chatchawich-c.github.io/StromaCore) | `v0.1.2` | `241.7 MiB` | `10.5281/zenodo.24572199` | `PASS` |
| [invariacore](https://chatchawich-c.github.io/InvariaCore) | `v0.2.2` | `284.1 MiB` | `10.5281/zenodo.24570209` | `PASS` |

> **Peak RSS Note:** **Standalone Engine Footprint (`28.86 – 30.13 MiB`)** reflects pure-Rust `*Core` execution (5x below the `150.0 MiB` budget), whereas **Comparative Harness Footprint (`196.1 – 281.7 MiB`)** reflects process-level Peak RSS when co-loading Python baselines (`pandas`, `pyarrow`, `xgboost`, `lightgbm`, `catboost`, `ngboost`) in the same Two-Tier comparative harness.


---
Copyright &copy; 2026 Chatchawich Chaihong (ORCID: 0009-0000-7379-5738) &mdash; EU Erasmus+ CBHE ECO-WIND (Grant No. ERASMUS-EDU-2025-CBHE-101177220)
