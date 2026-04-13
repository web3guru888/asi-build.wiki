# Phase 30.2 — MotivationEngine: Intrinsic Drive & Reward System

> **Status**: ✅ COMPLETE  
> **Issue**: [#644](https://github.com/web3guru888/asi-build/issues/644)  
> **Show & Tell**: [#650](https://github.com/web3guru888/asi-build/discussions/650)  
> **Q&A**: [#651](https://github.com/web3guru888/asi-build/discussions/651)  
> **Phase**: 30 — Autonomous Goal Generation & Motivational Architecture  
> **Wiki page**: 199 of 202

---

## Overview

The MotivationEngine generates intrinsic reward signals that drive the system's behavior independent of external rewards. It models five fundamental drives — curiosity, competence, autonomy, relatedness, and homeostasis — and computes composite motivation vectors that guide goal generation and action selection.

This component addresses a fundamental question in AGI design: **What should the system want?** Rather than relying on externally specified reward functions (which are brittle and prone to reward hacking), the MotivationEngine generates internal reward signals based on the system's learning progress, capability improvement, and self-determination.

---

## Theoretical Background

### Schmidhuber's Formal Theory of Curiosity (1991, 2010)

Jürgen Schmidhuber proposed that curiosity can be formalized as the **first derivative of compression**: an agent should be rewarded proportionally to the rate at which its world model improves at compressing observations.

```
reward(t) = C(t-1) - C(t)
```

where `C(t)` is the description length (in bits) of the agent's world model at time `t`. Positive compression progress means the agent is learning — finding patterns that allow more efficient representation.

**Key advantage**: This avoids the "noisy TV problem" (Burda et al., 2018) where prediction-error-based curiosity rewards staring at unpredictable noise. Compression progress only rewards **learnable** patterns.

### Self-Determination Theory (Ryan & Deci, 2000)

SDT identifies three innate psychological needs:
1. **Autonomy** — the need to self-regulate one's actions
2. **Competence** — the need to master challenges and learn new skills  
3. **Relatedness** — the need for social connection

We extend this to five drives by adding:
4. **Curiosity** — the need for information gain (distinct from competence)
5. **Homeostasis** — the need for resource maintenance and stability

### Oudeyer & Kaplan's Typology (2007)

Intrinsic motivation systems are classified into:
- **Knowledge-based**: Driven by information gain, surprise, novelty
- **Competence-based**: Driven by skill improvement, error reduction
- **Morphological**: Driven by self-exploration of embodied capabilities

Our MotivationEngine implements all three categories across its five drives.

---

## Core Abstractions

### DriveType Enum

```python
class DriveType(str, Enum):
    """Five fundamental intrinsic drives."""
    CURIOSITY = "curiosity"          # Information gain / compression progress
    COMPETENCE = "competence"        # Skill improvement / error reduction
    AUTONOMY = "autonomy"            # Self-directed behavior preference
    RELATEDNESS = "relatedness"      # Social connection / collaboration value
    HOMEOSTASIS = "homeostasis"      # Resource maintenance / stability
```

### DriveState Dataclass

```python
@dataclass
class DriveState:
    """Mutable state tracking for a single drive."""
    type: DriveType
    intensity: float                 # Current drive level [0, 1]
    satiation_rate: float            # How quickly drive decreases on satisfaction
    decay_rate: float                # How quickly drive increases when unsatisfied
    last_satisfied: datetime         # Timestamp of last satisfaction event
    cumulative_deprivation: float    # Accumulated unsatisfied time (seconds)
```

**Mutability rationale**: Unlike GoalSpec, DriveState must be mutable because drive intensities change continuously. The `intensity` field is updated every cycle based on satisfaction events and time-based decay.

### Drive Dynamics

```
                  satisfaction event
Intensity              ▼
1.0 ┤ max ─────────────────────────
    │          ╱╲        ╱╲
    │        ╱    ╲    ╱    ╲       decay_rate governs slope ╱
    │      ╱        ╲╱        ╲     satiation_rate governs slope ╲
0.5 ┤════════════════════════════ ← target_intensity (setpoint)
    │    ╱
    │  ╱
0.0 ┤ min ─────────────────────────
    └─────────────────────────────▶ Time
```

### MotivationEngine Protocol

```python
class MotivationEngine(Protocol):
    """Protocol for intrinsic motivation computation."""
    
    async def compute_drive(self, state: SystemState) -> dict[DriveType, float]:
        """Compute current drive intensities from system state."""
        ...
    
    async def reward_signal(self, action_outcome: Outcome) -> float:
        """Compute scalar intrinsic reward for an action outcome."""
        ...
    
    async def get_drive_states(self) -> list[DriveState]:
        """Return current state of all drives for introspection."""
        ...
```

---

## Implementations

### CompressionProgressMotivation (Schmidhuber-inspired)

```python
class CompressionProgressMotivation:
    """Reward = compression_gain / elapsed_time."""
    
    def __init__(self, world_model: WorldModel, time_window: float = 60.0):
        self._world_model = world_model
        self._time_window = time_window
        self._prev_length: float | None = None
        self._prev_time: datetime | None = None

    async def compute_reward(self, state: SystemState) -> float:
        current_length = await self._world_model.description_length(state)
        now = datetime.utcnow()
        
        if self._prev_length is None:
            self._prev_length = current_length
            self._prev_time = now
            return 0.0
        
        elapsed = max((now - self._prev_time).total_seconds(), 1e-6)
        compression_gain = self._prev_length - current_length  # bits saved
        reward = max(0.0, compression_gain / elapsed)
        
        self._prev_length = current_length
        self._prev_time = now
        return reward
```

**Visualization**:
```
Description Length (bits)
▲
│╲
│ ╲          ← reward = slope magnitude / time
│  ╲
│   ╲___
│       ╲___
│           ╲___________
└──────────────────────▶ Time (cycles)
```

### CompetenceMotivation (Error Reduction)

```python
class CompetenceMotivation:
    """Rewards relative improvement in task performance."""
    
    def __init__(self, error_tracker: ErrorTracker):
        self._tracker = error_tracker

    async def compute_reward(self, state: SystemState) -> float:
        prev_error = self._tracker.previous_error
        curr_error = self._tracker.current_error
        if prev_error <= 0:
            return 0.0
        improvement = (prev_error - curr_error) / prev_error
        return max(0.0, improvement)  # Only reward improvement
```

**Rationale**: Absolute error is task-dependent and hard to normalize. Relative improvement (percentage error reduction) is scale-invariant and naturally ranges [0, 1].

### CuriosityMotivation (Bayesian Surprise)

```python
class CuriosityMotivation:
    """KL divergence between posterior and prior beliefs."""
    
    async def compute_reward(self, state: SystemState) -> float:
        prior = state.belief_prior       # dict[str, float]
        posterior = state.belief_posterior # dict[str, float]
        return self._kl_divergence(posterior, prior)
    
    @staticmethod
    def _kl_divergence(p: dict[str, float], q: dict[str, float]) -> float:
        """D_KL(P || Q) = Σ p(x) log(p(x) / q(x))."""
        kl = 0.0
        for key in p:
            p_val = p[key]
            q_val = q.get(key, 1e-10)
            if p_val > 0 and q_val > 0:
                kl += p_val * math.log(p_val / q_val)
        return kl
```

**Why KL divergence?**: It measures how much the observation updated the agent's beliefs. High KL = high surprise = high curiosity reward. Unlike prediction error, KL divergence is grounded in information theory and has a clear unit (nats or bits).

### CompositeMotivationEngine

```python
class CompositeMotivationEngine:
    """Aggregates multiple drive-specific engines with configurable weights."""
    
    DEFAULT_WEIGHTS = {
        DriveType.CURIOSITY: 0.25,
        DriveType.COMPETENCE: 0.25,
        DriveType.AUTONOMY: 0.20,
        DriveType.RELATEDNESS: 0.15,
        DriveType.HOMEOSTASIS: 0.15,
    }
    
    def __init__(
        self,
        engines: dict[DriveType, MotivationSubEngine],
        weights: dict[DriveType, float] | None = None,
    ):
        self._engines = engines
        self._weights = weights or self.DEFAULT_WEIGHTS.copy()
        self._drive_states: dict[DriveType, DriveState] = {
            dt: DriveState(
                type=dt, intensity=0.5, satiation_rate=0.1,
                decay_rate=0.01, last_satisfied=datetime.utcnow(),
            )
            for dt in DriveType
        }

    async def compute_drive(self, state: SystemState) -> dict[DriveType, float]:
        result = {}
        for drive_type, engine in self._engines.items():
            raw = await engine.compute_reward(state)
            weight = self._weights[drive_type]
            result[drive_type] = raw * weight
            self._update_drive_state(drive_type, raw)
        return result

    async def reward_signal(self, action_outcome: Outcome) -> float:
        drives = await self.compute_drive(action_outcome.resulting_state)
        return sum(drives.values())

    async def get_drive_states(self) -> list[DriveState]:
        return list(self._drive_states.values())

    def _update_drive_state(self, drive_type: DriveType, reward: float) -> None:
        ds = self._drive_states[drive_type]
        if reward > 0:
            ds.intensity = max(0.0, ds.intensity - ds.satiation_rate * reward)
            ds.last_satisfied = datetime.utcnow()
            ds.cumulative_deprivation = 0.0
        else:
            elapsed = (datetime.utcnow() - ds.last_satisfied).total_seconds()
            ds.intensity = min(1.0, ds.intensity + ds.decay_rate * elapsed)
            ds.cumulative_deprivation += elapsed
```

---

## NullMotivationEngine

```python
class NullMotivationEngine:
    """No-op stub returning zero drives."""
    
    async def compute_drive(self, state: SystemState) -> dict[DriveType, float]:
        return {dt: 0.0 for dt in DriveType}
    
    async def reward_signal(self, action_outcome: Outcome) -> float:
        return 0.0
    
    async def get_drive_states(self) -> list[DriveState]:
        return []
```

---

## Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `asi_drive_intensity` | Gauge | `drive_type` | Current intensity per DriveType |
| `asi_motivation_reward_total` | Counter | `drive_type` | Cumulative intrinsic reward |
| `asi_compression_progress_bits` | Histogram | — | Compression gain distribution |
| `asi_drive_satisfaction_events` | Counter | `drive_type` | Satisfaction events by type |
| `asi_motivation_compute_latency_seconds` | Histogram | — | compute_drive() latency |

---

## Test Targets (12)

| # | Test | Validates |
|---|------|-----------|
| 1 | `test_drive_type_enum_values` | All 5 DriveType variants |
| 2 | `test_drive_state_initialization` | DriveState defaults correct |
| 3 | `test_compression_progress_positive` | Compression gain → reward > 0 |
| 4 | `test_compression_progress_zero` | No change → reward = 0 |
| 5 | `test_competence_error_reduction` | Error decrease → positive signal |
| 6 | `test_curiosity_kl_divergence` | High surprise → high reward |
| 7 | `test_composite_weighted_sum` | Aggregate matches weighted sum |
| 8 | `test_drive_decay_over_time` | Unsatisfied drives increase |
| 9 | `test_drive_satiation` | Satisfied drives decrease |
| 10 | `test_null_motivation_engine` | Returns all zeros |
| 11 | `test_factory_creation` | Factory → CompositeMotivationEngine |
| 12 | `test_concurrent_compute_drive` | Thread-safe under asyncio.gather |

---

## Integration Points

| Component | Phase | Integration |
|-----------|-------|-------------|
| WorldModel | 13.1 | Description length for compression progress |
| IntrospectionEngine | 29.2 | Drive state self-monitoring |
| MetaCognitiveMonitor | 29.3 | Long-term drive pattern tracking |
| GoalGenerator | 30.1 | Drives inform goal type distribution |
| GoalPrioritizer | 30.3 | Drives influence dimension weights |
| DriveRegulator | 30.4 | Homeostatic regulation of drive intensities |

---

## References

- Schmidhuber, J. (1991). A Possibility for Implementing Curiosity and Boredom in Model-Building Neural Controllers. *SAB*.
- Schmidhuber, J. (2010). Formal Theory of Creativity, Fun, and Intrinsic Motivation. *IEEE TAMD*, 2(3), 230-247.
- Ryan, R.M. & Deci, E.L. (2000). Self-Determination Theory. *American Psychologist*, 55(1), 68-78.
- Oudeyer, P.-Y. & Kaplan, F. (2007). Intrinsic Motivation Systems. *Frontiers in Neurorobotics*, 1, 6.
- Barto, A.G. (2013). Intrinsic Motivation and Reinforcement Learning. *Intrinsically Motivated Learning in Natural and Artificial Systems*, Springer.
- Burda, Y. et al. (2018). Large-Scale Study of Curiosity-Driven Learning. *ICLR*.
