# Phase 37.3 — BeeAlgorithm

## Overview

The `BeeAlgorithm` implements the Artificial Bee Colony (ABC) optimization algorithm inspired by the foraging behavior of honeybee swarms (Karaboga 2005). ABC models three types of bees — employed, onlooker, and scout — that collectively balance exploitation of known food sources with exploration of new regions. ABC is particularly effective for numerical optimization with fewer control parameters than PSO or GA.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    BeeAlgorithm                          │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │              FoodSourcePopulation                   │  │
│  │  N sources, each: position, fitness, trial_counter  │  │
│  └─────────────┬───────────────────┬──────────────────┘  │
│                │                   │                      │
│  ┌─────────────▼───────┐ ┌────────▼───────────────┐     │
│  │  EmployedBeePhase   │ │  OnlookerBeePhase      │     │
│  │  neighborhood search│ │  roulette selection     │     │
│  │  greedy selection   │ │  + neighborhood search  │     │
│  └─────────────────────┘ └────────────────────────┘     │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │  ScoutBeePhase                                    │    │
│  │  abandon exhausted sources, random reinit          │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

## Three-Phase Cycle

### Phase 1 — Employed Bees
Each employed bee modifies its food source:
```
v_ij = x_ij + φ_ij · (x_ij − x_kj)
```
Where k is a random partner, j is a random dimension, φ ∈ [-1, 1]. Greedy selection keeps the better of v and x.

### Phase 2 — Onlooker Bees
Select food sources via roulette wheel proportional to fitness:
```
p_i = fit_i / Σ fit_j
```
Apply the same neighborhood search on selected sources.

### Phase 3 — Scout Bees
If trial_counter > limit for any source, abandon and reinitialize:
```
x_ij = x_min_j + rand() · (x_max_j − x_min_j)
```

### Fitness Conversion
```
fit = 1/(1+f)    if f ≥ 0
fit = 1+|f|      if f < 0
```

## API

| Method | Signature | Description |
|--------|-----------|-------------|
| `initialize_sources` | `(config, objective) → ABCState` | Create initial food sources |
| `employed_bee_phase` | `(state, config, objective) → ABCState` | Employed bee search |
| `calculate_probabilities` | `(state) → ABCState` | Compute selection probabilities |
| `onlooker_bee_phase` | `(state, config, objective) → ABCState` | Onlooker bee search |
| `scout_bee_phase` | `(state, config, objective) → ABCState` | Scout bee reinitialization |
| `neighborhood_search` | `(source, partner, config) → ndarray` | Generate neighbor solution |
| `step` | `(state, config, objective) → ABCState` | Single ABC iteration |
| `optimize` | `(config, objective) → ABCState` | Full optimization loop |

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `colony_size` | int | 100 | Total bees (employed + onlooker) |
| `num_food_sources` | int | 50 | colony_size / 2 |
| `dimensions` | int | — | Search space dimensionality |
| `trial_limit` | int | N·D/2 | Abandonment threshold |
| `max_iterations` | int | 1000 | Termination limit |
| `bounds` | tuple | — | (lower, upper) arrays |

## References

1. Karaboga (2005) — An idea based on honey bee swarm for numerical optimization. Technical Report TR06.
2. Karaboga & Basturk (2007) — ABC algorithm performance. Journal of Global Optimization.
3. Karaboga & Akay (2009) — Comparative study of ABC. Applied Mathematics and Computation.
4. Bonabeau, Dorigo & Theraulaz (1999) — Swarm Intelligence. Oxford University Press.
5. Yang (2010) — Nature-Inspired Metaheuristic Algorithms. Luniver Press.

---
*Issue: #757 | Discussions: #764 (S&T), #765 (Q&A)*
