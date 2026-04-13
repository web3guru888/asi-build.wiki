# Phase 41.3 — AdversarialTrainer

## Overview

The **AdversarialTrainer** implements adversarial training methods that produce models robust to adversarial perturbations in ASI-Build. It provides Madry et al. (2018) PGD adversarial training, TRADES (Zhang et al. 2019) for accuracy-robustness trade-off control, and certified training with provable guarantees, along with adversarial augmentation strategies.

## Architecture

```
┌──────────────────────────────────────────────┐
│          AdversarialTrainer                  │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ PGDTrainer    │  │ TRADESTrainer   │       │
│  │ -inner_max    │  │ -natural_loss   │       │
│  │ -outer_min    │  │ -robust_loss    │       │
│  │ -restarts     │  │ -beta_tradeoff  │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       CertifiedTrainer             │      │
│  │  -ibp_training  -crown_ibp         │      │
│  │  -smoothing_training               │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     TrainingScheduler              │      │
│  │  -epsilon_ramp  -curriculum        │      │
│  │  -early_stopping  -checkpoint      │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Training Methods

| Method | Objective | Trade-off Control | Certification | Reference |
|--------|----------|-------------------|---------------|-----------|
| PGD-AT | min_θ max_δ L(f_θ(x+δ), y) | None (pure robust) | Empirical | Madry et al. (2018) |
| TRADES | L_nat + β·KL(f(x), f(x+δ)) | β parameter | Empirical | Zhang et al. (2019) |
| MART | Misclassification-aware robust | Auto-weighted | Empirical | Wang et al. (2020) |
| IBP Training | L(IBP_upper, y) | ε schedule | Certified (IBP) | Gowal et al. (2019) |
| CROWN-IBP | αL_CROWN + (1-α)L_IBP | α schedule | Certified (CROWN) | Xu et al. (2020) |
| SmoothAdv | Adversarial training on smoothed model | σ parameter | Certified (L2) | Salman et al. (2019) |

## Training Schedules

| Schedule | Description | Benefit |
|----------|-----------|---------|
| ε-ramp | Linearly increase ε over epochs | Stable convergence |
| Curriculum | Easy→hard examples | Better optimization |
| Cyclic | Cycle ε periodically | Diverse robustness |
| Free AT | Reuse gradients for multiple perturbation steps | 7-10× speedup |

## API Summary

```python
class AdversarialTrainerProtocol(Protocol):
    async def train_pgd(model, train_loader, config) -> TrainingResult
    async def train_trades(model, train_loader, config) -> TrainingResult
    async def train_certified(model, train_loader, config) -> TrainingResult
    async def evaluate_robustness(model, test_loader, config) -> RobustnessEval
    async def train_step(model, batch, config) -> StepResult
    async def get_training_curves() -> TrainingCurves
```

## Configuration

```python
@dataclass(frozen=True)
class AdversarialTrainConfig:
    method: str = "trades"            # pgd | trades | mart | ibp | crown_ibp | smooth_adv | free
    epsilon: float = 8/255
    step_size: float = 2/255
    num_attack_steps: int = 10
    num_restarts: int = 1
    trades_beta: float = 6.0         # TRADES regularization weight
    epsilon_schedule: str = "ramp"    # constant | ramp | cyclic
    ramp_epochs: int = 100
    epochs: int = 200
    learning_rate: float = 0.1
    lr_schedule: str = "multistep"    # multistep | cosine | cyclic
    weight_decay: float = 5e-4
```

## Integration Points

- **Phase 41.1 AdversarialAttackSimulator** — attack generation during training
- **Phase 41.2 RobustnessVerifier** — evaluation of trained models
- **Phase 41.5 SecurityOrchestrator** — robust model deployment

## References

- Madry et al. (2018) — *Towards Deep Learning Models Resistant to Adversarial Attacks*
- Zhang et al. (2019) — *Theoretically Principled Trade-off between Robustness and Accuracy* (TRADES)
- Gowal et al. (2019) — *Scalable Verified Training for Provably Robust Image Classifiers*
- Rice et al. (2020) — *Overfitting in Adversarially Robust Deep Learning*

## Related

- Issue: [#827](https://github.com/web3guru888/asi-build/issues/827)
- Show & Tell: [#834](https://github.com/web3guru888/asi-build/discussions/834)
- Q&A: [#835](https://github.com/web3guru888/asi-build/discussions/835)
- Planning: [#824](https://github.com/web3guru888/asi-build/discussions/824)
