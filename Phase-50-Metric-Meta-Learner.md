# Phase 50.3 — MetricMetaLearner

> **Issue**: [#972 — Phase 50.3: MetricMetaLearner](https://github.com/web3guru888/asi-build/issues/972)
> **Discussions**: [Show & Tell](https://github.com/web3guru888/asi-build/discussions/979) · [Q&A](https://github.com/web3guru888/asi-build/discussions/980)
> **Phase Planning**: [Phase 50 — Meta-Learning & Learning-to-Learn Architectures](https://github.com/web3guru888/asi-build/discussions/969)

## Overview

The **MetricMetaLearner** implements embedding-based few-shot learning through learned distance functions — Prototypical Networks, Matching Networks, Relation Networks, and Siamese architectures. Rather than learning an initialization for gradient descent, metric meta-learning learns a representation space where classification reduces to nearest-neighbor lookup, enabling inference without any gradient updates at test time.

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                     MetricMetaLearner                          │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                  Embedding Network                       │  │
│  │  ┌──────────┐ ┌──────────┐ ┌────────────────────────┐   │  │
│  │  │ Feature  │ │ Feature  │ │ Projection             │   │  │
│  │  │ Backbone │→│ Pooling  │→│ Head (MLP/Linear)      │   │  │
│  │  └──────────┘ └──────────┘ └────────────────────────┘   │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │ embeddings                        │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │               Distance/Similarity Engine                  │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────────┐   │  │
│  │  │ Euclidean  │ │ Cosine     │ │ Learned Relation   │   │  │
│  │  │ Distance   │ │ Similarity │ │ Module             │   │  │
│  │  └────────────┘ └────────────┘ └────────────────────┘   │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │               Prototype Computer                         │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────────┐   │  │
│  │  │ Class Mean │ │ Attention- │ │ Sinkhorn           │   │  │
│  │  │ Prototype  │ │ Weighted   │ │ Assignment         │   │  │
│  │  └────────────┘ └────────────┘ └────────────────────┘   │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │               Classification Head                        │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────────┐   │  │
│  │  │ Softmax    │ │ Temperature│ │ Confidence          │   │  │
│  │  │ Classifier │ │ Scaling    │ │ Calibrator          │   │  │
│  │  └────────────┘ └────────────┘ └────────────────────┘   │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### Prototypical Networks

Compute class prototypes as the mean embedding of support examples:

```
cₖ = 1/|Sₖ| Σ_{(x,y)∈Sₖ} f_φ(x)
```

Classification via softmax over negative distances:

```
p(y=k | x) = exp(-d(f_φ(x), cₖ)) / Σⱼ exp(-d(f_φ(x), cⱼ))
```

where d is typically squared Euclidean distance: d(a,b) = ‖a - b‖²

### Matching Networks

Use full context attention over the entire support set:

```
p(y=k | x, S) = Σ_{(xᵢ,yᵢ)∈S} a(x, xᵢ) · 𝟙[yᵢ = k]
```

Attention kernel with cosine similarity:
```
a(x, xᵢ) = exp(cos(f(x), g(xᵢ))) / Σⱼ exp(cos(f(x), g(xⱼ)))
```

where f and g are embedding functions (g uses bidirectional LSTM for full-context embeddings).

### Relation Networks

Replace fixed distance with a learned relation module:

```
rᵢⱼ = g_ψ(concat(f_φ(xᵢ), cⱼ))
```

Trained with MSE loss against binary targets:
```
L = Σᵢ Σⱼ (rᵢⱼ - 𝟙[yᵢ = j])²
```

### Siamese Networks (Contrastive/Triplet)

Learn embeddings via contrastive loss:
```
L_contrastive = (1-y) · ½ d² + y · ½ max(0, m - d)²
```

Or triplet loss:
```
L_triplet = max(0, d(a, p) - d(a, n) + m)
```

## API Reference

```typescript
interface MetricMetaLearnerConfig {
  /** Metric learning algorithm */
  algorithm: 'prototypical' | 'matching' | 'relation' | 'siamese';
  /** Embedding backbone architecture */
  backbone: string;
  /** Embedding dimensionality */
  embeddingDim: number;
  /** Distance function */
  distance: 'euclidean' | 'cosine' | 'learned';
  /** Temperature for softmax scaling */
  temperature: number;
  /** Prototype computation method */
  prototypeMethod: 'mean' | 'attention-weighted' | 'sinkhorn';
}

interface EmbeddingResult {
  /** Computed embeddings */
  embeddings: Float32Array[];
  /** Class prototypes (if applicable) */
  prototypes?: Map<string, Float32Array>;
  /** Pairwise distances/similarities */
  distanceMatrix?: Float32Array[];
}

interface MetricMetaLearner {
  /** Initialize embedding network */
  initialize(config: MetricMetaLearnerConfig): Promise<void>;
  
  /** Meta-train on episodic tasks */
  metaTrain(sampler: TaskDistributionSampler, epochs: number): Promise<TrainingLog>;
  
  /** Compute prototypes from support set */
  computePrototypes(supportSet: Example[]): Promise<Map<string, Float32Array>>;
  
  /** Classify query examples against prototypes */
  classify(querySet: Example[], prototypes: Map<string, Float32Array>): Promise<ClassificationResult>;
  
  /** Get raw embeddings for examples */
  embed(examples: Example[]): Promise<Float32Array[]>;
  
  /** Compute similarity between two sets */
  computeSimilarity(setA: Example[], setB: Example[]): Promise<number[][]>;
}
```

## Configuration Example

```yaml
metricMetaLearner:
  algorithm: prototypical
  backbone: conv4  # Standard 4-block ConvNet
  embeddingDim: 64
  distance: euclidean
  temperature: 1.0
  prototypeMethod: mean
  training:
    episodes: 60000
    optimizer: adam
    learningRate: 0.001
    lrScheduler:
      type: step
      stepSize: 20000
      gamma: 0.5
    augmentation:
      randomCrop: true
      horizontalFlip: true
      colorJitter: 0.4
  evaluation:
    episodes: 1000
    confidenceInterval: 0.95
  embedding:
    normalize: true
    dropoutRate: 0.1
```

## Academic References

1. **Snell, J., Swersky, K., & Zemel, R.** (2017). *Prototypical Networks for Few-Shot Learning*. NeurIPS.
2. **Vinyals, O., Blundell, C., Lillicrap, T., & Wierstra, D.** (2016). *Matching Networks for One Shot Learning*. NeurIPS.
3. **Sung, F., Yang, Y., Zhang, L., Xiang, T., Torr, P. H. S., & Hospedales, T. M.** (2018). *Learning to Compare: Relation Network for Few-Shot Learning*. CVPR.
4. **Koch, G., Zemel, R., & Salakhutdinov, R.** (2015). *Siamese Neural Networks for One-shot Image Recognition*. ICML Deep Learning Workshop.
5. **Oreshkin, B. N., López, P. R., & Lacoste, A.** (2018). *TADAM: Task Dependent Adaptive Metric for Improved Few-Shot Learning*. NeurIPS.
6. **Ye, H.-J., Hu, H., Zhan, D.-C., & Sha, F.** (2020). *Few-Shot Learning via Saliency-Guided Hallucination of Samples*. CVPR.
7. **Bateni, P., Goyal, R., Masrani, V., Wood, F., & Sigal, L.** (2020). *Improved Few-Shot Visual Classification*. CVPR.

## Related Phases

- **[Phase 50.1 — TaskDistributionSampler](Phase-50-Task-Distribution-Sampler)**: Episode generation
- **[Phase 50.2 — GradientMetaLearner](Phase-50-Gradient-Meta-Learner)**: Gradient-based alternative
- **[Phase 50.4 — MetaOptimizer](Phase-50-Meta-Optimizer)**: Optimization integration
- **[Phase 50.5 — MetaLearningOrchestrator](Phase-50-Meta-Learning-Orchestrator)**: Pipeline coordination
- **[Phase 46 — Self-Supervised Learning](Phase-46-Contrastive-Learner)**: Pre-training embeddings
- **[Phase 44 — Graph Neural Networks](Phase-44-Graph-Convolution-Engine)**: Graph-based prototypes
