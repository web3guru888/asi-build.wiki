# Phase 28.2 — WorkingMemoryGate: Capacity-Limited Working Memory with Active Gating

## Overview

Capacity-limited working memory buffer with active maintenance, gating, and rehearsal. Implements Baddeley's (1974) working memory model and Cowan's (2001) embedded processes framework. The gating mechanism—inspired by basal ganglia go/no-go signaling (Frank et al. 2001)—controls what enters, stays in, and is cleared from the limited-capacity buffer.

**Issue**: [#611](https://github.com/web3guru888/asi-build/issues/611) | **Show & Tell**: [#617](https://github.com/web3guru888/asi-build/discussions/617) | **Q&A**: [#618](https://github.com/web3guru888/asi-build/discussions/618)

## Theoretical Foundations

- **Baddeley (1974)**: Working memory model — phonological loop, visuospatial sketchpad, central executive
- **Cowan (2001)**: Embedded processes — ~4 item focus of attention within activated memory
- **Miller (1956)**: 7±2 items — classic working memory capacity estimate
- **Frank et al. (2001)**: Basal ganglia gating — go/no-go signaling for WM update

## Data Structures

### GateDecision Enum

| Value | Effect | Biological Analog |
|---|---|---|
| `MAINTAIN` | Refresh activation, keep content | Tonic dopamine, active maintenance |
| `UPDATE` | Replace content with new item | Phasic dopamine burst, go signal |
| `CLEAR` | Remove content, free slot | Indirect pathway, no-go signal |
| `PROTECT` | Lock against update/clear | Goal shielding, prefrontal sustained activity |

### WorkingMemorySlot (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `slot_id` | `int` | Unique slot identifier |
| `content` | `Any` | Stored representation |
| `activation` | `float` | Current activation level ∈ [0, 1] |
| `source` | `str` | Originating subsystem |
| `timestamp` | `float` | Last update time |
| `priority` | `float` | Task-relevance priority (default 0.5) |
| `protected` | `bool` | Goal-shielding flag |

### WorkingMemoryState (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `slots` | `tuple[WorkingMemorySlot, ...]` | All active slots |
| `capacity` | `int` | Maximum slots |
| `used` | `int` | Currently occupied slots |
| `utilization_pct` | `float` | used / capacity × 100 |
| `mean_activation` | `float` | Mean activation across slots |

## Protocol — WorkingMemoryGate

```python
@runtime_checkable
class WorkingMemoryGate(Protocol):
    async def encode(self, content: Any, source: str, priority: float = 0.5) -> WorkingMemorySlot
    async def maintain(self, slot_id: int) -> WorkingMemorySlot
    async def update(self, slot_id: int, content: Any) -> WorkingMemorySlot
    async def retrieve(self, slot_id: int) -> WorkingMemorySlot | None
    async def gate(self, slot_id: int, decision: GateDecision) -> WorkingMemorySlot | None
    async def get_capacity_usage(self) -> WorkingMemoryState
```

## Implementation — CapacityWorkingMemoryGate

### Core Mechanics

- **N-slot buffer**: Default N=7 (configurable per Miller/Cowan)
- **Activation decay**: `a(t) = a₀ · exp(−λ · Δt)`, items below threshold auto-cleared
- **Gating network**: Each encode triggers gate evaluation for all slots
- **Eviction**: At capacity, evict lowest-activation unprotected slot
- **Rehearsal loop**: Background asyncio.Task refreshes PROTECT-ed slots
- **Goal shielding**: PROTECT-ed slots resist UPDATE/CLEAR

### Eviction Policy

1. Compute current activation for all unprotected slots
2. Evict slot with lowest activation
3. If all slots PROTECT-ed, raise `CapacityError`
4. Evicted content → MemoryConsolidator (18.2) for long-term storage

### Activation Decay

```
a(t) = a₀ · exp(−λ · (t − t₀))
```

When `a(t) < activation_threshold` (default 0.1), slot is automatically cleared.

## Data Flow

```
AttentionFilter ──▶ Filtered Targets ──▶ CapacityWorkingMemoryGate
    (28.1)                                    │
                                    ┌─────────┴──────────┐
                                    │  N-Slot Buffer     │
                                    │  Activation Decay  │
                                    │  Gating Network    │
                                    └─────────┬──────────┘
                                              │
                                    ┌─────────┴──────────┐
                                    ▼                    ▼
                           MemoryConsolidator   ReasoningOrchestrator
                               (18.2)                (20.5)
```

## Metrics

| Metric | Type | Description |
|---|---|---|
| `asi_wm_encode_total` | Counter | Total encode operations |
| `asi_wm_evictions_total` | Counter | Evictions due to capacity |
| `asi_wm_utilization_ratio` | Gauge | used / capacity |
| `asi_wm_mean_activation` | Gauge | Mean activation across slots |
| `asi_wm_gate_decisions_total` | Counter | Gate decisions by type (labeled) |

## Integration Points

- **AttentionFilter 28.1**: Filtered targets become encode candidates
- **MemoryConsolidator 18.2**: Evicted items → long-term consolidation
- **ReasoningOrchestrator 20.5**: Retrieve items for active reasoning
- **CognitiveLoadBalancer 28.3**: WM utilization feeds load measurement
- **ExecutiveController 28.4**: PROTECT decisions from executive control

## Test Targets (12)

1. `test_wm_slot_frozen` — immutability
2. `test_gate_decision_values` — all 4 decisions
3. `test_encode_creates_slot` — basic encoding
4. `test_encode_evicts_lowest_activation` — eviction at capacity
5. `test_maintain_refreshes_activation` — rehearsal boost
6. `test_update_replaces_content` — gate=UPDATE
7. `test_update_blocked_by_protect` — goal shielding
8. `test_clear_frees_slot` — gate=CLEAR
9. `test_activation_decay_over_time` — exponential decay
10. `test_retrieve_returns_none_for_expired` — below threshold
11. `test_rehearsal_loop_maintains_protected` — background task
12. `test_capacity_usage_snapshot` — WorkingMemoryState correctness

---

## Phase 28 Sub-phase Tracker

| # | Component | Issue | Wiki | Status |
|---|---|---|---|---|
| 28.1 | AttentionFilter | [#610](https://github.com/web3guru888/asi-build/issues/610) | [Wiki](Phase-28-Attention-Filter) | ✅ |
| 28.2 | WorkingMemoryGate | [#611](https://github.com/web3guru888/asi-build/issues/611) | **This page** | ✅ |
| 28.3 | CognitiveLoadBalancer | [#612](https://github.com/web3guru888/asi-build/issues/612) | [Wiki](Phase-28-Cognitive-Load-Balancer) | ✅ |
| 28.4 | ExecutiveController | [#613](https://github.com/web3guru888/asi-build/issues/613) | [Wiki](Phase-28-Executive-Controller) | ✅ |
| 28.5 | AttentionOrchestrator | [#614](https://github.com/web3guru888/asi-build/issues/614) | [Wiki](Phase-28-Attention-Orchestrator) | ✅ |
