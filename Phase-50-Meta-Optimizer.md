# Phase 50.4 — MetaOptimizer

> **Issue**: [#973 — Phase 50.4: MetaOptimizer](https://github.com/web3guru888/asi-build/issues/973)
> **Discussions**: [Show & Tell](https://github.com/web3guru888/asi-build/discussions/981) · [Q&A](https://github.com/web3guru888/asi-build/discussions/982)
> **Phase Planning**: [Phase 50 — Meta-Learning & Learning-to-Learn Architectures](https://github.com/web3guru888/asi-build/discussions/969)

## Overview

The **MetaOptimizer** implements learned optimization algorithms that replace hand-designed optimizers (SGD, Adam) with neural networks trained to produce parameter updates. This includes LSTM-based meta-learners, learned learning rate schedules, and optimization trajectory predictors. The key insight is that the optimization algorithm itself can be meta-learned, capturing inductive biases about the loss landscape structure across tasks.

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                       MetaOptimizer                            │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │               Optimizer Network                          │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────┐   │  │
│  │  │ LSTM         │ │ Transformer  │ │ MLP            │   │  │
│  │  │ Meta-Learner │ │ Meta-Learner │ │ Meta-Learner   │   │  │
│  │  └──────────────┘ └──────────────┘ └────────────────┘   │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │              Update Rule Generator                       │  │
│  │  ┌────────────────┐ ┌──────────────┐ ┌──────────────┐   │  │
│  │  │ Gradient       │ │ Loss         │ │ Parameter    │   │  │
│  │  │ Preprocessor   │ │ Conditioner  │ │ History      │   │  │
│  │  │ (log-scale,    │ │              │ │ Aggregator   │   │  │
│  │  │  clipping)     │ │              │ │              │   │  │
│  │  └────────────────┘ └──────────────┘ └──────────────┘   │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │          Learning Rate Controller                        │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────┐   │  │
│  │  │ Learned      │ │ Task-        │ │ Warm-up &      │   │  │
│  │  │ Schedule     │ │ Conditioned  │ │ Decay Policy   │   │  │
│  │  │ Predictor    │ │ LR Scaling   │ │ Selector       │   │  │
│  │  └──────────────┘ └──────────────┘ └────────────────┘   │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │          Convergence Predictor                           │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────┐   │  │
│  │  │ Loss Curve   │ │ Early Stop   │ │ Budget         │   │  │
│  │  │ Forecaster   │ │ Predictor    │ │ Allocator      │   │  │
│  │  └──────────────┘ └──────────────┘ └────────────────┘   │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### LSTM Meta-Learner

An LSTM produces parameter updates by processing gradient information:

```
Input at step t:  iₜ = (∇_θ Lₜ, Lₜ, θₜ)
LSTM update:      (hₜ, cₜ) = LSTM(iₜ, hₜ₋₁, cₜ₋₁)
Parameter update: Δθₜ = W_out · hₜ
New parameters:   θₜ₊₁ = θₜ + Δθₜ
```

The LSTM is trained via BPTT through the entire optimization trajectory.

### Gradient Preprocessing

Following Andrychowicz et al. (2016), gradients are preprocessed coordinate-wise:

```
For each gradient component g:
  if |g| ≥ e^{-p}:  input = (log(|g|)/p, sign(g))
  else:              input = (-1, e^p · g)
```

This log-scale representation handles the wide dynamic range of gradients.

### Meta-SGD with Learned Schedules

Per-parameter learning rates αᵢ are meta-learned alongside a schedule function:

```
αᵢ(t) = α₀ᵢ · s_ψ(t, features(θ, ∇L, L))
```

where s_ψ is a learned schedule network producing a scalar multiplier.

### Warp-Grad (Task-Conditioned Preconditioning)

Learn a preconditioning transformation conditioned on task identity:

```
Δθ = -P(τ) ∇_θ L_τ(θ)
```

where P(τ) is a positive-definite matrix predicted from task features τ.

### Optimization Trajectory Prediction

A trajectory model predicts future loss values to enable early stopping:

```
L̂_{t+k} = f_predict(L_{t-w:t}, ∇_{t-w:t}, θ_t)
```

## API Reference

```typescript
interface MetaOptimizerConfig {
  /** Meta-optimizer architecture */
  architecture: 'lstm' | 'transformer' | 'mlp' | 'hybrid';
  /** Hidden size of optimizer network */
  hiddenSize: number;
  /** Number of recurrent layers */
  numLayers: number;
  /** Gradient preprocessing method */
  gradientPreprocessing: 'log-scale' | 'normalize' | 'raw';
  /** Unroll length for BPTT */
  unrollLength: number;
  /** Whether to coordinate across parameters */
  coordinateSharing: boolean;
  /** Convergence prediction horizon */
  predictionHorizon: number;
}

interface OptimizationState {
  /** Current optimizer hidden state */
  hiddenState: Float32Array;
  /** Optimization step count */
  step: number;
  /** Loss history */
  lossHistory: number[];
  /** Predicted convergence step */
  predictedConvergence: number;
}

interface MetaOptimizer {
  /** Initialize optimizer network */
  initialize(config: MetaOptimizerConfig): Promise<void>;
  
  /** Meta-train the optimizer across tasks */
  metaTrain(tasks: MetaTask[], metaEpochs: number): Promise<TrainingLog>;
  
  /** Produce a parameter update given current state */
  computeUpdate(params: ParameterMap, gradients: ParameterMap, loss: number): Promise<ParameterUpdate>;
  
  /** Reset optimizer state for a new task */
  resetState(): void;
  
  /** Predict remaining optimization steps */
  predictConvergence(): Promise<ConvergencePrediction>;
  
  /** Get learned learning rate schedule */
  getLearnedSchedule(steps: number): Promise<number[]>;
  
  /** Compare against baseline optimizers */
  benchmark(task: MetaTask, baselines: string[]): Promise<BenchmarkResult>;
}
```

## Configuration Example

```yaml
metaOptimizer:
  architecture: lstm
  hiddenSize: 20
  numLayers: 2
  gradientPreprocessing: log-scale
  unrollLength: 20
  coordinateSharing: true
  predictionHorizon: 50
  training:
    metaLR: 0.001
    metaOptimizer: adam  # Optimizer for the optimizer
    numTasks: 10000
    truncatedBPTT: true
    truncationLength: 20
  convergence:
    enabled: true
    earlyStopPatience: 5
    budgetAllocation: adaptive
  preprocessing:
    logScaleP: 10
    gradClip: 1.0
    momentumDecay: 0.9
  baselines:
    - sgd
    - adam
    - rmsprop
```

## Academic References

1. **Andrychowicz, M., Denil, M., Colmenarejo, S. G., et al.** (2016). *Learning to Learn by Gradient Descent by Gradient Descent*. NeurIPS.
2. **Ravi, S. & Larochelle, H.** (2017). *Optimization as a Model for Few-Shot Learning*. ICLR.
3. **Li, Z., Zhou, F., Chen, F., & Li, H.** (2017). *Meta-SGD: Learning to Learn Quickly for Few-Shot Learning*. arXiv:1707.09835.
4. **Chen, Y., Hoffman, M. W., Colmenarejo, S. G., et al.** (2022). *Learned Optimizers that Scale and Generalize*. ICML.
5. **Flennerhag, S., Rusu, A. A., Pascanu, R., et al.** (2020). *Meta-Learning with Warped Gradient Descent*. ICLR.
6. **Metz, L., Maheswaranathan, N., Freeman, C. D., et al.** (2022). *VeLO: Training Versatile Learned Optimizers by Scaling Up*. arXiv:2211.09760.
7. **Hospedales, T., Antoniou, A., Micaelli, P., & Storkey, A.** (2022). *Meta-Learning in Neural Networks: A Survey*. IEEE TPAMI.

## Related Phases

- **[Phase 50.1 — TaskDistributionSampler](Phase-50-Task-Distribution-Sampler)**: Task generation for meta-training
- **[Phase 50.2 — GradientMetaLearner](Phase-50-Gradient-Meta-Learner)**: MAML/Reptile initialization learning
- **[Phase 50.3 — MetricMetaLearner](Phase-50-Metric-Meta-Learner)**: Embedding-based alternative
- **[Phase 50.5 — MetaLearningOrchestrator](Phase-50-Meta-Learning-Orchestrator)**: Pipeline coordination
- **[Phase 43 — AutoML & NAS](Phase-43-NAS-Controller)**: Architecture search integration
- **[Phase 37 — Swarm Intelligence](Phase-37-Particle-Swarm-Optimizer)**: Population-based optimization
