# Phase 40.4 — CausalInferenceOptimizer

## Overview

The **CausalInferenceOptimizer** implements advanced treatment effect estimation methods including Double/Debiased Machine Learning (Chernozhukov et al. 2018), inverse propensity weighting, doubly robust estimation, and instrumental variable methods.

## Architecture

```
┌──────────────────────────────────────────────┐
│      CausalInferenceOptimizer                │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ DMLEstimator     │  │ IPWEstimator    │   │
│  │ -cross_fitting   │  │ -propensity_model│  │
│  │ -nuisance_model  │  │ -stabilized_wts │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     DoublyRobustEstimator          │      │
│  │  -AIPW                             │      │
│  │  -TMLE                             │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     IVEstimator                    │      │
│  │  -2SLS                             │      │
│  │  -weak_instrument_test             │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Chernozhukov et al., "Double/Debiased Machine Learning" (Econometrica 2018)
- van der Laan & Rose, "Targeted Learning" (Springer 2011)
- Angrist & Imbens, "Two-Stage Least Squares with Heterogeneous Effects" (JASA 1995)
