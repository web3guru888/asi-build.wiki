# Phase 37.2 — AntColonyOptimizer

## Overview

The **AntColonyOptimizer** implements Ant Colony Optimization (ACO) following Dorigo et al. (1996), including Ant System (AS), Max-Min Ant System (MMAS), and Ant Colony System (ACS). Models pheromone-based stigmergic communication for combinatorial optimization.

## Architecture

```
┌──────────────────────────────────────────────┐
│           AntColonyOptimizer                 │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ PheromoneMatrix  │  │ AntAgent         │   │
│  │ -deposit()       │  │ -construct_path()│   │
│  │ -evaporate()     │  │ -evaluate()      │   │
│  │ -get_trails()    │  │ -local_search()  │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│           │                     │              │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     TransitionRule                  │      │
│  │  -AS: p_ij ∝ τ^α · η^β             │      │
│  │  -ACS: exploitation + exploration   │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     PheromoneUpdate                 │      │
│  │  -Global  -Elitist  -RankBased     │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## ACO Variants

| Variant | Pheromone Update | Selection Rule | Best For |
|---------|-----------------|----------------|----------|
| Ant System (AS) | All ants deposit | Proportional | Exploration |
| MMAS | Best ant only, bounded | Proportional | Exploitation |
| ACS | Global + local update | Pseudorandom | Balanced |

## API Reference

| Method | Parameters | Returns |
|--------|-----------|---------|
| `optimize(graph, n_ants, n_iterations)` | Graph, int, int | Solution |
| `construct_solution(ant)` | Ant | Path |
| `update_pheromones(solutions)` | List[Solution] | None |
| `evaporate(rho)` | float | None |

## References

- Dorigo et al., "Ant System: Optimization by a Colony of Cooperating Agents" (IEEE SMC 1996)
- Dorigo & Gambardella, "Ant Colony System" (IEEE TEC 1997)
- Stützle & Hoos, "MAX-MIN Ant System" (Future Generation CS 2000)
