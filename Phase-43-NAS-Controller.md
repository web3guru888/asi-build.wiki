# Phase 43.2 — NASController

## Overview
The NASController implements state-of-the-art neural architecture search algorithms: DARTS differentiable search, ENAS weight-sharing, ProxylessNAS hardware-aware search, and one-shot supernet training. It efficiently explores search spaces to discover optimal architectures under resource constraints.

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                       NASController                          │
├────────────┬────────────┬──────────────┬─────────────────────┤
│   DARTS    │   ENAS     │ ProxylessNAS │  One-Shot Engine    │
│   Engine   │   Engine   │   Engine     │                     │
├────────────┼────────────┼──────────────┼─────────────────────┤
│ Bi-level   │ Parameter  │ Hardware     │ Supernet training   │
│ optim      │ sharing    │ latency      │ Path sampling       │
│ α/w update │ Controller │ Differentiable│ Fair sampling      │
│ Gumbel-    │ LSTM/RL    │ pruning      │ Progressive shrink │
│ softmax    │ Reward     │ Mobile-aware │ Subnet extraction  │
└────────────┴────────────┴──────────────┴─────────────────────┘
```

## NAS Algorithms

### DARTS (Differentiable Architecture Search)
**Reference**: Liu et al. (2019)

DARTS relaxes the discrete search space to be continuous, enabling gradient-based optimization:

**Bi-level optimization**:
- Outer loop: Update architecture parameters α on validation loss
- Inner loop: Update network weights w on training loss

**Key features**:
- First-order and second-order (Hessian) approximation
- Gumbel-Softmax for stochastic discretization
- Temperature annealing for smooth→discrete transition
- Skip-connection regularization to prevent collapse

### ENAS (Efficient NAS)
**Reference**: Pham et al. (2018)

ENAS uses weight sharing to dramatically reduce search cost:
- **Controller**: LSTM that generates architecture decisions
- **Shared weights**: All candidate architectures share parameters
- **REINFORCE**: Policy gradient updates for the controller
- **Reward**: Validation accuracy of sampled architecture

### ProxylessNAS
**Reference**: Cai et al. (2019)

Hardware-aware NAS that directly optimizes for target hardware:
- **Latency lookup tables** — per-operation latency on target hardware
- **Differentiable latency** — latency as a differentiable loss term
- **Path binarization** — memory-efficient training via binary masks
- **Multi-objective** — Pareto-optimal accuracy-latency trade-offs

### One-Shot NAS
Supernet-based approach for efficient architecture evaluation:
- **Supernet training** — train a single overparameterized network
- **Fair path sampling** — uniform sampling ensures all paths are trained equally
- **Progressive shrinking** (OFA, Cai et al., 2020) — elastic kernel/depth/width
- **Subnet extraction** — extract and evaluate specific architectures without retraining

## Search Process

```
1. Define search space (via SearchSpaceDesigner)
2. Initialize supernet / architecture parameters
3. Iteratively:
   a. Sample / derive candidate architectures
   b. Evaluate on proxy task or shared weights
   c. Update search policy (gradients or RL)
4. Derive final discrete architecture
5. Retrain from scratch (recommended for DARTS)
6. Return best architecture + trained weights
```

## Multi-Objective Search

The NASController supports multi-objective optimization:
- **Accuracy** — primary performance metric
- **Latency** — inference time on target hardware
- **Parameters** — model size for deployment
- **FLOPs** — computational cost
- **Memory** — activation memory during inference

Pareto front tracking identifies non-dominated solutions.

## Academic References
- Liu et al. (2019) — DARTS: Differentiable Architecture Search
- Pham et al. (2018) — Efficient NAS via Parameter Sharing
- Cai et al. (2019) — ProxylessNAS: Direct NAS on Target Task and Hardware
- Cai et al. (2020) — Once-for-All: Train One Network, Specialize for Efficient Deployment
- Real et al. (2019) — Regularized Evolution for Image Classifier Architecture Search

## Related
- **Issue**: [#858](https://github.com/web3guru888/asi-build/issues/858)
- **Discussions**: [S&T #864](https://github.com/web3guru888/asi-build/discussions/864) · [Q&A #865](https://github.com/web3guru888/asi-build/discussions/865)
- **Previous**: [Phase 43.1 — Search Space Designer](Phase-43-Search-Space-Designer)
- **Next**: [Phase 43.3 — Hyperparameter Tuner](Phase-43-Hyperparameter-Tuner)
