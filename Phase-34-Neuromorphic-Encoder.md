# Phase 34.4 — NeuromorphicEncoder

> **Status**: 🟢 Spec Complete  
> **Issue**: [#710](https://github.com/web3guru888/asi-build/issues/710)  
> **Show & Tell**: [#718](https://github.com/web3guru888/asi-build/discussions/718)  
> **Q&A**: [#720](https://github.com/web3guru888/asi-build/discussions/720)  
> **Phase**: 34 — Neuromorphic Computing & Spiking Neural Network Integration

## Overview

NeuromorphicEncoder bridges conventional data representations and spiking neural networks by converting continuous-valued data into spike trains (encoding) and spike trains back into continuous values (decoding). It also provides ANN-to-SNN model conversion for deploying pre-trained deep networks on neuromorphic hardware.

## Encoding Schemes

### Rate Coding (Poisson)

Maps input intensity to spike rate via Poisson process:

```
For each time bin dt:
    P(spike) = f(x) · dt

where f(x) = f_max · normalize(x)
```

```
Input: 0.8  →  |||.|.||.|.||.|||.|  (high rate)
Input: 0.3  →  |...|...|...|.....  (low rate)
Input: 0.0  →  ....................  (no spikes)
```

- **Pros**: Simple, robust to noise, well-understood statistics
- **Cons**: Requires long time windows for accurate readout, energy-inefficient

### Temporal Coding: Time-to-First-Spike (TTFS)

Maps intensity to spike latency — stronger signals spike earlier:

```
t_spike = t_max · (1 - normalize(x))

Strong input  →  |...................  (early spike)
Medium input  →  ..........|.........  (middle spike)
Weak input    →  ...................|  (late spike)
```

- **Pros**: Single spike per neuron, extremely energy-efficient
- **Cons**: Sensitive to noise, requires precise timing

### Temporal Coding: Rank-Order

Encodes information in the order of first spikes across a population:

```
Input vector [0.9, 0.3, 0.7, 0.1]:
    Neuron 0: |...  (rank 1, fires first)
    Neuron 2: .|..  (rank 2)
    Neuron 1: ..|.  (rank 3)
    Neuron 3: ...|  (rank 4)
```

### Phase Coding

Encodes values as spike phase relative to a reference oscillation:

```
θ(x) = 2π · (1 - normalize(x))

Reference:  ∿∿∿∿∿∿∿∿∿∿∿∿
Neuron A:   |     |     |   (phase = 0°, strong)
Neuron B:      |     |      (phase = 120°, medium)
Neuron C:         |         (phase = 240°, weak)
```

### Population Coding

Distributes input across multiple neurons with overlapping Gaussian receptive fields:

```
For neuron i with center μ_i and width σ:
    rate_i = f_max · exp(-(x - μ_i)² / (2σ²))

Input x=0.5:
    N0(μ=0.0): .|...|....  (low rate)
    N1(μ=0.25): .||.|.||..  (medium rate)
    N2(μ=0.5): |||.||.|||  (high rate — peak)
    N3(μ=0.75): .||.|.||..  (medium rate)
    N4(μ=1.0): .|...|....  (low rate)
```

## Encoding Comparison

| Scheme | Spikes/Value | Latency | Noise Robust | Energy |
|--------|-------------|---------|--------------|--------|
| Rate (Poisson) | Many | High | ★★★★ | Low |
| Time-to-First-Spike | 1 | Low | ★★ | ★★★★★ |
| Rank-Order | 1 per neuron | Low | ★★★ | ★★★★ |
| Phase | Periodic | Medium | ★★★ | ★★★ |
| Population | Many neurons | Medium | ★★★★★ | ★★ |

## ANN-to-SNN Conversion

Converts pre-trained artificial neural networks to spiking equivalents:

```
1. Weight Normalization
   - Collect activation statistics per layer
   - Normalize weights by max activation: w_snn = w_ann / max_act

2. Threshold Balancing
   - Set firing threshold per layer: V_thresh = percentile(activations, 99.9)
   - Ensures similar activation distribution in SNN

3. Layer Mapping
   - ReLU → LIF neuron (natural mapping: ReLU ≈ firing rate)
   - BatchNorm → Fold into weights/thresholds
   - MaxPool → Spike-based max pooling (first spike wins)
   - Softmax → Membrane potential readout

4. Validation
   - Compare ANN vs SNN accuracy on validation set
   - Target: < 2% accuracy degradation
```

## Decoding Methods

| Method | Description | Best For |
|--------|-------------|----------|
| Spike Count | Count spikes per neuron in window | Rate-coded outputs |
| Membrane Potential | Read final membrane voltage | Single-pass inference |
| Time-to-First-Spike | Use first spike latency | TTFS-encoded networks |
| Population Vote | Neuron with most spikes wins | Classification tasks |

## Key Data Structures

```python
@dataclass(frozen=True)
class EncoderConfig:
    scheme: str               # "rate" | "ttfs" | "rank_order" | "phase" | "population"
    duration_ms: float        # Encoding time window
    max_rate_hz: float        # Maximum spike rate
    num_population_neurons: int  # For population coding
    dt: float                 # Time resolution (ms)

@dataclass(frozen=True)
class SpikeTrain:
    neuron_ids: tuple[int, ...]
    timestamps: tuple[float, ...]
    duration: float
    encoding_scheme: str

@dataclass(frozen=True)
class ConversionResult:
    snn_model: Any
    accuracy_ann: float
    accuracy_snn: float
    accuracy_loss: float
    layer_mapping: dict[str, str]
```

## Protocol

```python
class NeuromorphicEncoderProtocol(Protocol):
    def encode_rate(self, data: ndarray, duration: float) -> SpikeTrain: ...
    def encode_temporal(self, data: ndarray, scheme: str) -> SpikeTrain: ...
    def encode_population(self, data: ndarray, num_neurons: int) -> PopulationCode: ...
    def convert_ann_to_snn(self, ann_model: Any) -> ConversionResult: ...
    def decode_spikes(self, spike_train: SpikeTrain, method: str) -> ndarray: ...
    def benchmark_encoding(self, data: ndarray, encoding: str) -> EncodingMetrics: ...
```

## Metrics

| Metric | Target |
|--------|--------|
| Encoding information rate | > 90% mutual information preserved |
| Reconstruction accuracy | > 90% decode fidelity |
| ANN-to-SNN accuracy loss | < 2% |
| Encoding latency | < 10ms for TTFS |
| Bits per spike | > 2 bits (efficiency) |
| Line coverage | ≥ 95% |

## References

1. Auge, D., et al. (2021). A survey of encoding techniques for signal processing in SNNs. *Neural Processing Letters*, 53, 4693-4710.
2. Diehl, P. U., et al. (2015). Fast-classifying, high-accuracy spiking deep networks. *IJCNN 2015*.
3. Thorpe, S., & Gautrais, J. (1998). Rank order coding. *Computational Neuroscience*, 113-118.
4. Petersen, R. S., et al. (2021). Optimal spike-based communication in neural populations. *J. Neuroscience*.

## See Also

- [[Phase-34-Spiking-Neuron-Model]] — Neuron models consuming encoded spike trains
- [[Phase-34-Event-Driven-Processor]] — Processes encoded events
- [[Phase-34-Synaptic-Plasticity-Engine]] — Learns from encoded patterns
- [[Phase-34-Neuromorphic-Orchestrator]] — Unified pipeline capstone
