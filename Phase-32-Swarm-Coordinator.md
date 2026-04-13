# Phase 32.4 — SwarmCoordinator

## Overview

The **SwarmCoordinator** implements emergent, decentralized coordination via swarm intelligence algorithms. It provides ant colony optimization, particle swarm optimization, stigmergic communication, Reynolds flocking, and response threshold-based self-organization for large-scale agent collectives.

**Issue**: [#678](https://github.com/web3guru888/asi-build/issues/678) | **Planning**: [#674](https://github.com/web3guru888/asi-build/discussions/674)

## Architecture

```
SwarmCoordinator
├── ACOEngine                — Ant Colony Optimization
│   ├── AntPopulation        — Ant construction heuristics
│   ├── PheromoneMatrix      — Trail intensity with MAX-MIN bounds
│   ├── EvaporationSchedule  — Configurable decay dynamics
│   └── ElitistStrategy      — Best-ant-only pheromone deposit
├── PSOEngine                — Particle Swarm Optimization
│   ├── ParticlePopulation   — Position/velocity state
│   ├── NeighborhoodTopology — Ring, star, random, Von Neumann
│   ├── InertiaSchedule      — Linear/adaptive weight decay
│   └── ConstrictionFactor   — Clerc & Kennedy variant
├── StigmergicField          — Digital pheromone environment
│   ├── PheromoneGrid        — N-dimensional concentration maps
│   ├── DecayEngine          — Exponential/linear evaporation
│   ├── DiffusionEngine      — Spatial pheromone spreading
│   └── ReinforcementRule    — Positive/negative reinforcement
├── FlockingController       — Reynolds boid model
│   ├── SeparationRule       — Repulsion from neighbors
│   ├── AlignmentRule        — Velocity matching
│   ├── CohesionRule         — Center-of-mass attraction
│   ├── ObstacleAvoidance    — Potential field avoidance
│   └── FormationControl     — Target shape maintenance
├── ThresholdModel           — Self-organization
│   ├── StimulusMonitor      — Task demand signals
│   ├── ThresholdAdapter     — Experience-based threshold adjustment
│   └── SpecializationTracker — Emergent role detection
└── SwarmAnalyzer            — Metrics & pattern detection
    ├── DiversityIndex       — Population spread measure
    ├── OrderParameter       — Alignment/coherence metric
    ├── PatternDetector      — Cluster/trail/formation detection
    └── PhaseTransitionWatch — Order-disorder transitions
```

## API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `SwarmCoordinator` | Main swarm intelligence facade |
| `SwarmConfig` | Algorithm parameters (ACO/PSO/flock) |
| `Particle` | PSO particle state |
| `Ant` | ACO ant state |
| `PheromoneField` | Digital pheromone grid |
| `SwarmMetrics` | Convergence & diversity stats |
| `EmergentPattern` | Detected self-organized pattern |

### Key Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `aco_run` | `(distance_matrix) -> Tuple[path, cost]` | Run full ACO |
| `pso_run` | `(fitness_fn, dims, bounds) -> Tuple[pos, fitness]` | Run full PSO |
| `create_pheromone_field` | `(name, shape) -> PheromoneField` | Create pheromone grid |
| `deposit_pheromone` | `(field, pos, amount) -> None` | Add pheromone |
| `flock_step` | `(agents) -> List[velocity]` | One flocking timestep |
| `threshold_model_step` | `(stimuli, thresholds) -> Dict[agent, task]` | Self-organization step |
| `detect_patterns` | `(agents) -> List[EmergentPattern]` | Pattern detection |
| `compute_order_parameter` | `(velocities) -> float` | Alignment metric |

## Configuration

```yaml
swarm_coordinator:
  seed: 42
  aco:
    population_size: 50
    alpha: 1.0
    beta: 2.0
    rho: 0.1
    q: 100.0
    max_iterations: 1000
    min_pheromone: 0.01
    max_pheromone: 10.0
  pso:
    population_size: 30
    w: 0.7
    c1: 1.5
    c2: 1.5
    v_max: 4.0
    topology: "ring"
  flocking:
    separation_radius: 1.0
    alignment_radius: 3.0
    cohesion_radius: 5.0
    max_speed: 2.0
  threshold:
    initial_threshold: 0.5
    learning_rate: 0.1
    stimulus_decay: 0.05
```

## Integration Guide

### ACO for Task Routing
```python
swarm = SwarmCoordinator(SwarmConfig(algorithm=SwarmAlgorithm.ACO, seed=42))
best_path, cost = swarm.aco_run(distance_matrix)
```

### PSO for Parameter Optimization
```python
config = SwarmConfig(algorithm=SwarmAlgorithm.PSO, population_size=30)
swarm = SwarmCoordinator(config)
best_pos, best_fitness = swarm.pso_run(
    fitness_fn=objective, dimensions=10, bounds=(lb, ub)
)
```

## Testing

```bash
pytest tests/collaboration/test_swarm_coordinator.py -v
pytest tests/collaboration/test_swarm_coordinator.py -k "test_aco_tsp"
pytest tests/collaboration/test_swarm_coordinator.py -k "test_pso_rastrigin"
pytest tests/collaboration/test_swarm_coordinator.py -k "test_flocking_formation"
pytest tests/collaboration/test_swarm_coordinator.py -k "test_stigmergy_scaling"
```

## References

- Bonabeau, Dorigo & Theraulaz (1999) — Swarm Intelligence
- Dorigo & Stuetzle (2004) — Ant Colony Optimization
- Kennedy & Eberhart (1995) — Particle Swarm Optimization
- Reynolds (1987) — Flocks, Herds, and Schools
- Bonabeau et al. (1996) — Fixed Response Thresholds
- Grasse (1959) — Stigmergy
