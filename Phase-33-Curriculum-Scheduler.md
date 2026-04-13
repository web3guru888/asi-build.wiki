# Phase 33.4 — CurriculumScheduler

> Intelligent task sequencing for lifelong learning

## Overview

The CurriculumScheduler optimizes the order and timing of task presentation in continual learning pipelines. Drawing on curriculum learning theory (Bengio et al., 2009), it sequences tasks to maximize forward transfer and minimize catastrophic forgetting. It implements difficulty-based ordering, similarity chaining, transfer-optimal scheduling, spaced repetition for long-term retention, and anti-curriculum detection to avoid harmful task sequences.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                   CurriculumScheduler                     │
│                                                          │
│  ┌──────────────────┐    ┌──────────────────────────┐    │
│  │ Task Analyzer     │    │ Transfer Matrix Tracker   │    │
│  │                  │    │                          │    │
│  │ • Difficulty     │    │ • Forward transfer (FWT) │    │
│  │   estimation     │    │ • Backward transfer (BWT)│    │
│  │ • Task embedding │    │ • Pairwise scores T×T    │    │
│  │ • Domain tagging │    │ • Online updates         │    │
│  └────────┬─────────┘    └────────────┬─────────────┘    │
│           │                           │                  │
│  ┌────────▼───────────────────────────▼───────────────┐  │
│  │              Ordering Engine                       │  │
│  │  • Difficulty ascending                            │  │
│  │  • Similarity chain (greedy nearest neighbor)      │  │
│  │  • Transfer-optimal (greedy max FWT)               │  │
│  │  • Random baseline                                 │  │
│  └────────────────────────┬───────────────────────────┘  │
│                           │                              │
│  ┌────────────────────────▼───────────────────────────┐  │
│  │          Review & Interleave Scheduler              │  │
│  │  • Spaced repetition (Leitner intervals)           │  │
│  │  • Task interleaving within epochs                 │  │
│  │  • Anti-curriculum detection                       │  │
│  │  • Dynamic reordering                              │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

## API Reference

### `CurriculumScheduler`

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `__init__` | `ordering_strategy, spaced_repetition, interleave_ratio, max_negative_bwt` | `None` | Initialize scheduler |
| `schedule` | `task_pool` | `List[ScheduleEntry]` | Generate optimal task ordering |
| `detect_anti_curriculum` | `ordering, transfer` | `List[Tuple[str, str]]` | Find harmful task pairs |
| `update_transfer` | `task_a, task_b, fwt, bwt` | `None` | Update transfer matrix |
| `dynamic_reorder` | `remaining` | `List[ScheduleEntry]` | Re-optimize remaining tasks |
| `interleave_batch` | `current_data, previous_tasks` | `Tensor` | Create interleaved batch |

### Data Classes

| Class | Fields | Description |
|-------|--------|-------------|
| `TaskSpecification` | `task_id, domain, difficulty, embedding, input_shape, num_classes` | Task metadata |
| `ScheduleEntry` | `task_id, epoch_count, review_schedule, priority` | Scheduled task entry |
| `TransferMatrix` | `task_ids, forward_transfer, backward_transfer` | Pairwise transfer data |
| `SchedulerDiagnostics` | `ordering_rationale, anti_curriculum_pairs, estimated_avg_accuracy, transfer_improvement_pct` | Diagnostics |

## Configuration

```yaml
curriculum_scheduler:
  ordering_strategy: "transfer_optimal"   # "difficulty_asc" | "similarity_chain" | "transfer_optimal" | "random"
  spaced_repetition: true
  interleave_ratio: 0.2
  max_negative_bwt: -0.05
  review_intervals: [1, 3, 7, 15, 30]    # Leitner-style intervals in task-steps
```

## Integration Guide

### With ContinualOrchestrator (33.5)
```python
scheduler = CurriculumScheduler(ordering_strategy="transfer_optimal")
schedule = scheduler.schedule(task_pool)
for entry in schedule:
    # Train on scheduled task
    orchestrator.train_task(entry.task_id, loader, epochs=entry.epoch_count)
    # Update transfer after training
    scheduler.update_transfer(prev_task, entry.task_id, fwt, bwt)
```

### With ReplayMemoryManager (33.3)
Spaced repetition can trigger targeted replay: when a review is scheduled, increase replay probability for that task.

## Testing

- Unit tests for each ordering strategy on synthetic task graphs
- Integration tests: transfer-optimal vs. random ordering on Split-CIFAR10
- Anti-curriculum detection accuracy on known harmful task pairs
- Dynamic reordering improvement measurement

## References

- Bengio et al. (2009) — *Curriculum Learning*
- Graves et al. (2017) — *Automated Curriculum Learning*
- Weinshall et al. (2018) — *Curriculum Learning by Transfer Learning*
- Soviany et al. (2022) — *Curriculum Learning: A Survey*
- Issue: [#694](https://github.com/web3guru888/asi-build/issues/694)
- Planning: [#690](https://github.com/web3guru888/asi-build/discussions/690)
