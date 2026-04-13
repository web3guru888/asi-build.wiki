# Phase 43.5 — AutoMLOrchestrator

## Overview

The **AutoMLOrchestrator** is the Phase 43 capstone that unifies search space design (43.1), neural architecture search (43.2), hyperparameter tuning (43.3), and pipeline assembly (43.4) into a comprehensive AutoML framework. It provides meta-learning for warm-starting, multi-fidelity optimization, and transfer learning across tasks, delivering production-ready ML pipelines with minimal human intervention.

## Architecture

```
┌──────────────────────────────────────────────────────┐
│           AutoMLOrchestrator                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐  │
│  │SSp(43.1) │ │NAS(43.2) │ │HPO(43.3) │ │Pip(43.4│  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └───┬────┘  │
│       │             │            │            │       │
│  ┌────┴─────────────┴────────────┴────────────┴──┐   │
│  │          AutoMLPipeline                       │   │
│  │  -meta_learn → search → tune → assemble       │   │
│  └──────────────────┬────────────────────────────┘   │
│  ┌──────────────────┴────────────────────────────┐   │
│  │       MetaLearner                             │   │
│  │  -dataset_meta_features  -portfolio_select    │   │
│  │  -warm_start_configs  -task_similarity        │   │
│  └──────────────────┬────────────────────────────┘   │
│  ┌──────────────────┴────────────────────────────┐   │
│  │       AutoMLReporter                          │   │
│  │  -leaderboard  -learning_curves               │   │
│  │  -feature_importance  -model_card             │   │
│  └───────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────┘
```

## AutoML Pipeline Stages

| Stage | Component | Input | Output |
|-------|----------|-------|--------|
| 1. Meta-Learning | MetaLearner | Dataset | Initial configs + portfolio |
| 2. Data Profiling | PipelineAssembler (43.4) | Raw data | Meta-features + data quality |
| 3. Search Space | SearchSpaceDesigner (43.1) | Task type | Architecture space |
| 4. NAS | NASController (43.2) | Search space | Top architectures |
| 5. HPO | HyperparameterTuner (43.3) | Architecture | Optimal hyperparams |
| 6. Pipeline | PipelineAssembler (43.4) | Components | Complete pipeline |
| 7. Ensemble | EnsembleBuilder | Candidate models | Final ensemble |
| 8. Deployment | AutoMLReporter | Best pipeline | Model card + artifacts |

## Meta-Learning Strategies

| Strategy | Information Used | Method | Reference |
|----------|-----------------|--------|-----------|
| Portfolio | Prior task performances | Submodular selection | Feurer et al. (2015) |
| Warm-Starting | Similar task configurations | Dataset similarity | Vanschoren (2019) |
| Meta-Features | Statistical/info-theoretic features | k-NN/surrogate transfer | Brazdil et al. (2009) |
| Task Embedding | Learned task representations | Neural embedding | Achille et al. (2019) |
| Zero-Shot | Complementary algorithm selection | Performance matrix SVD | Xu et al. (2012) |

## API Summary

```python
class AutoMLOrchestratorProtocol(Protocol):
    async def fit(dataset, target, config) -> AutoMLResult
    async def predict(inputs) -> Predictions
    async def refit(dataset, target, best_config) -> RefitResult
    async def get_leaderboard() -> Leaderboard
    async def export_model(format, config) -> ExportedModel
    async def generate_model_card() -> ModelCard
    async def transfer_learn(source_task, target_dataset) -> TransferResult
    async def get_search_progress() -> SearchProgress
```

## Configuration

```python
@dataclass(frozen=True)
class AutoMLConfig:
    task_type: str = "auto"           # auto | classification | regression | time_series | image | text
    time_budget_s: float = 3600.0     # total search budget
    metric: str = "auto"              # auto-selected based on task
    search_space: SearchSpaceConfig = SearchSpaceConfig()
    nas: NASConfig = NASConfig()
    hpo: HPOConfig = HPOConfig()
    pipeline: PipelineConfig = PipelineConfig()
    meta_learning: bool = True
    warm_start_tasks: int = 25        # similar tasks for warm-starting
    ensemble_selection: bool = True
    max_models: int = 100
    memory_limit_mb: int = 8192
    output_dir: str = "./automl_output"
    model_card: bool = True
```

## Integration Points

- **Phase 43.1 SearchSpaceDesigner** — search space definition
- **Phase 43.2 NASController** — architecture search
- **Phase 43.3 HyperparameterTuner** — hyperparameter optimization
- **Phase 43.4 PipelineAssembler** — pipeline construction
- **Phase 42.5 InfrastructureOrchestrator** — distributed AutoML execution

## References

- Hutter et al. (2019) — *Automated Machine Learning: Methods, Systems, Challenges*
- Feurer et al. (2015) — *Efficient and Robust Automated Machine Learning* (Auto-sklearn)
- Vanschoren (2019) — *Meta-Learning: A Survey*
- He et al. (2021) — *AutoML: A Survey of the State-of-the-Art*
- Elsken et al. (2019) — *Neural Architecture Search: A Survey*

## Related

- Issue: [#861](https://github.com/web3guru888/asi-build/issues/861)
- Show & Tell: [#870](https://github.com/web3guru888/asi-build/discussions/870)
- Q&A: [#871](https://github.com/web3guru888/asi-build/discussions/871)
- Planning: [#856](https://github.com/web3guru888/asi-build/discussions/856)
