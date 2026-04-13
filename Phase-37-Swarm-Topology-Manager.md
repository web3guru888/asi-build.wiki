# Phase 37.4 — SwarmTopologyManager

## Overview

The **SwarmTopologyManager** controls the communication topology of swarm-based optimizers, managing how particles/agents share information. Supports static topologies (ring, star, von Neumann) and adaptive topologies that evolve based on search progress.

## Architecture

```
┌──────────────────────────────────────────────┐
│         SwarmTopologyManager                 │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ StaticTopology   │  │ AdaptiveTopology │   │
│  │ -GlobalStar      │  │ -RandomRegraph   │   │
│  │ -Ring            │  │ -FitnessAdaptive │   │
│  │ -VonNeumann      │  │ -DynamicCluster  │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│           │                     │              │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     NeighborhoodManager             │      │
│  │  -get_neighbors(agent_id)           │      │
│  │  -update_topology()                 │      │
│  │  -compute_connectivity()            │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     TopologyMetrics                 │      │
│  │  -clustering_coefficient            │      │
│  │  -average_path_length               │      │
│  │  -information_spread_rate           │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Topology Comparison

| Topology | Connectivity | Convergence Speed | Diversity | Best For |
|----------|-------------|-------------------|-----------|----------|
| Global Star | Full | Fastest | Lowest | Unimodal |
| Ring | K=2 | Slowest | Highest | Multimodal |
| Von Neumann | K=4 | Moderate | Moderate | General |
| Random | Variable | Tunable | Tunable | Adaptive |

## References

- Kennedy & Mendes, "Population Structure and Particle Swarm Performance" (CEC 2002)
- Clerc, "Stagnation Analysis in Particle Swarm Optimisation" (2006)
- Mendes et al., "The Fully Informed Particle Swarm" (IEEE TEC 2004)
