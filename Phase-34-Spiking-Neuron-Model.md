# Phase 34.1 — SpikingNeuronModel

> **Status**: 🟢 Spec Complete  
> **Issue**: [#706](https://github.com/web3guru888/asi-build/issues/706)  
> **Show & Tell**: [#714](https://github.com/web3guru888/asi-build/discussions/714)  
> **Q&A**: [#717](https://github.com/web3guru888/asi-build/discussions/717)  
> **Phase**: 34 — Neuromorphic Computing & Spiking Neural Network Integration

## Overview

SpikingNeuronModel implements biologically-inspired spiking neuron models that form the computational substrate for neuromorphic processing. Unlike conventional artificial neurons that output continuous activation values, spiking neurons communicate through discrete spike events, capturing the temporal dynamics of biological neural circuits.

## Neuron Models

### Leaky Integrate-and-Fire (LIF)

The simplest biologically plausible model. The membrane potential evolves as:

```
τ_m · dV/dt = -(V - V_rest) + R · I(t)

if V ≥ V_thresh:
    emit spike
    V ← V_reset
    enter refractory period (t_ref)
```

- **Pros**: Computationally efficient, analytically tractable
- **Cons**: Cannot reproduce complex firing patterns
- **Use case**: Large-scale network simulations

### Izhikevich Model

Computationally efficient model reproducing 20+ biological firing patterns with just 2 variables:

```
dv/dt = 0.04v² + 5v + 140 - u + I
du/dt = a(bv - u)

if v ≥ 30 mV:
    v ← c
    u ← u + d
```

Parameters `(a, b, c, d)` control firing behavior:

| Pattern | a | b | c | d |
|---------|---|---|---|---|
| Regular Spiking (RS) | 0.02 | 0.2 | -65 | 8 |
| Intrinsically Bursting (IB) | 0.02 | 0.2 | -55 | 4 |
| Chattering (CH) | 0.02 | 0.2 | -50 | 2 |
| Fast Spiking (FS) | 0.1 | 0.2 | -65 | 2 |
| Low-Threshold Spiking (LTS) | 0.02 | 0.25 | -65 | 2 |
| Thalamo-cortical (TC) | 0.02 | 0.25 | -65 | 0.05 |
| Resonator (RZ) | 0.1 | 0.26 | -65 | 2 |

### Hodgkin-Huxley (HH)

Full biophysical model with ion-channel dynamics:

```
C_m · dV/dt = -g_Na·m³h(V-E_Na) - g_K·n⁴(V-E_K) - g_L(V-E_L) + I(t)

dm/dt = α_m(V)(1-m) - β_m(V)m
dh/dt = α_h(V)(1-h) - β_h(V)h
dn/dt = α_n(V)(1-n) - β_n(V)n
```

- **Pros**: Highest biological fidelity, models ion channels directly
- **Cons**: Computationally expensive (4 ODEs per neuron)
- **Use case**: Detailed biophysical simulations

### Adaptive Exponential (AdEx)

Two-variable model with exponential spike initiation:

```
C · dV/dt = -g_L(V-E_L) + g_L·Δ_T·exp((V-V_T)/Δ_T) - w + I
τ_w · dw/dt = a(V-E_L) - w
```

- **Pros**: Rich dynamics with exponential spike onset, adaptation currents
- **Cons**: Slightly more expensive than LIF
- **Use case**: Balance of biological realism and computational efficiency

## Key Data Structures

```python
@dataclass(frozen=True)
class SpikingNeuronConfig:
    model_type: str          # "lif" | "izhikevich" | "hh" | "adex"
    dt: float                # Integration time step (ms)
    v_rest: float            # Resting potential (mV)
    v_thresh: float          # Spike threshold (mV)
    v_reset: float           # Reset potential (mV)
    tau_m: float             # Membrane time constant (ms)
    t_ref: float             # Refractory period (ms)

@dataclass(frozen=True)
class NeuronState:
    membrane_potential: float
    recovery_variable: float
    last_spike_time: float
    is_refractory: bool
    spike_count: int

@dataclass(frozen=True)
class SpikeEvent:
    neuron_id: int
    timestamp: float
    potential_at_spike: float
```

## Protocol

```python
class SpikingNeuronProtocol(Protocol):
    def step(self, dt: float, input_current: float) -> NeuronState: ...
    def check_spike(self) -> Optional[SpikeEvent]: ...
    def reset_after_spike(self) -> None: ...
    def apply_stdp(self, pre_spike: float, post_spike: float) -> float: ...
    def get_membrane_potential(self) -> float: ...
```

## STDP Learning Rule

Spike-Timing-Dependent Plasticity modifies synaptic weights based on relative spike timing:

```
Δw = A+ · exp(-Δt / τ+)   if Δt > 0  (pre before post → potentiation)
Δw = -A- · exp(Δt / τ-)   if Δt < 0  (post before pre → depression)
```

Where `Δt = t_post - t_pre`.

## Metrics

| Metric | Target |
|--------|--------|
| Spike rate accuracy | < 1% deviation from reference |
| Membrane potential RMSE | < 0.5 mV vs analytical solution |
| STDP weight convergence | Within 1000 presentations |
| Firing pattern classification | 20+ Izhikevich patterns |
| Line coverage | ≥ 95% |

## References

1. Hodgkin, A. L., & Huxley, A. F. (1952). A quantitative description of membrane current. *J. Physiology*, 117(4), 500-544.
2. Izhikevich, E. M. (2003). Simple model of spiking neurons. *IEEE Trans. Neural Networks*, 14(6), 1569-1572.
3. Gerstner, W., & Kistler, W. M. (2002). *Spiking Neuron Models*. Cambridge University Press.
4. Brette, R., & Gerstner, W. (2005). Adaptive exponential integrate-and-fire model. *J. Neurophysiology*, 94(5), 3637-3642.
5. Bi, G., & Poo, M. (1998). Synaptic modifications in cultured hippocampal neurons. *J. Neuroscience*, 18(24), 10464-10472.

## See Also

- [[Phase-34-Event-Driven-Processor]] — Processes spike events asynchronously
- [[Phase-34-Synaptic-Plasticity-Engine]] — Advanced plasticity rules beyond basic STDP
- [[Phase-34-Neuromorphic-Encoder]] — Converts data to/from spike trains
- [[Phase-34-Neuromorphic-Orchestrator]] — Unified pipeline capstone
