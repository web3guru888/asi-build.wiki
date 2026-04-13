# Phase 41.1 — Adversarial Attack Simulator

> **Component**: `AdversarialAttackSimulator`
> **Phase**: 41 — Adversarial Robustness & Security Intelligence
> **Issue**: [#825](https://github.com/web3guru888/asi-build/issues/825)
> **Status**: Specification Complete

## Overview

The AdversarialAttackSimulator is the red-team engine of ASI-Build's adversarial robustness pipeline. It implements a comprehensive suite of adversarial attack methods — from fast gradient-based single-step attacks to sophisticated optimization-based attacks and ensemble evaluation — enabling systematic vulnerability assessment of any model.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 AdversarialAttackSimulator                    │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ AttackRegistry│  │ Perturbation │  │ AttackScheduler  │  │
│  │              │  │ BudgetManager│  │                  │  │
│  │  FGSM        │  │              │  │  Sequential /    │  │
│  │  PGD         │  │  L∞ / L2 /   │  │  Parallel /      │  │
│  │  C&W         │  │  L0 / L1     │  │  Adaptive        │  │
│  │  AutoAttack  │  │  constraints  │  │                  │  │
│  │  DeepFool    │  │              │  │  Early stopping  │  │
│  │  JSMA        │  │  Per-sample   │  │  Success tracking│  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                 │                    │             │
│  ┌──────▼─────────────────▼────────────────────▼─────────┐  │
│  │              Attack Execution Engine                    │  │
│  │                                                        │  │
│  │  ┌─────────────┐ ┌──────────────┐ ┌────────────────┐  │  │
│  │  │ Gradient    │ │ Optimization │ │ Score-based    │  │  │
│  │  │ Attacks     │ │ Attacks      │ │ Attacks        │  │  │
│  │  │ (white-box) │ │ (white-box)  │ │ (black-box)    │  │  │
│  │  └─────────────┘ └──────────────┘ └────────────────┘  │  │
│  └────────────────────────┬───────────────────────────────┘  │
│                           │                                  │
│  ┌────────────────────────▼───────────────────────────────┐  │
│  │              Adversarial Example Store                   │  │
│  │   Perturbations • Success rates • Transferability       │  │
│  └─────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Attack Methods

### FGSM — Fast Gradient Sign Method (Goodfellow et al., 2015)

Single-step attack that perturbs in the direction of the gradient sign:

```
x_adv = x + ε · sign(∇_x L(f(x), y))
```

**Variants:**
- Targeted FGSM — minimize loss toward target class
- Randomized FGSM — add random initialization before gradient step
- Momentum FGSM (MI-FGSM) — accumulate gradient momentum for transferability

### PGD — Projected Gradient Descent (Madry et al., 2018)

Iterative multi-step attack, the gold standard for robustness evaluation:

```python
def pgd_attack(model, x, y, epsilon, step_size, num_steps, random_start=True):
    x_adv = x.clone()
    if random_start:
        x_adv += torch.empty_like(x_adv).uniform_(-epsilon, epsilon)
        x_adv = torch.clamp(x_adv, 0, 1)
    
    for _ in range(num_steps):
        x_adv.requires_grad_(True)
        loss = F.cross_entropy(model(x_adv), y)
        loss.backward()
        with torch.no_grad():
            x_adv = x_adv + step_size * x_adv.grad.sign()
            perturbation = torch.clamp(x_adv - x, -epsilon, epsilon)
            x_adv = torch.clamp(x + perturbation, 0, 1)
    return x_adv
```

**Configuration:** 40 steps, step size 2/255, 10 random restarts

### C&W — Carlini & Wagner (2017)

Optimization-based L2 attack that finds minimal perturbations:

```
minimize ‖δ‖₂ + c · max(Z(x+δ)_y - max_{i≠y} Z(x+δ)_i + κ, 0)
```

**Features:** Tanh parameterization for box constraints, binary search on c, Adam optimizer

### AutoAttack (Croce & Hein, 2020)

Parameter-free ensemble of complementary attacks:
1. **APGD-CE** — Auto-PGD with cross-entropy loss
2. **APGD-DLR** — Auto-PGD with Difference of Logits Ratio loss
3. **FAB** — Fast Adaptive Boundary attack
4. **Square** — Score-based black-box attack

### DeepFool (Moosavi-Dezfooli et al., 2016)

Finds the minimal perturbation to cross the nearest decision boundary by iteratively linearizing the classifier.

## API Reference

```typescript
interface AdversarialAttackSimulator {
  // Core attacks
  fgsm(model: Model, input: Tensor, label: number, epsilon: number): Promise<AttackResult>;
  pgd(model: Model, input: Tensor, label: number, config: AttackConfig): Promise<AttackResult>;
  carliniWagner(model: Model, input: Tensor, label: number, config: AttackConfig): Promise<AttackResult>;
  autoAttack(model: Model, input: Tensor, label: number, epsilon: number): Promise<AttackResult>;
  deepFool(model: Model, input: Tensor, label: number): Promise<AttackResult>;
  
  // Batch evaluation
  evaluateRobustness(model: Model, dataset: Tensor[], labels: number[], config: AttackConfig): Promise<RobustnessReport>;
  
  // Transferability
  transferAttack(sourceModel: Model, targetModel: Model, input: Tensor, config: AttackConfig): Promise<AttackResult>;
  
  // Adaptive attack (tries all methods, reports strongest)
  adaptiveAttack(model: Model, input: Tensor, label: number, methods?: AttackMethod[]): Promise<AttackResult>;
}
```

## Configuration

```yaml
adversarial_attack_simulator:
  default_norm: "Linf"
  default_epsilon: 0.031373      # 8/255 for image models
  pgd:
    num_steps: 40
    step_size: 0.007843           # 2/255
    random_start: true
    num_restarts: 10
  carlini_wagner:
    confidence: 0.0
    learning_rate: 0.01
    binary_search_steps: 9
    max_iterations: 10000
  autoattack:
    attacks: ["apgd-ce", "apgd-dlr", "fab", "square"]
    version: "standard"
```

## Integration Points

| Component | Integration |
|-----------|-------------|
| RobustnessVerifier (41.2) | Empirical attacks validate certified bounds |
| AdversarialTrainer (41.3) | Inner maximization for adversarial training |
| InputSanitizer (41.4) | Generate adversarial examples to test detection |
| SecurityOrchestrator (41.5) | Red team automation |
| Explainability (39.x) | Explain why adversarial examples succeed |
| Causal Reasoning (40.x) | Root-cause analysis of vulnerabilities |

## References

- Goodfellow et al. (2015) — Explaining and Harnessing Adversarial Examples
- Madry et al. (2018) — Towards Deep Learning Models Resistant to Adversarial Attacks
- Carlini & Wagner (2017) — Towards Evaluating the Robustness of Neural Networks
- Croce & Hein (2020) — Reliable Evaluation of Adversarial Robustness
- Moosavi-Dezfooli et al. (2016) — DeepFool
- Biggio & Roli (2018) — Wild Patterns: Ten Years After Adversarial ML
