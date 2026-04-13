# Phase 30.4 — DriveRegulator: Homeostatic Balance & Resource Budgeting

> **Status**: ✅ COMPLETE  
> **Issue**: [#646](https://github.com/web3guru888/asi-build/issues/646)  
> **Show & Tell**: [#654](https://github.com/web3guru888/asi-build/discussions/654)  
> **Q&A**: [#655](https://github.com/web3guru888/asi-build/discussions/655)  
> **Phase**: 30 — Autonomous Goal Generation & Motivational Architecture  
> **Wiki page**: 201 of 202

---

## Overview

The DriveRegulator maintains homeostatic balance across all five drives, preventing any single drive from dominating behavior. It manages the exploration-exploitation tradeoff using a hybrid strategy (epsilon-greedy + UCB + Thompson sampling), allocates compute/memory/time budgets to prioritized goals, and handles frustration when goals are repeatedly blocked.

This component is inspired by Hull's (1943) Drive Reduction Theory, which models motivation as the organism's attempt to maintain internal homeostasis — reducing drives that deviate from optimal setpoints.

---

## Theoretical Background

### Hull's Drive Reduction Theory (1943)

Clark Hull proposed that behavior is motivated by the need to reduce internal drives to homeostatic equilibrium. Key concepts:
- **Drive**: Internal tension state caused by unmet need
- **Setpoint**: Optimal drive level the organism seeks to maintain
- **Drive reduction**: Behavior that reduces the drive is reinforced

The DriveRegulator implements this model computationally: each DriveType has a HomeostaticSetpoint, and regulation actions correct deviations from setpoints.

### Exploration-Exploitation Tradeoff

Three classic strategies, combined in a hybrid approach:

| Strategy | Principle | Strength | Weakness |
|----------|-----------|----------|----------|
| ε-Greedy | Random exploration with probability ε | Simple, guaranteed exploration | Exploration is undirected |
| UCB | Optimistic under uncertainty | Principled uncertainty handling | Can over-explore uncertain-but-low-value |
| Thompson Sampling | Sample from Bayesian posterior | Naturally adaptive, Bayesian optimal | Early instability before enough data |

---

## Core Abstractions

### HomeostaticSetpoint

```python
@dataclass(frozen=True)
class HomeostaticSetpoint:
    """Target configuration for a single drive."""
    drive_type: DriveType
    target_intensity: float          # Desired drive level [0, 1]
    tolerance_band: float            # Acceptable deviation (± from target)
    correction_rate: float           # Proportional correction speed
    min_intensity: float = 0.05      # Floor — never fully suppress
    max_intensity: float = 0.95      # Ceiling — prevent saturation
```

**Default setpoints**:
| Drive | Target | Tolerance | Correction Rate |
|-------|--------|-----------|-----------------|
| CURIOSITY | 0.50 | 0.10 | 0.15 |
| COMPETENCE | 0.50 | 0.10 | 0.15 |
| AUTONOMY | 0.60 | 0.15 | 0.10 |
| RELATEDNESS | 0.40 | 0.15 | 0.10 |
| HOMEOSTASIS | 0.50 | 0.05 | 0.20 |

### RegulationAction

```python
@dataclass(frozen=True)
class RegulationAction:
    """Output of the regulation cycle."""
    adjustments: dict[DriveType, float]     # Drive intensity corrections
    exploration_rate: float                  # Current epsilon [0, 1]
    resource_allocation: dict[str, float]    # Budget per goal_id
    blocked_goals: FrozenSet[str]           # Goals with insufficient resources
    rationale: str                           # Human-readable explanation
```

### ResourceBudget

```python
@dataclass
class ResourceBudget:
    """Tracks available and consumed resources."""
    compute_budget: float            # Available compute-hours
    memory_budget: float             # Available memory GB
    time_budget: float               # Available wall-clock hours
    used_compute: float = 0.0
    used_memory: float = 0.0
    used_time: float = 0.0

    @property
    def remaining_compute(self) -> float:
        return max(0.0, self.compute_budget - self.used_compute)

    @property
    def remaining_memory(self) -> float:
        return max(0.0, self.memory_budget - self.used_memory)

    @property
    def utilization(self) -> float:
        total = self.compute_budget + self.memory_budget + self.time_budget
        used = self.used_compute + self.used_memory + self.used_time
        return used / total if total > 0 else 0.0
```

### FrustrationResponse

```python
@dataclass(frozen=True)
class FrustrationResponse:
    """Response to a blocked goal based on escalation level."""
    level: int                       # 1=retry, 2=decompose, 3=deprioritize, 4=abandon
    action: str                      # Description of escalation action
    modified_goal: Optional[GoalSpec]  # Modified goal (if decomposed)
    abandon: bool                    # True if goal should be abandoned
```

### DriveRegulator Protocol

```python
class DriveRegulator(Protocol):
    async def regulate(
        self, drives: dict[DriveType, float],
        setpoints: list[HomeostaticSetpoint]
    ) -> RegulationAction: ...
    
    async def allocate_resources(
        self, ranked_goals: list[RankedGoal],
        budget: ResourceBudget
    ) -> dict[str, float]: ...
    
    async def handle_frustration(
        self, blocked_goal: str, attempts: int
    ) -> FrustrationResponse: ...
```

---

## Implementation: DefaultDriveRegulator

### Homeostatic Regulation

```python
class DefaultDriveRegulator:
    def __init__(
        self,
        epsilon_init: float = 0.3,
        epsilon_min: float = 0.01,
        epsilon_decay: float = 0.995,
        ucb_c: float = 1.414,
    ):
        self._epsilon_init = epsilon_init
        self._epsilon_min = epsilon_min
        self._epsilon_decay = epsilon_decay
        self._ucb_c = ucb_c
        self._step = 0
        self._goal_stats: dict[str, GoalStats] = {}  # Per-goal tracking

    async def regulate(
        self, drives: dict[DriveType, float],
        setpoints: list[HomeostaticSetpoint]
    ) -> RegulationAction:
        adjustments: dict[DriveType, float] = {}
        rationale_parts: list[str] = []
        
        for sp in setpoints:
            current = drives.get(sp.drive_type, 0.5)
            deviation = current - sp.target_intensity
            
            # Within tolerance band → no correction needed
            if abs(deviation) <= sp.tolerance_band:
                adjustments[sp.drive_type] = 0.0
                continue
            
            # Proportional correction toward setpoint
            correction = -deviation * sp.correction_rate
            
            # Clamp to min/max bounds
            new_intensity = current + correction
            new_intensity = max(sp.min_intensity, min(sp.max_intensity, new_intensity))
            correction = new_intensity - current
            
            adjustments[sp.drive_type] = correction
            rationale_parts.append(
                f"{sp.drive_type.value}: {current:.2f}→{new_intensity:.2f}"
            )
        
        exploration_rate = self._compute_exploration_rate()
        self._step += 1
        
        return RegulationAction(
            adjustments=adjustments,
            exploration_rate=exploration_rate,
            resource_allocation={},  # Filled by allocate_resources()
            blocked_goals=frozenset(),
            rationale="; ".join(rationale_parts) or "All drives within tolerance",
        )
```

### Homeostatic Regulation Diagram

```
Intensity
1.0 ┤ max_intensity ─────────────────────
    │
    │        ╱╲        ╱╲
    │      ╱    ╲    ╱    ╲     ← correction pushes back
0.6 ┤────╱──────╲──╱──────╲── target + tolerance
0.5 ┤═══════════════════════ ← target_intensity
0.4 ┤──────────────────────── target - tolerance
    │  ╲    ╱        ╲╱
    │    ╲╱                     ← correction pushes up
0.0 ┤ min_intensity ─────────────────────
    └────────────────────────────▶ Time
```

### Exploration-Exploitation Hybrid

```python
def _compute_exploration_rate(self) -> float:
    """Hybrid: ε-greedy + UCB signal + Thompson signal."""
    # Base epsilon with decay
    epsilon = max(
        self._epsilon_min,
        self._epsilon_init * (self._epsilon_decay ** self._step)
    )
    
    # UCB signal: are there goals with high uncertainty?
    ucb_signal = self._ucb_exploration_signal()
    
    # Thompson signal: variance of posterior samples
    thompson_signal = self._thompson_exploration_signal()
    
    # Weighted combination
    rate = 0.5 * epsilon + 0.3 * ucb_signal + 0.2 * thompson_signal
    return min(1.0, max(0.0, rate))

def _ucb_exploration_signal(self) -> float:
    """Returns 1.0 if UCB recommends a different goal than greedy."""
    if not self._goal_stats:
        return 0.5  # High uncertainty when no data
    
    greedy_best = max(self._goal_stats.values(), key=lambda s: s.mean_reward)
    
    ucb_scores = {}
    for goal_id, stats in self._goal_stats.items():
        ucb = stats.mean_reward + self._ucb_c * math.sqrt(
            math.log(self._step + 1) / max(stats.attempts, 1)
        )
        ucb_scores[goal_id] = ucb
    
    ucb_best_id = max(ucb_scores, key=ucb_scores.get)
    return 1.0 if ucb_best_id != greedy_best.goal_id else 0.0

def _thompson_exploration_signal(self) -> float:
    """Returns variance of Thompson samples (high variance = explore)."""
    if not self._goal_stats:
        return 0.5
    
    samples = []
    for stats in self._goal_stats.values():
        alpha = stats.successes + 1
        beta = stats.failures + 1
        sample = random.betavariate(alpha, beta)
        samples.append(sample)
    
    if len(samples) < 2:
        return 0.0
    variance = sum((s - sum(samples)/len(samples))**2 for s in samples) / len(samples)
    return min(1.0, variance * 4)  # Scale to [0, 1]
```

### Resource Allocation

```python
async def allocate_resources(
    self, ranked_goals: list[RankedGoal], budget: ResourceBudget
) -> dict[str, float]:
    """Allocate compute budget to goals in priority order."""
    allocation: dict[str, float] = {}
    blocked: list[str] = []
    
    for ranked in ranked_goals:
        effort = ranked.goal.estimated_effort
        
        if effort <= budget.remaining_compute:
            allocation[ranked.goal.id] = effort
            budget.used_compute += effort
        elif budget.remaining_compute > 0:
            # Partial allocation
            allocation[ranked.goal.id] = budget.remaining_compute
            budget.used_compute = budget.compute_budget
        else:
            blocked.append(ranked.goal.id)
    
    return allocation
```

### Frustration Handling

```python
async def handle_frustration(
    self, blocked_goal: str, attempts: int
) -> FrustrationResponse:
    """Escalating response to repeatedly blocked goals."""
    if attempts <= 3:
        return FrustrationResponse(
            level=1, action="Retry with perturbed parameters",
            modified_goal=None, abandon=False,
        )
    elif attempts <= 6:
        return FrustrationResponse(
            level=2, action="Decompose into smaller sub-goals",
            modified_goal=None, abandon=False,
        )
    elif attempts <= 9:
        return FrustrationResponse(
            level=3, action="Deprioritize and try alternatives",
            modified_goal=None, abandon=False,
        )
    else:
        return FrustrationResponse(
            level=4, action="Abandon goal, mark infeasible, update world model",
            modified_goal=None, abandon=True,
        )
```

**Escalation ladder**:
```
Attempts   Level   Action                     Frustration Δ
─────────  ─────   ────────────────────────   ─────────────
  1-3        1     Retry with perturbation    +0.05/attempt
  4-6        2     Decompose → sub-goals      +0.10/attempt
  7-9        3     Deprioritize & alternate   +0.15/attempt
  10+        4     Abandon & update model     → reset to 0
```

---

## NullDriveRegulator

```python
class NullDriveRegulator:
    """No-op regulator for testing."""
    
    async def regulate(self, drives, setpoints) -> RegulationAction:
        return RegulationAction(
            adjustments={}, exploration_rate=0.0,
            resource_allocation={}, blocked_goals=frozenset(),
            rationale="NullRegulator: no regulation applied",
        )
    
    async def allocate_resources(self, ranked_goals, budget) -> dict[str, float]:
        return {}
    
    async def handle_frustration(self, blocked_goal, attempts) -> FrustrationResponse:
        return FrustrationResponse(level=0, action="noop", modified_goal=None, abandon=False)
```

---

## Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `asi_drive_deviation` | Gauge | `drive_type` | Deviation from setpoint |
| `asi_exploration_rate` | Gauge | — | Current exploration rate |
| `asi_resource_utilization` | Gauge | `resource_type` | Budget utilization fraction |
| `asi_frustration_escalations` | Counter | `level` | Escalation events by level |
| `asi_regulation_latency_seconds` | Histogram | — | regulate() latency |

---

## Test Targets (12)

| # | Test | Validates |
|---|------|-----------|
| 1 | `test_homeostatic_setpoint_frozen` | Immutability |
| 2 | `test_correction_high_drive` | High drive → negative correction |
| 3 | `test_correction_low_drive` | Low drive → positive correction |
| 4 | `test_tolerance_no_action` | Within band → zero correction |
| 5 | `test_epsilon_decay` | Epsilon decreases over steps |
| 6 | `test_ucb_exploration` | Uncertain goals get UCB bonus |
| 7 | `test_thompson_convergence` | Thompson converges to best |
| 8 | `test_resource_proportional` | Priority-ordered allocation |
| 9 | `test_frustration_level_1` | 1-3 attempts → retry |
| 10 | `test_frustration_abandon` | 10+ attempts → abandon |
| 11 | `test_null_regulator` | No-op returns |
| 12 | `test_factory_creation` | Factory → DefaultDriveRegulator |

---

## Integration Points

| Component | Phase | Integration |
|-----------|-------|-------------|
| MotivationEngine | 30.2 | Provides drive intensities to regulate |
| GoalPrioritizer | 30.3 | Provides ranked goals for resource allocation |
| CognitiveLoadBalancer | 28.3 | Resource budget information |
| MetaCognitiveMonitor | 29.3 | Frustration pattern tracking |
| AutonomyOrchestrator | 30.5 | Consumes RegulationAction |

---

## References

- Hull, C.L. (1943). Principles of Behavior. Appleton-Century.
- Ryan, R.M. & Deci, E.L. (2000). Self-Determination Theory. *American Psychologist*.
- Auer, P., Cesa-Bianchi, N., & Fischer, P. (2002). Finite-time Analysis of UCB. *Machine Learning*, 47(2-3), 235-256.
- Thompson, W.R. (1933). On the Likelihood that One Unknown Probability Exceeds Another. *Biometrika*, 25(3/4), 285-294.
