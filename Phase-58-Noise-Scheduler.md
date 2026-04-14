# Phase 58.1: NoiseScheduler — Forward Diffusion Process & Variance Schedules

## Overview

The **NoiseScheduler** implements the forward diffusion process that gradually corrupts clean data with Gaussian noise. It is the mathematical backbone of all diffusion models, defining how noise is added during training and providing the parameters needed for the reverse (denoising) process during generation.

The forward process is defined as:
```
q(x_t | x_0) = N(x_t; √(ᾱ_t) · x_0, (1 - ᾱ_t) · I)
```
where ᾱ_t = ∏ᵢ₌₁ᵗ αᵢ is the cumulative product of noise retention factors.

**Issue**: [#1098](https://github.com/web3guru888/asi-build/issues/1098)
**Discussions**: [S&T #1103](https://github.com/web3guru888/asi-build/discussions/1103) · [Q&A #1104](https://github.com/web3guru888/asi-build/discussions/1104)

## Noise Schedule Types

### Linear Schedule (Ho et al. 2020)
The original DDPM schedule linearly interpolates β from β₁ = 10⁻⁴ to β_T = 0.02 over T=1000 steps:
```
β_t = β₁ + (t-1)/(T-1) · (β_T - β₁)
α_t = 1 - β_t
ᾱ_t = ∏ᵢ₌₁ᵗ α_i
```
Simple but wastes early timesteps (data nearly clean) and final timesteps (data nearly pure noise).

### Cosine Schedule (Nichol & Dhariwal 2021)
Designed to maintain a more uniform SNR decay:
```
ᾱ_t = f(t) / f(0)
f(t) = cos((t/T + s) / (1 + s) · π/2)²
```
where s = 0.008 is a small offset to prevent β_t from being too small near t=0. Produces significantly better results than linear schedule.

### Karras / EDM Schedule (Karras et al. 2022)
Continuous sigma parameterization with optimal spacing:
```
σ(t) = (σ_max^(1/ρ) + t · (σ_min^(1/ρ) - σ_max^(1/ρ)))^ρ
```
with ρ = 7, σ_min = 0.002, σ_max = 80. This concentrates sampling steps where they matter most.

### Sigmoid Schedule
S-shaped interpolation that spends more steps in the mid-noise range:
```
β_t = sigmoid(start + t/T · (end - start))
```

### Learned Schedule
Parameterize the schedule as a monotonic neural network and learn it jointly with the model via the variational bound.

## Signal-to-Noise Ratio (SNR)

The SNR at timestep t is:
```
SNR(t) = ᾱ_t / (1 - ᾱ_t)
log-SNR(t) = log(ᾱ_t) - log(1 - ᾱ_t)
```

SNR provides a unified view across different parameterizations:
- High SNR (early timesteps): signal dominates, model learns coarse structure
- Low SNR (late timesteps): noise dominates, model learns fine details
- The training objective weighted by SNR determines the emphasis on different frequency components

### Min-SNR-γ Weighting (Hang et al. 2023)
Reweight the loss at each timestep to reduce gradient variance:
```
w(t) = min(SNR(t), γ) / SNR(t)
```
with γ = 5, this clips the loss weight at high-SNR timesteps, producing faster convergence and better sample quality.

## Continuous-Time Formulation

In the SDE framework (Song et al. 2021), the forward process is:
```
dx = f(x, t)dt + g(t)dw
```

For Variance Preserving (VP) SDE:
- f(x, t) = -½β(t)x
- g(t) = √(β(t))

For Variance Exploding (VE) SDE:
- f(x, t) = 0
- g(t) = √(dσ²(t)/dt)

The reverse SDE is:
```
dx = [f(x,t) - g(t)² ∇_x log p_t(x)]dt + g(t)dw̄
```

## Key Implementation Details

### Pre-computation
All schedule quantities (α, ᾱ, √ᾱ, √(1-ᾱ), posterior coefficients) are pre-computed at initialization for O(1) lookup during training.

### Posterior Distribution
For the reverse process, the posterior q(x_{t-1} | x_t, x_0) is Gaussian with:
```
μ̃_t = (√(ᾱ_{t-1}) · β_t)/(1-ᾱ_t) · x_0 + (√(α_t)(1-ᾱ_{t-1}))/(1-ᾱ_t) · x_t
β̃_t = (1-ᾱ_{t-1})/(1-ᾱ_t) · β_t
```

### Numerical Stability
- Use log-space for cumulative products to prevent underflow
- Clip ᾱ_t to prevent division by zero at t=T
- Double precision for schedule computation, single precision for training

### Importance Sampling
Sample timesteps proportional to their loss contribution rather than uniformly:
```
p(t) ∝ E[L_t] / Σ E[L_s]
```
Reduces gradient variance by 2-3× compared to uniform sampling.

## Architecture Diagram

```
Input: x_0 (clean data), t (timestep)
    │
    ├─► Schedule Lookup ──► {ᾱ_t, √ᾱ_t, √(1-ᾱ_t)}
    │
    ├─► Noise Sample ──► ε ~ N(0, I)
    │
    └─► Forward Process: x_t = √(ᾱ_t) · x_0 + √(1-ᾱ_t) · ε
        │
        └─► Output: (x_t, ε, t) for training
```

## References

| Paper | Contribution |
|-------|-------------|
| Ho et al. 2020 | DDPM, linear β schedule |
| Nichol & Dhariwal 2021 | Cosine schedule, learned σ |
| Song et al. 2021 | SDE framework, continuous time |
| Karras et al. 2022 | EDM σ schedule, optimal spacing |
| Hang et al. 2023 | Min-SNR-γ timestep weighting |
| Kingma et al. 2021 | Variational diffusion, learned schedule |

## Related Pages

- [Phase 58 Score Estimator](Phase-58-Score-Estimator) — uses schedule parameters for conditioning
- [Phase 58 Sampling Engine](Phase-58-Sampling-Engine) — reverse process using schedule
- [Phase 58 Diffusion Orchestrator](Phase-58-Diffusion-Orchestrator) — coordinates training loop
