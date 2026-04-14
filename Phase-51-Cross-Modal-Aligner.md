# Phase 51.2: CrossModalAligner — Contrastive Alignment & Cross-Modal Retrieval

## Overview

The **CrossModalAligner** implements contrastive learning mechanisms to create unified multi-modal embedding spaces where semantically related content from different modalities is mapped to nearby points. This enables zero-shot classification, cross-modal retrieval, and semantic similarity computation across arbitrary modality pairs.

Inspired by CLIP's contrastive language-image pre-training and ImageBind's multi-modal binding, this component forms the bridge between independently encoded modalities, creating a shared semantic space where meaning transcends modality boundaries.

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                       CrossModalAligner                              │
│                                                                      │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │                   Contrastive Training Loop                   │   │
│  │                                                               │   │
│  │  Modality A ──────┐        ┌──────── Modality B              │   │
│  │  embeddings       │        │        embeddings               │   │
│  │                   ▼        ▼                                  │   │
│  │              ┌─────────────────┐                              │   │
│  │              │ Similarity Matrix│                              │   │
│  │              │   (NxN cosine)   │                              │   │
│  │              └────────┬────────┘                              │   │
│  │                       │                                       │   │
│  │        ┌──────────────┼──────────────┐                       │   │
│  │        ▼              ▼              ▼                        │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │   │
│  │  │ InfoNCE  │  │  SigLIP  │  │ NT-Xent  │  Loss Functions  │   │
│  │  └──────────┘  └──────────┘  └──────────┘                  │   │
│  └───────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐      │
│  │Hard Negative  │  │ Temperature  │  │ Momentum Encoder    │      │
│  │Miner          │  │ Scheduler    │  │ (MoCo-style queue)  │      │
│  └──────────────┘  └──────────────┘  └──────────────────────┘      │
│                                                                      │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │                    Retrieval Engine                            │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐ │   │
│  │  │  FAISS   │  │  Annoy   │  │ ScaNN    │  │ Zero-Shot    │ │   │
│  │  │  Index   │  │  Index   │  │  Index   │  │ Classifier   │ │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────────┘ │   │
│  └───────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Contrastive Loss Functions

#### InfoNCE Loss
The foundational contrastive loss used in CLIP:

```
L_InfoNCE = -1/N Σᵢ log( exp(sim(aᵢ, bᵢ)/τ) / Σⱼ exp(sim(aᵢ, bⱼ)/τ) )
```

- Symmetric: computed in both A→B and B→A directions
- Temperature τ: learnable log-parameterized (CLIP-style)
- Scales with batch size (larger batches = more negatives)

#### SigLIP Sigmoid Loss
Binary classification approach avoiding softmax normalization:

```
L_SigLIP = -1/N² Σᵢⱼ log σ(zᵢⱼ · (sim(aᵢ, bⱼ)/τ - bias))
```

- zᵢⱼ = +1 if (i,j) is positive pair, -1 otherwise
- Does not require all-gather across GPUs
- Better scaling to very large batch sizes

#### NT-Xent Loss
Normalized temperature-scaled cross-entropy from SimCLR:

```
L_NT-Xent = -log( exp(sim(zᵢ, zⱼ)/τ) / Σₖ≠ᵢ exp(sim(zᵢ, zₖ)/τ) )
```

### 2. Hard Negative Mining

Strategies for finding informative negative pairs:

| Strategy | Description | Computational Cost |
|----------|-------------|-------------------|
| In-Batch | Use all non-matching pairs in batch | O(N²) |
| Semi-Hard | Negatives harder than easiest but softer than anchor | O(N² log N) |
| Hard | Top-k most confusing negatives | O(N² log K) |
| MoCo Queue | Maintain queue of recent embeddings as negatives | O(N × Q) |
| Cross-Batch | Mine across mini-batches using memory bank | O(N × M) |

### 3. Temperature Scheduling

```typescript
class LearnableTemperature {
  // CLIP-style: τ = exp(log_temp), clamped to [1, 100]
  logTemp: number = Math.log(1/0.07);  // init ~2.66

  get temperature(): number {
    return Math.min(Math.max(Math.exp(this.logTemp), 1.0), 100.0);
  }

  // Warmup schedule: start high, anneal down
  schedule(step: number, warmupSteps: number): number {
    if (step < warmupSteps) {
      return this.temperature * (warmupSteps - step) / warmupSteps + 1.0;
    }
    return this.temperature;
  }
}
```

### 4. Multi-Modal Binding (ImageBind-style)

Extend pairwise alignment to N-way alignment using image as the binding modality:

```
Image ←→ Text    (CLIP-style)
Image ←→ Audio   (AudioCLIP-style)
Image ←→ Video   (shared frames)
Image ←→ Depth   (paired data)
∴ Text ←→ Audio  (emergent alignment through image binding)
```

### 5. Retrieval Index

Approximate nearest neighbor indices for fast cross-modal retrieval:

- **FAISS IVF-PQ**: Inverted file with product quantization for billion-scale
- **FAISS HNSW**: Hierarchical navigable small world graphs for high recall
- **ScaNN**: Anisotropic vector quantization from Google
- **Annoy**: Tree-based ANN for memory-constrained environments

## Interface Specification

```typescript
interface ICrossModalAligner {
  // Core alignment
  align(embeddings: Map<ModalityType, LatentEmbedding[]>): Promise<AlignmentResult>;
  computeSimilarity(a: LatentEmbedding, b: LatentEmbedding): number;
  computeSimilarityMatrix(as: LatentEmbedding[], bs: LatentEmbedding[]): Float32Array[];

  // Retrieval
  retrieve(query: LatentEmbedding, targetModality: ModalityType, topK: number): Promise<RetrievalResult[]>;
  buildIndex(embeddings: LatentEmbedding[], modality: ModalityType): Promise<void>;
  updateIndex(embedding: LatentEmbedding, modality: ModalityType): Promise<void>;

  // Zero-shot
  zeroShotClassify(input: LatentEmbedding, classPrompts: string[]): Promise<ClassificationResult>;
  zeroShotClassifyBatch(inputs: LatentEmbedding[], classPrompts: string[]): Promise<ClassificationResult[]>;

  // Configuration
  setLossFunction(loss: ContrastiveLossType): void;
  setMiningStrategy(strategy: MiningStrategy): void;
  getTemperature(): number;
  getAlignmentMetrics(): AlignmentMetrics;
}

interface AlignmentResult {
  loss: number;
  accuracy: { a_to_b: number; b_to_a: number };
  temperature: number;
  hardNegativeStats: NegativeStats;
  gradientNorm: number;
}

interface RetrievalResult {
  embedding: LatentEmbedding;
  score: number;
  rank: number;
  metadata: Record<string, unknown>;
}

interface ClassificationResult {
  predictedClass: string;
  confidence: number;
  scores: Map<string, number>;
}

type ContrastiveLossType = "infonce" | "siglip" | "nt_xent" | "triplet";
type MiningStrategy = "in_batch" | "semi_hard" | "hard" | "moco_queue" | "cross_batch";
```

## Training Configuration

```yaml
cross_modal_aligner:
  loss_function: "infonce"
  temperature:
    init: 0.07
    learnable: true
    min: 0.01
    max: 1.0

  mining:
    strategy: "in_batch"
    moco_queue_size: 65536
    hard_negative_ratio: 0.3

  training:
    batch_size: 256
    learning_rate: 3e-4
    weight_decay: 0.1
    warmup_steps: 2000
    gradient_caching: true
    mixed_precision: "bf16"

  retrieval:
    index_type: "faiss_ivf_pq"
    nlist: 4096
    nprobe: 64
    pq_segments: 32
    max_index_size: 10_000_000

  evaluation:
    metrics: ["recall@1", "recall@5", "recall@10", "mrr", "ndcg"]
    eval_every_steps: 1000
```

## Evaluation Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| R@1 | Recall at rank 1 | ≥ 60% |
| R@5 | Recall at rank 5 | ≥ 80% |
| R@10 | Recall at rank 10 | ≥ 90% |
| MRR | Mean reciprocal rank | ≥ 0.70 |
| Alignment@K | Fraction of nearest neighbors from correct modality | ≥ 0.85 |
| Zero-Shot Acc | Zero-shot classification accuracy | ≥ 65% (ImageNet) |

## Testing Strategy

### Unit Tests
- Loss function gradient correctness (finite-difference verification)
- Temperature parameter clipping and scheduling
- Similarity matrix computation (cosine, bilinear)
- Hard negative mining returns correct samples
- Index build and query consistency

### Integration Tests
- Full contrastive training loop converges on toy data
- Cross-modal retrieval returns correct matches
- Zero-shot classification produces correct predictions
- MoCo queue maintains correct FIFO order

### Performance Tests
- FAISS index query time < 10ms for 1M embeddings
- Batch contrastive loss computation < 50ms for N=256

## References

1. Radford et al. (2021) — "Learning Transferable Visual Models From Natural Language Supervision" (CLIP)
2. Chen et al. (2020) — "A Simple Framework for Contrastive Learning of Visual Representations" (SimCLR)
3. He et al. (2020) — "Momentum Contrast for Unsupervised Visual Representation Learning" (MoCo)
4. Girdhar et al. (2023) — "ImageBind: One Embedding Space To Bind Them All"
5. Zhai et al. (2023) — "Sigmoid Loss for Language Image Pre-Training" (SigLIP)
6. Gao et al. (2021) — "Scaling Deep Contrastive Learning Batch Size under Memory Limited Setup" (GradCache)
7. Johnson et al. (2019) — "Billion-scale similarity search with GPUs" (FAISS)

---

*[← Phase 51.1: ModalityEncoder](Phase-51-Modality-Encoder) | [Phase 51.3: MultiModalFusion →](Phase-51-Multi-Modal-Fusion)*
