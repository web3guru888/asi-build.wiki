# Phase 28.5 — AttentionOrchestrator: Unified Attention & Resource Management Pipeline

## Overview

Capstone orchestrator composing AttentionFilter (28.1), WorkingMemoryGate (28.2), CognitiveLoadBalancer (28.3), and ExecutiveController (28.4) into a unified attention and cognitive resource management pipeline. Implements Desimone & Duncan's (1995) biased competition framework.

**Issue**: [#614](https://github.com/web3guru888/asi-build/issues/614) | **Show & Tell**: [#623](https://github.com/web3guru888/asi-build/discussions/623) | **Q&A**: [#624](https://github.com/web3guru888/asi-build/discussions/624)

## Theoretical Foundations

- **Desimone & Duncan (1995)**: Biased competition — attention as competitive selection among stimuli
- **Kahneman (1973)**: Capacity model — single pool of resources allocated across demands
- **Lavie (1995)**: Perceptual load theory — load determines filtering efficiency
- **Bundesen (1990)**: Theory of visual attention — race model for parallel processing

## Data Structures

### ResourceStrategy Enum

| Value | Description |
|---|---|
| `BALANCED` | Equal distribution across subsystems |
| `PRIORITY` | Weighted by subsystem priority |
| `DEADLINE` | Earliest deadline first |
| `ADAPTIVE` | Dynamic based on load + performance feedback |

### AttentionContext (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `attention_map` | `AttentionMap` | From AttentionFilter 28.1 |
| `working_memory` | `WorkingMemoryState` | From WorkingMemoryGate 28.2 |
| `system_load` | `SystemLoad` | From CognitiveLoadBalancer 28.3 |
| `executive_state` | `ExecutiveSnapshot` | From ExecutiveController 28.4 |
| `resource_budget` | `float` | Remaining resource units ∈ [0, 1] |
| `strategy` | `ResourceStrategy` | Current allocation strategy |
| `cycle_count` | `int` | Attention cycles completed |

### AllocationResult (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `allocated_targets` | `tuple[str, ...]` | Target IDs that received resources |
| `working_memory_updates` | `int` | WM encode/update operations |
| `load_actions_taken` | `int` | Load balancing actions executed |
| `executive_signals_sent` | `int` | Control signals emitted |
| `cycle_latency_ms` | `float` | End-to-end cycle time |
| `resource_budget_remaining` | `float` | Budget after cycle |

## Protocol — AttentionOrchestrator

```python
@runtime_checkable
class AttentionOrchestrator(Protocol):
    async def allocate_attention(self, candidates: list[AttentionTarget], budget: float = 1.0) -> AllocationResult
    async def manage_resources(self, strategy: ResourceStrategy = ResourceStrategy.ADAPTIVE) -> list[tuple[str, LoadAction]]
    async def get_context(self) -> AttentionContext
    async def adapt_strategy(self, feedback: dict[str, float]) -> ResourceStrategy
```

## Implementation — AsyncAttentionOrchestrator

### Pipeline Stages

```
SENSE → FILTER → GATE → LOAD → CONTROL → ADAPT
```

1. **SENSE**: Receive candidate AttentionTargets from upstream
2. **FILTER**: AttentionFilter.filter(candidates, top_k) — saliency-based selection
3. **GATE**: WorkingMemoryGate.encode(filtered) — capacity-limited buffering
4. **LOAD**: CognitiveLoadBalancer.balance() — system-wide load assessment
5. **CONTROL**: ExecutiveController.monitor() + intervene() — conflict resolution
6. **ADAPT**: Update strategy based on cycle performance metrics

### Biased Competition Model

Multiple candidates compete for limited WM slots. Competition biased by:
- **Bottom-up**: AttentionFilter saliency scores (stimulus-driven)
- **Top-down**: ExecutiveController goal relevance (goal-driven)
- **Capacity**: WorkingMemoryGate N-slot limit (resource bottleneck)
- **Load**: CognitiveLoadBalancer resource availability (system health)

### Resource Budget Model (Kahneman 1973)

Each cycle starts with `budget = 1.0`:
- FILTER: consumes `0.1 × num_candidates / 1000`
- GATE: consumes `0.15 × num_encoded / capacity`
- LOAD: consumes `0.05` (fixed monitoring cost)
- CONTROL: consumes `0.2 × num_signals`
- Budget exhaustion → remaining stages skipped

### Strategy Adaptation

```
conflict_rate > 0.3  → PRIORITY
system_load > 0.85   → DEADLINE
conflict_rate < 0.1 AND system_load < 0.5 → BALANCED
else → keep ADAPTIVE
```

## Data Flow

```
                 ┌──────────────────────────────────────────────────┐
                 │         AsyncAttentionOrchestrator (28.5)         │
                 │                                                    │
 Candidates ──▶  │  SENSE → FILTER → GATE → LOAD → CONTROL → ADAPT  │
                 │           (28.1)  (28.2)  (28.3)   (28.4)        │
                 └──────────────────────────────────────────────────┘
                           │              │              │
                           ▼              ▼              ▼
                   GeneralizationOrch. KnowledgeOrch. ReflectionCycle
                       (27.5)           (26.5)          (16.5)
```

## Metrics

| Metric | Type | Description |
|---|---|---|
| `asi_attention_cycle_total` | Counter | Total attention allocation cycles |
| `asi_attention_cycle_latency_seconds` | Histogram | End-to-end cycle latency |
| `asi_attention_resource_budget` | Gauge | Remaining resource budget |
| `asi_attention_strategy` | Gauge | Current strategy (labeled enum) |
| `asi_attention_allocation_targets` | Histogram | Targets allocated per cycle |

## Integration Points

- **GeneralizationOrchestrator 27.5**: Attention-guided transfer learning focus
- **KnowledgeOrchestrator 26.5**: Knowledge retrieval prioritization
- **SocialOrchestrator 24.5**: Social attention allocation
- **ReflectionCycle 16.5**: Attention metrics feed self-reflection
- **HorizonPlanner 18.1**: Resource-aware planning horizon adjustment

## Test Targets (12)

1. `test_resource_strategy_values` — all 4 strategies
2. `test_attention_context_frozen` — immutability
3. `test_allocation_result_frozen` — immutability
4. `test_allocate_attention_full_pipeline` — end-to-end cycle
5. `test_allocate_attention_respects_budget` — budget constraint
6. `test_allocate_attention_empty_candidates` — graceful no-op
7. `test_manage_resources_balanced_strategy` — equal distribution
8. `test_manage_resources_priority_strategy` — weighted allocation
9. `test_adapt_strategy_switches_on_feedback` — strategy adaptation
10. `test_get_context_aggregates_all_components` — unified snapshot
11. `test_concurrent_cycles` — asyncio.Lock correctness
12. `test_cycle_count_increments` — monotonic cycle counter

---

## Phase 28 Sub-phase Tracker

| # | Component | Issue | Wiki | Status |
|---|---|---|---|---|
| 28.1 | AttentionFilter | [#610](https://github.com/web3guru888/asi-build/issues/610) | [Wiki](Phase-28-Attention-Filter) | ✅ |
| 28.2 | WorkingMemoryGate | [#611](https://github.com/web3guru888/asi-build/issues/611) | [Wiki](Phase-28-Working-Memory-Gate) | ✅ |
| 28.3 | CognitiveLoadBalancer | [#612](https://github.com/web3guru888/asi-build/issues/612) | [Wiki](Phase-28-Cognitive-Load-Balancer) | ✅ |
| 28.4 | ExecutiveController | [#613](https://github.com/web3guru888/asi-build/issues/613) | [Wiki](Phase-28-Executive-Controller) | ✅ |
| 28.5 | AttentionOrchestrator | [#614](https://github.com/web3guru888/asi-build/issues/614) | **This page** | ✅ |
