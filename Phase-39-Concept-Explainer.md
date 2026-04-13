# Phase 39.2 — ConceptExplainer

## Overview

The ConceptExplainer provides higher-level, concept-based explanations that transcend individual feature attribution. Instead of "feature 42 is important," it answers "the concept of 'stripes' is important for classifying this as a zebra." Implements TCAV (Kim et al. 2018), concept bottleneck models (Koh et al. 2020), and prototype-based explanations.

## Architecture

```
┌──────────────────────────────────────────┐
│            ConceptExplainer              │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │  TCAV    │  │ Concept  │  │Proto-  │ │
│  │  Engine  │  │Bottleneck│  │ type   │ │
│  │          │  │ Builder  │  │ Finder │ │
│  └────┬─────┘  └────┬─────┘  └───┬────┘ │
│       │              │            │      │
│  ┌────▼──────────────▼────────────▼────┐ │
│  │    Concept Activation Cache         │ │
│  └────────────────┬────────────────────┘ │
│                   │                      │
│  ┌────────────────▼────────────────────┐ │
│  │    Network Dissection Analyzer      │ │
│  └─────────────────────────────────────┘ │
└──────────────────────────────────────────┘
```

## Core Methods

| Method | Input | Output | Use Case |
|--------|-------|--------|----------|
| TCAV | Concept examples + model | Concept importance score [0,1] | Testing concept relevance |
| Concept Bottleneck | Training data + concepts | Interpretable model | Inherently interpretable prediction |
| Prototypes | Dataset + model | Representative instances | Case-based reasoning |
| Network Dissection | Model + concept dataset | Unit-concept alignment | Understanding hidden units |
| Activation Maximization | Model + unit | Synthetic input | Visualizing learned features |

## API

```python
from asi_build.xai import ConceptExplainer, ConceptDefinition

explainer = ConceptExplainer()

# Define concept
stripes = ConceptDefinition(
    name="striped",
    positive_examples=stripe_indices,
    negative_examples=non_stripe_indices,
    layer_name="layer4"
)

# Train CAV
cav = explainer.train_cav(model, stripes, dataset)
# cav.accuracy — linear probe accuracy (>0.7 meaningful)

# Compute TCAV score
score = explainer.compute_tcav_score(model, cav, test_instances, target_class=0)
# score: fraction of class-0 instances sensitive to "striped"

# Find prototypes
prototypes = explainer.find_prototypes(model, dataset, n_prototypes=10)
```

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `layer_name` | str | "" | Target layer for activation extraction |
| `n_random_trials` | int | 10 | Random concept trials for significance test |
| `significance_threshold` | float | 0.05 | p-value threshold for TCAV |
| `prototype_method` | str | "mmd_critic" | "mmd_critic" or "k_medoids" |
| `bottleneck_regularization` | float | 0.01 | Concept bottleneck L2 |

## TCAV Statistical Testing

TCAV scores are validated against random concepts using a two-sided t-test. A concept is considered significant if p < 0.05 across ≥10 random trials. This distinguishes genuine conceptual sensitivity from artifacts.

## References

- Kim et al. (2018) — Interpretability Beyond Feature Attribution: TCAV
- Koh et al. (2020) — Concept Bottleneck Models
- Bau et al. (2017) — Network Dissection: Quantifying Interpretability
- Erhan et al. (2009) — Visualizing Higher-Layer Features of a Deep Network
- Kim, Rudin & Shah (2014) — Bayesian Case Model: Generative Approach for Case-Based Reasoning

## Related

- [Phase 39.1 — Feature Attributor](Phase-39-Feature-Attributor) — feature-level attribution
- [Phase 39.5 — Explainability Orchestrator](Phase-39-Explainability-Orchestrator)
- [Phase 26 — Knowledge Orchestrator](Phase-26-Knowledge-Orchestrator) — ConceptGraph as concept source
- Issue #789 | Discussion #787
