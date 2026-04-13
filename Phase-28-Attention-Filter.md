# Phase 28.1 — AttentionFilter: Selective Attention & Saliency-Based Filtering

## Overview

Selective attention mechanism that prioritizes relevant information streams and suppresses distractors. Implements feature-based attention (Treisman 1964), spatial/source-based attention, inhibition of return (Posner & Cohen 1984), and saliency maps with top-down modulation.

**Issue**: [#610](https://github.com/web3guru888/asi-build/issues/610) | **Show & Tell**: [#615](https://github.com/web3guru888/asi-build/discussions/615) | **Q&A**: [#616](https://github.com/web3guru888/asi-build/discussions/616)

## Theoretical Foundations

- **Broadbent (1958)**: Filter theory — early selection bottleneck
- **Treisman (1964)**: Attenuation model — graded filtering, not all-or-none
- **Posner & Cohen (1984)**: Inhibition of return — suppression of recently attended locations
- **Desimone & Duncan (1995)**: Biased competition — attention as competitive selection

## Data Structures

### AttentionMode Enum

| Value | Description | Use Case |
|---|---|---|
| `FOCUSED` | Single-target deep processing | Deep reasoning on one problem |
| `DIVIDED` | Multi-target parallel processing | Parallel monitoring |
| `SUSTAINED` | Stable targets, vigilance | Long-running surveillance |
| `EXECUTIVE` | Goal-directed, top-down bias | Task execution |
| `VIGILANCE` | Low-arousal background scan | Anomaly detection |

### AttentionTarget (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `target_id` | `str` | Unique target identifier |
| `source` | `str` | Originating subsystem |
| `saliency` | `float` | Bottom-up saliency ∈ [0, 1] |
| `relevance` | `float` | Top-down relevance ∈ [0, 1] |
| `timestamp` | `float` | Creation time |
| `decay_rate` | `float` | Exponential decay λ per second (default 0.05) |
| `features` | `dict[str, Any]` | Additional feature map |

### AttentionMap (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `mode` | `AttentionMode` | Current attention mode |
| `focused_targets` | `tuple[AttentionTarget, ...]` | Currently attended targets |
| `inhibited_ids` | `frozenset[str]` | IDs under inhibition-of-return |
| `saliency_scores` | `dict[str, float]` | target_id → combined score |

## Protocol — AttentionFilter

```python
@runtime_checkable
class AttentionFilter(Protocol):
    async def focus(self, target_id: str, mode: AttentionMode = AttentionMode.FOCUSED) -> AttentionTarget
    async def filter(self, candidates: list[AttentionTarget], top_k: int = 5) -> list[AttentionTarget]
    async def compute_saliency(self, target: AttentionTarget) -> float
    async def inhibit(self, target_id: str, duration_s: float = 2.0) -> None
    async def get_attention_map(self) -> AttentionMap
```

## Implementation — SaliencyAttentionFilter

### Saliency Score Computation

```
score(target, t) = w_s · target.saliency + w_r · target.relevance − λ · Δt − IoR_penalty
```

- `w_s = 0.4` (bottom-up weight), `w_r = 0.6` (top-down weight)
- `λ = target.decay_rate`, `Δt = now − target.timestamp`
- `IoR_penalty = 0.8` if `target_id ∈ inhibited_set`, else 0

### Top-K Selection

Uses `heapq.nsmallest` with negated scores for max-heap behavior. Complexity: O(n log k).

### Inhibition of Return

After focusing on target X, X enters `_inhibited` dict with expiry timestamp. Subsequent filter() calls apply penalty. Expired entries purged at each filter() call.

## Data Flow

```
Sensory Streams ──┐
                   ├──▶ Candidate Pool ──▶ SaliencyAttentionFilter ──▶ Filtered Top-K
WorldModel 13.1 ──┘                              │                       │
                                          IoR Map + Decay               ▼
                                                                 WorkingMemoryGate (28.2)
```

## Metrics

| Metric | Type | Description |
|---|---|---|
| `asi_attention_filter_total` | Counter | Total filter() invocations |
| `asi_attention_saliency_score` | Histogram | Combined saliency score distribution |
| `asi_attention_inhibited_targets` | Gauge | Currently inhibited target count |
| `asi_attention_mode_switches_total` | Counter | Mode transitions |
| `asi_attention_filter_latency_seconds` | Histogram | filter() call latency |

## Integration Points

- **SensorFusion 25.1**: Raw sensory streams → candidate AttentionTargets
- **WorldModel 13.1**: Top-down relevance scores
- **PerformanceProfiler 16.1**: Attention latency feeds profiler
- **WorkingMemoryGate 28.2**: Filtered targets → WM encoding
- **ExecutiveController 28.4**: Mode switching, weight modulation

## Test Targets (12)

1. `test_attention_target_frozen` — immutability
2. `test_attention_mode_values` — all 5 modes
3. `test_compute_saliency_weighted_sum` — w_s·sal + w_r·rel
4. `test_compute_saliency_decay` — score decreases with age
5. `test_filter_top_k_ordering` — correct rank order
6. `test_filter_respects_inhibition` — IoR penalty applied
7. `test_inhibit_expires_after_duration` — temporal expiry
8. `test_inhibition_of_return_suppression` — re-attend penalty
9. `test_focus_updates_history` — LRU tracking
10. `test_mode_switch_focused_to_divided` — weight rebalance
11. `test_concurrent_filter_calls` — asyncio.Lock correctness
12. `test_null_attention_filter_passthrough` — NullAttentionFilter returns all

---

## Phase 28 Sub-phase Tracker

| # | Component | Issue | Wiki | Status |
|---|---|---|---|---|
| 28.1 | AttentionFilter | [#610](https://github.com/web3guru888/asi-build/issues/610) | **This page** | ✅ |
| 28.2 | WorkingMemoryGate | [#611](https://github.com/web3guru888/asi-build/issues/611) | [Wiki](Phase-28-Working-Memory-Gate) | ✅ |
| 28.3 | CognitiveLoadBalancer | [#612](https://github.com/web3guru888/asi-build/issues/612) | [Wiki](Phase-28-Cognitive-Load-Balancer) | ✅ |
| 28.4 | ExecutiveController | [#613](https://github.com/web3guru888/asi-build/issues/613) | [Wiki](Phase-28-Executive-Controller) | ✅ |
| 28.5 | AttentionOrchestrator | [#614](https://github.com/web3guru888/asi-build/issues/614) | [Wiki](Phase-28-Attention-Orchestrator) | ✅ |
