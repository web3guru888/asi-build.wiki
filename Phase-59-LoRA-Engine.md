# Phase 59.1 — LoRAEngine: Low-Rank Adaptation Module

## Overview
The **LoRAEngine** implements Low-Rank Adaptation (LoRA) for parameter-efficient fine-tuning of large pre-trained models. By decomposing weight updates into low-rank matrices ΔW = BA where B ∈ ℝ^{d×r} and A ∈ ℝ^{r×k}, LoRA achieves comparable fine-tuning quality with only ~0.1% trainable parameters.

## Architecture

### Core Components
```
┌─────────────────────────────────────────────────┐
│                   LoRAEngine                     │
│                                                  │
│  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ Rank Selector │  │    Target Module Finder   │ │
│  │ (adaptive/   │  │  (Q,K,V,O,MLP scanning)  │ │
│  │  fixed/sched)│  └──────────────────────────┘ │
│  └──────────────┘                                │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │           LoRA Layer Wrapper              │   │
│  │  W_out = W_frozen(x) + (α/r) · B(A(x))  │   │
│  │                                           │   │
│  │  ┌─────┐   ┌─────┐   ┌─────┐            │   │
│  │  │  A  │ → │ drop│ → │  B  │            │   │
│  │  │(r×k)│   │ out │   │(d×r)│            │   │
│  │  └─────┘   └─────┘   └─────┘            │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ Adapter Merger│  │    Multi-LoRA Manager    │ │
│  │ (TIES/DARE/  │  │  (stacking, hot-swap,    │ │
│  │  linear)     │  │   merge & unload)        │ │
│  └──────────────┘  └──────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

### LoRA Mathematics
Standard LoRA decomposes weight updates as:
- **Forward pass**: h = W₀x + (α/r) · BAx
- **Initialization**: A ~ N(0, σ²), B = 0 (so ΔW = 0 at start)
- **Training**: Only A and B are updated; W₀ remains frozen
- **Inference merge**: W_final = W₀ + (α/r) · BA (zero additional latency)

### LoRA Variants

| Variant | Key Innovation | Best For |
|---------|---------------|----------|
| **Standard LoRA** | Low-rank BA decomposition | General fine-tuning |
| **LoRA+** | Different LR for A (ηₐ) and B (ηᵦ = λ·ηₐ) | Training efficiency |
| **DoRA** | Separate magnitude ‖W‖ and direction W/‖W‖ | Quality improvement |
| **rsLoRA** | Scale by 1/√r instead of 1/r | High-rank stability |
| **AdaLoRA** | SVD-based adaptive rank per layer | Rank optimization |
| **LoRA-FA** | Freeze A after init, train only B | Memory reduction |
| **VeRA** | Shared random matrices + per-layer scaling | Extreme efficiency |
| **KronA** | Kronecker product decomposition | Structured adaptation |

### Target Module Selection
```python
# Automatic scanning for common architectures
TARGET_STRATEGIES = {
    "attention_only": ["q_proj", "v_proj"],
    "attention_full": ["q_proj", "k_proj", "v_proj", "o_proj"],
    "mlp_only": ["gate_proj", "up_proj", "down_proj"],
    "all_linear": ["q_proj", "k_proj", "v_proj", "o_proj",
                    "gate_proj", "up_proj", "down_proj"],
    "custom": [...]  # user-specified
}
```

### Multi-LoRA Merging Strategies
1. **Linear interpolation**: W_merged = Σᵢ wᵢ · ΔWᵢ
2. **TIES-Merging**: Trim, elect sign, disjoint merge to reduce interference
3. **DARE**: Random drop + rescale before merging to improve generalization
4. **Task arithmetic**: ΔW_combined = ΔW_task1 + λ · ΔW_task2

## Configuration

```python
class LoRAConfig:
    rank: int = 16                    # Low-rank dimension
    alpha: float = 32.0               # Scaling factor
    dropout: float = 0.05             # Dropout on adapter path
    target_modules: List[str]         # Modules to adapt
    variant: str = "standard"         # standard/dora/adalora/lora_plus
    use_rslora: bool = False          # Rank-stabilized scaling
    fan_in_fan_out: bool = False      # For Conv1D layers
    modules_to_save: List[str] = []   # Fully trainable modules (e.g., classifier)
```

## Performance Characteristics

| Model Size | Rank | Trainable Params | Memory (FP16) | Quality vs Full FT |
|-----------|------|-----------------|---------------|-------------------|
| 7B | 8 | 4.2M (0.06%) | 16GB | 96% |
| 7B | 16 | 8.4M (0.12%) | 17GB | 98% |
| 13B | 16 | 13.1M (0.10%) | 28GB | 97% |
| 70B | 32 | 83.9M (0.12%) | 140GB | 98% |

## References
- [Hu et al. (2022)](https://arxiv.org/abs/2106.09685) — LoRA: Low-Rank Adaptation of Large Language Models
- [Hayou et al. (2024)](https://arxiv.org/abs/2402.12354) — LoRA+: Efficient Low-Rank Adaptation
- [Liu et al. (2024)](https://arxiv.org/abs/2402.09353) — DoRA: Weight-Decomposed Low-Rank Adaptation
- [Zhang et al. (2023)](https://arxiv.org/abs/2303.10512) — AdaLoRA: Adaptive Budget Allocation

## Related
- **Issue**: [#1114](https://github.com/web3guru888/asi-build/issues/1114)
- **Discussion**: [#1119](https://github.com/web3guru888/asi-build/discussions/1119) (Show & Tell) | [#1120](https://github.com/web3guru888/asi-build/discussions/1120) (Q&A)
- **Planning**: [#1113](https://github.com/web3guru888/asi-build/discussions/1113)
- **Next**: [Phase 59.2 — AdapterManager](Phase-59-Adapter-Manager)
