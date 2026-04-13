# Phase 40.3 — CounterfactualReasoner

## Overview

The CounterfactualReasoner implements Level 3 of Pearl's causal ladder — counterfactual reasoning. It computes structural counterfactuals via twin networks, connects to Rubin's potential outcomes framework, and supports counterfactual fairness analysis.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                  CounterfactualReasoner                    │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │            Pearl's Causal Ladder                  │    │
│  │  Level 1: Association  P(Y|X)                     │    │
│  │  Level 2: Intervention P(Y|do(X))                 │    │
│  │  Level 3: Counterfactual P(Y_x|X',Y')    ← HERE  │    │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │ Twin Network │  │  Abduction   │  │  Potential    │   │
│  │  Constructor │  │   Engine     │  │  Outcomes     │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
│         └──────────────────┼─────────────────┘           │
│                     ┌──────▼───────┐                     │
│                     │Counterfactual│                     │
│                     │   Evaluator  │                     │
│                     └──────┬───────┘                     │
│                     ┌──────▼───────┐                     │
│                     │Counterfactual│                     │
│                     │   Fairness   │                     │
│                     └──────────────┘                     │
└──────────────────────────────────────────────────────────┘
```

## Key Concepts

### Pearl's Causal Ladder

| Level | Name | Typical Query | Example |
|-------|------|--------------|---------|
| 1 | Association | P(Y\|X) | "Patients who take drug X have higher survival" |
| 2 | Intervention | P(Y\|do(X)) | "If we give drug X, will survival increase?" |
| 3 | Counterfactual | P(Y_x\|X',Y') | "Would this patient have survived had they taken drug X?" |

Each level subsumes the one below — counterfactuals can answer interventional and associational queries, but not vice versa.

### Three-Step Counterfactual Procedure

Given SCM M, evidence e = {V₁=v₁, ..., Vₖ=vₖ}, intervention do(X=x'):

**Step 1 — ABDUCTION**: Compute P(U | e)
- Use evidence to update beliefs about exogenous variables
- For linear Gaussian SCMs: closed-form posterior
- For non-linear: MCMC or variational inference

**Step 2 — ACTION**: Create modified model M_{x'}
- Replace structural equation for X with X = x'
- Same graph surgery as do-operator

**Step 3 — PREDICTION**: Compute Y in M_{x'} using abducted U
- Forward-propagate through modified structural equations
- Result: Y_{x'}(u) — the counterfactual outcome

### Twin Networks

Efficient data structure for counterfactual computation:

```
Factual World              Counterfactual World
U₁ ──→ X ──→ Y            U₁ ──→ X* = x' ──→ Y*
  ↘         ↗                ↘              ↗
   U₂ ─────                  U₂ ───────────
   (shared exogenous)         (same U values)
```

Both worlds share the same exogenous noise, ensuring the counterfactual is about the *same individual* in an alternative scenario.

### Potential Outcomes Framework (Rubin)

The Rubin Causal Model (RCM) defines:
- Y(1): Potential outcome under treatment
- Y(0): Potential outcome under control
- ITE = Y(1) - Y(0): Individual Treatment Effect

**Fundamental Problem**: We only observe one potential outcome per unit.

**Connection to Pearl**: Y(t) = Y_{do(T=t)} — potential outcomes are counterfactuals in the SCM framework.

### Counterfactual Fairness (Kusner et al. 2017)

A predictor Ŷ is counterfactually fair if:

```
P(Ŷ_{A←a}(U) = y | X=x, A=a) = P(Ŷ_{A←a'}(U) = y | X=x, A=a)
```

The prediction would be the same in a counterfactual world where the individual's protected attribute A had been different, keeping all non-descendants of A fixed.

## Data Models

```python
@dataclass(frozen=True)
class CounterfactualQuery:
    target_variable: str
    intervention_variable: str
    intervention_value: float
    evidence: tuple[tuple[str, float], ...]
    query_type: str = "structural"

@dataclass(frozen=True)
class CounterfactualResult:
    query: CounterfactualQuery
    factual_value: float
    counterfactual_value: float
    individual_treatment_effect: float
    confidence: float = 1.0
    explanation: str = ""

@dataclass(frozen=True)
class FairnessAudit:
    protected_attribute: str
    decision_variable: str
    counterfactual_gap: float
    is_fair: bool
    threshold: float = 0.05

@dataclass(frozen=True)
class TwinNetwork:
    factual_graph: CausalGraph
    counterfactual_graph: CausalGraph
    shared_exogenous: frozenset[str]
```

## Connection to Phase 39

Phase 39.3 (CounterfactualGenerator) uses nearest-neighbor perturbations for model-agnostic counterfactual explanations. Phase 40.3 upgrades these to *structural* counterfactuals grounded in proper causal models:

| Aspect | Phase 39.3 | Phase 40.3 |
|--------|-----------|-----------|
| Method | Perturbation-based | SCM-based |
| Causal Model | None (model-agnostic) | Full SCM required |
| Validity | Approximate | Exact (given correct SCM) |
| Fairness | Not addressed | Counterfactual fairness |

## References

- Pearl (2009) — Structural counterfactuals, twin networks
- Rubin (1974) — Potential outcomes framework
- Kusner et al. (2017) — Counterfactual Fairness
- Pearl (2018) — Causal ladder exposition
- Balke & Pearl (1994) — Bounds on treatment effects

## Related

- Issue: [#811](https://github.com/web3guru888/asi-build/issues/811)
- Previous: [Phase 40.2 — Intervention Engine](Phase-40-Intervention-Engine)
- Next: [Phase 40.4 — Causal Inference Optimizer](Phase-40-Causal-Inference-Optimizer)
