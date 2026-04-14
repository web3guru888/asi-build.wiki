# Phase 59.5 — PEFTOrchestrator: Unified Parameter-Efficient Fine-Tuning Pipeline

## Overview
The **PEFTOrchestrator** provides a unified pipeline for parameter-efficient fine-tuning, integrating all PEFT methods (LoRA, adapters, prompt tuning, QLoRA) into a coherent system. It handles automatic method selection, multi-method composition, training orchestration, standardized evaluation, and production serving with hot-swappable adapter management.

## Architecture

### System Overview
```
┌─────────────────────────────────────────────────────────────────┐
│                       PEFTOrchestrator                           │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Method Recommender                        │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │ │
│  │  │ Hardware  │ │  Task    │ │  Data    │ │   Model      │  │ │
│  │  │ Profiler  │ │ Analyzer │ │ Analyzer │ │  Inspector   │  │ │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘ └──────┬───────┘  │ │
│  │       └──────────┬──┴─────────┬──┘              │          │ │
│  │                  ▼            ▼                  ▼          │ │
│  │            ┌─────────────────────────────────┐             │ │
│  │            │    Decision Engine               │             │ │
│  │            │  (method + config recommendation)│             │ │
│  │            └─────────────┬───────────────────┘             │ │
│  └──────────────────────────┼──────────────────────────────────┘ │
│                             ▼                                     │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    PEFT Method Registry                      │ │
│  │  ┌────────────┐ ┌──────────────┐ ┌──────────────────────┐  │ │
│  │  │ LoRAEngine │ │AdapterManager│ │    PromptTuner       │  │ │
│  │  │  (#1114)   │ │   (#1115)    │ │     (#1116)          │  │ │
│  │  └────────────┘ └──────────────┘ └──────────────────────┘  │ │
│  │  ┌──────────────────┐ ┌─────────────────────────────────┐  │ │
│  │  │QuantizedFineTuner│ │    Composition Engine            │  │ │
│  │  │     (#1117)      │ │  (LoRA+prefix, QLoRA+adapter)   │  │ │
│  │  └──────────────────┘ └─────────────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                 Training & Evaluation                        │ │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────────────┐  │ │
│  │  │  Trainer   │ │ Evaluator  │ │   Comparison Engine    │  │ │
│  │  │ (full loop)│ │(benchmarks)│ │ (A/B across methods)   │  │ │
│  │  └────────────┘ └────────────┘ └────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                 Serving & Registry                           │ │
│  │  ┌────────────────┐ ┌────────────┐ ┌────────────────────┐  │ │
│  │  │ Adapter Registry│ │  Deployer  │ │    A/B Manager     │  │ │
│  │  │ (versioned)    │ │(hot-swap)  │ │  (gradual rollout) │  │ │
│  │  └────────────────┘ └────────────┘ └────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Method Selection Decision Tree
```
                    ┌─────────────┐
                    │ GPU Memory? │
                    └──────┬──────┘
                    ┌──────┴──────┐
              < 16GB              ≥ 16GB
                │                    │
           ┌────▼────┐         ┌────▼────────┐
           │ QLoRA   │         │ Dataset size?│
           │ (4-bit) │         └──────┬───────┘
           └─────────┘         ┌──────┴──────┐
                          < 1K samples     ≥ 1K samples
                               │                │
                        ┌──────▼──────┐   ┌────▼──────────┐
                        │Prompt Tuning│   │ Model params?  │
                        │ / Few-shot  │   └──────┬─────────┘
                        └─────────────┘   ┌──────┴──────┐
                                     < 3B params     ≥ 3B params
                                          │                │
                                   ┌──────▼──────┐  ┌────▼──────┐
                                   │  Adapters   │  │   LoRA    │
                                   │ (bottleneck)│  │ (rank 16) │
                                   └─────────────┘  └───────────┘
```

### Multi-Method Composition

| Composition | Method A | Method B | Benefit |
|-------------|----------|----------|---------|
| **LoRA + Prefix** | LoRA on attention | Prefix on KV cache | Complementary adaptation |
| **QLoRA + Adapter** | 4-bit base | Bottleneck adapters | Memory + capacity |
| **UniPELT** | LoRA + Prefix + Adapter | Gate per method | Automatic method mix |
| **LoRA + Prompt** | LoRA on weights | Soft prompt on input | Coverage + flexibility |

### Adapter Registry Schema
```python
class AdapterEntry:
    name: str                    # "sentiment-lora-v3"
    method: str                  # "lora"
    base_model: str              # "meta-llama/Llama-2-7b"
    config: Dict[str, Any]       # Method-specific config
    metrics: Dict[str, float]    # {"accuracy": 0.94, "f1": 0.91}
    created_at: datetime
    version: int
    parent_version: Optional[int]
    checkpoint_path: str
    size_bytes: int
    tags: List[str]              # ["production", "sentiment", "english"]
```

### Serving Architecture
```
                    ┌──────────────┐
                    │   Requests   │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │ Router/LB    │
                    │ (adapter     │
                    │  selection)  │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────▼─────┐ ┌───▼────┐ ┌───▼────┐
        │ Adapter A │ │Adapter B│ │Adapter C│
        │(sentiment)│ │ (QA)   │ │ (code) │
        └─────┬─────┘ └───┬────┘ └───┬────┘
              │            │            │
              └────────────┼────────────┘
                           │
                    ┌──────▼───────┐
                    │  Base Model  │
                    │  (shared,    │
                    │   frozen)    │
                    └──────────────┘
```

## Configuration

```python
class PEFTOrchestratorConfig:
    auto_select: bool = True              # Auto method selection
    composition_mode: str = "single"      # single, composed, unipelt
    training_args: TrainingConfig = ...    # LR, epochs, scheduler
    evaluation_benchmarks: List[str] = [] # MMLU, HellaSwag, etc.
    serving_mode: str = "hot_swap"        # hot_swap, merged, batched
    registry_backend: str = "local"       # local, s3, huggingface
    comparison_budget_hours: float = 2.0  # A/B experiment budget

class TrainingConfig:
    learning_rate: float = 2e-4
    num_epochs: int = 3
    warmup_ratio: float = 0.03
    weight_decay: float = 0.001
    max_grad_norm: float = 0.3
    lr_scheduler_type: str = "cosine"
    early_stopping_patience: int = 3
    eval_steps: int = 100
```

## Workflow Example
```python
orchestrator = PEFTOrchestrator()

# 1. Analyze task and recommend method
rec = orchestrator.recommend_method(
    task=TaskSpec(type="classification", dataset_size=5000),
    constraints=HardwareSpec(gpu_memory_gb=24, num_gpus=1)
)
# → PEFTRecommendation(method="lora", rank=16, ...)

# 2. Configure and train
model = orchestrator.configure(base_model, rec)
result = orchestrator.train(model, train_dataset, eval_dataset)

# 3. Evaluate
report = orchestrator.evaluate(model, ["mmlu", "hellaswag"])

# 4. Register and deploy
orchestrator.registry.register("my-adapter-v1", model, result.metrics)
orchestrator.deploy("my-adapter-v1", serving_config)
```

## References
- [He et al. (2022)](https://arxiv.org/abs/2110.04366) — Towards a Unified View of PEFT
- [Lialin et al. (2023)](https://arxiv.org/abs/2303.15647) — Scaling Down to Scale Up: A Guide to PEFT
- [Ding et al. (2023)](https://arxiv.org/abs/2203.06904) — Delta Tuning: A Comprehensive Study
- [Mao et al. (2022)](https://arxiv.org/abs/2110.07577) — UniPELT: A Unified Framework for PEFT
- [Hu et al. (2023)](https://arxiv.org/abs/2304.01933) — LLM-Adapters: An Adapter Family for PEFT

## Related
- **Issue**: [#1118](https://github.com/web3guru888/asi-build/issues/1118)
- **Discussion**: [#1127](https://github.com/web3guru888/asi-build/discussions/1127) (Show & Tell) | [#1128](https://github.com/web3guru888/asi-build/discussions/1128) (Q&A)
- **Planning**: [#1113](https://github.com/web3guru888/asi-build/discussions/1113)
- **Previous**: [Phase 59.4 — QuantizedFineTuner](Phase-59-Quantized-Fine-Tuner)
- **Depends On**: [Phase 59.1](Phase-59-LoRA-Engine), [Phase 59.2](Phase-59-Adapter-Manager), [Phase 59.3](Phase-59-Prompt-Tuner), [Phase 59.4](Phase-59-Quantized-Fine-Tuner)
