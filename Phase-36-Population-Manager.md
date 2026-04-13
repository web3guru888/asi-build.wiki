# Phase 36.4 — PopulationManager

## Overview

The **PopulationManager** handles speciation, niching, diversity maintenance, island model migration, and adaptive population sizing. It provides the ecological structure within which evolutionary search operates, preventing premature convergence and maintaining genetic diversity (Goldberg & Richardson 1987, Mahfoud 1995).

## Architecture

```
┌──────────────────────────────────────────────────┐
│              PopulationManager                     │
│  ┌──────────────────┐  ┌──────────────────────┐   │
│  │ SpeciationEngine  │  │ DiversityMaintainer  │   │
│  │ -Compatibility    │  │ -Crowding distance   │   │
│  │ -Dynamic thresh   │  │ -Fitness sharing     │   │
│  │ -Species lifecycle│  │ -Genotypic diversity │   │
│  └────────┬─────────┘  └──────────┬───────────┘   │
│  ┌────────┴────────────────────────┴────────────┐  │
│  │           IslandModel                         │  │
│  │  -Ring · Star · Random · Fully connected      │  │
│  │  -Migration rate & interval                   │  │
│  └──────────────────┬───────────────────────────┘  │
│  ┌──────────────────┴───────────────────────────┐  │
│  │           PopulationSizer                     │  │
│  │  -Adaptive sizing · Resource-aware scaling    │  │
│  │  -Extinction & reseeding events               │  │
│  └───────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

## Speciation

Speciation groups individuals by structural/genetic similarity, protecting innovation:

| Parameter | Default | Description |
|-----------|---------|-------------|
| compatibility_threshold | 3.0 | Distance cutoff for species membership |
| dynamic_threshold | True | Auto-adjust to target species count |
| target_species_count | 10 | Desired number of species |
| stagnation_limit | 15 | Generations before species extinction |

## Island Model Topologies

| Topology | Connectivity | Diversity | Convergence Speed |
|----------|-------------|-----------|-------------------|
| Ring | 2 neighbors | High | Slow |
| Star | Hub + spokes | Medium | Fast |
| Random | Stochastic | Medium-High | Medium |
| Fully Connected | All-to-all | Low | Very Fast |

## Diversity Metrics

1. **Genotypic diversity** — Mean pairwise Euclidean/Hamming distance in genome space
2. **Phenotypic diversity** — Variance in behavior characterization vectors
3. **Species count** — Number of active species as proxy for niche coverage
4. **Crowding distance** — NSGA-II metric within Pareto fronts

## API Summary

```python
class PopulationManagerProtocol(Protocol):
    async def speciate(population, config) -> list[Species]
    async def migrate(islands, config) -> list[list[Individual]]
    async def maintain_diversity(population, target) -> list[Individual]
    async def adapt_population_size(state, fitness_trend) -> int
```

## Configuration

```python
@dataclass(frozen=True)
class SpeciationConfig:
    compatibility_threshold: float = 3.0
    dynamic_threshold: bool = True
    target_species_count: int = 10
    min_species_size: int = 5
    stagnation_limit: int = 15

@dataclass(frozen=True)
class IslandConfig:
    num_islands: int = 4
    migration_rate: float = 0.1
    migration_interval: int = 10
    topology: str = "ring"
    migrant_selection: str = "best"
```

## Population State (Immutable Snapshots)

```python
@dataclass(frozen=True)
class PopulationState:
    generation: int = 0
    individuals: tuple[Individual, ...] = ()
    species: tuple[Species, ...] = ()
    best_ever: Individual | None = None
    diversity_metric: float = 0.0
```

## Integration Points

- **Phase 36.1 GeneticOperator** — species-aware parent selection
- **Phase 36.3 NeuroevolutionEngine** — NEAT compatibility speciation
- **Phase 36.5 EvolutionaryOrchestrator** — population lifecycle management

## References

- Stanley & Miikkulainen (2002) — *NEAT speciation*
- Deb et al. (2002) — *Crowding distance*
- Goldberg & Richardson (1987) — *Fitness sharing*
- Mahfoud (1995) — *Niching methods survey*
- Eiben & Smith (2015) — *Island models, adaptive parameters*

## Related

- Issue: [#742](https://github.com/web3guru888/asi-build/issues/742)
- Show & Tell: [#750](https://github.com/web3guru888/asi-build/discussions/750)
- Q&A: [#751](https://github.com/web3guru888/asi-build/discussions/751)
- Planning: [#738](https://github.com/web3guru888/asi-build/discussions/738)
