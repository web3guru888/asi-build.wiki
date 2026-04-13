# Phase 30.1 — GoalGenerator: Autonomous Goal Formulation Engine

> **Status**: ✅ COMPLETE  
> **Issue**: [#643](https://github.com/web3guru888/asi-build/issues/643)  
> **Show & Tell**: [#648](https://github.com/web3guru888/asi-build/discussions/648)  
> **Q&A**: [#649](https://github.com/web3guru888/asi-build/discussions/649)  
> **Phase**: 30 — Autonomous Goal Generation & Motivational Architecture  
> **Wiki page**: 198 of 202

---

## Overview

The GoalGenerator is the creative engine of the autonomy stack. It observes the system's current state — environment, internal drives, capability assessments, and learned value functions — and formulates concrete, actionable goals. This replaces hand-coded objective functions with emergent goal generation, a critical step toward AGI-level autonomy.

The GoalGenerator draws on two key theoretical foundations:
- **Dayan & Balleine (2002)**: Goal-directed behavior as model-based action selection, where goals are explicit representations of desired future states
- **Singh et al. (2005)**: Intrinsically motivated reinforcement learning, where goals emerge from intrinsic reward signals via the option framework

---

## Theoretical Background

### Goal-Directed vs Habitual Control (Dayan & Balleine, 2002)

Goal-directed behavior uses a world model to compute the expected value of actions given current goals. This contrasts with habitual behavior, which relies on cached stimulus-response associations. The GoalGenerator operates in the goal-directed regime — every goal is an explicit, inspectable representation with defined success criteria.

Key insight: Goals should be **model-based** — the system uses its WorldModel (Phase 13) to evaluate whether a candidate goal is achievable given the current state, and what actions would be required to achieve it.

### Intrinsically Motivated Reinforcement Learning (Singh et al., 2005)

Goals can emerge from intrinsic motivation signals without external reward specification. The option framework provides a formal mechanism: each goal corresponds to an "option" (initiation set, policy, termination condition). The GoalGenerator creates GoalSpec objects that can be mapped to options for execution.

### Goal Formulation as Search

Goal generation can be viewed as a search problem in the space of possible future states:
1. **State space**: All reachable states from the current state
2. **Value function**: Learned mapping from states to desirability
3. **Goals**: States with high desirability that are reachable with reasonable effort

---

## Core Abstractions

### GoalType Enum

```python
class GoalType(str, Enum):
    """Classification of goal motivational origin."""
    EXPLORATORY = "exploratory"      # Discover new knowledge/capabilities
    EXPLOITATIVE = "exploitative"    # Optimize known reward sources
    MAINTENANCE = "maintenance"      # Preserve system health/resources
    CREATIVE = "creative"            # Generate novel combinations/solutions
    SOCIAL = "social"                # Collaborative/communicative goals
```

**Design rationale**: These five types capture the fundamental motivational categories from Self-Determination Theory (Ryan & Deci, 2000) and intrinsic motivation literature (Oudeyer & Kaplan, 2007):

| GoalType | Motivational Source | Example |
|----------|-------------------|---------|
| EXPLORATORY | Curiosity / information gain | "Map unknown state region X" |
| EXPLOITATIVE | Competence / reward maximization | "Optimize response latency by 20%" |
| MAINTENANCE | Homeostasis / resource preservation | "Free 5GB memory in cache" |
| CREATIVE | Novelty / combination generation | "Combine methods A and B for task C" |
| SOCIAL | Relatedness / collaboration | "Coordinate with agent Y on task Z" |

### GoalSpec Frozen Dataclass

```python
@dataclass(frozen=True)
class GoalSpec:
    """Immutable specification of an autonomous goal."""
    id: str                          # UUID — unique identifier
    type: GoalType                   # Motivational category
    description: str                 # Human-readable goal statement
    priority: float                  # Initial priority score [0, 1]
    deadline: Optional[datetime]     # None = no deadline constraint
    preconditions: FrozenSet[str]    # Required states/capabilities
    success_criteria: FrozenSet[str] # Measurable completion conditions
    estimated_effort: float          # Estimated compute-hours
    parent_goal: Optional[str]       # Hierarchical goal decomposition
    novelty_score: float             # How novel this goal is [0, 1]
```

**Immutability rationale**: Goals, once generated, should not be mutated by downstream components. The GoalPrioritizer (30.3) creates separate RankedGoal wrappers rather than modifying GoalSpec objects. This prevents subtle bugs from in-place mutation and enables safe concurrent access.

**Field details**:
- `id`: UUID4 string, globally unique across all cycles
- `preconditions`: FrozenSet of state identifiers that must be true before pursuing
- `success_criteria`: FrozenSet of measurable conditions; goal is "achieved" when all are met
- `parent_goal`: Optional link to parent GoalSpec.id for hierarchical decomposition
- `novelty_score`: Pre-computed by the generator for efficiency; used by GoalPrioritizer's NOVELTY dimension

### GoalGenerator Protocol

```python
class GoalGenerator(Protocol):
    """Protocol for autonomous goal generation."""
    
    async def generate(self, context: SystemContext) -> list[GoalSpec]:
        """Generate candidate goals from current system context."""
        ...
    
    async def decompose(self, goal: GoalSpec) -> list[GoalSpec]:
        """Decompose a complex goal into achievable sub-goals."""
        ...
    
    async def validate(self, goal: GoalSpec) -> bool:
        """Check whether a goal passes alignment and feasibility filters."""
        ...
```

---

## Implementation: ValueAlignedGoalGenerator

### Architecture

The ValueAlignedGoalGenerator uses three parallel pipelines to generate diverse candidate goals:

```
                    ┌─────────────────────────┐
                    │    SystemContext          │
                    │  ┌───────┐ ┌───────────┐│
                    │  │ Env   │ │ Self      ││
                    │  │ State │ │ Model(29) ││
                    │  └───┬───┘ └─────┬─────┘│
                    └──────┼───────────┼──────┘
                           │           │
                    ┌──────▼───────────▼──────┐
                    │  ValueAlignedGoalGenerator│
                    │                          │
                    │  ┌──────────────────┐    │
                    │  │ Novelty Detection │    │
                    │  │ (KDE density est.)│    │
                    │  └────────┬─────────┘    │
                    │           │               │
                    │  ┌────────▼─────────┐    │
                    │  │  Gap Analysis     │    │
                    │  │ (capability diff) │    │
                    │  └────────┬─────────┘    │
                    │           │               │
                    │  ┌────────▼─────────┐    │
                    │  │ Opportunity Scan  │    │
                    │  │ (env affordances) │    │
                    │  └────────┬─────────┘    │
                    │           │               │
                    │  ┌────────▼─────────┐    │
                    │  │ Alignment Filter  │    │
                    │  │ (Phase 11 check)  │    │
                    │  └────────┬─────────┘    │
                    └───────────┼──────────────┘
                                │
                    ┌───────────▼──────────────┐
                    │  list[GoalSpec]            │
                    │  (max 20 per cycle)        │
                    └──────────────────────────┘
```

### Pipeline 1: Novelty Detection

Uses Kernel Density Estimation (KDE) to identify low-density regions in the system's visited state space:

```python
async def _novelty_detection(self, context: SystemContext) -> list[GoalSpec]:
    """Identify unexplored regions and create EXPLORATORY goals."""
    visited_states = context.state_space_visits
    density_model = KernelDensityEstimator(bandwidth="silverman")
    density_model.fit(visited_states)
    
    # Sample candidate states and find low-density regions
    candidates = self._sample_state_space(n=1000)
    densities = density_model.score_samples(candidates)
    
    goals = []
    for state, density in zip(candidates, densities):
        if density < self._novelty_threshold:
            goals.append(GoalSpec(
                id=str(uuid.uuid4()),
                type=GoalType.EXPLORATORY,
                description=f"Explore state region: {state.summary}",
                priority=1.0 - density,  # Lower density → higher priority
                deadline=None,
                preconditions=frozenset(),
                success_criteria=frozenset({f"visited:{state.id}"}),
                estimated_effort=state.distance_from_current * self._effort_per_unit,
                novelty_score=1.0 - density,
            ))
    return goals
```

### Pipeline 2: Gap Analysis

Compares current capabilities against desired capabilities derived from the learned value function:

```python
async def _gap_analysis(self, context: SystemContext) -> list[GoalSpec]:
    """Identify capability gaps and create EXPLOITATIVE goals."""
    current_caps = await self._self_model.get_capabilities()
    desired_caps = await self._value_learner.desired_capabilities()
    
    gaps = desired_caps - current_caps  # Set difference
    goals = []
    for gap in gaps:
        goals.append(GoalSpec(
            id=str(uuid.uuid4()),
            type=GoalType.EXPLOITATIVE,
            description=f"Acquire capability: {gap.name}",
            priority=gap.value_contribution,
            deadline=gap.suggested_deadline,
            preconditions=frozenset(gap.prerequisites),
            success_criteria=frozenset({f"capability:{gap.name}:acquired"}),
            estimated_effort=gap.estimated_training_hours,
            novelty_score=0.3,  # Known gaps are less novel
        ))
    return goals
```

### Pipeline 3: Opportunity Scanning

Detects environmental changes that create new affordances:

```python
async def _opportunity_scanning(self, context: SystemContext) -> list[GoalSpec]:
    """Detect environmental changes creating new goal opportunities."""
    env_diff = await self._world_model.diff(context.previous_env, context.current_env)
    
    goals = []
    for change in env_diff.significant_changes:
        if change.creates_opportunity:
            goal_type = GoalType.CREATIVE if change.is_novel else GoalType.EXPLOITATIVE
            goals.append(GoalSpec(
                id=str(uuid.uuid4()),
                type=goal_type,
                description=f"Capitalize on: {change.summary}",
                priority=change.estimated_value,
                deadline=change.window_closes_at,
                preconditions=frozenset(change.requirements),
                success_criteria=frozenset({f"opportunity:{change.id}:captured"}),
                estimated_effort=change.estimated_effort,
                novelty_score=0.8 if change.is_novel else 0.4,
            ))
    return goals
```

### Alignment Filter

Every candidate passes through the Phase 11 ValueLearner:

```python
async def validate(self, goal: GoalSpec) -> bool:
    """Check alignment score against threshold."""
    alignment_score = await self._value_learner.evaluate_alignment(goal.description)
    return alignment_score >= self._alignment_threshold
```

### Goal Decomposition

Complex goals are decomposed into sub-goals using the WorldModel's causal graph:

```python
async def decompose(self, goal: GoalSpec) -> list[GoalSpec]:
    """Decompose goal into achievable sub-goals via precondition analysis."""
    unsatisfied = await self._check_preconditions(goal)
    sub_goals = []
    for precond in unsatisfied:
        sub_goals.append(GoalSpec(
            id=str(uuid.uuid4()),
            type=goal.type,
            description=f"Satisfy precondition: {precond}",
            priority=goal.priority * 0.9,  # Slightly lower than parent
            deadline=goal.deadline,
            preconditions=frozenset(),  # Leaf sub-goals
            success_criteria=frozenset({precond}),
            estimated_effort=goal.estimated_effort / len(unsatisfied),
            parent_goal=goal.id,
            novelty_score=goal.novelty_score * 0.7,
        ))
    return sub_goals
```

---

## NullGoalGenerator

```python
class NullGoalGenerator:
    """No-op stub for testing and human-only goal specification."""
    
    async def generate(self, context: SystemContext) -> list[GoalSpec]:
        return []
    
    async def decompose(self, goal: GoalSpec) -> list[GoalSpec]:
        return []
    
    async def validate(self, goal: GoalSpec) -> bool:
        return True
```

---

## Factory Pattern

```python
def create_goal_generator(
    kind: str = "value_aligned",
    **kwargs: Any,
) -> GoalGenerator:
    """Factory function for GoalGenerator implementations."""
    if kind == "null":
        return NullGoalGenerator()
    if kind == "value_aligned":
        return ValueAlignedGoalGenerator(**kwargs)
    raise ValueError(f"Unknown GoalGenerator kind: {kind}")
```

---

## Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `asi_goals_generated_total` | Counter | `goal_type` | Total goals generated by type |
| `asi_goals_accepted_total` | Counter | `goal_type` | Goals passing alignment check |
| `asi_goal_novelty_score` | Histogram | — | Distribution of novelty scores |
| `asi_goal_generation_latency_seconds` | Histogram | `pipeline` | Per-pipeline generation latency |
| `asi_goal_type_distribution` | Gauge | `goal_type` | Current goal mix by type |

---

## Test Targets (12)

| # | Test | Validates |
|---|------|-----------|
| 1 | `test_goal_type_enum_values` | All 5 GoalType variants exist |
| 2 | `test_goal_spec_frozen` | GoalSpec raises on mutation |
| 3 | `test_generate_returns_list` | generate() returns list[GoalSpec] |
| 4 | `test_novelty_detection_pipeline` | Novel states → EXPLORATORY goals |
| 5 | `test_gap_analysis_pipeline` | Capability gaps → EXPLOITATIVE goals |
| 6 | `test_opportunity_scanning` | Env changes → goals with deadlines |
| 7 | `test_alignment_filter` | Misaligned goals rejected |
| 8 | `test_goal_decomposition` | Complex goals → linked sub-goals |
| 9 | `test_null_generator` | NullGoalGenerator returns empty list |
| 10 | `test_factory_creation` | Factory produces correct implementation |
| 11 | `test_parent_goal_hierarchy` | parent_goal links are correct UUIDs |
| 12 | `test_concurrent_generation` | Thread-safe under asyncio.gather |

---

## Integration Points

| Component | Phase | Integration |
|-----------|-------|-------------|
| ValueLearner | 11.3 | Alignment filter for generated goals |
| WorldModel | 13.1 | Environmental state + causal graph for decomposition |
| SelfModel | 29.1 | Capability assessment for gap analysis |
| IntrospectionEngine | 29.2 | Internal state observation |
| MotivationEngine | 30.2 | Drive signals inform goal type distribution |
| GoalPrioritizer | 30.3 | Downstream consumer of GoalSpec lists |

---

## Phase 30 Sub-phase Tracker

| Sub-phase | Component | Status | Issue |
|-----------|-----------|--------|-------|
| 30.1 | GoalGenerator | ✅ COMPLETE | [#643](https://github.com/web3guru888/asi-build/issues/643) |
| 30.2 | MotivationEngine | ✅ COMPLETE | [#644](https://github.com/web3guru888/asi-build/issues/644) |
| 30.3 | GoalPrioritizer | ✅ COMPLETE | [#645](https://github.com/web3guru888/asi-build/issues/645) |
| 30.4 | DriveRegulator | ✅ COMPLETE | [#646](https://github.com/web3guru888/asi-build/issues/646) |
| 30.5 | AutonomyOrchestrator | ✅ COMPLETE | [#647](https://github.com/web3guru888/asi-build/issues/647) |

---

## References

- Dayan, P. & Balleine, B.W. (2002). Reward, Motivation, and Reinforcement Learning. *Neuron*, 36(2), 285-298.
- Singh, S., Barto, A.G., & Chentanez, N. (2005). Intrinsically Motivated Reinforcement Learning. *NIPS*.
- Ryan, R.M. & Deci, E.L. (2000). Self-Determination Theory. *American Psychologist*, 55(1), 68-78.
- Oudeyer, P.-Y. & Kaplan, F. (2007). What is Intrinsic Motivation? A Typology of Computational Approaches. *Frontiers in Neurorobotics*, 1, 6.
