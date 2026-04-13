# Phase 40.2 — InterventionEngine

## Overview

The InterventionEngine implements Pearl's do-calculus for computing interventional distributions P(Y | do(X=x)). It supports backdoor and frontdoor adjustment, instrumental variables, and comprehensive treatment effect estimation.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    InterventionEngine                     │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │  do-Calculus  │  │   Backdoor   │  │  Frontdoor   │   │
│  │    Engine     │  │  Adjustment  │  │  Adjustment  │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
│         └──────────────────┼─────────────────┘           │
│                     ┌──────▼───────┐                     │
│                     │   Truncated  │                     │
│                     │Factorization │                     │
│                     └──────┬───────┘                     │
│         ┌──────────────────┼─────────────────┐           │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐   │
│  │     ATE      │  │     ATT      │  │ Instrumental  │   │
│  │  Estimator   │  │  Estimator   │  │  Variables    │   │
│  └──────────────┘  └──────────────┘  └──────────────┘   │
└──────────────────────────────────────────────────────────┘
```

## Key Concepts

### The do-Operator

Pearl's do-operator formalizes interventions:
- **P(Y | X=x)**: Observational — what we see when X happens to be x
- **P(Y | do(X=x))**: Interventional — what happens when we *set* X to x

The crucial difference: observation includes confounding, intervention removes it.

### Truncated Factorization

The core computation for do(Xᵢ = xᵢ):

```
P(v₁, ..., vₙ | do(xᵢ)) = ∏_{j≠i} P(vⱼ | pa(vⱼ))    if vᵢ = xᵢ
                          = 0                              otherwise
```

This corresponds to "graph surgery" — removing all incoming edges to Xᵢ.

### Three Rules of do-Calculus

**Rule 1 (Insertion/deletion of observations)**:
P(y | do(x), z, w) = P(y | do(x), w)  if (Y ⊥⊥ Z | X, W) in G̅ₓ

**Rule 2 (Exchange of actions and observations)**:
P(y | do(x), do(z), w) = P(y | do(x), z, w)  if (Y ⊥⊥ Z | X, W) in G̅ₓ_Z̲

**Rule 3 (Insertion/deletion of actions)**:
P(y | do(x), do(z), w) = P(y | do(x), w)  if (Y ⊥⊥ Z | X, W) in G̅ₓ_Z(W)̅

### Backdoor Criterion

A set Z satisfies the backdoor criterion relative to (X, Y) if:
1. No node in Z is a descendant of X
2. Z blocks every path between X and Y that contains an arrow into X

**Adjustment formula**: P(Y | do(X=x)) = Σ_z P(Y | X=x, Z=z) · P(Z=z)

### Frontdoor Criterion

A set M satisfies the frontdoor criterion if:
1. X blocks all paths from X to M
2. There is no unblocked backdoor path from X to M
3. All backdoor paths from M to Y are blocked by X

**Formula**: P(Y | do(X=x)) = Σ_m P(M=m|X=x) · Σ_{x'} P(Y|M=m,X=x') · P(X=x')

## Data Models

```python
@dataclass(frozen=True)
class Intervention:
    target_variable: str
    intervention_type: InterventionType  # atomic | conditional | stochastic
    value: float | None = None
    distribution: str | None = None
    conditions: tuple[tuple[str, float], ...] = ()

@dataclass(frozen=True)
class TreatmentEffect:
    ate: float          # Average Treatment Effect
    att: float          # Average Treatment on Treated
    atc: float          # Average Treatment on Controls
    confidence_interval: tuple[float, float]
    p_value: float
    method: str
    sample_size: int

@dataclass(frozen=True)
class AdjustmentSet:
    variables: frozenset[str]
    criterion: str      # backdoor | frontdoor | instrumental
    is_minimal: bool
    is_optimal: bool    # minimum asymptotic variance
```

## Treatment Effects

| Effect | Formula | Interpretation |
|--------|---------|---------------|
| ATE | E[Y(1)] - E[Y(0)] | Average effect on random individual |
| ATT | E[Y(1) - Y(0) \| T=1] | Effect on those who were treated |
| ATC | E[Y(1) - Y(0) \| T=0] | Effect on those who were not treated |
| CATE | E[Y(1) - Y(0) \| X=x] | Effect for individuals with covariates x |

## References

- Pearl (2009) — *Causality*, do-calculus and three rules
- Pearl (2018) — *The Book of Why*
- Bareinboim & Pearl (2016) — Data-fusion problem
- Henckel, Perber & Maathuis (2012) — Optimal adjustment sets
- Imbens & Rubin (2015) — Treatment effect estimation

## Related

- Issue: [#810](https://github.com/web3guru888/asi-build/issues/810)
- Previous: [Phase 40.1 — Causal Graph Builder](Phase-40-Causal-Graph-Builder)
- Next: [Phase 40.3 — Counterfactual Reasoner](Phase-40-Counterfactual-Reasoner)
