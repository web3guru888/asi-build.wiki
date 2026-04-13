# Phase 35.3 — Quantum Feature Map

> **Sub-phase**: 35.3 of 35 · **Status**: 📐 Specified
> **Depends on**: Phase 35.1 (Quantum Circuit Builder)
> **Unlocks**: Phase 35.5 (Quantum-Classical Orchestrator)

---

## Overview

The **QuantumFeatureMap** module implements quantum kernel methods and data-encoding strategies that map classical data vectors into quantum Hilbert space. In quantum machine learning, the feature map is the critical bridge between classical input data and quantum computational advantage — it determines whether a quantum kernel can outperform classical kernels on a given learning task.

This module provides multiple encoding schemes (amplitude, angle, IQP), quantum kernel estimation routines (fidelity-based and projected), and expressibility diagnostics that quantify how well a feature map explores the Hilbert space. The feature map circuits are constructed via the QuantumCircuitBuilder (Phase 35.1) and can be optimised variationally through the VariationalOptimizer (Phase 35.2).

A central design goal is **provable separation**: the module includes tools to evaluate whether a given feature map + dataset combination yields a quantum kernel that is classically hard to simulate, following the framework of Huang et al. (2021) for assessing quantum advantage in kernel methods.

---

## Architecture

```
┌───────────────────────────────────────────────┐
│             QuantumFeatureMap                   │
│                                                 │
│  ┌────────────────┐   ┌─────────────────────┐  │
│  │ Encoding Schemes│   │ Kernel Estimator    │  │
│  │ (Amp/Angle/IQP)│   │ (Fidelity/Projected)│  │
│  └───────┬────────┘   └──────────┬──────────┘  │
│          │                       │               │
│          ▼                       ▼               │
│  ┌──────────────────────────────────────────┐   │
│  │    Expressibility & Entangling Capacity   │   │
│  │            Diagnostic Engine              │   │
│  └──────────────────────────────────────────┘   │
│          │                                       │
│          ▼                                       │
│  ┌──────────────────────────────────────────┐   │
│  │     QuantumCircuitBuilder (Phase 35.1)    │   │
│  └──────────────────────────────────────────┘   │
└───────────────────────────────────────────────┘
```

---

## Core Components (Dataclasses)

### `FeatureMapConfig` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `encoding` | `Literal["amplitude", "angle", "iqp", "data_reuploading"]` | Encoding strategy |
| `num_qubits` | `int` | Number of qubits in the feature map circuit |
| `depth` | `int` | Number of repetition layers |
| `entangling_map` | `Optional[list[tuple[int, int]]]` | Custom entangling connectivity (default: linear) |
| `data_scaling` | `float` | Scaling factor applied to input features before encoding |
| `trainable_params` | `bool` | Whether the feature map has trainable (variational) parameters |

### `EncodedState` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `circuit` | `QuantumCircuit` | The compiled encoding circuit for a specific input |
| `input_vector` | `np.ndarray` | Original classical input data |
| `statevector` | `Optional[np.ndarray]` | Resulting quantum state (if computed) |
| `encoding_fidelity` | `float` | Fidelity of the encoded state to the target (for amplitude encoding) |

### `KernelMatrix` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `matrix` | `np.ndarray` | The n×n kernel (Gram) matrix K[i,j] = κ(xᵢ, xⱼ) |
| `method` | `Literal["fidelity", "projected"]` | Kernel estimation method used |
| `num_shots` | `int` | Shots per kernel entry |
| `condition_number` | `float` | Condition number of the kernel matrix |
| `trace` | `float` | Trace of the kernel matrix (sum of diagonal) |
| `is_positive_semidefinite` | `bool` | PSD verification result |

### `ExpressibilityScore` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `kl_divergence` | `float` | KL divergence from Haar-random distribution (lower = more expressible) |
| `entangling_capability` | `float` | Meyer-Wallach entangling measure (0 = product states, 1 = maximally entangled) |
| `effective_dimension` | `float` | Fisher-information-based effective dimensionality |
| `num_samples` | `int` | Number of random parameter samples used for estimation |

---

## Protocol Interface

```python
@runtime_checkable
class QuantumFeatureMapProtocol(Protocol):
    def configure(self, config: FeatureMapConfig) -> None: ...
    def encode(self, data: np.ndarray) -> EncodedState: ...
    def compute_kernel(self, X: np.ndarray, Y: Optional[np.ndarray] = None,
                       method: str = "fidelity") -> KernelMatrix: ...
    def expressibility(self, num_samples: int = 5000) -> ExpressibilityScore: ...
    def evaluate_advantage(self, X: np.ndarray, y: np.ndarray,
                           classical_kernel: str = "rbf") -> dict: ...
    def optimise_params(self, X: np.ndarray, y: np.ndarray,
                        optimizer: VariationalOptimizerProtocol) -> FeatureMapConfig: ...
```

**Methods**:
- `configure` — Set up the feature map with a given encoding scheme and parameters.
- `encode` — Map a single classical data vector x ∈ ℝᵈ to a quantum state |φ(x)⟩.
- `compute_kernel` — Compute the quantum kernel matrix K[i,j] = |⟨φ(xᵢ)|φ(xⱼ)⟩|² for datasets X (and optionally Y).
- `expressibility` — Estimate the feature map's expressibility and entangling capability via random sampling.
- `evaluate_advantage` — Compare quantum kernel classification accuracy against a classical baseline kernel (e.g., RBF) to assess potential quantum advantage.
- `optimise_params` — Variationally optimise trainable feature map parameters to maximise kernel-target alignment (Cristianini et al. 2001).

---

## Algorithms & Methods

### Encoding Schemes

**Amplitude Encoding**
Maps a normalised vector x ∈ ℝ^{2ⁿ} directly into the amplitudes of an n-qubit state: |φ(x)⟩ = Σᵢ xᵢ|i⟩. Requires O(2ⁿ) gates for arbitrary states but achieves exponential compression of data dimensionality.

**Angle Encoding**
Encodes each feature xᵢ as a rotation angle on qubit i: |φ(x)⟩ = ⊗ᵢ RY(xᵢ)|0⟩. Simple, requires n qubits for n features, O(n) depth. Extended with entangling layers for richer representations.

**IQP (Instantaneous Quantum Polynomial) Feature Map**
Applies diagonal ZZ interactions: U(x) = exp(i Σᵢⱼ xᵢxⱼ ZᵢZⱼ) · H⊗ⁿ, repeated d times. Provably hard to simulate classically under plausible complexity assumptions (Shepherd & Bremner 2009, Havlíček et al. 2019).

**Data Re-uploading**
Interleaves data-encoding layers with trainable variational layers: [U(θₖ) · S(x)]_{k=1..d}. Shown to be a universal approximator (Pérez-Salinas et al. 2020).

### Quantum Kernel Estimation

**Fidelity-based Kernel**
κ(xᵢ, xⱼ) = |⟨0|U†(xᵢ)U(xⱼ)|0⟩|². Estimated by preparing U(xⱼ)|0⟩, applying U†(xᵢ), and measuring probability of |0⟩⊗ⁿ. Requires O(1/ε²) shots per entry for precision ε.

**Projected Kernel**
κ(xᵢ, xⱼ) = exp(−γ · ||ρ(xᵢ) − ρ(xⱼ)||²) where ρ(x) is a vector of single-qubit reduced density matrices. Avoids the exponential concentration of fidelity kernels on many qubits (Huang et al. 2021).

### Expressibility & Entangling Capacity
- **Expressibility**: sample pairs of random parameters, compute state fidelities, build a histogram, and compute KL divergence from the Haar-random fidelity distribution (Sim et al. 2019).
- **Entangling capability**: compute the Meyer-Wallach measure Q = (2/n) Σᵢ (1 − Tr(ρᵢ²)) averaged over random parameters (Meyer & Wallach 2002).

---

## Integration Points

- **Phase 35.1 (QuantumCircuitBuilder)** — all encoding circuits are constructed via the builder's gate library and template system.
- **Phase 35.2 (VariationalOptimizer)** — trainable feature map parameters are optimised using the variational loop.
- **Phase 35.5 (QuantumClassicalOrchestrator)** — the orchestrator uses feature maps for quantum kernel classification tasks in its benchmark suite.
- **Phase 26 (KnowledgeOrchestrator)** — quantum kernels can enrich the knowledge graph with quantum-similarity edges.
- **Phase 22 (CreativeOrchestrator)** — quantum feature maps enable novel latent-space representations for creative generation.

---

## Configuration

```python
QUANTUM_FEATURE_MAP_DEFAULTS = {
    "encoding": "iqp",
    "num_qubits": 8,
    "depth": 2,
    "entangling_map": None,         # None → linear connectivity
    "data_scaling": 1.0,
    "trainable_params": False,
    "kernel_method": "fidelity",
    "kernel_shots": 8192,
    "expressibility_samples": 5000,
    "advantage_baseline": "rbf",
}
```

---

## Metrics & Monitoring

| Metric | Type | Description |
|---|---|---|
| `encodings_total` | Counter | Total data points encoded |
| `kernel_evaluations_total` | Counter | Total kernel matrix computations |
| `kernel_condition_number` | Gauge | Condition number of last computed kernel |
| `expressibility_kl` | Gauge | Current feature map expressibility (KL divergence) |
| `entangling_capability` | Gauge | Meyer-Wallach entangling measure |
| `kernel_classification_accuracy` | Gauge | SVM accuracy using quantum kernel |
| `quantum_vs_classical_gap` | Gauge | Accuracy difference: quantum kernel − classical kernel |

---

## Testing Strategy

1. **Encoding correctness** — verify amplitude encoding produces the correct statevector; verify angle encoding maps known inputs to expected states.
2. **Kernel symmetry** — confirm K[i,j] = K[j,i] and K[i,i] = 1.0 (fidelity kernel) for all test inputs.
3. **PSD verification** — assert all eigenvalues of the kernel matrix are non-negative.
4. **Expressibility benchmark** — confirm that a deep IQP feature map has lower KL divergence (higher expressibility) than a single-layer angle encoding.
5. **Kernel SVM** — train a quantum-kernel SVM on a synthetic dataset (e.g., concentric circles) and verify accuracy ≥ 90%.
6. **Projected kernel** — verify projected kernel avoids exponential concentration on 10+ qubit feature maps where fidelity kernel degrades.
7. **Integration tests** — full pipeline: encode data → compute kernel → train SVM → predict; compare against classical RBF kernel.

---

## References

- Havlíček, V. et al. (2019). Supervised learning with quantum-enhanced feature spaces. *Nature*, 567, 209–212.
- Schuld, M. & Killoran, N. (2019). Quantum Machine Learning in Feature Hilbert Spaces. *Physical Review Letters*, 122, 040504.
- Huang, H.-Y. et al. (2021). Power of data in quantum machine learning. *Nature Communications*, 12, 2631.
- Sim, S., Johnson, P. D. & Aspuru-Guzik, A. (2019). Expressibility and Entangling Capability of Parameterized Quantum Circuits. *Advanced Quantum Technologies*, 2, 1900070.
- Pérez-Salinas, A. et al. (2020). Data re-uploading for a universal quantum classifier. *Quantum*, 4, 226.
- Shepherd, D. & Bremner, M. J. (2009). Temporally unstructured quantum computation. *Proceedings of the Royal Society A*, 465, 1413–1439.
