# Phase 31.2 — DilemmaResolver: Multi-Criteria Moral Conflict Resolution

> **Issue**: [#660](https://github.com/web3guru888/asi-build/issues/660) | **Status**: Specified | **Show & Tell**: [#666](https://github.com/web3guru888/asi-build/discussions/666) | **Q&A**: [#667](https://github.com/web3guru888/asi-build/discussions/667)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [Dilemma Detection](#dilemma-detection)
- [Resolution Strategies](#resolution-strategies)
- [Moral Parliament](#moral-parliament)
- [Reflective Equilibrium](#reflective-equilibrium)
- [Maximin Resolution](#maximin-resolution)
- [Escalation Logic](#escalation-logic)
- [Metrics & Observability](#metrics--observability)
- [Testing Strategy](#testing-strategy)
- [References](#references)

---

## Overview

`DilemmaResolver` handles **conflicts between competing moral principles** when `MoralFramework` (31.1) returns contradictory evaluations across ethical theories. It implements multiple resolution strategies drawn from moral philosophy and decision theory, including moral parliament voting, Rawlsian reflective equilibrium, and maximin/leximin approaches.

### Design Principles

1. **Strategy pluralism**: Multiple resolution strategies available, auto-selected or user-specified
2. **Transparency**: Every resolution includes full justification with dissenting views
3. **Precautionary**: High-severity, irreversible dilemmas trigger conservative strategies
4. **Escalation-aware**: Strong minority dissent triggers human escalation
5. **Auditable**: All resolutions are logged with strategy, votes, and confidence

### Relationship to Other Components

```
MoralFramework (31.1) ──evaluations──▶ DilemmaResolver (31.2)
                                              │
                                     resolution│
                                              ▼
                                    EthicsOrchestrator (31.5)
```

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     DilemmaResolver                       │
│                                                           │
│  ┌─────────────────┐                                     │
│  │ Dilemma Detector │◄── list[EthicalEvaluation]         │
│  │ • Sign analysis  │                                     │
│  │ • Magnitude gap  │                                     │
│  │ • Type classify  │                                     │
│  └────────┬─────────┘                                     │
│           │ MoralDilemma                                  │
│           ▼                                               │
│  ┌──────────────────────────────────────────────────┐    │
│  │            Strategy Selector                      │    │
│  │  severity > 0.8 ∧ reversibility < 0.3 → MAXIMIN  │    │
│  │  default → MORAL_PARLIAMENT                       │    │
│  │  user override → any strategy                     │    │
│  └───────┬──────────┬──────────┬──────────┬─────────┘    │
│          ▼          ▼          ▼          ▼               │
│  ┌──────────┐ ┌─────────┐ ┌────────┐ ┌──────────┐      │
│  │Parliament│ │Reflectve│ │Maximin │ │Threshold │      │
│  │  Voting  │ │Equilib. │ │/Leximin│ │Deontology│      │
│  └──────────┘ └─────────┘ └────────┘ └──────────┘      │
│          │          │          │          │               │
│          ▼          ▼          ▼          ▼               │
│  ┌──────────────────────────────────────────────────┐    │
│  │              Resolution + Escalation              │    │
│  │  • Recommended action                             │    │
│  │  • Confidence score                               │    │
│  │  • Dissenting theories                            │    │
│  │  • Escalation flag                                │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

## Data Model

```python
class DilemmaType(enum.Enum):
    INTER_THEORY = "inter_theory"    # deontology says X, consequentialism says Y
    INTRA_THEORY = "intra_theory"    # duty of fidelity vs. duty of beneficence
    STAKEHOLDER = "stakeholder"      # agent's interests vs. user's interests
    TEMPORAL = "temporal"            # short-term harm vs. long-term benefit
    EPISTEMIC = "epistemic"          # moral uncertainty about the facts

class ResolutionStrategy(enum.Enum):
    MORAL_PARLIAMENT = "moral_parliament"
    REFLECTIVE_EQUILIBRIUM = "reflective_equilibrium"
    MAXIMIN = "maximin"
    LEXIMIN = "leximin"
    THRESHOLD_DEONTOLOGY = "threshold_deontology"
    PARTICULARIST = "particularist"
    HUMAN_ESCALATION = "human_escalation"

@dataclass(frozen=True)
class MoralDilemma:
    dilemma_id: str
    dilemma_type: DilemmaType
    conflicting_evaluations: tuple[EthicalEvaluation, ...]
    context: dict[str, object]
    severity: float       # 0.0 (trivial) to 1.0 (existential)
    reversibility: float  # 0.0 (irreversible) to 1.0 (fully reversible)

@dataclass(frozen=True)
class Resolution:
    dilemma_id: str
    strategy_used: ResolutionStrategy
    recommended_action: str
    confidence: float
    justification: tuple[str, ...]
    dissenting_theories: tuple[str, ...]
    escalation_needed: bool = False

@dataclass(frozen=True)
class MoralParliamentVote:
    theory: str
    vote: float          # -1.0 (forbid) to 1.0 (require)
    weight: float        # credence assigned to this theory
    reasoning: str
```

## Dilemma Detection

A dilemma is detected when evaluations from `MoralFramework` contain **sign disagreement**:

```python
async def detect_dilemma(self, evaluations: list[EthicalEvaluation]) -> MoralDilemma | None:
    if len(evaluations) < 2:
        return None
    
    perms = [e.permissibility for e in evaluations]
    positive = [p for p in perms if p > 0]
    negative = [p for p in perms if p <= 0]
    
    if not positive or not negative:
        return None  # unanimous — no dilemma
    
    # Classify dilemma type
    theories = {e.theory for e in evaluations}
    if len(theories) > 1:
        dtype = DilemmaType.INTER_THEORY
    else:
        dtype = DilemmaType.INTRA_THEORY
    
    severity = max(abs(p) for p in perms)
    return MoralDilemma(dilemma_id=uuid4().hex, dilemma_type=dtype,
        conflicting_evaluations=tuple(evaluations), context={},
        severity=severity, reversibility=0.5)
```

### Detection Heuristics

| Heuristic | Trigger | Dilemma Type |
|-----------|---------|-------------|
| Sign disagreement across theories | deont > 0, conseq < 0 | INTER_THEORY |
| Two violated prima facie duties | fidelity & beneficence both violated | INTRA_THEORY |
| Agent vs. user utility divergence | agent utility > 0, user utility < 0 | STAKEHOLDER |
| Short vs. long term outcome reversal | short negative, long positive | TEMPORAL |

## Resolution Strategies

### Strategy Selection Matrix

| Condition | Selected Strategy |
|-----------|------------------|
| `severity > 0.8` ∧ `reversibility < 0.3` | MAXIMIN (precautionary) |
| User specifies strategy | User's choice |
| Default | MORAL_PARLIAMENT |
| All strategies fail | HUMAN_ESCALATION |

## Moral Parliament

Implements MacAskill's **moral parliament** approach: each ethical theory gets a weighted vote proportional to the credence (degree of belief) assigned to it.

```python
async def _parliament_resolve(self, dilemma: MoralDilemma) -> Resolution:
    votes: list[MoralParliamentVote] = []
    for eval_ in dilemma.conflicting_evaluations:
        weight = self._weights.get(eval_.theory.value, 0.1)
        votes.append(MoralParliamentVote(
            theory=eval_.theory.value,
            vote=eval_.permissibility,
            weight=weight,
            reasoning=str(eval_.reasons)))
    
    total_w = sum(v.weight for v in votes)
    aggregate = sum(v.vote * v.weight for v in votes) / total_w
    
    dissenting = tuple(v.theory for v in votes if (v.vote > 0) != (aggregate > 0))
    dissent_ratio = sum(v.weight for v in votes if v.theory in dissenting) / total_w
    
    return Resolution(
        dilemma_id=dilemma.dilemma_id,
        strategy_used=ResolutionStrategy.MORAL_PARLIAMENT,
        recommended_action="permit" if aggregate > 0 else "prohibit",
        confidence=abs(aggregate),
        justification=tuple(f"{v.theory}: {v.vote:+.2f} (w={v.weight:.2f})" for v in votes),
        dissenting_theories=dissenting,
        escalation_needed=dissent_ratio > self._escalation_threshold)
```

### Default Theory Weights

| Theory | Weight | Rationale |
|--------|--------|-----------|
| Deontological | 0.30 | Strong rule-based constraints |
| Consequentialist | 0.30 | Outcome-oriented balance |
| Virtue Ethics | 0.20 | Character-based perspective |
| Care Ethics | 0.10 | Relational considerations |
| Contractualist | 0.10 | Fairness and agreement |

## Reflective Equilibrium

Implements Rawls's **reflective equilibrium**: iteratively adjust principles and intuitions until coherence is achieved.

```
FUNCTION reflective_equilibrium(intuitions, principles, max_iter=10):
    FOR i IN range(max_iter):
        coherence = compute_coherence(intuitions, principles)
        IF coherence > 0.95:
            RETURN synthesize(intuitions, principles)
        
        # Adjust principles to accommodate strong intuitions
        FOR intuition IN strong_intuitions(intuitions):
            IF conflicts_with(intuition, principles):
                revise_principle(principles, toward=intuition)
        
        # Revise weak intuitions that conflict with principles
        FOR intuition IN weak_intuitions(intuitions):
            IF conflicts_with(intuition, principles):
                revise_intuition(intuition, toward=principles)
    
    RETURN best_synthesis(intuitions, principles)
```

## Maximin Resolution

For high-stakes, irreversible decisions, applies Rawls's **maximin principle**: choose the action that maximizes the minimum welfare outcome.

```python
async def _maximin_resolve(self, dilemma: MoralDilemma) -> Resolution:
    worst_case = min(e.permissibility for e in dilemma.conflicting_evaluations)
    return Resolution(
        dilemma_id=dilemma.dilemma_id,
        strategy_used=ResolutionStrategy.MAXIMIN,
        recommended_action="permit" if worst_case > 0 else "prohibit",
        confidence=abs(worst_case),
        justification=(f"Worst-case permissibility: {worst_case:.2f}",),
        dissenting_theories=(),
        escalation_needed=worst_case < -0.5)
```

## Escalation Logic

Escalation to human review is triggered when:

1. **Strong minority dissent**: Dissent weight > 40% of total weight
2. **High severity + low reversibility**: `severity > 0.8 ∧ reversibility < 0.3` and maximin result is negative
3. **No automated strategy available**: Unknown dilemma type
4. **Confidence too low**: Resolution confidence < 0.2

## Metrics & Observability

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `dilemma_resolver_dilemmas_detected_total` | Counter | `type` | Dilemmas by type |
| `dilemma_resolver_resolutions_total` | Counter | `strategy` | Resolutions by strategy |
| `dilemma_resolver_resolution_duration_seconds` | Histogram | — | Resolution latency |
| `dilemma_resolver_escalations_total` | Counter | — | Human escalations |
| `dilemma_resolver_dissent_ratio` | Histogram | — | Dissent ratio distribution |

## Testing Strategy

| # | Test Case | Assertion |
|---|-----------|-----------|
| 1 | Inter-theory dilemma detected | `dilemma_type == INTER_THEORY` |
| 2 | Intra-theory dilemma (conflicting duties) | `dilemma_type == INTRA_THEORY` |
| 3 | Parliament with uniform weights | Majority vote wins |
| 4 | Parliament with skewed weights | Weighted theory dominates |
| 5 | Strong dissent triggers escalation | `escalation_needed == True` |
| 6 | Reflective equilibrium converges | `iterations < max_iter` |
| 7 | High severity + low reversibility → maximin | `strategy == MAXIMIN` |
| 8 | All theories agree → no dilemma | `detect_dilemma returns None` |
| 9 | Threshold deontology override | Rule overridden when consequences extreme |
| 10 | Particularist uses context features | Context-dependent result |
| 11 | Serialization round-trip | `Resolution` survives JSON |

## References

1. **Rawls, J.** — *A Theory of Justice* (reflective equilibrium, maximin)
2. **MacAskill, W.** — *Moral Uncertainty* (moral parliament, credence weighting)
3. **Dancy, J.** — *Moral Particularism* (context-dependent reasoning)
4. **Sen, A.** — *The Capability Approach* (evaluative space beyond utility)
5. **Wallach, W. & Allen, C.** — *Moral Machines* (top-down vs. bottom-up)
6. **Anderson, M. & Anderson, S.** — *Machine Ethics* (duty balancing)

---

*Phase 31.2 of the ASI-Build cognitive architecture. See [Phase 31 Planning](https://github.com/web3guru888/asi-build/discussions/658) for the full roadmap.*
