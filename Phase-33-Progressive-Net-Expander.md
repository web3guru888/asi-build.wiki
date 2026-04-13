# Phase 33.2 — ProgressiveNetExpander

> Dynamic capacity allocation via lateral connections for continual learning

## Overview

The ProgressiveNetExpander implements progressive neural network expansion strategies that grow model capacity as new tasks arrive. Each task receives a dedicated column (sub-network) with lateral connections to all previous columns, enabling positive forward transfer while completely preventing forgetting through column freezing. This approach, inspired by Rusu et al. (2016), trades increased parameter count for zero-forgetting guarantees.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                 ProgressiveNetExpander                     │
│                                                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐         │
│  │  Column 0   │  │  Column 1   │  │  Column N   │         │
│  │  (frozen)   │  │  (frozen)   │  │  (active)   │  ...    │
│  │  Task A     │  │  Task B     │  │  Task N     │         │
│  └──────┬─────┘  └──────┬─────┘  └──────┬─────┘         │
│         │               │               │               │
│         │    Lateral     │    Lateral     │               │
│         └──────────────►├──────────────►│               │
│                         └──────────────►│               │
│                                         │               │
│  ┌──────────────────────────────────────┴─────────────┐  │
│  │              Column Manager                        │  │
│  │  • Expansion policy (always / similarity / budget) │  │
│  │  • Capacity tracking & budget enforcement          │  │
│  │  • Column pruning (magnitude-based)                │  │
│  │  • Architecture search for new columns             │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

## API Reference

### `ProgressiveNetExpander`

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `__init__` | `base_model, expansion_policy, max_columns, lateral_type, ...` | `None` | Initialize expander |
| `expand` | `task_id, task_spec` | `ExpansionReport` | Add new column for task |
| `forward` | `x, task_id` | `Tensor` | Forward pass through task's column |
| `prune_column` | `col_id, sparsity` | `int` | Prune column, return params removed |
| `freeze_column` | `col_id` | `None` | Freeze a column's parameters |
| `get_registry` | — | `List[ColumnInfo]` | All column metadata |

### `LateralAdapter`

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `__init__` | `in_features, out_features, adapter_type` | `None` | Create adapter |
| `forward` | `source, target` | `Tensor` | Transform source representation |

### Data Classes

| Class | Fields | Description |
|-------|--------|-------------|
| `ColumnInfo` | `column_id, task_id, param_count, frozen, lateral_sources, architecture` | Column metadata |
| `ExpansionReport` | `column_added, total_columns, total_params, capacity_usage_pct, forward_transfer_scores` | Expansion result |

## Configuration

```yaml
progressive_net_expander:
  expansion_policy: "similarity_threshold"   # "always" | "similarity_threshold" | "capacity_budget"
  max_columns: 50
  lateral_type: "adapter"                    # "linear" | "attention" | "adapter"
  similarity_threshold: 0.7
  max_total_params: 500000000
  pruning_sparsity: 0.5
```

## Integration Guide

### With ContinualOrchestrator (33.5)
```python
expander = ProgressiveNetExpander(base_model, expansion_policy="similarity_threshold")
# For each new task:
report = expander.expand(task_id, task_spec)
# Training uses expander.forward(x, task_id)
# After training, optionally prune:
expander.prune_column(report.column_added.column_id, sparsity=0.5)
```

### With ElasticWeightConsolidator (33.1)
EWC can be applied within active (unfrozen) columns, providing additional protection during training before the column is frozen.

## Testing

- Unit tests for column expansion and lateral connection creation
- Integration tests: forward transfer measurement on Permuted-MNIST
- Property tests: frozen columns have zero gradient after expansion
- Capacity tests: budget enforcement under rapid expansion

## References

- Rusu et al. (2016) — *Progressive Neural Networks*
- Mallya & Lazebnik (2018) — *PackNet*
- Yoon et al. (2018) — *Lifelong Learning with Dynamically Expandable Networks*
- Issue: [#692](https://github.com/web3guru888/asi-build/issues/692)
- Planning: [#690](https://github.com/web3guru888/asi-build/discussions/690)
