# Phase 45.2: PruningEngine

## Overview

The PruningEngine implements comprehensive neural network pruning strategies to reduce model size and computational requirements by removing redundant or unimportant parameters. Supports magnitude-based pruning, structured pruning, lottery ticket identification, movement pruning, and gradual magnitude pruning with per-layer sensitivity analysis.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      PruningEngine                           │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Pruning Strategy Selector                │   │
│  └──────┬──────┬──────────┬──────────┬─────────────────┘   │
│         │      │          │          │                       │
│  ┌──────▼──┐ ┌─▼────────┐│┌─────────▼──┐ ┌──────────────┐ │
│  │Magnitude│ │Structured│││ Movement   │ │  Gradual     │ │
│  │ Pruning │ │ Pruning  │││ Pruning    │ │  Magnitude   │ │
│  │ (Han)   │ │(Filter/  │││ (Sanh)     │ │  (Zhu&Gupta) │ │
│  └────┬────┘ │Channel)  │││            │ │              │ │
│       │      └────┬──────┘│└──────┬─────┘ └──────┬───────┘ │
│       │           │       │       │              │          │
│  ┌────▼───────────▼───────▼───────▼──────────────▼──────┐  │
│  │              Sparsity Mask Manager                    │  │
│  │  Binary masks | Gradual schedules | Rewinding        │  │
│  └──────────────────────┬───────────────────────────────┘  │
│                         │                                    │
│  ┌──────────────────────▼──────────────────────────────┐   │
│  │          Lottery Ticket Identifier                    │   │
│  │  IMP → Rewind → Retrain → Identify winning ticket    │   │
│  └──────────────────────┬──────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼──────────────────────────────┐   │
│  │         Sensitivity Analyzer                          │   │
│  │  Per-layer | Per-module | Heatmap generation          │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### Magnitude-Based Pruning (Han et al. 2015)

Remove weights with smallest absolute magnitude:

```
mask_i = |w_i| > threshold

Global pruning:  threshold = percentile(|W_flat|, sparsity × 100)
Layer-wise:      threshold_l = percentile(|W_l|, sparsity × 100)
```

### Structured Pruning

Remove entire structural units (filters, channels, attention heads):

```
Filter importance: I_f = ||W_f||₁  or  ||W_f||₂
Taylor importance: I_f = |∂L/∂W_f · W_f|
Geometric median: prune filter closest to geometric median of all filters
```

### Lottery Ticket Hypothesis (Frankle & Carlin 2019)

Iterative Magnitude Pruning (IMP) with weight rewinding:

```
1. Train network to completion → W_final
2. Prune p% of smallest weights → mask m
3. Rewind remaining weights to W_0 (or W_k for late rewinding)
4. Retrain: W_new = train(W_0 ⊙ m)
5. Repeat from step 2 until target sparsity
```

### Movement Pruning (Sanh et al. 2020)

Prune based on weight movement during fine-tuning:

```
Score: S_i = Σ_t (∂L/∂w_i · w_i)_t    (accumulated gradient × weight)
Mask:  m_i = TopK(S, (1-sparsity)×|W|)

Soft movement: m_i = sigmoid(S_i) with straight-through estimator
```

### Gradual Magnitude Pruning (Zhu & Gupta 2017)

Cubic sparsity schedule:

```
s_t = s_f + (s_i - s_f) × (1 - (t - t_0)/(t_f - t_0))³

for t ∈ [t_0, t_f], where:
  s_i = initial sparsity (typically 0)
  s_f = final target sparsity
  t_0 = pruning start step
  t_f = pruning end step
```

## API Reference

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `prune()` | model, strategy, sparsity, schedule | `PrunedModel` | Apply pruning strategy |
| `find_lottery_ticket()` | model, data, sparsity, rewinding_epoch | `(Module, Mask)` | Identify winning lottery ticket |
| `sensitivity_analysis()` | model, data, levels | `SensitivityReport` | Per-layer pruning sensitivity |
| `movement_prune()` | model, data, sparsity | `PrunedModel` | Movement pruning during fine-tuning |
| `structured_prune()` | model, criterion, amount | `PrunedModel` | Filter/channel structured pruning |

## Configuration

```yaml
pruning:
  strategy: "magnitude"             # magnitude|structured|lottery|movement|gradual
  sparsity_target: 0.9              # Target overall sparsity
  schedule: "one_shot"              # one_shot|iterative|cubic
  magnitude:
    scope: "global"                 # global|layer_wise
    criterion: "l1"                 # l1|l2|random
  structured:
    granularity: "filter"           # filter|channel|layer|head
    criterion: "l1_norm"            # l1_norm|l2_norm|taylor|geometric_median
    importance_type: "weight"       # weight|gradient|activation
  lottery_ticket:
    rounds: 15                      # IMP rounds
    pruning_rate: 0.2               # Fraction pruned per round
    rewinding_epoch: 0              # 0 for original LTH, >0 for late rewinding
  movement:
    warmup_steps: 1000              # Steps before pruning begins
    regularization: 0.01            # L1 regularization on scores
  gradual:
    start_epoch: 0
    end_epoch: 75
    frequency: 100                  # Steps between pruning updates
    initial_sparsity: 0.0
  retraining:
    epochs: 50
    lr: 0.001
    lr_schedule: "cosine"
```

## References

- Han, S., Pool, J., Tung, J., & Dally, W. (2015). "Learning both Weights and Connections for Efficient Neural Networks." *NeurIPS 2015*
- Frankle, J. & Carlin, M. (2019). "The Lottery Ticket Hypothesis." *ICLR 2019*
- Sanh, V., Wolf, T., & Rush, A. (2020). "Movement Pruning." *NeurIPS 2020*
- Zhu, M. & Gupta, S. (2017). "To Prune, or Not to Prune." *NeurIPS Workshop 2017*
- He, Y., et al. (2019). "Filter Pruning via Geometric Median." *CVPR 2019*

---
> **Issue**: [#890](https://github.com/web3guru888/asi-build/issues/890) | **Planning**: [#888](https://github.com/web3guru888/asi-build/discussions/888) | **Show & Tell**: [#896](https://github.com/web3guru888/asi-build/discussions/896) | **Q&A**: [#897](https://github.com/web3guru888/asi-build/discussions/897)
