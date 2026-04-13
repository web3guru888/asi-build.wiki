# Phase 45.4: CompressionAnalyzer

## Overview

The CompressionAnalyzer provides comprehensive evaluation of model compression quality across multiple dimensions including parameter reduction, computational savings (FLOPs), memory footprint, and inference latency. Features Pareto frontier visualization, per-layer sensitivity analysis, and automated compression budget allocation.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   CompressionAnalyzer                        │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Model Profiler                           │   │
│  │  Parameters | FLOPs | Memory | Architecture           │   │
│  └──────┬──────────┬──────────┬──────────┬─────────────┘   │
│         │          │          │          │                   │
│  ┌──────▼──────┐ ┌─▼────────┐ ┌─▼───────┐ ┌──────▼──────┐ │
│  │ Compression │ │ Latency  │ │ Memory  │ │Sensitivity │ │
│  │   Ratio     │ │ Profiler │ │Footprint│ │  Analyzer  │ │
│  │  Calculator │ │          │ │Estimator│ │            │ │
│  └──────┬──────┘ └────┬─────┘ └────┬────┘ └─────┬──────┘ │
│         │              │            │             │         │
│  ┌──────▼──────────────▼────────────▼─────────────▼─────┐  │
│  │           Pareto Frontier Engine                      │  │
│  │  Multi-objective | Hypervolume | Dominated solutions  │  │
│  └──────────────────────┬───────────────────────────────┘  │
│                         │                                    │
│  ┌──────────────────────▼──────────────────────────────┐   │
│  │         Budget Allocation Optimizer                   │   │
│  │  DP-based | Greedy | Gradient-free                    │   │
│  └──────────────────────┬──────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼──────────────────────────────┐   │
│  │         Report Generator (JSON / HTML / PDF)          │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### Compression Ratio Computation

```
Parameter CR:  CR_params = |W_orig| / |W_compressed|
FLOPs CR:      CR_flops  = FLOPs_orig / FLOPs_compressed  
Memory CR:     CR_memory = Mem_orig / Mem_compressed
Size CR:       CR_size   = FileSize_orig / FileSize_compressed

Effective compression (quantization):
  CR_quant = bitwidth_orig / bitwidth_compressed  (e.g., 32/8 = 4x)

Combined compression:
  CR_total = CR_pruning × CR_quantization × CR_distillation_arch
```

### FLOPs Computation

```
Conv2d:  FLOPs = 2 × K_h × K_w × C_in × C_out × H_out × W_out
Linear:  FLOPs = 2 × D_in × D_out
BN:      FLOPs = 2 × C × H × W
ReLU:    FLOPs = C × H × W
MHA:     FLOPs = 4 × seq_len × d_model² + 2 × seq_len² × d_model
```

### Pareto Frontier

```
Given solutions S = {(accuracy_i, cost_i)}:

A solution s dominates s' iff:
  accuracy(s) ≥ accuracy(s') AND cost(s) ≤ cost(s')
  with at least one strict inequality

Pareto front P = {s ∈ S : no s' ∈ S dominates s}

Hypervolume indicator:
  HV(P, ref) = volume of space dominated by P bounded by ref point
```

### Roofline Model Analysis

```
Operational intensity: OI = FLOPs / Bytes_transferred

Performance bound:
  If OI < ridge_point:  memory-bound → P = OI × bandwidth
  If OI ≥ ridge_point:  compute-bound → P = peak_compute

ridge_point = peak_compute / peak_bandwidth
```

### Layer-wise Sensitivity Analysis

```
For each layer l and compression level c:
  1. Compress only layer l at level c
  2. Evaluate accuracy: acc(l, c)
  3. Sensitivity: S(l, c) = acc_baseline - acc(l, c)

Fisher information approximation:
  F_l = (1/N) Σ_i (∂L/∂W_l)² evaluated on validation data
  Higher F_l → more sensitive to compression
```

### Budget Allocation via Dynamic Programming

```
Given total budget B and L layers:
  dp[l][b] = min total sensitivity using budget b for layers 0..l

Transition:
  dp[l][b] = min over allocation a_l:
    dp[l-1][b - cost(l, a_l)] + sensitivity(l, a_l)

Optimal allocation: backtrack through dp table
```

## API Reference

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `analyze()` | original, compressed, val_data | `CompressionReport` | Full compression analysis |
| `pareto_frontier()` | models, val_data, objectives | `ParetoFrontier` | Multi-objective Pareto front |
| `profile_latency()` | model, input_shape, hw | `LatencyProfile` | Latency benchmarking |
| `sensitivity_analysis()` | model, data, type, levels | `SensitivityReport` | Per-layer sensitivity |
| `allocate_budget()` | model, budget, constraint | `BudgetAllocation` | Optimal budget allocation |
| `estimate_memory()` | model, input_shape, batch | `MemoryEstimate` | Memory footprint estimation |

## Configuration

```yaml
analyzer:
  profiling:
    warmup_runs: 10
    benchmark_runs: 100
    input_shape: [1, 3, 224, 224]
    target_hardware: "cpu"            # cpu|gpu|mobile|edge
    batch_sizes: [1, 8, 32]
  sensitivity:
    compression_levels: [0.1, 0.3, 0.5, 0.7, 0.9]
    compression_type: "pruning"       # pruning|quantization
    metric: "accuracy"                # accuracy|loss|f1
  pareto:
    objectives: ["accuracy", "latency"]
    num_samples: 100
    hypervolume_ref: [0.0, 1000.0]
  budget:
    method: "dp"                      # dp|greedy|bayesian
    constraint: "params"              # params|flops|latency|memory
    granularity: "layer"              # layer|block|module
  report:
    format: "json"                    # json|html|pdf
    include_plots: true
    include_layer_details: true
```

## References

- Choudhary, T., et al. (2020). "A Comprehensive Survey on Model Compression and Acceleration." *Artificial Intelligence Review*
- Molchanov, P., et al. (2019). "Importance Estimation for Neural Network Pruning." *CVPR 2019*
- Williams, S., Waterman, A., & Patterson, D. (2009). "Roofline: An Insightful Visual Performance Model." *CACM*
- Zitzler, E. & Thiele, L. (1999). "Multiobjective Evolutionary Algorithms: A Comparative Case Study." *IEEE TEC*

---
> **Issue**: [#892](https://github.com/web3guru888/asi-build/issues/892) | **Planning**: [#888](https://github.com/web3guru888/asi-build/discussions/888) | **Show & Tell**: [#900](https://github.com/web3guru888/asi-build/discussions/900) | **Q&A**: [#901](https://github.com/web3guru888/asi-build/discussions/901)
