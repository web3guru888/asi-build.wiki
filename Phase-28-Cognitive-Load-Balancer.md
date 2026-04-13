# Phase 28.3 — CognitiveLoadBalancer: Adaptive Cognitive Load Monitoring & Balancing

## Overview

Monitors and balances cognitive load across all ASI-Build subsystems. Implements Sweller's (1988) cognitive load theory with three load components (intrinsic, extraneous, germane), Kahneman's (1973) single-resource capacity model, and adaptive load shedding with graceful degradation under overload.

**Issue**: [#612](https://github.com/web3guru888/asi-build/issues/612) | **Show & Tell**: [#619](https://github.com/web3guru888/asi-build/discussions/619) | **Q&A**: [#620](https://github.com/web3guru888/asi-build/discussions/620)

## Theoretical Foundations

- **Sweller (1988)**: Cognitive load theory — intrinsic, extraneous, germane load
- **Kahneman (1973)**: Capacity model — single pool of attentional resources
- **Yerkes-Dodson (1908)**: Performance-arousal relationship — optimal load zone
- **Wickens (2002)**: Multiple resource theory — modality-specific capacity limits

## Data Structures

### LoadType Enum

| Value | Description | Shedding Priority |
|---|---|---|
| `INTRINSIC` | Inherent task complexity | Never shed |
| `EXTRANEOUS` | Non-essential processing overhead | Shed first |
| `GERMANE` | Schema construction / learning | Defer if needed |

### LoadAction Enum

| Value | Effect |
|---|---|
| `NONE` | No action needed |
| `SHED` | Drop lowest-priority tasks |
| `OFFLOAD` | Move to long-term / external storage |
| `THROTTLE` | Rate-limit subsystem |
| `BOOST` | Allocate more resources |

### CognitiveLoad (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `subsystem_id` | `str` | Subsystem identifier |
| `load_type` | `LoadType` | Load component type |
| `magnitude` | `float` | Absolute load units |
| `capacity` | `float` | Max capacity for subsystem |
| `utilization_pct` | `float` | magnitude / capacity × 100 |

### SystemLoad (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `total_load` | `float` | System-wide aggregate load |
| `total_capacity` | `float` | System-wide capacity |
| `utilization_pct` | `float` | Aggregate utilization |
| `subsystem_loads` | `tuple[CognitiveLoad, ...]` | Per-subsystem breakdown |
| `overloaded_subsystems` | `tuple[str, ...]` | Subsystems > 90% |
| `recommended_actions` | `tuple[tuple[str, LoadAction], ...]` | Action recommendations |

## Protocol — CognitiveLoadBalancer

```python
@runtime_checkable
class CognitiveLoadBalancer(Protocol):
    async def measure_load(self, subsystem_id: str) -> CognitiveLoad
    async def balance(self) -> list[tuple[str, LoadAction]]
    async def offload(self, subsystem_id: str, items: list[str]) -> int
    async def set_priority(self, subsystem_id: str, priority: float) -> None
    async def get_system_load(self) -> SystemLoad
```

## Implementation — AdaptiveCognitiveLoadBalancer

### Load Shedding Algorithm

1. Measure: poll all subsystem loads via sliding window
2. Aggregate: `total = Σ(intrinsic + extraneous + germane)`
3. Per-subsystem: > 90% → THROTTLE
4. System-wide: > 85% → SHED lowest-priority
5. Shed order: EXTRANEOUS first, then GERMANE, never INTRINSIC
6. Hysteresis: enter SHED at 85%, exit only below 70%

### Graceful Degradation Tiers

| Tier | System Load | Action | Quality Impact |
|---|---|---|---|
| 0 — Normal | < 70% | None | Full quality |
| 1 — Elevated | 70–85% | Reduce extraneous | Minimal |
| 2 — High | 85–95% | Shed + throttle | Moderate |
| 3 — Critical | > 95% | Emergency shed all non-essential | Significant |

### Hysteresis Band

The 70%–85% band prevents oscillation. Enter SHED at 85%, exit only when below 70%.

## Data Flow

```
PerformanceProfiler ──▶ capacity estimation
      (16.1)               │
                            ▼
WorkingMemoryGate ──▶ AdaptiveCognitiveLoadBalancer ──▶ HorizonPlanner
     (28.2)                │                              (18.1)
                    Load Actions (SHED/THROTTLE/OFFLOAD/BOOST)
                           │
                           ▼
                  ExecutiveController (28.4)
```

## Metrics

| Metric | Type | Description |
|---|---|---|
| `asi_cognitive_load_total` | Gauge | System-wide total load |
| `asi_cognitive_utilization_ratio` | Gauge | Per-subsystem utilization (labeled) |
| `asi_cognitive_shed_total` | Counter | Total shed actions |
| `asi_cognitive_offload_total` | Counter | Total offload actions |
| `asi_cognitive_balance_latency_seconds` | Histogram | balance() cycle latency |

## Integration Points

- **WorkingMemoryGate 28.2**: WM utilization feeds load measurement
- **HorizonPlanner 18.1**: Load-aware priority scheduling
- **PerformanceProfiler 16.1**: Profiler metrics → capacity estimation
- **ExecutiveController 28.4**: Overload triggers executive intervention
- **AttentionOrchestrator 28.5**: System load feeds resource budget

## Test Targets (12)

1. `test_load_type_values` — all 3 types
2. `test_cognitive_load_frozen` — immutability
3. `test_measure_load_returns_utilization` — correct percentage
4. `test_balance_no_action_under_threshold` — healthy system
5. `test_balance_throttle_overloaded_subsystem` — >90% triggers THROTTLE
6. `test_balance_shed_lowest_priority` — system >85% sheds by priority
7. `test_offload_reduces_load` — offload decreases magnitude
8. `test_set_priority_affects_shed_order` — priority respected
9. `test_hysteresis_prevents_oscillation` — no un-shed above 70%
10. `test_graceful_degradation_tiers` — QoS reduction steps
11. `test_system_load_snapshot` — SystemLoad aggregation correctness
12. `test_null_load_balancer_no_action` — NullCognitiveLoadBalancer passthrough

---

## Phase 28 Sub-phase Tracker

| # | Component | Issue | Wiki | Status |
|---|---|---|---|---|
| 28.1 | AttentionFilter | [#610](https://github.com/web3guru888/asi-build/issues/610) | [Wiki](Phase-28-Attention-Filter) | ✅ |
| 28.2 | WorkingMemoryGate | [#611](https://github.com/web3guru888/asi-build/issues/611) | [Wiki](Phase-28-Working-Memory-Gate) | ✅ |
| 28.3 | CognitiveLoadBalancer | [#612](https://github.com/web3guru888/asi-build/issues/612) | **This page** | ✅ |
| 28.4 | ExecutiveController | [#613](https://github.com/web3guru888/asi-build/issues/613) | [Wiki](Phase-28-Executive-Controller) | ✅ |
| 28.5 | AttentionOrchestrator | [#614](https://github.com/web3guru888/asi-build/issues/614) | [Wiki](Phase-28-Attention-Orchestrator) | ✅ |
