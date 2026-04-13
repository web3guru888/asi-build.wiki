# Phase 37.5 — SwarmIntelligenceOrchestrator

## Overview

The `SwarmIntelligenceOrchestrator` provides a unified orchestration layer that coordinates PSO (37.1), ACO (37.2), and ABC (37.3) solvers with topology management (37.4). It implements three hybrid strategies — island model, cascade, and ensemble — with convergence monitoring, population diversity tracking, and integration with Phase 36's EvolutionaryOrchestrator for combined evolutionary-swarm optimization.

## Architecture

```
┌────────────────────────────────────────────────────────────────┐
│              SwarmIntelligenceOrchestrator                      │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  PipelineManager                                          │  │
│  │  configure(solvers, strategy, budget) → ExecutionPlan     │  │
│  └──────────┬───────────────────────────────────────────────┘  │
│             │                                                  │
│  ┌──────────▼──────────────────────────────────────────────┐   │
│  │  SolverPool                                              │   │
│  │  ┌─────┐  ┌─────┐  ┌─────┐  ┌──────────────────┐       │   │
│  │  │ PSO │  │ ACO │  │ ABC │  │ Phase 36 GA/NEAT │       │   │
│  │  └──┬──┘  └──┬──┘  └──┬──┘  └────────┬─────────┘       │   │
│  └─────┼────────┼────────┼───────────────┼─────────────────┘   │
│        └────────┴────────┴───────────────┘                     │
│                          │                                     │
│  ┌───────────────────────▼──────────────────────────────────┐  │
│  │  ConvergenceMonitor                                       │  │
│  │  moving_average · stagnation_detect · diversity_index     │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  HybridOptimizer                                          │  │
│  │  island_model | cascade | ensemble                        │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

## Hybrid Strategies

### Island Model
Parallel solver instances exchange best solutions via migration:
- Each solver runs as an independent "island"
- Every `migration_interval` iterations, top-k solutions migrate to neighbor islands
- Ring migration topology prevents premature convergence across islands
- Best for parallel compute environments

### Cascade
Sequential solver pipeline leveraging complementary strengths:
- PSO → global continuous exploration (50% budget)
- ACO → combinatorial refinement (30% budget)
- ABC → local fine-tuning (20% budget)
- Each stage seeds next with its best solution

### Ensemble
Independent solver runs with majority vote:
- All solvers run full budget independently
- Final solution: best across all solver outputs
- Simplest strategy, no inter-solver communication
- Good when problem characteristics are unknown

## Convergence Monitoring

```
diversity = (1/N) · Σ ||x_i − x_mean|| / ||bounds_diagonal||

moving_avg(t) = mean(fitness[t-W:t])

stagnation = iterations_since_last_improvement > patience
converged = stagnation AND diversity < threshold
```

## API

| Method | Signature | Description |
|--------|-----------|-------------|
| `configure_pipeline` | `(config) → None` | Set up solver pool and strategy |
| `register_solver` | `(name, solver) → None` | Add solver to pool |
| `run_island_model` | `(config, objective) → Result` | Parallel islands + migration |
| `run_cascade` | `(config, objective) → Result` | Sequential solver pipeline |
| `run_ensemble` | `(config, objective) → Result` | Independent runs + vote |
| `migrate_solutions` | `(src, dst, count) → None` | Transfer top-k solutions |
| `monitor_convergence` | `(state, fitness) → ConvState` | Update convergence stats |
| `compute_diversity` | `(population) → float` | Population spread metric |
| `optimize` | `(objective, config) → Result` | Run selected strategy |

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `solvers` | tuple[str] | ("pso","aco","abc") | Active solvers |
| `strategy` | str | "island" | "island", "cascade", "ensemble" |
| `migration_interval` | int | 25 | Island migration frequency |
| `migration_rate` | float | 0.1 | Fraction of population migrated |
| `convergence_window` | int | 50 | Moving average window |
| `stagnation_patience` | int | 100 | Early stopping patience |
| `diversity_threshold` | float | 0.01 | Minimum diversity |
| `max_total_evaluations` | int | 100000 | Global budget |

## Phase 36 Integration

- GA population seeds PSO initial swarm positions
- NEAT topologies encode ACO heuristic matrices
- Evolutionary selection pressure combined with swarm exploration

## References

1. Kennedy & Eberhart (1995) — Particle swarm optimization. IEEE ICNN.
2. Dorigo & Gambardella (1997) — Ant colony system. IEEE TEC.
3. Karaboga (2005) — Artificial bee colony algorithm. TR06.
4. Bonabeau, Dorigo & Theraulaz (1999) — Swarm Intelligence. Oxford.
5. Yang (2010) — Nature-Inspired Metaheuristic Algorithms. Luniver Press.
6. Engelbrecht (2005) — Fundamentals of Computational Swarm Intelligence. Wiley.

---
*Issue: #759 | Discussions: #768 (S&T), #769 (Q&A)*
