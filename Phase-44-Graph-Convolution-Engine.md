# Phase 44.1 — GraphConvolutionEngine

## Overview

The **GraphConvolutionEngine** implements the foundational message-passing framework for Graph Neural Networks, supporting GCN (Kipf & Welling 2017), GAT (Veličković et al. 2018), GraphSAGE (Hamilton et al. 2017), GIN (Xu et al. 2019), and the unified MPNN framework (Gilmer et al. 2017).

## Architecture

```
┌──────────────────────────────────────────────────┐
│          GraphConvolutionEngine                   │
│  ┌──────────────────┐  ┌───────────────────┐      │
│  │ MessagePassing    │  │ NeighborhoodSampler│    │
│  │ -GCNConv          │  │ -UniformSampler   │     │
│  │ -GATConv          │  │ -ImportanceSampler│     │
│  │ -SAGEConv         │  │ -LayerSampler     │     │
│  │ -GINConv          │  │                   │     │
│  └────────┬─────────┘  └────────┬──────────┘     │
│           │                      │                 │
│  ┌────────┴──────────────────────┴──────────┐     │
│  │      AggregationRegistry                 │     │
│  │  -MeanAgg  -MaxAgg  -SumAgg              │     │
│  │  -AttentionAgg  -LSTMAgg                 │     │
│  └──────────────────┬───────────────────────┘     │
│  ┌──────────────────┴───────────────────────┐     │
│  │      GraphBatchManager                   │     │
│  │  -COO/CSR/Dense batching                 │     │
│  │  -variable-size graph collation          │     │
│  └──────────────────────────────────────────┘     │
└──────────────────────────────────────────────────┘
```

## Convolution Methods

| Method | Aggregation | Attention | Expressiveness (WL) | Complexity |
|--------|------------|-----------|---------------------|------------|
| GCN | Normalized mean | ✗ | 1-WL | O(\|E\|d) |
| GAT | Attention-weighted | ✓ (multi-head) | 1-WL | O(\|E\|d + \|E\|H) |
| GraphSAGE | Sample + aggregate | ✗ | 1-WL | O(∏kᵢ · d) |
| GIN | Sum + MLP | ✗ | = 1-WL | O(\|E\|d) |

## Message-Passing Framework

```python
# Unified MPNN pattern (Gilmer et al. 2017)
for layer in gnn_layers:
    messages = layer.message(x[src], x[dst], edge_attr)  # m_{ij}
    aggregated = layer.aggregate(messages, dst_index)      # M_i = ⊕_{j∈N(i)} m_{ij}
    x = layer.update(x, aggregated)                        # h_i^{l+1} = φ(h_i^l, M_i)
```

## API Reference

| Method | Parameters | Returns |
|--------|-----------|---------|
| `forward(x, edge_index, edge_attr)` | Tensor, LongTensor, Optional[Tensor] | Tensor |
| `message(x_j, x_i, edge_attr)` | Tensor, Tensor, Optional[Tensor] | Tensor |
| `aggregate(messages, index)` | Tensor, LongTensor | Tensor |
| `update(x, aggregated)` | Tensor, Tensor | Tensor |
| `sample_neighbors(node_ids, num_samples)` | LongTensor, int | LongTensor |

## Configuration

```yaml
graph_convolution:
  layer_type: "GAT"  # GCN | GAT | SAGE | GIN
  num_layers: 3
  hidden_dim: 256
  num_heads: 8  # GAT only
  dropout: 0.1
  aggregation: "attention"  # mean | max | sum | attention | lstm
  batch_size: 32
  neighbor_samples: [25, 10]  # per-layer sampling (SAGE)
  sparse_format: "csr"  # coo | csr | dense
```

## References

- Kipf & Welling, "Semi-Supervised Classification with GCNs" (ICLR 2017)
- Veličković et al., "Graph Attention Networks" (ICLR 2018)
- Hamilton et al., "Inductive Representation Learning on Large Graphs" (NeurIPS 2017)
- Gilmer et al., "Neural Message Passing for Quantum Chemistry" (ICML 2017)
- Xu et al., "How Powerful are Graph Neural Networks?" (ICLR 2019)
