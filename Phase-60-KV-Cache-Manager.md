# Phase 60.1 — KVCacheManager

## Overview

The KVCacheManager implements efficient memory management for key-value caches during transformer inference. Inspired by Kwon et al.'s PagedAttention (vLLM), this component treats KV cache memory like virtual memory pages, enabling near-zero waste and dynamic allocation across concurrent sequences.

## Architecture

```
KVCacheManager
├── BlockAllocator (physical block pool management)
├── BlockTable (logical → physical mapping per sequence)
├── PrefixCache (radix tree for prefix matching)
├── CacheQuantizer (FP16 → INT8/INT4 compression)
├── WindowManager (sliding window + sink tokens)
└── EvictionController (H2O / Scissorhands policies)
```

## Core Components

### PagedAttention Engine

Virtual memory paging for KV caches:

- **Block allocation**: Fixed-size blocks (e.g., 16 tokens) allocated from a physical pool
- **Block tables**: Per-sequence mapping from logical positions to physical blocks
- **Copy-on-write**: Shared prefixes across parallel samples without duplication
- **Dynamic allocation**: Blocks allocated on-demand, freed immediately on completion
- **Memory waste**: < 4% (only last block partially filled)

### KV Cache Quantization

Compression strategies for cache memory reduction:

| Method | Memory Savings | Quality Impact |
|--------|---------------|----------------|
| FP16 (baseline) | 1x | None |
| INT8 per-channel | 2x | < 0.1% perplexity |
| INT4 per-group | 4x | < 0.5% perplexity |
| Mixed (recent FP16, old INT8) | 1.5-2x | < 0.05% perplexity |

### Sliding Window Cache (StreamingLLM)

Efficient infinite-length generation:

- **Sink tokens**: First k tokens retained (capture global attention patterns)
- **Recent window**: Last W tokens in full precision
- **Layer-specific windows**: Wider windows for lower layers, narrower for upper
- **Automatic tuning**: Window size selected via perplexity monitoring

### Prefix Caching (RadixAttention)

Cross-request KV reuse via radix tree:

- **System prompt caching**: Shared KV cache for identical system prompts
- **Multi-turn reuse**: Previous conversation turns cached for continuations
- **LRU eviction**: Frequency-based promotion for popular prefixes
- **Hit rate**: > 80% for multi-turn conversational workloads

### Token Eviction Strategies

Intelligent cache budget management:

- **H2O (Heavy Hitter Oracle)**: Retain tokens with highest cumulative attention scores
- **Scissorhands**: Evict tokens with consistently low attention across heads
- **Adaptive budgets**: Per-head eviction thresholds based on attention entropy
- **Quality monitoring**: Regeneration fallback when eviction degrades output quality

## API Reference

```typescript
interface KVCacheConfig {
  blockSize: number;          // tokens per block (default: 16)
  maxBlocks: number;          // total physical blocks available
  quantization: 'none' | 'int8' | 'int4' | 'mixed';
  slidingWindow?: { sinkTokens: number; windowSize: number };
  prefixCaching: boolean;
  evictionPolicy: 'lru' | 'h2o' | 'scissorhands';
}

interface KVCacheManager {
  allocate(seqId: string, numTokens: number): BlockTable;
  append(seqId: string, keys: Tensor, values: Tensor): void;
  getBlocks(seqId: string, tokenRange: [number, number]): KVBlocks;
  evict(seqId: string, strategy: EvictionPolicy): number;
  sharePrefix(sourceSeq: string, targetSeq: string): void;
  quantizeCache(seqId: string, method: QuantMethod): void;
  getMemoryStats(): CacheMemoryStats;
  defragment(): DefragResult;
}
```

## Performance Characteristics

| Metric | Target | Notes |
|--------|--------|-------|
| Memory waste | < 4% | PagedAttention block allocation |
| Allocation latency | < 1μs | O(1) block allocation from free list |
| Prefix cache hit rate | > 80% | Multi-turn conversations |
| Quantization overhead | < 2% compute | Amortized over sequence length |
| Defragmentation | < 10ms | Background compaction |

## References

- Kwon et al. — *Efficient Memory Management for Large Language Model Serving with PagedAttention*
- Xiao et al. — *Efficient Streaming Language Models with Attention Sinks*
- Zhang et al. — *H2O: Heavy-Hitter Oracle for Efficient Generative Inference*
- Lin et al. — *Scissorhands: Exploiting the Persistence of Importance Hypothesis*
- Zheng et al. — *SGLang: Efficient Execution of Structured Language Model Programs*

## Related

- **Issue**: [#1130](https://github.com/web3guru888/asi-build/issues/1130)
- **Discussions**: [S&T #1135](https://github.com/web3guru888/asi-build/discussions/1135) · [Q&A #1136](https://github.com/web3guru888/asi-build/discussions/1136)
- **Planning**: [#1129](https://github.com/web3guru888/asi-build/discussions/1129)
- **Depends on**: Phase 45 (Model Compression)
