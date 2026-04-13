# Phase 48.3: ExperienceReplayBuffer

## Overview

The ExperienceReplayBuffer implements replay-based continual learning methods that combat catastrophic forgetting by maintaining and replaying data from previous tasks. It supports episodic memory replay, generative replay, Gradient Episodic Memory (GEM), and Dark Experience Replay.

## Core Concept

Replay methods approximate **joint training** over all tasks by mixing stored exemplars from past tasks into current task training batches. The key design choices are:
1. **What to store**: Raw samples, generated pseudo-samples, or model logits
2. **How to select**: Random, herding, coreset, or entropy-based
3. **How to use**: Direct replay, gradient constraints, or knowledge distillation

## Architecture

```
ExperienceReplayBuffer
├── EpisodicMemory
│   ├── ReservoirSampler
│   ├── HerdingSelector (iCaRL)
│   ├── KCenterCoresetSelector
│   ├── EntropyBasedSelector
│   └── ClassBalancedMemory
├── GenerativeReplayEngine
│   ├── VAEReplayGenerator
│   ├── GANReplayGenerator
│   ├── ConditionalGenerator
│   ├── GeneratorUpdater
│   └── QualityValidator
├── GradientEpisodicMemory
│   ├── GEMProjector
│   ├── AGEMApproximator
│   ├── ReferenceGradientComputer
│   └── ViolationDetector
├── DarkExperienceReplay
│   ├── LogitStore
│   ├── DarkKnowledgeDistiller
│   ├── AlphaScheduler
│   └── LogitCompressor
├── BufferManager
│   ├── MemoryAllocator
│   ├── EvictionPolicy
│   ├── SamplingStrategy
│   ├── AugmentationPipeline
│   └── BufferStatistics
└── IntegrationLayer
    ├── ReplayScheduler
    ├── BatchMixer
    ├── LossBalancer
    └── ReplayEffectivenessTracker
```

## Episodic Memory Replay

### Reservoir Sampling

Maintains a fixed-size buffer that represents a uniform sample of all data seen so far:

```python
class ReservoirSampler:
    def __init__(self, capacity):
        self.buffer = []
        self.capacity = capacity
        self.seen = 0

    def add(self, sample):
        self.seen += 1
        if len(self.buffer) < self.capacity:
            self.buffer.append(sample)
        else:
            j = random.randint(0, self.seen - 1)
            if j < self.capacity:
                self.buffer[j] = sample
```

**Property**: After seeing N items, each item has exactly K/N probability of being in the buffer (where K = capacity).

### iCaRL Herding

Selects exemplars that best approximate the class mean in feature space:

```python
class HerdingSelector:
    def select(self, features, budget):
        class_mean = features.mean(dim=0)
        selected_indices = []
        running_sum = torch.zeros_like(class_mean)

        for k in range(budget):
            residual = class_mean - (running_sum + features) / (k + 1)
            distances = residual.norm(dim=1)
            # Mask already selected
            distances[selected_indices] = float('inf')
            idx = distances.argmin().item()
            selected_indices.append(idx)
            running_sum += features[idx]

        return selected_indices
```

### K-Center Coreset

Maximizes coverage by selecting samples that minimize the maximum distance to any unselected sample:

```python
class KCenterCoreset:
    def select(self, features, budget):
        selected = [random.randint(0, len(features) - 1)]
        for _ in range(budget - 1):
            # Distance from each point to nearest selected point
            distances = torch.cdist(features, features[selected]).min(dim=1).values
            selected.append(distances.argmax().item())
        return selected
```

## Generative Replay

### Deep Generative Replay (Shin et al., 2017)

Instead of storing real data, train a generative model to produce pseudo-exemplars:

```python
class GenerativeReplayEngine:
    def __init__(self):
        self.generator = VAE(latent_dim=64)
        self.solver = Classifier()

    def train_task(self, task_data):
        for epoch in range(epochs):
            for real_batch in task_data:
                # Generate pseudo-exemplars from previous tasks
                z = torch.randn(batch_size, 64)
                pseudo_x = self.generator.decode(z)
                pseudo_y = self.solver(pseudo_x).argmax(dim=1)

                # Train on mixed real + generated data
                mixed_x = torch.cat([real_batch.x, pseudo_x])
                mixed_y = torch.cat([real_batch.y, pseudo_y])
                self.solver.train_step(mixed_x, mixed_y)

                # Update generator on all data
                self.generator.train_step(mixed_x)
```

### Conditional Generation

Generate class-specific exemplars:

```python
class ConditionalGenerator:
    def generate(self, class_id, num_samples):
        z = torch.randn(num_samples, self.latent_dim)
        c = F.one_hot(torch.tensor([class_id] * num_samples), self.num_classes)
        return self.decoder(torch.cat([z, c], dim=1))
```

## Gradient Episodic Memory (GEM)

### Constraint Formulation

GEM ensures gradients on the current task do not increase loss on episodic memories:

```
min   ||g̃ - g||²
s.t.  <g̃, g_k> ≥ 0   for all k ∈ {1, ..., T-1}
```

where g is the proposed gradient and g_k is the gradient on task k's episodic memory.

### Implementation

```python
class GEMProjector:
    def project(self, current_grad, memory_grads):
        """Solve the QP to project gradient."""
        # Check if any constraints are violated
        violations = [torch.dot(current_grad, mg) < 0 for mg in memory_grads]
        if not any(violations):
            return current_grad  # No projection needed

        # Solve dual QP
        G = torch.stack(memory_grads)
        dotprod = G @ current_grad
        GG = G @ G.T + 1e-5 * torch.eye(len(memory_grads))

        # Dual: max -0.5 v^T GG v + v^T dotprod, s.t. v >= 0
        v = self.solve_qp(GG.numpy(), -dotprod.numpy())
        v = torch.from_numpy(v).float()

        # Projected gradient
        return current_grad - G.T @ v
```

### A-GEM (Averaged GEM)

A-GEM approximates GEM with a single reference gradient (average over random memory subset):

```python
class AGEMProjector:
    def project(self, current_grad, memory_loader):
        # Single reference gradient from random memory subset
        ref_batch = next(iter(memory_loader))
        ref_grad = compute_gradient(self.model, ref_batch)

        # Project if violation
        dot = torch.dot(current_grad, ref_grad)
        if dot < 0:
            return current_grad - (dot / ref_grad.dot(ref_grad)) * ref_grad
        return current_grad
```

A-GEM has O(1) complexity per step regardless of task count, vs O(T) for GEM.

## Dark Experience Replay

### DER and DER++

Dark Experience Replay stores model logits alongside inputs, enabling knowledge distillation:

```python
class DarkExperienceReplay:
    def store(self, inputs, logits, labels):
        """Store input, model's output logits, and true labels."""
        for x, z, y in zip(inputs, logits, labels):
            self.buffer.add(DarkSample(x=x, logits=z.detach(), label=y))

    def compute_loss(self, model, current_batch, alpha=0.5, beta=0.5):
        # Current task CE loss
        current_logits = model(current_batch.x)
        ce_loss = F.cross_entropy(current_logits, current_batch.y)

        # Dark replay: match stored logits
        replay = self.buffer.sample(len(current_batch.x))
        replay_logits = model(replay.x)
        dark_loss = F.mse_loss(replay_logits, replay.logits)

        # DER++: also CE on replay labels
        replay_ce = F.cross_entropy(replay_logits, replay.labels)

        return ce_loss + alpha * dark_loss + beta * replay_ce
```

### Why Dark Replay Works

Logits capture richer information than hard labels:
- Inter-class similarities (softmax temperature)
- Uncertainty over classes
- Decision boundary structure

Matching logits preserves this "dark knowledge" across tasks.

## Buffer Management

### Memory Budget Allocation

```python
class MemoryAllocator:
    def allocate(self, num_tasks, total_budget, strategy="equal"):
        if strategy == "equal":
            return {t: total_budget // num_tasks for t in range(num_tasks)}
        elif strategy == "proportional":
            # More memory for harder tasks
            return {t: int(total_budget * self.difficulty[t] / sum(self.difficulty.values()))
                    for t in range(num_tasks)}
        elif strategy == "recency":
            # More memory for recent tasks
            weights = [0.9 ** (num_tasks - t - 1) for t in range(num_tasks)]
            total = sum(weights)
            return {t: int(total_budget * w / total) for t, w in enumerate(weights)}
```

## API Reference

```python
class ExperienceReplayBuffer:
    def __init__(self, config: ReplayConfig)
    def add_task_data(self, task_id: str, dataloader: DataLoader) -> None
    def select_exemplars(self, method: str = "herding", budget: int = 200) -> ExemplarSet
    def sample_replay_batch(self, batch_size: int) -> ReplayBatch
    def compute_gem_gradient(self, current_grad: Tensor) -> Tensor
    def store_logits(self, inputs: Tensor, logits: Tensor, task_id: str) -> None
    def generate_pseudo_exemplars(self, task_id: str, num: int) -> Tensor
    def get_buffer_stats(self) -> BufferStatistics
    def mix_batch(self, current: Batch, replay_ratio: float = 0.5) -> MixedBatch
    def evict(self, strategy: str = "reservoir") -> EvictionResult
```

## References

1. Lopez-Paz & Ranzato (2017) — *Gradient Episodic Memory*
2. Rebuffi et al. (2017) — *iCaRL*
3. Shin et al. (2017) — *Deep Generative Replay*
4. Buzzega et al. (2020) — *Dark Experience for General Continual Learning*
5. Chaudhry et al. (2019) — *A-GEM*
6. Riemer et al. (2019) — *MER*
7. Vitter (1985) — *Random Sampling with a Reservoir*

---
**Phase 48: Continual Learning & Catastrophic Forgetting Prevention** | [Planning Discussion](../../discussions/937) | [Issue #940](../../issues/940)
