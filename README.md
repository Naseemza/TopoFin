# TopoFin

**Persistent Homology Signals of Equity Crashes Track Volatility and the Market Mode: The TopoFin Out-of-Sample Audit**

*Naseem Zoha Ansari & Amit Chakraborty*  
Department of Mathematics, Sikkim University, Gangtok, India  
Corresponding author: `achakraborty@cus.ac.in`

## Overview

**TopoFin** is a reproducible, real-time, out-of-sample audit framework for evaluating persistent homology (PH) early-warning indicators of equity market crashes. Across **24 US and Indian equities (2005–2026)** and **7 and 9 global equity indices (2000–2026)**, TopoFin systematically tests four Vietoris–Rips persistent homology formulations against pure forward 30-day drawdown targets (8% and 15%) using a 40-day label-maturity embargo, 100-draw surrogate ensembles, and moving-block bootstrap inference:

1. **Formulation 1 (Single-Asset Takens Embeddings & MPB-1):** R³ Takens delay embeddings (W=126, S=10) comparing RAW vs. window-standardized (`WIN_Z`) clouds, signed vs. unsigned scoring, volatility-residualized H1, and 100-draw i.i.d. / IAAFT surrogates.
2. **Formulation 2 (Non-Circular Episode Retrieval):** Symbolic trajectory retrieval across 957 non-overlapping 12-window episodes with a ±90-day contemporaneous exclusion window.
3. **Formulation 3 (Multi-Index Return Clouds):** Cross-sectional return clouds (7 and 9 global indices, daily and 5-day overlapping modes) comparing RAW vs. `WIN_Z` persistence landscapes against 100-draw column-permuted surrogates.
4. **Formulation 4 (Scale-Invariant Mantegna Correlation Graphs):** Correlation-distance Vietoris–Rips complexes across four equity panels (23S Global, 24S Global, US 11S, India 12S) with leave-one-out (LOO) market residualization, 100-draw Wishart RMT / t4 / time-block residual nulls, and period-matched walk-forward evaluation.

## Key Empirical Findings

- **Scale-Mediated Parity & Sign Attribution (F1):** On forward 30-day 8% drawdowns, signed raw Takens H1 total persistence achieves AUROC **0.581** vs. **0.584** for a parsimonious HAR-style average volatility benchmark (cluster-aware block-bootstrap difference +0.0034, 95% CI [-0.0182, +0.0265], TOST p = 0.0115 at ±0.030). Unsigned root-mean-square scoring discards **0.061–0.073** AUROC on matched channels.
- **Collapse Under Amplitude Removal (F1 & F3):** Window standardization (`WIN_Z`) drops single-stock H1 AUROC to **0.506**, volatility-residualized H1 drops to **0.521**, and 100-draw within-window surrogates reproduce both single-stock trajectories (mean rho ≈ 0.80–0.81) and multi-index AUROC.
- **Correlation-Space Spectral Collinearity & OOS Lift (F4):** Raw H0 minimum-spanning-tree (MST) length correlates at rho = -0.96 to -0.99 (Spearman) with the linear PCA Absorption Ratio. Period-matched OOS intervals for LOO-residualized H1 (L2) all span 0.50, yielding no detectable incremental lift over HAR-style volatility in expanding logistic regressions (ΔAUROC in [-0.0105, +0.0021] across C in {0.01, 0.1, 1.0, 10.0}) or unfitted causal rank averages (panel MDEs 0.034–0.184).
- **TopoFin Five-Gate Protocol:** Consolidates alert-burden parity, signed/amplitude controls, 100-draw surrogates, LOO residualization against RMT/block nulls, and period-matched OOS power checks into an actionable standard for future financial TDA studies.

## Frozen Dataset Integrity
- **File:** `data/topofin_adj_close_snapshot.csv` (6,985 × 35 daily adjusted closes)
- **SHA-256:** `7cc0fd5453d757187046d567aff6f8c86181899aa4635728d9fc01421a84bd1c`

## Requirements
pip install numpy pandas scipy scikit-learn matplotlib ripser persim gudhi

## Citation
@article{ansari2026topofin,
  title   = {Persistent Homology Signals of Equity Crashes Track Volatility and the Market Mode: The TopoFin Out-of-Sample Audit},
  author  = {Ansari, Naseem Zoha and Chakraborty, Amit},
  year    = {2026},
  note    = {Department of Mathematics, Sikkim University}
}

## License
MIT License — see `LICENSE` for details.
