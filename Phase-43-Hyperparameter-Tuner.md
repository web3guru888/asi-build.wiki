# Phase 43.3 — HyperparameterTuner

## Overview

The **HyperparameterTuner** implements hyperparameter optimization methods including Bayesian optimization (Snoek et al. 2012), Hyperband (Li et al. 2018), BOHB (Falkner et al. 2018), and Tree-structured Parzen Estimator (Bergstra et al. 2011).

## Architecture

```
┌──────────────────────────────────────────────┐
│        HyperparameterTuner                   │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ BayesianOptimizer│  │ BanditScheduler │   │
│  │ -GP surrogate    │  │ -Hyperband      │   │
│  │ -acquisition_fn  │  │ -ASHA          │   │
│  │ -EI/UCB/PI       │  │ -successive_halv│  │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     BOHB                           │      │
│  │  -Bayesian + Hyperband             │      │
│  │  -KDE surrogate                    │      │
│  │  -multi_fidelity                   │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     TPE                            │      │
│  │  -tree_parzen_estimator            │      │
│  │  -l(x) / g(x) density ratio       │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Snoek et al., "Practical Bayesian Optimization of ML Algorithms" (NeurIPS 2012)
- Li et al., "Hyperband: A Novel Bandit-Based Approach to HPO" (JMLR 2018)
- Falkner et al., "BOHB: Robust and Efficient HPO at Scale" (ICML 2018)
- Bergstra et al., "Algorithms for Hyper-Parameter Optimization" (NeurIPS 2011)
