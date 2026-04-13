# Phase 33.1 — ElasticWeightConsolidator

> Fisher Information-based parameter protection for continual learning

## Overview

The ElasticWeightConsolidator implements Elastic Weight Consolidation (EWC) and related regularization-based approaches to prevent catastrophic forgetting in continual learning. By computing the Fisher Information matrix after each task, it identifies which parameters are critical for previously learned tasks and applies quadratic penalties during subsequent training to protect them.

This component supports three importance estimation methods: EWC (Kirkpatrick et al., 2017), Synaptic Intelligence (Zenke et al., 2017), and Memory Aware Synapses (Aljundi et al., 2018), each with different trade-offs between computational cost and accuracy.

## Architecture

```
┌──────────────────────────────────────────────────┐
│           ElasticWeightConsolidator               │
│                                                  │
│  ┌─────────────────┐    ┌─────────────────────┐  │
│  │ Fisher Estimator │    │ Importance Mapper    │  │
│  │                 │    │                     │  │
│  │ • Diagonal      │    │ • Per-parameter     │  │
│  │ • Block-diagonal│    │ • Per-layer aggregate│  │
│  │ • K-FAC         │    │ • Task-weighted      │  │
│  └────────┬────────┘    └─────────┬───────────┘  │
│           │                       │              │
│  ┌────────▼────────────────────────▼───────────┐  │
│  │         Consolidation Engine                │  │
│  │  penalty = λ · Σ_i F_i · (θ_i - θ*_i)²     │  │
│  └────────────────────┬───────────────────────┘  │
│                       │                          │
│  ┌────────────────────▼───────────────────────┐  │
│  │         Snapshot Manager                    │  │
│  │  • Per-task Fisher snapshots                │  │
│  │  • Online running Fisher (EMA)              │  │
│  │  • Checkpoint serialization                 │  │
│  └─────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

## API Reference

### `ElasticWeightConsolidator`

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `__init__` | `model, lambda_ewc, fisher_method, online, gamma` | `None` | Initialize consolidator |
| `compute_fisher` | `task_id, loader, n_samples` | `FisherSnapshot` | Estimate Fisher Information |
| `penalty` | — | `ConsolidationResult` | Compute EWC penalty loss |
| `mas_importance` | `loader` | `Dict[str, Tensor]` | Unsupervised importance (MAS) |
| `get_snapshots` | — | `List[FisherSnapshot]` | All stored snapshots |
| `save` | `path` | `None` | Serialize to disk |
| `load` | `path` | `None` | Restore from disk |

### Data Classes

| Class | Fields | Description |
|-------|--------|-------------|
| `ConsolidationResult` | `penalty_loss, per_layer_importance, forgetting_risk` | Penalty computation output |
| `FisherSnapshot` | `task_id, diagonal, optimal_params, n_samples` | Serializable Fisher state |
| `ImportanceMap` | `Dict[str, Tensor]` | Parameter name → importance scores |

## Configuration

```yaml
elastic_weight_consolidator:
  lambda_ewc: 5000.0          # Regularization strength
  fisher_method: "diagonal"   # "diagonal" | "block_diagonal" | "kfac"
  online: false               # Use online (running) Fisher estimation
  gamma: 0.95                 # Online Fisher decay rate
  n_samples: 2000             # Samples for Fisher estimation
  normalize: true             # Normalize Fisher per-layer
```

## Integration Guide

### With ContinualOrchestrator (33.5)
```python
consolidator = ElasticWeightConsolidator(model, lambda_ewc=5000.0)
# After each task:
consolidator.compute_fisher(task_id, train_loader)
# During training on new task:
loss = task_loss + consolidator.penalty().penalty_loss
```

### With ReplayMemoryManager (33.3)
When combined with replay, reduce lambda_ewc (e.g., to 1000.0) since replay already provides forgetting protection.

## Testing

- Unit tests for Fisher computation accuracy (compare diagonal vs. full Fisher on small models)
- Integration tests: Split-MNIST 5-task continual learning benchmark
- Property tests: Fisher matrices are positive semi-definite
- Performance tests: Fisher computation within 2x forward-pass time

## References

- Kirkpatrick et al. (2017) — *Overcoming Catastrophic Forgetting in Neural Networks*
- Zenke et al. (2017) — *Continual Learning through Synaptic Intelligence*
- Aljundi et al. (2018) — *Memory Aware Synapses*
- Schwarz et al. (2018) — *Progress & Compress*
- Issue: [#691](https://github.com/web3guru888/asi-build/issues/691)
- Planning: [#690](https://github.com/web3guru888/asi-build/discussions/690)
