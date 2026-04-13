# Phase 48.5: ContinualLearningOrchestrator

## Overview

The ContinualLearningOrchestrator is the capstone of Phase 48, unifying regularization-based (48.1), architecture-based (48.2), replay-based (48.3), and detection-based (48.4) continual learning strategies into a coherent lifelong learning pipeline. It dynamically manages the stability-plasticity tradeoff and selects optimal strategies based on the detected learning scenario.

## Core Concept

The **stability-plasticity dilemma** is the central challenge: too much stability prevents learning new tasks; too much plasticity causes catastrophic forgetting. The orchestrator balances these forces dynamically across the model's lifetime, selecting and combining strategies based on:
- Learning scenario (Task-IL, Domain-IL, Class-IL)
- Available computational resources
- Task similarity and difficulty
- Historical forgetting patterns

## Architecture

```
ContinualLearningOrchestrator
├── StrategySelector
│   ├── ScenarioClassifier
│   ├── StrategyRecommender
│   ├── HybridStrategyComposer
│   ├── ResourceAwareSelector
│   └── AdaptiveStrategySwitcher
├── StabilityPlasticityManager
│   ├── BalanceMonitor
│   ├── PlasticityDecayScheduler
│   ├── StabilityEnforcer
│   ├── AdaptiveRegularization
│   └── CriticalPeriodDetector
├── TaskLifecycleManager
│   ├── TaskInitializer
│   ├── TaskTrainer
│   ├── TaskConsolidator
│   ├── TaskEvaluator
│   └── TaskRetirer
├── EvaluationEngine
│   ├── BackwardTransferMetric
│   ├── ForwardTransferMetric
│   ├── ForgettingMeasure
│   ├── AverageAccuracyTracker
│   ├── LearningCurveAnalyzer
│   └── AccuracyMatrix
├── PipelineCoordinator
│   ├── DataStreamManager
│   ├── BatchComposer
│   ├── LossAggregator
│   ├── GradientProcessor
│   └── CheckpointOrchestrator
└── MonitoringDashboard
    ├── TaskTimelineVisualizer
    ├── ForgettingHeatmap
    ├── StrategyEffectivenessTracker
    ├── ResourceUsageMonitor
    └── ContinualLearningReport
```

## Three Continual Learning Scenarios

Following van de Ven & Tolias (2019):

### Task-Incremental Learning (Task-IL)
- Task identity is **known** at both train and test time
- Easiest scenario — use task-specific output head
- Best strategies: Progressive Nets, PackNet, HAT

### Domain-Incremental Learning (Domain-IL)
- Task identity is **unknown** at test time
- Input distribution changes but output space is the same
- Best strategies: EWC + Replay, SI

### Class-Incremental Learning (Class-IL)
- Task identity is **unknown** at test time
- New classes added over time
- Hardest scenario — requires distinguishing all classes seen so far
- Best strategies: DER++, iCaRL, BiC

## Unified Training Pipeline

```python
class ContinualLearningOrchestrator:
    def __init__(self, config):
        self.consolidator = ElasticWeightConsolidator(config.ewc)
        self.expander = ProgressiveNetworkExpander(config.expansion)
        self.replay_buffer = ExperienceReplayBuffer(config.replay)
        self.task_detector = TaskDetector(config.detection)
        self.accuracy_matrix = []

    def train_task(self, task_id, dataloader):
        # 1. Detect scenario and select strategy
        scenario = self.detect_scenario(dataloader)
        strategy = self.select_strategy(scenario)

        # 2. Initialize task (new column, buffers, etc.)
        self.task_lifecycle.initialize(task_id, strategy)

        # 3. Training loop
        for epoch in range(self.config.epochs):
            for batch in dataloader:
                loss = self._training_step(batch, task_id, strategy)

        # 4. Post-task consolidation
        self._consolidate(task_id, dataloader, strategy)

        # 5. Evaluate all tasks
        results = self.evaluate_all_tasks()
        self.accuracy_matrix.append(results)
        return results

    def _training_step(self, batch, task_id, strategy):
        self.optimizer.zero_grad()

        # Mix with replay data
        if strategy.uses_replay:
            batch = self.replay_buffer.mix_batch(batch, ratio=strategy.replay_ratio)

        # Forward pass
        logits = self.model(batch.x, task_id=task_id if strategy.needs_task_id else None)

        # Task loss
        task_loss = F.cross_entropy(logits, batch.y)

        # Regularization penalty
        reg_loss = 0
        if strategy.uses_regularization:
            reg_loss = self.consolidator.compute_penalty(self.model)

        # Dark replay loss
        dark_loss = 0
        if strategy.uses_dark_replay and hasattr(batch, 'stored_logits'):
            dark_loss = F.mse_loss(logits[batch.is_replay], batch.stored_logits)

        # Total loss
        total_loss = task_loss + strategy.lambda_reg * reg_loss + strategy.alpha * dark_loss
        total_loss.backward()

        # GEM gradient projection
        if strategy.uses_gem:
            self._apply_gem_projection()

        self.optimizer.step()
        return total_loss.item()

    def _consolidate(self, task_id, dataloader, strategy):
        """Post-task consolidation: compute importance, store exemplars, freeze."""
        if strategy.uses_regularization:
            self.consolidator.compute_fisher(dataloader)
            self.consolidator.consolidate_task(task_id)
        if strategy.uses_replay:
            self.replay_buffer.add_task_data(task_id, dataloader)
        if strategy.uses_expansion:
            self.expander.freeze_column(task_id)
        # Store logits for dark replay
        if strategy.uses_dark_replay:
            self._store_dark_knowledge(task_id, dataloader)
```

## Strategy Selection

```python
class StrategySelector:
    def select(self, scenario, resources, task_info):
        strategies = {
            "task_il": self._task_il_strategy,
            "domain_il": self._domain_il_strategy,
            "class_il": self._class_il_strategy,
        }
        base_strategy = strategies[scenario](resources, task_info)

        # Hybrid enhancement based on resources
        if resources.memory > self.thresholds.generous:
            base_strategy = self._add_replay(base_strategy)
        if resources.compute > self.thresholds.generous:
            base_strategy = self._add_regularization(base_strategy)

        return base_strategy

    def _task_il_strategy(self, resources, task_info):
        if task_info.num_tasks < 15 and resources.memory > self.thresholds.medium:
            return ProgressiveNetsStrategy()
        return PackNetStrategy(prune_ratio=0.75)

    def _domain_il_strategy(self, resources, task_info):
        if task_info.task_similarity > 0.8:
            return EWCStrategy(lambda_=5000)
        return HybridStrategy(ewc=True, replay=True, lambda_=2000, replay_ratio=0.3)

    def _class_il_strategy(self, resources, task_info):
        if resources.memory > self.thresholds.generous:
            return DERPlusPlusStrategy(buffer_size=5000, alpha=0.5, beta=0.5)
        return ICaRLStrategy(exemplars_per_class=20)
```

## Continual Learning Metrics

### Accuracy Matrix

The core data structure tracking performance across task pairs:

```
R[i][j] = accuracy on task j after learning tasks 1, ..., i
```

### Derived Metrics

```python
class EvaluationEngine:
    def compute_all_metrics(self, R):
        T = len(R)

        # Average accuracy (after all tasks)
        avg_acc = np.mean(R[-1])

        # Backward Transfer (forgetting)
        bwt = np.mean([R[-1][j] - R[j][j] for j in range(T-1)])

        # Forward Transfer
        baselines = self.random_baselines  # accuracy without training
        fwt = np.mean([R[i-1][i] - baselines[i] for i in range(1, T)])

        # Average Forgetting
        forgetting = np.mean([
            max(R[k][j] for k in range(j, T)) - R[-1][j]
            for j in range(T-1)
        ])

        # Learning Accuracy (intransigence)
        learning_acc = np.mean([R[i][i] for i in range(T)])

        return CLMetrics(
            avg_accuracy=avg_acc,
            backward_transfer=bwt,
            forward_transfer=fwt,
            forgetting=forgetting,
            learning_accuracy=learning_acc,
            accuracy_matrix=R
        )
```

### Interpretation

| Metric | Good Value | Meaning |
|--------|-----------|---------|
| Average Accuracy | High | Overall performance across all tasks |
| BWT | ≥ 0 | Positive backward transfer (past tasks improved) |
| BWT | < 0 | Forgetting (past tasks degraded) |
| FWT | > 0 | Knowledge transfer to new tasks |
| Forgetting | ≈ 0 | No catastrophic forgetting |

## Stability-Plasticity Balance

```python
class StabilityPlasticityManager:
    def __init__(self):
        self.history = []

    def update(self, metrics):
        self.history.append(metrics)

        # Compute balance score
        stability = 1 - metrics.forgetting  # High = stable
        plasticity = metrics.learning_accuracy  # High = plastic

        if stability < self.min_stability:
            self.increase_stability()  # Increase lambda, add replay
        elif plasticity < self.min_plasticity:
            self.increase_plasticity()  # Decrease lambda, reduce constraints

    def increase_stability(self):
        self.consolidator.lambda_reg *= 1.5
        self.replay_buffer.increase_replay_ratio(0.1)

    def increase_plasticity(self):
        self.consolidator.lambda_reg *= 0.7
        self.replay_buffer.decrease_replay_ratio(0.1)
```

## Stream Learning Mode

For continuous data streams without explicit task boundaries:

```python
class StreamLearner:
    def learn_from_stream(self, data_stream):
        for batch in data_stream:
            # Monitor for drift
            detection = self.task_detector.update(batch.features, batch.loss)

            if detection.drift_detected:
                # Task boundary detected — consolidate
                self.orchestrator.consolidate_current_task()
                task_id = self.orchestrator.start_new_task()
                # Adapt strategy based on drift type
                strategy = self.task_detector.recommend_strategy(detection)
                self.orchestrator.set_strategy(strategy)

            # Normal training step
            self.orchestrator.training_step(batch)
```

## Benchmarking

### Standard Benchmarks

| Benchmark | Tasks | Classes/Task | Image Size | Difficulty |
|-----------|-------|-------------|------------|------------|
| Split-MNIST | 5 | 2 | 28×28 | Easy |
| Permuted-MNIST | 10-20 | 10 | 28×28 | Medium |
| Split-CIFAR-10 | 5 | 2 | 32×32 | Medium |
| Split-CIFAR-100 | 10-20 | 5-10 | 32×32 | Hard |
| Split-MiniImageNet | 20 | 5 | 84×84 | Very Hard |
| CORe50 | 8-11 | varies | 128×128 | Real-world |

### Evaluation Protocol

1. Train on tasks sequentially
2. After each task, evaluate on ALL tasks seen so far
3. Record full accuracy matrix R
4. Compute BWT, FWT, forgetting, average accuracy
5. Compare against baselines:
   - **Lower bound**: Naive fine-tuning (no CL strategy)
   - **Upper bound**: Joint training (all data available)

## API Reference

```python
class ContinualLearningOrchestrator:
    def __init__(self, config: CLConfig)
    def register_model(self, model: nn.Module) -> None
    def train_task(self, task_id: str, dataloader: DataLoader) -> TaskResult
    def train_stream(self, data_stream: DataStream) -> StreamResult
    def evaluate_all_tasks(self) -> AccuracyMatrix
    def get_cl_metrics(self) -> CLMetrics
    def select_strategy(self, scenario: str = "auto") -> Strategy
    def set_strategy(self, strategy: Strategy) -> None
    def get_forgetting_report(self) -> ForgettingReport
    def get_stability_plasticity_balance(self) -> SPBalance
    def checkpoint(self) -> CLCheckpoint
    def restore(self, checkpoint: CLCheckpoint) -> None
    def get_task_timeline(self) -> TaskTimeline
    def export_report(self, format: str = "json") -> str
```

## Integration with ASI-Build

- **Phase 47 (Symbolic AI)**: Logical constraints as auxiliary regularization for knowledge retention
- **Phase 46 (Self-Supervised)**: Pre-trained representations as stable feature extractors
- **Phase 45 (Model Compression)**: Compressed models for efficient multi-task storage
- **Phase 44 (Graph Neural Networks)**: Task relationship graphs for transfer prediction
- **Phase 39 (Explainability)**: Understand what the model forgets and why
- **Phase 38 (Federated Learning)**: Federated continual learning across distributed agents

## References

1. De Lange et al. (2021) — *A continual learning survey*
2. van de Ven & Tolias (2019) — *Three scenarios for continual learning*
3. Parisi et al. (2019) — *Continual Lifelong Learning with Neural Networks*
4. Hsu et al. (2018) — *Re-evaluating Continual Learning Scenarios*
5. Farquhar & Gal (2019) — *A Unifying Bayesian View of Continual Learning*
6. Lesort et al. (2020) — *Continual Learning for Robotics*
7. Kirkpatrick et al. (2017) — *EWC*
8. Lopez-Paz & Ranzato (2017) — *GEM*
9. Buzzega et al. (2020) — *Dark Experience Replay*
10. Rusu et al. (2016) — *Progressive Neural Networks*

---
**Phase 48: Continual Learning & Catastrophic Forgetting Prevention** | [Planning Discussion](../../discussions/937) | [Issue #942](../../issues/942)
