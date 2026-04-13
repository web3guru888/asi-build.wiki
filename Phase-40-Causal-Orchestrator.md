# Phase 40.5 — CausalOrchestrator

## Overview

The CausalOrchestrator is the capstone of Phase 40, providing a unified causal pipeline that orchestrates graph construction (40.1), intervention analysis (40.2), counterfactual reasoning (40.3), and statistical estimation (40.4). It manages a versioned model registry, plans optimal interventions, and integrates with Phase 39's ExplainabilityOrchestrator.

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     CausalOrchestrator                        │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │              Causal Model Registry                      │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐  │  │
│  │  │ SCM v1  │ │ SCM v2  │ │ SCM v3  │ │ Meta-Model  │  │  │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────────┘  │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌──────────┐  ┌────────────┐  ┌────────────┐  ┌─────────┐  │
│  │  Graph   │  │Intervention│  │Counterfact. │  │Inference│  │
│  │  Builder │→ │  Engine    │→ │  Reasoner   │→ │Optimizer│  │
│  │  (40.1)  │  │  (40.2)   │  │  (40.3)     │  │ (40.4)  │  │
│  └──────────┘  └────────────┘  └────────────┘  └─────────┘  │
│       ↑                                              ↓       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │          Intervention Planner & Optimizer              │  │
│  └────────────────────────────────────────────────────────┘  │
│       ↕                                                      │
│  ┌────────────────────────────────────────────────────────┐  │
│  │     Phase 39 — ExplainabilityOrchestrator               │  │
│  └────────────────────────────────────────────────────────┘  │
│       ↓                                                      │
│  ┌────────────────────────────────────────────────────────┐  │
│  │           Causal Explanation Generator                  │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

## Key Components

### End-to-End Pipeline

```
1. Data Ingestion → Preprocessing → Variable typing
2. CausalGraphBuilder → DAG discovery → SCM fitting
3. InterventionEngine → Identify effects → Estimate ATE
4. CounterfactualReasoner → What-if analysis → Fairness audit
5. CausalInferenceOptimizer → Robust estimation → Sensitivity
6. Explanation Generation → Human-readable causal stories
```

### Causal Model Registry

Version-controlled SCM repository with:
- **Semantic versioning**: Structure change = major, parameter update = minor
- **Model comparison**: BIC, cross-validated predictive accuracy, edge stability
- **Branching**: Explore alternative causal hypotheses in parallel
- **Lineage tracking**: Which data, algorithm, and parameters produced each model
- **Automatic retraining**: Triggers on detected distribution shift

### Intervention Planner

Multi-objective optimization for finding optimal interventions:

```
maximize  E[Y | do(X₁=x₁, ..., Xₖ=xₖ)]
subject to  Σᵢ cost(xᵢ) ≤ budget
            xᵢ ∈ [lᵢ, uᵢ]           ∀i
            side_effect_j ≤ τⱼ        ∀j
            fairness_gap ≤ ε
```

Returns Pareto frontier when multiple objectives conflict.

### XAI Integration (Phase 39 ↔ 40)

| Phase 39 | Integration | Phase 40 |
|----------|------------|----------|
| SHAP attributions | → Causal ancestor identification | CausalGraphBuilder |
| Concept explanations | → Mechanism labeling | InterventionEngine |
| Counterfactual examples | → Structural counterfactuals | CounterfactualReasoner |
| Attention maps | → Edge weight calibration | CausalGraph |
| Explanability pipeline | ↔ Causal explanation pipeline | CausalOrchestrator |

### Causal Explanation Generator

Produces human-readable causal explanations:

```python
@dataclass(frozen=True)
class CausalExplanation:
    query: str           # "Why did revenue decline?"
    answer: str          # "Revenue declined primarily because..."
    causal_path: tuple[str, ...]  # ("ad_spend", "brand_awareness", "revenue")
    effect_size: float   # -0.23 (standardized)
    confidence: float    # 0.95
    supporting_evidence: tuple[str, ...]
```

### Sensitivity Analysis

Manski-type partial identification under unmeasured confounding:
- How strong would an unmeasured confounder need to be to nullify the estimated effect?
- Rosenbaum bounds for observational studies
- E-value computation for robustness assessment

## Data Models

```python
@dataclass(frozen=True)
class CausalModelVersion:
    model_id: str
    version: int
    graph: CausalGraph
    created_at: str
    data_hash: str
    metrics: tuple[tuple[str, float], ...]
    tags: frozenset[str] = frozenset()

@dataclass(frozen=True)
class InterventionPlan:
    interventions: tuple[Intervention, ...]
    expected_effect: float
    cost: float
    constraints_satisfied: bool = True
    pareto_optimal: bool = False
    explanation: str = ""

@dataclass(frozen=True)
class CausalPipelineConfig:
    discovery_method: str = "pc"
    estimation_method: str = "doubly_robust"
    counterfactual_method: str = "structural"
    alpha: float = 0.05
    enable_xai_integration: bool = True
```

## Phase 40 Summary

| Component | Issue | Key Capability |
|-----------|-------|---------------|
| CausalGraphBuilder | #809 | DAG discovery (PC, FCI, GES) |
| InterventionEngine | #810 | do-calculus, ATE estimation |
| CounterfactualReasoner | #811 | Structural counterfactuals, fairness |
| CausalInferenceOptimizer | #812 | DML, matching, synthetic controls |
| CausalOrchestrator | #813 | Unified pipeline, registry, XAI |

## References

- Pearl (2009) — *Causality: Models, Reasoning, and Inference*
- Pearl (2018) — *The Book of Why*
- Peters, Janzing & Schölkopf (2017) — *Elements of Causal Inference*
- Schölkopf et al. (2021) — *Toward Causal Representation Learning*
- Bareinboim & Pearl (2016) — Data fusion and transportability

## Related

- Issue: [#813](https://github.com/web3guru888/asi-build/issues/813)
- Previous: [Phase 40.4 — Causal Inference Optimizer](Phase-40-Causal-Inference-Optimizer)
- Planning: [Discussion #808](https://github.com/web3guru888/asi-build/discussions/808)
