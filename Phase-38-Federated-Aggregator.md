# Phase 38.1 — FederatedAggregator

## Overview

The **FederatedAggregator** implements federated learning aggregation strategies following McMahan et al. (2017) FedAvg, Li et al. (2020) FedProx, and advanced aggregation schemes including FedMA, FedNova, and scaffold. Handles heterogeneous client updates with weighted averaging and robustness to Byzantine clients.

## Architecture

```
┌──────────────────────────────────────────────┐
│          FederatedAggregator                 │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ FedAvg           │  │ FedProx         │   │
│  │ -weighted_avg()  │  │ -proximal_term  │   │
│  │ -sample_clients()│  │ -μ parameter    │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │       RobustAggregator             │      │
│  │  -Krum  -TrimmedMean  -Median      │      │
│  │  -BulyanAggregator                 │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     ModelDeltaCompressor           │      │
│  │  -TopK sparsification              │      │
│  │  -Quantization  -SignSGD           │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Aggregation Methods

| Method | Formula | Robustness | Communication |
|--------|---------|-----------|---------------|
| FedAvg | w = Σ(nₖ/n)·wₖ | None | Full model |
| FedProx | + μ/2‖w-w_t‖² | Heterogeneity | Full model |
| Krum | argmin Σ d(wᵢ,wⱼ) | Byzantine | Full model |
| TrimmedMean | trim(β)·mean | Byzantine | Full model |

## References

- McMahan et al., "Communication-Efficient Learning of Deep Networks" (AISTATS 2017)
- Li et al., "Federated Optimization in Heterogeneous Networks" (MLSys 2020)
- Blanchard et al., "Machine Learning with Adversaries: Byzantine Tolerant Gradient Descent" (NeurIPS 2017)
