# Phase 60.2 — SpeculativeDecoder

## Overview

The SpeculativeDecoder accelerates autoregressive generation by using small draft models to propose multiple tokens that are verified in parallel by the target model. Based on Leviathan et al. and Chen et al., this achieves 2-3x speedup while preserving the exact output distribution of the target model.

## Architecture

```
SpeculativeDecoder
├── DraftModelManager (draft selection, loading, self-draft)
├── TreeExpander (token tree construction from draft)
├── ParallelVerifier (batch verification against target)
├── MedusaHeadManager (multi-head parallel generation)
├── AcceptanceTracker (online acceptance rate monitoring)
└── StagedPipeline (multi-stage cascaded drafting)
```

## Core Components

### Draft Model Selection

Strategies for choosing efficient draft models:

- **Distilled drafts**: Small models distilled from the target (highest acceptance)
- **Self-draft (early exit)**: Use first N layers of target model as draft
- **Architecture-matched**: Same tokenizer, reduced dimensions/layers
- **Quality assessment**: Acceptance rate prediction before deployment
- **Dynamic selection**: Switch draft models based on domain/task

### Tree-Based Verification (SpecInfer)

Parallel exploration of multiple continuations:

```
          token_0
         /   |   \
     tok_1a tok_1b tok_1c
      / \     |
  tok_2a tok_2b tok_2d
```

- **Tree expansion**: Draft model generates multiple candidates per position
- **Parallel verification**: Target model scores entire tree in single forward pass
- **Optimal topology**: Tree shape optimized from draft model acceptance statistics
- **Dynamic depth**: Deeper trees when acceptance is high, shallower when low

### Medusa Heads

Multiple prediction heads for parallel token generation:

- **Architecture**: K additional linear heads on top of target model's last hidden state
- **Training**: Heads trained with frozen backbone on target model's training data
- **Typical acceptance**: Filtering scheme based on typical set of target distribution
- **Adaptive heads**: Number of active heads adjusted based on latency budget

### Staged Speculative Decoding

Multi-stage drafting pipeline:

| Stage | Model Size | Speed | Purpose |
|-------|-----------|-------|---------|
| Stage 1 | Tiny (50M) | Very fast | Initial candidates |
| Stage 2 | Small (500M) | Fast | Filter unlikely paths |
| Stage 3 | Target (7B+) | Standard | Final verification |

- **Cascaded rejection**: Each stage filters candidates before passing to next
- **Stage-specific batching**: Larger batches at cheaper stages
- **Latency optimization**: Stages configured to minimize total wall-clock time

### Acceptance Rate Optimization

Runtime adaptation for maximum speedup:

- **Online monitoring**: Per-domain/per-prompt-type acceptance tracking
- **Dynamic draft length**: Adjust K (draft tokens) based on recent acceptance
- **Confidence calibration**: Use draft model confidence to predict acceptance
- **Fallback mechanism**: Revert to standard decoding when speculation is harmful

## API Reference

```typescript
interface SpeculativeConfig {
  draftModel: ModelConfig;
  maxDraftTokens: number;       // default: 5
  treeWidth: number;            // candidates per position
  treeDepth: number;            // max tree depth
  acceptanceThreshold: number;  // min rate before fallback
  useMedusa: boolean;
  numMedusaHeads: number;
  stagedDecoding: boolean;
}

interface SpeculativeDecoder {
  draft(context: Tensor, maxTokens: number): DraftTree;
  verify(context: Tensor, draftTree: DraftTree): VerificationResult;
  decode(prompt: Tensor, maxLength: number): AsyncIterator<Token>;
  getAcceptanceStats(): AcceptanceStatistics;
  tuneDraftLength(targetAcceptance: number): void;
  selectDraftModel(task: string): ModelConfig;
}
```

## Performance Characteristics

| Metric | Target | Notes |
|--------|--------|-------|
| Wall-clock speedup | 2-3x | vs autoregressive baseline |
| Output distribution | Identical | Mathematically guaranteed |
| Average acceptance rate | > 70% | With well-matched draft model |
| Medusa acceptance | > 60% | With 4 trained heads |
| Draft model overhead | < 5% | Of target model compute |

## References

- Leviathan et al. — *Fast Inference from Transformers via Speculative Decoding*
- Chen et al. — *Accelerating Large Language Model Decoding with Speculative Sampling*
- Cai et al. — *Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads*
- Miao et al. — *SpecInfer: Accelerating Generative Large Language Model Serving with Tree-based Speculative Inference*
- Spector & Re — *Accelerating LLM Inference with Staged Speculative Decoding*

## Related

- **Issue**: [#1131](https://github.com/web3guru888/asi-build/issues/1131)
- **Discussions**: [S&T #1137](https://github.com/web3guru888/asi-build/discussions/1137) · [Q&A #1138](https://github.com/web3guru888/asi-build/discussions/1138)
- **Planning**: [#1129](https://github.com/web3guru888/asi-build/discussions/1129)
- **Depends on**: Phase 60.1 (KVCacheManager), Phase 45 (Model Compression)
