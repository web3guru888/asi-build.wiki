# Phase 38.4 — DataPartitioner

## Overview

The DataPartitioner manages non-IID data distribution challenges in federated learning. Implements realistic heterogeneous partition strategies including Dirichlet allocation, pathological partitioning, quantity skew, and feature distribution skew. Provides data quality assessment tools, client selection strategies, and heterogeneity metrics for experimental evaluation.

**Issue**: [#775](https://github.com/web3guru888/asi-build/issues/775) | **Phase**: 38 — Federated Learning & Privacy-Preserving AI

## Architecture

```
┌───────────────────────────────────────────────────┐
│               DataPartitioner                      │
│  ┌─────────────────────────────────────────────┐  │
│  │       PartitionStrategy (ABC)                │  │
│  │  IID │ Dirichlet │ Pathological │ Quantity  │  │
│  │  Feature Skew │ Label Skew                   │  │
│  └─────────────────────────────────────────────┘  │
│  ┌─────────────────────────────────────────────┐  │
│  │       DataQualityAssessor                    │  │
│  │  KL Divergence │ EMD │ Class Imbalance      │  │
│  └─────────────────────────────────────────────┘  │
│  ┌─────────────────────────────────────────────┐  │
│  │       ClientSelector                         │  │
│  │  Random │ Power-of-choice │ Loss-based      │  │
│  │  Diversity │ Fairness-aware                  │  │
│  └─────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────┘
```

## Partition Strategies

### Dirichlet (Hsu et al., 2019)
Sample per-client label proportions from `Dir(α)`:
- `α → 0`: Extreme non-IID (1 class per client)
- `α = 0.5`: Moderate heterogeneity (standard benchmark)
- `α → ∞`: Approaches IID distribution

### Pathological (McMahan et al., 2017)
Each client receives exactly K classes. K=2 is the standard stress test.

### Quantity Skew
Client dataset sizes follow log-normal distribution, modeling real-world data imbalance.

### Feature Skew
Same labels but different feature distributions per client (covariate shift).

## API

```python
class DataPartitioner:
    def partition(labels: ndarray, config: PartitionConfig) -> List[ClientPartition]
    def assess_quality(partition: ClientPartition, global_dist: Dict) -> float
    def select_clients(partitions: List[ClientPartition], num: int, strategy: Strategy) -> List[str]
    def compute_heterogeneity(partitions: List[ClientPartition]) -> PartitionReport
    def rebalance(partitions: List[ClientPartition], target_kl: float) -> List[ClientPartition]
    def visualize_distribution(partitions: List[ClientPartition]) -> Dict[str, Any]
```

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `partition_type` | PartitionType | DIRICHLET | Partitioning strategy |
| `num_clients` | int | 100 | Number of federated clients |
| `dirichlet_alpha` | float | 0.5 | Dirichlet concentration (lower = more heterogeneous) |
| `pathological_classes` | int | 2 | Classes per client (pathological mode) |
| `min_samples_per_client` | int | 10 | Minimum sample guarantee |
| `seed` | int | 42 | Random seed for reproducibility |

## Heterogeneity Metrics

| Metric | Range | Interpretation |
|--------|-------|----------------|
| KL Divergence | [0, ∞) | Client vs global label distribution divergence |
| Earth Mover's Distance | [0, ∞) | Optimal transport distance between distributions |
| Class Imbalance Ratio | [1, ∞) | Max class count / min class count per client |

## References

- Hsu et al. (2019) — Measuring the Effects of Non-Identical Data Distribution for Federated Visual Classification
- Li et al. (2022) — Federated Learning on Non-IID Data Silos: A Survey
- Kairouz et al. (2021) — Advances and Open Problems in Federated Learning
- Zhao et al. (2018) — Federated Learning with Non-IID Data

## Related

- [Phase 38.1 — FederatedAggregator](Phase-38-Federated-Aggregator) — aggregation handles non-IID
- [Phase 38.5 — FederatedOrchestrator](Phase-38-Federated-Orchestrator) — client selection integration
- [Phase 37.1 — ParticleSwarmOptimizer](Phase-37-Particle-Swarm-Optimizer) — population-based optimization
