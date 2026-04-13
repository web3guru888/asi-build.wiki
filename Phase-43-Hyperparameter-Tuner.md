# Phase 43.3 — HyperparameterTuner

## Overview

The **HyperparameterTuner** implements state-of-the-art hyperparameter optimization (HPO) algorithms for ASI-Build's AutoML pipeline. It provides Bayesian optimization with Gaussian processes, Tree-structured Parzen Estimators (TPE, Bergstra et al. 2011), Hyperband for adaptive resource allocation (Li et al. 2017), and BOHB for combining the best of Bayesian optimization and bandit methods (Falkner et al. 2018).

## Architecture

```
┌──────────────────────────────────────────────┐
│        HyperparameterTuner                   │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ BayesianOpt   │  │ TPEOptimizer    │       │
│  │ -gp_surrogate │  │ -kde_model      │       │
│  │ -acquisition  │  │ -good_bad_split │       │
│  │ -ei/ucb/pi    │  │ -tree_parzen    │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       HyperbandScheduler           │      │
│  │  -successive_halving  -brackets    │      │
│  │  -adaptive_resource  -early_stop   │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     BOHBOptimizer                  │      │
│  │  -bayesian_model  -hyperband_sched │      │
│  │  -kernel_density  -budget_alloc    │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## HPO Methods

| Method | Surrogate | Resource Efficiency | Parallelism | Reference |
|--------|----------|-------------------|-------------|-----------|
| Grid Search | None | Very low | Embarrassingly parallel | — |
| Random Search | None | Moderate | Embarrassingly parallel | Bergstra & Bengio (2012) |
| Bayesian (GP) | Gaussian Process | High | Sequential/batch | Snoek et al. (2012) |
| TPE | Tree-structured Parzen | High | Sequential/batch | Bergstra et al. (2011) |
| Hyperband | None (early stopping) | Very high | Within brackets | Li et al. (2017) |
| BOHB | KDE (TPE-like) | Highest | Across brackets | Falkner et al. (2018) |
| Population-Based Training | Evolutionary | High | Parallel | Jaderberg et al. (2017) |

## Acquisition Functions

| Function | Formula | Exploration-Exploitation |
|----------|---------|------------------------|
| Expected Improvement (EI) | E[max(f(x) - f*, 0)] | Balanced |
| Upper Confidence Bound (UCB) | μ(x) + κ·σ(x) | κ-controlled |
| Probability of Improvement (PI) | P(f(x) > f*) | Exploitation-heavy |
| Thompson Sampling | Sample from posterior | Naturally balanced |
| Knowledge Gradient | Value of information | Optimal (1-step) |

## API Summary

```python
class HyperparameterTunerProtocol(Protocol):
    async def optimize(objective_fn, search_space, config) -> HPOResult
    async def suggest(config) -> HyperparameterConfig
    async def report(trial_id, metrics) -> None
    async def get_best() -> BestTrial
    async def get_importance() -> HyperparameterImportance
    async def warm_start(previous_trials) -> None
    async def visualize_landscape(params, config) -> LandscapeVisualization
```

## Configuration

```python
@dataclass(frozen=True)
class HPOConfig:
    method: str = "bohb"              # random | bayesian | tpe | hyperband | bohb | pbt
    max_trials: int = 100
    max_resource: int = 100           # max epochs per trial
    min_resource: int = 1             # min epochs (Hyperband)
    reduction_factor: int = 3         # Hyperband η
    acquisition: str = "ei"           # ei | ucb | pi | thompson
    ucb_kappa: float = 2.576          # UCB exploration parameter
    num_initial_random: int = 10      # random trials before model
    parallel_trials: int = 1
    seed: int = 42
    warm_start_trials: list = ()
    pruning_enabled: bool = True
```

## Integration Points

- **Phase 43.2 NASController** — architecture + hyperparameter joint optimization
- **Phase 43.4 PipelineAssembler** — hyperparameters for pipeline components
- **Phase 43.5 AutoMLOrchestrator** — HPO in end-to-end AutoML

## References

- Bergstra et al. (2011) — *Algorithms for Hyper-Parameter Optimization* (TPE)
- Li et al. (2017) — *Hyperband: A Novel Bandit-Based Approach to Hyperparameter Optimization*
- Falkner et al. (2018) — *BOHB: Robust and Efficient Hyperparameter Optimization at Scale*
- Snoek et al. (2012) — *Practical Bayesian Optimization of Machine Learning Algorithms*
- Feurer & Hutter (2019) — *Hyperparameter Optimization* (AutoML book chapter)

## Related

- Issue: [#859](https://github.com/web3guru888/asi-build/issues/859)
- Show & Tell: [#866](https://github.com/web3guru888/asi-build/discussions/866)
- Q&A: [#867](https://github.com/web3guru888/asi-build/discussions/867)
- Planning: [#856](https://github.com/web3guru888/asi-build/discussions/856)
