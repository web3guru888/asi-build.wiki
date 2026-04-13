# Phase 45.1: KnowledgeDistiller

## Overview

The KnowledgeDistiller implements teacher-student knowledge distillation, enabling efficient transfer of knowledge from large, accurate teacher models to compact student networks. This component supports multiple distillation strategies including soft target transfer, feature matching, attention transfer, and contrastive representation distillation.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    KnowledgeDistiller                        │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Distillation Strategy Router              │   │
│  └──────────┬──────────┬──────────┬──────────┬──────────┘   │
│             │          │          │          │               │
│  ┌──────────▼─┐ ┌──────▼─────┐ ┌─▼────────┐ ┌▼───────────┐│
│  │ Soft Target │ │  Feature   │ │Attention │ │Contrastive ││
│  │ Distiller   │ │  Matcher   │ │Transfer  │ │ Rep Distill││
│  │ (Hinton)    │ │ (FitNets)  │ │(Zagoruyko│ │  (CRD)     ││
│  └──────┬──────┘ └──────┬─────┘ └────┬─────┘ └─────┬──────┘│
│         │               │            │              │       │
│  ┌──────▼───────────────▼────────────▼──────────────▼──┐   │
│  │            Combined Loss Aggregator                  │   │
│  │  L = α·L_task + β·L_soft + γ·L_feat + δ·L_attn     │   │
│  └──────────────────────┬──────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼──────────────────────────────┐   │
│  │          Progressive Distillation Manager            │   │
│  │  Teacher → TA₁ → TA₂ → ... → Student                │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### Soft Target Distillation (Hinton et al. 2015)

The core idea is to train the student network to match the softened probability distribution of the teacher:

```
q_i = exp(z_i / T) / Σ_j exp(z_j / T)

L_KD = α · L_CE(y, σ(z_s)) + (1-α) · T² · L_KL(σ(z_t/T), σ(z_s/T))
```

Where:
- `T` = temperature parameter (typically 2–20)
- `z_t, z_s` = teacher/student logits
- `α` = hard/soft loss balance weight
- `T²` scaling compensates for gradient magnitude reduction

### Feature Matching (FitNets)

Intermediate hint layers guide student learning:

```
L_feat = Σ_l || r_l(F_s^l) - F_t^l ||²

where r_l is a learnable projection layer matching dimensions
```

### Attention Transfer

Transfer spatial attention maps between teacher and student:

```
A(F) = Σ_c |F_c|^p    (channel-wise aggregation)

L_attn = Σ_l || A(F_s^l)/||A(F_s^l)||₂ - A(F_t^l)/||A(F_t^l)||₂ ||₂
```

### Contrastive Representation Distillation (CRD)

Uses contrastive loss to transfer structural knowledge:

```
L_CRD = -E[log(h(f_t, f_s))] - N·E[log(1 - h(f_t, f_s'))]

where h is a critic function and f_s' are negative samples
```

## API Reference

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `distill()` | teacher, student, data, strategy, T, α | `CompressedModel` | Execute knowledge distillation |
| `extract_knowledge()` | teacher, data | `KnowledgeRepresentation` | Extract transferable knowledge |
| `progressive_distill()` | teacher, student_chain, data | `CompressedModel` | Multi-step progressive distillation |
| `self_distill()` | model, data, generations | `CompressedModel` | Born-Again Network self-distillation |

## Configuration

```yaml
distillation:
  strategy: "soft_target"          # soft_target|feature_match|attention|crd|combined
  temperature: 4.0                  # Temperature for soft targets
  alpha: 0.7                        # Hard loss weight
  beta: 0.3                         # Soft/distillation loss weight
  feature_matching:
    hint_layers: [4, 8, 12]         # Teacher layers to match
    projection: "linear"            # linear|conv|mlp
    loss: "l2"                      # l2|cosine|smooth_l1
  attention_transfer:
    attention_type: "spatial"       # spatial|channel|both
    p: 2                            # Attention aggregation power
  crd:
    memory_size: 16384              # Negative sample buffer size
    embedding_dim: 128              # Representation dimension
    temperature: 0.07               # Contrastive temperature
  progressive:
    chain_length: 3                 # Number of teacher assistants
    size_reduction: 0.5             # Size ratio between chain steps
  training:
    epochs: 100
    lr: 0.01
    scheduler: "cosine"
    batch_size: 128
```

## References

- Hinton, G., Vinyals, O., & Dean, J. (2015). "Distilling the Knowledge in a Neural Network." *arXiv:1503.02531*
- Romero, A., et al. (2015). "FitNets: Hints for Thin Deep Nets." *ICLR 2015*
- Zagoruyko, S., & Komodakis, N. (2017). "Paying More Attention to Attention." *ICLR 2017*
- Tian, Y., Krishnan, D., & Isola, P. (2020). "Contrastive Representation Distillation." *ICLR 2020*
- Furlanello, T., et al. (2018). "Born Again Neural Networks." *ICML 2018*

---
> **Issue**: [#889](https://github.com/web3guru888/asi-build/issues/889) | **Planning**: [#888](https://github.com/web3guru888/asi-build/discussions/888) | **Show & Tell**: [#894](https://github.com/web3guru888/asi-build/discussions/894) | **Q&A**: [#895](https://github.com/web3guru888/asi-build/discussions/895)
