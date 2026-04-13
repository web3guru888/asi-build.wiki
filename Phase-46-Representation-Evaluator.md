# Phase 46.4: RepresentationEvaluator — Representation Quality Assessment

> **Issue**: [#908](https://github.com/web3guru888/asi-build/issues/908) | **Discussions**: [S&T #916](https://github.com/web3guru888/asi-build/discussions/916) · [Q&A #917](https://github.com/web3guru888/asi-build/discussions/917)

## Overview

The RepresentationEvaluator provides standardized evaluation protocols for assessing the quality of self-supervised learned representations. It enables objective comparison between SSL methods through linear probing, few-shot evaluation, representation geometry analysis, and similarity metrics.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│              RepresentationEvaluator                  │
├─────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │
│  │Linear Probe  │  │  k-NN Eval  │  │ Few-Shot   │  │
│  │ Frozen feats │  │ No training │  │ N-way K-sh │  │
│  │ + classifier │  │ Direct eval │  │ Prototyp.  │  │
│  └─────────────┘  └─────────────┘  └────────────┘  │
│  ┌─────────────────────────────────────────────┐    │
│  │              CKA Analysis                    │    │
│  │  Linear CKA │ RBF CKA │ Mini-batch CKA     │    │
│  │  Layer-wise similarity │ Cross-model compare │    │
│  └─────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────┐    │
│  │        Geometry & Information Metrics         │    │
│  │  Uniformity │ Alignment │ Effective Rank     │    │
│  │  MI Estimation │ Covariance Spectrum         │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

## Evaluation Protocols

### Linear Probing
1. Freeze the SSL-trained encoder
2. Train a single linear layer on labeled data
3. Sweep learning rate: {0.01, 0.1, 1.0, 3.0, 10.0, 30.0}
4. Report top-1 and top-5 accuracy
5. Standard benchmarks: ImageNet, CIFAR-10, CIFAR-100, STL-10

### k-Nearest Neighbors (k-NN)
- No training required — pure feature space evaluation
- Weighted voting with temperature τ=0.07
- Standard k values: 10, 20, 200
- Efficient approximate k-NN for large-scale datasets

### Few-Shot Classification
- 5-way 1-shot and 5-way 5-shot protocols
- Prototypical evaluation: classify by nearest class mean
- 600+ episodes for stable confidence intervals
- Cross-domain evaluation on Meta-Dataset

### Representation Geometry
| Metric | Measures | Good Value |
|--------|----------|------------|
| Alignment | Distance between positive pairs | Low |
| Uniformity | Distribution on hypersphere | Low (uniform) |
| Effective Rank | Number of significant dimensions | High |
| Isotropy | Feature direction uniformity | High |
| Collapse | Dimensional collapse severity | 0 (no collapse) |

## Interface

```python
class RepresentationEvaluator:
    def evaluate(self, encoder, benchmark, protocol) -> QualityReport
    def linear_probe(self, encoder, train_data, test_data, num_classes) -> ProbeResult
    def compute_cka(self, reps_a, reps_b, kernel) -> float
    def measure_geometry(self, representations) -> GeometryMetrics
```

## References

- Kornblith et al. (2019) "Similarity of Neural Network Representations Revisited" (CKA)
- Wang & Isola (2020) "Understanding Contrastive Representation Learning through Alignment and Uniformity"
- Belghazi et al. (2018) "Mutual Information Neural Estimation" (MINE)
- Triantafillou et al. (2020) "Meta-Dataset: A Dataset of Datasets for Few-Shot Learning"
