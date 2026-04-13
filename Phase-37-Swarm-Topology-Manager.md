# Phase 37.4 — SwarmTopologyManager

## Overview

The `SwarmTopologyManager` governs communication topologies that control information flow between swarm agents. Topology choice is a critical design decision in swarm intelligence — it determines how quickly best solutions propagate and whether the swarm maintains population diversity or converges prematurely (Kennedy & Mendes 2002; Engelbrecht 2005).

This module provides star (gbest), ring (lbest), von Neumann lattice, random k-regular, and adaptive topologies with automatic switching based on stagnation detection.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                 SwarmTopologyManager                      │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  TopologyFactory                                    │  │
│  │  create(type, swarm_size) → Topology                │  │
│  └───────────┬──────────────────────────────────────┘    │
│              │                                            │
│  ┌───────────▼──────────────────────────────────────┐    │
│  │  ┌──────┐  ┌──────┐  ┌──────────┐  ┌────────┐   │    │
│  │  │ Star │  │ Ring │  │VonNeumann│  │ Random │   │    │
│  │  │gbest │  │lbest │  │ 2D grid  │  │ k-reg  │   │    │
│  │  └──────┘  └──────┘  └──────────┘  └────────┘   │    │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │  AdaptiveController                               │    │
│  │  stagnation_detect → topology_switch              │    │
│  │  ring → von_neumann → star progression            │    │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │  NeighborhoodResolver                             │    │
│  │  get_neighbors(id) → list[int]                    │    │
│  │  get_local_best(id, swarm) → Position             │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

## Topology Types

| Topology | Connectivity | Diameter | Convergence | Exploration |
|----------|-------------|----------|-------------|-------------|
| Star | Complete (N-1) | 1 | Fastest | Lowest |
| Ring (k=2) | 2 neighbors | N/2 | Slowest | Highest |
| Von Neumann | 4 neighbors (grid) | ~√N | Medium | Medium |
| Random (k) | k random edges | ~log N | Tunable | Tunable |
| Adaptive | Variable | Variable | Automatic | Automatic |

## Adaptive Switching Algorithm

```
1. Monitor fitness improvement over last W iterations
2. If no improvement for S iterations → stagnation detected
3. Switch topology: ring → von_neumann → star
4. Reset stagnation counter
5. Progression moves from exploration to exploitation
```

## API

| Method | Signature | Description |
|--------|-----------|-------------|
| `create_topology` | `(config) → Topology` | Build adjacency matrix |
| `get_neighbors` | `(id, topology) → tuple[int]` | Particle neighbor list |
| `get_local_best` | `(id, swarm, topology) → ndarray` | Best in neighborhood |
| `should_adapt` | `(state, fitness, iter) → bool` | Stagnation check |
| `adapt_topology` | `(state, config) → TopologyState` | Switch topology type |
| `compute_information_flow` | `(topology) → float` | Graph connectivity metric |
| `get_graph_metrics` | `(topology) → dict` | Diameter, clustering, etc. |

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `topology_type` | str | "von_neumann" | Initial topology |
| `k_neighbors` | int | 2 | Ring/random connectivity |
| `grid_rows/cols` | int | auto | Von Neumann dimensions |
| `adaptation_interval` | int | 50 | Check frequency |
| `stagnation_threshold` | int | 20 | Iterations without improvement |

## References

1. Kennedy & Mendes (2002) — Population structure and particle swarm performance. IEEE CEC.
2. Engelbrecht (2005) — Fundamentals of Computational Swarm Intelligence. Wiley.
3. Kennedy & Eberhart (1995) — Particle swarm optimization. IEEE ICNN.
4. Mendes, Kennedy & Neves (2004) — The fully informed particle swarm. IEEE TEC.
5. Yang (2010) — Nature-Inspired Metaheuristic Algorithms. Luniver Press.

---
*Issue: #758 | Discussions: #766 (S&T), #767 (Q&A)*
