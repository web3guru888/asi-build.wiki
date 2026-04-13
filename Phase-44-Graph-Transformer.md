# Phase 44.3 — GraphTransformer

## Overview

The **GraphTransformer** extends standard transformer architecture to graph-structured data, implementing Graphormer (Ying et al. 2021) with centrality/spatial/edge encodings, spectral attention with Laplacian eigenvectors (Dwivedi & Bresson 2020), and linear-complexity variants for large graphs.

## Architecture

```
┌──────────────────────────────────────────────────┐
│             GraphTransformer                      │
│  ┌──────────────────┐  ┌───────────────────┐      │
│  │ PositionalEncoding│  │ GraphAttention   │      │
│  │ -LaplacianPE      │  │ -MultiHeadAttn   │      │
│  │ -RandomWalkPE     │  │ -EdgeFeatureGate │      │
│  │ -CentralityEnc   │  │ -VirtualNode     │      │
│  │ -SpatialEnc      │  │ -FeedForward     │      │
│  └────────┬─────────┘  └────────┬──────────┘     │
│           │                      │                 │
│  ┌────────┴──────────────────────┴──────────┐     │
│  │      LinearGraphAttention                │     │
│  │  -Performer  -Linformer  -Exphormer      │     │
│  └──────────────────┬───────────────────────┘     │
│  ┌──────────────────┴───────────────────────┐     │
│  │      ReadoutModule                       │     │
│  │  -CLS token  -Mean  -Attention readout   │     │
│  └──────────────────────────────────────────┘     │
└──────────────────────────────────────────────────┘
```

## Positional Encoding Comparison

| Encoding | Type | Dimension | Captures |
|----------|------|-----------|----------|
| Laplacian PE | Spectral | k eigenvectors | Global structure |
| Random Walk PE | Structural | k-step landing probs | Local structure |
| Centrality | Node property | in/out degree | Node importance |
| Spatial | Pairwise | shortest path dist | Relative position |

## Attention Complexity

| Variant | Complexity | Graph Bias | Best For |
|---------|-----------|------------|----------|
| Full Graphormer | O(n²d) | Centrality + spatial + edge | Small-medium graphs |
| Performer | O(nd²) | Random features | Large graphs |
| Exphormer | O(n·k·d) | Expander sparse | Very large graphs |

## Configuration

```yaml
graph_transformer:
  num_layers: 12
  hidden_dim: 768
  num_heads: 12
  pe_type: "laplacian"  # laplacian | random_walk | none
  pe_dim: 20
  use_centrality_encoding: true
  use_spatial_encoding: true
  max_path_distance: 5
  attention_type: "full"  # full | performer | exphormer
  virtual_node: true
  readout: "cls"  # cls | mean | attention
```

## References

- Ying et al., "Do Transformers Really Perform Bad for Graph Representation?" (NeurIPS 2021)
- Dwivedi & Bresson, "Benchmarking Graph Neural Networks" (JMLR 2020)
- Rampášek et al., "Recipe for a General, Powerful, Scalable Graph Transformer" (NeurIPS 2022)
- Kreuzer et al., "Rethinking Graph Transformers with Spectral Attention" (NeurIPS 2021)
- Shirzad et al., "Exphormer: Sparse Transformers for Graphs" (ICML 2023)
