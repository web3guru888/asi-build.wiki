# Phase 29.1 — SelfModel: Internal Representation of System Capabilities & Architecture

> *"Know thyself." — Delphic maxim, inscribed at the Temple of Apollo at Delphi*

## Overview

The **SelfModel** provides a dynamic internal representation of the system's own capabilities, architecture, resources, and limitations. Drawing on Metzinger's (2003) Self-Model Theory of Subjectivity, it maintains a constantly-updated phenomenal self-model that enables the system to reason about what it can and cannot do, where its resources currently stand, and how its internal architecture is configured. This is the foundational sub-phase of Phase 29's Self-Awareness & Introspective Self-Modeling pipeline — without an accurate self-model, introspection (29.2), metacognitive monitoring (29.3), and consciousness simulation (29.4) lack a grounding representation to operate upon.

The SelfModel answers the questions: *What am I? What can I do? What are my current resources? Where do I perform well vs. poorly? What are my known limitations?* These answers are not static declarations but continuously updated assessments derived from runtime telemetry, performance history, and architectural introspection.

## Theoretical Foundations

### Metzinger's Self-Model Theory of Subjectivity (2003)

Thomas Metzinger proposed that consciousness fundamentally involves a **transparent self-model** — a representation of the system by the system that is not recognized as a model. The self-model becomes the "phenomenal self" precisely because the modeling process itself is transparent to the subject. Our computational SelfModel implements this by maintaining an internal representation that other components query to understand the system's current state, without those components needing to understand how the model was constructed.

Key principles from Metzinger we implement:
- **Autoepistemic closure**: The self-model does not represent the process that generates it — it presents results, not mechanisms.
- **Perspectivalness**: The self-model is always from a particular perspective — the system's own resource and capability vantage point.
- **Temporal self-extension**: The self-model includes not just current state but historical trends and projected futures.
- **Transparency**: Consumers of the self-model interact with "what I am" rather than "what my model of myself says."

### Neisser's Five Kinds of Self-Knowledge (1988)

Ulric Neisser identified five distinct forms of self-knowledge, each based on different information sources:

| Kind | Information Source | SelfModel Coverage |
|------|-------------------|-------------------|
| **Ecological self** | Perception of environment | Resource awareness, system load |
| **Interpersonal self** | Social interaction | Agent mesh role awareness |
| **Extended self** | Memory | Competence history, trend analysis |
| **Private self** | Internal states | Limitation catalog, error patterns |
| **Conceptual self** | Abstract reasoning | Capability profiles, architecture map |

The SelfModel primarily captures **ecological** (resource awareness and environmental situating), **extended** (historical competence tracking), **private** (limitation and error pattern detection), and **conceptual** (capability profiles and architecture mapping) self-knowledge. Interpersonal self-knowledge is handled in conjunction with the SocialOrchestrator (Phase 24.5).

### Hofstadter's Strange Loops (1979)

Douglas Hofstadter's concept of strange loops — self-referential systems where moving through hierarchical levels eventually returns to the starting point — directly informs the SelfModel's design. The SelfModel must model itself as part of the system it models, creating a productive self-reference. We handle this by treating the SelfModel's own resource consumption and capability as first-class entries in the model, with explicit recursion guards to prevent infinite self-modeling depth.

### Additional Theoretical Influences

- **Kihlstrom & Cantor (1984)** — Mental representation of the self as a concept with prototypical features
- **Markus (1977)** — Self-schemas as cognitive generalizations about the self that organize and guide information processing
- **Conway & Pleydell-Pearce (2000)** — Self-Memory System linking autobiographical memory to current goals and self-images

## Architecture

### Domain Model

The SelfModel organizes self-knowledge into five primary domains, each capturing a distinct aspect of system self-awareness:

```python
class SelfModelDomain(enum.Enum):
    """Primary domains of self-knowledge."""
    ARCHITECTURE = "architecture"    # Module topology & connections
    CAPABILITY = "capability"        # What the system can do
    RESOURCE = "resource"            # CPU, memory, attention budgets
    COMPETENCE = "competence"        # How well it performs tasks
    LIMITATION = "limitation"        # Known constraints & weaknesses
```

### Data Structures

#### CapabilityProfile

```python
@dataclasses.dataclass(frozen=True)
class CapabilityProfile:
    """Describes a single capability the system possesses."""
    capability_id: str                        # Unique identifier
    name: str                                 # Human-readable name
    domain: SelfModelDomain                   # Always CAPABILITY
    description: str                          # What this capability does
    input_types: frozenset[str]               # Accepted input categories
    output_types: frozenset[str]              # Produced output categories
    confidence: float                         # 0.0–1.0 self-assessed confidence
    latency_p50_ms: float                     # Median execution latency
    latency_p99_ms: float                     # 99th percentile latency
    success_rate: float                       # Historical success fraction
    dependencies: frozenset[str]              # Required upstream module IDs
    last_exercised: datetime.datetime | None  # Last time capability was used
    degradation_modes: tuple[str, ...]        # Known degradation scenarios
```

#### ResourceInventory

```python
@dataclasses.dataclass(frozen=True)
class ResourceInventory:
    """Current resource state snapshot."""
    timestamp: datetime.datetime
    cpu_available: float              # 0.0–1.0 fraction available
    memory_available_bytes: int       # Bytes of free memory
    attention_budget_remaining: float # 0.0–1.0 from AttentionOrchestrator 28.5
    working_memory_slots_free: int    # Free slots from WorkingMemoryGate 28.2
    cognitive_load_current: float     # 0.0–1.0 from CognitiveLoadBalancer 28.3
    active_module_count: int          # Currently executing modules
    pending_task_count: int           # Queued but not started tasks
    network_latency_ms: float         # Average inter-module latency
```

#### ArchitectureNode & ArchitectureMap

```python
@dataclasses.dataclass(frozen=True)
class ArchitectureNode:
    """A single node in the system's architecture graph."""
    module_id: str                     # Unique module identifier
    module_type: str                   # Class/protocol name
    phase: str                         # Phase that introduced this module
    status: str                        # "active" | "degraded" | "offline" | "unknown"
    health_score: float                # 0.0–1.0 composite health
    connections_out: frozenset[str]    # Module IDs this node feeds into
    connections_in: frozenset[str]     # Module IDs that feed into this node
    capabilities_provided: frozenset[str]  # Capability IDs this module supports
    resource_consumption: float        # 0.0–1.0 fraction of total budget

@dataclasses.dataclass(frozen=True)
class ArchitectureMap:
    """Complete architecture graph at a point in time."""
    timestamp: datetime.datetime
    nodes: tuple[ArchitectureNode, ...]
    total_modules: int
    active_modules: int
    degraded_modules: int
    offline_modules: int
    connectivity_density: float        # edges / (nodes × (nodes-1))
    critical_path_length: int          # Longest dependency chain
    single_points_of_failure: frozenset[str]  # Modules with no redundancy
```

#### CompetenceRecord & LimitationEntry

```python
@dataclasses.dataclass(frozen=True)
class CompetenceRecord:
    """Historical competence assessment for a domain."""
    domain_id: str
    task_type: str
    sample_count: int
    success_rate: float
    average_quality: float            # 0.0–1.0 output quality score
    trend: float                      # Positive = improving, negative = degrading
    last_assessed: datetime.datetime
    confidence_interval: tuple[float, float]  # 95% CI bounds

@dataclasses.dataclass(frozen=True)
class LimitationEntry:
    """A known limitation or constraint."""
    limitation_id: str
    category: str                     # "resource" | "algorithmic" | "knowledge" | "temporal"
    description: str
    severity: float                   # 0.0–1.0, higher = more severe
    mitigations: tuple[str, ...]      # Known workarounds
    discovered_at: datetime.datetime
    last_observed: datetime.datetime
    occurrence_count: int
```

### Protocol

```python
@runtime_checkable
class SelfModel(Protocol):
    """Dynamic internal representation of system capabilities & architecture."""

    async def get_capability(self, capability_id: str) -> CapabilityProfile | None:
        """Retrieve a specific capability profile by ID."""
        ...

    async def list_capabilities(self, domain: SelfModelDomain | None = None) -> tuple[CapabilityProfile, ...]:
        """List all known capabilities, optionally filtered by domain."""
        ...

    async def get_resource_inventory(self) -> ResourceInventory:
        """Get current resource state snapshot."""
        ...

    async def get_architecture_map(self) -> ArchitectureMap:
        """Get current architecture graph."""
        ...

    async def assess_competence(self, task_type: str) -> CompetenceRecord:
        """Assess current competence for a given task type."""
        ...

    async def get_limitations(self, category: str | None = None) -> tuple[LimitationEntry, ...]:
        """List known limitations, optionally filtered by category."""
        ...

    async def can_i_do(self, task_description: str, required_confidence: float = 0.7) -> tuple[bool, float, str]:
        """High-level query: Can I accomplish this task? Returns (feasible, confidence, explanation)."""
        ...

    async def refresh(self) -> None:
        """Force a full refresh of all self-model components."""
        ...

    async def get_self_summary(self) -> dict[str, Any]:
        """Return a structured summary of the current self-model state."""
        ...
```

### Implementation: DynamicSelfModel

The primary implementation maintains a continuously-updated self-representation through the following mechanisms:

#### Auto-Refresh Architecture

The DynamicSelfModel runs a background refresh loop at configurable intervals (default: 5 seconds). Each refresh cycle updates one domain in round-robin order, ensuring all domains are refreshed within 5 × interval seconds. A full refresh can be forced via the `refresh()` method.

```
Refresh Order: RESOURCE → ARCHITECTURE → CAPABILITY → COMPETENCE → LIMITATION
              ↑_______________________________________________________________↓
```

#### Capability Assessment Algorithm

The `can_i_do()` method implements a multi-factor feasibility assessment:

1. **Semantic matching**: Compare task description against capability `description` fields using TF-IDF cosine similarity to identify relevant capabilities.
2. **Dependency check**: Verify all `dependencies` for matched capabilities are currently active in the ArchitectureMap.
3. **Resource feasibility**: Check ResourceInventory against estimated resource requirements (latency × active_module_count).
4. **Competence lookup**: Retrieve CompetenceRecord for the relevant `task_type`.
5. **Limitation screening**: Check for `severity > 0.8` limitations in relevant categories.
6. **Composite score**: `score = 0.3 × match_similarity + 0.25 × dependency_health + 0.2 × resource_feasibility + 0.15 × competence + 0.1 × (1.0 - max_limitation_severity)`

#### Resource Monitoring

The resource monitoring subsystem integrates with multiple upstream components:

| Resource | Source | Update Frequency |
|----------|--------|-----------------|
| CPU available | `psutil.cpu_percent()` | Every refresh |
| Memory available | `psutil.virtual_memory()` | Every refresh |
| Attention budget | AttentionOrchestrator (28.5) | Every cognitive cycle |
| Working memory slots | WorkingMemoryGate (28.2) | Every cognitive cycle |
| Cognitive load | CognitiveLoadBalancer (28.3) | Every cognitive cycle |
| Module count | HealthMonitoring system | Every refresh |
| Pending tasks | MeshTaskQueue (Phase 8) | Every refresh |

#### Architecture Graph Construction

The architecture map is built by traversing the module registry (ModuleRegistry Phase 15.1) and constructing an adjacency graph. Single points of failure are identified via articulation point detection (Tarjan's algorithm, O(V+E)). Critical path length is computed via longest-path BFS on the DAG of module dependencies.

#### Limitation Detection

Limitations are discovered through three mechanisms:
1. **Explicit registration**: Modules self-report known limitations at initialization.
2. **Pattern detection**: Repeated failures (>3 in sliding window of 100 attempts) in a specific domain trigger automatic limitation entry creation.
3. **Resource exhaustion**: When any resource drops below 10% threshold for >30 seconds, a resource limitation is created.

Limitations have a TTL of 3600 seconds — if not re-observed within that window, they are marked stale and eventually pruned.

### NullSelfModel

The `NullSelfModel` returns empty tuples for list operations, default-value ResourceInventory for resource queries, and `(True, 1.0, "null model: always feasible")` for `can_i_do()`. It is used in testing and as a fallback when the full self-model is unavailable.

### Factory

```python
def make_self_model(
    *,
    module_registry: ModuleRegistry | None = None,
    reflection_cycle: ReflectionCycle | None = None,
    attention_orchestrator: AttentionOrchestrator | None = None,
    refresh_interval_s: float = 5.0,
) -> SelfModel:
    """Create a SelfModel instance. Falls back to NullSelfModel if no dependencies provided."""
    if module_registry is None:
        return NullSelfModel()
    return DynamicSelfModel(
        module_registry=module_registry,
        reflection_cycle=reflection_cycle,
        attention_orchestrator=attention_orchestrator,
        refresh_interval_s=refresh_interval_s,
    )
```

## Integration Points

| Source | Target | Data Flow |
|--------|--------|-----------|
| ModuleRegistry (Phase 15.1) | SelfModel | Module topology for architecture map |
| HealthMonitoring (Phase 7) | SelfModel | Module health scores |
| ReflectionCycle (Phase 16.5) | SelfModel | Performance data → competence updates |
| AttentionOrchestrator (28.5) | SelfModel | Attention budget remaining |
| WorkingMemoryGate (28.2) | SelfModel | Free slot count |
| CognitiveLoadBalancer (28.3) | SelfModel | Current cognitive load |
| MeshTaskQueue (Phase 8) | SelfModel | Pending task count |
| WorldModel (Phase 13.1) | SelfModel | External world context for self-situating |
| IntrospectionEngine (29.2) | SelfModel | Internal process observations → limitation updates |
| MetaCognitiveMonitor (29.3) | SelfModel | Thinking quality → competence refinement |
| SelfAwarenessOrchestrator (29.5) | SelfModel | Orchestration queries, pipeline coordination |

## Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `asi_self_model_refresh_seconds` | Histogram | Time to complete a single domain refresh cycle |
| `asi_self_model_capabilities_total` | Gauge | Total number of registered capabilities |
| `asi_self_model_resource_utilization` | Gauge | Per-resource utilization (labels: resource_type) |
| `asi_self_model_limitations_active` | Gauge | Number of currently active limitations |
| `asi_self_model_can_i_do_confidence` | Histogram | Distribution of `can_i_do()` confidence scores |

### PromQL Examples

```promql
# Average refresh latency over 5 minutes
rate(asi_self_model_refresh_seconds_sum[5m]) / rate(asi_self_model_refresh_seconds_count[5m])

# Capability drift: change in active capabilities
delta(asi_self_model_capabilities_total[1h])

# Resource pressure: fraction of resources above 80% utilization
count(asi_self_model_resource_utilization > 0.8) / count(asi_self_model_resource_utilization)
```

## Testing Strategy

| # | Test Target | Description |
|---|------------|-------------|
| 1 | `test_capability_profile_roundtrip` | Register a capability, retrieve it, verify all fields match |
| 2 | `test_resource_inventory_snapshot` | Verify ResourceInventory reflects current system state |
| 3 | `test_architecture_map_topology` | Verify adjacency graph matches module registry connections |
| 4 | `test_single_point_of_failure_detection` | Inject a module with no redundancy, verify SPOF identification |
| 5 | `test_competence_assessment_trend` | Feed improving performance data, verify positive trend |
| 6 | `test_limitation_auto_detection` | Trigger repeated failures, verify automatic limitation creation |
| 7 | `test_limitation_ttl_expiry` | Create limitation, advance clock past TTL, verify pruning |
| 8 | `test_can_i_do_high_confidence` | Query with well-matched capabilities and resources, verify feasible |
| 9 | `test_can_i_do_low_resources` | Query when resources exhausted, verify infeasible with explanation |
| 10 | `test_refresh_round_robin` | Verify each domain refreshed in order across 5 cycles |
| 11 | `test_null_self_model_defaults` | Verify NullSelfModel returns safe defaults for all methods |
| 12 | `test_self_model_recursion_guard` | Verify SelfModel modeling its own resource use doesn't recurse infinitely |

## Sub-Phase Tracker

| Sub-Phase | Component | Issue | Status |
|-----------|-----------|-------|--------|
| 29.1 | SelfModel | #627 | 📋 Spec'd |
| 29.2 | IntrospectionEngine | #628 | 📋 Spec'd |
| 29.3 | MetaCognitiveMonitor | #629 | 📋 Spec'd |
| 29.4 | ConsciousnessSimulator | #630 | 📋 Spec'd |
| 29.5 | SelfAwarenessOrchestrator | #631 | 📋 Spec'd |

## References

- Metzinger, T. (2003). *Being No One: The Self-Model Theory of Subjectivity*. MIT Press.
- Neisser, U. (1988). Five kinds of self-knowledge. *Philosophical Psychology*, 1(1), 35–59.
- Hofstadter, D. (1979). *Gödel, Escher, Bach: An Eternal Golden Braid*. Basic Books.
- Kihlstrom, J. F., & Cantor, N. (1984). Mental representations of the self. *Advances in Experimental Social Psychology*, 17, 1–47.
- Markus, H. (1977). Self-schemata and processing information about the self. *Journal of Personality and Social Psychology*, 35(2), 63–78.
- Conway, M. A., & Pleydell-Pearce, C. W. (2000). The construction of autobiographical memories in the self-memory system. *Psychological Review*, 107(2), 261–288.
