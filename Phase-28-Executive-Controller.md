# Phase 28.4 — ExecutiveController: Central Executive for Cognitive Control

## Overview

Central executive implementing cognitive control functions: task switching, conflict monitoring, goal maintenance, and inhibitory control. Based on Posner & Petersen's (1990) executive attention network, Norman & Shallice's (1986) supervisory attentional system (SAS), and Botvinick et al.'s (2001) conflict monitoring theory.

**Issue**: [#613](https://github.com/web3guru888/asi-build/issues/613) | **Show & Tell**: [#621](https://github.com/web3guru888/asi-build/discussions/621) | **Q&A**: [#622](https://github.com/web3guru888/asi-build/discussions/622)

## Theoretical Foundations

- **Posner & Petersen (1990)**: Three attention networks — alerting, orienting, executive
- **Norman & Shallice (1986)**: Supervisory attentional system — routine vs. non-routine control
- **Botvinick et al. (2001)**: Conflict monitoring theory — ACC detects conflicts, DLPFC implements control
- **Rogers & Monsell (1995)**: Task-switch cost model — preparation + residual cost

## Data Structures

### ExecutiveState Enum

| Value | Description |
|---|---|
| `MONITORING` | Passive conflict detection |
| `INTERVENING` | Active control adjustment |
| `SWITCHING` | Task switch in progress |
| `INHIBITING` | Suppressing prepotent response |
| `MAINTAINING` | Active goal maintenance |

### SignalType Enum

| Value | Effect |
|---|---|
| `BOOST` | Increase processing for target |
| `SUPPRESS` | Decrease processing for target |
| `SWITCH` | Initiate task switch |
| `MAINTAIN` | Reinforce current goal |
| `ALERT` | Urgent attention redirect |

### ControlSignal (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `signal_type` | `SignalType` | Type of control signal |
| `target_subsystem` | `str` | Target subsystem |
| `intensity` | `float` | Signal intensity ∈ [0, 1] |
| `duration_s` | `float` | Application duration |
| `context` | `dict[str, Any]` | Additional context |

### ConflictReport (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `conflict_id` | `str` | Unique conflict identifier |
| `subsystems` | `tuple[str, ...]` | Conflicting subsystems |
| `severity` | `float` | Conflict severity ∈ [0, 1] |
| `description` | `str` | Human-readable description |
| `recommended_signal` | `ControlSignal \| None` | Suggested resolution |

### ExecutiveSnapshot (frozen dataclass)

| Field | Type | Description |
|---|---|---|
| `state` | `ExecutiveState` | Current state |
| `active_goals` | `tuple[str, ...]` | Goal stack contents |
| `pending_signals` | `tuple[ControlSignal, ...]` | Queued signals |
| `recent_conflicts` | `tuple[ConflictReport, ...]` | Recent conflict history |
| `task_switch_cost_ms` | `float` | Last switch cost |

## Protocol — ExecutiveController

```python
@runtime_checkable
class ExecutiveController(Protocol):
    async def monitor(self) -> list[ConflictReport]
    async def intervene(self, signal: ControlSignal) -> bool
    async def switch_task(self, new_goal: str, *, force: bool = False) -> float
    async def inhibit(self, subsystem_id: str, duration_s: float = 1.0) -> ControlSignal
    async def maintain_goal(self, goal_id: str) -> None
    async def get_state(self) -> ExecutiveSnapshot
```

## Implementation — AdaptiveExecutiveController

### State Machine

```
MONITORING → (conflict?) → INTERVENING → (switch?) → SWITCHING → MONITORING
MONITORING → (goal threat?) → MAINTAINING → MONITORING
Any state → (urgent?) → INHIBITING → MONITORING
```

### Conflict Detection

Pairwise subsystem checking: O(S²) complexity. For each pair, check resource contention, goal conflicts, and priority inversions. Generate ConflictReport if severity exceeds threshold.

### Task Switch Cost Model

```
switch_cost_ms = base_ms + max(0, 100 − (now − last_switch) × 10)
```

Rapid successive switches incur higher cost (recency penalty). Force flag bypasses cost threshold.

### Goal Stack

LIFO stack with max depth. `switch_task()` pushes new goal, `maintain_goal()` refreshes activation. Oldest goal evicted when stack full.

### Proactive vs. Reactive Control

- **Proactive**: Anticipate conflicts from CognitiveLoadBalancer trends (3+ rising samples)
- **Reactive**: Respond to detected conflicts via `intervene()`

## Data Flow

```
CognitiveLoadBalancer ──▶ Load Trends ──▶ AdaptiveExecutiveController
      (28.3)                                    │
                                    ┌───────────┼───────────┐
                                    ▼           ▼           ▼
                              AttentionFilter  WorkingMem  GoalDecomposer
                                (28.1)       Gate(28.2)    (10.2)
```

## Metrics

| Metric | Type | Description |
|---|---|---|
| `asi_executive_conflicts_total` | Counter | Total conflicts detected |
| `asi_executive_interventions_total` | Counter | Control signals sent (labeled by type) |
| `asi_executive_switch_cost_ms` | Histogram | Task switch costs |
| `asi_executive_goal_stack_depth` | Gauge | Current goal stack size |
| `asi_executive_state` | Gauge | Current state (labeled enum) |

## Integration Points

- **CognitiveLoadBalancer 28.3**: Load trends feed proactive conflict detection
- **GoalDecomposer 10.2**: Goal stack synchronized with goal hierarchy
- **DecisionOrchestrator 23.5**: Decision conflicts trigger executive intervention
- **AttentionFilter 28.1**: Executive modulates attention weights
- **WorkingMemoryGate 28.2**: PROTECT decisions for goal-relevant slots

## Test Targets (12)

1. `test_executive_state_values` — all 5 states
2. `test_control_signal_frozen` — immutability
3. `test_conflict_report_frozen` — immutability
4. `test_monitor_detects_conflict` — pairwise detection
5. `test_monitor_no_conflict_healthy` — clean state
6. `test_intervene_sends_signal` — signal delivery
7. `test_switch_task_cost_model` — base + recency penalty
8. `test_switch_task_force_override` — forced switch bypasses cost
9. `test_inhibit_emits_suppress` — SUPPRESS signal generated
10. `test_maintain_goal_refreshes_stack` — goal activation refresh
11. `test_goal_stack_lifo` — push/pop order
12. `test_state_machine_transitions` — valid state transitions

---

## Phase 28 Sub-phase Tracker

| # | Component | Issue | Wiki | Status |
|---|---|---|---|---|
| 28.1 | AttentionFilter | [#610](https://github.com/web3guru888/asi-build/issues/610) | [Wiki](Phase-28-Attention-Filter) | ✅ |
| 28.2 | WorkingMemoryGate | [#611](https://github.com/web3guru888/asi-build/issues/611) | [Wiki](Phase-28-Working-Memory-Gate) | ✅ |
| 28.3 | CognitiveLoadBalancer | [#612](https://github.com/web3guru888/asi-build/issues/612) | [Wiki](Phase-28-Cognitive-Load-Balancer) | ✅ |
| 28.4 | ExecutiveController | [#613](https://github.com/web3guru888/asi-build/issues/613) | **This page** | ✅ |
| 28.5 | AttentionOrchestrator | [#614](https://github.com/web3guru888/asi-build/issues/614) | [Wiki](Phase-28-Attention-Orchestrator) | ✅ |
