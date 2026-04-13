# Phase 43.1 — SearchSpaceDesigner

## Overview

The **SearchSpaceDesigner** defines and manages neural architecture search spaces, supporting cell-based (Zoph et al. 2018), macro (Zoph & Le 2017), and hierarchical (Liu et al. 2018) search space representations with configurable operation sets and topology constraints.

## Architecture

```
┌──────────────────────────────────────────────┐
│        SearchSpaceDesigner                   │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ CellSearchSpace  │  │ MacroSearchSpace│   │
│  │ -normal_cell     │  │ -layer_types    │   │
│  │ -reduction_cell  │  │ -skip_connects  │   │
│  │ -operation_set   │  │ -width/depth    │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     HierarchicalSpace              │      │
│  │  -motif_level                      │      │
│  │  -cell_level                       │      │
│  │  -network_level                    │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     ConstraintChecker              │      │
│  │  -FLOPs_budget                     │      │
│  │  -latency_constraint               │      │
│  │  -memory_limit                     │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Zoph & Le, "Neural Architecture Search with Reinforcement Learning" (ICLR 2017)
- Liu et al., "Hierarchical Representations for Efficient Architecture Search" (ICLR 2018)
- Elsken et al., "Neural Architecture Search: A Survey" (JMLR 2019)
