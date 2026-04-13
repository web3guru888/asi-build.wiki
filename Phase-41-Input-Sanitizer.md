# Phase 41.4 — InputSanitizer

## Overview

The **InputSanitizer** implements input preprocessing defenses that neutralize adversarial perturbations before they reach the model in ASI-Build. It provides feature squeezing (Xu et al. 2018), JPEG compression, spatial smoothing, and adversarial detection methods that identify and filter malicious inputs without requiring model retraining.

## Architecture

```
┌──────────────────────────────────────────────┐
│           InputSanitizer                     │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ FeatureSqueezer│ │ SpatialSmoother │       │
│  │ -bit_depth    │  │ -median_filter  │       │
│  │ -color_depth  │  │ -gaussian_blur  │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       CompressionDefense           │      │
│  │  -jpeg  -png_quantize  -webp      │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     AdversarialDetector            │      │
│  │  -prediction_diff  -statistical    │      │
│  │  -neural_detector  -ensemble       │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Sanitization Methods

| Method | Mechanism | Robustness | Clean Accuracy Impact |
|--------|----------|-----------|---------------------|
| Bit Depth Reduction | Quantize pixel values | Moderate vs L∞ | < 1% |
| Spatial Smoothing | Median/Gaussian filter | Moderate vs L2 | 1-3% |
| JPEG Compression | DCT + quantization | Good vs L∞ | 1-2% |
| Total Variation Min. | Minimize TV denoising | Good vs L2 | 2-5% |
| Input Transformation | Random resize + pad | Moderate | 1-3% |
| Neural Denoiser | Trained denoising network | High (adaptive) | 2-5% |

## Detection Methods

| Method | Mechanism | False Positive Rate | Reference |
|--------|----------|-------------------|-----------|
| Feature Squeezing Comparison | Compare predictions before/after squeezing | < 5% | Xu et al. (2018) |
| MagNet | Autoencoder reconstruction distance | < 3% | Meng & Chen (2017) |
| Statistical Testing | Distribution shift detection | Configurable | Grosse et al. (2017) |
| Ensemble Disagreement | Multiple model consensus check | < 5% | Strauss et al. (2017) |
| LID (Local Intrinsic Dimensionality) | Manifold analysis | < 5% | Ma et al. (2018) |

## API Summary

```python
class InputSanitizerProtocol(Protocol):
    async def sanitize(inputs, config) -> SanitizedInputs
    async def detect_adversarial(inputs, model, config) -> DetectionResult
    async def feature_squeeze(inputs, config) -> SqueezedInputs
    async def jpeg_compress(inputs, quality, config) -> CompressedInputs
    async def spatial_smooth(inputs, config) -> SmoothedInputs
    async def sanitize_and_detect(inputs, model, config) -> SanitizedDetectionResult
```

## Configuration

```python
@dataclass(frozen=True)
class SanitizerConfig:
    methods: list[str] = ("jpeg", "spatial")  # jpeg | spatial | bit_depth | tv | transform | neural
    jpeg_quality: int = 75
    bit_depth: int = 4
    spatial_kernel: int = 3
    spatial_type: str = "median"      # median | gaussian
    gaussian_sigma: float = 1.0
    detection_enabled: bool = True
    detection_threshold: float = 0.1  # L1 diff threshold for squeezing detection
    detection_method: str = "squeeze"  # squeeze | magnet | lid | ensemble
    reject_adversarial: bool = True
```

## Integration Points

- **Phase 41.1 AdversarialAttackSimulator** — defense evaluation against attacks
- **Phase 41.3 AdversarialTrainer** — sanitization + robust model combination
- **Phase 41.5 SecurityOrchestrator** — input validation pipeline

## References

- Xu et al. (2018) — *Feature Squeezing: Detecting Adversarial Examples in Deep Neural Networks*
- Meng & Chen (2017) — *MagNet: A Two-Pronged Defense against Adversarial Examples*
- Dziugaite et al. (2016) — *A Study of the Effect of JPG Compression on Adversarial Images*
- Xie et al. (2018) — *Mitigating Adversarial Effects Through Randomization*

## Related

- Issue: [#828](https://github.com/web3guru888/asi-build/issues/828)
- Show & Tell: [#836](https://github.com/web3guru888/asi-build/discussions/836)
- Q&A: [#837](https://github.com/web3guru888/asi-build/discussions/837)
- Planning: [#824](https://github.com/web3guru888/asi-build/discussions/824)
