# Phase 41.1 — AdversarialAttackSimulator

## Overview

The **AdversarialAttackSimulator** implements adversarial attack generation methods including FGSM (Goodfellow et al. 2015), PGD (Madry et al. 2018), C&W (Carlini & Wagner 2017), and AutoAttack (Croce & Hein 2020) for comprehensive robustness evaluation.

## Architecture

```
┌──────────────────────────────────────────────┐
│      AdversarialAttackSimulator              │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ GradientAttacks  │  │ OptimizationAtk │   │
│  │ -FGSM            │  │ -C&W L0/L2/L∞   │   │
│  │ -PGD             │  │ -DeepFool        │   │
│  │ -BIM             │  │ -EAD             │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     AutoAttack                     │      │
│  │  -APGD-CE  -APGD-T  -FAB  -Square │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     ThreatModelManager             │      │
│  │  -Lp norms (L0, L2, L∞)           │      │
│  │  -semantic perturbations            │      │
│  │  -budget_constraints                │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Goodfellow et al., "Explaining and Harnessing Adversarial Examples" (ICLR 2015)
- Madry et al., "Towards Deep Learning Models Resistant to Adversarial Attacks" (ICLR 2018)
- Carlini & Wagner, "Towards Evaluating the Robustness of Neural Networks" (IEEE S&P 2017)
- Croce & Hein, "Reliable Evaluation of Adversarial Robustness with an Ensemble of Attacks" (ICML 2020)
