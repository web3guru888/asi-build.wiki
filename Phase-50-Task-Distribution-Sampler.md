# Phase 50.1 — TaskDistributionSampler

> **Issue**: [#970 — Phase 50.1: TaskDistributionSampler](https://github.com/web3guru888/asi-build/issues/970)
> **Discussions**: [Show & Tell](https://github.com/web3guru888/asi-build/discussions/975) · [Q&A](https://github.com/web3guru888/asi-build/discussions/976)
> **Phase Planning**: [Phase 50 — Meta-Learning & Learning-to-Learn Architectures](https://github.com/web3guru888/asi-build/discussions/969)

## Overview

The **TaskDistributionSampler** generates episodic meta-learning tasks from heterogeneous data sources, implementing N-way K-shot sampling strategies, meta-task curricula, and adaptive distribution scheduling. It forms the data backbone of ASI-Build's meta-learning pipeline, ensuring that inner-loop training episodes are diverse, balanced, and pedagogically structured for optimal few-shot generalization.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  TaskDistributionSampler                     │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  DataSource   │  │  DataSource   │  │   DataSource     │  │
│  │  Registry     │  │  Adapter      │  │   Normalizer     │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                 │                    │             │
│         ▼                 ▼                    ▼             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Task Constructor                        │    │
│  │  ┌──────────┐ ┌───────────┐ ┌───────────────────┐   │    │
│  │  │ N-Way    │ │ K-Shot    │ │ Query Set         │   │    │
│  │  │ Selector │ │ Sampler   │ │ Generator         │   │    │
│  │  └──────────┘ └───────────┘ └───────────────────┘   │    │
│  └──────────────────────┬──────────────────────────────┘    │
│                         │                                   │
│  ┌──────────────────────▼──────────────────────────────┐    │
│  │            Curriculum Controller                      │    │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────┐   │    │
│  │  │ Difficulty │ │ Diversity  │ │ Adaptive       │   │    │
│  │  │ Scheduler  │ │ Tracker    │ │ Pacing         │   │    │
│  │  └────────────┘ └────────────┘ └────────────────┘   │    │
│  └──────────────────────┬──────────────────────────────┘    │
│                         │                                   │
│  ┌──────────────────────▼──────────────────────────────┐    │
│  │              Episode Buffer                          │    │
│  │  ┌──────────┐ ┌───────────┐ ┌───────────────────┐   │    │
│  │  │ Prefetch │ │ Shuffle   │ │ Stratified        │   │    │
│  │  │ Queue    │ │ Engine    │ │ Balancer          │   │    │
│  │  └──────────┘ └───────────┘ └───────────────────┘   │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### N-Way K-Shot Episode Construction

Given a label space **L** with |L| classes, an episode **E** is constructed as:

1. **Sample N classes**: C = {c₁, c₂, …, cₙ} ⊂ L without replacement
2. **Sample K support examples per class**: Sᵢ = {(xⱼ, cᵢ)}ⱼ₌₁ᴷ
3. **Sample Q query examples per class**: Qᵢ = {(xⱼ, cᵢ)}ⱼ₌₁ᵠ, Sᵢ ∩ Qᵢ = ∅
4. **Episode**: E = (S, Q) where S = ∪ᵢSᵢ, Q = ∪ᵢQᵢ

### Meta-Task Curriculum Scheduling

Difficulty score for episode E at training step t:

```
d(E, t) = α · class_similarity(C) + β · intra_class_variance(S) + γ · domain_shift(E)
```

Curriculum pacing follows an annealing schedule:

```
threshold(t) = d_min + (d_max - d_min) · σ(λ(t - t₀))
```

where σ is the sigmoid function and λ controls ramp steepness.

### Stratified Sampling with Diversity

Task diversity is maintained via a determinantal point process (DPP) over the class embedding matrix:

```
P(C) ∝ det(Lc)   where Lc is the |C|×|C| kernel submatrix
```

## API Reference

```typescript
interface TaskDistributionSamplerConfig {
  /** Number of classes per episode (N-way) */
  nWay: number;
  /** Support examples per class (K-shot) */
  kShot: number;
  /** Query examples per class */
  querySize: number;
  /** Total meta-training episodes */
  numEpisodes: number;
  /** Curriculum scheduling strategy */
  curriculum: CurriculumStrategy;
  /** Prefetch buffer size */
  bufferSize: number;
  /** Random seed for reproducibility */
  seed?: number;
}

interface CurriculumStrategy {
  type: 'uniform' | 'annealing' | 'self-paced' | 'teacher-guided';
  difficultyMin: number;
  difficultyMax: number;
  rampSteps: number;
}

interface MetaTask {
  id: string;
  supportSet: Example[];
  querySet: Example[];
  classes: string[];
  difficulty: number;
  metadata: TaskMetadata;
}

interface TaskDistributionSampler {
  /** Initialize sampler with data sources */
  initialize(sources: DataSource[]): Promise<void>;
  
  /** Sample a batch of meta-tasks */
  sampleBatch(batchSize: number): Promise<MetaTask[]>;
  
  /** Get curriculum statistics */
  getCurriculumStats(): CurriculumStats;
  
  /** Register a new data source */
  registerSource(source: DataSource): void;
  
  /** Update difficulty based on learner performance */
  updateDifficulty(performance: PerformanceMetrics): void;
}
```

## Configuration Example

```yaml
taskDistributionSampler:
  nWay: 5
  kShot: 5
  querySize: 15
  numEpisodes: 100000
  bufferSize: 256
  seed: 42
  curriculum:
    type: annealing
    difficultyMin: 0.1
    difficultyMax: 0.9
    rampSteps: 10000
  sources:
    - type: image_classification
      path: ./data/mini-imagenet
      splitRatio: [0.64, 0.16, 0.20]
    - type: text_classification
      path: ./data/few-rel
      splitRatio: [0.70, 0.10, 0.20]
  diversity:
    method: dpp
    kernelType: cosine
    refreshInterval: 1000
```

## Academic References

1. **Vinyals, O., Blundell, C., Lillicrap, T., & Wierstra, D.** (2016). *Matching Networks for One Shot Learning*. NeurIPS.
2. **Ravi, S. & Larochelle, H.** (2017). *Optimization as a Model for Few-Shot Learning*. ICLR.
3. **Triantafillou, E., Zhu, T., Dumoulin, V., et al.** (2020). *Meta-Dataset: A Dataset of Datasets for Learning to Learn*. ICLR.
4. **Bengio, Y., Louradour, J., Collobert, R., & Weston, J.** (2009). *Curriculum Learning*. ICML.
5. **Kumar, M. P., Packer, B., & Koller, D.** (2010). *Self-Paced Learning for Latent Variable Models*. NeurIPS.
6. **Kulesza, A. & Taskar, B.** (2012). *Determinantal Point Processes for Machine Learning*. Foundations and Trends in ML.

## Related Phases

- **[Phase 48 — Continual Learning](Phase-48-Elastic-Weight-Consolidator)**: Experience replay integration
- **[Phase 27 — Transfer Learning](Phase-27-Domain-Adapter)**: Cross-domain adaptation
- **[Phase 43 — AutoML & NAS](Phase-43-Search-Space-Designer)**: Architecture search integration
- **[Phase 50.2 — GradientMetaLearner](Phase-50-Gradient-Meta-Learner)**: Consumes episodes for MAML training
- **[Phase 50.3 — MetricMetaLearner](Phase-50-Metric-Meta-Learner)**: Consumes episodes for metric learning
