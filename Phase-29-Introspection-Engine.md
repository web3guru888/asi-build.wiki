# Phase 29.2 — IntrospectionEngine: Runtime Self-Observation & Decision Audit

> *"The unexamined life is not worth living." — Socrates, in Plato's Apology*

## Overview

The **IntrospectionEngine** provides runtime self-observation capabilities, capturing the system's internal reasoning processes as they unfold. It records **thought traces** — chains of reasoning steps with their justifications and outcomes — and maintains **decision audit trails** that explain why the system chose one course of action over alternatives. This sub-phase implements the monitoring level of Nelson & Narens' (1990) metacognition framework, providing the raw observational data that the MetaCognitiveMonitor (29.3) and ConsciousnessSimulator (29.4) consume.

Where the SelfModel (29.1) answers "What am I?", the IntrospectionEngine answers "What am I doing right now, and why?" It is the system's capacity for real-time self-observation — not yet evaluation (that's 29.3) or integration (that's 29.5), but pure observation and recording.

## Theoretical Foundations

### Nelson & Narens Metacognition Framework (1990)

Nelson and Narens proposed a two-level model of metacognition:

| Level | Function | IntrospectionEngine Role |
|-------|----------|--------------------------|
| **Object level** | Performs cognitive operations | The system's actual reasoning processes |
| **Meta level** | Monitors and controls object level | IntrospectionEngine captures this monitoring |

The meta-level receives information from the object level via **monitoring** and sends commands via **control**. The IntrospectionEngine focuses on the monitoring pathway — capturing what's happening at the object level without (yet) attempting to control it. Control is handled by the ExecutiveController (28.4) and MetaCognitiveMonitor (29.3).

Key monitoring judgments we capture:
- **Ease-of-learning judgments** (EOL): How difficult will this task be? (pre-task)
- **Judgments of learning** (JOL): How well did I learn this? (post-acquisition)
- **Feeling-of-knowing** (FOK): Can I retrieve this from memory? (pre-retrieval)
- **Confidence judgments**: How correct is this output? (post-retrieval)

### Ericsson & Simon's Think-Aloud Protocol (1993)

Ericsson and Simon established that verbal protocols — having subjects think aloud while performing tasks — provide valid data about cognitive processes when properly captured. Their three levels of verbalization inform our ThoughtTrace design:

1. **Level 1**: Direct vocalization of already-verbal information → Directly logged reasoning text
2. **Level 2**: Description of non-verbal representations → Encoding of tensor/numeric states into natural language
3. **Level 3**: Explanation of processes → Post-hoc justification generation (flagged as potentially confabulated)

The IntrospectionEngine primarily captures Level 1 and Level 2 data, with explicit markers when Level 3 explanations are generated.

### Nisbett & Wilson's Limits of Introspection (1977)

Nisbett and Wilson cautioned that people often cannot accurately report on their cognitive processes, instead confabulating plausible explanations. Our IntrospectionEngine addresses this by:

- Capturing actual intermediate states rather than post-hoc rationalizations
- Tagging any explanatory additions with a `confabulation_risk` score
- Maintaining a distinction between **observation** (what happened) and **explanation** (why we think it happened)

### Additional Theoretical Influences

- **Dennett (1991)** — Multiple drafts model: reasoning isn't a single stream but competing micro-narratives → ThoughtTrace captures branches, not just the winning path
- **Schooler (2002)** — Verbal overshadowing: introspection can interfere with non-verbal processes → configurable capture granularity to minimize overhead
- **Fox et al. (2011)** — Default mode network and self-referential processing → background introspection mode vs. active probing

## Architecture

### Data Structures

#### ThoughtTrace

```python
@dataclasses.dataclass(frozen=True)
class ThoughtStep:
    """A single step in a reasoning chain."""
    step_id: str                              # Unique step identifier
    timestamp: datetime.datetime               # When this step occurred
    module_id: str                             # Which module produced this step
    operation: str                             # Operation name/type
    input_summary: str                         # Summarized input (truncated for efficiency)
    output_summary: str                        # Summarized output
    duration_ms: float                         # How long this step took
    confidence: float                          # Module's self-reported confidence
    verbalization_level: int                   # 1, 2, or 3 per Ericsson & Simon
    confabulation_risk: float                  # 0.0–1.0, higher for Level 3
    alternatives_considered: tuple[str, ...]   # Other paths that were evaluated
    parent_step_id: str | None                 # For tree-structured reasoning

@dataclasses.dataclass(frozen=True)
class ThoughtTrace:
    """A complete chain or tree of reasoning steps."""
    trace_id: str
    task_id: str                               # Task that triggered this trace
    started_at: datetime.datetime
    completed_at: datetime.datetime | None
    steps: tuple[ThoughtStep, ...]
    outcome: str | None                        # Final result summary
    total_duration_ms: float
    max_depth: int                             # Deepest nesting in tree
    branch_count: int                          # Number of alternative branches explored
```

#### DecisionAuditTrail

```python
@dataclasses.dataclass(frozen=True)
class DecisionOption:
    """One option that was considered during a decision."""
    option_id: str
    description: str
    expected_utility: float                    # Predicted value of this option
    confidence: float                          # Confidence in the prediction
    risks: tuple[str, ...]                     # Identified risks
    resource_cost: float                       # Estimated resource consumption
    was_selected: bool                         # Whether this option was chosen

@dataclasses.dataclass(frozen=True)
class DecisionAuditTrail:
    """Complete record of a decision including alternatives and rationale."""
    decision_id: str
    task_id: str
    timestamp: datetime.datetime
    deciding_module: str                       # Module that made the decision
    options_considered: tuple[DecisionOption, ...]
    selected_option_id: str
    selection_rationale: str                   # Why this option was chosen
    selection_method: str                      # "utility_maximization" | "satisficing" | "heuristic" | "random"
    time_pressure: float                       # 0.0–1.0, how rushed the decision was
    information_completeness: float            # 0.0–1.0, how much info was available
    retrospective_rating: float | None         # Filled in later by MetaCognitiveMonitor
```

#### IntrospectionConfig

```python
@dataclasses.dataclass(frozen=True)
class IntrospectionConfig:
    """Configuration for introspection depth and overhead budget."""
    max_trace_depth: int = 50                  # Maximum ThoughtStep tree depth
    buffer_capacity: int = 10_000              # Circular buffer size
    capture_granularity: str = "normal"        # "minimal" | "normal" | "detailed"
    overhead_budget_fraction: float = 0.05     # Max 5% of cycle time for introspection
    enable_alternative_tracking: bool = True   # Track non-chosen paths
    enable_decision_audit: bool = True         # Record DecisionAuditTrails
    verbalization_max_chars: int = 500         # Truncation limit for summaries
```

### Protocol

```python
@runtime_checkable
class IntrospectionEngine(Protocol):
    """Runtime self-observation and decision audit facility."""

    async def begin_trace(self, task_id: str) -> str:
        """Start a new ThoughtTrace for a task. Returns trace_id."""
        ...

    async def record_step(
        self,
        trace_id: str,
        module_id: str,
        operation: str,
        input_summary: str,
        output_summary: str,
        duration_ms: float,
        confidence: float,
        *,
        parent_step_id: str | None = None,
        alternatives: tuple[str, ...] = (),
        verbalization_level: int = 1,
    ) -> str:
        """Record a reasoning step. Returns step_id."""
        ...

    async def complete_trace(self, trace_id: str, outcome: str) -> ThoughtTrace:
        """Finalize a ThoughtTrace and return the complete record."""
        ...

    async def record_decision(
        self,
        task_id: str,
        deciding_module: str,
        options: tuple[DecisionOption, ...],
        selected_option_id: str,
        rationale: str,
        method: str,
    ) -> DecisionAuditTrail:
        """Record a decision with full audit trail."""
        ...

    async def get_recent_traces(self, limit: int = 10) -> tuple[ThoughtTrace, ...]:
        """Retrieve the most recent ThoughtTraces from the circular buffer."""
        ...

    async def get_decision_trail(self, decision_id: str) -> DecisionAuditTrail | None:
        """Retrieve a specific decision audit trail."""
        ...

    async def search_traces(self, module_id: str | None = None, task_type: str | None = None) -> tuple[ThoughtTrace, ...]:
        """Search traces by module or task type."""
        ...

    async def get_introspection_overhead(self) -> float:
        """Return current introspection overhead as fraction of cycle time."""
        ...
```

### Implementation: StreamingIntrospectionEngine

The primary implementation uses a **lock-free circular buffer** design optimized for high-throughput, low-overhead self-observation.

#### Circular Buffer Rationale

A circular buffer (ring buffer) is chosen over an unbounded list or database for several critical reasons:

1. **Bounded memory**: Introspection must not consume unbounded resources — the buffer self-limits to `buffer_capacity` entries.
2. **O(1) insertion**: Appending to a circular buffer is constant time with no allocation after initialization.
3. **Cache locality**: Contiguous memory layout provides excellent CPU cache behavior for sequential reads.
4. **No GC pressure**: Pre-allocated slots avoid garbage collection pauses that could interfere with timing measurements.
5. **Natural recency bias**: Oldest entries are automatically overwritten, matching the psychological observation that recent introspective data is more valuable.

Implementation uses `collections.deque(maxlen=buffer_capacity)` for the ThoughtStep buffer and a separate `collections.deque(maxlen=1000)` for DecisionAuditTrails.

#### Overhead Control

The IntrospectionEngine monitors its own overhead via a sliding-window EMA:

```
overhead = introspection_time / total_cycle_time
```

If overhead exceeds `overhead_budget_fraction`:
1. First: Reduce `capture_granularity` from "detailed" → "normal" → "minimal"
2. Second: Disable `enable_alternative_tracking`
3. Third: Increase `verbalization_max_chars` truncation aggressiveness
4. Last resort: Skip introspection for the current cycle entirely

This ensures introspection never significantly degrades the system's primary cognitive performance — a key concern raised by Schooler (2002) regarding verbal overshadowing.

#### Tree-Structured Traces

ThoughtTraces support tree structure via `parent_step_id` references. The `record_step()` method maintains an in-memory index mapping `step_id → list[child_step_ids]` for efficient tree traversal. The `max_depth` and `branch_count` fields in ThoughtTrace are computed at `complete_trace()` time via a single DFS pass.

#### Decision Audit Recording

When a module makes a decision via the DecisionOrchestrator (Phase 23.5), the IntrospectionEngine intercepts the decision event and:

1. Records all options that were considered (including rejected ones)
2. Captures the selection rationale at verbalization Level 1 (actual computation) or Level 2 (encoded non-verbal)
3. Flags the `selection_method` based on the deciding module's strategy
4. Computes `information_completeness` from the ratio of available vs. ideal information sources
5. Leaves `retrospective_rating` as `None` for later filling by MetaCognitiveMonitor (29.3)

### NullIntrospectionEngine

Returns empty tuples for all queries, generates dummy trace_ids and step_ids, reports 0.0 overhead. Used in testing and when introspection is disabled for performance-critical deployments.

### Factory

```python
def make_introspection_engine(
    *,
    config: IntrospectionConfig | None = None,
    self_model: SelfModel | None = None,
) -> IntrospectionEngine:
    """Create an IntrospectionEngine instance."""
    if config is None:
        config = IntrospectionConfig()
    return StreamingIntrospectionEngine(config=config, self_model=self_model)
```

## Integration Points

| Source | Target | Data Flow |
|--------|--------|-----------|
| All cognitive modules | IntrospectionEngine | ThoughtStep recording during execution |
| DecisionOrchestrator (23.5) | IntrospectionEngine | Decision events → DecisionAuditTrail |
| ReflectionCycle (16.5) | IntrospectionEngine | Performance reflection triggers trace queries |
| SelfModel (29.1) | IntrospectionEngine | Current capabilities context for trace annotation |
| MetaCognitiveMonitor (29.3) | IntrospectionEngine | Queries traces for metacognitive evaluation |
| ConsciousnessSimulator (29.4) | IntrospectionEngine | Thought traces feed workspace content |
| SelfAwarenessOrchestrator (29.5) | IntrospectionEngine | Pipeline coordination, report generation |

## Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `asi_introspection_steps_total` | Counter | Total ThoughtSteps recorded across all traces |
| `asi_introspection_traces_active` | Gauge | Number of currently open (incomplete) traces |
| `asi_introspection_overhead_ratio` | Gauge | Current introspection overhead as fraction of cycle time |
| `asi_introspection_decisions_recorded` | Counter | Total DecisionAuditTrails created |
| `asi_introspection_buffer_utilization` | Gauge | Fraction of circular buffer currently filled |

### PromQL Examples

```promql
# Introspection overhead trend over 10 minutes
avg_over_time(asi_introspection_overhead_ratio[10m])

# Decision recording rate
rate(asi_introspection_decisions_recorded[5m])

# Average steps per trace (approximation)
rate(asi_introspection_steps_total[5m]) / rate(asi_introspection_decisions_recorded[5m])
```

## Testing Strategy

| # | Test Target | Description |
|---|------------|-------------|
| 1 | `test_begin_complete_trace_lifecycle` | Start trace, add steps, complete, verify all fields |
| 2 | `test_tree_structured_trace` | Record steps with parent_step_id, verify max_depth and branch_count |
| 3 | `test_circular_buffer_overflow` | Fill buffer beyond capacity, verify oldest entries evicted |
| 4 | `test_decision_audit_trail_complete` | Record decision with multiple options, verify selected/rejected |
| 5 | `test_overhead_budget_enforcement` | Simulate high overhead, verify granularity auto-reduction |
| 6 | `test_verbalization_level_tagging` | Record steps at levels 1/2/3, verify confabulation_risk |
| 7 | `test_search_traces_by_module` | Record traces from multiple modules, filter by module_id |
| 8 | `test_concurrent_trace_recording` | Multiple async traces simultaneously, verify no cross-contamination |
| 9 | `test_overhead_measurement_accuracy` | Verify overhead calculation matches actual time spent |
| 10 | `test_null_introspection_engine_defaults` | Verify NullIntrospectionEngine returns safe defaults |
| 11 | `test_decision_retrospective_rating` | Verify retrospective_rating field can be updated post-hoc |
| 12 | `test_trace_truncation_at_max_depth` | Exceed max_trace_depth, verify graceful depth limiting |

## Sub-Phase Tracker

| Sub-Phase | Component | Issue | Status |
|-----------|-----------|-------|--------|
| 29.1 | SelfModel | #627 | 📋 Spec'd |
| 29.2 | IntrospectionEngine | #628 | 📋 Spec'd |
| 29.3 | MetaCognitiveMonitor | #629 | 📋 Spec'd |
| 29.4 | ConsciousnessSimulator | #630 | 📋 Spec'd |
| 29.5 | SelfAwarenessOrchestrator | #631 | 📋 Spec'd |

## References

- Nelson, T. O., & Narens, L. (1990). Metamemory: A theoretical framework and new findings. *Psychology of Learning and Motivation*, 26, 125–173.
- Ericsson, K. A., & Simon, H. A. (1993). *Protocol Analysis: Verbal Reports as Data* (Rev. ed.). MIT Press.
- Nisbett, R. E., & Wilson, T. D. (1977). Telling more than we can know: Verbal reports on mental processes. *Psychological Review*, 84(3), 231–259.
- Dennett, D. C. (1991). *Consciousness Explained*. Little, Brown and Company.
- Schooler, J. W. (2002). Re-representing consciousness: Dissociations between experience and meta-consciousness. *Trends in Cognitive Sciences*, 6(8), 339–344.
- Fox, K. C. R., Spreng, R. N., Ellamil, M., Andrews-Hanna, J. R., & Christoff, K. (2015). The wandering brain: Meta-analysis of functional neuroimaging studies of mind-wandering. *NeuroImage*, 111, 611–621.
