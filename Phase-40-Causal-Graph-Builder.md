# Phase 40.1 — CausalGraphBuilder

## Overview

The CausalGraphBuilder constructs structural causal models (SCMs) from observational and interventional data. It implements three families of causal discovery algorithms: constraint-based (PC, FCI), score-based (GES), and hybrid methods.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                   CausalGraphBuilder                      │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │  PC Algorithm │  │FCI Algorithm │  │     GES      │   │
│  │ (constraint)  │  │ (latent var) │  │ (score-based)│   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
│         └──────────────────┼─────────────────┘           │
│                     ┌──────▼───────┐                     │
│                     │  DAG Merger  │                     │
│                     │  & Validator │                     │
│                     └──────┬───────┘                     │
│                     ┌──────▼───────┐                     │
│                     │     SCM      │                     │
│                     │  Repository  │                     │
│                     └──────────────┘                     │
└──────────────────────────────────────────────────────────┘
```

## Key Concepts

### Structural Causal Models (SCMs)

An SCM M = (U, V, F, P(U)) consists of:
- **U**: Exogenous (unobserved) variables
- **V**: Endogenous (observed) variables  
- **F**: Structural equations — each Vᵢ = fᵢ(paᵢ, Uᵢ)
- **P(U)**: Distribution over exogenous variables

### PC Algorithm

The Peter-Clark algorithm (Spirtes, Glymour & Scheines, 2000):
1. Start with complete undirected graph over V
2. Iteratively remove edges using conditional independence tests
3. Orient v-structures (colliders): X → Z ← Y
4. Apply Meek rules to orient remaining compelled edges
5. Output: Completed Partially Directed Acyclic Graph (CPDAG)

**Complexity**: O(n^d · p²) where d = max conditioning set size

### FCI Algorithm

Fast Causal Inference — extends PC to handle latent confounders:
- Outputs Partial Ancestral Graphs (PAGs) with circle endpoints
- Circle mark (○) indicates uncertain causal relationship
- Correctly handles selection bias and hidden common causes

### GES (Greedy Equivalence Search)

Score-based search over equivalence classes (Chickering, 2002):
1. **Forward phase**: Add edges that increase BIC score
2. **Backward phase**: Remove edges that increase BIC score
3. Guaranteed optimal under faithfulness assumption

## Data Models

```python
class EdgeType(Enum):
    DIRECTED = "directed"        # X → Y
    BIDIRECTED = "bidirected"    # X ↔ Y
    UNDIRECTED = "undirected"    # X — Y
    PARTIALLY = "partially"      # X ○→ Y

@dataclass(frozen=True)
class CausalEdge:
    source: str
    target: str
    edge_type: EdgeType
    weight: float = 1.0
    confidence: float = 1.0

@dataclass(frozen=True)
class CausalGraph:
    nodes: FrozenSet[str]
    edges: tuple[CausalEdge, ...]
    structural_equations: tuple[tuple[str, str], ...]
    discovery_method: str = "unknown"
    score: float = 0.0

@dataclass(frozen=True)
class DiscoveryConfig:
    algorithm: str = "pc"
    alpha: float = 0.05
    score_function: str = "bic"
    independence_test: str = "fisher_z"
    stability_selection: bool = False
    bootstrap_samples: int = 100
```

## Independence Tests

| Test | Data Type | Assumption |
|------|-----------|-----------|
| Fisher-Z | Continuous | Gaussian |
| Chi-Square | Discrete | Multinomial |
| Kernel CI (KCIT) | Mixed | Non-parametric |
| Conditional MI | Mixed | Non-parametric |

## Stability Selection

Bootstrap-based edge confidence:
1. Resample data B times
2. Run discovery on each bootstrap sample
3. Edge confidence = fraction of samples where edge appears
4. Threshold edges by confidence (e.g., keep if > 0.7)

## References

- Spirtes, Glymour & Scheines (2000) — *Causation, Prediction, and Search*
- Chickering (2002) — Optimality of GES
- Meek (1995) — Orientation rules
- Peters, Janzing & Schölkopf (2017) — *Elements of Causal Inference*
- Glymour, Zhang & Spirtes (2019) — Review of causal discovery methods
- Zhang (2008) — Completeness of FCI orientation rules

## Related

- Issue: [#809](https://github.com/web3guru888/asi-build/issues/809)
- Discussion: [#808](https://github.com/web3guru888/asi-build/discussions/808)
- Next: [Phase 40.2 — Intervention Engine](Phase-40-Intervention-Engine)
