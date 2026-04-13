# Phase 35.1 — Quantum Circuit Builder

> **Sub-phase**: 35.1 of 35 · **Status**: 📐 Specified
> **Depends on**: Phase 34 (Neuromorphic Computing & SNN Integration)
> **Unlocks**: Phase 35.2 (Variational Optimizer), Phase 35.3 (Quantum Feature Map)

---

## Overview

The **QuantumCircuitBuilder** provides a programmable framework for constructing, manipulating, and simulating quantum circuits within ASI-Build's hybrid computing stack. Rather than binding to a single quantum SDK, it defines a backend-agnostic intermediate representation (IR) for quantum programs that can target statevector simulators, density-matrix simulators, shot-based samplers, or future hardware backends.

At its core, the builder treats a quantum circuit as a **directed acyclic graph of gate layers** applied to a qubit register. Each gate is a unitary (or noise channel) parameterised by rotation angles, control qubits, and optional classical conditions. The builder exposes a fluent API for gate-by-gate construction as well as high-level **circuit templates** (hardware-efficient ansätze, QAOA layers, Quantum Fourier Transforms) that emit optimised gate sequences in one call.

This module is the foundation of Phase 35: every subsequent component — variational optimisation, feature mapping, entanglement management — compiles down to circuits produced by the builder.

---

## Architecture

```
┌──────────────────────────────────────────┐
│            QuantumCircuitBuilder          │
│  ┌────────────┐   ┌───────────────────┐  │
│  │ Gate Library│   │ Circuit Templates │  │
│  └─────┬──────┘   └────────┬──────────┘  │
│        ▼                   ▼              │
│  ┌─────────────────────────────────────┐  │
│  │       Circuit IR (DAG of layers)    │  │
│  └─────────────┬───────────────────────┘  │
│                ▼                          │
│  ┌─────────────────────────────────────┐  │
│  │     Optimisation / Fusion Pass      │  │
│  └─────────────┬───────────────────────┘  │
│                ▼                          │
│  ┌─────────────────────────────────────┐  │
│  │     Noise Model Injection           │  │
│  └─────────────┬───────────────────────┘  │
│                ▼                          │
│  ┌─────────────────────────────────────┐  │
│  │  Backend Dispatch (SV/DM/Shots)     │  │
│  └─────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

---

## Core Components (Dataclasses)

### `QuantumGate` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `name` | `str` | Gate identifier (e.g. `"RX"`, `"CNOT"`, `"CUSTOM"`) |
| `qubits` | `tuple[int, ...]` | Target qubit indices (control qubits first) |
| `parameters` | `tuple[float, ...]` | Rotation angles / gate parameters |
| `unitary` | `Optional[np.ndarray]` | Explicit unitary matrix for custom gates |
| `adjoint` | `bool` | Whether to apply the adjoint (dagger) |
| `condition` | `Optional[tuple[int, int]]` | Classical bit index and expected value for conditional execution |

### `CircuitLayer` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `gates` | `tuple[QuantumGate, ...]` | Gates executing in parallel within this layer |
| `barrier` | `bool` | If `True`, prevents gate fusion across this boundary |

### `QuantumCircuit` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `num_qubits` | `int` | Number of qubits in the register |
| `num_clbits` | `int` | Number of classical bits for measurement |
| `layers` | `tuple[CircuitLayer, ...]` | Ordered sequence of circuit layers |
| `metadata` | `dict[str, Any]` | Arbitrary metadata (name, version, provenance) |
| `depth` | `int` | Computed circuit depth (number of layers on critical path) |
| `gate_count` | `int` | Total number of gates across all layers |

### `NoiseModel` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `depolarizing_rate` | `float` | Single-qubit depolarizing error probability per gate |
| `two_qubit_error_rate` | `float` | Two-qubit gate error probability |
| `amplitude_damping_gamma` | `float` | T₁ amplitude damping parameter |
| `phase_damping_gamma` | `float` | T₂ phase damping parameter |
| `readout_error` | `tuple[float, float]` | P(1|0) and P(0|1) readout error rates |
| `custom_channels` | `dict[str, Any]` | Per-gate Kraus operator overrides |

### `SimulationResult` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `statevector` | `Optional[np.ndarray]` | Final statevector (if statevector backend) |
| `density_matrix` | `Optional[np.ndarray]` | Final density matrix (if DM backend) |
| `counts` | `dict[str, int]` | Measurement outcome histogram |
| `num_shots` | `int` | Number of shots executed |
| `execution_time_ms` | `float` | Wall-clock simulation time |
| `fidelity` | `Optional[float]` | Fidelity to ideal result (if noise was applied) |

---

## Protocol Interface

```python
@runtime_checkable
class QuantumCircuitBuilderProtocol(Protocol):
    def create_circuit(self, num_qubits: int, num_clbits: int = 0) -> QuantumCircuit: ...
    def add_gate(self, circuit: QuantumCircuit, gate: QuantumGate) -> QuantumCircuit: ...
    def add_template(self, circuit: QuantumCircuit, template: str, **kwargs) -> QuantumCircuit: ...
    def optimise(self, circuit: QuantumCircuit, level: int = 2) -> QuantumCircuit: ...
    def apply_noise(self, circuit: QuantumCircuit, model: NoiseModel) -> QuantumCircuit: ...
    def simulate(self, circuit: QuantumCircuit, backend: str = "statevector",
                 shots: int = 1024) -> SimulationResult: ...
    def to_openqasm(self, circuit: QuantumCircuit) -> str: ...
    def depth(self, circuit: QuantumCircuit) -> int: ...
```

**Methods**:
- `create_circuit` — Initialise an empty circuit with the given register sizes.
- `add_gate` — Append a single gate; the builder automatically packs it into the earliest compatible layer.
- `add_template` — Insert a named template (`"hardware_efficient"`, `"qaoa_layer"`, `"qft"`, `"ghz"`) with keyword-configurable parameters (depth, entangling topology, etc.).
- `optimise` — Run gate-fusion and depth-reduction passes (levels 0–3 mirror Qiskit-style transpilation).
- `apply_noise` — Inject a noise model so that simulation includes decoherence and readout errors.
- `simulate` — Execute the circuit on a selected backend and return results.
- `to_openqasm` — Serialise to OpenQASM 3.0 string for interoperability.
- `depth` — Return the circuit depth after optimisation.

---

## Algorithms & Methods

### Parametric Quantum Gates
The gate library includes:
- **Single-qubit rotations**: RX(θ), RY(θ), RZ(θ), U3(θ, φ, λ), Hadamard, S, T, and their adjoints.
- **Two-qubit entangling gates**: CNOT, CZ, CY, SWAP, iSWAP, √SWAP, RZZ(θ), RXX(θ).
- **Multi-qubit gates**: Toffoli (CCX), Fredkin (CSWAP), multi-controlled-Z (MCZ).
- **Custom unitaries**: Arbitrary 2ⁿ × 2ⁿ unitary matrices decomposed via Cosine-Sine decomposition (Tucci 2005).

### Circuit Templates
| Template | Description | Parameters |
|---|---|---|
| `hardware_efficient` | Alternating RY/RZ rotation layers + linear CNOT entangling layers | `depth`, `entangling_map` |
| `qaoa_layer` | Single QAOA layer: problem unitary Uₚ(γ) + mixer Uₘ(β) | `gamma`, `beta`, `cost_hamiltonian` |
| `qft` | Quantum Fourier Transform on n qubits | `inverse` (bool) |
| `ghz` | GHZ state preparation (H + CNOT cascade) | — |

### Depth Optimisation & Gate Fusion
1. **Commutation analysis** — identify gates that commute and can be reordered.
2. **Single-qubit gate fusion** — compose consecutive single-qubit gates into a single U3.
3. **Two-qubit KAK decomposition** — reduce two-qubit blocks to at most 3 CNOTs + single-qubit gates (Vatan & Williams 2004).
4. **Template matching** — recognise known sub-circuits and replace with optimised equivalents.

### Noise Models
- **Depolarizing channel**: applies Pauli X, Y, Z each with probability p/3 after each gate.
- **Amplitude damping**: models T₁ energy relaxation with Kraus operators E₀, E₁ parameterised by γ.
- **Phase damping**: models T₂ pure dephasing.
- **Readout error**: applies a classical bit-flip channel to measurement outcomes.
- **Composite noise**: per-gate noise profiles for heterogeneous error rates (e.g., two-qubit gates noisier than single-qubit).

### Simulation Backends
| Backend | State Representation | Max Qubits (practical) | Noise Support |
|---|---|---|---|
| `statevector` | Complex vector (2ⁿ) | ~30 | ✗ (ideal only) |
| `density_matrix` | Complex matrix (2ⁿ × 2ⁿ) | ~15 | ✓ (full Kraus) |
| `shots` | Monte Carlo sampling | ~30 | ✓ (stochastic) |

---

## Integration Points

- **Phase 35.2 (VariationalOptimizer)** — receives `QuantumCircuit` objects with parameterised gates; the optimiser updates parameters and re-submits circuits for simulation.
- **Phase 35.3 (QuantumFeatureMap)** — uses `add_template` to construct feature-encoding circuits from classical data vectors.
- **Phase 35.4 (EntanglementManager)** — analyses circuits' entanglement structure via the builder's statevector backend.
- **Phase 35.5 (QuantumClassicalOrchestrator)** — the top-level pipeline delegates all circuit construction to this builder.
- **Phase 8 (CognitiveCycle)** — quantum circuits can be registered as Blackboard entries for hybrid cognitive processing.

---

## Configuration

```python
QUANTUM_CIRCUIT_BUILDER_DEFAULTS = {
    "max_qubits": 30,
    "default_backend": "statevector",
    "optimisation_level": 2,
    "default_shots": 1024,
    "gate_set": "universal",          # or "ibm", "google", "ion_trap"
    "noise_model": None,              # NoiseModel or None for ideal
    "openqasm_version": "3.0",
    "circuit_cache_size": 256,
    "parallel_simulation": True,
}
```

---

## Metrics & Monitoring

| Metric | Type | Description |
|---|---|---|
| `circuits_built_total` | Counter | Total circuits constructed |
| `circuit_depth_histogram` | Histogram | Distribution of optimised circuit depths |
| `gate_count_histogram` | Histogram | Distribution of gate counts |
| `simulation_time_seconds` | Histogram | Backend execution latency |
| `optimisation_reduction_ratio` | Gauge | (original depth − optimised depth) / original depth |
| `noise_fidelity_estimate` | Gauge | Estimated output fidelity under current noise model |

---

## Testing Strategy

1. **Unit tests** — verify each gate produces the correct unitary matrix; test circuit construction, serialisation round-trip (build → OpenQASM → rebuild).
2. **Template tests** — confirm hardware-efficient ansatz has the expected depth and gate count for given parameters; verify QFT matches known unitary.
3. **Optimisation tests** — assert that optimised circuits produce identical statevectors to unoptimised versions; verify depth reduction on benchmark circuits.
4. **Noise model tests** — compare noisy simulation fidelity against analytically computed values for small circuits (1–3 qubits).
5. **Property-based tests** — generate random circuits and verify unitarity preservation, measurement probability normalisation, and OpenQASM round-trip equivalence.
6. **Integration tests** — construct a parameterised circuit, pass to VariationalOptimizer (Phase 35.2), verify parameter updates flow through correctly.

---

## References

- Nielsen, M. A. & Chuang, I. L. (2000). *Quantum Computation and Quantum Information*. Cambridge University Press.
- Preskill, J. (2018). Quantum Computing in the NISQ era and beyond. *Quantum*, 2, 79.
- Qiskit Development Team (2019). Qiskit: An Open-source Framework for Quantum Computing. https://qiskit.org
- Vatan, F. & Williams, C. (2004). Optimal quantum circuits for general two-qubit gates. *Physical Review A*, 69(3), 032315.
- Tucci, R. R. (2005). An Introduction to Cartan's KAK Decomposition for QC Programmers. *arXiv:quant-ph/0507171*.
- Cross, A. W. et al. (2017). Open Quantum Assembly Language. *arXiv:1707.03429*.
