# Phase 43.4 — PipelineAssembler

## Overview

The **PipelineAssembler** automates end-to-end ML pipeline construction including feature engineering, model selection, preprocessing, and ensemble assembly. Follows Auto-sklearn (Feurer et al. 2015) and AutoGluon approaches.

## Architecture

```
┌──────────────────────────────────────────────┐
│          PipelineAssembler                   │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ FeatureEngineer  │  │ ModelSelector   │   │
│  │ -auto_transform  │  │ -algorithm_pool │   │
│  │ -feature_select  │  │ -meta_features  │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     EnsembleBuilder                │      │
│  │  -model_selection                  │      │
│  │  -stacking                         │      │
│  │  -Caruana_ensemble_selection       │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     PipelineOptimizer              │      │
│  │  -CASH (combined algo & HP)        │      │
│  │  -budget_allocation                │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Feurer et al., "Efficient and Robust Automated Machine Learning" (NeurIPS 2015)
- Erickson et al., "AutoGluon-Tabular" (ICML AutoML Workshop 2020)
- Caruana et al., "Ensemble Selection from Libraries of Models" (ICML 2004)
