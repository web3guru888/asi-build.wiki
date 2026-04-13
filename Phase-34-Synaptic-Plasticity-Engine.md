# Phase 34.3 — SynapticPlasticityEngine

> **Status**: 🟢 Spec Complete  
> **Issue**: [#708](https://github.com/web3guru888/asi-build/issues/708)  
> **Show & Tell**: [#715](https://github.com/web3guru888/asi-build/discussions/715)  
> **Q&A**: [#716](https://github.com/web3guru888/asi-build/discussions/716)  
> **Phase**: 34 — Neuromorphic Computing & Spiking Neural Network Integration

## Overview

SynapticPlasticityEngine provides dynamic synaptic weight adaptation mechanisms — the learning rules that enable spiking neural networks to modify their connectivity based on experience. The module implements multiple biologically-grounded plasticity rules operating at different timescales, from millisecond STDP to long-term structural rewiring.

## Plasticity Hierarchy

```
┌─────────────────────────────────────────────────┐
│            Structural Plasticity                 │
│    (minutes → hours: synaptogenesis, pruning)    │
├─────────────────────────────────────────────────┤
│           Homeostatic Plasticity                 │
│    (hours → days: synaptic scaling, BCM)         │
├─────────────────────────────────────────────────┤
│        Reward-Modulated STDP (R-STDP)            │
│    (seconds: eligibility trace × reward)         │
├─────────────────────────────────────────────────┤
│        Short-Term Plasticity (STP)               │
│    (100ms → seconds: facilitation, depression)   │
├─────────────────────────────────────────────────┤
│    Spike-Timing-Dependent Plasticity (STDP)      │
│    (10ms → 100ms: Hebbian weight updates)        │
└─────────────────────────────────────────────────┘
```

## STDP Variants

### Asymmetric (Classical Hebbian)

```
Δw = +A_plus  · exp(-|Δt| / τ_plus)   if t_post > t_pre  (LTP)
Δw = -A_minus · exp(-|Δt| / τ_minus)  if t_pre > t_post  (LTD)
```

Typical parameters: `A+ = 0.01`, `A- = 0.012`, `τ+ = 20ms`, `τ- = 20ms`

### Symmetric (Anti-Hebbian)

```
Δw = A · exp(-|Δt|² / (2σ²))
```

Used in certain inhibitory circuits.

### Triplet STDP (Pfister & Gerstner 2006)

Extends pairwise STDP with triplet interactions for frequency dependence:

```
Δw = exp(-Δt₁/τ+) · [A₂+ + A₃+ · exp(-Δt₂/τ_y)]     (LTP)
Δw = -exp(-Δt₁/τ-) · [A₂- + A₃- · exp(-Δt₂/τ_x)]    (LTD)
```

## Reward-Modulated STDP (R-STDP)

Three-factor learning rule combining STDP with reward signal:

```
# 1. Compute STDP-based eligibility trace
e(t+dt) = e(t) · exp(-dt/τ_e) + STDP(Δt)

# 2. Modulate by reward signal
Δw = η · e(t) · r(t)
```

Where `r(t)` is a reward signal (positive for correct behavior, negative for errors). This bridges unsupervised STDP with reinforcement learning.

## Homeostatic Plasticity

### Synaptic Scaling

Maintains target firing rate by globally scaling all synaptic weights:

```
Δw_i = η_h · (r_target - r_actual) · w_i
```

### BCM Theory (Bienenstock-Cooper-Munro)

Sliding threshold separating LTP from LTD:

```
Δw = η · x · y · (y - θ_M)
θ_M = E[y²]  (sliding modification threshold)
```

### Intrinsic Excitability

Adjusts neuron threshold to maintain target rate:

```
ΔV_thresh = η_ie · (r_actual - r_target)
```

## Structural Plasticity

Dynamic connectivity changes at longer timescales:

- **Synaptogenesis**: Create new synapses when activity correlation exceeds threshold
- **Pruning**: Remove synapses with persistently low weight (`w < w_prune` for `t > t_stable`)
- **Rewiring**: Combined pruning + synaptogenesis to optimize network topology

```python
@dataclass(frozen=True)
class StructuralChange:
    change_type: str       # "create" | "prune" | "rewire"
    source_neuron: int
    target_neuron: int
    new_weight: Optional[float]
    timestamp: float
```

## Key Data Structures

```python
@dataclass(frozen=True)
class PlasticityConfig:
    rule_type: str           # "asymmetric_stdp" | "symmetric" | "triplet" | "r_stdp"
    a_plus: float            # LTP amplitude
    a_minus: float           # LTD amplitude
    tau_plus: float          # LTP time constant (ms)
    tau_minus: float         # LTD time constant (ms)
    w_max: float             # Maximum weight
    w_min: float             # Minimum weight

@dataclass(frozen=True)
class Synapse:
    pre_id: int
    post_id: int
    weight: float
    delay: float
    eligibility_trace: float
    last_update: float
```

## Protocol

```python
class SynapticPlasticityProtocol(Protocol):
    def apply_stdp(self, pre_times: list[float], post_times: list[float],
                   synapse: Synapse) -> Synapse: ...
    def apply_short_term(self, synapse: Synapse,
                         spike_history: list[float]) -> Synapse: ...
    def apply_homeostatic(self, neuron_activity: float,
                          target_rate: float) -> float: ...
    def apply_reward_modulated(self, eligibility_trace: float,
                               reward_signal: float) -> Synapse: ...
    def prune_or_grow(self, connectivity: ndarray,
                      activity: ndarray) -> ndarray: ...
```

## Metrics

| Metric | Target |
|--------|--------|
| Weight convergence time | < 1000 pattern presentations |
| Pattern selectivity | > 90% correct weight structure |
| Homeostatic stability | Within 5% of target firing rate |
| Reward correlation | > 0.8 reward-performance correlation |
| Structural sparsity | Maintain 80-95% sparsity |
| Line coverage | ≥ 95% |

## References

1. Bi, G., & Poo, M. (1998). Synaptic modifications in cultured hippocampal neurons. *J. Neuroscience*, 18(24), 10464-10472.
2. Turrigiano, G. G. (2008). The self-tuning neuron: Synaptic scaling of excitatory synapses. *Cell*, 135(3), 422-435.
3. Frémaux, N., & Gerstner, W. (2016). Neuromodulated STDP, and theory of three-factor learning rules. *Frontiers in Neural Circuits*, 9, 85.
4. Pfister, J.-P., & Gerstner, W. (2006). Triplets of spikes in a model of spike timing-dependent plasticity. *J. Neuroscience*, 26(38), 9673-9682.
5. Bienenstock, E. L., Cooper, L. N., & Munro, P. W. (1982). Theory for the development of neuron selectivity. *J. Neuroscience*, 2(1), 32-48.
6. Holtmaat, A., & Svoboda, K. (2009). Experience-dependent structural synaptic plasticity. *Nature Reviews Neuroscience*, 10, 647-658.

## See Also

- [[Phase-34-Spiking-Neuron-Model]] — Neurons whose weights are adapted
- [[Phase-34-Event-Driven-Processor]] — Spike events trigger plasticity updates
- [[Phase-34-Neuromorphic-Encoder]] — Encoding affects plasticity input patterns
- [[Phase-34-Neuromorphic-Orchestrator]] — Unified pipeline capstone
- [[Phase-33-Elastic-Weight-Consolidator]] — Complementary continual learning approach
