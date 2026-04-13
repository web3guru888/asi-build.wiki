# Phase 35.4 — Entanglement Manager

> **Sub-phase**: 35.4 of 35 · **Status**: 📐 Specified
> **Depends on**: Phase 35.1 (Quantum Circuit Builder)
> **Unlocks**: Phase 35.5 (Quantum-Classical Orchestrator)

---

## Overview

The **EntanglementManager** provides comprehensive tools for preparing, analysing, and managing quantum entanglement as a computational resource within ASI-Build's hybrid quantum-classical stack. Entanglement is the quintessential quantum resource — it enables exponential speed-ups in certain algorithms, underpins quantum error correction, and is the mechanism by which quantum feature maps achieve classically-intractable representations.

This module treats entanglement as a **first-class resource** that can be generated on demand, quantified precisely, verified via witnesses, and purified when degraded by noise. It supports the canonical entangled states (Bell, GHZ, W) as building blocks, computes multiple entanglement measures (von Neumann entropy, Rényi entropy, concurrence, negativity), constructs entanglement witnesses for efficient verification, and implements distillation protocols to extract high-fidelity entanglement from noisy states.

The EntanglementManager is essential for the Phase 35 capstone (QuantumClassicalOrchestrator) which relies on entanglement analysis to assess circuit quality, allocate qubits intelligently, and estimate quantum advantage.

---

## Architecture

```
┌──────────────────────────────────────────────┐
│            EntanglementManager                │
│                                               │
│  ┌──────────────┐   ┌────────────────────┐   │
│  │ State         │   │ Entanglement       │   │
│  │ Preparation   │   │ Quantification     │   │
│  │ (Bell/GHZ/W)  │   │ (vN/Rényi/Concur.) │   │
│  └──────┬───────┘   └────────┬───────────┘   │
│         │                    │                │
│         ▼                    ▼                │
│  ┌──────────────────────────────────────┐     │
│  │     Witness Construction &           │     │
│  │     Measurement Engine               │     │
│  └──────────────┬───────────────────────┘     │
│                 │                              │
│                 ▼                              │
│  ┌──────────────────────────────────────┐     │
│  │     Distillation & Purification      │     │
│  │     Protocols                        │     │
│  └──────────────────────────────────────┘     │
└──────────────────────────────────────────────┘
```

---

## Core Components (Dataclasses)

### `EntangledState` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `state_type` | `Literal["bell", "ghz", "w", "cluster", "custom"]` | Category of entangled state |
| `num_qubits` | `int` | Number of qubits in the entangled state |
| `statevector` | `np.ndarray` | Complex amplitude vector of the state |
| `density_matrix` | `Optional[np.ndarray]` | Density matrix (for mixed states) |
| `preparation_circuit` | `QuantumCircuit` | Circuit that generates this state from |0⟩⊗ⁿ |
| `fidelity_to_ideal` | `float` | Fidelity to the ideal target state |
| `label` | `str` | Human-readable label (e.g., `"Φ+"`, `"GHZ_4"`, `"W_3"`) |

### `EntanglementMeasure` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `von_neumann_entropy` | `float` | S(ρ_A) = −Tr(ρ_A log₂ ρ_A) for bipartition A|B |
| `renyi_entropy` | `dict[float, float]` | Rényi entropies S_α for α ∈ {0.5, 2, ∞} |
| `concurrence` | `Optional[float]` | Concurrence for two-qubit states (Wootters 1998) |
| `negativity` | `float` | Negativity N(ρ) = (||ρ^{T_A}||₁ − 1) / 2 |
| `log_negativity` | `float` | E_N = log₂(2N + 1) |
| `mutual_information` | `float` | I(A:B) = S(A) + S(B) − S(AB) |
| `partition` | `tuple[tuple[int, ...], tuple[int, ...]]` | The bipartition used for computation |
| `is_entangled` | `bool` | Whether the state is certifiably entangled |

### `WitnessOperator` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `operator_matrix` | `np.ndarray` | Hermitian witness operator W |
| `target_state` | `str` | The state this witness is designed to detect |
| `decomposition` | `list[tuple[float, str]]` | Pauli decomposition [(coeff, "XZIY"), ...] |
| `num_measurements` | `int` | Number of distinct measurement settings required |
| `expectation_value` | `Optional[float]` | ⟨W⟩ evaluated on the state (negative → entangled) |
| `detection_efficiency` | `float` | Fraction of entangled states near the target that this witness detects |

### `PurificationResult` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `input_fidelity` | `float` | Fidelity of input noisy Bell pairs |
| `output_fidelity` | `float` | Fidelity after purification |
| `num_input_pairs` | `int` | Number of noisy pairs consumed |
| `num_output_pairs` | `int` | Number of purified pairs produced |
| `success_probability` | `float` | Protocol success probability per round |
| `num_rounds` | `int` | Number of purification rounds applied |
| `protocol` | `str` | Protocol name (e.g., `"BBPSSW"`, `"DEJMPS"`, `"hashing"`) |

---

## Protocol Interface

```python
@runtime_checkable
class EntanglementManagerProtocol(Protocol):
    def prepare_bell(self, variant: str = "phi_plus") -> EntangledState: ...
    def prepare_ghz(self, num_qubits: int) -> EntangledState: ...
    def prepare_w(self, num_qubits: int) -> EntangledState: ...
    def prepare_cluster(self, topology: list[tuple[int, int]]) -> EntangledState: ...
    def measure_entanglement(self, state: EntangledState,
                             partition: Optional[tuple] = None) -> EntanglementMeasure: ...
    def construct_witness(self, target_state: EntangledState) -> WitnessOperator: ...
    def evaluate_witness(self, witness: WitnessOperator,
                         state: EntangledState) -> float: ...
    def purify(self, noisy_pairs: list[EntangledState],
               protocol: str = "BBPSSW", target_fidelity: float = 0.99) -> PurificationResult: ...
    def entanglement_spectrum(self, state: EntangledState,
                              partition: tuple) -> np.ndarray: ...
```

**Methods**:
- `prepare_bell` — Create one of the four Bell states (Φ⁺, Φ⁻, Ψ⁺, Ψ⁻).
- `prepare_ghz` — Create an n-qubit GHZ state (|0⟩⊗ⁿ + |1⟩⊗ⁿ)/√2.
- `prepare_w` — Create an n-qubit W state (equal superposition of single-excitation states).
- `prepare_cluster` — Create a cluster state on a given graph topology.
- `measure_entanglement` — Compute all entanglement measures for a given bipartition.
- `construct_witness` — Build a witness operator W such that Tr(Wρ) < 0 certifies entanglement near the target state.
- `evaluate_witness` — Compute ⟨W⟩ on a given state.
- `purify` — Apply entanglement distillation to extract high-fidelity pairs from noisy ones.
- `entanglement_spectrum` — Return the eigenvalue spectrum of the reduced density matrix (Schmidt decomposition).

---

## Algorithms & Methods

### State Preparation
| State | Circuit Depth | Gate Count | Description |
|---|---|---|---|
| Bell (Φ⁺) | 2 | 2 (H + CNOT) | Maximally entangled 2-qubit state |
| GHZ(n) | n | n (H + (n−1) CNOTs) | n-qubit cat state |
| W(n) | O(n) | O(n) | Balanced single-excitation superposition |
| Cluster | O(d) | O(E) | Graph state with CZ gates on each edge |

### Entanglement Measures

**Von Neumann Entropy**: S(ρ_A) = −Σᵢ λᵢ log₂ λᵢ where λᵢ are eigenvalues of the reduced density matrix ρ_A. Ranges from 0 (separable) to log₂(d) (maximally entangled).

**Rényi Entropy**: S_α(ρ_A) = (1/(1−α)) log₂(Tr(ρ_A^α)). The α=2 case (linear entropy) is efficiently estimable via randomised measurements. The α→1 limit recovers von Neumann entropy.

**Concurrence** (two-qubit only): C(ρ) = max(0, λ₁ − λ₂ − λ₃ − λ₄) where λᵢ are the square roots of the eigenvalues of ρ(σ_y ⊗ σ_y)ρ*(σ_y ⊗ σ_y), in decreasing order (Wootters 1998).

**Negativity**: N(ρ) = (||ρ^{T_A}||₁ − 1) / 2 where T_A denotes partial transpose. Positive negativity is a sufficient (not necessary) condition for entanglement. Computable for any bipartite state.

### Entanglement Witnesses
For a target state |ψ⟩, the canonical witness is W = αI − |ψ⟩⟨ψ| where α = max_{separable σ} ⟨ψ|σ|ψ⟩. The witness is decomposed into a sum of Pauli operators for measurement on quantum hardware. The module also supports **optimised witnesses** that detect a larger set of entangled states (Gühne & Tóth 2009).

### Distillation Protocols

**BBPSSW** (Bennett et al. 1996): Two copies of a noisy Bell pair undergo bilateral CNOT + measurement on one pair; if outcomes match, the remaining pair has higher fidelity. Iterative application converges to F→1 at the cost of exponential pair consumption.

**DEJMPS** (Deutsch et al. 1996): Improved two-copy protocol with bilateral rotations before the CNOT step, achieving better yield for certain noise models.

**Hashing Protocol**: For many copies, achieves the optimal distillation rate (1 − S(ρ)) ebits per copy in the asymptotic limit (Bennett et al. 1996).

---

## Integration Points

- **Phase 35.1 (QuantumCircuitBuilder)** — all state-preparation circuits are generated via the builder.
- **Phase 35.3 (QuantumFeatureMap)** — entangling capability analysis uses the Meyer-Wallach measure from this module.
- **Phase 35.5 (QuantumClassicalOrchestrator)** — the orchestrator uses entanglement analysis to validate circuit quality and diagnose noise effects.
- **Phase 34 (NeuromorphicOrchestrator)** — quantum-neuromorphic hybrid modes use entangled states as inputs to spiking networks.
- **Phase 32 (CollectiveOrchestrator)** — quantum entanglement enables non-local correlations in multi-agent coordination protocols.

---

## Configuration

```python
ENTANGLEMENT_MANAGER_DEFAULTS = {
    "default_bell_variant": "phi_plus",
    "max_qubits": 20,
    "entropy_base": 2,                   # log base for entropy computation
    "witness_decomposition": "pauli",    # or "stabilizer"
    "purification_protocol": "BBPSSW",
    "purification_target_fidelity": 0.99,
    "purification_max_rounds": 10,
    "negativity_tolerance": 1e-10,       # below this, treat as zero
    "spectrum_truncation": 1e-12,        # eigenvalue cutoff
}
```

---

## Metrics & Monitoring

| Metric | Type | Description |
|---|---|---|
| `states_prepared_total` | Counter | Total entangled states generated |
| `entanglement_entropy_histogram` | Histogram | Distribution of von Neumann entropies |
| `witness_evaluations_total` | Counter | Total witness evaluations |
| `witness_detection_rate` | Gauge | Fraction of evaluated states certified as entangled |
| `purification_success_rate` | Gauge | Success probability of last distillation run |
| `purification_fidelity_gain` | Gauge | F_output − F_input of last distillation |
| `max_entangled_qubits` | Gauge | Largest genuinely entangled subsystem detected |

---

## Testing Strategy

1. **Bell state verification** — prepare each of the four Bell states and verify statevector matches expected form; confirm concurrence = 1.0.
2. **GHZ/W state correctness** — prepare GHZ(n) and W(n) for n ∈ {3, 4, 5}; verify entanglement entropy, fidelity to ideal.
3. **Entanglement measures** — for a known Werner state ρ = p|Φ⁺⟩⟨Φ⁺| + (1−p)I/4, verify concurrence = max(0, (3p−1)/2) and negativity matches analytic formula.
4. **Witness correctness** — construct a witness for |Φ⁺⟩; verify ⟨W⟩ < 0 on |Φ⁺⟩ and ⟨W⟩ ≥ 0 on a random separable state.
5. **Purification** — start with noisy Bell pairs (F=0.8); run BBPSSW for 3 rounds; confirm output fidelity > 0.95.
6. **Separability detection** — verify that product states yield is_entangled = False and all entanglement measures ≈ 0.
7. **Entanglement spectrum** — compute Schmidt decomposition of a 4-qubit state; verify eigenvalues sum to 1 and match expected values.
8. **Integration tests** — prepare a GHZ state via QuantumCircuitBuilder → analyse via EntanglementManager → verify entanglement entropy = 1.0 for equal bipartition.

---

## References

- Horodecki, R., Horodecki, P., Horodecki, M. & Horodecki, K. (2009). Quantum entanglement. *Reviews of Modern Physics*, 81, 865–942.
- Plenio, M. B. & Virmani, S. (2007). An introduction to entanglement measures. *Quantum Information & Computation*, 7, 1–51.
- Terhal, B. M. (2002). Detecting quantum entanglement. *Theoretical Computer Science*, 287, 313–335.
- Wootters, W. K. (1998). Entanglement of Formation of an Arbitrary State of Two Qubits. *Physical Review Letters*, 80, 2245.
- Bennett, C. H. et al. (1996). Purification of Noisy Entanglement and Faithful Teleportation via Noisy Channels. *Physical Review Letters*, 76, 722.
- Gühne, O. & Tóth, G. (2009). Entanglement detection. *Physics Reports*, 474, 1–75.
- Meyer, D. A. & Wallach, N. R. (2002). Global entanglement in multiparticle systems. *Journal of Mathematical Physics*, 43, 4273.
