# Phase 36.1 — GeneticOperator

## Overview

The **GeneticOperator** module implements the core evolutionary computation operators that drive population-based search in ASI-Build. It provides selection, crossover, mutation, and elitism strategies following the canonical genetic algorithm framework (Holland 1975, Goldberg 1989).

## Architecture

```
┌─────────────────────────────────────────┐
│            GeneticOperator               │
│  ┌───────────┐  ┌────────────┐          │
│  │ Selector   │  │ Crossover  │          │
│  │ -Tournament│  │ -Uniform   │          │
│  │ -Roulette  │  │ -SinglePt  │          │
│  │ -Rank      │  │ -BLX-α     │          │
│  └─────┬─────┘  └─────┬──────┘          │
│        │               │                 │
│  ┌─────┴───────────────┴──────┐          │
│  │       Mutator              │          │
│  │  -Gaussian  -Polynomial    │          │
│  │  -Adaptive  -BitFlip       │          │
│  └────────────┬───────────────┘          │
│  ┌────────────┴───────────────┐          │
│  │     ElitismStrategy        │          │
│  │  -TopK  -Stochastic        │          │
│  └────────────────────────────┘          │
└─────────────────────────────────────────┘
```

## Selection Operators

| Method | Time Complexity | Selection Pressure | Best For |
|--------|----------------|-------------------|----------|
| Tournament (k=3) | O(kN) | Moderate | General purpose |
| Roulette Wheel | O(N) | Proportionate | Positive fitness only |
| Rank-Based | O(N log N) | Configurable | Avoiding premature convergence |

## Crossover Operators

| Method | Genome Type | Key Parameter |
|--------|------------|---------------|
| Uniform | Binary/Real | swap_prob=0.5 |
| Single-Point | Binary/Integer | crossover_point=random |
| BLX-α | Real-valued | α=0.5 (Eshelman & Schaffer 1993) |

## Mutation Operators

| Method | Distribution | Key Parameter |
|--------|-------------|---------------|
| Gaussian | N(0, σ²) | σ=0.1 |
| Polynomial | Polynomial dist. | η=20.0 (Deb & Goyal 1996) |
| Adaptive | Scheduled decay | schedule=linear/exp/cosine |

## API Summary

```python
class GeneticOperatorProtocol(Protocol):
    async def select(population, num_parents, config) -> list[Individual]
    async def crossover(parent_a, parent_b, config) -> tuple[Individual, Individual]
    async def mutate(individual, config, generation) -> Individual
    async def apply_elitism(old_pop, new_pop, config) -> list[Individual]
```

## Configuration

```python
@dataclass(frozen=True)
class SelectionConfig:
    method: str = "tournament"    # tournament | roulette | rank
    tournament_size: int = 3
    selection_pressure: float = 1.5
    elitism_count: int = 1

@dataclass(frozen=True)
class CrossoverConfig:
    method: str = "uniform"       # uniform | single_point | blx_alpha
    crossover_rate: float = 0.9
    alpha: float = 0.5

@dataclass(frozen=True)
class MutationConfig:
    method: str = "gaussian"      # gaussian | polynomial | adaptive
    mutation_rate: float = 0.1
    sigma: float = 0.1
    eta: float = 20.0
    adaptive_schedule: str = "linear"
```

## Integration Points

- **Phase 36.2 FitnessEvaluator** — fitness-proportionate selection weights
- **Phase 36.4 PopulationManager** — speciation-aware parent selection
- **Phase 36.5 EvolutionaryOrchestrator** — generation lifecycle coordination

## References

- Holland (1975) — *Adaptation in Natural and Artificial Systems*
- Goldberg (1989) — *Genetic Algorithms in Search, Optimization, and Machine Learning*
- Eiben & Smith (2015) — *Introduction to Evolutionary Computing*
- Deb & Agrawal (1995) — Simulated binary crossover (SBX)

## Related

- Issue: [#739](https://github.com/web3guru888/asi-build/issues/739)
- Show & Tell: [#744](https://github.com/web3guru888/asi-build/discussions/744)
- Q&A: [#745](https://github.com/web3guru888/asi-build/discussions/745)
- Planning: [#738](https://github.com/web3guru888/asi-build/discussions/738)
