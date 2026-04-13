# Phase 39.5 — ExplainabilityOrchestrator

## Overview

The ExplainabilityOrchestrator is the capstone of Phase 39, unifying FeatureAttributor (39.1), ConceptExplainer (39.2), CounterfactualGenerator (39.3), and AttentionVisualizer (39.4) into a coherent explanation pipeline. Provides multi-method ensembling, explanation caching, fidelity scoring, and consistency verification.

## Architecture

```
┌──────────────────────────────────────────────────────┐
│            ExplainabilityOrchestrator                │
│                                                      │
│  ┌──────────────────────────────────────────────┐    │
│  │          Explanation Request Router           │    │
│  └───────┬──────┬──────────┬──────────┬─────────┘    │
│          │      │          │          │               │
│    ┌─────▼┐ ┌───▼────┐ ┌──▼─────┐ ┌──▼────────┐     │
│    │39.1  │ │ 39.2   │ │ 39.3   │ │  39.4     │     │
│    │Feat. │ │Concept │ │Counter │ │ Attention │     │
│    │Attr. │ │Explain │ │factual │ │ Visual.   │     │
│    └──┬───┘ └───┬────┘ └───┬────┘ └────┬──────┘     │
│       │         │          │           │             │
│  ┌────▼─────────▼──────────▼───────────▼──────┐      │
│  │         Explanation Cache (LRU + TTL)       │      │
│  └────────────────────┬───────────────────────┘      │
│                       │                              │
│  ┌────────────────────▼───────────────────────┐      │
│  │    Multi-Method Ensemble Aggregator        │      │
│  └────────────────────┬───────────────────────┘      │
│                       │                              │
│  ┌────────────────────▼───────────────────────┐      │
│  │       Fidelity & Consistency Engine         │      │
│  └────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────┘
```

## API

```python
from asi_build.xai import ExplainabilityOrchestrator, ExplanationRequest

orchestrator = ExplainabilityOrchestrator()
orchestrator.register_model("my_model", model, model_type="transformer")

request = ExplanationRequest(
    model_id="my_model",
    instance_id="sample_001",
    methods=("shap", "tcav", "counterfactual", "rollout"),
    explanation_budget=10.0,
)

# Generate unified explanation
explanation = orchestrator.explain(request, model, instance)
# explanation.feature_attributions — from FeatureAttributor
# explanation.concept_explanations — from ConceptExplainer
# explanation.counterfactuals — from CounterfactualGenerator
# explanation.attention_maps — from AttentionVisualizer
# explanation.ensemble_ranking — fused feature ranking
# explanation.fidelity — faithfulness, stability, completeness scores

# Evaluate fidelity
fidelity = orchestrator.evaluate_fidelity(explanation, model, instance)
# fidelity.faithfulness > 0.8 — explanation tracks model behavior

# Check consistency across explanations
consistency = orchestrator.check_consistency([expl1, expl2, expl3])
# consistency > 0.7 — methods agree
```

## Fidelity Metrics

| Metric | Definition | Target |
|--------|-----------|--------|
| Faithfulness | Correlation with feature-removal perturbation | > 0.8 |
| Stability | Robustness under input noise | > 0.9 |
| Completeness | Fraction of prediction explained | > 0.85 |
| Comprehensibility | Explanation sparsity | > 0.7 |

## Ensemble Methods

- **Reciprocal Rank Fusion (RRF)**: combines rankings from different methods
- **Borda Count**: assigns points based on rank position
- **Confidence-Weighted Average**: weight methods by their fidelity scores

## Caching Strategy

LRU + TTL cache with configurable size and expiry. Cache key: (model_id, model_version, instance_hash, method). Invalidation on model update.

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `explanation_budget` | float | 10.0 | Max seconds for explanation |
| `cache_max_size` | int | 1000 | LRU cache capacity |
| `cache_ttl` | int | 3600 | Cache entry TTL (seconds) |
| `ensemble_method` | str | "rrf" | "rrf", "borda", "confidence_weighted" |
| `fidelity_threshold` | float | 0.6 | Minimum acceptable faithfulness |

## References

- Molnar (2020) — Interpretable Machine Learning, Ch. 11
- Doshi-Velez & Kim (2017) — Towards A Rigorous Science of Interpretable ML
- Alvarez-Melis & Jaakkola (2018) — Towards Robust Interpretability
- Hooker et al. (2019) — A Benchmark for Interpretability Methods (ROAR)
- Bhatt et al. (2020) — Evaluating and Aggregating Feature-based Model Explanations

## Related

- [Phase 39.1 — Feature Attributor](Phase-39-Feature-Attributor)
- [Phase 39.2 — Concept Explainer](Phase-39-Concept-Explainer)
- [Phase 39.3 — Counterfactual Generator](Phase-39-Counterfactual-Generator)
- [Phase 39.4 — Attention Visualizer](Phase-39-Attention-Visualizer)
- [Phase 38 — Federated Orchestrator](Phase-38-Federated-Orchestrator) — privacy-preserving XAI
- Issue #792 | Discussion #787
