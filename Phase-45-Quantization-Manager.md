# Phase 45.3: QuantizationManager

## Overview

The QuantizationManager implements comprehensive neural network quantization supporting post-training quantization (PTQ), quantization-aware training (QAT), mixed-precision quantization, and hardware-aware optimization. Reduces model size 2-8x and inference latency 2-4x by converting floating-point representations to lower precision while maintaining accuracy.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   QuantizationManager                        │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Quantization Scheme Selector                │   │
│  └──────┬──────────┬──────────┬──────────┬─────────────┘   │
│         │          │          │          │                   │
│  ┌──────▼──────┐ ┌─▼────────┐│┌─────────▼──┐ ┌──────────┐ │
│  │    PTQ      │ │   QAT    │││  Mixed-    │ │ Binary/  │ │
│  │ Calibrate → │ │ Fake Q → │││  Precision │ │ Ternary  │ │
│  │ Quantize    │ │ Train →  │││  Search    │ │ Networks │ │
│  │             │ │ Quantize │││            │ │          │ │
│  └──────┬──────┘ └────┬─────┘│└──────┬─────┘ └────┬─────┘ │
│         │              │      │       │            │        │
│  ┌──────▼──────────────▼──────▼───────▼────────────▼────┐  │
│  │           Quantization Parameter Manager              │  │
│  │  Scale | Zero-point | Per-tensor | Per-channel        │  │
│  └──────────────────────┬───────────────────────────────┘  │
│                         │                                    │
│  ┌──────────────────────▼──────────────────────────────┐   │
│  │        Hardware-Aware Optimization Engine             │   │
│  │  CPU(AVX) | GPU(TensorCore) | NPU | DSP | Mobile    │   │
│  └──────────────────────┬──────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼──────────────────────────────┐   │
│  │        Quantized Model Export & Validation            │   │
│  │  Numerical equivalence | Accuracy verification        │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### Uniform Affine Quantization

Maps floating-point values to integer grid:

```
x_q = clamp(round(x / scale + zero_point), q_min, q_max)
x_dequant = (x_q - zero_point) × scale

scale = (x_max - x_min) / (q_max - q_min)
zero_point = round(q_min - x_min / scale)

For INT8: q_min=0, q_max=255 (unsigned) or q_min=-128, q_max=127 (signed)
```

### Calibration Methods (PTQ)

```
Min-Max:     scale based on observed min/max values
Percentile:  scale based on p-th percentile (e.g., 99.99%)
Entropy:     minimize KL divergence between FP32 and quantized distributions
MSE:         minimize mean squared error between original and quantized tensors
```

### Quantization-Aware Training (QAT)

```
Forward:  x_q = FakeQuantize(x) = dequant(quant(x))
Backward: Straight-Through Estimator (STE)
          ∂L/∂x = ∂L/∂x_q × 1_{x_min ≤ x ≤ x_max}

Learnable parameters: scale (s), zero_point (z)
  s_new = s - lr × ∂L/∂s
  z_new = z - lr × ∂L/∂z
```

### Mixed-Precision Search (HAQ)

```
Objective: min_{b₁,...,b_L} Σ_l Sensitivity(l, b_l)
Subject to: Σ_l Size(l, b_l) ≤ Budget
            b_l ∈ {2, 4, 8, 16} for each layer l

Solved via:
- Reinforcement learning (DDPG agent)
- Integer linear programming
- Hessian-based sensitivity (HAWQ)
```

### Cross-Layer Equalization (CLE)

```
For consecutive layers W₁, W₂:
  Find scaling factor s per channel to equalize weight ranges
  W₁' = W₁ × diag(s)
  W₂' = diag(1/s) × W₂
  
This reduces quantization error without changing model output
```

## API Reference

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `quantize_ptq()` | model, calibration_data, bitwidth, granularity | `QuantizedModel` | Post-training quantization |
| `quantize_qat()` | model, train_data, bitwidth, epochs | `QuantizedModel` | Quantization-aware training |
| `mixed_precision_search()` | model, val_data, target, hw | `MixedPrecisionConfig` | Search optimal bitwidths |
| `quantize()` | model, scheme, target_hw | `QuantizedModel` | Unified quantization interface |
| `calibrate()` | model, data, method | `CalibrationResult` | Run calibration for PTQ |

## Configuration

```yaml
quantization:
  scheme: "ptq"                      # ptq|qat|mixed|binary|ternary
  bitwidth: 8                         # Default bitwidth
  weight_bitwidth: 8                  # Weight quantization bits
  activation_bitwidth: 8              # Activation quantization bits
  ptq:
    calibration_method: "percentile"  # minmax|percentile|entropy|mse
    calibration_samples: 1000         # Number of calibration samples
    percentile: 99.99                 # For percentile method
    granularity: "per_channel"        # per_tensor|per_channel
    cross_layer_equalization: true
    bias_correction: true
    adaround: false                   # AdaRound optimization
  qat:
    epochs: 10
    lr: 0.0001
    freeze_bn_epochs: 3               # Freeze BN stats after N epochs
    learnable_params: true            # Learn scale/zero_point
  mixed_precision:
    search_method: "sensitivity"      # sensitivity|rl|ilp|hawq
    bitwidth_choices: [2, 4, 8, 16]
    target_compression: 4.0           # Target compression ratio
  hardware:
    target: "generic"                 # generic|cpu_avx|gpu_tensorcore|npu|mobile
    backend: "onnxruntime"            # onnxruntime|tensorrt|tflite
```

## References

- Jacob, B., et al. (2018). "Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference." *CVPR 2018*
- Nagel, M., et al. (2021). "A White Paper on Neural Network Quantization." *Qualcomm AI Research*
- Wang, K., et al. (2019). "HAQ: Hardware-Aware Automated Quantization with Mixed Precision." *CVPR 2019*
- Dong, Z., et al. (2019). "HAWQ: Hessian AWare Quantization." *ICCV 2019*
- Nagel, M., et al. (2020). "Up or Down? Adaptive Rounding for Post-Training Quantization." *ICML 2020*

---
> **Issue**: [#891](https://github.com/web3guru888/asi-build/issues/891) | **Planning**: [#888](https://github.com/web3guru888/asi-build/discussions/888) | **Show & Tell**: [#898](https://github.com/web3guru888/asi-build/discussions/898) | **Q&A**: [#899](https://github.com/web3guru888/asi-build/discussions/899)
