# Phase 36.3 — NeuroevolutionEngine

## Overview

The **NeuroevolutionEngine** implements neural architecture search through evolutionary methods. It provides full NEAT (Stanley & Miikkulainen 2002) with innovation tracking, HyperNEAT via CPPNs (Stanley et al. 2009), evolution strategies (Salimans et al. 2017), and complexification from minimal seed networks.

## Architecture

```
┌─────────────────────────────────────────────────┐
│            NeuroevolutionEngine                   │
│  ┌──────────────┐  ┌──────────────────────┐      │
│  │ NEATCore      │  │ HyperNEATEncoder     │      │
│  │ -AddNode      │  │ -CPPN substrate      │      │
│  │ -AddConnection│  │ -Weight pattern gen   │      │
│  │ -InnovTracker │  │ -Geometric regularity │      │
│  └──────┬───────┘  └──────────┬───────────┘      │
│  ┌──────┴──────────────────────┴───────────────┐  │
│  │           TopologySearcher                   │  │
│  │  -Minimal seed · Complexification schedule   │  │
│  │  -Structural vs parametric mutations         │  │
│  └──────────────────┬──────────────────────────┘  │
│  ┌──────────────────┴──────────────────────────┐  │
│  │           WeightEvolver                      │  │
│  │  -Direct encoding · OpenAI ES · Nat. grad.  │  │
│  └─────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

## NEAT Algorithm

**Core Principles**:
1. **Historical Markings** — Innovation numbers track gene origin, enabling meaningful crossover between different topologies
2. **Speciation** — Protect structural innovation with compatibility distance: δ = c₁·E/N + c₂·D/N + c₃·W̄
3. **Complexification** — Start from minimal networks, grow topology incrementally

**Structural Mutations**:
| Mutation | Effect | Rate |
|----------|--------|------|
| Add Node | Split existing connection | 0.03 |
| Add Connection | Connect unlinked nodes | 0.05 |
| Disable Connection | Remove edge | 0.01 |
| Weight Perturbation | Gaussian noise on weights | 0.80 |

## HyperNEAT Encoding

HyperNEAT evolves a **CPPN** that maps geometric coordinates to connection weights:
```
weight(i→j) = CPPN(x_i, y_i, x_j, y_j)
```

CPPN activation functions: Gaussian, sigmoid, sine, linear — enabling symmetry, repetition, and locality patterns found in biological neural networks.

## Evolution Strategies (Salimans et al. 2017)

```
θ ← θ + α/(nσ) · Σᵢ Fᵢ · εᵢ   where εᵢ ~ N(0, I)
```

Highly parallelizable — each perturbation is independent. Competitive with deep RL on Atari and MuJoCo (Such et al. 2017).

## API Summary

```python
class NeuroevolutionProtocol(Protocol):
    async def evolve_topology(genome, config) -> Genome
    async def evaluate_genome(genome, task_fn) -> float
    async def compute_compatibility(genome_a, genome_b, config) -> float
    async def hyperneat_decode(cppn, config) -> NDArray
```

## Configuration

```python
@dataclass(frozen=True)
class NEATConfig:
    compatibility_threshold: float = 3.0
    c1_excess: float = 1.0
    c2_disjoint: float = 1.0
    c3_weight: float = 0.4
    weight_mutation_rate: float = 0.8
    add_node_rate: float = 0.03
    add_connection_rate: float = 0.05
```

## Integration Points

- **Phase 36.4 PopulationManager** — speciation via compatibility distance
- **Phase 35 QuantumCircuitBuilder** — evolve quantum circuit architectures
- **Phase 14 CodeSynthesiser** — genetic programming for code evolution

## References

- Stanley & Miikkulainen (2002) — *NEAT: evolving augmenting topologies*
- Stanley et al. (2009) — *HyperNEAT: hypercube-based encoding*
- Such et al. (2017) — *Deep neuroevolution at scale*
- Salimans et al. (2017) — *Evolution strategies as scalable RL alternative*
- Real et al. (2019) — *Regularized evolution for architecture search*

## Related

- Issue: [#741](https://github.com/web3guru888/asi-build/issues/741)
- Show & Tell: [#748](https://github.com/web3guru888/asi-build/discussions/748)
- Q&A: [#749](https://github.com/web3guru888/asi-build/discussions/749)
- Planning: [#738](https://github.com/web3guru888/asi-build/discussions/738)
