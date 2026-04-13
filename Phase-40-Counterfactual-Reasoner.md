# Phase 40.3 — CounterfactualReasoner

## Overview

The **CounterfactualReasoner** computes structural counterfactuals using Pearl's three-step process (abduction, action, prediction) and Rubin's potential outcomes framework. Supports individual-level counterfactual queries and counterfactual fairness analysis.

## Architecture

```
┌──────────────────────────────────────────────┐
│        CounterfactualReasoner                │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ StructuralCF     │  │ PotentialOutcomes│   │
│  │ -abduction()     │  │ -ATE estimation  │   │
│  │ -action()        │  │ -ATT/ATU         │   │
│  │ -prediction()    │  │ -CATE            │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     FairnessAnalyzer               │      │
│  │  -counterfactual_fairness          │      │
│  │  -path_specific_effects            │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Pearl, "Causality" ch. 7 — Structural counterfactuals
- Rubin, "Causal Inference Using Potential Outcomes" (JASA 2005)
- Kusner et al., "Counterfactual Fairness" (NeurIPS 2017)
