# Phase 41.4 — Input Sanitizer

> **Component**: `InputSanitizer`
> **Phase**: 41 — Adversarial Robustness & Security Intelligence
> **Issue**: [#828](https://github.com/web3guru888/asi-build/issues/828)
> **Status**: Specification Complete

## Overview

The InputSanitizer implements reactive, model-agnostic defenses that transform or filter inputs before they reach the model — detecting and neutralizing adversarial perturbations at the input level. It implements feature squeezing (Xu et al., 2018), JPEG compression defense, spatial smoothing, denoising autoencoders, and anomaly-based detection.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        InputSanitizer                            │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐    │
│  │  Detection   │  │ Sanitization│  │  Anomaly Detection   │    │
│  │  Pipeline    │  │ Pipeline    │  │                      │    │
│  │              │  │             │  │  Statistical tests    │    │
│  │  Feature     │  │  Bit-depth  │  │  Feature distance     │    │
│  │  Squeezing   │  │  Reduction  │  │  Logit analysis       │    │
│  │  Detection   │  │             │  │  Input reconstruction │    │
│  │              │  │  Spatial    │  │  Ensemble agreement    │    │
│  │  Ensemble    │  │  Smoothing  │  │                      │    │
│  │  Disagreement│  │             │  │                      │    │
│  │              │  │  JPEG       │  │                      │    │
│  │  MagNet      │  │  Compress   │  │                      │    │
│  │  Detection   │  │             │  │                      │    │
│  │              │  │  Denoising  │  │                      │    │
│  └──────┬───────┘  └──────┬──────┘  └──────────┬───────────┘    │
│         │                 │                     │                │
│  ┌──────▼─────────────────▼─────────────────────▼─────────────┐  │
│  │              Decision Engine                                │  │
│  │  Accept (clean) | Sanitize (suspected) | Reject (adversarial)│  │
│  └─────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Detection Methods

### Feature Squeezing Detection (Xu et al., 2018)

Adversarial perturbations are fragile — simple input transformations often destroy them. If the model's prediction changes significantly after squeezing, the input is likely adversarial.

```python
class FeatureSqueezingDetector:
    def __init__(self, model, squeezers, threshold=0.05):
        self.model = model
        self.squeezers = squeezers  # [bit_depth_reduce, spatial_smooth, jpeg_compress]
        self.threshold = threshold
    
    def detect(self, x):
        original_pred = F.softmax(self.model(x), dim=1)
        max_distance = 0.0
        
        for squeezer in self.squeezers:
            squeezed_pred = F.softmax(self.model(squeezer(x)), dim=1)
            distance = torch.norm(original_pred - squeezed_pred, p=1).item()
            max_distance = max(max_distance, distance)
        
        return max_distance > self.threshold, max_distance
```

### Ensemble Disagreement Detection

Multiple models should agree on clean inputs but may disagree on adversarial inputs crafted for a single model.

### MagNet Detection (Meng & Chen, 2017)

Uses autoencoder reconstruction error — adversarial inputs produce higher reconstruction error than clean inputs.

## Sanitization Methods

### Bit-Depth Reduction
```python
def bit_depth_reduce(x, bits=4):
    max_val = 2 ** bits - 1
    return torch.round(x * max_val) / max_val
```

### Spatial Smoothing
```python
def spatial_smooth(x, kernel_size=3):
    return F.avg_pool2d(x, kernel_size, stride=1, padding=kernel_size//2)
```

### JPEG Compression
```python
def jpeg_compress(x, quality=75):
    # Convert to PIL → JPEG compress → decompress → back to tensor
    img = to_pil(x)
    buffer = io.BytesIO()
    img.save(buffer, format='JPEG', quality=quality)
    buffer.seek(0)
    return to_tensor(Image.open(buffer))
```

### Denoising Autoencoder
```python
def denoise(x, autoencoder):
    """Reconstruct input through trained denoising autoencoder."""
    return autoencoder(x)  # Trained to reconstruct clean images
```

## Adaptive Attack Considerations

Per Athalye et al. (2018) and Tramèr et al. (2020), input-level defenses must be evaluated against adaptive attacks:

- **BPDA**: For non-differentiable transformations, approximate gradients through the defense
- **EOT**: For randomized defenses, average gradients over multiple applications
- **Adaptive threshold search**: Binary search for minimal perturbation that evades detection

Our evaluation includes all three adaptive attack methods to avoid false security claims.

## Decision Policies

| Policy | When to Use | Trade-off |
|--------|-------------|-----------|
| **Detect & Reject** | Security-critical systems | Reduces availability |
| **Detect & Sanitize** | Production inference | May degrade accuracy |
| **Always Sanitize** | Simplest deployment | Constant accuracy cost |
| **Ensemble Detection** | High-value targets | Higher compute cost |

## API Reference

```typescript
interface InputSanitizer {
  sanitize(input: Tensor, config: SanitizationConfig): Promise<SanitizationResult>;
  detect(input: Tensor, model: Model, config: DetectionConfig): Promise<{isAdversarial: boolean, confidence: number}>;
  evaluateDetection(cleanData: Tensor[], advData: Tensor[], model: Model, config: DetectionConfig): Promise<DetectionReport>;
  createPipeline(config: SanitizationConfig & DetectionConfig): (input: Tensor) => Promise<SanitizationResult>;
}
```

## Configuration

```yaml
input_sanitizer:
  detection:
    methods: ["feature_squeezing", "ensemble_disagreement"]
    feature_squeezing:
      squeezers: ["bit_depth", "spatial_smooth", "jpeg_compress"]
      l1_threshold: 0.05
  sanitization:
    pipeline: ["jpeg_compress", "spatial_smooth"]
    jpeg_quality: 80
  policy:
    action_on_detection: "sanitize"
    confidence_threshold: 0.7
```

## Integration Points

| Component | Integration |
|-----------|-------------|
| AttackSimulator (41.1) | Generate adversarial examples to test detection |
| AdversarialTrainer (41.3) | Combined defense: robust model + input sanitization |
| SecurityOrchestrator (41.5) | First layer in blue team defense chain |
| Explainability (39.x) | Explain detection decisions |

## References

- Xu et al. (2018) — Feature Squeezing: Detecting Adversarial Examples in DNNs
- Meng & Chen (2017) — MagNet: A Two-Pronged Defense
- Athalye et al. (2018) — Obfuscated Gradients Give a False Sense of Security
- Tramèr et al. (2020) — On Adaptive Attacks to Adversarial Example Defenses
- Dziugaite et al. (2016) — Effect of JPG Compression on Adversarial Images
