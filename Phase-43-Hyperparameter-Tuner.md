# Phase 43.3 — HyperparameterTuner

## Overview
The HyperparameterTuner implements advanced hyperparameter optimization (HPO) algorithms including Bayesian optimization with Gaussian processes, Hyperband early-stopping, BOHB (Bayesian Optimization + Hyperband), and Tree-Parzen Estimators (TPE). It supports multi-fidelity optimization for efficient resource utilization.

## Architecture

```
┌───────────────────────────────────────────────────────────┐
│                  HyperparameterTuner                      │
├─────────────┬────────────┬─────────────┬──────────────────┤
│  Bayesian   │ Hyperband  │    BOHB     │    TPE Engine    │
│  Optimizer  │  Scheduler │   Engine    │                  │
├─────────────┼────────────┼─────────────┼──────────────────┤
│ GP surrogate│ Successive │ KDE models  │ Tree-Parzen      │
│ Acquisition │ halving    │ BO + bandit │ l(x) and g(x)   │
│ EI/PI/UCB   │ Budget     │ Multi-fid   │ Gamma quantile  │
│ Kernel      │ allocation │ Config      │ Adaptive         │
│ selection   │ Early stop │ sampling    │ bandwidth        │
└─────────────┴────────────┴─────────────┴──────────────────┘
```

## HPO Algorithms

### Bayesian Optimization
**Reference**: Snoek et al. (2012)

Uses a probabilistic surrogate model to guide the search:

1. **Surrogate model** — Gaussian Process (GP) with Matérn 5/2 kernel
2. **Acquisition function** — Expected Improvement (EI), Probability of Improvement (PI), or Upper Confidence Bound (UCB)
3. **Optimization loop**:
   - Fit GP to observed (config, performance) pairs
   - Optimize acquisition function to find next config
   - Evaluate config and update observations
   - Repeat until budget exhausted

**Acquisition Functions**:
- **EI(x)** = E[max(f(x) - f(x⁺), 0)] — balance exploration/exploitation
- **PI(x)** = P(f(x) > f(x⁺)) — probability of beating current best
- **UCB(x)** = μ(x) + κ·σ(x) — optimistic estimate with κ trade-off

### Hyperband
**Reference**: Li et al. (2017)

Adaptive resource allocation via successive halving:

```
Input: R (max resource), η (reduction factor, default 3)
s_max = ⌊log_η(R)⌋
B = (s_max + 1) × R

for s in {s_max, s_max-1, ..., 0}:
    n = ⌈(B/R) × (η^s / (s+1))⌉  # initial configs
    r = R × η^(-s)                  # initial resource
    
    # Successive Halving with (s+1) rounds
    T = sample n random configurations
    for i in {0, 1, ..., s}:
        n_i = ⌊n × η^(-i)⌋
        r_i = r × η^i
        Evaluate each t ∈ T with r_i resources
        T = top 1/η fraction of T by performance
```

### BOHB (Bayesian Optimization + Hyperband)
**Reference**: Falkner et al. (2018)

Combines the strengths of Bayesian optimization and Hyperband:
- Uses Hyperband's resource scheduling and early stopping
- Replaces random sampling with kernel density estimation (KDE)
- Splits observations into "good" (top γ%) and "bad" groups
- Samples new configs to maximize l(x)/g(x) ratio

### TPE (Tree-Parzen Estimators)
**Reference**: Bergstra et al. (2011)

Non-parametric density estimation approach:
- Split observations at γ-quantile of objective values
- Build KDE model l(x) for configs with good performance
- Build KDE model g(x) for configs with poor performance
- Sample candidates to maximize EI ∝ l(x)/g(x)
- Supports tree-structured (conditional) hyperparameters

## Multi-Fidelity Optimization

Multi-fidelity methods evaluate configs at lower fidelities first:

| Fidelity Proxy | Full Evaluation |
|----------------|-----------------|
| Fewer epochs | Full training epochs |
| Subset of data | Full dataset |
| Smaller model | Full-size model |
| Lower resolution | Full resolution |

This enables evaluating 10-100× more configurations within the same budget.

## Hyperparameter Space Types

| Type | Description | Example |
|------|-------------|---------|
| Continuous | Real-valued range | learning_rate ∈ [1e-5, 1e-1] |
| Integer | Integer range | num_layers ∈ [1, 10] |
| Categorical | Set of choices | optimizer ∈ {Adam, SGD, AdamW} |
| Conditional | Depends on parent | momentum (only if optimizer=SGD) |
| Log-scale | Log-uniform sampling | weight_decay ∈ log[1e-6, 1e-2] |

## Academic References
- Snoek et al. (2012) — Practical Bayesian Optimization of ML Algorithms
- Li et al. (2017) — Hyperband: A Novel Bandit-Based Approach to HPO
- Falkner et al. (2018) — BOHB: Robust and Efficient HPO at Scale
- Bergstra et al. (2011) — Algorithms for Hyper-Parameter Optimization
- Bergstra & Bengio (2012) — Random Search for Hyper-Parameter Optimization

## Related
- **Issue**: [#859](https://github.com/web3guru888/asi-build/issues/859)
- **Discussions**: [S&T #866](https://github.com/web3guru888/asi-build/discussions/866) · [Q&A #867](https://github.com/web3guru888/asi-build/discussions/867)
- **Previous**: [Phase 43.2 — NAS Controller](Phase-43-NAS-Controller)
- **Next**: [Phase 43.4 — Pipeline Assembler](Phase-43-Pipeline-Assembler)
