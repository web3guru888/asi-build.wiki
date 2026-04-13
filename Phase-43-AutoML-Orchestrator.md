# Phase 43.5 — AutoMLOrchestrator

## Overview
The AutoMLOrchestrator is the capstone component of Phase 43, unifying search space design, neural architecture search, hyperparameter tuning, and pipeline assembly into a cohesive AutoML framework. It features meta-learning warm-starts, intelligent resource scheduling, ensemble selection, and production model export.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      AutoMLOrchestrator                         │
│         (meta-learning · resource scheduling · ensemble)        │
├───────────┬───────────┬────────────────┬────────────────────────┤
│ Search    │   NAS     │ Hyperparameter │    Pipeline            │
│ Space     │ Controller│    Tuner       │    Assembler           │
│ Designer  │           │                │                        │
├───────────┼───────────┼────────────────┼────────────────────────┤
│ §43.1     │ §43.2     │ §43.3          │ §43.4                  │
└───────────┴───────────┴────────────────┴────────────────────────┘
        ↕               ↕                    ↕
┌─────────────────────────────────────────────────────────────────┐
│                    Meta-Learning Engine                          │
│  Dataset fingerprinting · Warm-starting · Performance matrix    │
├─────────────────────────────────────────────────────────────────┤
│                    Resource Scheduler                            │
│  GPU allocation · Time budgets · Parallel evaluation · Caching  │
├─────────────────────────────────────────────────────────────────┤
│                    Ensemble Selector                             │
│  Model aggregation · Diversity metrics · Pareto optimization    │
└─────────────────────────────────────────────────────────────────┘
```

## End-to-End AutoML Flow

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Data    │───▶│  Meta-   │───▶│  Search  │───▶│ Ensemble │
│ Analysis │    │ Learning │    │ & Tune   │    │ Selection│
└──────────┘    └──────────┘    └──────────┘    └──────────┘
     │               │               │               │
     ▼               ▼               ▼               ▼
 Profile         Warm-start      Model pool      Final model
 dataset         configs         (ranked)         (deployed)
```

### Phase 1: Data Analysis
- Automatic type inference (numeric, categorical, text, datetime)
- Statistical profiling (distributions, correlations, missing patterns)
- Dataset fingerprinting for meta-learning

### Phase 2: Meta-Learning Warm-Start
- Compute dataset fingerprint using meta-features
- Find similar datasets in the meta-knowledge base
- Transfer top-performing configurations as starting points
- Reduces search time by ≥60%

### Phase 3: Search & Tuning
- Construct search space from data profile
- Execute NAS (if enabled) for architecture discovery
- Run hyperparameter optimization on model portfolio
- Parallel evaluation with resource scheduling
- Early stopping of poor performers (Hyperband)

### Phase 4: Ensemble Selection
- Collect top-K models from search
- Evaluate ensemble diversity
- Build stacked/weighted/greedy ensemble
- Validate on held-out data

### Phase 5: Model Export
- Refit on full training data
- Export in requested format (ONNX, TorchScript, SavedModel)
- Generate deployment artifacts and documentation

## Meta-Learning Engine

### Dataset Fingerprinting

Meta-features computed for each dataset:

| Category | Features |
|----------|----------|
| Simple | num_instances, num_features, num_classes, class_balance |
| Statistical | mean_correlation, mean_entropy, skewness, kurtosis |
| Information-theoretic | mutual_information, class_entropy, noise_signal_ratio |
| Landmarking | decision_stump_acc, linear_svm_acc, 1nn_acc, small_rf_acc |
| Complexity | fisher_ratio, volume_overlap, border_examples |

### Performance Matrix

A matrix M where M[i,j] = performance of algorithm j on dataset i:
- Used to find which algorithms work well on similar datasets
- Matrix completion for unseen combinations
- Collaborative filtering for algorithm recommendation

### Warm-Start Transfer

```
1. Compute fingerprint F for new dataset D
2. Find k=25 most similar datasets by L2 distance in meta-feature space
3. Retrieve top-3 configurations for each similar dataset
4. Rank by expected performance (weighted by dataset similarity)
5. Use top-10 as initial configurations for search
```

## Resource Scheduling

### Budget Allocation
The resource scheduler distributes compute across competing tasks:

- **Time budget** — wall-clock time limit for entire AutoML run
- **Memory budget** — maximum memory per worker
- **GPU allocation** — fair scheduling across parallel evaluations
- **Caching** — memoize evaluated configurations

### Adaptive Reallocation
Uses multi-armed bandit (successive halving) to reallocate resources:
- Start with many low-fidelity evaluations
- Progressively allocate more resources to promising candidates
- Kill poor performers early

## Ensemble Selection

### Diversity Metrics
- **Prediction disagreement** — pairwise disagreement rate
- **Q-statistic** — correlation of correct/incorrect predictions
- **Double-fault measure** — proportion where both classifiers err
- **Entropy-based diversity** — ensemble prediction entropy

### Pareto Optimization
For multi-objective scenarios (accuracy vs. latency vs. model size):
- Track Pareto front of non-dominated solutions
- User-specified preference weights
- Knee-point selection for automatic trade-off

## Export Formats

| Format | Use Case |
|--------|----------|
| ONNX | Cross-framework deployment |
| TorchScript | PyTorch production serving |
| SavedModel | TensorFlow Serving |
| PMML | Legacy system integration |
| Custom | Framework-specific optimization |

## Academic References
- He et al. (2021) — AutoML: A Survey of the State-of-the-Art
- Elsken et al. (2019) — Neural Architecture Search: A Survey
- Feurer et al. (2015) — Auto-sklearn: Meta-learning + Ensemble Selection
- Erickson et al. (2020) — AutoGluon-Tabular: Robust and Accurate AutoML
- Vanschoren (2019) — Meta-Learning: A Survey

## Related
- **Issue**: [#861](https://github.com/web3guru888/asi-build/issues/861)
- **Discussions**: [S&T #870](https://github.com/web3guru888/asi-build/discussions/870) · [Q&A #871](https://github.com/web3guru888/asi-build/discussions/871)
- **Previous**: [Phase 43.4 — Pipeline Assembler](Phase-43-Pipeline-Assembler)
- **Planning**: [#856](https://github.com/web3guru888/asi-build/discussions/856)
- **Builds on**: [43.1 #857](https://github.com/web3guru888/asi-build/issues/857) · [43.2 #858](https://github.com/web3guru888/asi-build/issues/858) · [43.3 #859](https://github.com/web3guru888/asi-build/issues/859) · [43.4 #860](https://github.com/web3guru888/asi-build/issues/860)
