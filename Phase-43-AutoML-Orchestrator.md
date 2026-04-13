# Phase 43.5 — AutoMLOrchestrator

## Overview

The **AutoMLOrchestrator** is the capstone for Phase 43, integrating search space design, NAS, hyperparameter tuning, and pipeline assembly into a unified AutoML framework with meta-learning, warm-starting, and transfer across tasks.

## Architecture

```
┌──────────────────────────────────────────────────┐
│          AutoMLOrchestrator                       │
│  ┌────────────────┐  ┌─────────────────────┐      │
│  │ TaskAnalyzer    │  │ MetaLearner        │      │
│  │ -meta_features  │  │ -task_similarity   │      │
│  │ -complexity_est │  │ -warm_start        │      │
│  │ -budget_alloc   │  │ -transfer_surrog   │      │
│  └───────┬────────┘  └──────────┬──────────┘      │
│  ┌───────┴───────────────────────┴──────────┐      │
│  │     AutoMLPipeline                       │      │
│  │  -search_space → NAS → HPO → ensemble    │      │
│  │  -budget_management                      │      │
│  │  -early_stopping                         │      │
│  └──────────────────────────────────────────┘      │
└──────────────────────────────────────────────────┘
```

## References

- He et al., "AutoML: A Survey of the State-of-the-Art" (KBS 2021)
- Hutter et al., "Automated Machine Learning" (Springer 2019)
