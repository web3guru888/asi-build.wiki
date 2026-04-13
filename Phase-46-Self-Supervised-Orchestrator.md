# Phase 46.5: SelfSupervisedOrchestrator — Unified SSL Pipeline & Downstream Adaptation

> **Issue**: [#909](https://github.com/web3guru888/asi-build/issues/909) | **Discussions**: [S&T #918](https://github.com/web3guru888/asi-build/discussions/918) · [Q&A #919](https://github.com/web3guru888/asi-build/discussions/919)

## Overview

The SelfSupervisedOrchestrator unifies the complete self-supervised learning lifecycle — from augmentation and pretext task selection through pre-training, evaluation, and downstream task adaptation. It integrates all Phase 46 components (ContrastiveLearner, MaskedPredictor, AugmentationEngine, RepresentationEvaluator) into a cohesive, configurable pipeline.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│             SelfSupervisedOrchestrator                │
├─────────────────────────────────────────────────────┤
│                                                       │
│  Raw Data ──→ AugmentationEngine (#907)               │
│                    ↓                                  │
│  ┌─────────────────────────────────────┐             │
│  │      Pretext Task Selector          │             │
│  │  Images → SimCLR/BYOL/MAE          │             │
│  │  Text → MLM/SimCSE                  │             │
│  │  Multimodal → Joint Masked          │             │
│  └─────────────────────────────────────┘             │
│                    ↓                                  │
│  ContrastiveLearner (#905) ←or→ MaskedPredictor (#906)│
│                    ↓                                  │
│  RepresentationEvaluator (#908)                       │
│                    ↓                                  │
│  ┌─────────────────────────────────────┐             │
│  │    Downstream Adaptation            │             │
│  │  Fine-tune │ Linear │ LoRA │ Few-shot│             │
│  └─────────────────────────────────────┘             │
│                    ↓                                  │
│  ┌─────────────────────────────────────┐             │
│  │    Multi-Method Ensemble            │             │
│  │  Concat │ Average │ Soup │ Distill  │             │
│  └─────────────────────────────────────┘             │
│                    ↓                                  │
│              AdaptedModels                            │
└─────────────────────────────────────────────────────┘
```

## Pipeline Stages

### 1. Pretext Task Selection
- Analyze data characteristics (modality, size, domain)
- Score candidate methods based on data fit
- Optionally run quick validation round to rank methods
- Support hybrid training (contrastive + masked simultaneously)

### 2. Curriculum Scheduling
| Curriculum | Schedule | Effect |
|-----------|----------|--------|
| Augmentation strength | Weak → Strong | Stable early training |
| Mask ratio | Low → High | Progressive difficulty |
| Resolution | Small → Large | Computational efficiency |
| Data difficulty | Easy → Hard | Better convergence |
| Learning rate | Warm-up → Cosine decay | Training stability |

### 3. Downstream Adaptation
- **Full fine-tuning**: Update all parameters with small LR
- **Linear probing**: Frozen backbone + linear head
- **Partial fine-tuning**: Freeze early layers, fine-tune later layers
- **LoRA**: Low-rank adapter modules for parameter efficiency
- **Few-shot**: Prototypical initialization from support set

### 4. Ensemble Methods
- **Feature concatenation**: Combine representations from multiple SSL methods
- **Weighted average**: Weight by downstream task performance
- **Model soup**: Average checkpoint weights across training runs
- **Knowledge distillation**: Train single student from ensemble teacher

## Interface

```python
class SelfSupervisedOrchestrator:
    def orchestrate(self, data, downstream_tasks, config) -> AdaptedModels
    def select_pretext_task(self, data, available_methods) -> Tuple[str, SSLConfig]
    def adapt_to_downstream(self, encoder, task, strategy) -> AdaptedModel
    def create_ensemble(self, encoders, method) -> nn.Module
```

## Integration Map

| Component | Issue | Role in Pipeline |
|-----------|-------|-----------------|
| ContrastiveLearner | #905 | Contrastive pre-training |
| MaskedPredictor | #906 | Masked prediction pre-training |
| AugmentationEngine | #907 | View generation & augmentation |
| RepresentationEvaluator | #908 | Quality assessment & benchmarking |
| SelfSupervisedOrchestrator | #909 | Pipeline orchestration & adaptation |

## References

- Liu et al. (2021) "Self-Supervised Learning: Generative or Contrastive" — Survey
- Chen et al. (2020) "Big Self-Supervised Models are Strong Semi-Supervised Learners"
- Hu et al. (2022) "LoRA: Low-Rank Adaptation of Large Language Models"
- Wortsman et al. (2022) "Model Soups: Averaging Weights of Multiple Fine-tuned Models"
- Bengio et al. (2009) "Curriculum Learning"
