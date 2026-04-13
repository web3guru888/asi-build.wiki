# Phase 35.2 — Variational Optimizer

> **Sub-phase**: 35.2 of 35 · **Status**: 📐 Specified
> **Depends on**: Phase 35.1 (Quantum Circuit Builder)
> **Unlocks**: Phase 35.5 (Quantum-Classical Orchestrator)

---

## Overview

The **VariationalOptimizer** implements the classical outer loop of variational quantum algorithms (VQAs). In the hybrid quantum-classical paradigm, a parameterised quantum circuit (ansatz) is executed on a quantum backend to evaluate a cost function, and a classical optimiser updates the circuit parameters to minimise that cost. This module encapsulates the full optimisation loop — gradient estimation, parameter update, convergence checking, and barren-plateau diagnostics — while remaining agnostic to the specific ansatz (provided by the QuantumCircuitBuilder) and the specific cost function (provided by the caller).

Two flagship algorithms are supported out of the box:
- **VQE** (Variational Quantum Eigensolver) — finds the ground-state energy of a Hamiltonian by minimising ⟨ψ(θ)|H|ψ(θ)⟩.
- **QAOA** (Quantum Approximate Optimization Algorithm) — approximately solves combinatorial optimisation problems by alternating problem and mixer unitaries.

The module also provides first-class support for **gradient estimation** on quantum hardware (parameter-shift rule, finite differences) and advanced classical optimisers including quantum natural gradient (QNG).

---

## Architecture

```
┌────────────────────────────────────────────────┐
│              VariationalOptimizer               │
│                                                 │
│  ┌──────────────┐    ┌──────────────────────┐   │
│  │  Cost Function│    │  Gradient Estimator  │   │
│  │  Evaluator    │    │  (param-shift / FD)  │   │
│  └──────┬───────┘    └──────────┬───────────┘   │
│         │                       │                │
│         ▼                       ▼                │
│  ┌──────────────────────────────────────────┐   │
│  │         Classical Optimiser Engine        │   │
│  │  (COBYLA / L-BFGS-B / SPSA / Adam / QNG) │   │
│  └──────────────────┬───────────────────────┘   │
│                     ▼                            │
│  ┌──────────────────────────────────────────┐   │
│  │       Convergence & Plateau Monitor       │   │
│  └──────────────────────────────────────────┘   │
└────────────────────────────────────────────────┘
         ▲                           │
         │    parameter updates      ▼
   QuantumCircuitBuilder ←──── SimulationResult
```

---

## Core Components (Dataclasses)

### `OptimizationConfig` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `algorithm` | `Literal["vqe", "qaoa", "custom"]` | Variational algorithm type |
| `optimizer` | `str` | Classical optimiser name (`"cobyla"`, `"l-bfgs-b"`, `"spsa"`, `"adam"`, `"qng"`) |
| `max_iterations` | `int` | Maximum optimisation iterations |
| `convergence_tol` | `float` | Cost function convergence tolerance |
| `gradient_method` | `Literal["parameter_shift", "finite_difference", "spsa_approx", "analytic"]` | Gradient estimation strategy |
| `learning_rate` | `float` | Initial learning rate (for Adam / SPSA) |
| `shots_per_eval` | `int` | Number of shots per circuit evaluation |
| `plateau_window` | `int` | Rolling window size for barren-plateau detection |
| `plateau_threshold` | `float` | Variance threshold below which a plateau is flagged |

### `VariationalResult` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `optimal_parameters` | `np.ndarray` | Best parameter vector found |
| `optimal_cost` | `float` | Minimum cost function value achieved |
| `num_iterations` | `int` | Total iterations executed |
| `num_circuit_evaluations` | `int` | Total quantum circuit evaluations |
| `cost_history` | `tuple[float, ...]` | Cost value at each iteration |
| `converged` | `bool` | Whether convergence criterion was met |
| `wall_time_seconds` | `float` | Total wall-clock optimisation time |
| `plateau_detected` | `bool` | Whether a barren plateau was detected |

### `GradientEstimate` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `gradient_vector` | `np.ndarray` | Estimated gradient ∂C/∂θᵢ for each parameter |
| `variance` | `np.ndarray` | Per-component gradient variance (from shot noise) |
| `num_evaluations` | `int` | Circuit evaluations consumed for this estimate |
| `method` | `str` | Gradient method used |

### `BarrenPlateauDiagnostic` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `gradient_variance` | `float` | Variance of gradient components over recent window |
| `cost_variance` | `float` | Variance of cost function over recent window |
| `effective_dimension` | `float` | Estimated effective parameter-space dimensionality |
| `is_plateau` | `bool` | Whether current landscape appears to be a barren plateau |
| `recommended_action` | `str` | Suggested mitigation (`"reduce_depth"`, `"layer_wise_training"`, `"identity_init"`) |

---

## Protocol Interface

```python
@runtime_checkable
class VariationalOptimizerProtocol(Protocol):
    def configure(self, config: OptimizationConfig) -> None: ...
    def run_vqe(self, hamiltonian: Any, ansatz: QuantumCircuit,
                initial_params: np.ndarray) -> VariationalResult: ...
    def run_qaoa(self, cost_hamiltonian: Any, p: int,
                 initial_params: Optional[np.ndarray] = None) -> VariationalResult: ...
    def estimate_gradient(self, circuit: QuantumCircuit, params: np.ndarray,
                          cost_fn: Callable) -> GradientEstimate: ...
    def diagnose_plateau(self, cost_history: Sequence[float],
                         gradient_history: Sequence[np.ndarray]) -> BarrenPlateauDiagnostic: ...
    def step(self, params: np.ndarray, gradient: np.ndarray) -> np.ndarray: ...
```

---

## Algorithms & Methods

### VQE (Variational Quantum Eigensolver)
The VQE loop proceeds as:
1. Prepare ansatz |ψ(θ)⟩ via the QuantumCircuitBuilder.
2. Measure expectation value ⟨ψ(θ)|H|ψ(θ)⟩ by decomposing H into a weighted sum of Pauli strings and measuring each term.
3. Estimate gradient ∇θ⟨H⟩ using the selected gradient method.
4. Update θ via the classical optimiser.
5. Repeat until convergence or max iterations.

Hamiltonian grouping uses **qubit-wise commutativity** to minimise the number of distinct measurement circuits (Kandala et al. 2017).

### QAOA (Quantum Approximate Optimization Algorithm)
For a p-layer QAOA:
1. Encode the cost function C(z) as a diagonal Hamiltonian Hc.
2. Build the circuit: |+⟩⊗ⁿ → [e^{-iγₖHc} · e^{-iβₖHm}]_{k=1..p}.
3. Optimise the 2p parameters (γ₁…γₚ, β₁…βₚ) to maximise ⟨C⟩.

Supports **INTERP** parameter initialisation (Zhou et al. 2020) for warm-starting higher-p from lower-p solutions.

### Gradient Estimation
| Method | Circuit Overhead | Accuracy | Notes |
|---|---|---|---|
| Parameter-shift rule | 2 evals per parameter | Exact (infinite shots) | Requires gates with ±π/2 shift generators |
| Finite difference | 2 evals per parameter | O(ε) bias | Works for arbitrary gates |
| SPSA approximation | 2 evals total | High variance | Scales O(1) with parameter count |
| Quantum natural gradient | + Fubini-Study metric | Best convergence | Requires metric tensor estimation |

### Barren Plateau Detection
- Track rolling variance of gradient components over a configurable window.
- If variance decays exponentially with circuit depth (McClean et al. 2018), flag `is_plateau = True`.
- Recommended mitigations: identity-block initialisation (Grant et al. 2019), layer-wise training, shallow ansatz warm-starting.

---

## Integration Points

- **Phase 35.1 (QuantumCircuitBuilder)** — constructs and modifies parameterised circuits for each optimisation step.
- **Phase 35.3 (QuantumFeatureMap)** — variational training of quantum kernel parameters.
- **Phase 35.5 (QuantumClassicalOrchestrator)** — the orchestrator delegates optimisation loops to this module.
- **Phase 20 (ReasoningOrchestrator)** — optimisation results can feed back into the reasoning pipeline for quantum-enhanced inference.

---

## Configuration

```python
VARIATIONAL_OPTIMIZER_DEFAULTS = {
    "algorithm": "vqe",
    "optimizer": "cobyla",
    "max_iterations": 500,
    "convergence_tol": 1e-6,
    "gradient_method": "parameter_shift",
    "learning_rate": 0.01,
    "shots_per_eval": 4096,
    "plateau_window": 20,
    "plateau_threshold": 1e-8,
    "hamiltonian_grouping": "qwc",    # qubit-wise commuting
    "qaoa_init_strategy": "interp",
    "parameter_bounds": None,
}
```

---

## Metrics & Monitoring

| Metric | Type | Description |
|---|---|---|
| `optimisation_runs_total` | Counter | Total VQE/QAOA runs completed |
| `iterations_per_run` | Histogram | Iterations to convergence |
| `circuit_evaluations_total` | Counter | Cumulative quantum circuit evaluations |
| `optimal_cost_value` | Gauge | Best cost achieved in current/last run |
| `gradient_variance` | Gauge | Current gradient variance (plateau indicator) |
| `convergence_rate` | Gauge | Cost improvement per iteration (moving average) |
| `wall_time_seconds` | Histogram | Total optimisation wall time |

---

## Testing Strategy

1. **Unit tests** — verify parameter-shift gradient matches analytic gradient for simple circuits (single RY gate + Z measurement).
2. **VQE correctness** — compute ground-state energy of H₂ at equilibrium bond length; compare to exact diagonalisation (tolerance < 1 mHa).
3. **QAOA correctness** — solve MaxCut on a 4-node graph with p=1; verify optimal parameters match known values.
4. **Optimiser convergence** — ensure each classical optimiser (COBYLA, L-BFGS-B, SPSA, Adam) converges on a simple quadratic cost landscape.
5. **Plateau detection** — construct a deep random circuit known to exhibit barren plateaus; verify diagnostic correctly flags the condition.
6. **Shot noise robustness** — run VQE with varying shot counts; confirm cost estimate variance scales as O(1/shots).
7. **Integration tests** — full VQE pipeline: QuantumCircuitBuilder creates ansatz → VariationalOptimizer finds ground state → result validated against exact solver.

---

## References

- Peruzzo, A. et al. (2014). A variational eigenvalue solver on a photonic quantum processor. *Nature Communications*, 5, 4213.
- Farhi, E., Goldstone, J. & Gutmann, S. (2014). A Quantum Approximate Optimization Algorithm. *arXiv:1411.4028*.
- McClean, J. R. et al. (2018). Barren plateaus in quantum neural network training landscapes. *Nature Communications*, 9, 4812.
- Stokes, J. et al. (2020). Quantum Natural Gradient. *Quantum*, 4, 269.
- Kandala, A. et al. (2017). Hardware-efficient variational quantum eigensolver for small molecules. *Nature*, 549, 242–246.
- Zhou, L. et al. (2020). Quantum Approximate Optimization Algorithm: Performance, Mechanism, and Implementation on Near-Term Devices. *Physical Review X*, 10, 021067.
- Grant, E. et al. (2019). An initialization strategy for addressing barren plateaus in parametrized quantum circuits. *Quantum*, 3, 214.
