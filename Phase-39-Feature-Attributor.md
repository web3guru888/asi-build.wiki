# Phase 39.1 — FeatureAttributor

## Overview

The FeatureAttributor provides model-agnostic and model-specific feature attribution methods, computing per-feature importance scores that explain individual predictions. Built on the theoretical foundation of Shapley values from cooperative game theory, with practical implementations including SHAP, LIME, Integrated Gradients, and DeepLIFT.

## Architecture

```
┌──────────────────────────────────────────┐
│            FeatureAttributor             │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │ SHAP     │  │ LIME     │  │Integr. │ │
│  │ Engine   │  │ Engine   │  │Gradient│ │
│  └────┬─────┘  └────┬─────┘  └───┬────┘ │
│       │              │            │      │
│  ┌────▼──────────────▼────────────▼────┐ │
│  │     Attribution Aggregator          │ │
│  │  (ensemble, rank-correlation)       │ │
│  └────────────────┬────────────────────┘ │
│                   │                      │
│  ┌────────────────▼────────────────────┐ │
│  │     Explanation Formatter           │ │
│  │  (text, heatmap, waterfall, force)  │ │
│  └─────────────────────────────────────┘ │
└──────────────────────────────────────────┘
```

## Core Methods

| Method | Type | Best For | Complexity |
|--------|------|----------|------------|
| KernelSHAP | Model-agnostic | Any model, moderate dimensions | O(K × inference) |
| TreeSHAP | Model-specific | Tree ensembles | O(T × L × D) |
| LIME | Model-agnostic | Quick local explanations | O(N × inference) |
| Integrated Gradients | Gradient-based | Differentiable models | O(m × backprop) |
| DeepLIFT | Gradient-based | Neural networks | O(1 × backprop) |

## API

```python
from asi_build.xai import FeatureAttributor, AttributionConfig

attributor = FeatureAttributor()
config = AttributionConfig(method="shap_kernel", num_samples=1000)

# Single instance
result = attributor.attribute(model, instance, config)
# result.attribution_scores — per-feature Shapley values
# result.base_value — expected prediction

# Global ranking
ranking = attributor.rank_features(model, dataset, config)
# ranking.feature_indices — sorted by importance

# Compare methods
comparison = attributor.compare_methods(model, instance, ["shap", "lime", "ig"])
```

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `method` | str | "shap_kernel" | Attribution method |
| `num_samples` | int | 1000 | Background/perturbation samples |
| `baseline` | str | "zero" | Baseline for IG ("zero", "mean", "random") |
| `integration_steps` | int | 50 | Riemann sum steps for IG |
| `regularization` | float | 0.01 | L1 regularization for LIME |

## Key Properties

- **Efficiency** (SHAP): attributions sum to prediction minus baseline
- **Symmetry**: identical features receive identical attribution
- **Null player**: irrelevant features receive zero attribution
- **Linearity**: additive model compositions decompose linearly

## References

- Lundberg & Lee (2017) — SHAP: A Unified Approach to Interpreting Model Predictions
- Ribeiro et al. (2016) — LIME: "Why Should I Trust You?"
- Sundararajan et al. (2017) — Axiomatic Attribution for Deep Networks
- Shrikumar et al. (2017) — DeepLIFT: Learning Important Features Through Propagating Activation Differences
- Molnar (2020) — Interpretable Machine Learning, Chapters 9–10

## Related

- [Phase 39.2 — Concept Explainer](Phase-39-Concept-Explainer)
- [Phase 39.5 — Explainability Orchestrator](Phase-39-Explainability-Orchestrator)
- [Phase 28 — Attention Filter](Phase-28-Attention-Filter) — attention weights as attribution source
- [Phase 20 — Reasoning Orchestrator](Phase-20-Reasoning-Orchestrator) — explaining inference chains
- Issue #788 | Discussion #787
