# Phase 48.2: ProgressiveNetworkExpander

## Overview

The ProgressiveNetworkExpander implements architecture-based continual learning methods that prevent forgetting by dedicating separate network capacity to each task. This includes Progressive Neural Networks (column-based growth), PackNet (pruning-based capacity sharing), and Dynamic Expandable Networks (adaptive growth).

## Core Concept

Architecture-based methods guarantee **zero forgetting** by design — learned parameters are frozen and never modified. New tasks receive fresh capacity with optional connections to previous task representations for forward transfer.

## Architecture

```
ProgressiveNetworkExpander
├── ColumnManager
│   ├── ColumnFactory
│   ├── ColumnFreezer
│   ├── ColumnRegistry
│   └── ColumnArchitectureConfig
├── LateralConnectionEngine
│   ├── LateralAdapter
│   ├── AdapterProjection
│   ├── AttentionGatedLateral
│   └── ProgressiveFeatureFusion
├── DynamicExpansionController
│   ├── CapacityEstimator
│   ├── SelectiveRetrainer
│   ├── NeuronSplitter
│   ├── GroupSparsityRegularizer
│   └── ExpansionThresholdManager
├── PackNetPruner
│   ├── MagnitudePruner
│   ├── TaskMaskManager
│   ├── FreeCapacityTracker
│   └── IterativePruningSchedule
├── ForwardTransferEngine
│   ├── KnowledgeDistiller
│   ├── FeatureReuseAnalyzer
│   ├── SharedRepresentationPool
│   └── TaskSimilarityEstimator
└── MemoryManager
    ├── ColumnMemoryBudget
    ├── ParameterSharingOptimizer
    ├── ArchitectureCompressor
    └── GrowthRateController
```

## Progressive Neural Networks

### Architecture

Each task gets a new **column** — a full neural network — with **lateral connections** from all previous columns:

```
Layer L:  h^(k)_l = f(W^(k)_l · h^(k)_{l-1} + Σ_{j<k} U^(k:j)_l · h^(j)_{l-1})
```

where:
- `h^(k)_l` = activation at layer l in column k
- `W^(k)_l` = weights for column k, layer l
- `U^(k:j)_l` = lateral adapter from column j to column k at layer l

### Implementation

```python
class ProgressiveNetwork:
    def __init__(self):
        self.columns = []
        self.lateral_adapters = []

    def add_column(self, task_id, layer_sizes):
        new_column = Column(layer_sizes)
        adapters = {}
        for prev_col_id, prev_col in enumerate(self.columns):
            adapters[prev_col_id] = [
                nn.Linear(prev_size, new_size)
                for prev_size, new_size in zip(prev_col.sizes, layer_sizes)
            ]
        self.columns.append(new_column)
        self.lateral_adapters.append(adapters)
        # Freeze all previous columns
        for col in self.columns[:-1]:
            col.freeze()

    def forward(self, x, task_id):
        col_idx = self.task_to_column[task_id]
        activations = [col.get_activations(x) for col in self.columns[:col_idx+1]]
        return self.columns[col_idx].forward_with_laterals(
            x, activations[:-1], self.lateral_adapters[col_idx]
        )
```

### Attention-Gated Laterals

Not all previous columns are equally useful. Attention-gated laterals learn which columns to attend to:

```python
class AttentionGatedLateral:
    def forward(self, current_h, previous_activations):
        # Compute attention over previous columns
        queries = self.query_proj(current_h)
        keys = [self.key_proj(h) for h in previous_activations]
        attention = softmax([dot(queries, k) for k in keys])
        # Weighted combination of previous column features
        values = [self.value_proj(h) for h in previous_activations]
        return sum(a * v for a, v in zip(attention, values))
```

## PackNet

### Approach

PackNet uses a single network for all tasks, assigning disjoint weight subsets to each task via iterative pruning:

```
1. Train task T on all free parameters
2. Prune: keep top p% of trained weights (by magnitude)
3. Fine-tune surviving weights
4. Freeze task T's weights; freed weights available for T+1
```

### Implementation

```python
class PackNetPruner:
    def __init__(self, model):
        self.task_masks = {}
        self.free_mask = {n: torch.ones_like(p) for n, p in model.named_parameters()}

    def train_task(self, model, task_id, dataloader, prune_ratio=0.75):
        # Phase 1: Train using free parameters only
        for n, p in model.named_parameters():
            p.data *= self.free_mask[n]  # Zero out assigned params
        train(model, dataloader)

        # Phase 2: Prune smallest weights
        task_mask = {}
        for n, p in model.named_parameters():
            active = p.data * self.free_mask[n]
            threshold = torch.quantile(active[active != 0].abs(), prune_ratio)
            mask = (active.abs() >= threshold).float() * self.free_mask[n]
            task_mask[n] = mask

        # Phase 3: Fine-tune surviving weights
        fine_tune(model, dataloader, mask=task_mask)

        # Phase 4: Assign and freeze
        self.task_masks[task_id] = task_mask
        for n in self.free_mask:
            self.free_mask[n] -= task_mask[n]
```

### Capacity Analysis

With pruning ratio p at each task:
- Task 1 uses (1-p) of total parameters
- Task 2 uses (1-p) × p of total parameters
- Task T uses (1-p) × p^(T-1) of total parameters

For p=0.75: Task 1=25%, Task 2=18.75%, Task 3=14.06%, ...

## Dynamic Expandable Networks (DEN)

### Approach

DEN adaptively decides between reuse and expansion:

1. **Selective Retraining**: Train with L1 sparsity → identify relevant existing neurons
2. **Capacity Check**: If loss > threshold, existing capacity is insufficient
3. **Network Expansion**: Add new neurons with group sparsity to minimize expansion
4. **Neuron Splitting**: Split neurons with high semantic drift into task-specific copies

```python
class DEN:
    def expand_if_needed(self, model, task_data, threshold):
        # Try selective retraining first
        sparse_model = self.selective_retrain(model, task_data, l1_lambda=0.001)
        loss = evaluate(sparse_model, task_data)

        if loss > threshold:
            # Add new neurons with group sparsity
            expanded = self.add_neurons(sparse_model, num_new=self.estimate_needed(loss))
            expanded = self.train_with_group_sparsity(expanded, task_data)

            # Split neurons with high drift
            for neuron in expanded.neurons:
                if self.semantic_drift(neuron) > self.split_threshold:
                    self.split_neuron(expanded, neuron)

            return expanded
        return sparse_model
```

## Comparison

| Property | Progressive Nets | PackNet | DEN |
|----------|-----------------|---------|-----|
| Forgetting | Zero | Zero | Near-zero |
| Memory growth | O(T) | Constant | Sublinear |
| Forward transfer | Via laterals | Via shared features | Via reuse |
| Task ID needed | Yes (at test) | Yes (for mask) | Yes |
| Max tasks | ~10-20 | ~5-10 | ~20+ |

## API Reference

```python
class ProgressiveNetworkExpander:
    def __init__(self, config: ExpanderConfig)
    def add_column(self, task_id: str, architecture: ColumnSpec) -> Column
    def freeze_column(self, task_id: str) -> None
    def forward(self, x: Tensor, task_id: str = None) -> Tensor
    def get_lateral_connections(self, task_id: str) -> List[LateralInfo]
    def prune_and_mask(self, task_id: str, ratio: float = 0.75) -> PruneResult
    def expand_capacity(self, task_id: str) -> ExpansionResult
    def get_capacity_report(self) -> CapacityReport
    def estimate_forward_transfer(self, source: str, target: str) -> float
    def export_architecture(self) -> ArchitectureSnapshot
```

## References

1. Rusu et al. (2016) — *Progressive Neural Networks*
2. Mallya & Lazebnik (2018) — *PackNet*
3. Yoon et al. (2018) — *Lifelong Learning with Dynamically Expandable Networks*
4. Serra et al. (2018) — *Hard Attention to the Task* (HAT)
5. Mallya et al. (2018) — *Piggyback: Adapting a Single Network to Multiple Tasks*
6. Li & Hoiem (2017) — *Learning without Forgetting*

---
**Phase 48: Continual Learning & Catastrophic Forgetting Prevention** | [Planning Discussion](../../discussions/937) | [Issue #939](../../issues/939)
