# Phase 48.1: ElasticWeightConsolidator

## Overview

The ElasticWeightConsolidator implements regularization-based continual learning methods that prevent catastrophic forgetting by penalizing changes to parameters important for previously learned tasks. It supports Elastic Weight Consolidation (EWC), Synaptic Intelligence (SI), and Memory Aware Synapses (MAS).

## Core Concept

When a neural network learns Task A, some parameters become critical for that task's performance. If those parameters are modified during Task B training, Task A performance degrades catastrophically. EWC solves this by adding a quadratic penalty that discourages changes to important parameters:

```
L_total(θ) = L_task(θ) + (λ/2) Σ_i F_i · (θ_i - θ*_i)²
```

where:
- `F_i` = diagonal Fisher information for parameter i (importance)
- `θ*_i` = optimal parameter value after previous task
- `λ` = regularization strength

## Architecture

```
ElasticWeightConsolidator
├── FisherInformationComputer
│   ├── DiagonalFisherEstimator
│   ├── KroneckerFisherEstimator (KFAC)
│   ├── EmpiricalFisherCalculator
│   └── OnlineFisherAccumulator
├── ParameterImportanceEstimator
│   ├── EWCImportance (Fisher diagonal)
│   ├── SIImportance (path integral)
│   ├── MASImportance (output sensitivity)
│   └── HybridImportance (ensemble)
├── RegularizationEngine
│   ├── QuadraticPenaltyComputer
│   ├── OnlineConsolidator
│   ├── TaskSpecificRegularizer
│   └── AdaptiveLambdaScheduler
├── ParameterSnapshotManager
│   ├── TaskCheckpointer
│   ├── ImportanceArchive
│   ├── SnapshotCompressor
│   └── MergingStrategy
└── DiagnosticsEngine
    ├── ForgettingMetrics
    ├── PlasticityMetrics
    ├── ImportanceVisualization
    └── StabilityPlasticityTracker
```

## Fisher Information Matrix

### Theoretical Foundation

The Fisher information matrix measures the curvature of the log-likelihood surface:

```
F = E_x~p(x|θ) [∇_θ log p(x|θ) · ∇_θ log p(x|θ)ᵀ]
```

For classification with softmax output, the diagonal Fisher for parameter θ_i is:

```
F_ii = E[(∂ log p(y|x,θ) / ∂θ_i)²]
```

### Diagonal Approximation

```python
def compute_diagonal_fisher(model, dataloader, num_samples=200):
    fisher = {n: torch.zeros_like(p) for n, p in model.named_parameters()}
    model.eval()
    for i, (x, _) in enumerate(dataloader):
        if i >= num_samples:
            break
        model.zero_grad()
        output = model(x)
        # Sample from model's own distribution (true Fisher)
        label = Categorical(logits=output).sample()
        loss = F.cross_entropy(output, label)
        loss.backward()
        for n, p in model.named_parameters():
            fisher[n] += p.grad.data.pow(2) / num_samples
    return fisher
```

### Empirical vs True Fisher

- **True Fisher**: Samples labels from the model's predictive distribution
- **Empirical Fisher**: Uses actual labels from the dataset
- The empirical Fisher is technically not the Fisher information matrix but is widely used as a practical approximation

### KFAC Approximation

Kronecker-Factored Approximate Curvature provides a block-diagonal approximation:

```
F_layer ≈ A ⊗ G
```

where A = E[a·aᵀ] (input activations) and G = E[g·gᵀ] (output gradients). This captures parameter correlations within each layer.

## Synaptic Intelligence (SI)

SI estimates parameter importance online during training, without requiring a separate computation pass:

```python
class SynapticIntelligence:
    def __init__(self):
        self.omega = {}      # Running importance accumulator
        self.prev_params = {}  # Parameters at task start

    def before_task(self, model):
        self.prev_params = {n: p.clone() for n, p in model.named_parameters()}
        self.running_omega = {n: torch.zeros_like(p) for n, p in model.named_parameters()}

    def after_backward(self, model):
        for n, p in model.named_parameters():
            if p.grad is not None:
                # ω += -gradient × parameter_change
                self.running_omega[n] += (-p.grad * (p.data - self.prev_params[n])).data

    def after_task(self, model, xi=0.1):
        for n, p in model.named_parameters():
            delta = (p.data - self.prev_params[n]).pow(2) + xi
            importance = self.running_omega[n] / delta
            self.omega[n] = self.omega.get(n, torch.zeros_like(p)) + F.relu(importance)
```

## Memory Aware Synapses (MAS)

MAS measures importance based on how sensitive the model's output is to each parameter:

```python
class MAS:
    def compute_importance(self, model, dataloader, num_samples=200):
        importance = {n: torch.zeros_like(p) for n, p in model.named_parameters()}
        for i, (x, _) in enumerate(dataloader):
            if i >= num_samples:
                break
            model.zero_grad()
            output = model(x)
            # L2 norm of output (no labels needed!)
            loss = output.norm(2, dim=1).mean()
            loss.backward()
            for n, p in model.named_parameters():
                importance[n] += p.grad.data.abs() / num_samples
        return importance
```

Key advantage: MAS does not require labeled data — only forward passes through the model.

## Online EWC

Standard EWC stores separate Fisher matrices per task (O(T) memory). Online EWC maintains a running average:

```python
class OnlineEWC:
    def consolidate(self, new_fisher, gamma=0.95):
        for n in self.running_fisher:
            self.running_fisher[n] = gamma * self.running_fisher[n] + new_fisher[n]
            self.running_params[n] = gamma * self.running_params[n] + (1-gamma) * self.current_params[n]
```

This keeps memory constant regardless of task count while maintaining a weighted summary of all past importance.

## API Reference

```python
class ElasticWeightConsolidator:
    def __init__(self, config: EWCConfig)
    def register_model(self, model: nn.Module) -> None
    def compute_fisher(self, dataloader: DataLoader, method: str = "diagonal") -> FisherInfo
    def consolidate_task(self, task_id: str) -> ConsolidationResult
    def compute_penalty(self, model: nn.Module) -> torch.Tensor
    def get_importance_map(self, task_id: str = None) -> Dict[str, Tensor]
    def get_forgetting_metrics(self, eval_results: Dict) -> ForgettingReport
    def merge_importances(self, strategy: str = "online") -> MergedImportance
    def export_state(self) -> ConsolidatorState
```

## Configuration

```python
@dataclass
class EWCConfig:
    method: str = "ewc"            # "ewc", "online_ewc", "si", "mas", "hybrid"
    lambda_reg: float = 5000.0     # Regularization strength
    fisher_samples: int = 200      # Samples for Fisher computation
    fisher_method: str = "diagonal"  # "diagonal", "kfac", "empirical"
    online_gamma: float = 0.95     # Decay for online EWC
    si_xi: float = 0.1             # Damping for SI
    adaptive_lambda: bool = True   # Auto-tune lambda
    max_stored_tasks: int = -1     # -1 for unlimited
```

## References

1. Kirkpatrick et al. (2017) — *Overcoming catastrophic forgetting in neural networks*
2. Zenke et al. (2017) — *Continual Learning through Synaptic Intelligence*
3. Aljundi et al. (2018) — *Memory Aware Synapses*
4. Schwarz et al. (2018) — *Progress & Compress* (Online EWC)
5. Martens (2020) — *New Insights and Perspectives on the Natural Gradient Method*

---
**Phase 48: Continual Learning & Catastrophic Forgetting Prevention** | [Planning Discussion](../../discussions/937) | [Issue #938](../../issues/938)
