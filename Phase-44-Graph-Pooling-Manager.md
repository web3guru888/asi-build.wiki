# Phase 44.4 — GraphPoolingManager

## Overview

The **GraphPoolingManager** implements hierarchical graph pooling for learning graph-level representations through progressive coarsening. Supports DiffPool (Ying et al. 2018), SAGPool (Lee et al. 2019), MinCutPool (Bianchi et al. 2020), and Graph U-Net architectures.

## Architecture

```
┌──────────────────────────────────────────────────┐
│           GraphPoolingManager                     │
│  ┌──────────────────┐  ┌───────────────────┐      │
│  │ DiffPool          │  │ TopKPooling      │      │
│  │ -ClusterAssigner  │  │ -SAGPool         │      │
│  │ -FeatureAgg       │  │ -TopKPool        │      │
│  │ -AdjCoarsener     │  │ -ASAPool         │      │
│  └────────┬─────────┘  └────────┬──────────┘     │
│           │                      │                 │
│  ┌────────┴──────────────────────┴──────────┐     │
│  │      SpectralPooling                     │     │
│  │  -MinCutPool  -GraclusPool  -LouvasPool  │     │
│  └──────────────────┬───────────────────────┘     │
│  ┌──────────────────┴───────────────────────┐     │
│  │      GlobalPooling                       │     │
│  │  -Mean  -Max  -Add  -Attention  -Set2Set │     │
│  └──────────────────┬───────────────────────┘     │
│  ┌──────────────────┴───────────────────────┐     │
│  │      HierarchicalEncoder                 │     │
│  │  -GraphUNet  -CascadePooler              │     │
│  └──────────────────────────────────────────┘     │
└──────────────────────────────────────────────────┘
```

## Pooling Method Comparison

| Method | Type | Ratio | Learned | Graph Structure |
|--------|------|-------|---------|-----------------|
| DiffPool | Soft clustering | Fixed | ✓ (GNN) | Preserved (coarsened) |
| SAGPool | Top-k selection | Fixed | ✓ (attention) | Subgraph |
| MinCutPool | Spectral | Fixed | ✓ (MLP) | Spectrally optimal |
| Global Mean | Flat readout | N→1 | ✗ | Lost |
| Set2Set | Sequential | N→1 | ✓ (LSTM) | Partially preserved |

## Regularization Losses

| Loss | Purpose | Formula |
|------|---------|---------|
| Assignment Entropy | Sharp clusters | H(S) = -Σ s log s |
| Link Prediction | Structure preservation | ‖SS^T - A‖_F |
| MinCut | Spectral quality | -Tr(S^T A S) / Tr(S^T D S) |
| Orthogonality | Balanced clusters | ‖S^T S/n - I/k‖_F |

## Configuration

```yaml
graph_pooling:
  method: "diffpool"  # diffpool | sagpool | mincutpool | topk
  pool_ratio: 0.5
  num_pool_layers: 3
  global_readout: "attention"  # mean | max | add | attention | set2set
  regularization:
    entropy_weight: 1.0
    link_pred_weight: 1.0
```

## References

- Ying et al., "Hierarchical Graph Representation Learning with DiffPool" (NeurIPS 2018)
- Lee et al., "Self-Attention Graph Pooling" (ICML 2019)
- Bianchi et al., "Spectral Clustering with GNNs for Graph Pooling" (ICML 2020)
- Gao & Ji, "Graph U-Nets" (ICML 2019)
