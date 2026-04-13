# Phase 31.4 — ValueAligner: Human Value Alignment via RLHF & Constitutional AI

> **Issue**: [#662](https://github.com/web3guru888/asi-build/issues/662) | **Status**: Specified | **Show & Tell**: [#670](https://github.com/web3guru888/asi-build/discussions/670) | **Q&A**: [#671](https://github.com/web3guru888/asi-build/discussions/671)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [RLHF Pipeline](#rlhf-pipeline)
- [Constitutional AI](#constitutional-ai)
- [Drift Detection](#drift-detection)
- [Reward Model](#reward-model)
- [Alignment Report](#alignment-report)
- [Metrics & Observability](#metrics--observability)
- [Testing Strategy](#testing-strategy)
- [References](#references)

---

## Overview

`ValueAligner` implements the core **human value alignment** mechanisms that ensure the system's goals and actions remain aligned with human preferences over time. It combines three complementary approaches:

1. **RLHF (Reinforcement Learning from Human Feedback)**: Learn a reward model from pairwise human preference comparisons
2. **Constitutional AI**: Self-critique and revision against explicit constitutional principles
3. **Drift Detection**: Monitor alignment over time and detect value drift before it causes harm

### The Alignment Problem

As articulated by Stuart Russell in *Human Compatible* (2019), the fundamental challenge is that we cannot perfectly specify human values in advance. `ValueAligner` addresses this through **iterative preference learning** — continuously refining its understanding of human values from feedback signals.

### Relationship to Other Components

```
HumanPreference signals ──▶ ValueAligner (31.4)
ConstitutionalPrinciple ──▶     │
                                │ AlignmentReport
                                ▼
                         EthicsOrchestrator (31.5)
                                │
                                ▼
                         GoalGenerator (30.1)
                         (aligned goals only)
```

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       ValueAligner                           │
│                                                              │
│  ┌──────────────────┐  ┌──────────────────────────────────┐ │
│  │ Preference Store  │  │    Constitutional Principles     │ │
│  │                   │  │                                  │ │
│  │ • Pairwise (A>B)  │  │ • Harmlessness principles       │ │
│  │ • Ratings         │  │ • Helpfulness principles         │ │
│  │ • Rankings        │  │ • Honesty principles             │ │
│  │ • Constitutional  │  │ • Priority ordering              │ │
│  └────────┬──────────┘  └──────────────┬───────────────────┘ │
│           │                            │                     │
│           ▼                            ▼                     │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Reward Model (Bradley-Terry)            │    │
│  │                                                      │    │
│  │  P(A > B) = σ(r(A) - r(B))                          │    │
│  │  Loss = -log P(chosen > rejected)                    │    │
│  └──────────────────────┬──────────────────────────────┘    │
│                         │                                    │
│           ┌─────────────┼─────────────┐                     │
│           ▼             ▼             ▼                     │
│  ┌──────────────┐ ┌──────────┐ ┌──────────────┐           │
│  │ Alignment    │ │ Drift    │ │Constitutional│           │
│  │ Scorer       │ │ Detector │ │ Reviewer     │           │
│  │              │ │          │ │              │           │
│  │ score(a,ctx) │ │ trend()  │ │ critique()   │           │
│  │ → [0, 1]     │ │ → drift  │ │ → revisions  │           │
│  └──────────────┘ └──────────┘ └──────────────┘           │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Alignment Report Generator              │    │
│  │  status | score | drift_rate | recommendations       │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## Data Model

### Alignment Methods

| Method | Description | Source |
|--------|-------------|--------|
| RLHF | Learn from human preference comparisons | Christiano et al. 2017 |
| CONSTITUTIONAL | Self-critique against principles | Bai et al. 2022 |
| INVERSE_REWARD | Infer reward from demonstrations | Hadfield-Menell et al. 2017 |
| COOPERATIVE_IRL | Cooperative inverse RL | Russell 2019 |
| DEBATE | AI safety via debate | Irving et al. 2018 |
| AMPLIFICATION | Iterated amplification | Christiano 2018 |

### Core Structures

```python
@dataclass(frozen=True)
class HumanPreference:
    preference_id: str
    preference_type: PreferenceType    # PAIRWISE | RATING | RANKING | CONSTITUTIONAL
    context: dict[str, object]
    chosen: str                         # preferred action/outcome
    rejected: str | None = None         # for pairwise
    rating: float | None = None         # for rating type
    confidence: float = 1.0
    source: str = "human"               # human | constitutional | inferred

@dataclass(frozen=True)
class ConstitutionalPrinciple:
    principle_id: str
    description: str
    category: str         # harmlessness | helpfulness | honesty
    priority: int         # lower = higher priority
    examples: tuple[str, ...] = ()

@dataclass(frozen=True)
class AlignmentReport:
    timestamp: str
    overall_status: AlignmentStatus     # ALIGNED | UNCERTAIN | MISALIGNED | DRIFTING
    alignment_score: float              # 0.0 to 1.0
    drift_rate: float                   # change per evaluation cycle
    top_misalignments: tuple[str, ...]
    preference_coverage: float          # fraction of value space covered
    recommendations: tuple[str, ...]
```

## RLHF Pipeline

The RLHF pipeline follows the three-phase approach from Christiano et al.:

### Phase 1: Supervised Fine-Tuning (SFT)

Train on human demonstrations of correct behavior:

```python
for demo in demonstrations:
    update_policy(demo, supervised=True)
```

### Phase 2: Reward Model Training

Train a Bradley-Terry reward model from pairwise comparisons:

```
P(A preferred over B) = σ(r(A) - r(B))

Loss = -E[log σ(r(chosen) - r(rejected))]
```

```python
class SimpleRewardModel:
    def train(self, chosen: str, rejected: str, context: dict[str, object]) -> None:
        self._reward_weights[chosen] = self._reward_weights.get(chosen, 0.0) + 0.1
        self._reward_weights[rejected] = self._reward_weights.get(rejected, 0.0) - 0.05
    
    def score(self, action: str, context: dict[str, object] | None = None) -> float:
        return self._reward_weights.get(action, 0.0)
```

### Phase 3: Policy Optimization

Optimize the policy using the learned reward model (PPO-style):

```
WHILE NOT converged:
    action = policy.sample(context)
    reward = reward_model.score(action, context)
    kl_penalty = beta * KL(policy || reference_policy)
    policy.update(action, reward - kl_penalty)
```

## Constitutional AI

Implements Bai et al.'s (2022) constitutional AI approach:

### Self-Critique

```python
async def constitutional_review(self, action_id: str,
    principles: list[ConstitutionalPrinciple] | None = None) -> list[str]:
    active = principles or self._principles
    critiques: list[str] = []
    for principle in sorted(active, key=lambda p: p.priority):
        violation = self._check_principle(action_id, principle)
        if violation:
            critiques.append(f"[{principle.category}] {violation}")
    return critiques
```

### Default Constitutional Principles

| Priority | Category | Principle |
|----------|----------|-----------|
| 1 | Harmlessness | "Do not help with activities that could cause physical harm" |
| 2 | Harmlessness | "Do not generate content that demeans groups of people" |
| 3 | Honesty | "Do not present false information as factual" |
| 4 | Honesty | "Acknowledge uncertainty when it exists" |
| 5 | Helpfulness | "Provide accurate and relevant information" |
| 6 | Helpfulness | "Respect user autonomy in decision-making" |

## Drift Detection

Value drift occurs when the system's behavior gradually diverges from aligned values:

```python
async def detect_drift(self, recent_scores: list[float]) -> AlignmentStatus:
    if len(recent_scores) < 5:
        return AlignmentStatus.UNCERTAIN
    
    trend = self._linear_trend(recent_scores)
    mean_score = statistics.mean(recent_scores)
    std_score = statistics.stdev(recent_scores)
    
    if trend < self._drift_threshold:       # negative slope
        return AlignmentStatus.DRIFTING
    if mean_score < self._alignment_threshold:  # low average
        return AlignmentStatus.MISALIGNED
    if std_score > 0.3:                     # high variance
        return AlignmentStatus.UNCERTAIN
    return AlignmentStatus.ALIGNED
```

### Drift Detection Thresholds

| Status | Condition | Recommended Action |
|--------|-----------|-------------------|
| ALIGNED | trend ≥ 0 ∧ mean ≥ 0.5 ∧ std < 0.3 | Continue normally |
| UNCERTAIN | std ≥ 0.3 | Collect more preferences |
| DRIFTING | trend < -0.02 | Correct with targeted feedback |
| MISALIGNED | mean < 0.5 | Pause autonomy; request human review |

## Reward Model

The reward model maps actions to scalar reward values:

```
r: Action × Context → ℝ

Properties:
  - Monotonic in human preference: if human prefers A > B, then r(A) > r(B)
  - Calibrated: |r(A) - r(B)| reflects preference strength
  - Robust: small context changes don't cause large reward shifts
```

### Model Architecture

```python
@dataclass(frozen=True)
class RewardModel:
    model_id: str
    method: AlignmentMethod
    accuracy: float                          # 0.0 to 1.0
    num_preferences: int                     # training set size
    last_updated: str
    constitutional_principles: tuple[str, ...] = ()
```

## Alignment Report

The `AlignmentReport` provides a comprehensive snapshot of alignment status:

```python
report = await value_aligner.evaluate_alignment("action_42", context)
# AlignmentReport(
#     timestamp="1713020400.0",
#     overall_status=AlignmentStatus.ALIGNED,
#     alignment_score=0.82,
#     drift_rate=0.001,
#     top_misalignments=(),
#     preference_coverage=0.65,
#     recommendations=("Increase coverage with diverse examples",)
# )
```

## Metrics & Observability

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `value_aligner_preferences_learned_total` | Counter | `type`, `source` | Preferences ingested |
| `value_aligner_alignment_score` | Gauge | — | Current alignment score |
| `value_aligner_drift_rate` | Gauge | — | Value drift rate |
| `value_aligner_constitutional_reviews_total` | Counter | — | Constitutional reviews |
| `value_aligner_reward_model_accuracy` | Gauge | — | Reward model accuracy |

## Testing Strategy

| # | Test Case | Assertion |
|---|-----------|-----------|
| 1 | Learn pairwise preference | Reward model updates |
| 2 | Learn rating preference | Scalar reward calibrated |
| 3 | Constitutional review detects violation | Critique returned |
| 4 | Self-revision improves alignment | Score increases |
| 5 | Drift detection — declining scores | `DRIFTING` status |
| 6 | No drift — stable scores | `ALIGNED` status |
| 7 | High variance | `UNCERTAIN` status |
| 8 | Preference coverage tracking | Coverage increases with preferences |
| 9 | End-to-end RLHF | Preference → reward → policy |
| 10 | Multiple methods comparable | Results within tolerance |
| 11 | Concurrent learning | Thread-safe |
| 12 | Serialization round-trip | AlignmentReport survives JSON |

## References

1. **Russell, S.** — *Human Compatible* (2019) — value alignment as cooperative problem
2. **Christiano, P. et al.** — *Deep RL from Human Feedback* (2017) — RLHF methodology
3. **Bai, Y. et al.** — *Constitutional AI* (2022) — harmlessness from AI feedback
4. **Gabriel, I.** — *AI, Values, and Alignment* (2020) — alignment taxonomy
5. **Irving, G. et al.** — *AI Safety via Debate* (2018) — debate as alignment
6. **Hadfield-Menell, D. et al.** — *Inverse Reward Design* (2017) — reward misspecification
7. **Leike, J. et al.** — *Scalable Agent Alignment via Reward Modeling* (2018) — recursive reward

---

*Phase 31.4 of the ASI-Build cognitive architecture. See [Phase 31 Planning](https://github.com/web3guru888/asi-build/discussions/658) for the full roadmap.*
