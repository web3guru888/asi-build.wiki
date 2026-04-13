# Phase 40.4 — CausalInferenceOptimizer

## Overview

The CausalInferenceOptimizer provides a comprehensive toolkit of statistical estimation methods for causal inference, including doubly robust estimation, inverse propensity weighting, matching, synthetic controls, difference-in-differences, and regression discontinuity designs.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                CausalInferenceOptimizer                    │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   Doubly     │  │    IPW       │  │   Matching   │   │
│  │   Robust     │  │  Estimator   │  │   Methods    │   │
│  │  (DML/AIPW)  │  │              │  │  (NN/CEM)    │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
│         └──────────────────┼─────────────────┘           │
│                     ┌──────▼───────┐                     │
│                     │   Effect     │                     │
│                     │  Aggregator  │                     │
│                     └──────┬───────┘                     │
│         ┌──────────────────┼─────────────────┐           │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐   │
│  │  Synthetic   │  │   Diff-in-   │  │  Regression  │   │
│  │  Controls    │  │   Diff (DiD) │  │  Discontin.  │   │
│  └──────────────┘  └──────────────┘  └──────────────┘   │
└──────────────────────────────────────────────────────────┘
```

## Key Methods

### Inverse Propensity Weighting (IPW)

Reweight observations by the inverse probability of treatment:

```
ATE_IPW = (1/n) Σᵢ [Tᵢ·Yᵢ/e(Xᵢ) - (1-Tᵢ)·Yᵢ/(1-e(Xᵢ))]
```

where e(X) = P(T=1|X) is the propensity score.

**Pros**: Consistent when propensity model correct
**Cons**: High variance with extreme propensity scores

### Doubly Robust / AIPW

Combines outcome modeling and propensity weighting:

```
ATE_DR = (1/n) Σᵢ [μ̂₁(Xᵢ) - μ̂₀(Xᵢ)
         + Tᵢ(Yᵢ - μ̂₁(Xᵢ))/e(Xᵢ)
         - (1-Tᵢ)(Yᵢ - μ̂₀(Xᵢ))/(1-e(Xᵢ))]
```

**Double robustness**: Consistent if *either* the outcome model μ̂ or the propensity model e is correct.

### Double/Debiased Machine Learning (DML)

Chernozhukov et al. (2018) framework for ML-based nuisance estimation:

1. **Cross-fitting**: Split data into K folds to avoid overfitting
2. **Residualization**: Regress out nuisance parameters
3. **Neyman orthogonality**: Estimator insensitive to first-stage errors

```
θ̂_DML = [Σᵢ (Tᵢ - ê₋ᵢ(Xᵢ))²]⁻¹ · Σᵢ (Tᵢ - ê₋ᵢ(Xᵢ))(Yᵢ - μ̂₋ᵢ(Xᵢ))
```

Achieves √n-consistency even with slow-converging ML models.

### Matching Methods

| Method | Description | When to Use |
|--------|------------|-------------|
| Nearest Neighbor | Match on propensity or Mahalanobis distance | General purpose |
| Coarsened Exact (CEM) | Coarsen, exact match, then analyze | Low-dimensional |
| Optimal | Minimize total distance | Small samples |
| Genetic | Evolutionary optimization of balance | Many covariates |

**Balance diagnostic**: Standardized Mean Difference (SMD) < 0.1 for all covariates.

### Synthetic Control Method

For panel data with a single treated unit (Abadie et al. 2010):

```
minimize  ‖X₁ - X₀W‖  (pre-treatment fit)
subject to  W ≥ 0, Σwⱼ = 1

Treatment effect = Y₁ₜ - Σⱼ ŵⱼ · Y₀ⱼₜ  (post-treatment gap)
```

**Inference**: Placebo tests — apply method to each control unit and compute permutation p-value.

### Difference-in-Differences (DiD)

```
ATE_DiD = (Ȳ_treated,post - Ȳ_treated,pre) - (Ȳ_control,post - Ȳ_control,pre)
```

**Key assumption**: Parallel trends — absent treatment, treated and control groups would have followed the same trajectory.

### Regression Discontinuity (RDD)

Exploits threshold-based treatment assignment:

```
ATE_RDD = lim_{x↓c} E[Y|X=x] - lim_{x↑c} E[Y|X=x]
```

**Sharp RDD**: Treatment deterministically assigned at cutoff
**Fuzzy RDD**: Treatment probability jumps at cutoff (use IV/2SLS)

## Data Models

```python
@dataclass(frozen=True)
class InferenceResult:
    method: EstimationMethod
    point_estimate: float
    standard_error: float
    confidence_interval: tuple[float, float]
    p_value: float
    n_treated: int
    n_control: int
    diagnostics: tuple[tuple[str, str], ...]
```

## Method Selection Guide

| Criterion | Best Method |
|-----------|------------|
| RCT data | Simple difference in means |
| Rich covariates, cross-section | DML or Doubly Robust |
| Panel data, single treated unit | Synthetic Control |
| Panel data, multiple treated units | DiD |
| Threshold treatment | RDD |
| Instrument available | IV / 2SLS |

## References

- Chernozhukov et al. (2018) — Double/debiased ML
- Imbens & Rubin (2015) — Design-based inference
- Abadie, Diamond & Hainmueller (2010) — Synthetic controls
- Angrist & Pischke (2009) — DiD, RDD, IV
- Robins, Rotnitzky & Zhao (1994) — Doubly robust estimation

## Related

- Issue: [#812](https://github.com/web3guru888/asi-build/issues/812)
- Previous: [Phase 40.3 — Counterfactual Reasoner](Phase-40-Counterfactual-Reasoner)
- Next: [Phase 40.5 — Causal Orchestrator](Phase-40-Causal-Orchestrator)
