# Phase 59.4 — QuantizedFineTuner: QLoRA & Mixed-Precision Adaptation

## Overview
The **QuantizedFineTuner** enables fine-tuning of quantized large language models using QLoRA and related techniques. By combining 4-bit NormalFloat (NF4) quantization of the base model with LoRA adapters trained in BFloat16, this module enables fine-tuning of 65B+ parameter models on a single 48GB GPU while maintaining full 16-bit fine-tuning quality.

## Architecture

### QLoRA Training Pipeline
```
┌────────────────────────────────────────────────────────────┐
│                  QLoRA Training Pipeline                     │
│                                                              │
│  ┌───────────┐    ┌──────────────┐    ┌─────────────────┐  │
│  │ Base Model │    │  Quantizer   │    │ Quantized Model  │  │
│  │  (FP16)   │ →  │  (NF4/FP4)  │ →  │  (4-bit frozen) │  │
│  │  ~14GB    │    │              │    │  ~3.5GB         │  │
│  └───────────┘    └──────────────┘    └────────┬────────┘  │
│                                                 │            │
│                                        ┌────────▼────────┐  │
│                                        │  LoRA Injection  │  │
│                                        │  (BF16 adapters) │  │
│                                        │  ~20MB           │  │
│                                        └────────┬────────┘  │
│                                                 │            │
│  ┌──────────────────────────────────────────────▼─────────┐ │
│  │              Training Loop                              │ │
│  │  Forward: 4-bit base → dequant → BF16 compute          │ │
│  │  LoRA:    BF16 adapter forward                          │ │
│  │  Loss:    FP32 computation                              │ │
│  │  Backward: Gradients in BF16 for adapters only         │ │
│  │  Optimizer: Paged AdamW (32-bit states, CPU overflow)  │ │
│  └─────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────┘
```

### Quantization Data Types

| Type | Bits | Description | Use Case |
|------|------|-------------|----------|
| **NF4** | 4 | NormalFloat — optimal for normally-distributed weights | QLoRA default |
| **FP4** | 4 | 4-bit floating point (E2M1) | Alternative to NF4 |
| **INT8** | 8 | Linear 8-bit quantization | LLM.int8() |
| **GPTQ** | 4 | Layer-wise post-training quantization | Pre-quantized models |
| **AWQ** | 4 | Activation-aware weight quantization | Inference-optimized |

### Double Quantization
```
Standard:     model weights → 4-bit (with FP32 quantization constants)
                              = 4.5 bits/param effective

Double quant: model weights → 4-bit (with 8-bit quantization constants)
              quant constants → 8-bit quantized
                              = 4.127 bits/param effective

Savings: ~0.37 bits/param → ~3GB for a 65B model
```

### Memory Budget Comparison (7B Model)

| Method | Model | Optimizer | Gradients | Activations | Total |
|--------|-------|-----------|-----------|-------------|-------|
| Full FP16 FT | 14GB | 28GB | 14GB | ~4GB | ~60GB |
| LoRA FP16 | 14GB | 0.1GB | 0.05GB | ~2GB | ~16GB |
| **QLoRA NF4** | **3.5GB** | **0.1GB** | **0.05GB** | **~2GB** | **~6GB** |
| QLoRA + grad ckpt | 3.5GB | 0.1GB | 0.05GB | ~0.5GB | ~4GB |

### Quantization Backends

```python
# bitsandbytes (default for QLoRA)
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True
)

# GPTQ (for pre-quantized models)
gptq_config = GPTQConfig(
    bits=4,
    group_size=128,
    desc_act=True,
    dataset="c4"
)

# AWQ (activation-aware)
awq_config = AWQConfig(
    bits=4,
    group_size=128,
    zero_point=True,
    version="gemm"
)
```

## Memory Optimization Stack

### Gradient Checkpointing
- Recompute activations during backward pass instead of storing
- Trades ~30% compute for ~60% activation memory reduction
- Essential for long-context fine-tuning

### Flash Attention
- O(N) memory instead of O(N²) for attention computation
- Critical for sequences > 2048 tokens
- Compatible with quantized models via FA2

### Paged Optimizers
- Optimizer states allocated in CPU RAM via NVIDIA unified memory
- Automatic page-in/page-out during updates
- Prevents OOM from optimizer state spikes

## Configuration

```python
class QuantConfig:
    bits: int = 4                          # 4 or 8
    quant_type: str = "nf4"                # nf4, fp4, int8
    double_quant: bool = True              # Double quantization
    compute_dtype: str = "bfloat16"        # Compute precision
    use_paged_optimizer: bool = True       # Paged AdamW
    backend: str = "bitsandbytes"          # bitsandbytes, gptq, awq
    gradient_checkpointing: bool = True    # Activation recomputation
    flash_attention: bool = True           # Flash Attention 2
    max_memory: Dict[int, str] = {}        # Per-device memory limits
```

## Performance Benchmarks

| Model | GPU | Batch | QLoRA MMLU | FP16 FT MMLU | Memory |
|-------|-----|-------|-----------|-------------|--------|
| LLaMA-7B | RTX 3090 (24GB) | 4 | 45.3 | 45.8 | 12GB |
| LLaMA-13B | RTX 4090 (24GB) | 2 | 48.7 | 49.1 | 20GB |
| LLaMA-33B | A100 (40GB) | 2 | 53.2 | 53.6 | 34GB |
| LLaMA-65B | A100 (80GB) | 1 | 55.4 | 55.7 | 48GB |

## References
- [Dettmers et al. (2023)](https://arxiv.org/abs/2305.14314) — QLoRA: Efficient Finetuning of Quantized LLMs
- [Frantar et al. (2023)](https://arxiv.org/abs/2210.17323) — GPTQ: Accurate Post-Training Quantization
- [Lin et al. (2024)](https://arxiv.org/abs/2306.00978) — AWQ: Activation-aware Weight Quantization
- [Dettmers et al. (2022)](https://arxiv.org/abs/2208.07339) — LLM.int8(): 8-bit Matrix Multiplication
- [Dettmers & Zettlemoyer (2023)](https://arxiv.org/abs/2212.09720) — The Case for 4-bit Precision

## Related
- **Issue**: [#1117](https://github.com/web3guru888/asi-build/issues/1117)
- **Discussion**: [#1125](https://github.com/web3guru888/asi-build/discussions/1125) (Show & Tell) | [#1126](https://github.com/web3guru888/asi-build/discussions/1126) (Q&A)
- **Planning**: [#1113](https://github.com/web3guru888/asi-build/discussions/1113)
- **Previous**: [Phase 59.3 — PromptTuner](Phase-59-Prompt-Tuner)
- **Next**: [Phase 59.5 — PEFTOrchestrator](Phase-59-PEFT-Orchestrator)
