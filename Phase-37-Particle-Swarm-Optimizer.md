# Phase 37.1 — ParticleSwarmOptimizer

## Overview

The **ParticleSwarmOptimizer** implements Particle Swarm Optimization (PSO) following Kennedy & Eberhart (1995), with extensions including inertia weight adaptation (Shi & Eberhart 1998), constriction coefficients (Clerc & Kennedy 2002), and Multi-Objective PSO (MOPSO) with external archive.

## Architecture

```
┌──────────────────────────────────────────────┐
│          ParticleSwarmOptimizer               │
│  ┌────────────────┐  ┌──────────────────┐    │
│  │ ParticleState   │  │ VelocityUpdater  │    │
│  │ -position       │  │ -inertia_weight  │    │
│  │ -velocity       │  │ -cognitive_coeff │    │
│  │ -personal_best  │  │ -social_coeff    │    │
│  └───────┬────────┘  └────────┬─────────┘    │
│          │                     │               │
│  ┌───────┴─────────────────────┴──────┐       │
│  │        SwarmTopology               │       │
│  │  -Global  -Ring  -VonNeumann       │       │
│  └───────────────┬────────────────────┘       │
│  ┌───────────────┴────────────────────┐       │
│  │     ConstrictionFactor             │       │
│  │  -Clerc χ  -Adaptive  -Linear     │       │
│  └────────────────────────────────────┘       │
└──────────────────────────────────────────────┘
```

## Velocity Update Equations

| Variant | Equation | Key Parameters |
|---------|----------|---------------|
| Canonical PSO | v = w·v + c₁r₁(pbest-x) + c₂r₂(gbest-x) | w=0.729, c₁=c₂=1.49445 |
| Constriction | v = χ[v + c₁r₁(pbest-x) + c₂r₂(gbest-x)] | χ=0.7298 |
| Adaptive Inertia | w = w_max - (w_max-w_min)·t/T | w∈[0.4, 0.9] |

## API Reference

| Method | Parameters | Returns |
|--------|-----------|---------|
| `optimize(objective, bounds, n_particles)` | Callable, List[Tuple], int | OptimizationResult |
| `update_velocity(particle, gbest)` | Particle, np.ndarray | np.ndarray |
| `update_position(particle)` | Particle | np.ndarray |
| `select_neighbors(particle, topology)` | Particle, Topology | List[Particle] |

## Configuration

```yaml
pso:
  n_particles: 50
  max_iterations: 1000
  inertia_weight: 0.729
  cognitive_coefficient: 1.49445
  social_coefficient: 1.49445
  topology: "global"  # global | ring | von_neumann
  velocity_clamp: [-5.0, 5.0]
```

## References

- Kennedy & Eberhart, "Particle Swarm Optimization" (ICNN 1995)
- Clerc & Kennedy, "The Particle Swarm — Explosion, Stability, and Convergence" (IEEE TEC 2002)
- Shi & Eberhart, "Modified Particle Swarm Optimizer" (IEEE ICEC 1998)
- Coello et al., "Handling Multiple Objectives with PSO" (IEEE TEC 2004)
