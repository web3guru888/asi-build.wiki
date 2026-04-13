# Phase 37.2 — AntColonyOptimizer

## Overview

The `AntColonyOptimizer` implements Ant Colony Optimization (ACO) — a metaheuristic inspired by the foraging behavior of real ants that deposit pheromone trails to communicate promising paths (Dorigo & Gambardella 1997). This module supports three major ACO variants: Ant System (AS), Ant Colony System (ACS), and MAX-MIN Ant System (MMAS), enabling combinatorial optimization on graphs, routing, and scheduling problems.

ACO excels at discrete/combinatorial problems where PSO and ABC operate on continuous spaces, making it a complementary solver in the Phase 37 swarm intelligence suite.

## Architecture

```
┌───────────────────────────────────────────────────┐
│              AntColonyOptimizer                    │
│                                                   │
│  ┌────────────────┐  ┌──────────────────────┐     │
│  │  Ant            │  │  PheromoneMatrix     │     │
│  │  tour, visited  │  │  τ[i][j], ρ, bounds │     │
│  │  tour_cost      │  │  evaporation/deposit │     │
│  └───────┬────────┘  └──────────┬───────────┘     │
│          │                      │                  │
│  ┌───────▼──────────────────────▼──────────────┐   │
│  │         TransitionRule                       │   │
│  │  p(i→j) = [τ_ij]^α · [η_ij]^β / Σ          │   │
│  │  ACS: q₀ exploitation vs exploration          │   │
│  │  MMAS: τ_min ≤ τ ≤ τ_max clamping            │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

## ACO Variants

### Ant System (AS)
- All ants deposit pheromone proportional to tour quality
- Global evaporation: `τ_ij ← (1−ρ)·τ_ij`
- Simple, good baseline for small instances

### Ant Colony System (ACS)
- Pseudo-random proportional rule with q₀ exploitation threshold
- Local pheromone update: `τ_ij ← (1−ξ)·τ_ij + ξ·τ₀`
- Only global-best ant deposits globally
- Best for medium-large instances

### MAX-MIN Ant System (MMAS)
- Only iteration-best or global-best deposits
- Pheromone bounds: `τ_min ≤ τ_ij ≤ τ_max`
- Pheromone reinitialization on stagnation
- Best for large instances, prevents premature convergence

## API

| Method | Signature | Description |
|--------|-----------|-------------|
| `initialize_pheromones` | `(config) → PheromoneState` | Create initial pheromone matrix |
| `construct_solution` | `(ant, pheromone, heuristic, config) → Ant` | Build complete tour |
| `select_next_node` | `(ant, pheromone, heuristic, config) → int` | Probabilistic node selection |
| `update_pheromones` | `(ants, state, config) → PheromoneState` | Global pheromone update |
| `local_pheromone_update` | `(edge, state, config) → PheromoneState` | ACS local trail decay |
| `clamp_pheromones` | `(state, config) → PheromoneState` | MMAS bounds enforcement |
| `optimize` | `(distance_matrix, config) → ACOResult` | Full ACO optimization |

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `num_ants` | int | 50 | Colony size |
| `alpha` | float | 1.0 | Pheromone importance |
| `beta` | float | 5.0 | Heuristic importance |
| `evaporation_rate` | float | 0.1 | ρ decay factor |
| `q0` | float | 0.9 | ACS exploitation probability |
| `variant` | str | "ACS" | "AS", "ACS", or "MMAS" |
| `tau_min/tau_max` | float | Auto | MMAS pheromone bounds |

## References

1. Dorigo & Gambardella (1997) — Ant colony system. IEEE TEC.
2. Dorigo, Birattari & Stützle (2006) — ACO: artificial ants as CI technique. IEEE CIM.
3. Stützle & Hoos (2000) — MAX-MIN Ant System. Future Generation Computer Systems.
4. Bonabeau, Dorigo & Theraulaz (1999) — Swarm Intelligence. Oxford University Press.
5. Engelbrecht (2005) — Fundamentals of Computational Swarm Intelligence. Wiley.

---
*Issue: #756 | Discussions: #762 (S&T), #763 (Q&A)*
