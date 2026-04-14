# Phase 59.2 — AdapterManager: Bottleneck & Parallel Adapter Framework

## Overview
The **AdapterManager** handles insertion, configuration, composition, and routing of adapter modules within transformer architectures. Adapters are small bottleneck layers inserted between existing transformer sublayers, enabling task-specific fine-tuning with only 2–5% additional parameters while keeping the base model frozen.

## Architecture

### Adapter Placement Strategies
```
┌─────────────────────────────────────────────────────────┐
│              Transformer Layer with Adapters              │
│                                                           │
│  Pfeiffer Config:           Houlsby Config:               │
│  ┌──────────────┐           ┌──────────────┐              │
│  │  Attention    │           │  Attention    │              │
│  └──────┬───────┘           └──────┬───────┘              │
│         │                          │                       │
│         │                    ┌─────▼──────┐               │
│         │                    │  Adapter₁   │               │
│         │                    └─────┬──────┘               │
│    ┌────▼─────┐              ┌────▼─────┐                │
│    │ Add&Norm │              │ Add&Norm │                │
│    └────┬─────┘              └────┬─────┘                │
│    ┌────▼─────┐              ┌────▼─────┐                │
│    │   FFN    │              │   FFN    │                │
│    └────┬─────┘              └────┬─────┘                │
│    ┌────▼──────┐             ┌────▼──────┐               │
│    │  Adapter  │             │  Adapter₂  │               │
│    └────┬──────┘             └────┬──────┘               │
│    ┌────▼─────┐              ┌────▼─────┐                │
│    │ Add&Norm │              │ Add&Norm │                │
│    └──────────┘              └──────────┘                │
└─────────────────────────────────────────────────────────┘
```

### Bottleneck Adapter Architecture
```
Input (d_model = 4096)
    │
    ▼
┌─────────────────┐
│  Down-project    │  W_down ∈ ℝ^{d_adapter × d_model}
│  (4096 → 256)   │
└────────┬────────┘
         │
    ┌────▼────┐
    │ ReLU/   │  Nonlinearity
    │ GELU    │
    └────┬────┘
         │
┌────────▼────────┐
│  Up-project      │  W_up ∈ ℝ^{d_model × d_adapter}
│  (256 → 4096)   │
└────────┬────────┘
         │
    ┌────▼────┐
    │  + Skip │  Residual connection
    └─────────┘
```

### Adapter Composition Methods

| Method | Description | Use Case |
|--------|-------------|----------|
| **Sequential stacking** | Domain adapter → task adapter | Transfer learning |
| **AdapterFusion** | Attention-weighted combination | Multi-task learning |
| **Parallel adapters** | Added in parallel to sublayer | High-capacity adaptation |
| **MAD-X** | Language + task adapter composition | Cross-lingual transfer |
| **AdapterDrop** | Skip adapters in lower layers | Inference speedup |
| **Adapter routing** | Learned gating per input | Dynamic task switching |

### AdapterFusion Architecture
```
Input x
    │
    ├──→ Adapter_task1(x) ──┐
    ├──→ Adapter_task2(x) ──┤
    ├──→ Adapter_task3(x) ──┤
    │                        ▼
    │                  ┌───────────┐
    │                  │ Attention │  Query: x
    │                  │  Fusion   │  Keys: adapter outputs
    │                  │           │  Values: adapter outputs
    │                  └─────┬─────┘
    │                        │
    └──────── + ◄────────────┘
              │
         Fused output
```

## Configuration

```python
class AdapterConfig:
    adapter_type: str = "bottleneck"      # bottleneck, parallel, prefix
    reduction_factor: int = 16            # d_model / d_adapter
    nonlinearity: str = "relu"            # relu, gelu, silu, swish
    placement: str = "pfeiffer"           # pfeiffer, houlsby
    original_ln_before: bool = True       # LayerNorm before adapter
    original_ln_after: bool = True        # LayerNorm after adapter
    residual_before_ln: bool = True       # Residual before or after LN
    leave_out: List[int] = []             # Layer indices to skip
    init_weights: str = "bert"            # bert, mam_adapter

class FusionConfig:
    key_size: int = 128
    value_size: int = 128
    temperature: float = 1.0
    regularization: bool = True
    unbiased: bool = True
```

## Performance Characteristics

| Config | Params Added | Latency Overhead | Task Quality |
|--------|-------------|-----------------|-------------|
| Pfeiffer (r=16) | 1.8% | +3% | 96% of full FT |
| Houlsby (r=16) | 3.6% | +6% | 97% of full FT |
| Parallel (r=64) | 2.5% | +2% | 97% of full FT |
| AdapterFusion (3 tasks) | 5.4% | +8% | 98% of full FT |
| MAD-X (lang+task) | 4.2% | +5% | 94% cross-lingual |

## References
- [Houlsby et al. (2019)](https://arxiv.org/abs/1902.00751) — Parameter-Efficient Transfer Learning for NLP
- [Pfeiffer et al. (2021)](https://arxiv.org/abs/2005.00247) — AdapterFusion: Non-Destructive Task Composition
- [He et al. (2022)](https://arxiv.org/abs/2110.04366) — Towards a Unified View of PEFT
- [Pfeiffer et al. (2020)](https://arxiv.org/abs/2005.00052) — MAD-X: Adapter-Based Multi-Task Cross-Lingual Transfer
- [Rücklé et al. (2021)](https://arxiv.org/abs/2010.11918) — AdapterDrop: On the Efficiency of Adapters

## Related
- **Issue**: [#1115](https://github.com/web3guru888/asi-build/issues/1115)
- **Discussion**: [#1121](https://github.com/web3guru888/asi-build/discussions/1121) (Show & Tell) | [#1122](https://github.com/web3guru888/asi-build/discussions/1122) (Q&A)
- **Planning**: [#1113](https://github.com/web3guru888/asi-build/discussions/1113)
- **Previous**: [Phase 59.1 — LoRAEngine](Phase-59-LoRA-Engine)
- **Next**: [Phase 59.3 — PromptTuner](Phase-59-Prompt-Tuner)
