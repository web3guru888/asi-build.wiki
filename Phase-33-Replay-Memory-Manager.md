# Phase 33.3 — ReplayMemoryManager

> Experience replay with prioritized sampling and generative rehearsal

## Overview

The ReplayMemoryManager maintains experience buffers for continual learning, providing the replay-based arm of the anti-forgetting strategy. By interleaving stored past experiences with new task data during training, it ensures the model continues to see representative samples from all previous tasks. The component supports five replay paradigms: random sampling, prioritized replay, generative pseudo-rehearsal, coreset-based selection, and dark experience replay with logit distillation.

## Architecture

```
┌───────────────────────────────────────────────────────────┐
│                  ReplayMemoryManager                       │
│                                                           │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  │
│  │ Priority       │  │ Generative    │  │ Dark Replay   │  │
│  │ Buffer         │  │ Replay        │  │ Store         │  │
│  │                │  │               │  │               │  │
│  │ • MaxHeap      │  │ • VAE/GAN     │  │ • Input +     │  │
│  │ • TD-error     │  │ • Pseudo-     │  │   Logits      │  │
│  │   priority     │  │   rehearsal   │  │ • KD loss     │  │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘  │
│          │                  │                  │          │
│  ┌───────▼──────────────────▼──────────────────▼───────┐  │
│  │              Unified Sampler                        │  │
│  │  • Strategy router (random/priority/gen/coreset/dark)│  │
│  │  • Mixed batch composer (new + replay)              │  │
│  │  • Task-balanced allocation                         │  │
│  └──────────────────────┬──────────────────────────────┘  │
│                         │                                 │
│  ┌──────────────────────▼──────────────────────────────┐  │
│  │              Coreset Selector                       │  │
│  │  • Herding (class-mean matching)                    │  │
│  │  • K-center (max coverage)                          │  │
│  │  • Gradient matching (loss-representative)          │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

## API Reference

### `ReplayMemoryManager`

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `__init__` | `buffer_size, replay_strategy, task_ratio, generative_model, ...` | `None` | Initialize manager |
| `add` | `experience` | `None` | Add single experience to buffer |
| `add_batch` | `inputs, targets, task_id, logits` | `int` | Add batch of experiences |
| `sample` | `batch_size` | `ReplayBatch` | Sample replay batch |
| `mixed_batch` | `new_inputs, new_targets, task_id` | `ReplayBatch` | Create new + replay mixed batch |
| `update_priorities` | `indices, new_priorities` | `None` | Update experience priorities |
| `select_coreset` | `task_data, k` | `List[Experience]` | Select k representative samples |
| `stats` | — | `BufferStats` | Buffer statistics |

### Data Classes

| Class | Fields | Description |
|-------|--------|-------------|
| `Experience` | `input, target, task_id, logits, priority, age` | Single stored experience |
| `ReplayBatch` | `inputs, targets, task_ids, logits, is_replay` | Mixed batch output |
| `BufferStats` | `total_stored, per_task_counts, memory_bytes, priority_mean, priority_std` | Buffer metrics |

## Configuration

```yaml
replay_memory_manager:
  buffer_size: 5000
  replay_strategy: "prioritized"   # "random" | "prioritized" | "generative" | "coreset" | "dark"
  task_ratio: 0.5                  # Fraction of batch from replay
  coreset_method: "herding"        # "k_center" | "herding" | "gradient_matching"
  dark_alpha: 0.5                  # Distillation weight for dark replay
  eviction_policy: "min_priority"  # How to handle full buffer
```

## Integration Guide

### With ContinualOrchestrator (33.5)
```python
replay = ReplayMemoryManager(buffer_size=5000, replay_strategy="dark")
# During training:
for x, y in train_loader:
    batch = replay.mixed_batch(x, y, task_id)
    loss = compute_loss(model, batch)
    loss.backward()
# After each task:
replay.add_batch(task_data.inputs, task_data.targets, task_id, logits=model(task_data.inputs))
```

### With CurriculumScheduler (33.4)
The scheduler's spaced repetition can trigger additional replay from specific tasks.

## Testing

- Unit tests for each replay strategy (random, prioritized, generative, coreset, dark)
- Integration tests: forgetting reduction on Split-CIFAR10
- Thread-safety tests: concurrent add/sample operations
- Memory tests: buffer stays within size limits under heavy load

## References

- Shin et al. (2017) — *Continual Learning with Deep Generative Replay*
- Buzzega et al. (2020) — *Dark Experience Replay*
- Lopez-Paz & Ranzato (2017) — *Gradient Episodic Memory (GEM)*
- Chaudhry et al. (2019) — *Efficient Lifelong Learning with A-GEM*
- Rebuffi et al. (2017) — *iCaRL: Incremental Classifier and Representation Learning*
- Issue: [#693](https://github.com/web3guru888/asi-build/issues/693)
- Planning: [#690](https://github.com/web3guru888/asi-build/discussions/690)
