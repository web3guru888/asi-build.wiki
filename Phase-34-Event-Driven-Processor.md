# Phase 34.2 — EventDrivenProcessor

> **Status**: 🟢 Spec Complete  
> **Issue**: [#707](https://github.com/web3guru888/asi-build/issues/707)  
> **Show & Tell**: [#712](https://github.com/web3guru888/asi-build/discussions/712)  
> **Q&A**: [#713](https://github.com/web3guru888/asi-build/discussions/713)  
> **Phase**: 34 — Neuromorphic Computing & Spiking Neural Network Integration

## Overview

EventDrivenProcessor implements the asynchronous computation engine for spiking neural networks. Unlike synchronous, clock-driven neural network evaluation, event-driven processing only computes when spikes occur — achieving massive efficiency gains through sparse activation. The module also provides hardware abstraction layers for neuromorphic chips.

## Architecture

```
              External Input Events
                      │
                      ▼
            ┌──────────────────┐
            │   Event Queue    │ ← min-heap priority queue
            │  (spike events,  │
            │   weight updates,│
            │   external I/O)  │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │  Event Scheduler │ ← pop next event by timestamp
            │  (priority-based)│
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │  Neuron Update   │ ← only active neurons updated
            │  (sparse compute)│
            └────────┬─────────┘
                     │
              ┌──────┴──────┐
              ▼             ▼
        [New Spikes]   [No Spike]
              │
              ▼
        Propagate to post-synaptic
        neurons → new events enqueued
```

## Time-Stepped vs Event-Driven

| Aspect | Time-Stepped | Event-Driven |
|--------|-------------|--------------|
| Update rule | All neurons every Δt | Only spiking neurons |
| Complexity/step | O(N) per step | O(active) per event |
| Accuracy | Depends on Δt | Exact spike times |
| Parallelism | Naturally parallel | Sequential events |
| Hardware match | GPU-friendly | Neuromorphic-native |
| Best for | Dense activity | Sparse activity |

## Hardware Abstraction Layer

```python
@dataclass(frozen=True)
class HardwareProfile:
    name: str              # "loihi" | "truenorth" | "spinnaker" | "cpu"
    max_neurons: int       # Per-core neuron capacity
    max_synapses: int      # Per-core synapse capacity
    neuron_model: str      # Supported model type
    on_chip_learning: bool # STDP support on chip
    time_resolution_us: float  # Clock tick resolution

LOIHI_PROFILE = HardwareProfile(
    name="loihi", max_neurons=1024, max_synapses=128*1024,
    neuron_model="lif_compartmental", on_chip_learning=True,
    time_resolution_us=1.0
)

TRUENORTH_PROFILE = HardwareProfile(
    name="truenorth", max_neurons=256, max_synapses=256*256,
    neuron_model="lif_stochastic", on_chip_learning=False,
    time_resolution_us=1000.0
)

SPINNAKER_PROFILE = HardwareProfile(
    name="spinnaker", max_neurons=1000, max_synapses=16*1024*1024,
    neuron_model="any_programmable", on_chip_learning=True,
    time_resolution_us=1000.0
)
```

## Key Data Structures

```python
@dataclass(frozen=True)
class EventDrivenConfig:
    max_time: float           # Simulation end time (ms)
    event_buffer_size: int    # Max pending events
    sparse_threshold: float   # Min activation for propagation
    hardware_profile: Optional[HardwareProfile]

@dataclass(frozen=True)
class SpikeEventPacket:
    source_neuron: int
    target_neurons: tuple[int, ...]
    timestamp: float
    weight: float
    delay: float

@dataclass(frozen=True)
class ProcessorState:
    current_time: float
    events_processed: int
    active_neurons: int
    total_neurons: int
    sparsity_ratio: float
```

## Protocol

```python
class EventDrivenProcessorProtocol(Protocol):
    def schedule_event(self, event: SpikeEventPacket, timestamp: float) -> EventId: ...
    def process_next(self) -> ProcessorState: ...
    def run_until(self, end_time: float) -> list[SpikeEventPacket]: ...
    def get_active_neurons(self) -> set[int]: ...
    def get_sparsity_ratio(self) -> float: ...
    def emulate_hardware(self, profile: HardwareProfile) -> SimulationResult: ...
```

## Performance Targets

| Metric | Target |
|--------|--------|
| Events processed/sec | ≥ 10M |
| Sparsity ratio | > 95% (typical SNN workload) |
| Timing deviation | < 1% vs reference simulation |
| Memory per neuron | < 64 bytes |
| Line coverage | ≥ 95% |

## References

1. Merolla, P. A., et al. (2014). A million spiking-neuron integrated circuit. *Science*, 345(6197), 668-673.
2. Davies, M., et al. (2018). Loihi: A neuromorphic manycore processor. *IEEE Micro*, 38(1), 82-99.
3. Furber, S. B., et al. (2014). The SpiNNaker project. *Proceedings of the IEEE*, 102(5), 652-665.
4. Brette, R., et al. (2007). Simulation of networks of spiking neurons. *J. Computational Neuroscience*, 23(3), 349-398.

## See Also

- [[Phase-34-Spiking-Neuron-Model]] — Neuron models that generate spike events
- [[Phase-34-Synaptic-Plasticity-Engine]] — Weight updates triggered by spike events
- [[Phase-34-Neuromorphic-Encoder]] — Converts data into event streams
- [[Phase-34-Neuromorphic-Orchestrator]] — Unified pipeline capstone
