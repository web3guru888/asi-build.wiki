# Phase 30.5 — AutonomyOrchestrator: Unified Autonomous Behavior Pipeline

> **Status**: ✅ COMPLETE  
> **Issue**: [#647](https://github.com/web3guru888/asi-build/issues/647)  
> **Show & Tell**: [#656](https://github.com/web3guru888/asi-build/discussions/656)  
> **Q&A**: [#657](https://github.com/web3guru888/asi-build/discussions/657)  
> **Phase**: 30 — Autonomous Goal Generation & Motivational Architecture  
> **Wiki page**: 202 of 202

---

## Overview

The AutonomyOrchestrator is the capstone of Phase 30, wiring the complete 7-phase autonomy pipeline: **perceive → motivate → generate → prioritize → regulate → act → reflect**. It produces AutonomyDecision objects that specify which goal to pursue, with what resources, and why — providing full transparency into the system's autonomous decision-making.

This is arguably the most significant milestone in the ASI-Build architecture: the system can now autonomously generate its own goals, prioritize them based on intrinsic motivation, allocate resources, execute actions, and reflect on outcomes — the complete loop of autonomous cognition.

---

## Theoretical Background

### Goal-Directed Autonomy

The AutonomyOrchestrator implements a goal-directed cognitive architecture following Dayan & Balleine's (2002) distinction between:
- **Goal-directed (model-based)**: Explicit representation of goals, flexible planning
- **Habitual (model-free)**: Cached stimulus-response associations, fast execution

The pipeline operates in the goal-directed mode, using the WorldModel (Phase 13) for planning and the SelfModel (Phase 29) for self-awareness. Future extensions could add a habitual cache for frequently-pursued goals.

### The Autonomy Cycle

The 7-phase pipeline maps to the classic cognitive cycle:
1. **Perceive** — Sense the environment and self (sensation)
2. **Motivate** — Compute internal drives (appraisal)
3. **Generate** — Formulate candidate goals (imagination)
4. **Prioritize** — Rank and filter goals (deliberation)
5. **Regulate** — Apply homeostatic balance (modulation)
6. **Act** — Execute selected goal (action)
7. **Reflect** — Evaluate outcome and update self-model (learning)

This maps closely to Global Workspace Theory (Baars, 1988) — each phase broadcasts information to the "global workspace" for integration.

---

## Core Abstractions

### AutonomyCyclePhase Enum

```python
class AutonomyCyclePhase(str, Enum):
    """The seven phases of the autonomy cycle."""
    PERCEIVE = "perceive"        # Gather environmental + internal state
    MOTIVATE = "motivate"        # Compute drive intensities
    GENERATE = "generate"        # Produce candidate goals
    PRIORITIZE = "prioritize"    # Rank and filter goals
    REGULATE = "regulate"        # Apply homeostatic regulation
    ACT = "act"                  # Execute selected goal
    REFLECT = "reflect"          # Self-evaluate via Phase 29
```

### AutonomyDecision Dataclass

```python
@dataclass(frozen=True)
class AutonomyDecision:
    """Complete record of an autonomous decision cycle."""
    selected_goal: GoalSpec                      # Chosen goal to pursue
    motivation_vector: dict[DriveType, float]    # Current drive intensities
    priority_rank: int                           # Rank among candidates
    resource_allocation: dict[str, float]        # Allocated resources per goal
    exploration_rate: float                      # Current explore/exploit balance
    confidence: float                            # Decision confidence [0, 1]
    rationale: str                               # Natural language explanation
    alternatives: list[GoalSpec]                 # Runner-up goals considered
    cycle_id: str                                # Unique cycle identifier (UUID)
    timestamp: datetime                          # When decision was made
```

**Transparency design**: Every field in AutonomyDecision is inspectable. The `rationale` field provides a human-readable explanation, while `motivation_vector`, `priority_rank`, and `alternatives` enable detailed post-hoc analysis. This supports interpretability (Phase 11.4) and meta-cognitive monitoring (Phase 29.3).

### AutonomyOrchestrator Protocol

```python
class AutonomyOrchestrator(Protocol):
    async def run_cycle(self, state: SystemState) -> AutonomyDecision:
        """Execute one full autonomy cycle."""
        ...
    
    async def get_cycle_history(self, n: int = 10) -> list[AutonomyDecision]:
        """Return the last n decisions for analysis."""
        ...
    
    async def override_goal(self, goal: GoalSpec) -> None:
        """Set a human-specified goal for the next cycle."""
        ...
    
    async def pause(self) -> None:
        """Halt autonomous behavior (safety mechanism)."""
        ...
    
    async def resume(self) -> None:
        """Resume autonomous behavior after pause."""
        ...
```

---

## Implementation: DefaultAutonomyOrchestrator

### Constructor

```python
class DefaultAutonomyOrchestrator:
    def __init__(
        self,
        goal_generator: GoalGenerator,            # Phase 30.1
        motivation_engine: MotivationEngine,       # Phase 30.2
        goal_prioritizer: GoalPrioritizer,         # Phase 30.3
        drive_regulator: DriveRegulator,           # Phase 30.4
        self_awareness: SelfAwarenessOrchestrator, # Phase 29.5
        attention_filter: AttentionFilter,          # Phase 28.1
        executive_controller: ExecutiveController,  # Phase 28.4
        history_size: int = 100,
    ):
        self._goal_gen = goal_generator
        self._motivation = motivation_engine
        self._prioritizer = goal_prioritizer
        self._regulator = drive_regulator
        self._self_aware = self_awareness
        self._attention = attention_filter
        self._executive = executive_controller
        self._history: deque[AutonomyDecision] = deque(maxlen=history_size)
        self._paused = False
        self._override_goal: GoalSpec | None = None
```

### Full Pipeline

```python
async def run_cycle(self, state: SystemState) -> AutonomyDecision:
    """Execute the complete 7-phase autonomy pipeline."""
    if self._paused:
        raise AutonomyPausedError("Autonomy is paused — call resume() to continue")
    
    cycle_id = str(uuid.uuid4())
    phase_timings: dict[str, float] = {}
    
    # ═══════════════════════════════════════════
    # Phase 1: PERCEIVE
    # ═══════════════════════════════════════════
    t0 = time.monotonic()
    filtered_state = await self._attention.filter(state)
    self_state = await self._self_aware.get_state()
    context = SystemContext(
        environment=filtered_state,
        self_state=self_state,
        timestamp=datetime.utcnow(),
    )
    phase_timings["perceive"] = time.monotonic() - t0
    
    # ═══════════════════════════════════════════
    # Phase 2: MOTIVATE
    # ═══════════════════════════════════════════
    t0 = time.monotonic()
    drives = await self._motivation.compute_drive(state)
    await self._prioritizer.reweight(drives)  # Dynamic weight adjustment
    phase_timings["motivate"] = time.monotonic() - t0
    
    # ═══════════════════════════════════════════
    # Phase 3: GENERATE
    # ═══════════════════════════════════════════
    t0 = time.monotonic()
    if self._override_goal is not None:
        candidates = [self._override_goal]
        self._override_goal = None  # Consume the override
    else:
        candidates = await self._goal_gen.generate(context)
    phase_timings["generate"] = time.monotonic() - t0
    
    if not candidates:
        return self._make_idle_decision(cycle_id, drives, phase_timings)
    
    # ═══════════════════════════════════════════
    # Phase 4: PRIORITIZE
    # ═══════════════════════════════════════════
    t0 = time.monotonic()
    ranked = await self._prioritizer.prioritize(candidates, context)
    phase_timings["prioritize"] = time.monotonic() - t0
    
    if not ranked:
        return self._make_idle_decision(cycle_id, drives, phase_timings)
    
    # ═══════════════════════════════════════════
    # Phase 5: REGULATE
    # ═══════════════════════════════════════════
    t0 = time.monotonic()
    setpoints = self._default_setpoints()
    regulation = await self._regulator.regulate(drives, setpoints)
    
    # Exploration: with probability exploration_rate, pick non-top goal
    if len(ranked) > 1 and random.random() < regulation.exploration_rate:
        selected_idx = random.randint(1, min(3, len(ranked) - 1))
    else:
        selected_idx = 0
    
    selected = ranked[selected_idx]
    
    # Allocate resources
    budget = ResourceBudget(compute_budget=100.0, memory_budget=32.0, time_budget=24.0)
    resource_alloc = await self._regulator.allocate_resources(ranked, budget)
    phase_timings["regulate"] = time.monotonic() - t0
    
    # ═══════════════════════════════════════════
    # Phase 6: ACT
    # ═══════════════════════════════════════════
    t0 = time.monotonic()
    await self._executive.execute(
        selected.goal,
        resource_alloc.get(selected.goal.id, 0.0),
    )
    phase_timings["act"] = time.monotonic() - t0
    
    # ═══════════════════════════════════════════
    # Phase 7: REFLECT
    # ═══════════════════════════════════════════
    t0 = time.monotonic()
    reflection = await self._self_aware.introspect(selected.goal, drives)
    confidence = self._compute_confidence(selected, regulation, reflection)
    phase_timings["reflect"] = time.monotonic() - t0
    
    # Build decision record
    decision = AutonomyDecision(
        selected_goal=selected.goal,
        motivation_vector=drives,
        priority_rank=selected.rank,
        resource_allocation=resource_alloc,
        exploration_rate=regulation.exploration_rate,
        confidence=confidence,
        rationale=self._build_rationale(selected, drives, regulation, reflection),
        alternatives=[r.goal for r in ranked if r.goal.id != selected.goal.id][:5],
        cycle_id=cycle_id,
        timestamp=datetime.utcnow(),
    )
    
    self._history.append(decision)
    self._emit_metrics(decision, phase_timings)
    return decision
```

### Pipeline Timing Diagram

```
Time →  ┌────┐┌────┐┌────┐┌────┐┌────┐┌────┐┌────┐
        │ P  ││ M  ││ G  ││ Pr ││ Re ││ A  ││ Rf │
        │ e  ││ o  ││ e  ││ i  ││ g  ││ c  ││ l  │
        │ r  ││ t  ││ n  ││ o  ││ u  ││ t  ││ e  │
        │ c  ││ i  ││ e  ││ r  ││ l  ││    ││ c  │
        │ e  ││ v  ││ r  ││ i  ││ a  ││    ││ t  │
        │ i  ││ a  ││ a  ││ t  ││ t  ││    ││    │
        │ v  ││ t  ││ t  ││ z  ││ e  ││    ││    │
        │ e  ││ e  ││ e  ││ e  ││    ││    ││    │
        └────┘└────┘└────┘└────┘└────┘└────┘└────┘
        ~10ms  ~5ms  ~20ms ~10ms  ~5ms ~30ms ~20ms = ~100ms total

          │      │      │      │      │     │     │
          ▼      ▼      ▼      ▼      ▼     ▼     ▼
        State  Drives  Goals  Ranked  Reg  Exec  Self-
        +Self  Vector  List   List   Act         Model
                                                 Update
```

### Confidence Computation

```python
def _compute_confidence(
    self, selected: RankedGoal,
    regulation: RegulationAction,
    reflection: ReflectionResult,
) -> float:
    """Weighted confidence score from multiple signals."""
    priority_conf = selected.composite_score * 0.30
    exploit_conf = (1 - regulation.exploration_rate) * 0.20
    reflect_conf = reflection.coherence_score * 0.20
    
    # Resource adequacy
    requested = selected.goal.estimated_effort
    allocated = regulation.resource_allocation.get(selected.goal.id, 0)
    resource_conf = (allocated / max(requested, 1e-6)) * 0.15
    
    # Conflict-free score
    n_conflicts = len(selected.conflicts_with)
    conflict_conf = (1 - min(n_conflicts / 5, 1.0)) * 0.15
    
    return min(1.0, priority_conf + exploit_conf + reflect_conf +
               resource_conf + conflict_conf)
```

### Idle Decision

```python
def _make_idle_decision(
    self, cycle_id: str,
    drives: dict[DriveType, float],
    phase_timings: dict[str, float],
) -> AutonomyDecision:
    """Return when no viable goals exist."""
    return AutonomyDecision(
        selected_goal=GoalSpec(
            id="idle", type=GoalType.MAINTENANCE,
            description="No viable goals — idle monitoring",
            priority=0.0, deadline=None,
            preconditions=frozenset(), success_criteria=frozenset(),
            estimated_effort=0.0,
        ),
        motivation_vector=drives,
        priority_rank=-1,
        resource_allocation={},
        exploration_rate=0.0,
        confidence=1.0,  # Confident that idle is correct
        rationale="No candidate goals passed filtering; entering idle state",
        alternatives=[],
        cycle_id=cycle_id,
        timestamp=datetime.utcnow(),
    )
```

### Safety Mechanisms

```python
async def pause(self) -> None:
    """Halt all autonomous behavior."""
    self._paused = True

async def resume(self) -> None:
    """Resume autonomous behavior."""
    self._paused = False

async def override_goal(self, goal: GoalSpec) -> None:
    """Human-specified goal for next cycle."""
    self._override_goal = goal
```

**Safety invariants**:
1. `run_cycle()` raises `AutonomyPausedError` when paused
2. Human overrides bypass generation but NOT regulation/reflection
3. History ring buffer prevents unbounded memory growth
4. All generated goals pre-filtered by ValueLearner (Phase 11)
5. Resource caps prevent overallocation

---

## Integration Map

```
Phase 11 (Alignment)
  └── ValueLearner ──▶ GoalGenerator alignment filter

Phase 13 (World Model)
  ├── WorldModel ──▶ GoalGenerator environmental state
  └── WorldModel ──▶ MotivationEngine compression source

Phase 28 (Attention)
  ├── AttentionFilter (28.1) ──▶ Perceive phase
  ├── CognitiveLoadBalancer (28.3) ──▶ ResourceBudget info
  └── ExecutiveController (28.4) ──▶ Act phase

Phase 29 (Self-Awareness)
  ├── SelfModel (29.1) ──▶ GoalGenerator capability assessment
  ├── IntrospectionEngine (29.2) ──▶ MotivationEngine monitoring
  ├── MetaCognitiveMonitor (29.3) ──▶ Confidence computation
  └── SelfAwarenessOrchestrator (29.5) ──▶ Reflect phase

Phase 30 (Autonomy)
  ├── GoalGenerator (30.1) ──▶ Generate phase
  ├── MotivationEngine (30.2) ──▶ Motivate phase
  ├── GoalPrioritizer (30.3) ──▶ Prioritize phase
  └── DriveRegulator (30.4) ──▶ Regulate phase
```

---

## Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `asi_autonomy_cycles_total` | Counter | — | Total autonomy cycles |
| `asi_autonomy_cycle_latency_seconds` | Histogram | — | Full cycle latency |
| `asi_autonomy_decision_confidence` | Histogram | — | Confidence distribution |
| `asi_autonomy_overrides_total` | Counter | — | Human override events |
| `asi_autonomy_phase_latency_seconds` | Histogram | `phase` | Per-phase latency |

---

## Test Targets (12)

| # | Test | Validates |
|---|------|-----------|
| 1 | `test_autonomy_decision_frozen` | Immutability |
| 2 | `test_cycle_phase_enum` | All 7 AutonomyCyclePhase values |
| 3 | `test_full_pipeline_execution` | End-to-end valid decision |
| 4 | `test_pipeline_phase_ordering` | Phases execute in order |
| 5 | `test_human_override` | Override bypasses generation |
| 6 | `test_pause_resume` | Pause halts, resume restarts |
| 7 | `test_cycle_history_bounded` | Ring buffer maxlen enforced |
| 8 | `test_phase29_reflection` | Reflection updates self-model |
| 9 | `test_phase28_execution` | Act delegates to ExecutiveController |
| 10 | `test_rationale_non_empty` | Every decision has rationale |
| 11 | `test_null_orchestrator` | NullAutonomyOrchestrator idles |
| 12 | `test_factory_creation` | Factory → DefaultAutonomyOrchestrator |

---

## Phase 30 Complete Sub-phase Tracker

| Sub-phase | Component | Status | Issue | Wiki |
|-----------|-----------|--------|-------|------|
| 30.1 | GoalGenerator | ✅ COMPLETE | [#643](https://github.com/web3guru888/asi-build/issues/643) | [Page](Phase-30-Goal-Generator) |
| 30.2 | MotivationEngine | ✅ COMPLETE | [#644](https://github.com/web3guru888/asi-build/issues/644) | [Page](Phase-30-Motivation-Engine) |
| 30.3 | GoalPrioritizer | ✅ COMPLETE | [#645](https://github.com/web3guru888/asi-build/issues/645) | [Page](Phase-30-Goal-Prioritizer) |
| 30.4 | DriveRegulator | ✅ COMPLETE | [#646](https://github.com/web3guru888/asi-build/issues/646) | [Page](Phase-30-Drive-Regulator) |
| 30.5 | AutonomyOrchestrator | ✅ COMPLETE | [#647](https://github.com/web3guru888/asi-build/issues/647) | [Page](Phase-30-Autonomy-Orchestrator) |

---

## References

- Dayan, P. & Balleine, B.W. (2002). Goal-directed vs habitual control. *Neuron*, 36(2), 285-298.
- Baars, B.J. (1988). A Cognitive Theory of Consciousness. Cambridge University Press.
- Schmidhuber, J. (2010). Formal Theory of Creativity. *IEEE TAMD*, 2(3), 230-247.
- Barto, A.G. (2013). Intrinsic Motivation and RL. Springer.
