# Phase 58.5: DiffusionOrchestrator — End-to-End Generation Pipeline & Flow Matching

## Overview

The **DiffusionOrchestrator** unifies all Phase 58 components into a cohesive end-to-end generative system. It manages complete workflows from training through inference, supports multiple pipeline architectures (pixel-space, latent-space, cascaded, flow matching), integrates fine-tuning methods (LoRA, DreamBooth), and provides inference optimization for production deployment.

**Issue**: [#1102](https://github.com/web3guru888/asi-build/issues/1102)
**Discussions**: [S&T #1111](https://github.com/web3guru888/asi-build/discussions/1111) · [Q&A #1112](https://github.com/web3guru888/asi-build/discussions/1112)

## Pipeline Types

### Pixel-Space Diffusion
Direct diffusion in image space (DDPM, ADM, Imagen):
```
Training: x_0 → add noise → denoise → compute loss
Sampling: x_T ~ N(0,I) → iterative denoising → x_0
```
Highest quality but most expensive computationally.

### Latent Diffusion (Stable Diffusion)
Diffusion in compressed VAE latent space:
```
Training: x_0 → VAE_encode → z_0 → add noise → denoise → compute loss
Sampling: z_T ~ N(0,I) → iterative denoising → z_0 → VAE_decode → x_0
```
16-64× cheaper than pixel-space with comparable quality.

### Cascaded Diffusion (Imagen)
Multi-stage pipeline with progressive upsampling:
```
Stage 1: text → 64×64 base generation
Stage 2: 64×64 → 256×256 super-resolution (with noise augmentation)
Stage 3: 256×256 → 1024×1024 super-resolution
```
Each stage is a separate diffusion model. Noise augmentation between stages prevents error accumulation.

### Flow Matching (Lipman et al. 2023)
Simulation-free training of continuous normalizing flows:
```
Training:
  x_0 ~ p_data,  x_1 ~ N(0,I)
  x_t = (1-t) · x_0 + t · x_1    (linear interpolation)
  u_t = x_1 - x_0                  (target velocity)
  Loss = ‖u_θ(x_t, t) - u_t‖²

Sampling:
  x_1 ~ N(0,I)
  dx/dt = u_θ(x_t, t)             (ODE integration from t=1 to t=0)
```
Advantages over score matching: simpler training, straighter ODE paths, fewer sampling steps.

### Rectified Flow (Liu et al. 2023)
Straightens ODE paths via iterative rectification:
```
1. Train flow matching model
2. Generate (x_0, x_1) pairs by running the learned ODE
3. Retrain with straight paths between paired (x_0, x_1)
4. Repeat — paths become increasingly straight
```
Enables 1-4 step generation after sufficient rectification + distillation.

## Training Pipeline

### Standard Training Loop
```python
for batch in dataloader:
    x_0 = batch['images']
    z_0 = vae.encode(x_0) if latent_mode else x_0
    
    t = noise_scheduler.sample_timesteps(batch_size)
    noise = torch.randn_like(z_0)
    z_t = noise_scheduler.add_noise(z_0, noise, t)
    
    # Classifier-free guidance: random condition drop
    condition = text_encoder(batch['text'])
    if random() < uncond_prob:
        condition = null_condition
    
    prediction = score_estimator(z_t, t, condition)
    loss = compute_weighted_loss(prediction, noise, t)
    
    optimizer.step(loss)
    ema.update(score_estimator)
```

### Training Hyperparameters

| Parameter | Typical Value | Notes |
|-----------|---------------|-------|
| Learning rate | 1e-4 to 5e-5 | Constant or cosine decay |
| Batch size | 256-2048 | Effective with gradient accumulation |
| EMA decay | 0.9999 | Higher for larger models |
| Warmup steps | 5000-10000 | Linear warmup |
| Total steps | 500K-1M | Dataset-dependent |
| Mixed precision | bf16 | fp16 with loss scaling also works |
| Gradient clipping | 1.0 | Max gradient norm |
| Uncond drop rate | 0.1 | For CFG training |

### Noise Offset (Lin et al. 2023)
Adds small global noise to enable very dark/bright image generation:
```
noise = randn_like(z_0) + noise_offset · randn(batch_size, channels, 1, 1)
```
Typical noise_offset = 0.1.

## Fine-Tuning Methods

### LoRA (Hu et al. 2022)
Low-rank adaptation of attention layers:
```
W' = W + α · BA    where B ∈ R^(d×r), A ∈ R^(r×k), r << min(d,k)
```
- Typical rank: 4-128 (higher = more expressiveness)
- Only trains ~0.1-1% of parameters
- Multiple LoRAs can be composed: W + α₁·B₁A₁ + α₂·B₂A₂

### DreamBooth (Ruiz et al. 2023)
Subject-driven generation via few-shot fine-tuning:
```
L = L_diffusion(subject_images, "a [V] dog") + λ · L_diffusion(class_images, "a dog")
```
- 3-5 subject images needed
- Prior preservation loss prevents language drift
- Unique identifier token [V] binds to subject

### Textual Inversion (Gal et al. 2023)
Learn new text tokens to represent concepts:
```
Freeze all model weights
Only optimize: embedding([S*]) for new concept token
```
Extremely lightweight (single embedding vector), but limited expressiveness.

### ControlNet Fine-Tuning
Train spatial conditioning on new control types:
```
1. Create ControlNet copy of UNet encoder
2. Add zero convolutions at each connection
3. Train only ControlNet weights (original UNet frozen)
4. Control signal → ControlNet → residual features → UNet decoder
```

## Inference Optimization

### Compilation & Acceleration
- **torch.compile**: 1.5-2× speedup via graph optimization and kernel fusion
- **TensorRT**: 2-3× speedup via int8/fp16 optimized kernels on NVIDIA GPUs
- **ONNX Runtime**: Cross-platform optimization with execution providers
- **CoreML**: Apple Silicon acceleration

### Token Merging (ToMe)
Reduce attention computation by merging similar tokens:
```
1. Partition tokens into src and dst sets
2. Find most similar pairs (cosine similarity)
3. Merge top-r% pairs by averaging
4. Run attention on reduced token set
5. Unmerge for output
```
Achieves 2× speedup with negligible quality loss at merge ratio 0.5.

### Quantization
- **INT8 Weight-Only**: 4× memory reduction, ~1.5× speedup
- **INT4 (GPTQ/AWQ)**: 8× memory reduction for fitting large models
- **FP8**: Native on Hopper GPUs, minimal quality loss

### Batched CFG
Process conditional and unconditional predictions in a single batched forward pass:
```
input = concat([z_t_cond, z_t_uncond])  // batch dim
output = model(input)
cond_pred, uncond_pred = split(output)
guided = uncond_pred + w * (cond_pred - uncond_pred)
```

## Evaluation Metrics

### FID (Fréchet Inception Distance)
Measures distribution similarity using Inception-v3 features:
```
FID = ‖μ_r - μ_g‖² + Tr(Σ_r + Σ_g - 2(Σ_r·Σ_g)^(1/2))
```
Lower is better. Typically computed on 50K generated samples.

### CLIP Score
Measures text-image alignment:
```
CLIP Score = cos(CLIP_image(img), CLIP_text(prompt))
```
Higher is better. Captures semantic faithfulness to prompt.

### Inception Score (IS)
Measures quality and diversity:
```
IS = exp(E_x[KL(p(y|x) ‖ p(y))])
```

### Human Preference
- **HPSV2**: Trained on human preference data
- **PickScore**: Pick-a-Pic preference predictor
- **ImageReward**: RLHF-based quality scorer

## Architecture Diagram

```
                    ┌─────────────────────────────────────────┐
                    │         DiffusionOrchestrator            │
                    └─────────────┬───────────────────────────┘
                                  │
            ┌─────────────────────┼─────────────────────┐
            │                     │                     │
      ┌─────▼──────┐    ┌───────▼────────┐    ┌──────▼───────┐
      │   Training   │    │   Inference     │    │  Evaluation   │
      │   Pipeline   │    │   Pipeline      │    │  Pipeline     │
      └──────┬───────┘    └───────┬────────┘    └──────┬───────┘
             │                    │                     │
    ┌────────┼─────────┐   ┌─────┼──────┐        ┌────┼────┐
    │        │         │   │     │      │        │    │    │
NoiseSchd  Score   Latent  Sampling  Latent    FID  CLIP  IS
           Estim   Encoder Engine   Decoder
```

## References

| Paper | Contribution |
|-------|-------------|
| Rombach et al. 2022 | Latent Diffusion pipeline |
| Saharia et al. 2022 | Imagen cascaded pipeline |
| Lipman et al. 2023 | Flow Matching |
| Liu et al. 2023 | Rectified Flow / InstaFlow |
| Song et al. 2023 | Consistency Models |
| Hu et al. 2022 | LoRA fine-tuning |
| Ruiz et al. 2023 | DreamBooth |
| Bolya & Hoffman 2023 | Token Merging (ToMe) |

## Related Pages

- [Phase 58 Noise Scheduler](Phase-58-Noise-Scheduler) — noise schedule management
- [Phase 58 Score Estimator](Phase-58-Score-Estimator) — denoiser network
- [Phase 58 Sampling Engine](Phase-58-Sampling-Engine) — sampling algorithms
- [Phase 58 Latent Diffusion Encoder](Phase-58-Latent-Diffusion-Encoder) — VAE and conditioning
- [Phase 45 Model Compression Orchestrator](Phase-45-Model-Compression-Orchestrator) — quantization foundations
- [Phase 57 MoE Orchestrator](Phase-57-MoE-Orchestrator) — previous phase
