# Phase 39.3 — CounterfactualGenerator

## Overview

The CounterfactualGenerator produces "what-if" explanations — minimal changes to an input that would change a model's prediction. Implements Wachter et al. (2017) gradient-based counterfactuals, Mothilal et al. (2020) DiCE for diverse counterfactual sets, and actionable recourse that ensures suggested changes are feasible and ethical.

## Architecture

```
┌──────────────────────────────────────────────┐
│          CounterfactualGenerator             │
│  ┌──────────┐  ┌──────────┐  ┌────────────┐ │
│  │ Wachter  │  │  DiCE    │  │ Recourse   │ │
│  │ Method   │  │  Engine  │  │ Validator  │ │
│  └────┬─────┘  └────┬─────┘  └─────┬──────┘ │
│       │              │              │        │
│  ┌────▼──────────────▼──────────────▼──────┐ │
│  │     Feasibility Constraint Engine       │ │
│  └────────────────┬────────────────────────┘ │
│                   │                          │
│  ┌────────────────▼────────────────────────┐ │
│  │    Contrastive Explanation Formatter     │ │
│  └─────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
```

## Core Methods

| Method | Approach | Diversity | Constraints |
|--------|----------|-----------|-------------|
| Wachter | Gradient descent | Single CF | Distance only |
| DiCE | Multi-objective optimization | DPP diversity | Full constraint set |
| FACE | Graph-based path | Path diversity | Causal + feasibility |
| Growing Spheres | Boundary search | Minimal CF | Range constraints |

## API

```python
from asi_build.xai import CounterfactualGenerator, CounterfactualConfig

generator = CounterfactualGenerator()
config = CounterfactualConfig(
    n_counterfactuals=5,
    proximity_weight=0.5,
    diversity_weight=1.0,
    immutable_features=(0, 3),  # age, race
)

# Generate diverse counterfactuals
cfs = generator.generate(model, instance, target_class=1, config=config)
# cfs[0].features_changed — which features differ
# cfs[0].distance — L1 distance from original

# Actionable recourse
actions = generator.compute_recourse(model, instance, target_class=1, config=config)
# actions[0].action_description — "Increase income by $5,000"

# Contrastive explanation
explanation = generator.contrastive_explain(model, fact=x1, foil=x2)
# "Predicted approved instead of denied because income is $60k vs $40k"
```

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `n_counterfactuals` | int | 5 | Number of diverse CFs |
| `proximity_weight` | float | 0.5 | Weight for distance to original |
| `diversity_weight` | float | 1.0 | Weight for CF diversity |
| `sparsity_weight` | float | 0.1 | Weight for feature sparsity |
| `immutable_features` | tuple | () | Features that cannot change |
| `causal_constraints` | tuple | () | (cause, effect) feature pairs |

## Constraint Types

- **Immutable**: feature cannot change (e.g., race, age)
- **Monotonic**: feature can only increase (e.g., education)
- **Range**: feature must stay within bounds
- **Causal**: changing A must propagate to B via structural equations

## References

- Wachter et al. (2017) — Counterfactual Explanations without Opening the Black Box
- Mothilal et al. (2020) — DiCE: Diverse Counterfactual Explanations
- Ustun et al. (2019) — Actionable Recourse in Linear Classification
- Karimi et al. (2020) — Algorithmic Recourse: from Counterfactual Explanations to Interventions
- Miller (2019) — Explanation in AI: Insights from Social Sciences

## Related

- [Phase 39.1 — Feature Attributor](Phase-39-Feature-Attributor) — feature-level vs counterfactual
- [Phase 39.5 — Explainability Orchestrator](Phase-39-Explainability-Orchestrator)
- [Phase 23 — Decision Orchestrator](Phase-23-Decision-Orchestrator) — decision explanation
- [Phase 31 — Ethics Orchestrator](Phase-31-Ethics-Orchestrator) — ethical recourse
- Issue #790 | Discussion #787
