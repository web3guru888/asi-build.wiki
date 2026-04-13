# Phase 38.2 — DifferentialPrivacyEngine

## Overview

The **DifferentialPrivacyEngine** implements differential privacy mechanisms following Dwork & Roth (2014) foundations, Abadi et al. (2016) DP-SGD, and Mironov (2017) Rényi differential privacy. Provides privacy budget tracking, noise calibration, and composition theorems.

## Architecture

```
┌──────────────────────────────────────────────┐
│       DifferentialPrivacyEngine              │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ NoiseMechanism   │  │ PrivacyAccountant│   │
│  │ -Gaussian(σ)     │  │ -RDP composition │   │
│  │ -Laplace(b)      │  │ -zCDP tracking   │   │
│  │ -Exponential     │  │ -moments_account │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │       DPSGD                        │      │
│  │  -per_sample_gradient_clip         │      │
│  │  -noise_addition                   │      │
│  │  -privacy_spent()                  │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     SensitivityCalibrator          │      │
│  │  -global_sensitivity               │      │
│  │  -local_sensitivity                │      │
│  │  -smooth_sensitivity               │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Privacy Guarantees

| Mechanism | ε-DP | (ε,δ)-DP | Rényi DP | Best For |
|-----------|------|----------|----------|----------|
| Laplace | ✓ | ✓ | ✓ | Counting queries |
| Gaussian | ✗ | ✓ | ✓ | Gradient perturbation |
| Exponential | ✓ | ✓ | ✓ | Selection mechanisms |

## References

- Dwork & Roth, "The Algorithmic Foundations of Differential Privacy" (FnTTCS 2014)
- Abadi et al., "Deep Learning with Differential Privacy" (CCS 2016)
- Mironov, "Rényi Differential Privacy" (CSF 2017)
