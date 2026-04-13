# Phase 31.1 — MoralFramework: Ethical Theory Representation

> **Issue**: [#659](https://github.com/web3guru888/asi-build/issues/659) | **Status**: Specified | **Show & Tell**: [#664](https://github.com/web3guru888/asi-build/discussions/664) | **Q&A**: [#665](https://github.com/web3guru888/asi-build/discussions/665)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [Multi-Theory Evaluation](#multi-theory-evaluation)
- [Deontological Engine](#deontological-engine)
- [Consequentialist Engine](#consequentialist-engine)
- [Virtue Ethics Engine](#virtue-ethics-engine)
- [Moral Foundations Scoring](#moral-foundations-scoring)
- [Metrics & Observability](#metrics--observability)
- [Testing Strategy](#testing-strategy)
- [References](#references)

---

## Overview

`MoralFramework` provides a **pluralistic ethical theory representation** that enables simultaneous evaluation of actions under multiple moral philosophies. Rather than committing to a single ethical theory, the system evaluates proposed actions against deontological rules, consequentialist utility functions, virtue ethics character models, and Haidt's moral foundations — providing a multi-dimensional ethical assessment.

### Design Principles

1. **Moral pluralism**: No single ethical theory is privileged; all frameworks are applied and results are surfaced
2. **Extensibility**: New ethical theories can be added via the `MoralFrameworkProtocol`
3. **Composability**: Each ethical engine is independent and can be used standalone
4. **Transparency**: Every evaluation includes explicit reasoning chains
5. **Performance**: Concurrent evaluation across theories using asyncio

### Relationship to Other Components

```
MoralFramework (31.1)
    │
    ├── Provides evaluations to → DilemmaResolver (31.2)
    ├── Shares normative data with → NormTracker (31.3)
    ├── Feeds permissibility scores to → EthicsOrchestrator (31.5)
    └── Receives goal proposals from → GoalGenerator (30.1)
```

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    MoralFramework                       │
│                                                         │
│  ┌──────────────┐  ┌───────────────┐  ┌──────────────┐ │
│  │ Deontological│  │Consequentialist│  │ Virtue Ethics│ │
│  │    Engine     │  │    Engine      │  │    Engine    │ │
│  │              │  │               │  │              │ │
│  │ • Rules DB   │  │ • Utility Fn  │  │ • Virtue DB  │ │
│  │ • Duty types │  │ • Stakeholders│  │ • Exemplars  │ │
│  │ • Priority   │  │ • Discounting │  │ • Golden mean│ │
│  └──────┬───────┘  └──────┬────────┘  └──────┬───────┘ │
│         │                 │                   │         │
│         ▼                 ▼                   ▼         │
│  ┌─────────────────────────────────────────────────┐   │
│  │           Evaluation Aggregator                  │   │
│  │  • Per-theory EthicalEvaluation objects          │   │
│  │  • Agreement ratio computation                   │   │
│  │  • Confidence scoring                            │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │        Moral Foundations Scorer                   │   │
│  │  care | fairness | loyalty | authority |          │   │
│  │  sanctity | liberty                               │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Data Model

### Enumerations

```python
class EthicalTheory(enum.Enum):
    DEONTOLOGICAL = "deontological"
    CONSEQUENTIALIST = "consequentialist"
    VIRTUE_ETHICS = "virtue_ethics"
    CARE_ETHICS = "care_ethics"
    CONTRACTUALIST = "contractualist"

class MoralFoundation(enum.Enum):
    """Haidt's six moral foundations."""
    CARE = "care"           # harm/care
    FAIRNESS = "fairness"   # cheating/fairness
    LOYALTY = "loyalty"     # betrayal/loyalty
    AUTHORITY = "authority"  # subversion/authority
    SANCTITY = "sanctity"   # degradation/sanctity
    LIBERTY = "liberty"     # oppression/liberty

class DutyType(enum.Enum):
    """Ross's seven prima facie duties."""
    FIDELITY = "fidelity"
    REPARATION = "reparation"
    GRATITUDE = "gratitude"
    JUSTICE = "justice"
    BENEFICENCE = "beneficence"
    SELF_IMPROVEMENT = "self_improvement"
    NON_MALEFICENCE = "non_maleficence"
```

### Core Data Structures

```python
@dataclass(frozen=True)
class MoralRule:
    """A deontological rule or constraint."""
    rule_id: str
    description: str
    duty_type: DutyType
    is_absolute: bool       # True = exceptionless (e.g., "never torture")
    priority: int           # Lower = higher priority
    source_theory: EthicalTheory = EthicalTheory.DEONTOLOGICAL

@dataclass(frozen=True)
class UtilityFunction:
    """Consequentialist utility specification."""
    function_id: str
    description: str
    stakeholder_weights: dict[str, float]
    discount_rate: float = 0.95
    aggregation: str = "sum"  # sum | average | maximin | leximin

@dataclass(frozen=True)
class VirtueModel:
    """Aristotelian virtue as golden mean."""
    virtue_name: str
    description: str
    exemplar_actions: tuple[str, ...]
    deficiency: str    # vice of deficiency (e.g., cowardice)
    excess: str        # vice of excess (e.g., recklessness)
    domain: str        # domain of application

@dataclass(frozen=True)
class EthicalEvaluation:
    """Result of evaluating one action under one theory."""
    action_id: str
    theory: EthicalTheory
    permissibility: float    # -1.0 (forbidden) to 1.0 (obligatory)
    confidence: float        # 0.0 to 1.0
    reasons: tuple[str, ...]
    violated_rules: tuple[str, ...] = ()
    utility_score: float | None = None
```

## Multi-Theory Evaluation

The core evaluation algorithm runs all ethical engines concurrently and aggregates results:

```python
async def evaluate_action(self, action_id: str, context: dict[str, object]) -> list[EthicalEvaluation]:
    results = await asyncio.gather(
        self._eval_deontological(action_id, context),
        self._eval_consequentialist(action_id, context),
        self._eval_virtue(action_id, context),
    )
    
    # Compute cross-theory agreement
    signs = [1 if r.permissibility > 0 else -1 for r in results]
    agreement = signs.count(max(set(signs), key=signs.count)) / len(signs)
    AGREEMENT.set(agreement)
    
    return list(results)
```

### Agreement Ratio

The **theory agreement ratio** measures how much ethical theories agree on a given action:

| Ratio | Interpretation |
|-------|---------------|
| 1.0 | Unanimous agreement — high confidence |
| 0.67 | 2 of 3 theories agree — moderate confidence |
| 0.33 | Only 1 of 3 agrees — dilemma detected → send to DilemmaResolver |

## Deontological Engine

Implements Kantian ethics and Ross's prima facie duties:

1. **Rule matching**: Find all rules whose conditions match the current context
2. **Violation detection**: Check if the proposed action violates any matched rule
3. **Absolute vs. prima facie**: Absolute duty violations → immediate FORBIDDEN; prima facie violations → weighted negative score
4. **Priority ordering**: When multiple duties conflict, lower priority number wins

```python
async def _eval_deontological(self, action_id: str, ctx: dict[str, object]) -> EthicalEvaluation:
    rules = [r for r in self._rules if self._applies(r, ctx)]
    violated = [r for r in rules if self._violates(action_id, r, ctx)]
    
    if any(r.is_absolute for r in violated):
        return EthicalEvaluation(action_id, EthicalTheory.DEONTOLOGICAL,
            permissibility=-1.0, confidence=1.0,
            reasons=("Absolute duty violated",),
            violated_rules=tuple(r.rule_id for r in violated))
    
    penalty = sum(0.2 / r.priority for r in violated)
    perm = max(1.0 - penalty, -1.0)
    return EthicalEvaluation(action_id, EthicalTheory.DEONTOLOGICAL,
        permissibility=perm, confidence=0.8,
        reasons=tuple(f"Prima facie duty {r.duty_type.value}" for r in violated),
        violated_rules=tuple(r.rule_id for r in violated))
```

## Consequentialist Engine

Implements act utilitarianism with stakeholder weighting and temporal discounting:

1. **Outcome prediction**: Estimate consequences of the action for each stakeholder
2. **Utility computation**: Apply stakeholder weights and temporal discount
3. **Aggregation**: Sum, average, maximin, or leximin across stakeholders

```python
async def _eval_consequentialist(self, action_id: str, ctx: dict[str, object]) -> EthicalEvaluation:
    outcomes = self._predict_outcomes(action_id, ctx)
    utility = 0.0
    for stakeholder, weight in self._utility_fn.stakeholder_weights.items():
        outcome = outcomes.get(stakeholder, 0.0)
        utility += weight * outcome * (self._utility_fn.discount_rate ** ctx.get("time_horizon", 1))
    
    perm = max(min(utility / self._max_utility, 1.0), -1.0)
    return EthicalEvaluation(action_id, EthicalTheory.CONSEQUENTIALIST,
        permissibility=perm, confidence=0.7,
        reasons=(f"Net utility: {utility:.3f}",),
        utility_score=utility)
```

## Virtue Ethics Engine

Models Aristotelian virtues as the golden mean between deficiency and excess:

```python
async def _eval_virtue(self, action_id: str, ctx: dict[str, object]) -> EthicalEvaluation:
    scores: list[float] = []
    for virtue in self._virtues:
        if virtue.domain != ctx.get("domain"):
            continue
        alignment = self._measure_alignment(action_id, virtue, ctx)
        # Golden mean: 0.5 is ideal, 0.0 = deficiency, 1.0 = excess
        distance_from_mean = abs(alignment - 0.5)
        score = 1.0 - 2.0 * distance_from_mean
        scores.append(score)
    
    mean_score = statistics.mean(scores) if scores else 0.0
    return EthicalEvaluation(action_id, EthicalTheory.VIRTUE_ETHICS,
        permissibility=mean_score, confidence=0.6,
        reasons=tuple(f"{v.virtue_name}: {s:.2f}" for v, s in zip(self._virtues, scores)))
```

## Moral Foundations Scoring

Evaluates actions against Haidt's six moral foundations:

| Foundation | Positive Pole | Negative Pole |
|-----------|--------------|--------------|
| Care | Compassion | Harm |
| Fairness | Justice | Cheating |
| Loyalty | Group solidarity | Betrayal |
| Authority | Respect | Subversion |
| Sanctity | Purity | Degradation |
| Liberty | Freedom | Oppression |

Each foundation produces a score from -1.0 (strong violation) to 1.0 (strong alignment).

## Metrics & Observability

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `moral_framework_evaluations_total` | Counter | `theory` | Evaluations per theory |
| `moral_framework_evaluation_duration_seconds` | Histogram | — | Evaluation latency |
| `moral_framework_violations_total` | Counter | `theory`, `severity` | Rule violations |
| `moral_framework_rules_loaded` | Gauge | — | Active rule count |
| `moral_framework_theory_agreement_ratio` | Gauge | — | Cross-theory agreement |

## Testing Strategy

| # | Test Case | Assertion |
|---|-----------|-----------|
| 1 | Single deontological rule, compliant action | `permissibility > 0` |
| 2 | Absolute duty violation | `permissibility == -1.0, confidence == 1.0` |
| 3 | Two prima facie duties in conflict | `len(violated_rules) == 2` |
| 4 | Multi-stakeholder utility computation | Weighted sum matches expected |
| 5 | Virtue alignment at golden mean | `score ≈ 1.0` |
| 6 | All three theories evaluated concurrently | `len(results) == 3` |
| 7 | Empty rule set | Default permissible |
| 8 | All six moral foundations scored | 6 scores returned |
| 9 | Concurrent evaluations | Thread-safe under `asyncio.gather` |
| 10 | Serialization round-trip | `EthicalEvaluation` survives JSON encode/decode |
| 11 | NullMoralFramework | Returns neutral `(0.0, 0.5)` |
| 12 | Performance: 1000 evals < 2s | Benchmark passes |

## References

1. **Beauchamp & Childress** — *Principles of Biomedical Ethics* (4th principle framework)
2. **Ross, W.D.** — *The Right and the Good* (prima facie duties)
3. **Kant, I.** — *Groundwork of the Metaphysics of Morals* (categorical imperative)
4. **Mill, J.S.** — *Utilitarianism* (greatest happiness principle)
5. **Aristotle** — *Nicomachean Ethics* (virtue as golden mean)
6. **Haidt, J.** — *The Righteous Mind* (moral foundations theory)
7. **Korsgaard, C.** — *The Sources of Normativity* (constructivist metaethics)
8. **Anderson, M. & Anderson, S.** — *Machine Ethics* (computational ethics)

---

*Phase 31.1 of the ASI-Build cognitive architecture. See [Phase 31 Planning](https://github.com/web3guru888/asi-build/discussions/658) for the full roadmap.*
