# Phase 37.3 — BeeAlgorithm

## Overview

The **BeeAlgorithm** implements the Artificial Bee Colony (ABC) algorithm (Karaboga 2005), simulating the foraging behavior of honey bee swarms with employed bees, onlooker bees, and scout bees for continuous and combinatorial optimization.

## Architecture

```
┌──────────────────────────────────────────────┐
│              BeeAlgorithm                    │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ EmployedBee      │  │ OnlookerBee     │   │
│  │ -exploit_source()│  │ -select_source()│   │
│  │ -neighbor_search │  │ -probability()  │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│           │                     │              │
│  ┌────────┴─────────────────────┴──────┐      │
│  │          ScoutBee                   │      │
│  │  -abandon_threshold                 │      │
│  │  -random_initialization             │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     FitnessEvaluator               │      │
│  │  -fitness_function                  │      │
│  │  -selection_probability             │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Bee Roles

| Role | Count | Behavior | Purpose |
|------|-------|----------|---------|
| Employed | N/2 | Exploit food sources | Local search exploitation |
| Onlooker | N/2 | Select by fitness probability | Guided exploitation |
| Scout | Dynamic | Replace exhausted sources | Exploration/diversity |

## API Reference

| Method | Parameters | Returns |
|--------|-----------|---------|
| `optimize(objective, bounds, colony_size)` | Callable, Bounds, int | Result |
| `employed_phase()` | — | List[Solution] |
| `onlooker_phase(probabilities)` | np.ndarray | List[Solution] |
| `scout_phase(abandon_limit)` | int | List[Solution] |

## References

- Karaboga, "An Idea Based on Honey Bee Swarm for Numerical Optimization" (2005)
- Karaboga & Basturk, "A Powerful and Efficient Algorithm: ABC" (J Global Optimization 2007)
- Karaboga & Akay, "A Comparative Study of ABC" (Applied Math & Computation 2009)
