# Phase 43.1 — SearchSpaceDesigner

## Overview

The **SearchSpaceDesigner** defines and manages the architecture search spaces for ASI-Build's AutoML pipeline. It supports cell-based (Zoph et al. 2018), macro (Baker et al. 2017), and hierarchical (Liu et al. 2018) search space designs, providing structured representations of candidate architectures that balance expressiveness with tractability.

## Architecture

```
┌──────────────────────────────────────────────┐
│         SearchSpaceDesigner                  │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ CellSpace     │  │ MacroSpace      │       │
│  │ -normal_cell  │  │ -layer_types    │       │
│  │ -reduction_cel│  │ -skip_connect   │       │
│  │ -operations   │  │ -depth_search   │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       HierarchicalSpace            │      │
│  │  -motifs  -sub_graphs  -templates  │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     SpaceAnalyzer                  │      │
│  │  -size_estimate  -connectivity     │      │
│  │  -redundancy  -expressiveness      │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Search Space Types

| Type | Granularity | Size | Encoding | Reference |
|------|-----------|------|----------|-----------|
| Cell-based | Operation + connection per node | ~10^18 | DAG adjacency + ops | Zoph et al. (2018) |
| Macro | Layer type + hyperparams | ~10^12 | Sequential/branching | Baker et al. (2017) |
| Hierarchical | Nested motifs at multiple levels | ~10^20 | Tree of sub-graphs | Liu et al. (2018) |
| One-shot (supernet) | Weight-sharing over all candidates | Continuous | Architecture params | Liu et al. (2019) |
| Hardware-aware | Ops filtered by target latency | ~10^15 | Latency-constrained | Wu et al. (2019) |

## Supported Operations

| Category | Operations | Parameters |
|----------|-----------|-----------|
| Convolution | 3×3 conv, 5×5 conv, dilated conv | kernel_size, dilation, groups |
| Pooling | max pool, avg pool, global avg | kernel_size, stride |
| Skip | identity, zero (none) | — |
| Normalization | batch norm, layer norm, group norm | — |
| Activation | ReLU, GELU, Swish, Mish | — |
| Attention | self-attention, cross-attention | heads, dim |
| Special | depthwise separable, squeeze-excite, MBConv | expansion_ratio |

## API Summary

```python
class SearchSpaceDesignerProtocol(Protocol):
    async def create_cell_space(operations, num_nodes, config) -> CellSearchSpace
    async def create_macro_space(layer_types, depth_range, config) -> MacroSearchSpace
    async def create_hierarchical_space(levels, config) -> HierarchicalSearchSpace
    async def sample_architecture(space, config) -> Architecture
    async def encode_architecture(arch) -> ArchitectureEncoding
    async def decode_architecture(encoding, space) -> Architecture
    async def estimate_space_size(space) -> int
    async def analyze_space(space) -> SpaceAnalysis
```

## Configuration

```python
@dataclass(frozen=True)
class SearchSpaceConfig:
    space_type: str = "cell"          # cell | macro | hierarchical | one_shot
    operations: list[str] = ("conv3x3", "conv5x5", "sep_conv3x3", "sep_conv5x5", "max_pool", "avg_pool", "identity", "zero")
    num_nodes: int = 7                # nodes per cell
    num_cells: int = 20               # cells in network
    reduction_cells: list[int] = (6, 13)  # positions of reduction cells
    stem_channels: int = 36
    max_depth: int = 20               # macro space max layers
    hardware_target: str = "none"     # none | gpu | mobile | edge
    latency_constraint_ms: float = 0.0
```

## Integration Points

- **Phase 43.2 NASController** — search space exploration
- **Phase 43.4 PipelineAssembler** — architecture in pipeline context
- **Phase 43.5 AutoMLOrchestrator** — space design automation

## References

- Zoph et al. (2018) — *Learning Transferable Architectures for Scalable Image Recognition* (NASNet)
- Liu et al. (2018) — *Hierarchical Representations for Efficient Architecture Search*
- Liu et al. (2019) — *DARTS: Differentiable Architecture Search*
- Elsken et al. (2019) — *Neural Architecture Search: A Survey*

## Related

- Issue: [#857](https://github.com/web3guru888/asi-build/issues/857)
- Show & Tell: [#862](https://github.com/web3guru888/asi-build/discussions/862)
- Q&A: [#863](https://github.com/web3guru888/asi-build/discussions/863)
- Planning: [#856](https://github.com/web3guru888/asi-build/discussions/856)
