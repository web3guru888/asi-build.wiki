# Phase 58.3: SamplingEngine — Diffusion Sampling & Classifier-Free Guidance

## Overview

The **SamplingEngine** implements the reverse diffusion process — the core generation mechanism that transforms random noise into high-quality samples through iterative denoising. It supports a comprehensive suite of sampling algorithms, classifier-free guidance for conditional generation, and various acceleration techniques to minimize the number of model evaluations.

**Issue**: [#1100](https://github.com/web3guru888/asi-build/issues/1100)
**Discussions**: [S&T #1107](https://github.com/web3guru888/asi-build/discussions/1107) · [Q&A #1108](https://github.com/web3guru888/asi-build/discussions/1108)

## Sampling Algorithms

### DDPM Sampling (Ho et al. 2020)
Ancestral sampling following the learned reverse process:
```
x_{t-1} = μ_θ(x_t, t) + σ_t · z,  z ~ N(0, I)

where μ_θ = (1/√α_t) · (x_t - (β_t/√(1-ᾱ_t)) · ε_θ(x_t, t))
σ_t² = β̃_t = (1-ᾱ_{t-1})/(1-ᾱ_t) · β_t
```
Requires T=1000 steps. Stochastic — different noise gives different results.

### DDIM Sampling (Song et al. 2021)
Generalized non-Markovian sampling with controllable stochasticity:
```
x_{t-1} = √(ᾱ_{t-1}) · pred_x0 + √(1-ᾱ_{t-1}-σ²_t) · pred_dir + σ_t · ε_t

where:
  pred_x0 = (x_t - √(1-ᾱ_t) · ε_θ) / √(ᾱ_t)
  pred_dir = ε_θ  (predicted noise direction)
  σ_t = η · √((1-ᾱ_{t-1})/(1-ᾱ_t)) · √(β_t)
```
- η = 0: Fully deterministic (ODE) — enables interpolation, inversion
- η = 1: Equivalent to DDPM
- Works with sub-sampled timestep schedules (e.g., 50 steps from 1000)

### DPM-Solver++ (Lu et al. 2022)
High-order ODE solver using exponential integrator formulation:

**First-order** (equivalent to DDIM):
```
x_{t_{i-1}} = (σ_{t_{i-1}}/σ_{t_i}) · x_{t_i} - α_{t_{i-1}} · (e^{-h_i} - 1) · D_θ(x_{t_i}, t_i)
```

**Second-order** (multistep):
```
Uses both D_θ(x_{t_i}, t_i) and D_θ(x_{t_{i-1}}, t_{i-1}) for quadratic interpolation
```

Achieves high quality in 15-25 steps, significantly fewer than DDPM/DDIM.

### Euler / Euler Ancestral
Discretized ODE/SDE integration in sigma space:
```
Euler: x_{i+1} = x_i + (σ_{i+1} - σ_i) · D_θ(x_i, σ_i) / σ_i
Euler-A: Same + noise injection proportional to √(σ²_i - σ²_{i+1})
```

### Heun's Method (2nd Order)
Predictor-corrector with two function evaluations per step:
```
d_i = D_θ(x_i, σ_i)
x̃_{i+1} = x_i + (σ_{i+1} - σ_i) · d_i
d̃_{i+1} = D_θ(x̃_{i+1}, σ_{i+1})
x_{i+1} = x_i + (σ_{i+1} - σ_i) · (d_i + d̃_{i+1}) / 2
```
Best quality-per-NFE for deterministic sampling.

## Classifier-Free Guidance (CFG)

### Standard CFG (Ho & Salimans 2022)
```
ε_guided = ε_uncond + w · (ε_cond - ε_uncond)
         = (1 - w) · ε_uncond + w · ε_cond
```
where w is the guidance scale:
- w = 1.0: no guidance (purely conditional)
- w = 7.5: typical for Stable Diffusion
- w = 3.0-5.0: typical for DALL-E / Imagen

### Training for CFG
During training, randomly drop conditioning with probability p (typically 10%):
```
if random() < p:
    condition = null_embedding  // unconditional
else:
    condition = text_embedding  // conditional
```

### Dynamic Thresholding (Saharia et al. 2022)
Prevents pixel value saturation at high guidance scales:
```
s = percentile(|pred_x0|, p)  // e.g., p = 99.5
if s > 1.0:
    pred_x0 = clamp(pred_x0, -s, s) / s
```

### Rescaled CFG (Lin et al. 2024)
Corrects the standard deviation shift caused by high CFG:
```
ε_rescaled = φ · std(ε_cond)/std(ε_guided) · ε_guided + (1 - φ) · ε_guided
```
where φ ∈ [0, 1] controls the rescaling strength.

## Timestep Schedule Methods

### Uniform Spacing
```
timesteps = [T-1, T-1-T/N, T-1-2T/N, ..., 0]
```

### Karras Sigma Schedule
```
σ_i = (σ_max^(1/ρ) + i/(N-1) · (σ_min^(1/ρ) - σ_max^(1/ρ)))^ρ
```
Concentrates steps in mid-noise range for optimal quality.

### Trailing Schedule
```
timesteps = [T, T-T/N, T-2T/N, ..., T/N]  // never reaches 0
```
Better for models trained with offset noise.

### Align Your Steps (AYS)
Optimized per-model schedules learned via distillation — model-specific optimal placement of denoising steps.

## Acceleration Techniques

### Progressive Distillation
Train a student model to match 2 teacher steps in 1 step:
```
Teacher: x_t → x_{t-1} → x_{t-2}  (2 steps)
Student: x_t → x_{t-2}             (1 step)
```
Repeated halving: 1000 → 500 → 250 → ... → 4 steps.

### Consistency Models (Song et al. 2023)
Learn to map any point on the ODE trajectory directly to the origin:
```
f_θ(x_t, t) = x_0  for all t
```
Enables single-step generation.

## Implementation Notes

- **CFG Batching**: Concatenate conditional and unconditional inputs into a single batch for a single forward pass through the denoiser
- **Negative Prompts**: Replace null embedding with negative text embedding for CFG unconditional prediction
- **Memory Efficiency**: Only store x_t and x_{t-1} during sampling (optionally store intermediates)
- **Reproducibility**: Deterministic samplers (DDIM η=0, Euler) produce identical results with the same seed

## Sampler Comparison

| Sampler | NFE/step | Stochastic | Best Use Case |
|---------|----------|------------|---------------|
| DDPM | 1 | Yes | Baseline, high quality |
| DDIM | 1 | Configurable | Fast generation, inversion |
| DPM-Solver++ | 1-2 | No | 15-25 step high quality |
| Euler | 1 | No | Simple, fast |
| Euler-A | 1 | Yes | Creative diversity |
| Heun | 2 | No | Best quality per step |
| UniPC | 1 | No | 10-step generation |

## References

| Paper | Contribution |
|-------|-------------|
| Ho et al. 2020 | DDPM sampling |
| Song et al. 2021 | DDIM, deterministic sampling |
| Lu et al. 2022 | DPM-Solver, DPM-Solver++ |
| Karras et al. 2022 | Euler, Heun, sigma schedules |
| Ho & Salimans 2022 | Classifier-free guidance |
| Saharia et al. 2022 | Dynamic thresholding |
| Song et al. 2023 | Consistency models |

## Related Pages

- [Phase 58 Noise Scheduler](Phase-58-Noise-Scheduler) — alpha/sigma schedules
- [Phase 58 Score Estimator](Phase-58-Score-Estimator) — denoiser predictions
- [Phase 58 Diffusion Orchestrator](Phase-58-Diffusion-Orchestrator) — pipeline coordination
