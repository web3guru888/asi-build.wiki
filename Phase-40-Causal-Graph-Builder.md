# Phase 40.1 — CausalGraphBuilder

## Overview

The **CausalGraphBuilder** implements causal structure discovery and DAG construction following Pearl's Structural Causal Models (2009), the PC algorithm (Spirtes et al. 2000), and modern continuous optimization approaches (NOTEARS, Zheng et al. 2018).

## Architecture

```
┌──────────────────────────────────────────────┐
│          CausalGraphBuilder                  │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ ConstraintBased  │  │ ScoreBased      │   │
│  │ -PC algorithm    │  │ -GES            │   │
│  │ -FCI             │  │ -NOTEARS        │   │
│  │ -RFCI            │  │ -DAG-GNN        │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     DAGValidator                   │      │
│  │  -acyclicity_check                 │      │
│  │  -d_separation_test                │      │
│  │  -markov_equivalence               │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     CausalGraphStore               │      │
│  │  -adjacency_matrix                 │      │
│  │  -edge_types (→, ↔, ○)             │      │
│  │  -confidence_scores                │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Pearl, "Causality: Models, Reasoning, and Inference" (Cambridge, 2nd ed. 2009)
- Spirtes et al., "Causation, Prediction, and Search" (MIT Press, 2nd ed. 2000)
- Zheng et al., "DAGs with NO TEARS: Continuous Optimization for Structure Learning" (NeurIPS 2018)
