# Phase 59.3 — PromptTuner: Soft Prompt & Prefix Tuning Framework

## Overview
The **PromptTuner** manages soft prompt tuning, prefix tuning, and P-tuning methods for parameter-efficient adaptation. These approaches prepend learnable continuous embeddings to inputs or hidden states, keeping the entire base model frozen while achieving task-specific performance with as few as ~0.01% trainable parameters.

## Architecture

### Prompt Tuning Methods Comparison
```
┌──────────────────────────────────────────────────────────────────┐
│                    Prompt Tuning Methods                          │
│                                                                   │
│  Soft Prompt (Lester):    Prefix Tuning (Li & Liang):            │
│  ┌────────────────────┐   ┌─────────────────────────────┐        │
│  │ [P₁ P₂...Pₙ] [x₁ x₂]│   │ Layer L:  [Pᴸ₁...Pᴸₖ][h₁ h₂] │ │
│  │     ↓                 │   │ Layer 2:  [P²₁...P²ₖ][h₁ h₂]  │ │
│  │  Embedding only       │   │ Layer 1:  [P¹₁...P¹ₖ][h₁ h₂]  │ │
│  │  (input layer)        │   │ Input:    [P⁰₁...P⁰ₖ][x₁ x₂]  │ │
│  └────────────────────┘   └─────────────────────────────┘        │
│                                                                   │
│  P-Tuning v2 (Liu):                                             │
│  ┌─────────────────────────────────┐                             │
│  │ Layer L: [Pᴸ₁ ★ Pᴸ₂ ★ Pᴸ₃][h] │  ★ = anchor tokens        │
│  │ Layer 2: [P²₁ ★ P²₂ ★ P²₃][h] │  Deep prompts at           │
│  │ Layer 1: [P¹₁ ★ P¹₂ ★ P¹₃][h] │  every layer               │
│  └─────────────────────────────────┘                             │
└──────────────────────────────────────────────────────────────────┘
```

### Prompt Pool Architecture
```
┌───────────────────────────────────────────────────┐
│                  Prompt Pool                       │
│                                                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │ Prompt_A  │ │ Prompt_B  │ │ Prompt_C  │  ...    │
│  │ (task:NLI)│ │(task:QA)  │ │(task:sum) │          │
│  └─────┬────┘ └─────┬────┘ └─────┬────┘          │
│        │             │             │                │
│        ▼             ▼             ▼                │
│  ┌─────────────────────────────────────────┐      │
│  │          Prompt Selector                 │      │
│  │  (key-based retrieval / learned routing) │      │
│  └──────────────────┬──────────────────────┘      │
│                     │                              │
│        ┌────────────▼────────────┐                 │
│        │  Selected/Composed Prompt│                 │
│        │  [P_selected₁...Pₙ]     │                 │
│        └─────────────────────────┘                 │
└───────────────────────────────────────────────────┘
```

### Initialization Strategies

| Strategy | Method | Best For |
|----------|--------|----------|
| **Random** | Random uniform/normal initialization | General tasks |
| **Vocab-based** | Initialize from class label embeddings | Classification |
| **Text-based** | Initialize from task description embeddings | Domain transfer |
| **Transferred** | Initialize from related task's trained prompt | Few-shot |
| **Ensembled** | Average multiple random initializations | Robustness |

### Prefix Tuning Reparameterization
```
Instead of directly optimizing P_k, P_v:

P_θ[i,:] = MLP_θ(P_raw[i,:])

Where MLP is a 2-layer feedforward network that:
1. Provides training stability (prevents prompt collapse)
2. Can be discarded at inference (only keep final P)
3. Acts as regularizer during optimization
```

## Configuration

```python
class SoftPromptConfig:
    num_virtual_tokens: int = 50       # Number of soft prompt tokens
    prompt_init: str = "random"         # random, vocab, text, transferred
    init_text: Optional[str] = None     # Text for text-based init
    token_dim: int = 4096               # Model hidden dimension

class PrefixConfig:
    prefix_length: int = 30            # Prefix tokens per layer
    prefix_projection: bool = True      # Use MLP reparameterization
    prefix_hidden_size: int = 512       # MLP hidden dimension
    num_layers: int = 32                # Number of transformer layers

class PTuningConfig:
    num_virtual_tokens: int = 20        # Continuous prompt tokens per layer
    encoder_type: str = "mlp"           # mlp or lstm
    encoder_hidden_size: int = 256      # Prompt encoder hidden dim
    num_attention_heads: int = 8        # For deep prompt attention
    num_transformer_submodules: int = 2 # Attention + FFN per layer
```

## Performance Comparison

| Method | Params | SuperGLUE (7B) | Generation (7B) | Few-shot |
|--------|--------|---------------|----------------|----------|
| Soft Prompt (50 tokens) | 0.01% | 89.2 | 34.1 ROUGE | Good |
| Prefix Tuning (30) | 0.1% | 91.4 | 37.8 ROUGE | Better |
| P-Tuning v2 (20/layer) | 0.1% | 92.1 | 38.2 ROUGE | Best |
| Full Fine-Tuning | 100% | 93.5 | 39.1 ROUGE | N/A |
| LoRA (r=16) | 0.12% | 92.8 | 38.9 ROUGE | Good |

### Scaling Behavior
- At **10B+ parameters**: Prompt tuning matches full fine-tuning
- At **1B parameters**: Gap of ~5% (use prefix tuning or P-tuning v2)
- At **<1B parameters**: Prompt tuning underperforms significantly

## References
- [Lester et al. (2021)](https://arxiv.org/abs/2104.08691) — The Power of Scale for Parameter-Efficient Prompt Tuning
- [Li & Liang (2021)](https://arxiv.org/abs/2101.00190) — Prefix-Tuning: Optimizing Continuous Prompts
- [Liu et al. (2022)](https://arxiv.org/abs/2110.07602) — P-Tuning v2: Prompt Tuning Can Be Comparable to Fine-tuning
- [Gu et al. (2022)](https://arxiv.org/abs/2109.04332) — PPT: Pre-trained Prompt Tuning
- [Wang et al. (2023)](https://arxiv.org/abs/2303.02861) — Multitask Prompt Tuning

## Related
- **Issue**: [#1116](https://github.com/web3guru888/asi-build/issues/1116)
- **Discussion**: [#1123](https://github.com/web3guru888/asi-build/discussions/1123) (Show & Tell) | [#1124](https://github.com/web3guru888/asi-build/discussions/1124) (Q&A)
- **Planning**: [#1113](https://github.com/web3guru888/asi-build/discussions/1113)
- **Previous**: [Phase 59.2 — AdapterManager](Phase-59-Adapter-Manager)
- **Next**: [Phase 59.4 — QuantizedFineTuner](Phase-59-Quantized-Fine-Tuner)
