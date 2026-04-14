# Phase 50.2 — GradientMetaLearner

> **Issue**: [#971 — Phase 50.2: GradientMetaLearner](https://github.com/web3guru888/asi-build/issues/971)
> **Discussions**: [Show & Tell](https://github.com/web3guru888/asi-build/discussions/977) · [Q&A](https://github.com/web3guru888/asi-build/discussions/978)
> **Phase Planning**: [Phase 50 — Meta-Learning & Learning-to-Learn Architectures](https://github.com/web3guru888/asi-build/discussions/969)

## Overview

The **GradientMetaLearner** implements optimization-based meta-learning algorithms — MAML, FOMAML, Reptile, ANIL, and Meta-SGD — that learn model initializations enabling rapid adaptation to novel tasks with minimal gradient steps. This component captures the core insight that a good initialization is one from which a few gradient updates yield strong performance across the task distribution.

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                    GradientMetaLearner                         │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                  Meta-Parameter Store                     │  │
│  │   θ₀ (initialization)  ·  α (per-param LR)  ·  λ (reg) │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │               Inner-Loop Engine                          │  │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────────────────┐  │  │
│  │  │ MAML      │ │ FOMAML    │ │ Reptile              │  │  │
│  │  │ (2nd-ord) │ │ (1st-ord) │ │ (avg-direction)      │  │  │
│  │  └───────────┘ └───────────┘ └───────────────────────┘  │  │
│  │  ┌───────────┐ ┌───────────────────────────────────┐    │  │
│  │  │ ANIL      │ │ Meta-SGD (learned LR)             │    │  │
│  │  │ (head-only│ │                                   │    │  │
│  │  │  inner)   │ │                                   │    │  │
│  │  └───────────┘ └───────────────────────────────────┘    │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │               Outer-Loop Optimizer                       │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────────┐   │  │
│  │  │ Meta-Grad  │ │ Hessian-   │ │ Gradient           │   │  │
│  │  │ Accumulator│ │ Vector Prod│ │ Clipping           │   │  │
│  │  └────────────┘ └────────────┘ └────────────────────┘   │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼────────────────────────────────┐  │
│  │               Adaptation Monitor                         │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────────┐   │  │
│  │  │ Inner Loss │ │ Convergence│ │ Generalization     │   │  │
│  │  │ Tracker    │ │ Detector   │ │ Gap Estimator      │   │  │
│  │  └────────────┘ └────────────┘ └────────────────────┘   │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### MAML (Model-Agnostic Meta-Learning)

Given a task distribution p(T), MAML optimizes:

```
min_θ  E_{T~p(T)} [ L_T(θ - α ∇_θ L_T(θ)) ]
```

**Inner loop** (task adaptation):
```
θ'_i = θ - α ∇_θ L_{T_i}^{support}(θ)
```

**Outer loop** (meta-update):
```
θ ← θ - β ∇_θ Σᵢ L_{T_i}^{query}(θ'_i)
```

The outer gradient requires second-order derivatives (Hessian-vector products).

### FOMAML (First-Order MAML)

Drops the second-order terms:
```
θ ← θ - β Σᵢ ∇_{θ'_i} L_{T_i}^{query}(θ'_i)
```

### Reptile

Performs SGD toward task-adapted parameters:
```
θ'_i = SGD(L_{T_i}, θ, k steps)
θ ← θ + ε · 1/n Σᵢ (θ'_i - θ)
```

Implicitly optimizes an objective involving both inner-loop performance and inter-task generalization.

### ANIL (Almost No Inner Loop)

Applies inner-loop updates only to the task-specific head:
```
θ = (φ, w)  where φ = feature extractor, w = classification head
w'_i = w - α ∇_w L_{T_i}^{support}(φ, w)
Meta-update on full θ: θ ← θ - β ∇_θ Σᵢ L_{T_i}^{query}(φ, w'_i)
```

### Meta-SGD (Learned Learning Rate)

Learns per-parameter learning rates α alongside initialization:
```
θ'_i = θ - α ⊙ ∇_θ L_{T_i}^{support}(θ)
Meta-update: (θ, α) ← (θ, α) - β ∇_{θ,α} Σᵢ L_{T_i}^{query}(θ'_i)
```

## API Reference

```typescript
interface GradientMetaLearnerConfig {
  /** Meta-learning algorithm */
  algorithm: 'maml' | 'fomaml' | 'reptile' | 'anil' | 'meta-sgd';
  /** Inner-loop learning rate */
  innerLR: number;
  /** Outer-loop learning rate */
  outerLR: number;
  /** Number of inner-loop gradient steps */
  innerSteps: number;
  /** Meta-batch size (tasks per outer step) */
  metaBatchSize: number;
  /** Whether to use learned per-param LR (Meta-SGD) */
  learnedLR: boolean;
  /** Gradient clipping norm */
  gradClipNorm: number;
  /** Use Hessian-vector products for exact 2nd order */
  useHVP: boolean;
}

interface AdaptationResult {
  /** Adapted model parameters */
  adaptedParams: ParameterMap;
  /** Inner-loop loss trajectory */
  innerLosses: number[];
  /** Query set evaluation metrics */
  queryMetrics: EvalMetrics;
  /** Number of gradient steps taken */
  stepsUsed: number;
}

interface GradientMetaLearner {
  /** Initialize with base model architecture */
  initialize(model: NeuralArchitecture): Promise<void>;
  
  /** Perform meta-training over task distribution */
  metaTrain(sampler: TaskDistributionSampler, epochs: number): Promise<TrainingLog>;
  
  /** Adapt to a new task with K examples */
  adapt(supportSet: Example[], steps?: number): Promise<AdaptationResult>;
  
  /** Evaluate adapted model on query set */
  evaluate(querySet: Example[]): Promise<EvalMetrics>;
  
  /** Get current meta-parameters */
  getMetaParams(): ParameterMap;
  
  /** Export adapted model for deployment */
  exportAdapted(taskId: string): Promise<ModelArtifact>;
}
```

## Configuration Example

```yaml
gradientMetaLearner:
  algorithm: maml
  innerLR: 0.01
  outerLR: 0.001
  innerSteps: 5
  metaBatchSize: 4
  learnedLR: false
  gradClipNorm: 10.0
  useHVP: true
  model:
    backbone: resnet12
    headType: cosine_classifier
    featureDim: 512
  optimizer:
    type: adam
    beta1: 0.9
    beta2: 0.999
    weightDecay: 0.0001
  adaptation:
    earlyStop: true
    convergenceThreshold: 0.001
    maxInnerSteps: 10
  checkpointing:
    interval: 1000
    keepBest: 3
```

## Academic References

1. **Finn, C., Abbeel, P., & Levine, S.** (2017). *Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks*. ICML.
2. **Nichol, A., Achiam, J., & Schulman, J.** (2018). *On First-Order Meta-Learning Algorithms*. arXiv:1803.02999.
3. **Raghu, A., Raghu, M., Bengio, S., & Vinyals, O.** (2020). *Rapid Learning or Feature Reuse? Towards Understanding the Effectiveness of MAML*. ICLR.
4. **Li, Z., Zhou, F., Chen, F., & Li, H.** (2017). *Meta-SGD: Learning to Learn Quickly for Few-Shot Learning*. arXiv:1707.09835.
5. **Antoniou, A., Edwards, H., & Storkey, A.** (2019). *How to Train Your MAML*. ICLR.
6. **Finn, C. & Levine, S.** (2018). *Meta-Learning and Universality: Deep Representations and Gradient Descent Can Approximate Any Learning Algorithm*. ICLR.
7. **Fallah, A., Mokhtari, A., & Ozdaglar, A.** (2020). *Convergence of MAML and ANIL*. AISTATS.

## Related Phases

- **[Phase 50.1 — TaskDistributionSampler](Phase-50-Task-Distribution-Sampler)**: Provides episodic training data
- **[Phase 50.3 — MetricMetaLearner](Phase-50-Metric-Meta-Learner)**: Alternative metric-based approach
- **[Phase 50.4 — MetaOptimizer](Phase-50-Meta-Optimizer)**: Learned optimization integration
- **[Phase 50.5 — MetaLearningOrchestrator](Phase-50-Meta-Learning-Orchestrator)**: Pipeline coordination
- **[Phase 27 — Transfer Learning](Phase-27-Domain-Adapter)**: Fine-tuning comparison baseline
- **[Phase 48 — Continual Learning](Phase-48-Elastic-Weight-Consolidator)**: Sequential task adaptation
