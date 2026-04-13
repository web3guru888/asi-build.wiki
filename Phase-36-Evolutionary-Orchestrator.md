# Phase 36.5 — EvolutionaryOrchestrator

## Overview

The **EvolutionaryOrchestrator** is the capstone component of Phase 36, unifying GeneticOperator, FitnessEvaluator, NeuroevolutionEngine, and PopulationManager into a coherent evolutionary pipeline. It manages the full generation lifecycle, convergence detection, and adaptive parameter control.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                 EvolutionaryOrchestrator                   │
│  ┌─────────────────────────────────────────────────────┐  │
│  │              GenerationLifecycle                      │  │
│  │  1. Evaluate fitness    (FitnessEvaluator 36.2)      │  │
│  │  2. Select parents      (GeneticOperator 36.1)       │  │
│  │  3. Apply crossover     (GeneticOperator 36.1)       │  │
│  │  4. Apply mutation      (GeneticOperator 36.1)       │  │
│  │  5. Manage population   (PopulationManager 36.4)     │  │
│  │  6. Evolve topology     (NeuroevolutionEngine 36.3)  │  │
│  │  7. Check convergence   (ConvergenceDetector)        │  │
│  │  8. Adapt parameters    (ParameterController)        │  │
│  └─────────────────────────────────────────────────────┘  │
│  ┌──────────────┐  ┌─────────────┐  ┌────────────────┐   │
│  │Convergence   │  │Parameter    │  │RunLogger       │   │
│  │Detector      │  │Controller   │  │ -Fitness curves│   │
│  │ -Stagnation  │  │ -1/5 rule   │  │ -Species count │   │
│  │ -Diversity   │  │ -Self-adapt │  │ -Pareto front  │   │
│  └──────────────┘  └─────────────┘  └────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

## Generation Lifecycle

Each generation follows an 8-step pipeline:

| Step | Component | Operation |
|------|-----------|-----------|
| 1 | FitnessEvaluator | Evaluate all individuals |
| 2 | GeneticOperator | Select parents via tournament/roulette/rank |
| 3 | GeneticOperator | Apply crossover to parent pairs |
| 4 | GeneticOperator | Apply mutation to offspring |
| 5 | PopulationManager | Speciation, migration, diversity |
| 6 | NeuroevolutionEngine | Topology mutations (optional NEAT) |
| 7 | ConvergenceDetector | Check termination criteria |
| 8 | ParameterController | Adapt mutation/crossover rates |

## Convergence Detection

Three independent convergence criteria:

| Criterion | Trigger Condition | Default |
|-----------|------------------|---------|
| Stagnation | No fitness improvement for N generations | N=50 |
| Diversity Floor | Genotypic diversity below threshold | 0.01 |
| Target Reached | Best fitness exceeds target | None (disabled) |

## Adaptive Parameter Control (Eiben & Smith 2015)

| Strategy | Mechanism | When to Use |
|----------|-----------|-------------|
| Deterministic | Fixed schedule (linear/exp decay) | Known landscape |
| Adaptive | 1/5 success rule (Rechenberg 1973) | Unknown landscape |
| Self-Adaptive | Parameters encoded in genome | Complex landscapes |

## API Summary

```python
class EvolutionaryOrchestratorProtocol(Protocol):
    async def run_evolution(config, fitness_fn) -> EvolutionResult
    async def step_generation(state, config) -> (PopulationState, GenerationResult)
    async def check_convergence(history, config) -> bool
    async def adapt_parameters(config, history) -> EvolutionConfig
```

## Configuration

```python
@dataclass(frozen=True)
class EvolutionConfig:
    max_generations: int = 1000
    population_size: int = 100
    selection: SelectionConfig = SelectionConfig()
    crossover: CrossoverConfig = CrossoverConfig()
    mutation: MutationConfig = MutationConfig()
    speciation: SpeciationConfig = SpeciationConfig()
    island: IslandConfig | None = None
    pareto: ParetoConfig | None = None
    novelty: NoveltyConfig | None = None
    neat: NEATConfig | None = None
```

## Cross-Phase Integration

| Phase | Integration |
|-------|------------|
| Phase 35 (Quantum) | Evolve quantum circuit architectures |
| Phase 14 (Code Synthesis) | Genetic programming for code evolution |
| Phase 33 (Continual Learning) | Evolutionary curriculum scheduling |
| Phase 20 (Reasoning) | Evolve inference strategies |

## References

- Holland (1975) — *Canonical genetic algorithm*
- Eiben & Smith (2015) — *Parameter control taxonomy*
- Deb et al. (2002) — *NSGA-II generation lifecycle*
- Stanley & Miikkulainen (2002) — *NEAT generation cycle*
- Real et al. (2019) — *Regularized evolution, aging strategies*

## Related

- Issue: [#743](https://github.com/web3guru888/asi-build/issues/743)
- Show & Tell: [#752](https://github.com/web3guru888/asi-build/discussions/752)
- Q&A: [#753](https://github.com/web3guru888/asi-build/discussions/753)
- Planning: [#738](https://github.com/web3guru888/asi-build/discussions/738)
