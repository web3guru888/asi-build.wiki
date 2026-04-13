# Phase 44.2 — RelationalReasoner

## Overview

The **RelationalReasoner** implements multi-relational reasoning over heterogeneous graphs, combining Relation Networks (Santoro et al. 2017) for pairwise relational reasoning, Relational Graph Convolutional Networks (R-GCN, Schlichtkrull et al. 2018) for typed-edge knowledge graphs, and Interaction Networks (Battaglia et al. 2016) for physics-style reasoning.

## Architecture

```
┌──────────────────────────────────────────────────┐
│            RelationalReasoner                     │
│  ┌──────────────────┐  ┌───────────────────┐      │
│  │ RelationNetwork   │  │ RelationalGCN    │      │
│  │ -ObjectEncoder    │  │ -BasisDecomp     │      │
│  │ -RelationMLP g_θ  │  │ -BlockDiagonal   │      │
│  │ -Aggregation f_φ  │  │ -EdgeTypeRouter  │      │
│  └────────┬─────────┘  └────────┬──────────┘     │
│           │                      │                 │
│  ┌────────┴──────────────────────┴──────────┐     │
│  │      InteractionNetwork                  │     │
│  │  -ObjectModel  -RelationModel            │     │
│  │  -GlobalModel  -Effect aggregation       │     │
│  └──────────────────┬───────────────────────┘     │
│  ┌──────────────────┴───────────────────────┐     │
│  │      RelationalMemoryBank                │     │
│  │  -TripletStore (h, r, t)                 │     │
│  │  -TransE / RotatE / ComplEx              │     │
│  │  -LinkPredictor                          │     │
│  └──────────────────────────────────────────┘     │
└──────────────────────────────────────────────────┘
```

## Relational Reasoning Methods

| Method | Input Type | Reasoning Style | Scalability |
|--------|-----------|----------------|-------------|
| Relation Network | Object pairs | All-pairs pairwise | O(n²) |
| R-GCN | Knowledge graph | Type-specific message passing | O(\|E\|·R·d) |
| Interaction Network | Physics graph | Object-relation-global | O(\|E\| + \|V\|) |
| HAN | Heterogeneous graph | Metapath attention | O(\|E\|·P) |

## Knowledge Graph Embedding Scores

| Method | Score Function | Relation Modeling |
|--------|---------------|-------------------|
| TransE | -‖h + r - t‖ | Translation |
| RotatE | -‖h ∘ r - t‖ | Rotation in complex space |
| ComplEx | Re(⟨h, r, t̄⟩) | Complex bilinear |
| DistMult | ⟨h, r, t⟩ | Diagonal bilinear |

## Configuration

```yaml
relational_reasoner:
  mode: "rgcn"  # relation_net | rgcn | interaction_net | han
  num_relations: 50
  basis_decomposition: 30  # R-GCN basis count
  embedding_dim: 200
  kg_score: "rotate"  # transe | rotate | complex | distmult
  metapaths: ["author-paper-author", "paper-venue-paper"]  # HAN
```

## References

- Santoro et al., "A Simple Neural Network Module for Relational Reasoning" (NeurIPS 2017)
- Schlichtkrull et al., "Modeling Relational Data with GCNs" (ESWC 2018)
- Battaglia et al., "Interaction Networks for Learning about Objects, Relations and Physics" (NeurIPS 2016)
- Bordes et al., "Translating Embeddings for Modeling Multi-relational Data" (NeurIPS 2013)
- Sun et al., "RotatE: Knowledge Graph Embedding by Relational Rotation" (ICLR 2019)
