# Phase 43.4 — PipelineAssembler

## Overview

The **PipelineAssembler** automates the construction of end-to-end machine learning pipelines in ASI-Build, including data preprocessing, feature engineering, model selection, and ensemble creation. Inspired by Auto-sklearn (Feurer et al. 2015) and AutoGluon (Erickson et al. 2020), it searches over the combined space of data transforms, algorithms, and hyperparameters to find optimal pipelines.

## Architecture

```
┌──────────────────────────────────────────────┐
│          PipelineAssembler                   │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ Preprocessor  │  │ FeatureEngineer │       │
│  │ -imputation   │  │ -encoding       │       │
│  │ -scaling      │  │ -selection      │       │
│  │ -outlier      │  │ -generation     │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       ModelSelector                │      │
│  │  -algorithm_zoo  -meta_features    │      │
│  │  -performance_predictor            │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     EnsembleBuilder                │      │
│  │  -stacking  -blending  -voting     │      │
│  │  -caruana_selection                │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Pipeline Components

| Stage | Options | Description |
|-------|---------|-----------|
| Imputation | Mean, median, KNN, iterative, MICE | Handle missing values |
| Scaling | Standard, MinMax, RobustScaler, PowerTransform | Feature normalization |
| Encoding | OneHot, Target, Ordinal, WOE, Binary | Categorical encoding |
| Feature Selection | Mutual info, L1, Boruta, RFE, MRMR | Reduce dimensionality |
| Feature Generation | Polynomial, interaction, aggregation | Create new features |
| Model | Linear, tree, SVM, neural, ensemble | Algorithm selection |
| Post-processing | Calibration, threshold tuning | Prediction refinement |

## Ensemble Methods

| Method | Approach | Diversity | Reference |
|--------|---------|-----------|-----------|
| Stacking | Meta-learner on base predictions | High | Wolpert (1992) |
| Blending | Holdout-based stacking | Moderate | — |
| Voting | Majority/weighted average | Low | — |
| Caruana Selection | Greedy forward selection with replacement | High | Caruana et al. (2004) |
| Snapshot Ensemble | Multiple checkpoints from single training | Moderate | Huang et al. (2017) |

## API Summary

```python
class PipelineAssemblerProtocol(Protocol):
    async def build_pipeline(dataset, target, config) -> Pipeline
    async def search_pipelines(dataset, target, config) -> list[RankedPipeline]
    async def select_model(meta_features, config) -> ModelConfig
    async def build_ensemble(base_models, val_data, config) -> Ensemble
    async def evaluate_pipeline(pipeline, dataset, config) -> PipelineMetrics
    async def export_pipeline(pipeline, format) -> ExportedPipeline
```

## Configuration

```python
@dataclass(frozen=True)
class PipelineConfig:
    task_type: str = "auto"           # auto | classification | regression | time_series
    time_budget_s: float = 3600.0
    metric: str = "auto"              # auto | accuracy | f1 | rmse | auc
    preprocessing: list[str] = ("imputation", "scaling", "encoding")
    feature_engineering: bool = True
    model_zoo: list[str] = ("linear", "tree", "svm", "neural", "ensemble")
    ensemble_method: str = "caruana"   # caruana | stacking | blending | voting | none
    ensemble_size: int = 50           # max ensemble members
    cv_folds: int = 5
    holdout_fraction: float = 0.2
    meta_learning: bool = True        # use meta-features for warm-starting
```

## Integration Points

- **Phase 43.1 SearchSpaceDesigner** — architecture in pipeline context
- **Phase 43.3 HyperparameterTuner** — hyperparameter optimization
- **Phase 43.5 AutoMLOrchestrator** — pipeline in AutoML framework

## References

- Feurer et al. (2015) — *Efficient and Robust Automated Machine Learning* (Auto-sklearn)
- Erickson et al. (2020) — *AutoGluon-Tabular: Robust and Accurate AutoML for Structured Data*
- Caruana et al. (2004) — *Ensemble Selection from Libraries of Models*
- Olson et al. (2016) — *TPOT: A Tree-Based Pipeline Optimization Tool*
- Hutter et al. (2019) — *Automated Machine Learning: Methods, Systems, Challenges* (textbook)

## Related

- Issue: [#860](https://github.com/web3guru888/asi-build/issues/860)
- Show & Tell: [#868](https://github.com/web3guru888/asi-build/discussions/868)
- Q&A: [#869](https://github.com/web3guru888/asi-build/discussions/869)
- Planning: [#856](https://github.com/web3guru888/asi-build/discussions/856)
