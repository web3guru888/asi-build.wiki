# Phase 51.3: MultiModalFusion — Attention-Based Cross-Modal Fusion

## Overview

The **MultiModalFusion** module implements attention-based mechanisms for combining information from multiple modalities into unified, task-ready representations. Drawing from Perceiver IO's modality-agnostic cross-attention, Flamingo's gated interleaving, and BLIP-2's Q-Former bridge, this component enables the system to reason jointly across text, images, audio, and video.

The key insight is that different tasks and modality combinations benefit from different fusion strategies — early fusion captures fine-grained cross-modal interactions, late fusion preserves modality-specific features, and hierarchical fusion combines the strengths of both.

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        MultiModalFusion                              │
│                                                                      │
│  Input Streams (from ModalityEncoder 51.1):                         │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐               │
│  │ Text    │  │ Image   │  │ Audio   │  │ Video   │               │
│  │ [T,d]   │  │ [P,d]   │  │ [A,d]   │  │ [V,d]   │               │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘               │
│       └──────┬─────┘──────┬─────┘──────┬──────┘                    │
│              ▼            ▼            ▼                             │
│  ┌───────────────────────────────────────────────────┐              │
│  │            Perceiver Cross-Attention               │              │
│  │                                                    │              │
│  │  Latent Array [L, d]  ←──  Cross-Attn  ──→ Input  │              │
│  │  (L=256 learned)          (Q=latent, KV=input)    │              │
│  │                                                    │              │
│  │  Repeat N times:                                   │              │
│  │    1. Cross-Attend to all modality inputs          │              │
│  │    2. Self-Attend within latent array              │              │
│  │    3. FFN transformation                           │              │
│  └──────────────────────┬────────────────────────────┘              │
│                         │                                            │
│  ┌──────────────────────▼────────────────────────────┐              │
│  │              Gated Fusion Layer                    │              │
│  │                                                    │              │
│  │  gate = σ(W_g · [h_text; h_image; h_audio; ...]) │              │
│  │  fused = gate ⊙ tanh(W_v · concat_modalities)    │              │
│  │                                                    │              │
│  │  Modality importance weights are learned           │              │
│  └──────────────────────┬────────────────────────────┘              │
│                         │                                            │
│  ┌──────────────────────▼────────────────────────────┐              │
│  │         Self-Attention Transformer Stack           │              │
│  │  (6 layers, multi-head self-attention + FFN)      │              │
│  └──────────────────────┬────────────────────────────┘              │
│                         │                                            │
│  ┌──────────────────────▼────────────────────────────┐              │
│  │           Output Heads / Readout                   │              │
│  │  ┌────────┐ ┌──────┐ ┌──────────┐ ┌───────────┐  │              │
│  │  │Classify│ │ VQA  │ │ Caption  │ │ Retrieval │  │              │
│  │  └────────┘ └──────┘ └──────────┘ └───────────┘  │              │
│  └───────────────────────────────────────────────────┘              │
└──────────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Perceiver Cross-Attention

The Perceiver architecture decouples compute from input size by using a fixed-size latent array:

```typescript
class PerceiverCrossAttention {
  latentArray: Float32Array[];  // [L, d] — learned latent tokens
  crossAttentionLayers: CrossAttentionBlock[];
  selfAttentionLayers: SelfAttentionBlock[];

  forward(inputs: Map<ModalityType, Float32Array[]>): Float32Array[] {
    let latent = this.latentArray;

    // Concatenate all modality inputs
    const allInputs = concatenateModalities(inputs);  // [T+P+A+V, d]

    for (let i = 0; i < this.numIterations; i++) {
      // Cross-attend: latent queries, input keys/values
      latent = this.crossAttentionLayers[i].forward(
        query: latent,
        key: allInputs,
        value: allInputs
      );

      // Self-attend within latent array
      latent = this.selfAttentionLayers[i].forward(latent);
    }

    return latent;  // [L, d]
  }
}
```

**Key Design Decisions:**
- Default L=256 latent tokens (configurable)
- 6 cross-attention iterations
- Byte-pair encoding-agnostic: works with any tokenized input
- Memory: O(L × N) where N = total input tokens

### 2. Gated Fusion Layer

Flamingo-inspired gated fusion with learnable modality importance:

```typescript
class GatedFusionLayer {
  gateProjection: Linear;   // [d*M, d]
  valueProjection: Linear;  // [d*M, d]

  forward(modalityFeatures: Map<ModalityType, Float32Array>): Float32Array {
    const concatenated = concat(Array.from(modalityFeatures.values()));
    const gate = sigmoid(this.gateProjection.forward(concatenated));
    const value = tanh(this.valueProjection.forward(concatenated));
    return elementwiseMultiply(gate, value);
  }

  getModalityWeights(): Map<ModalityType, number> {
    // Extract learned gate weights per modality
    return analyzeGateWeights(this.gateProjection.weight);
  }
}
```

### 3. Flamingo-Style Cross-Attention

Interleaved cross-attention layers inserted between frozen language model layers:

```
LM Layer 1 → [Gated Cross-Attn to Vision] → LM Layer 2 → [Gated Cross-Attn] → ...
```

- Cross-attention output is gated: `output = tanh(α) × cross_attn(x, vision)`
- α initialized to 0 (identity initialization for stable training)
- Only cross-attention parameters are trained; LM layers frozen

### 4. Q-Former Bridge (BLIP-2 Style)

Lightweight transformer that bridges frozen image encoder and frozen LLM:

```
┌─────────────────────────────────────────┐
│  Q-Former                               │
│  ┌──────────┐                           │
│  │ Learned  │  32 query tokens          │
│  │ Queries  │──┐                        │
│  └──────────┘  │                        │
│                ▼                        │
│  ┌─────────────────────┐                │
│  │ Cross-Attn to Image │ (image features│
│  │ Features             │  as K,V)      │
│  └──────────┬──────────┘                │
│             ▼                           │
│  ┌──────────────────────┐               │
│  │ Self-Attention +     │               │
│  │ Text Cross-Attention │               │
│  └──────────┬──────────┘                │
│             ▼                           │
│  ┌──────────────────────┐               │
│  │ Output: 32 visual    │→ Feed to LLM │
│  │ tokens (compressed)  │               │
│  └──────────────────────┘               │
└─────────────────────────────────────────┘
```

### 5. Modality Dropout

Random modality dropout during training for robustness:

```typescript
class ModalityDropout {
  dropoutRate: number = 0.1;

  forward(inputs: Map<ModalityType, Float32Array[]>, training: boolean): Map<ModalityType, Float32Array[]> {
    if (!training) return inputs;

    const result = new Map();
    for (const [modality, features] of inputs) {
      if (Math.random() > this.dropoutRate) {
        result.set(modality, features);
      }
      // Always keep at least one modality
    }
    if (result.size === 0) {
      // Keep random one modality
      const keys = Array.from(inputs.keys());
      const kept = keys[Math.floor(Math.random() * keys.length)];
      result.set(kept, inputs.get(kept));
    }
    return result;
  }
}
```

### 6. Fusion Strategy Selection

| Strategy | When to Use | Strengths | Weaknesses |
|----------|-------------|-----------|------------|
| **Early** | Fine-grained cross-modal interactions | Captures low-level correlations | High memory cost |
| **Late** | Modality-specific features important | Preserves modality information | Misses cross-modal patterns |
| **Perceiver** | Variable-length inputs, many modalities | Modality-agnostic, scalable | Complex training |
| **Gated** | Unequal modality importance | Adaptive weighting | Requires tuning |
| **Hierarchical** | Complex multi-stage reasoning | Best of both worlds | Highest complexity |

## Interface Specification

```typescript
interface IMultiModalFusion {
  // Core fusion
  fuse(inputs: Map<ModalityType, LatentEmbedding>): Promise<FusedRepresentation>;
  fusePair(a: LatentEmbedding, b: LatentEmbedding): Promise<FusedRepresentation>;
  fuseMultiple(inputs: LatentEmbedding[]): Promise<FusedRepresentation>;

  // Configuration
  setFusionStrategy(strategy: FusionStrategy): void;
  getFusionStrategy(): FusionStrategy;
  getModalityWeights(): Map<ModalityType, number>;
  enableModalityDropout(rate: number): void;
  disableModalityDropout(): void;

  // Introspection
  getAttentionMaps(): AttentionVisualization;
  getLatentRepresentation(): Float32Array[];
}

interface FusedRepresentation {
  tokens: Float32Array[];
  pooled: Float32Array;
  modalityAttentionWeights: Map<ModalityType, Float32Array>;
  fusionMetadata: FusionMetadata;
}

interface FusionMetadata {
  strategy: FusionStrategy;
  numLatentTokens: number;
  numInputTokens: Map<ModalityType, number>;
  fusionTimeMs: number;
  modalitiesPresent: ModalityType[];
  modalitiesDropped: ModalityType[];
}

type FusionStrategy = "perceiver" | "gated" | "cross_attention" | "qformer" | "early" | "late" | "hierarchical";
```

## Configuration

```yaml
multi_modal_fusion:
  strategy: "perceiver"

  perceiver:
    num_latent_tokens: 256
    latent_dim: 512
    num_iterations: 6
    num_cross_attention_heads: 8
    num_self_attention_heads: 8
    ffn_dim: 2048
    dropout: 0.1

  gated:
    gate_activation: "sigmoid"
    value_activation: "tanh"
    residual: true

  qformer:
    num_query_tokens: 32
    num_layers: 6
    cross_attention_freq: 2

  modality_dropout:
    enabled: true
    rate: 0.1
    min_modalities: 1

  output:
    pooling: "attention"  # mean, max, attention, cls
    output_dim: 512
```

## Testing Strategy

### Unit Tests
- Perceiver cross-attention correctly maps inputs to latent array
- Gated fusion produces correct output dimensions
- Modality dropout maintains at least one modality
- Attention maps sum to 1.0 across tokens
- Different fusion strategies produce different representations

### Integration Tests
- End-to-end fusion with real encoder outputs
- Fusion quality improves with more modalities
- Missing modality handling (graceful degradation)
- Fusion output compatible with downstream task heads

### Ablation Studies
- Compare fusion strategies on VQA benchmark
- Measure impact of latent array size
- Modality dropout rate vs robustness curve

## References

1. Jaegle et al. (2021) — "Perceiver: General Perception with Iterative Attention"
2. Jaegle et al. (2022) — "Perceiver IO: A General Architecture for Structured Inputs & Outputs"
3. Alayrac et al. (2022) — "Flamingo: a Visual Language Model for Few-Shot Learning"
4. Li et al. (2023) — "BLIP-2: Bootstrapping Language-Image Pre-training"
5. Nagrani et al. (2021) — "Attention Bottlenecks for Multimodal Fusion"
6. Arevalo et al. (2017) — "Gated Multimodal Units for Information Fusion"
7. Neverova et al. (2016) — "ModDrop: Adaptive Multi-Modal Gesture Recognition"

---

*[← Phase 51.2: CrossModalAligner](Phase-51-Cross-Modal-Aligner) | [Phase 51.4: ModalityGenerator →](Phase-51-Modality-Generator)*
