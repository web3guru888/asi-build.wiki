# Phase 39.1 — FeatureAttributor

## Overview

The **FeatureAttributor** implements feature attribution methods for model interpretability, including SHAP (Lundberg & Lee 2017), LIME (Ribeiro et al. 2016), and Integrated Gradients (Sundararajan et al. 2017). Provides local and global explanations with theoretical guarantees.

## Architecture

```
┌──────────────────────────────────────────────┐
│           FeatureAttributor                  │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ SHAPExplainer    │  │ LIMEExplainer   │   │
│  │ -KernelSHAP      │  │ -TabularLIME    │   │
│  │ -TreeSHAP        │  │ -ImageLIME      │   │
│  │ -DeepSHAP        │  │ -TextLIME       │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     GradientAttribution            │      │
│  │  -IntegratedGradients              │      │
│  │  -SmoothGrad                       │      │
│  │  -GradientInput                    │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     AttributionValidator           │      │
│  │  -sensitivity_check                │      │
│  │  -implementation_invariance        │      │
│  │  -completeness_axiom               │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Attribution Methods

| Method | Model-Agnostic | Axioms Satisfied | Complexity |
|--------|---------------|-----------------|------------|
| KernelSHAP | ✓ | Shapley axioms | O(2^n approx) |
| TreeSHAP | ✗ (trees) | Shapley axioms | O(TLD²) |
| LIME | ✓ | Local fidelity | O(n_samples) |
| Integrated Gradients | ✗ (differentiable) | Completeness, Sensitivity | O(n_steps) |

## References

- Lundberg & Lee, "A Unified Approach to Interpreting Model Predictions" (NeurIPS 2017)
- Ribeiro et al., "Why Should I Trust You? Explaining Predictions of Any Classifier" (KDD 2016)
- Sundararajan et al., "Axiomatic Attribution for Deep Networks" (ICML 2017)
