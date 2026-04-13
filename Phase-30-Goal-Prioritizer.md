# Phase 30.3 — GoalPrioritizer: Multi-Objective Ranking & Conflict Detection

> **Status**: ✅ COMPLETE  
> **Issue**: [#645](https://github.com/web3guru888/asi-build/issues/645)  
> **Show & Tell**: [#652](https://github.com/web3guru888/asi-build/discussions/652)  
> **Q&A**: [#653](https://github.com/web3guru888/asi-build/discussions/653)  
> **Phase**: 30 — Autonomous Goal Generation & Motivational Architecture  
> **Wiki page**: 200 of 202

---

## Overview

The GoalPrioritizer takes a list of candidate goals from the GoalGenerator (30.1) and produces a ranked list using multi-objective Pareto optimization across five priority dimensions. It detects conflicts between mutually exclusive goals, applies penalties, and dynamically adjusts dimension weights based on current drive states from the MotivationEngine (30.2).

This component addresses the multi-criteria decision problem: **When the system has many possible goals, how should it choose?** Unlike simple priority queues, the GoalPrioritizer preserves the multi-objective structure of the decision, enabling downstream components to make informed tradeoffs.

---

## Theoretical Background

### Maslow's Hierarchy of Needs (1943)

Maslow proposed that human motivations form a hierarchy: physiological → safety → belonging → esteem → self-actualization. Lower-level needs take priority when unsatisfied. The GoalPrioritizer implements an analogous dynamic: when HOMEOSTASIS drive is high (system resources depleted), FEASIBILITY dimension weight increases, prioritizing achievable maintenance goals over ambitious exploration.

### Multi-Objective Optimization (Deb et al., 2002)

NSGA-II (Non-dominated Sorting Genetic Algorithm II) provides an efficient algorithm for multi-objective optimization. Key concepts:
- **Pareto dominance**: Goal A dominates Goal B if A is at least as good on ALL dimensions and strictly better on at least one
- **Pareto front**: The set of non-dominated solutions (no single goal dominates all others)
- **Crowding distance**: Diversity metric within a Pareto front

We adapt NSGA-II's non-dominated sorting for goal ranking, without the genetic algorithm components.

---

## Core Abstractions

### PriorityDimension Enum

```python
class PriorityDimension(str, Enum):
    """Five dimensions for multi-objective goal evaluation."""
    URGENCY = "urgency"              # Time pressure / deadline proximity
    IMPORTANCE = "importance"        # Long-term value contribution
    FEASIBILITY = "feasibility"      # Success probability given resources
    ALIGNMENT = "alignment"          # Value alignment score
    NOVELTY = "novelty"              # Exploration value / information gain
```

### Dimension Scoring Details

| Dimension | Range | Computation | High Score Means |
|-----------|-------|-------------|-----------------|
| URGENCY | [0, 1] | `1 - (deadline - now) / max_horizon` | Deadline is near |
| IMPORTANCE | [0, 1] | Value function evaluation of goal state | High long-term value |
| FEASIBILITY | [0, 1] | `P(success | resources, capabilities)` | Likely to succeed |
| ALIGNMENT | [0, 1] | Phase 11 ValueLearner score | Well-aligned with values |
| NOVELTY | [0, 1] | GoalSpec.novelty_score | Highly novel/unexplored |

### RankedGoal Dataclass

```python
@dataclass(frozen=True)
class RankedGoal:
    """Goal with priority ranking metadata."""
    goal: GoalSpec                           # Original goal specification
    rank: int                                # Position in ranked list (0 = best)
    composite_score: float                   # Weighted aggregate [0, 1]
    dimension_scores: dict[PriorityDimension, float]  # Per-dimension scores
    pareto_front: int                        # Pareto front index (0 = dominant)
    conflicts_with: FrozenSet[str]           # IDs of conflicting goals
```

### WeightedPriorityModel

```python
@dataclass
class WeightedPriorityModel:
    """Configurable priority weights and thresholds."""
    weights: dict[PriorityDimension, float]  # Must sum to 1.0
    min_threshold: float = 0.1               # Minimum composite score
    conflict_penalty: float = 0.3            # Per-conflict score reduction
```

### GoalPrioritizer Protocol

```python
class GoalPrioritizer(Protocol):
    async def prioritize(
        self, goals: list[GoalSpec], context: SystemContext
    ) -> list[RankedGoal]: ...
    
    async def detect_conflicts(
        self, goals: list[GoalSpec]
    ) -> list[tuple[str, str, str]]: ...
    
    async def reweight(
        self, drives: dict[DriveType, float]
    ) -> None: ...
```

---

## Implementation: ParetoGoalPrioritizer

### Full Algorithm

```python
class ParetoGoalPrioritizer:
    def __init__(self, model: WeightedPriorityModel):
        self._model = model
        self._conflict_detector = ConflictDetector()
        self._reweighter = DynamicReweighter(model)

    async def prioritize(
        self, goals: list[GoalSpec], context: SystemContext
    ) -> list[RankedGoal]:
        if not goals:
            return []
        
        # Step 1: Score each goal on all 5 dimensions
        scored: list[tuple[GoalSpec, dict[PriorityDimension, float]]] = []
        for goal in goals:
            scores = await self._score_goal(goal, context)
            composite = self._composite_score(scores)
            if composite >= self._model.min_threshold:
                scored.append((goal, scores))
        
        # Step 2: Non-dominated sorting (Pareto fronts)
        fronts = self._non_dominated_sort(scored)
        
        # Step 3: Detect conflicts
        conflicts = await self.detect_conflicts([g for g, _ in scored])
        conflict_map = self._build_conflict_map(conflicts)
        
        # Step 4: Build ranked list with conflict penalties
        ranked = []
        for idx, (goal, scores) in enumerate(
            sorted(scored, key=lambda x: (fronts[id(x)], -self._composite_score(x[1])))
        ):
            goal_conflicts = conflict_map.get(goal.id, frozenset())
            penalty = self._model.conflict_penalty * len(goal_conflicts)
            ranked.append(RankedGoal(
                goal=goal,
                rank=idx,
                composite_score=max(0.0, self._composite_score(scores) - penalty),
                dimension_scores=scores,
                pareto_front=fronts[id((goal, scores))],
                conflicts_with=goal_conflicts,
            ))
        
        # Re-sort by penalized composite score
        ranked.sort(key=lambda r: (-r.pareto_front == 0, -r.composite_score))
        for i, r in enumerate(ranked):
            ranked[i] = RankedGoal(
                goal=r.goal, rank=i, composite_score=r.composite_score,
                dimension_scores=r.dimension_scores, pareto_front=r.pareto_front,
                conflicts_with=r.conflicts_with,
            )
        return ranked
```

### Non-Dominated Sorting (NSGA-II)

```python
def _non_dominated_sort(
    self, scored: list[tuple[GoalSpec, dict[PriorityDimension, float]]]
) -> dict[int, int]:
    """Assign Pareto front indices using non-dominated sorting.
    
    Returns: mapping from id(scored_item) → front_index
    """
    n = len(scored)
    domination_count = [0] * n     # How many solutions dominate solution i
    dominated_set: list[list[int]] = [[] for _ in range(n)]  # Solutions dominated by i
    front_assignment: dict[int, int] = {}
    
    # Pairwise dominance comparison
    for i in range(n):
        for j in range(i + 1, n):
            if self._dominates(scored[i][1], scored[j][1]):
                dominated_set[i].append(j)
                domination_count[j] += 1
            elif self._dominates(scored[j][1], scored[i][1]):
                dominated_set[j].append(i)
                domination_count[i] += 1
    
    # Build fronts
    current_front = [i for i in range(n) if domination_count[i] == 0]
    front_idx = 0
    
    while current_front:
        next_front = []
        for i in current_front:
            front_assignment[id(scored[i])] = front_idx
            for j in dominated_set[i]:
                domination_count[j] -= 1
                if domination_count[j] == 0:
                    next_front.append(j)
        current_front = next_front
        front_idx += 1
    
    return front_assignment

def _dominates(
    self,
    a: dict[PriorityDimension, float],
    b: dict[PriorityDimension, float],
) -> bool:
    """True if a dominates b (at least as good on all, strictly better on one)."""
    dominated = False
    for dim in PriorityDimension:
        if a[dim] < b[dim]:
            return False
        if a[dim] > b[dim]:
            dominated = True
    return dominated
```

### Pareto Front Visualization

```
  Importance
  ▲
  │     ★G3          ← Front 0 (non-dominated)
  │   ★G1    ★G5
  │              ★G7
  │  ·G2    ·G4      ← Front 1 (dominated by 1 front-0 goal)
  │     ·G6
  │  ··G8             ← Front 2 (dominated by front-0 and front-1)
  └───────────────────▶ Urgency
```

---

## ConflictDetector

```python
class ConflictDetector:
    """Detects three types of conflicts between goals."""
    
    async def detect(
        self, goals: list[GoalSpec]
    ) -> list[tuple[str, str, str]]:
        """Returns: list of (goal_a_id, goal_b_id, conflict_type)."""
        conflicts = []
        for i, a in enumerate(goals):
            for b in goals[i + 1:]:
                if self._resource_conflict(a, b):
                    conflicts.append((a.id, b.id, "resource"))
                if self._temporal_conflict(a, b):
                    conflicts.append((a.id, b.id, "temporal"))
                if self._logical_conflict(a, b):
                    conflicts.append((a.id, b.id, "logical"))
        return conflicts
    
    def _resource_conflict(self, a: GoalSpec, b: GoalSpec) -> bool:
        """Goals compete for same limited resource."""
        return a.estimated_effort + b.estimated_effort > RESOURCE_LIMIT
    
    def _temporal_conflict(self, a: GoalSpec, b: GoalSpec) -> bool:
        """Overlapping deadlines with insufficient capacity."""
        if a.deadline and b.deadline:
            overlap = min(a.deadline, b.deadline) > max(datetime.utcnow(), datetime.utcnow())
            return overlap and (a.estimated_effort + b.estimated_effort > TIME_BUDGET)
        return False
    
    def _logical_conflict(self, a: GoalSpec, b: GoalSpec) -> bool:
        """Mutually exclusive preconditions or success criteria."""
        return bool(a.preconditions & b.success_criteria) or \
               bool(b.preconditions & a.success_criteria)
```

---

## DynamicReweighter

```python
class DynamicReweighter:
    """Maps drive intensities to dimension weight adjustments."""
    
    DRIVE_WEIGHT_MAP = {
        DriveType.CURIOSITY: {PriorityDimension.NOVELTY: 1.5, PriorityDimension.URGENCY: 1.2},
        DriveType.COMPETENCE: {PriorityDimension.IMPORTANCE: 1.5, PriorityDimension.FEASIBILITY: 1.2},
        DriveType.HOMEOSTASIS: {PriorityDimension.FEASIBILITY: 1.5, PriorityDimension.NOVELTY: 0.5},
        DriveType.AUTONOMY: {PriorityDimension.ALIGNMENT: 1.3},
        DriveType.RELATEDNESS: {},  # No direct dimension mapping
    }
    
    async def reweight(self, drives: dict[DriveType, float]) -> None:
        """Adjust model weights based on current drive intensities."""
        adjusted = dict(self._model.weights)
        
        for drive_type, intensity in drives.items():
            if intensity > 0.5:  # Only adjust for above-average drives
                multipliers = self.DRIVE_WEIGHT_MAP.get(drive_type, {})
                for dim, mult in multipliers.items():
                    scale = 1.0 + (mult - 1.0) * (intensity - 0.5) * 2
                    adjusted[dim] *= scale
        
        # Renormalize to sum to 1.0
        total = sum(adjusted.values())
        self._model.weights = {d: w / total for d, w in adjusted.items()}
```

---

## Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `asi_goals_prioritized_total` | Counter | — | Total prioritization runs |
| `asi_pareto_front_size` | Histogram | `front` | Goals per Pareto front |
| `asi_goal_conflicts_detected` | Counter | `conflict_type` | Conflict pairs by type |
| `asi_dimension_weights` | Gauge | `dimension` | Current weight per dimension |
| `asi_prioritization_latency_seconds` | Histogram | — | prioritize() latency |

---

## Test Targets (12)

| # | Test | Validates |
|---|------|-----------|
| 1 | `test_priority_dimension_enum` | All 5 variants |
| 2 | `test_ranked_goal_frozen` | Immutability |
| 3 | `test_pareto_front_single_obj` | Single-dimension trivial case |
| 4 | `test_pareto_front_multi_obj` | Multi-objective non-dominated sort |
| 5 | `test_conflict_resource` | Resource overlap detection |
| 6 | `test_conflict_temporal` | Temporal overlap detection |
| 7 | `test_conflict_penalty` | Conflicting goals get lower scores |
| 8 | `test_reweight_curiosity` | High curiosity → high novelty weight |
| 9 | `test_reweight_homeostasis` | High homeostasis → high feasibility |
| 10 | `test_min_threshold` | Low-scoring goals filtered |
| 11 | `test_null_prioritizer` | NullGoalPrioritizer returns input order |
| 12 | `test_factory_creation` | Factory → ParetoGoalPrioritizer |

---

## Integration Points

| Component | Phase | Integration |
|-----------|-------|-------------|
| ValueLearner | 11.3 | ALIGNMENT dimension scoring |
| GoalGenerator | 30.1 | Upstream: provides GoalSpec candidates |
| MotivationEngine | 30.2 | Drive states for dynamic reweighting |
| DriveRegulator | 30.4 | Downstream: ranked goals for regulation |
| CognitiveLoadBalancer | 28.3 | FEASIBILITY dimension resource check |

---

## References

- Maslow, A.H. (1943). A Theory of Human Motivation. *Psychological Review*, 50(4), 370-396.
- Deb, K. et al. (2002). A Fast and Elitist Multiobjective Genetic Algorithm: NSGA-II. *IEEE TEC*, 6(2), 182-197.
