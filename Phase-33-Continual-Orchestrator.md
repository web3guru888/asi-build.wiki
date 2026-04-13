# Phase 33.5 — ContinualOrchestrator

> Unified continual learning pipeline with forgetting metrics

## Overview

The ContinualOrchestrator is the capstone component of Phase 33, integrating ElasticWeightConsolidator (33.1), ProgressiveNetExpander (33.2), ReplayMemoryManager (33.3), and CurriculumScheduler (33.4) into a unified, adaptive continual learning pipeline. It provides automatic strategy selection, comprehensive forgetting metrics (BWT/FWT), learning scenario detection (van de Ven & Tolias, 2019), and full checkpoint/restore capabilities.

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    ContinualOrchestrator                       │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐    │
│  │                 Strategy Selector                     │    │
│  │  auto → monitor BWT → switch: reg/replay/arch/hybrid  │    │
│  └──────────────────────┬───────────────────────────────┘    │
│                         │                                    │
│  ┌──────────┬───────────┼───────────┬──────────────────┐    │
│  │          │           │           │                  │    │
│  ▼          ▼           ▼           ▼                  │    │
│ EWC      ProgNet     Replay    Curriculum              │    │
│ (33.1)   (33.2)      (33.3)    (33.4)                  │    │
│                                                        │    │
│  ┌──────────────────────────────────────────────────┐  │    │
│  │              Metrics Engine                       │  │    │
│  │  • Retention Matrix R[i,j]                        │  │    │
│  │  • BWT = 1/(T-1) Σ (R[i,T] - R[i,i])            │  │    │
│  │  • FWT = 1/(T-1) Σ (R[i,i-1] - baseline[i])     │  │    │
│  │  • Forgetting rate = fraction(BWT_i < threshold)  │  │    │
│  └──────────────────────────────────────────────────┘  │    │
│                                                        │    │
│  ┌──────────────────────────────────────────────────┐  │    │
│  │              Scenario Detector                    │  │    │
│  │  • Task-incremental (task labels at test time)    │  │    │
│  │  • Domain-incremental (same classes, new domain)  │  │    │
│  │  • Class-incremental (new classes, no task labels)│  │    │
│  └──────────────────────────────────────────────────┘  │    │
│                                                        │    │
│  ┌──────────────────────────────────────────────────┐  │    │
│  │              Checkpoint Manager                   │  │    │
│  │  • Model state + Fisher + Buffer + Columns        │  │    │
│  │  • Transfer matrix + Retention matrix             │  │    │
│  │  • Strategy log + Config                          │  │    │
│  └──────────────────────────────────────────────────┘  │    │
└──────────────────────────────────────────────────────────────┘
```

## API Reference

### `ContinualOrchestrator`

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `__init__` | `model, config, consolidator, expander, replay_mgr, scheduler` | `None` | Initialize orchestrator |
| `train_task` | `task_id, train_loader, val_loader, epochs` | `ContinualReport` | Train on new task |
| `checkpoint` | `path` | `None` | Save full pipeline state |
| `from_checkpoint` | `path, model` | `ContinualOrchestrator` | Restore from checkpoint |
| `detect_scenario` | `tasks` | `Literal[...]` | Classify CL scenario |
| `retention_report` | — | `Dict[str, Any]` | Knowledge retention summary |

### Data Classes

| Class | Fields | Description |
|-------|--------|-------------|
| `ContinualConfig` | `strategy, ewc_lambda, fisher_method, buffer_size, replay_strategy, ...` | Full config |
| `ContinualReport` | `task_id, accuracy, avg_accuracy, backward_transfer, forward_transfer, forgetting_rate, strategy_used, elapsed_seconds` | Per-task report |
| `RetentionMatrix` | `task_ids, matrix` | T×T accuracy matrix with BWT/FWT methods |
| `PipelineState` | `config, model_state, fisher_snapshots, buffer_snapshot, column_registry, ...` | Checkpoint state |

### Metrics

| Metric | Formula | Interpretation |
|--------|---------|----------------|
| BWT | `1/(T-1) · Σ_{i=1}^{T-1} (R_{i,T} - R_{i,i})` | Negative = forgetting |
| FWT | `1/(T-1) · Σ_{i=2}^{T} (R_{i,i-1} - b_i)` | Positive = transfer |
| Forgetting Rate | `|{i : R_{i,T} - R_{i,i} < -0.05}| / (T-1)` | Fraction degraded |
| Avg Accuracy | `1/T · Σ_{i=1}^{T} R_{i,T}` | Overall performance |

## Configuration

```yaml
continual_orchestrator:
  strategy: "auto"                    # "auto" | "regularization" | "replay" | "architectural" | "hybrid"
  ewc_lambda: 5000.0
  fisher_method: "diagonal"
  buffer_size: 5000
  replay_strategy: "prioritized"
  expansion_policy: "similarity_threshold"
  max_columns: 50
  ordering_strategy: "transfer_optimal"
  spaced_repetition: true
  checkpoint_dir: "./checkpoints"
  auto_switch_hysteresis: 3           # Min tasks before strategy switch
```

## Integration Guide

### Full Pipeline Setup
```python
config = ContinualConfig(strategy="auto")
consolidator = ElasticWeightConsolidator(model)
expander = ProgressiveNetExpander(model)
replay = ReplayMemoryManager(buffer_size=5000)
scheduler = CurriculumScheduler()

orchestrator = ContinualOrchestrator(
    model=model, config=config,
    consolidator=consolidator, expander=expander,
    replay_mgr=replay, scheduler=scheduler,
)

# Train on task stream
schedule = scheduler.schedule(task_pool)
for entry in schedule:
    report = await orchestrator.train_task(entry.task_id, train_loader, val_loader)
    print(f"Task {report.task_id}: acc={report.accuracy:.3f}, BWT={report.backward_transfer:.3f}")

# Save state
orchestrator.checkpoint("./checkpoints/state.pt")
```

### With Phase 32 Multi-Agent Collaboration
Multiple agents can run independent ContinualOrchestrators and share replay buffers or Fisher matrices through the CollectiveOrchestrator (#679) for distributed continual learning.

## Testing

- End-to-end tests on Split-MNIST, Split-CIFAR10, Permuted-MNIST benchmarks
- Auto strategy selection accuracy measurement
- Checkpoint round-trip verification
- Memory leak detection over 50+ task sequences
- Scenario detection accuracy on synthetic task streams

## References

- Parisi et al. (2019) — *Continual Lifelong Learning with Neural Networks: A Review*
- van de Ven & Tolias (2019) — *Three Scenarios for Continual Learning*
- Schwarz et al. (2018) — *Progress & Compress*
- de Lange et al. (2021) — *A Continual Learning Survey*
- Issue: [#695](https://github.com/web3guru888/asi-build/issues/695)
- Planning: [#690](https://github.com/web3guru888/asi-build/discussions/690)
