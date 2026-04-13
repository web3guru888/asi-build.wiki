# Phase 46.1: ContrastiveLearner — Contrastive & Non-Contrastive Self-Supervised Methods

> **Issue**: [#905](https://github.com/web3guru888/asi-build/issues/905) | **Discussions**: [S&T #910](https://github.com/web3guru888/asi-build/discussions/910) · [Q&A #911](https://github.com/web3guru888/asi-build/discussions/911)

## Overview

The ContrastiveLearner implements state-of-the-art contrastive and non-contrastive self-supervised learning methods for learning visual and multimodal representations without labeled data. It supports multiple paradigms from InfoNCE-based contrastive methods (SimCLR, MoCo) to correlation-based non-contrastive approaches (BYOL, Barlow Twins, VICReg).

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                ContrastiveLearner                     │
├─────────────────────────────────────────────────────┤
│  ┌──────────┐   ┌──────────┐   ┌──────────────┐    │
│  │  SimCLR   │   │   MoCo   │   │     BYOL     │    │
│  │ NT-Xent   │   │ Momentum │   │ Online/Target│    │
│  │ Proj Head │   │ Queue    │   │ EMA Update   │    │
│  └──────────┘   └──────────┘   └──────────────┘    │
│  ┌──────────────┐   ┌──────────────────────┐       │
│  │ Barlow Twins  │   │       VICReg         │       │
│  │ Cross-Corr    │   │ Var+Inv+Cov Reg     │       │
│  │ Redundancy    │   │ No special tricks    │       │
│  └──────────────┘   └──────────────────────┘       │
│  ┌─────────────────────────────────────────────┐    │
│  │           Multi-View Generator               │    │
│  │  2 global + N local crops, cross-modal views │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

## Methods

### SimCLR (Simple Contrastive Learning of Representations)
- **Loss**: NT-Xent (normalized temperature-scaled cross-entropy)
- **Architecture**: Encoder → Projection Head (MLP with ReLU)
- **Key insight**: Large batch sizes provide more negatives → better representations
- **Temperature**: τ controls concentration of distribution (typical: 0.07–0.5)

### MoCo (Momentum Contrast)
- **Momentum encoder**: Target network updated via EMA (m=0.999)
- **Queue**: Dynamic dictionary of encoded keys (size 65536)
- **Benefit**: Decouples dictionary size from batch size
- **Progression**: v1 (ResNet) → v2 (+ projection head, cosine schedule) → v3 (ViT backbone)

### BYOL (Bootstrap Your Own Latent)
- **Online network**: Encoder + Projector + Predictor
- **Target network**: Encoder + Projector (EMA-updated, no predictor)
- **No negatives**: Avoids collapse through architectural asymmetry
- **Critical**: Stop-gradient on target network prevents trivial solutions

### Barlow Twins
- **Objective**: Make cross-correlation matrix of twin outputs approach identity
- **Invariance term**: Diagonal elements → 1 (same features agree)
- **Redundancy reduction**: Off-diagonal elements → 0 (different features decorrelate)
- **Simplicity**: No asymmetric networks, no momentum, no large batches

### VICReg
- **Variance**: Maintain feature std > threshold (prevents collapse)
- **Invariance**: MSE between positive pair representations
- **Covariance**: Decorrelate feature dimensions (reduce redundancy)
- **Advantage**: Robust to batch size, no architectural tricks needed

## Interface

```python
class ContrastiveLearner:
    def learn_representations(self, data, method, config) -> Encoder
    def generate_views(self, batch, num_views, augmentation_policy) -> List[Tensor]
    def compute_loss(self, z1, z2, method, temperature) -> Tensor
```

## Key Parameters

| Parameter | SimCLR | MoCo | BYOL | Barlow Twins | VICReg |
|-----------|--------|------|------|--------------|--------|
| Batch Size | 4096 | 256 | 256 | 2048 | 2048 |
| Temperature | 0.07 | 0.07 | — | — | — |
| Momentum | — | 0.999 | 0.996→1.0 | — | — |
| Projection Dim | 128 | 128 | 256 | 8192 | 8192 |
| Requires Negatives | Yes | Yes | No | No | No |

## References

- Chen et al. (2020) "A Simple Framework for Contrastive Learning of Visual Representations"
- He et al. (2020) "Momentum Contrast for Unsupervised Visual Representation Learning"
- Grill et al. (2020) "Bootstrap Your Own Latent: A New Approach to Self-Supervised Learning"
- Zbontar et al. (2021) "Barlow Twins: Self-Supervised Learning via Redundancy Reduction"
- Bardes et al. (2022) "VICReg: Variance-Invariance-Covariance Regularization"
