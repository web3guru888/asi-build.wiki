# Phase 39.3 — CounterfactualGenerator

## Overview

The **CounterfactualGenerator** produces counterfactual explanations following Wachter et al. (2018) and DiCE (Mothilal et al. 2020). Generates minimal perturbations that change the model prediction, answering "what would need to change for a different outcome?"

## Architecture

```
┌──────────────────────────────────────────────┐
│        CounterfactualGenerator               │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ WachterCF        │  │ DiCEGenerator   │   │
│  │ -gradient_opt    │  │ -diverse_set    │   │
│  │ -proximity_loss  │  │ -feasibility    │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     ConstraintManager              │      │
│  │  -actionability                    │      │
│  │  -causal_constraints               │      │
│  │  -plausibility                     │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     CounterfactualValidator        │      │
│  │  -validity_check                   │      │
│  │  -sparsity_score                   │      │
│  │  -diversity_metric                 │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Wachter et al., "Counterfactual Explanations Without Opening the Black Box" (Harvard JLT 2018)
- Mothilal et al., "DiCE: Explaining ML Models Through Diverse CFs" (FAT* 2020)
- Karimi et al., "Algorithmic Recourse: From Counterfactual Explanations to Interventions" (FAccT 2021)
