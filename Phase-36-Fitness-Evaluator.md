# Phase 36.2 — FitnessEvaluator

## Overview

The **FitnessEvaluator** module handles multi-objective fitness landscape evaluation, Pareto front computation via NSGA-II (Deb et al. 2002) and MOEA/D, fitness sharing for diversity preservation, and novelty search metrics following Lehman & Stanley (2011).

## Architecture

```
┌──────────────────────────────────────────────┐
│              FitnessEvaluator                 │
│  ┌──────────────┐  ┌────────────────────┐    │
│  │ObjectiveFunc  │  │ParetoFrontBuilder  │    │
│  │ -Scalar       │  │ -NSGA-II sorting   │    │
│  │ -MultiObj     │  │ -MOEA/D decomp     │    │
│  │ -Constrained  │  │ -Crowding distance │    │
│  └──────┬───────┘  └────────┬───────────┘    │
│  ┌──────┴────────────────────┴─────────────┐  │
│  │         FitnessSharing                   │  │
│  │  -Explicit sharing  -Niche radius        │  │
│  └──────────────┬──────────────────────────┘  │
│  ┌──────────────┴──────────────────────────┐  │
│  │         NoveltySearch                    │  │
│  │  -Behavior characterization             │  │
│  │  -k-NN novelty score · Archive mgmt     │  │
│  └─────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

## Multi-Objective Algorithms

| Algorithm | Objectives | Key Mechanism | Complexity |
|-----------|-----------|---------------|------------|
| NSGA-II | 2-3 | Fast non-dominated sorting + crowding | O(MN²) |
| MOEA/D | 3+ | Tchebycheff decomposition | O(MNT) |
| SPEA2 | 2-3 | Strength-based Pareto | O(N² log N) |

## NSGA-II Fast Non-Dominated Sorting

1. Compute domination count and dominated set for each individual
2. Extract Pareto front (rank 0) — individuals with domination_count = 0
3. Iteratively remove front, decrement counts, extract next front
4. Assign crowding distance within each front for diversity

## Novelty Search (Lehman & Stanley 2011)

Novelty search rewards **behavioral diversity** rather than objective fitness:
- Characterize each individual's behavior as a vector
- Compute k-NN distance in behavior space
- Maintain archive of novel behaviors
- Blend: `score = (1-w) × fitness + w × novelty`

## API Summary

```python
class FitnessEvaluatorProtocol(Protocol):
    async def evaluate(individual, objectives) -> FitnessResult
    async def compute_pareto_front(population, config) -> list[list[Individual]]
    async def compute_novelty(individual, archive, config) -> float
    async def apply_fitness_sharing(population, niche_radius) -> list[FitnessResult]
```

## Configuration

```python
@dataclass(frozen=True)
class ParetoConfig:
    algorithm: str = "nsga2"          # nsga2 | moead | spea2
    num_reference_dirs: int = 100
    crowding_metric: str = "distance"

@dataclass(frozen=True)
class NoveltyConfig:
    k_nearest: int = 15
    archive_capacity: int = 1000
    novelty_threshold: float = 0.5
    behavior_dims: int = 8
    weight_novelty: float = 0.5
```

## Quality Metrics

| Metric | Measures | Direction |
|--------|---------|-----------|
| Hypervolume | Dominated volume in objective space | Higher = better |
| IGD | Inverted generational distance to true front | Lower = better |
| Spacing | Uniformity of Pareto front | Lower = better |

## Integration Points

- **Phase 36.1 GeneticOperator** — fitness-proportionate selection weights
- **Phase 36.4 PopulationManager** — crowding distance for speciation
- **Phase 36.5 EvolutionaryOrchestrator** — multi-objective lifecycle

## References

- Deb et al. (2002) — *NSGA-II: fast non-dominated sorting*
- Zhang & Li (2007) — *MOEA/D decomposition*
- Lehman & Stanley (2011) — *Novelty search*
- Zitzler et al. (2001) — *SPEA2*
- While et al. (2012) — *Hypervolume computation*

## Related

- Issue: [#740](https://github.com/web3guru888/asi-build/issues/740)
- Show & Tell: [#746](https://github.com/web3guru888/asi-build/discussions/746)
- Q&A: [#747](https://github.com/web3guru888/asi-build/discussions/747)
- Planning: [#738](https://github.com/web3guru888/asi-build/discussions/738)
