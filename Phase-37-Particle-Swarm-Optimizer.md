# Phase 37.1 — ParticleSwarmOptimizer

## Overview

The `ParticleSwarmOptimizer` implements Particle Swarm Optimization (PSO) — a population-based stochastic optimization technique inspired by the social behavior of bird flocking and fish schooling (Kennedy & Eberhart 1995). Each particle represents a candidate solution that adjusts its trajectory based on its own best-known position and the swarm's best-known position.

This module supports single-objective PSO with inertia weight (Shi & Eberhart 1998), constriction factor (Clerc & Kennedy 2002), velocity clamping, and multi-objective PSO (MOPSO) with Pareto archive (Coello Coello et al. 2004).

## Architecture

```
┌───────────────────────────────────────────────┐
│            ParticleSwarmOptimizer              │
│                                               │
│  ┌───────────────┐  ┌─────────────────────┐   │
│  │  Particle      │  │  VelocityUpdater    │   │
│  │  position/vel  │  │  ω, c₁, c₂, χ      │   │
│  │  pbest/fitness │  │  velocity clamping   │   │
│  └───────┬───────┘  └──────────┬──────────┘   │
│          │                     │               │
│  ┌───────▼─────────────────────▼──────────┐   │
│  │         SwarmState                      │   │
│  │  particles + gbest + convergence        │   │
│  └────────────────────┬───────────────────┘   │
│                       │                       │
│  ┌────────────────────▼───────────────────┐   │
│  │  ParetoArchive (MOPSO)                 │   │
│  │  non-dominated set + hypercube grid     │   │
│  └────────────────────────────────────────┘   │
└───────────────────────────────────────────────┘
```

## Core Algorithm

### Velocity Update

```
v_i(t+1) = ω·v_i(t) + c₁·r₁·(pbest_i − x_i) + c₂·r₂·(gbest − x_i)
x_i(t+1) = x_i(t) + v_i(t+1)
```

### Constriction Factor

When φ = c₁ + c₂ > 4: `χ = 2κ / |2 − φ − √(φ² − 4φ)|`

## API

| Method | Signature | Description |
|--------|-----------|-------------|
| `initialize_swarm` | `(config: PSOConfig) → SwarmState` | Create initial random swarm |
| `update_velocities` | `(state, config) → SwarmState` | Apply velocity update equation |
| `update_positions` | `(state, config) → SwarmState` | Move particles, enforce bounds |
| `evaluate_fitness` | `(state, objective) → SwarmState` | Evaluate objective function |
| `update_bests` | `(state) → SwarmState` | Update personal and global bests |
| `step` | `(state, config, objective) → SwarmState` | Single PSO iteration |
| `optimize` | `(config, objective) → SwarmState` | Full optimization loop |
| `get_pareto_front` | `(state) → list[ndarray]` | MOPSO Pareto front extraction |

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `swarm_size` | int | 50 | Number of particles |
| `inertia_weight` | float | 0.9→0.4 | Linear decay momentum |
| `cognitive_coeff` | float | 2.0 | Personal best attraction c₁ |
| `social_coeff` | float | 2.0 | Global best attraction c₂ |
| `velocity_clamp` | float\|None | None | Vmax per dimension |
| `constriction_factor` | float\|None | None | χ (replaces ω if set) |
| `max_iterations` | int | 1000 | Termination limit |

## References

1. Kennedy & Eberhart (1995) — Particle swarm optimization. IEEE ICNN.
2. Shi & Eberhart (1998) — Modified PSO with inertia weight. IEEE WCCI.
3. Clerc & Kennedy (2002) — Particle swarm explosion, stability, convergence. IEEE TEC.
4. Coello Coello, Pulido & Lechuga (2004) — MOPSO. IEEE TEC.
5. Engelbrecht (2005) — Fundamentals of Computational Swarm Intelligence. Wiley.

---
*Issue: #755 | Discussions: #760 (S&T), #761 (Q&A)*
