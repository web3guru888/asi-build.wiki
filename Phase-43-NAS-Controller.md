# Phase 43.2 — NASController

## Overview

The **NASController** implements neural architecture search algorithms for ASI-Build, guiding the exploration of the search space defined by SearchSpaceDesigner (43.1). It supports RL-based NAS (Zoph & Le 2017), differentiable NAS (DARTS, Liu et al. 2019), efficient NAS (ENAS, Pham et al. 2018), and one-shot methods, balancing search cost with architecture quality.

## Architecture

```
┌──────────────────────────────────────────────┐
│            NASController                     │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ RLController  │  │ DARTSController │       │
│  │ -lstm_policy  │  │ -arch_params    │       │
│  │ -reinforce    │  │ -bilevel_opt    │       │
│  │ -ppo          │  │ -gumbel_softmax │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       ENASController               │      │
│  │  -weight_sharing  -supernet        │      │
│  │  -path_sampling  -one_shot         │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     EvolutionaryNAS                │      │
│  │  -tournament  -aging  -regularized │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## NAS Methods

| Method | Search Strategy | GPU Days | Weight Sharing | Reference |
|--------|---------------|----------|---------------|-----------|
| NAS (RL) | REINFORCE on LSTM controller | ~2000 | No | Zoph & Le (2017) |
| ENAS | RL + weight sharing | ~0.5 | Yes | Pham et al. (2018) |
| DARTS | Gradient-based (continuous relaxation) | ~1 | Yes (supernet) | Liu et al. (2019) |
| DARTS+ | Improved DARTS (early stopping, progressive) | ~1 | Yes | Liang et al. (2019) |
| RegNAS | Evolutionary + regularization | ~1.5 | No | Real et al. (2019) |
| OFA | Once-for-All progressive shrinking | ~50 (one-time) | Yes | Cai et al. (2020) |
| Random | Random sampling from space | Variable | Optional | Li & Talwalkar (2020) |

## Search Cost Comparison

| Method | CIFAR-10 Error | GPU Days | Cost Reduction |
|--------|---------------|----------|---------------|
| NAS (RL) | 2.65% | 2000 | 1× (baseline) |
| ENAS | 2.89% | 0.5 | 4000× |
| DARTS | 2.76% | 1.0 | 2000× |
| Random Search | 2.85% | 4.0 | 500× |
| RegEvol | 2.64% | 5.0 | 400× |

## API Summary

```python
class NASControllerProtocol(Protocol):
    async def search(space, evaluator, config) -> NASResult
    async def search_rl(space, config) -> Architecture
    async def search_darts(space, train_data, config) -> Architecture
    async def search_enas(space, train_data, config) -> Architecture
    async def search_evolutionary(space, evaluator, config) -> Architecture
    async def evaluate_architecture(arch, train_data, val_data, config) -> float
    async def get_search_history() -> list[ArchitectureEvaluation]
```

## Configuration

```python
@dataclass(frozen=True)
class NASConfig:
    method: str = "darts"             # rl | darts | enas | evolutionary | random | ofa
    search_epochs: int = 50
    eval_epochs: int = 600
    rl_controller_lr: float = 3.5e-4
    rl_entropy_weight: float = 1e-4
    darts_arch_lr: float = 3e-4
    darts_weight_lr: float = 0.025
    enas_reward_baseline_decay: float = 0.999
    evolutionary_population: int = 100
    evolutionary_tournaments: int = 25000
    multi_objective: bool = False     # accuracy + latency
    proxy_task: str = "full"          # full | proxy_dataset | early_stop | supernet
```

## Integration Points

- **Phase 43.1 SearchSpaceDesigner** — search space definition
- **Phase 43.3 HyperparameterTuner** — post-NAS hyperparameter optimization
- **Phase 43.5 AutoMLOrchestrator** — NAS in end-to-end AutoML pipeline

## References

- Zoph & Le (2017) — *Neural Architecture Search with Reinforcement Learning*
- Liu et al. (2019) — *DARTS: Differentiable Architecture Search*
- Pham et al. (2018) — *Efficient Neural Architecture Search via Parameter Sharing* (ENAS)
- Real et al. (2019) — *Regularized Evolution for Image Classifier Architecture Search*
- Cai et al. (2020) — *Once-for-All: Train One Network and Specialize it for Efficient Deployment*

## Related

- Issue: [#858](https://github.com/web3guru888/asi-build/issues/858)
- Show & Tell: [#864](https://github.com/web3guru888/asi-build/discussions/864)
- Q&A: [#865](https://github.com/web3guru888/asi-build/discussions/865)
- Planning: [#856](https://github.com/web3guru888/asi-build/discussions/856)
