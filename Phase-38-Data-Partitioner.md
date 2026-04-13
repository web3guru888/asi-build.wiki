# Phase 38.4 — DataPartitioner

## Overview

The **DataPartitioner** handles data distribution across federated clients, supporting IID and non-IID partitioning strategies. Implements Dirichlet-based label skew (Hsu et al. 2019), quantity skew, feature skew, and realistic heterogeneous data scenarios.

## Architecture

```
┌──────────────────────────────────────────────┐
│            DataPartitioner                   │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ IIDPartitioner   │  │ NonIIDPartitioner│   │
│  │ -uniform_split   │  │ -dirichlet(α)   │   │
│  │ -stratified      │  │ -label_quantity  │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     HeterogeneitySimulator         │      │
│  │  -feature_skew                     │      │
│  │  -concept_drift                    │      │
│  │  -quantity_imbalance               │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     PartitionAnalyzer              │      │
│  │  -label_distribution_viz           │      │
│  │  -EMD_distance                     │      │
│  │  -heterogeneity_score              │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Hsu et al., "Measuring the Effects of Non-IID Data Distribution" (NeurIPS-W 2019)
- Li et al., "Federated Learning on Non-IID Data Silos: A Survey" (IEEE TKDE 2022)
