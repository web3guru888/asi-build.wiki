# Phase 60.3 — AttentionOptimizer

## Overview

The AttentionOptimizer implements hardware-aware attention computation strategies for efficient inference. Centered on Dao et al.'s FlashAttention algorithm, it provides IO-aware exact attention, multi-query/grouped-query attention variants, and sparse attention patterns for long-context processing with minimal memory overhead.

## Architecture

```
AttentionOptimizer
├── FlashAttentionEngine (tiled IO-aware attention)
├── GQAConverter (MHA → MQA/GQA conversion)
├── LinearAttentionModule (Performer, ELU feature maps)
├── SparsePatternManager (sliding window, global, random)
├── KernelSelector (hardware-specific kernel dispatch)
└── AttentionProfiler (benchmarking and config selection)
```

## Core Components

### FlashAttention Integration

IO-aware exact attention with optimal memory:

- **Tiling strategy**: Attention computed in SRAM-sized tiles, O(N) HBM memory
- **FlashAttention-2**: Improved parallelism across sequence length and batch dimensions
- **FlashDecoding**: Split-K attention for long-context decode steps
- **Kernel selection**: Automatic dispatch based on head dimension, sequence length, GPU arch
- **Backward pass**: Memory-efficient gradient computation without materializing attention matrix

### Multi-Query & Grouped-Query Attention

KV head reduction strategies:

| Variant | Query Heads | KV Heads | KV Cache Savings | Quality |
|---------|------------|----------|-------------------|---------|
| MHA | H | H | 1x (baseline) | Baseline |
| GQA-4 | H | H/4 | 4x | ~99.5% |
| GQA-8 | H | H/8 | 8x | ~99% |
| MQA | H | 1 | Hx | ~98% |

- **Conversion pipeline**: Pretrained MHA model → GQA with mean-pooled KV projections
- **Fine-tuning**: Optional short fine-tune to recover quality after conversion
- **Inference benefit**: Proportional reduction in KV cache memory and bandwidth

### Linear Attention Alternatives

Sub-quadratic attention for extremely long contexts:

- **Performer**: Random orthogonal features approximating softmax kernel
- **Linear Transformers**: ELU(x)+1 feature map for causal attention
- **Hybrid attention**: Softmax for local window + linear for global context
- **Quality monitoring**: Automatic fallback to softmax when approximation error exceeds threshold

### Sparse Attention Patterns

Structured sparsity for long sequences:

- **Sliding window**: Each token attends to W nearest neighbors
- **Longformer**: Sliding window + global attention tokens for special positions
- **BigBird**: Random + window + global (provably Turing complete)
- **Block-sparse**: Configurable block-level sparsity masks
- **Dynamic sparsity**: Attention patterns adapted per-input based on content

## API Reference

```typescript
interface AttentionConfig {
  algorithm: 'flash' | 'flash2' | 'flashdecoding' | 'standard' | 'linear';
  headType: 'mha' | 'mqa' | 'gqa';
  gqaGroups?: number;
  sparsePattern?: 'dense' | 'sliding' | 'longformer' | 'bigbird' | 'block_sparse';
  windowSize?: number;
  globalTokenIndices?: number[];
  blockSize: number;
  causal: boolean;
}

interface AttentionOptimizer {
  computeAttention(Q: Tensor, K: Tensor, V: Tensor, config: AttentionConfig): Tensor;
  convertToGQA(model: Model, numGroups: number): Model;
  profileAttention(seqLengths: number[], configs: AttentionConfig[]): ProfileResults;
  selectOptimalConfig(hardware: HardwareSpec, constraints: LatencyConstraints): AttentionConfig;
  getKernelInfo(): KernelCapabilities;
}
```

## Performance Characteristics

| Metric | Target | Notes |
|--------|--------|-------|
| Memory (FlashAttention) | O(N) | vs O(N²) for standard attention |
| Speedup (FlashAttention-2) | 2-4x | vs PyTorch standard attention |
| GQA memory savings | 4-8x | KV cache reduction |
| Sparse attention (32K ctx) | 5-10x | vs dense attention |
| Kernel dispatch overhead | < 10μs | Automatic selection |

## References

- Dao et al. — *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness*
- Dao — *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning*
- Shazeer — *Fast Transformer Decoding: One Write-Head is All You Need*
- Ainslie et al. — *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints*
- Choromanski et al. — *Rethinking Attention with Performers*
- Beltagy et al. — *Longformer: The Long-Document Transformer*
- Zaheer et al. — *Big Bird: Transformers for Longer Sequences*

## Related

- **Issue**: [#1132](https://github.com/web3guru888/asi-build/issues/1132)
- **Discussions**: [S&T #1139](https://github.com/web3guru888/asi-build/discussions/1139) · [Q&A #1140](https://github.com/web3guru888/asi-build/discussions/1140)
- **Planning**: [#1129](https://github.com/web3guru888/asi-build/discussions/1129)
- **Depends on**: Phase 60.1 (KVCacheManager)
