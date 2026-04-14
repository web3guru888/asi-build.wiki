# Phase 58.2: ScoreEstimator — Score Function Learning & Denoiser Architectures

## Overview

The **ScoreEstimator** learns to predict the score function ∇_x log p_t(x) — the direction pointing toward higher data density at each noise level. In practice, this is equivalent to learning a denoiser that predicts the noise (ε-prediction), the clean signal (x₀-prediction), or the velocity (v-prediction). This module implements both UNet and Diffusion Transformer (DiT) architectures.

**Issue**: [#1099](https://github.com/web3guru888/asi-build/issues/1099)
**Discussions**: [S&T #1105](https://github.com/web3guru888/asi-build/discussions/1105) · [Q&A #1106](https://github.com/web3guru888/asi-build/discussions/1106)

## Parameterization Strategies

### ε-prediction (Ho et al. 2020)
The network predicts the noise that was added: ε_θ(x_t, t) ≈ ε
```
Loss = E_{t,x_0,ε}[‖ε - ε_θ(x_t, t)‖²]
```
Most common parameterization. Simple and effective but assigns equal weight to all frequency components.

### v-prediction (Salimans & Ho 2022)
The network predicts the "velocity": v = √(ᾱ_t)·ε - √(1-ᾱ_t)·x₀
```
Loss = E_{t,x_0,ε}[‖v - v_θ(x_t, t)‖²]
```
Better numerical properties at high SNR (near t=0), enables progressive distillation, and avoids color shift issues.

### x₀-prediction
The network directly predicts the clean image: x̂₀ = f_θ(x_t, t)
```
Loss = E_{t,x_0,ε}[‖x_0 - f_θ(x_t, t)‖²]
```
Useful for human interpretability (can visualize predicted clean image at each step) but less stable for training.

### Score Prediction (Song et al. 2021)
Directly estimates the score: s_θ(x_t, t) ≈ ∇_x log p_t(x)
```
The relationship: s_θ = -ε_θ / √(1-ᾱ_t)
```

## UNet Architecture

The UNet is the workhorse architecture of diffusion models, featuring:

### Encoder Path
```
Input (C×H×W)
  → ResBlock(C→M) → ResBlock(M→M) → [SelfAttn] → Downsample
  → ResBlock(M→2M) → ResBlock(2M→2M) → [SelfAttn] → Downsample
  → ResBlock(2M→4M) → ResBlock(4M→4M) → [SelfAttn + CrossAttn] → Downsample
  → ResBlock(4M→8M) → ResBlock(8M→8M) → [SelfAttn + CrossAttn]
```

### Middle Block
```
ResBlock(8M→8M) → SelfAttn + CrossAttn → ResBlock(8M→8M)
```

### Decoder Path (with skip connections)
```
  → ResBlock(16M→4M) → [SelfAttn + CrossAttn] → Upsample
  → ResBlock(8M→2M) → [SelfAttn + CrossAttn] → Upsample
  → ResBlock(4M→M) → [SelfAttn] → Upsample
  → ResBlock(2M→M) → GroupNorm → SiLU → Conv(M→C)
```

### Key UNet Components
- **ResBlock**: Conv → GroupNorm → SiLU → Conv + time embedding injection via scale-shift
- **SelfAttention**: QKV from spatial features, enables global context
- **CrossAttention**: Q from spatial, K/V from conditioning (text embeddings)
- **Spatial Transformer** (Rombach): LayerNorm → SelfAttn → CrossAttn → FFN

## Diffusion Transformer (DiT) Architecture

The DiT replaces UNet with a Vision Transformer backbone:

### Patchification
```
Input latent (C×H×W) → Patches (N × D)
where N = (H/p) × (W/p), D = C × p²
```

### Transformer Blocks (×L)
```
x → LayerNorm → adaLN-Zero(x, c) → MultiHeadSelfAttention → x + residual
x → LayerNorm → adaLN-Zero(x, c) → MLP → x + residual
```

### adaLN-Zero Conditioning
Instead of cross-attention, DiT injects conditioning via adaptive layer norm:
```
(γ₁, β₁, α₁, γ₂, β₂, α₂) = MLP(c)  // 6 parameters from condition
h = α₁ · Attention(γ₁ · LayerNorm(x) + β₁) + x
out = α₂ · MLP(γ₂ · LayerNorm(h) + β₂) + h
```
Initial values set to zero so each block starts as identity → stable training.

### DiT Scaling
| Model | Depth | Hidden | Heads | Params |
|-------|-------|--------|-------|--------|
| DiT-S | 12 | 384 | 6 | 33M |
| DiT-B | 12 | 768 | 12 | 130M |
| DiT-L | 24 | 1024 | 16 | 458M |
| DiT-XL | 28 | 1152 | 16 | 675M |

## Time Conditioning

### Sinusoidal Embedding
```
PE(t, 2i) = sin(t / 10000^(2i/d))
PE(t, 2i+1) = cos(t / 10000^(2i/d))
```
Followed by 2-layer MLP: Linear(d→4d) → SiLU → Linear(4d→4d)

### Fourier Features (Karras et al. 2022)
Random Fourier features for continuous sigma:
```
emb(σ) = [sin(2π·f₁·log(σ)), cos(2π·f₁·log(σ)), ..., sin(2π·f_k·log(σ)), cos(2π·f_k·log(σ))]
```

## EDM Preconditioning Framework

Karras et al. (2022) introduce preconditioning for stable training at all noise levels:
```
D_θ(x; σ) = c_skip(σ)·x + c_out(σ)·F_θ(c_in(σ)·x; c_noise(σ))
```
where:
- c_skip(σ) = σ_data² / (σ² + σ_data²) — skip connection weight
- c_out(σ) = σ·σ_data / √(σ² + σ_data²) — output scaling
- c_in(σ) = 1 / √(σ² + σ_data²) — input scaling
- c_noise(σ) = ln(σ)/4 — noise conditioning

This ensures the network F_θ has unit variance inputs and outputs at all noise levels.

## Training Details

### EMA (Exponential Moving Average)
```
θ_ema ← decay · θ_ema + (1 - decay) · θ
```
Typical decay = 0.9999. EMA model is used for generation (smoother predictions).

### Loss Weighting
Different weighting schemes emphasize different noise levels:
- **Uniform**: w(t) = 1 (standard)
- **SNR**: w(t) = SNR(t) (emphasizes low noise)
- **Truncated SNR**: w(t) = max(SNR(t), 1) (balanced)
- **Min-SNR-γ**: w(t) = min(SNR(t), γ) (Hang et al. 2023)

## References

| Paper | Contribution |
|-------|-------------|
| Ho et al. 2020 | UNet denoiser with timestep conditioning |
| Song et al. 2021 | Score-based SDE framework |
| Peebles & Xie 2023 | DiT: transformer-based diffusion |
| Karras et al. 2022 | EDM preconditioning framework |
| Salimans & Ho 2022 | v-prediction parameterization |
| Rombach et al. 2022 | Spatial transformer for cross-attention |

## Related Pages

- [Phase 58 Noise Scheduler](Phase-58-Noise-Scheduler) — provides timestep and noise parameters
- [Phase 58 Sampling Engine](Phase-58-Sampling-Engine) — calls denoiser during reverse process
- [Phase 58 Latent Diffusion Encoder](Phase-58-Latent-Diffusion-Encoder) — provides conditioning context
