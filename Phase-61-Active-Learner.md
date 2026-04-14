# Phase 61.2 — ActiveLearner

## Overview

The ActiveLearner implements intelligent sample selection strategies to maximize model performance with minimal labeled data. By strategically choosing which samples to label next, it reduces annotation costs by 50-90% while maintaining competitive accuracy.

**Issue**: [#1147](https://github.com/web3guru888/asi-build/issues/1147)  
**Discussions**: [S&T #1153](https://github.com/web3guru888/asi-build/discussions/1153) · [Q&A #1154](https://github.com/web3guru888/asi-build/discussions/1154)  
**Phase Planning**: [#1145](https://github.com/web3guru888/asi-build/discussions/1145)

## Architecture

```mermaid
graph TB
    AL[ActiveLearner] --> QS[QueryStrategy]
    AL --> OP[OraclePool]
    AL --> BM[BudgetManager]
    AL --> SE[StoppingEvaluator]
    
    QS --> US[UncertaintySampling]
    QS --> QBC[QueryByCommittee]
    QS --> BAL[BayesianActiveLearning]
    QS --> CS[CoreSetSelection]
    QS --> DS[DiversitySampling]
    QS --> BADGE[BatchActiveDiverseGradient]
    
    US --> Entropy[EntropySampler]
    US --> MC[MarginSampler]
    US --> LC[LeastConfidence]
    BAL --> BALD[BALDSampler]
    BAL --> BatchBALD[BatchBALDSampler]
```

## Key Components

### Query Strategies
- **UncertaintySampling**: Select samples where model is least confident (entropy, margin, least-confidence)
- **QueryByCommittee (QBC)**: Select samples with maximum disagreement among ensemble members
- **BALD**: Bayesian Active Learning by Disagreement — information-theoretic acquisition using MC Dropout (Gal et al., 2017)
- **CoreSetSelection**: Geometry-aware diverse coverage selection (Sener & Savarese, 2018)
- **DiversitySampling**: K-center greedy and k-means++ for representativeness
- **BADGE**: Diverse gradient embeddings for batch selection (Ash et al., 2020)

### OraclePool
- Human-in-the-loop annotation interface
- Multi-annotator consensus aggregation
- Annotation quality tracking and inter-annotator agreement

### BudgetManager
- Per-round budget allocation with cost-aware selection
- ROI tracking per labeling round
- Budget optimization across annotation campaigns

### StoppingEvaluator
- Convergence detection via diminishing returns analysis
- Statistical stopping criteria (performance plateau)
- Configurable patience and minimum improvement thresholds

## Interface Definitions

```typescript
interface QueryResult {
  indices: number[];
  scores: Map<number, number>;
  strategy: QueryStrategyType;
  batchSize: number;
  diversityScore: number;
}

interface ActiveLearningState {
  round: number;
  labeledIndices: Set<number>;
  unlabeledIndices: Set<number>;
  performanceHistory: PerformanceEntry[];
  budgetRemaining: number;
  totalLabeled: number;
}

class ActiveLearner {
  constructor(config: ActiveLearnerConfig);
  query(pool: UnlabeledPool, batchSize: number): Promise<QueryResult>;
  teach(annotations: AnnotationResponse[]): Promise<void>;
  evaluate(): Promise<PerformanceEntry>;
  setStrategy(strategy: QueryStrategyType): void;
  compareStrategies(pool: UnlabeledPool, strategies: QueryStrategyType[]): Promise<StrategyComparison>;
  getState(): ActiveLearningState;
  shouldStop(): Promise<{ stop: boolean; reason: string }>;
  queryBatch(pool: UnlabeledPool, rounds: number, batchSize: number): AsyncGenerator<QueryResult>;
}

enum QueryStrategyType {
  UNCERTAINTY_ENTROPY = 'uncertainty_entropy',
  UNCERTAINTY_MARGIN = 'uncertainty_margin',
  UNCERTAINTY_LEAST_CONFIDENCE = 'uncertainty_lc',
  QUERY_BY_COMMITTEE = 'qbc',
  BALD = 'bald',
  BATCH_BALD = 'batch_bald',
  CORESET = 'coreset',
  BADGE = 'badge',
  RANDOM = 'random'
}
```

## Configuration

```typescript
interface ActiveLearnerConfig {
  strategy: QueryStrategyType;
  batchSize: number;
  budget: { maxSamples: number; maxRounds: number; costPerSample?: number };
  committee: { size: number; diversityMethod: 'bootstrap' | 'dropout' | 'hyperparameter' };
  bayesian: { mcDropoutSamples: number; acquisitionFunction: 'bald' | 'max_entropy' | 'variation_ratio' };
  stopping: { minImprovement: number; patienceRounds: number; confidenceLevel: number };
  warmStart: { initialSamples: number; stratified: boolean };
}
```

## Testing Strategy

- Unit tests for each query strategy
- Synthetic experiments comparing strategies on known distributions
- Integration tests for full active learning loops
- Benchmark against random sampling baseline
- Multi-round convergence tests
- Budget exhaustion and edge case tests

## References

- Settles, B. (2009). "Active Learning Literature Survey." University of Wisconsin-Madison.
- Gal, Y., Islam, R., & Ghahramani, Z. (2017). "Deep Bayesian Active Learning with Image Data." ICML.
- Sener, O. & Savarese, S. (2018). "Active Learning for Convolutional Neural Networks: A Core-Set Approach." ICLR.
- Ash, J. T., et al. (2020). "Deep Batch Active Learning by Diverse, Uncertain Gradient Lower Bounds." ICLR.
- Kirsch, A., van Amersfoort, J., & Gal, Y. (2019). "BatchBALD." NeurIPS.

---

| ← [Phase 61.1: DataQualityAssessor](Phase-61-Data-Quality-Assessor) | [Home](Home) | [Phase 61.3: AugmentationEngine](Phase-61-Augmentation-Engine) → |
