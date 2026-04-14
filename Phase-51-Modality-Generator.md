# Phase 51.4: ModalityGenerator — Cross-Modal Generation & Synthesis

## Overview

The **ModalityGenerator** enables cross-modal content generation — synthesizing outputs in one modality conditioned on inputs from another. This includes text-to-image generation (DALL-E/Stable Diffusion style), image-to-text captioning (BLIP/LLaVA style), and arbitrary modality-to-modality translation through learned cross-modal mappings.

This component bridges the gap between understanding (encoding + aligning + fusing) and creation (generating new content), making the multi-modal system truly bidirectional.

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                       ModalityGenerator                              │
│                                                                      │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │                     Generation Router                         │   │
│  │  source_modality × target_modality → generator_pipeline      │   │
│  └───────────────────────────┬───────────────────────────────────┘   │
│                              │                                       │
│  ┌───────────────────────────▼───────────────────────────────────┐   │
│  │                    Generator Pipelines                         │   │
│  │                                                                │   │
│  │  ┌─────────────────────────┐  ┌─────────────────────────────┐ │   │
│  │  │   Diffusion Pipeline    │  │  Autoregressive Pipeline    │ │   │
│  │  │                         │  │                             │ │   │
│  │  │  ┌───────────────────┐  │  │  ┌───────────────────────┐ │ │   │
│  │  │  │   VAE Encoder     │  │  │  │  Embedding Layer      │ │ │   │
│  │  │  │   (to latent)     │  │  │  │  (token embeddings)   │ │ │   │
│  │  │  └────────┬──────────┘  │  │  └──────────┬────────────┘ │ │   │
│  │  │  ┌────────▼──────────┐  │  │  ┌──────────▼────────────┐ │ │   │
│  │  │  │  UNet / DiT       │  │  │  │  Causal Transformer   │ │ │   │
│  │  │  │  Denoiser         │  │  │  │  Decoder              │ │ │   │
│  │  │  │  + Cross-Attn     │  │  │  │  + Cross-Attn to      │ │ │   │
│  │  │  │    Conditioning   │  │  │  │    Source Modality     │ │ │   │
│  │  │  └────────┬──────────┘  │  │  └──────────┬────────────┘ │ │   │
│  │  │  ┌────────▼──────────┐  │  │  ┌──────────▼────────────┐ │ │   │
│  │  │  │  DDIM Scheduler   │  │  │  │  Sampling Strategy    │ │ │   │
│  │  │  │  (50 steps)       │  │  │  │  (beam/nucleus/topk)  │ │ │   │
│  │  │  └────────┬──────────┘  │  │  └──────────┬────────────┘ │ │   │
│  │  │  ┌────────▼──────────┐  │  │  ┌──────────▼────────────┐ │ │   │
│  │  │  │   VAE Decoder     │  │  │  │   Detokenizer         │ │ │   │
│  │  │  │   (to pixel)      │  │  │  │   (tokens → text)     │ │ │   │
│  │  │  └───────────────────┘  │  │  └───────────────────────┘ │ │   │
│  │  └─────────────────────────┘  └─────────────────────────────┘ │   │
│  └───────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ┌──────────────┐  ┌────────────────┐  ┌────────────────────────┐   │
│  │  CFG Module   │  │ Quality Eval   │  │ Consistency Checker   │   │
│  │  (Guidance)   │  │ (FID/CLIP/BLEU)│  │ (cross-modal verify)  │   │
│  └──────────────┘  └────────────────┘  └────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Diffusion Generator (Text → Image)

Implements latent diffusion for high-quality image synthesis:

**Forward Diffusion (Training):**
```
q(x_t | x_0) = N(x_t; √(ᾱ_t) x_0, (1-ᾱ_t) I)
```

**Reverse Diffusion (Inference):**
```
p_θ(x_{t-1} | x_t, c) = N(x_{t-1}; μ_θ(x_t, t, c), σ_t² I)
```

Where c is the conditioning signal from the source modality.

```typescript
class DiffusionGenerator {
  vaeEncoder: VAEEncoder;      // Image → latent
  vaeDecoder: VAEDecoder;      // Latent → image
  denoiser: UNetDenoiser;      // Noise prediction network
  scheduler: DDIMScheduler;     // Sampling schedule

  async generate(conditioning: Float32Array, config: ImageGenConfig): Promise<ImageTensor> {
    // Start from pure noise in latent space
    let latent = randomNormal([1, 4, config.height/8, config.width/8]);

    // Iterative denoising
    for (const t of this.scheduler.timesteps(config.numSteps)) {
      // Predict noise with classifier-free guidance
      const noiseUncond = this.denoiser.predict(latent, t, null);
      const noiseCond = this.denoiser.predict(latent, t, conditioning);
      const noise = noiseUncond + config.guidanceScale * (noiseCond - noiseUncond);

      // DDIM step
      latent = this.scheduler.step(latent, noise, t);
    }

    // Decode latent to pixels
    return this.vaeDecoder.decode(latent);
  }
}
```

### 2. Autoregressive Decoder (Image → Text)

Transformer decoder for sequential text generation conditioned on visual features:

```typescript
class AutoregressiveDecoder {
  tokenEmbedding: Embedding;
  transformerDecoder: TransformerDecoder;  // with cross-attention
  lmHead: Linear;

  async caption(imageFeatures: Float32Array[], config: CaptionConfig): Promise<string> {
    let tokens = [BOS_TOKEN];

    for (let step = 0; step < config.maxLength; step++) {
      const tokenEmbeds = this.tokenEmbedding.forward(tokens);
      const hidden = this.transformerDecoder.forward(
        tokenEmbeds,
        crossAttentionKV: imageFeatures  // attend to image
      );

      const logits = this.lmHead.forward(hidden[-1]);

      // Sampling strategy
      const nextToken = config.strategy === "beam"
        ? beamSearch(logits, config.beamWidth)
        : nucleusSample(logits, config.topP, config.temperature);

      if (nextToken === EOS_TOKEN) break;
      tokens.push(nextToken);
    }

    return detokenize(tokens);
  }
}
```

### 3. Classifier-Free Guidance (CFG)

Interpolate between conditional and unconditional generation:

```
ε̃ = ε_uncond + s · (ε_cond - ε_uncond)
```

Where s is the guidance scale (typically 7.5 for text-to-image).

| Guidance Scale | Effect |
|---------------|--------|
| s = 1.0 | No guidance (pure conditional) |
| s = 3.0 | Mild guidance (diverse outputs) |
| s = 7.5 | Standard (good quality-diversity balance) |
| s = 15.0 | Strong guidance (high fidelity, less diversity) |
| s > 20.0 | Over-saturated, artifacts likely |

### 4. Sampling Strategies

**For Diffusion Models:**
- **DDPM**: Full Markov chain (1000 steps, slow but highest quality)
- **DDIM**: Deterministic skip-step sampling (50 steps, fast)
- **DPM-Solver**: ODE solver approach (20-25 steps, fast + high quality)
- **Euler/Euler-A**: Simple discretization with optional ancestral sampling

**For Autoregressive Models:**
- **Greedy**: argmax at each step (deterministic)
- **Beam Search**: Maintain top-k hypotheses (diverse + high quality)
- **Nucleus (top-p)**: Sample from top-p cumulative probability mass
- **Top-K**: Sample from top-k most likely tokens
- **Temperature**: Scale logits before sampling (τ < 1 = sharper, τ > 1 = flatter)

### 5. Quality Evaluator

Automatic quality assessment metrics:

```typescript
class QualityEvaluator {
  async evaluateImage(generated: ImageTensor, reference?: ImageTensor): Promise<ImageQuality> {
    return {
      fid: await this.computeFID(generated, referenceDistribution),
      clipScore: await this.computeCLIPScore(generated, textPrompt),
      is: await this.computeInceptionScore(generated),
      lpips: reference ? await this.computeLPIPS(generated, reference) : null,
    };
  }

  async evaluateText(generated: string, references: string[]): Promise<TextQuality> {
    return {
      bleu: computeBLEU(generated, references),
      cider: computeCIDEr(generated, references),
      meteor: computeMETEOR(generated, references),
      rouge: computeROUGE(generated, references),
    };
  }
}
```

### 6. Consistency Checker

Validates that generated content is semantically consistent with source:

```typescript
class ConsistencyChecker {
  async check(source: ModalityInput, generated: GeneratedOutput): Promise<ConsistencyScore> {
    // Encode both source and generated content
    const sourceEmbed = await this.encoder.encode(source);
    const genEmbed = await this.encoder.encode(generated);

    // Compute alignment score
    const similarity = cosineSimilarity(sourceEmbed.pooled, genEmbed.pooled);

    // Check for semantic drift
    const semanticDrift = 1.0 - similarity;

    return {
      similarity,
      semanticDrift,
      passed: similarity > this.threshold,
      details: await this.detailedAnalysis(source, generated),
    };
  }
}
```

## Interface Specification

```typescript
interface IModalityGenerator {
  // Core generation
  generate(source: LatentEmbedding, targetModality: ModalityType, config: GenerationConfig): Promise<GeneratedOutput>;
  generateBatch(sources: LatentEmbedding[], targetModality: ModalityType, config: GenerationConfig): Promise<GeneratedOutput[]>;

  // Convenience methods
  caption(image: ImageTensor, config?: CaptionConfig): Promise<string>;
  textToImage(text: string, config?: ImageGenConfig): Promise<ImageTensor>;
  textToAudio(text: string, config?: AudioGenConfig): Promise<AudioTensor>;
  imageToAudio(image: ImageTensor): Promise<AudioTensor>;

  // Multi-step generation
  translate(source: LatentEmbedding, sourceModality: ModalityType, targetModality: ModalityType): Promise<GeneratedOutput>;

  // Evaluation
  evaluateQuality(generated: GeneratedOutput, reference?: ModalityInput): Promise<QualityMetrics>;
  checkConsistency(source: ModalityInput, generated: GeneratedOutput): Promise<ConsistencyScore>;

  // Configuration
  setGuidanceScale(scale: number): void;
  setSamplingStrategy(strategy: SamplingStrategy): void;
  listSupportedTranslations(): ModalityPair[];
}

interface GenerationConfig {
  numSteps: number;
  guidanceScale: number;
  temperature: number;
  topK?: number;
  topP?: number;
  seed?: number;
  width?: number;
  height?: number;
  maxLength?: number;
}

interface GeneratedOutput {
  data: unknown;
  modality: ModalityType;
  quality: QualityMetrics;
  generationTimeMs: number;
  config: GenerationConfig;
}
```

## Configuration

```yaml
modality_generator:
  text_to_image:
    model: "latent_diffusion"
    latent_channels: 4
    image_size: 512
    vae: "kl-f8"
    denoiser: "unet_2d"
    scheduler: "ddim"
    default_steps: 50
    default_guidance_scale: 7.5
    safety_filter: true

  image_to_text:
    model: "autoregressive_transformer"
    decoder_layers: 12
    decoder_heads: 12
    decoder_dim: 768
    max_length: 128
    default_strategy: "nucleus"
    default_top_p: 0.9
    default_temperature: 0.7

  quality_evaluation:
    fid_model: "inception_v3"
    clip_model: "clip-vit-base-patch32"
    bleu_max_ngram: 4

  consistency:
    threshold: 0.6
    encoder: "clip"
```

## Testing Strategy

### Unit Tests
- Diffusion forward/reverse pass consistency
- DDIM sampling produces deterministic outputs with fixed seed
- Autoregressive decoder respects max_length and EOS
- CFG correctly interpolates conditional/unconditional outputs
- Quality metrics compute correct values on known inputs

### Integration Tests
- Text-to-image generates images matching text descriptions
- Image captioning produces grammatically correct output
- Round-trip consistency: image → caption → image similarity > threshold
- Multi-step translation chains maintain semantic content

### Quality Benchmarks
- FID < 30 on COCO text-to-image
- CIDEr > 100 on COCO captioning
- CLIP-Score > 0.3 for text-image alignment

## References

1. Ramesh et al. (2022) — "Hierarchical Text-Conditional Image Generation with CLIP Latents" (DALL-E 2)
2. Rombach et al. (2022) — "High-Resolution Image Synthesis with Latent Diffusion Models"
3. Ho et al. (2020) — "Denoising Diffusion Probabilistic Models"
4. Song et al. (2021) — "Denoising Diffusion Implicit Models" (DDIM)
5. Ho & Salimans (2022) — "Classifier-Free Diffusion Guidance"
6. Li et al. (2023) — "BLIP-2: Bootstrapping Language-Image Pre-training"
7. Liu et al. (2023) — "Visual Instruction Tuning" (LLaVA)
8. Lu et al. (2022) — "DPM-Solver: A Fast ODE Solver for Diffusion Models"

---

*[← Phase 51.3: MultiModalFusion](Phase-51-Multi-Modal-Fusion) | [Phase 51.5: MultiModalOrchestrator →](Phase-51-Multi-Modal-Orchestrator)*
