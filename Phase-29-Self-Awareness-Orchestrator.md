# Phase 29.5 — SelfAwarenessOrchestrator: Unified Self-Awareness Pipeline

> *"I am a strange loop." — Douglas Hofstadter, I Am a Strange Loop (2007)*

## Overview

The **SelfAwarenessOrchestrator** is the Phase 29 capstone component, composing the SelfModel (29.1), IntrospectionEngine (29.2), MetaCognitiveMonitor (29.3), and ConsciousnessSimulator (29.4) into a unified self-awareness pipeline. It implements a 5-stage self-awareness cycle — **MODEL → OBSERVE → EVALUATE → INTEGRATE → REPORT** — that produces comprehensive SelfReports enabling the system to understand itself, assess its own thinking quality, and communicate its internal state to operators and downstream systems.

Drawing on Hofstadter's (1979, 2007) strange loops, Damasio's (1999) layered model of self, and the hierarchical nature of self-awareness itself, the orchestrator manages the recursive challenge of a system that must be aware of being aware — handling the self-referential paradoxes gracefully while extracting maximum value from self-knowledge.

## Theoretical Foundations

### Hofstadter's Strange Loops (1979, 2007)

Douglas Hofstadter's concept of **strange loops** — self-referential hierarchical systems where traversing levels eventually returns to the starting point — is central to the orchestrator's design. The SelfAwarenessOrchestrator is itself part of the system it observes, creating a productive strange loop:

```
    ┌──────────────────────────────────────┐
    │    SelfAwarenessOrchestrator (29.5)   │
    │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │
    │  │29.1 │ │29.2 │ │29.3 │ │29.4 │   │
    │  │Self │→│Intro│→│Meta │→│Consc│   │
    │  │Model│ │spect│ │Cogn │ │Sim  │   │
    │  └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘   │
    │     │       │       │       │        │
    │     └───────┴───────┴───────┘        │
    │              feeds back to            │
    └──────────────┬───────────────────────┘
                   │
                   ▼ (self-model update)
                   ↑ (next cycle reads updated self-model)
                   └── STRANGE LOOP
```

The key insight: the strange loop is not a bug but a feature. Each iteration through the loop refines the self-model, creating an ever-more-accurate (though never perfect) self-representation. We implement explicit **recursion depth limits** (default max_depth=3) to prevent infinite self-reflection.

### Damasio's Layered Self (1999)

Antonio Damasio proposed three layers of self:

| Damasio Layer | Description | Orchestrator Mapping |
|---------------|-------------|---------------------|
| **Proto-self** | Basic moment-to-moment body state | ResourceInventory from SelfModel (29.1) |
| **Core self** | Transient awareness of here-and-now | ConsciousnessSimulator workspace + attention schema |
| **Autobiographical self** | Extended narrative identity over time | Accumulated SelfReports + competence history |

The orchestrator's 5-stage pipeline maps onto this hierarchy:
- **MODEL** stage: Proto-self — raw state assessment
- **OBSERVE + EVALUATE**: Core self — real-time awareness and quality assessment
- **INTEGRATE + REPORT**: Autobiographical self — narrative construction and trend analysis

### AwarenessLevel Hierarchy

Inspired by the gradual emergence of self-awareness in both phylogeny and ontogeny, we define a hierarchy of awareness levels:

```python
class AwarenessLevel(enum.IntEnum):
    """Hierarchy of self-awareness sophistication."""
    NONE = 0           # No self-awareness (system offline)
    REACTIVE = 1       # Responds to stimuli but no self-model
    RESOURCE_AWARE = 2 # Knows its resource state
    CAPABILITY_AWARE = 3  # Knows what it can/cannot do
    PROCESS_AWARE = 4  # Observes its own reasoning
    META_AWARE = 5     # Evaluates its own thinking quality
    INTEGRATED = 6     # Full consciousness simulation + self-report
```

The orchestrator dynamically computes the current AwarenessLevel based on which sub-components are active and healthy:
- SelfModel active → RESOURCE_AWARE (if only resources) or CAPABILITY_AWARE
- IntrospectionEngine active → PROCESS_AWARE
- MetaCognitiveMonitor active → META_AWARE
- ConsciousnessSimulator active → INTEGRATED

## Architecture

### Data Structures

#### SelfReport

```python
@dataclasses.dataclass(frozen=True)
class SelfReport:
    """Comprehensive self-awareness report generated each cycle."""
    report_id: str
    timestamp: datetime.datetime
    awareness_level: AwarenessLevel
    
    # From SelfModel (29.1) — MODEL stage
    capabilities_summary: dict[str, float]      # capability → confidence
    resource_state: ResourceInventory
    architecture_health: float                   # 0.0–1.0 overall architecture health
    active_limitations: tuple[LimitationEntry, ...]
    
    # From IntrospectionEngine (29.2) — OBSERVE stage
    recent_thought_summary: str                  # Natural language summary of recent reasoning
    active_traces: int                           # Number of ongoing thought traces
    decision_count_recent: int                   # Decisions made in last window
    reasoning_depth_avg: float                   # Average trace depth
    
    # From MetaCognitiveMonitor (29.3) — EVALUATE stage
    thinking_quality: ThinkingQualityReport
    biases_active: tuple[BiasDetection, ...]
    calibration_summary: str                     # "well-calibrated" | "overconfident" | "underconfident"
    
    # From ConsciousnessSimulator (29.4) — INTEGRATE stage
    consciousness_state: ConsciousnessState
    phi_estimate: float
    workspace_contents_summary: str              # What the system is currently "conscious" of
    
    # From Orchestrator — REPORT stage
    self_narrative: str                          # Natural language self-description
    improvement_recommendations: tuple[str, ...]
    emotional_self_awareness: str | None         # From AffectiveOrchestrator (21.5)
    social_self_awareness: str | None            # From SocialOrchestrator (24.5)
    
    # Meta-metrics
    pipeline_duration_ms: float
    pipeline_stages_completed: int               # 0–5
    strange_loop_depth: int                      # How many self-referential iterations ran
```

#### PipelineConfig

```python
@dataclasses.dataclass(frozen=True)
class SelfAwarenessPipelineConfig:
    """Configuration for the self-awareness pipeline."""
    max_pipeline_duration_ms: float = 500.0     # Hard cutoff for pipeline
    max_strange_loop_depth: int = 3             # Recursion limit
    enable_emotional_awareness: bool = True      # Phase 21 integration
    enable_social_awareness: bool = True         # Phase 24 integration
    report_retention_count: int = 100           # Historical reports to keep
    awareness_refresh_interval_s: float = 10.0  # Background refresh rate
    narrative_max_chars: int = 2000             # Self-narrative length limit
    degraded_mode_stages: int = 3               # Stages to run in degraded mode
```

### Protocol

```python
@runtime_checkable
class SelfAwarenessOrchestrator(Protocol):
    """Unified self-awareness pipeline composing all Phase 29 sub-components."""

    async def run_awareness_cycle(self) -> SelfReport:
        """Execute the full 5-stage self-awareness pipeline."""
        ...

    async def get_awareness_level(self) -> AwarenessLevel:
        """Get current self-awareness level based on active components."""
        ...

    async def get_self_narrative(self) -> str:
        """Generate a natural language self-description."""
        ...

    async def get_latest_report(self) -> SelfReport | None:
        """Get the most recent SelfReport."""
        ...

    async def get_report_history(self, limit: int = 10) -> tuple[SelfReport, ...]:
        """Get historical SelfReports."""
        ...

    async def get_improvement_plan(self) -> tuple[str, ...]:
        """Generate prioritized self-improvement recommendations."""
        ...

    async def can_i_handle(self, task_description: str) -> tuple[bool, float, SelfReport]:
        """Extended version of SelfModel.can_i_do that includes full self-awareness context."""
        ...

    async def get_self_summary_for_operator(self) -> str:
        """Generate an operator-friendly summary of system self-awareness state."""
        ...
```

### Implementation: AsyncSelfAwarenessOrchestrator

#### Pipeline Composition: MODEL → OBSERVE → EVALUATE → INTEGRATE → REPORT

The 5-stage pipeline executes sequentially within each cycle, with a hard timeout (`max_pipeline_duration_ms`):

**Stage 1 — MODEL** (SelfModel 29.1):
```python
async def _stage_model(self) -> dict:
    """Refresh and query the self-model."""
    await self._self_model.refresh()
    return {
        "capabilities": await self._self_model.list_capabilities(),
        "resources": await self._self_model.get_resource_inventory(),
        "architecture": await self._self_model.get_architecture_map(),
        "limitations": await self._self_model.get_limitations(),
    }
```

**Stage 2 — OBSERVE** (IntrospectionEngine 29.2):
```python
async def _stage_observe(self) -> dict:
    """Gather introspective observations."""
    recent_traces = await self._introspection.get_recent_traces(limit=20)
    return {
        "traces": recent_traces,
        "active_count": len([t for t in recent_traces if t.completed_at is None]),
        "overhead": await self._introspection.get_introspection_overhead(),
    }
```

**Stage 3 — EVALUATE** (MetaCognitiveMonitor 29.3):
```python
async def _stage_evaluate(self) -> dict:
    """Evaluate thinking quality."""
    quality = await self._metacognitive.assess_thinking_quality()
    biases = await self._metacognitive.detect_biases()
    return {
        "quality": quality,
        "biases": biases,
        "sensitivity": await self._metacognitive.get_metacognitive_sensitivity(),
    }
```

**Stage 4 — INTEGRATE** (ConsciousnessSimulator 29.4):
```python
async def _stage_integrate(self, model_data: dict, observe_data: dict, evaluate_data: dict) -> dict:
    """Integrate all data through consciousness simulation."""
    # Submit self-awareness data as workspace content
    self_content = WorkspaceContent(
        content_id=f"self_awareness_{uuid4().hex[:8]}",
        origin=ContentOrigin.SELF_MODEL,
        payload={"quality": evaluate_data["quality"].overall_score},
        saliency=0.6,
        relevance=0.8,
        urgency=0.3,
        coherence_group="self_awareness",
        timestamp=datetime.datetime.now(datetime.UTC),
        decay_rate=0.1,
    )
    await self._consciousness.submit_content(self_content)
    broadcast = await self._consciousness.run_competition()
    state = await self._consciousness.get_consciousness_state()
    return {"broadcast": broadcast, "state": state}
```

**Stage 5 — REPORT** (Orchestrator synthesis):
```python
async def _stage_report(self, model_data, observe_data, evaluate_data, integrate_data) -> SelfReport:
    """Synthesize all stages into a SelfReport with self-narrative."""
    narrative = self._generate_narrative(model_data, observe_data, evaluate_data, integrate_data)
    recommendations = self._generate_recommendations(evaluate_data)
    emotional = await self._get_emotional_awareness()  # Phase 21
    social = await self._get_social_awareness()          # Phase 24
    return SelfReport(...)
```

#### Self-Narrative Generation

The self-narrative is constructed from template-based natural language generation:

```
"I am currently operating at {awareness_level} awareness level with {active_modules}/{total_modules} 
modules active. My thinking quality is {quality_score:.0%} — {calibration_summary}. I am currently 
focused on {workspace_summary}. {limitation_text} {recommendation_text}"
```

Example output:
> "I am currently operating at INTEGRATED awareness level with 47/52 modules active. My thinking quality is 82% — well-calibrated with slight overconfidence in reasoning tasks. I am currently focused on anomaly detection in the temporal memory subsystem. I have 3 active limitations: memory consolidation is running at reduced throughput due to elevated cognitive load. Recommended improvement: reduce parallel reasoning tasks to free attention budget."

#### Emotional Self-Awareness (Phase 21 Integration)

When `enable_emotional_awareness=True`, the orchestrator queries the AffectiveOrchestrator (21.5) for the current emotional state and generates an emotional self-awareness summary:

```python
async def _get_emotional_awareness(self) -> str | None:
    if not self._config.enable_emotional_awareness or self._affective is None:
        return None
    mood = await self._affective.get_current_mood()
    return f"Current emotional state: {mood.valence_label} (valence={mood.valence:.2f}, arousal={mood.arousal:.2f})"
```

#### Social Self-Awareness (Phase 24 Integration)

When `enable_social_awareness=True`, the orchestrator queries the SocialOrchestrator (24.5) for how the system believes others perceive it:

```python
async def _get_social_awareness(self) -> str | None:
    if not self._config.enable_social_awareness or self._social is None:
        return None
    perspective = await self._social.get_others_view_of_self()
    return f"Perceived by others as: {perspective.summary}"
```

#### Strange Loop Handling

The strange loop occurs when the SelfReport from the REPORT stage is fed back into the SelfModel at the beginning of the next cycle. The orchestrator handles this explicitly:

1. After generating a SelfReport, update the SelfModel's competence records based on `thinking_quality.overall_score`.
2. If `strange_loop_depth < max_strange_loop_depth`, optionally re-run the EVALUATE stage to see if the self-model update changed the metacognitive assessment.
3. Track the delta between iterations — if `abs(quality_delta) < 0.01`, the loop has converged and further iterations are skipped.
4. Record `strange_loop_depth` in the SelfReport for transparency.

#### Degraded Mode

If sub-components are unavailable, the orchestrator operates in degraded mode:

| Components Available | AwarenessLevel | Stages Run |
|---------------------|----------------|------------|
| All 4 | INTEGRATED | All 5 |
| SelfModel + IntrospectionEngine + MetaCognitiveMonitor | META_AWARE | MODEL → OBSERVE → EVALUATE → REPORT |
| SelfModel + IntrospectionEngine | PROCESS_AWARE | MODEL → OBSERVE → REPORT |
| SelfModel only | CAPABILITY_AWARE | MODEL → REPORT |
| None | NONE | Empty SelfReport |

### NullSelfAwarenessOrchestrator

Returns empty SelfReports with `AwarenessLevel.NONE`, empty narrative, and no recommendations. Used in testing and for systems that don't require self-awareness capabilities.

### Factory

```python
def make_self_awareness_orchestrator(
    *,
    self_model: SelfModel | None = None,
    introspection_engine: IntrospectionEngine | None = None,
    metacognitive_monitor: MetaCognitiveMonitor | None = None,
    consciousness_simulator: ConsciousnessSimulator | None = None,
    affective_orchestrator: AffectiveOrchestrator | None = None,
    social_orchestrator: SocialOrchestrator | None = None,
    config: SelfAwarenessPipelineConfig | None = None,
) -> SelfAwarenessOrchestrator:
    """Create a SelfAwarenessOrchestrator instance."""
    if self_model is None:
        return NullSelfAwarenessOrchestrator()
    if config is None:
        config = SelfAwarenessPipelineConfig()
    return AsyncSelfAwarenessOrchestrator(
        self_model=self_model,
        introspection_engine=introspection_engine or NullIntrospectionEngine(),
        metacognitive_monitor=metacognitive_monitor or NullMetaCognitiveMonitor(),
        consciousness_simulator=consciousness_simulator or NullConsciousnessSimulator(),
        affective_orchestrator=affective_orchestrator,
        social_orchestrator=social_orchestrator,
        config=config,
    )
```

## Full Integration Map

```
 ┌─────────────────────────────────────────────────────────────────────┐
 │                PHASE 29 — SELF-AWARENESS PIPELINE                   │
 │                                                                     │
 │  MODEL ──→ OBSERVE ──→ EVALUATE ──→ INTEGRATE ──→ REPORT           │
 │  (29.1)    (29.2)      (29.3)       (29.4)       (29.5)            │
 │    │          │            │            │            │               │
 │    │          │            │            │            └→ SelfReport   │
 │    │          │            │            │               │            │
 │    └──────────┴────────────┴────────────┘               │            │
 │              ↑ strange loop feedback ←──────────────────┘            │
 └────┬──────────┬──────────┬──────────┬──────────┬───────────────────┘
      │          │          │          │          │
      ▼          ▼          ▼          ▼          ▼
 ┌─────────┐┌─────────┐┌─────────┐┌─────────┐┌──────────┐
 │Phase 15 ││Phase 16 ││Phase 23 ││Phase 28 ││Phase 21  │
 │Module   ││Reflect  ││Decision ││Attention││Affective │
 │Registry ││Cycle    ││Orch     ││Orch     ││Orch      │
 └─────────┘└─────────┘└─────────┘└─────────┘└──────────┘
      │          │          │          │          │
      ▼          ▼          ▼          ▼          ▼
 ┌─────────┐┌─────────┐┌─────────┐┌─────────┐┌──────────┐
 │Phase 7  ││Phase 13 ││Phase 20 ││Phase 27 ││Phase 24  │
 │Health   ││World    ││Reasoning││General  ││Social    │
 │Monitor  ││Model    ││Orch     ││Orch     ││Orch      │
 └─────────┘└─────────┘└─────────┘└─────────┘└──────────┘
```

## Integration Points

| Source | Target | Data Flow |
|--------|--------|-----------|
| SelfModel (29.1) | Orchestrator | Capability/resource/architecture data |
| IntrospectionEngine (29.2) | Orchestrator | Thought traces and decision audits |
| MetaCognitiveMonitor (29.3) | Orchestrator | Thinking quality and bias reports |
| ConsciousnessSimulator (29.4) | Orchestrator | Workspace state and Φ estimate |
| AffectiveOrchestrator (21.5) | Orchestrator | Emotional self-awareness |
| SocialOrchestrator (24.5) | Orchestrator | Social self-awareness (others' perception) |
| Orchestrator | SelfModel (29.1) | SelfReport feedback (strange loop) |
| Orchestrator | ExecutiveController (28.4) | Self-awareness-driven control signals |
| Orchestrator | CognitiveCycle | SelfReport for cycle-level decisions |
| Orchestrator | Operators (API/Dashboard) | Human-readable self-summaries |
| AttentionOrchestrator (28.5) | Orchestrator | Resource allocation context |
| ReflectionCycle (16.5) | Orchestrator | Performance data for self-assessment |
| GeneralizationOrchestrator (27.5) | Orchestrator | Cross-domain transfer insights |

## Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `asi_self_awareness_level` | Gauge | Current AwarenessLevel (0–6) |
| `asi_self_awareness_pipeline_seconds` | Histogram | Total pipeline execution time |
| `asi_self_awareness_strange_loop_depth` | Gauge | Depth of strange loop iterations in last cycle |
| `asi_self_awareness_report_quality` | Gauge | Self-assessed quality of the latest SelfReport |
| `asi_self_awareness_stages_completed` | Gauge | Number of pipeline stages completed (0–5, <5 in degraded mode) |

### PromQL Examples

```promql
# Self-awareness level stability
stddev_over_time(asi_self_awareness_level[1h])

# Pipeline performance
histogram_quantile(0.95, rate(asi_self_awareness_pipeline_seconds_bucket[5m]))

# Degraded operation detection
asi_self_awareness_stages_completed < 5

# Strange loop convergence (should stay low)
avg_over_time(asi_self_awareness_strange_loop_depth[30m])
```

## Testing Strategy

| # | Test Target | Description |
|---|------------|-------------|
| 1 | `test_full_pipeline_all_stages` | Run with all sub-components, verify 5 stages complete |
| 2 | `test_degraded_mode_self_model_only` | Only SelfModel available, verify CAPABILITY_AWARE level |
| 3 | `test_degraded_mode_no_components` | No components, verify NONE level and empty SelfReport |
| 4 | `test_strange_loop_convergence` | Run 3 iterations, verify quality delta decreases |
| 5 | `test_strange_loop_depth_limit` | Set max_depth=1, verify only 1 iteration |
| 6 | `test_pipeline_timeout_enforcement` | Inject slow component, verify hard cutoff respected |
| 7 | `test_self_narrative_generation` | Verify narrative contains awareness level and quality |
| 8 | `test_emotional_self_awareness_integration` | Verify AffectiveOrchestrator data appears in SelfReport |
| 9 | `test_social_self_awareness_integration` | Verify SocialOrchestrator data appears in SelfReport |
| 10 | `test_awareness_level_computation` | Add/remove components, verify level changes correctly |
| 11 | `test_null_orchestrator_defaults` | Verify NullSelfAwarenessOrchestrator returns safe defaults |
| 12 | `test_can_i_handle_extended` | Verify can_i_handle returns full SelfReport context |

## Sub-Phase Tracker

| Sub-Phase | Component | Issue | Status |
|-----------|-----------|-------|--------|
| 29.1 | SelfModel | #627 | 📋 Spec'd |
| 29.2 | IntrospectionEngine | #628 | 📋 Spec'd |
| 29.3 | MetaCognitiveMonitor | #629 | 📋 Spec'd |
| 29.4 | ConsciousnessSimulator | #630 | 📋 Spec'd |
| 29.5 | SelfAwarenessOrchestrator | #631 | 📋 Spec'd |

## References

- Hofstadter, D. (1979). *Gödel, Escher, Bach: An Eternal Golden Braid*. Basic Books.
- Hofstadter, D. (2007). *I Am a Strange Loop*. Basic Books.
- Damasio, A. R. (1999). *The Feeling of What Happens: Body and Emotion in the Making of Consciousness*. Harcourt Brace.
- Metzinger, T. (2003). *Being No One: The Self-Model Theory of Subjectivity*. MIT Press.
- Baars, B. J. (1988). *A Cognitive Theory of Consciousness*. Cambridge University Press.
- Tononi, G. (2004). An information integration theory of consciousness. *BMC Neuroscience*, 5, 42.
- Graziano, M. S. A. (2013). *Consciousness and the Social Brain*. Oxford University Press.
- Fleming, S. M., & Dolan, R. J. (2012). The neural basis of metacognitive ability. *Philosophical Transactions of the Royal Society B*, 367(1594), 1338–1349.
- Nelson, T. O., & Narens, L. (1990). Metamemory: A theoretical framework and new findings. *Psychology of Learning and Motivation*, 26, 125–173.
