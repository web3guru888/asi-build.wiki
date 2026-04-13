# Phase 35.5 — Quantum-Classical Orchestrator

> **Sub-phase**: 35.5 of 35 · **Status**: 📐 Specified · **🎉 PHASE 35 CAPSTONE**
> **Depends on**: Phase 35.1 (Quantum Circuit Builder), 35.2 (Variational Optimizer), 35.3 (Quantum Feature Map), 35.4 (Entanglement Manager)
> **Integrates with**: Phase 8 (CognitiveCycle), Phase 5 (Blackboard)

---

## Overview

The **QuantumClassicalOrchestrator** is the Phase 35 capstone component that unifies all quantum sub-modules into a coherent hybrid quantum-classical computing pipeline. It manages the end-to-end workflow of hybrid algorithms: compiling quantum circuits, allocating qubits, routing circuits to backends, executing variational loops, and benchmarking quantum advantage.

The orchestrator's central insight is that near-term quantum computing is **hybrid by necessity** — quantum processors handle only specific computational kernels (e.g., state preparation, kernel evaluation, gradient estimation) while classical processors manage data preprocessing, optimisation, and post-processing. This module provides the glue that makes the handoff seamless: a single `HybridPipeline` configuration describes the full computation, and the orchestrator handles circuit compilation, qubit mapping, noise-aware routing, and result aggregation automatically.

Three benchmark tasks are built in to validate quantum advantage claims:
1. **MaxCut** — QAOA on random graphs (combinatorial optimisation).
2. **H₂ ground state** — VQE molecular simulation (quantum chemistry).
3. **Quantum kernel classification** — quantum SVM on synthetic datasets (machine learning).

Each benchmark includes both quantum and classical baselines, with rigorous statistical comparison.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│              QuantumClassicalOrchestrator                 │
│                                                           │
│  ┌─────────────────────────────────────────────────┐     │
│  │              HybridPipeline Controller            │     │
│  └───────────┬──────────────┬──────────────┬────────┘     │
│              │              │              │               │
│      ┌───────▼──────┐ ┌────▼─────┐ ┌──────▼──────┐      │
│      │ Qubit        │ │ Circuit  │ │ Result      │      │
│      │ Allocator &  │ │ Router & │ │ Aggregator  │      │
│      │ Mapper       │ │ Scheduler│ │ & Validator │      │
│      └───────┬──────┘ └────┬─────┘ └──────┬──────┘      │
│              │              │              │               │
│  ┌───────────▼──────────────▼──────────────▼───────────┐ │
│  │           Sub-Module Integration Layer               │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │ │
│  │  │ Circuit  │ │Variation-│ │ Feature  │ │Entangle│ │ │
│  │  │ Builder  │ │al Optim. │ │ Map      │ │ Mgr    │ │ │
│  │  │ (35.1)   │ │ (35.2)   │ │ (35.3)   │ │ (35.4) │ │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────┘ │ │
│  └─────────────────────────────────────────────────────┘ │
│              │                                            │
│  ┌───────────▼─────────────────────────────────────────┐ │
│  │     Benchmark Suite & Advantage Estimator            │ │
│  └─────────────────────────────────────────────────────┘ │
│              │                                            │
│  ┌───────────▼─────────────────────────────────────────┐ │
│  │     CognitiveCycle & Blackboard Integration          │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## Core Components (Dataclasses)

### `HybridPipeline` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `name` | `str` | Pipeline identifier |
| `quantum_backend` | `str` | Target backend (`"statevector"`, `"density_matrix"`, `"shots"`, `"hardware"`) |
| `classical_backend` | `str` | Classical compute target (`"cpu"`, `"gpu"`) |
| `circuit_builder` | `QuantumCircuitBuilderProtocol` | Circuit construction module |
| `optimizer` | `VariationalOptimizerProtocol` | Variational optimisation module |
| `feature_map` | `Optional[QuantumFeatureMapProtocol]` | Feature map (for ML tasks) |
| `entanglement_mgr` | `EntanglementManagerProtocol` | Entanglement analysis module |
| `noise_model` | `Optional[NoiseModel]` | Noise model for realistic simulation |
| `shots` | `int` | Default shots per circuit execution |

### `QubitAllocation` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `logical_qubits` | `int` | Number of logical qubits requested |
| `physical_qubits` | `int` | Number of physical qubits allocated |
| `mapping` | `dict[int, int]` | Logical → physical qubit mapping |
| `connectivity` | `list[tuple[int, int]]` | Physical qubit connectivity graph |
| `overhead_ratio` | `float` | physical / logical qubit ratio |

### `RoutingPlan` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `initial_layout` | `dict[int, int]` | Starting logical → physical mapping |
| `swap_layers` | `list[list[tuple[int, int]]]` | SWAP gates inserted per layer for routing |
| `total_swaps` | `int` | Total SWAP gates added |
| `routed_circuit` | `QuantumCircuit` | Circuit after routing/mapping |
| `depth_overhead` | `int` | Additional depth from routing |

### `BenchmarkResult` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `task` | `str` | Benchmark name (`"maxcut"`, `"h2_ground_state"`, `"kernel_classification"`) |
| `quantum_result` | `float` | Quantum algorithm result (energy, cut value, accuracy) |
| `classical_result` | `float` | Classical baseline result |
| `quantum_time_ms` | `float` | Quantum pipeline wall time |
| `classical_time_ms` | `float` | Classical baseline wall time |
| `circuit_depth` | `int` | Depth of the quantum circuit used |
| `num_qubits` | `int` | Qubits used |
| `num_circuit_evaluations` | `int` | Total circuit evaluations |
| `approximation_ratio` | `Optional[float]` | Quantum result / optimal result (for optimisation tasks) |

### `AdvantageEstimate` (frozen dataclass)
| Field | Type | Description |
|---|---|---|
| `task` | `str` | Benchmark task name |
| `quantum_advantage_detected` | `bool` | Whether quantum outperformed classical baseline |
| `quality_gap` | `float` | (quantum result − classical result) / classical result |
| `speedup_factor` | `Optional[float]` | classical time / quantum time (if applicable) |
| `statistical_significance` | `float` | p-value from paired statistical test |
| `confidence_interval` | `tuple[float, float]` | 95% CI for the quality gap |
| `caveats` | `list[str]` | Methodological caveats (e.g., `"simulator only"`, `"small instance"`) |

---

## Protocol Interface

```python
@runtime_checkable
class QuantumClassicalOrchestratorProtocol(Protocol):
    def create_pipeline(self, config: dict) -> HybridPipeline: ...
    def allocate_qubits(self, num_logical: int,
                        connectivity: Optional[list] = None) -> QubitAllocation: ...
    def route_circuit(self, circuit: QuantumCircuit,
                      allocation: QubitAllocation) -> RoutingPlan: ...
    def run_hybrid(self, pipeline: HybridPipeline, task: str,
                   **kwargs) -> Any: ...
    def benchmark(self, tasks: list[str] = None) -> list[BenchmarkResult]: ...
    def estimate_advantage(self, benchmark: BenchmarkResult) -> AdvantageEstimate: ...
    def integrate_with_blackboard(self, pipeline: HybridPipeline,
                                  blackboard: Any) -> None: ...
    def get_pipeline_status(self) -> dict: ...
```

**Methods**:
- `create_pipeline` — Instantiate a HybridPipeline from configuration, wiring up all Phase 35 sub-modules.
- `allocate_qubits` — Determine the logical-to-physical qubit mapping for a given circuit, respecting hardware connectivity constraints.
- `route_circuit` — Insert SWAP gates to satisfy connectivity constraints while minimising depth overhead. Uses the SABRE algorithm (Li et al. 2019).
- `run_hybrid` — Execute a hybrid quantum-classical task: VQE, QAOA, quantum kernel SVM, or a custom pipeline.
- `benchmark` — Run the built-in benchmark suite (MaxCut, H₂, kernel classification) with both quantum and classical methods.
- `estimate_advantage` — Statistically analyse benchmark results to assess quantum advantage claims.
- `integrate_with_blackboard` — Register the pipeline as a Blackboard module so quantum computations can participate in the CognitiveCycle.
- `get_pipeline_status` — Return current pipeline state, active backends, resource utilisation.

---

## Algorithms & Methods

### Hybrid Training Loop
The core execution model for variational algorithms:
1. **Circuit construction** (QuantumCircuitBuilder) — build parameterised ansatz.
2. **Qubit allocation & routing** — map logical qubits to physical layout.
3. **Quantum forward pass** — execute circuit on backend, measure expectation values.
4. **Gradient estimation** (VariationalOptimizer) — compute ∇θ C(θ) via parameter-shift rule.
5. **Classical backpropagation** — update parameters using classical optimiser.
6. **Convergence check** — evaluate stopping criteria, barren-plateau diagnostics.
7. **Entanglement monitoring** (EntanglementManager) — track circuit entanglement as a diagnostic.

### Qubit Allocation & Circuit Routing
- **Greedy allocation**: assign logical qubits to physical qubits maximising connectivity overlap with the circuit's interaction graph.
- **SABRE routing** (Li et al. 2019): iterative look-ahead heuristic that inserts SWAP gates to satisfy two-qubit gate connectivity requirements while minimising total depth.
- **Noise-aware routing**: prefer physical qubits with lower error rates (when hardware noise profiles are available).

### Benchmark Suite

**MaxCut (QAOA)**
- Generate random d-regular graphs (n=8,12,16,20 nodes).
- Run QAOA with p=1,2,3 layers.
- Classical baseline: Goemans-Williamson SDP relaxation.
- Report approximation ratio C_QAOA / C_optimal.

**H₂ Ground State (VQE)**
- Compute H₂ ground-state energy at bond lengths 0.2–2.5 Å.
- Ansatz: UCCSD (Unitary Coupled Cluster Singles and Doubles) on 4 qubits.
- Classical baseline: exact diagonalisation (FCI).
- Report energy error in milliHartree.

**Quantum Kernel Classification**
- Datasets: concentric circles, moons, synthetic linearly-non-separable data.
- Quantum: IQP feature map + fidelity kernel + SVM (Phase 35.3).
- Classical: RBF kernel + SVM.
- Report classification accuracy with 5-fold cross-validation.

### Quantum Advantage Estimation
- Paired t-test or Wilcoxon signed-rank test comparing quantum vs. classical results across multiple problem instances.
- Report p-value, effect size (Cohen's d), and 95% confidence interval.
- Explicit caveats: simulator vs. hardware, instance size, noise model assumptions.

---

## Integration Points

- **Phase 35.1–35.4** — all Phase 35 sub-modules are integrated as pipeline components.
- **Phase 8 (CognitiveCycle)** — quantum pipelines register as cycle modules, enabling quantum-enhanced cognitive processing.
- **Phase 5 (Blackboard)** — quantum computation results are posted as Blackboard entries for consumption by other cognitive modules.
- **Phase 20 (ReasoningOrchestrator)** — quantum-enhanced reasoning via VQE-based energy minimisation for constraint satisfaction.
- **Phase 26 (KnowledgeOrchestrator)** — quantum kernel similarity enriches the knowledge graph.
- **Phase 34 (NeuromorphicOrchestrator)** — quantum-neuromorphic hybrid modes: quantum circuits pre-process inputs for spiking networks.

---

## Configuration

```python
QUANTUM_CLASSICAL_ORCHESTRATOR_DEFAULTS = {
    "quantum_backend": "statevector",
    "classical_backend": "cpu",
    "default_shots": 4096,
    "noise_model": None,
    "routing_algorithm": "sabre",
    "allocation_strategy": "greedy",
    "benchmark_tasks": ["maxcut", "h2_ground_state", "kernel_classification"],
    "benchmark_sizes": {"maxcut": [8, 12, 16], "h2_bonds": 10, "kernel_samples": 200},
    "advantage_significance_level": 0.05,
    "blackboard_integration": True,
    "max_pipeline_qubits": 30,
    "circuit_cache_enabled": True,
}
```

---

## Metrics & Monitoring

| Metric | Type | Description |
|---|---|---|
| `pipelines_created_total` | Counter | Total hybrid pipelines instantiated |
| `hybrid_runs_total` | Counter | Total hybrid algorithm executions |
| `benchmark_runs_total` | Counter | Total benchmark suite runs |
| `quantum_circuit_evaluations` | Counter | Cumulative circuit evaluations across all pipelines |
| `routing_swap_overhead` | Histogram | SWAP gates added per circuit routing |
| `qubit_utilisation` | Gauge | Fraction of allocated qubits actively used |
| `advantage_detected_rate` | Gauge | Fraction of benchmarks showing quantum advantage |
| `pipeline_wall_time_seconds` | Histogram | End-to-end pipeline execution time |
| `maxcut_approximation_ratio` | Gauge | Best QAOA approximation ratio achieved |
| `vqe_energy_error_mhartree` | Gauge | VQE energy error vs. exact result |
| `kernel_accuracy` | Gauge | Quantum kernel classification accuracy |

---

## Testing Strategy

1. **Pipeline construction** — verify that `create_pipeline` correctly wires all sub-modules and the pipeline is functional.
2. **Qubit allocation** — test allocation on circuits with various interaction graphs; verify all two-qubit gates are satisfiable on the allocated connectivity.
3. **Routing correctness** — route a circuit and verify the routed circuit produces the same statevector as the original (up to qubit relabelling).
4. **MaxCut benchmark** — run QAOA on a known 4-node graph; verify the optimal cut is found at p=1.
5. **H₂ VQE** — compute H₂ ground-state energy at 0.735 Å; verify error < 5 mHa compared to FCI.
6. **Kernel classification** — train quantum kernel SVM on concentric circles; verify accuracy ≥ 85%.
7. **Advantage estimation** — run benchmark with known results; verify statistical test correctly reports significance (or lack thereof).
8. **Blackboard integration** — register pipeline with Blackboard; verify results are posted as entries and accessible to other modules.
9. **End-to-end** — full pipeline from raw data → feature encoding → quantum circuit → variational optimisation → result → Blackboard entry.
10. **Noise resilience** — run the full benchmark suite with and without noise; verify graceful degradation and correct fidelity reporting.

---

## References

- Bharti, K. et al. (2022). Noisy intermediate-scale quantum algorithms. *Reviews of Modern Physics*, 94, 015004.
- Cerezo, M. et al. (2021). Variational quantum algorithms. *Nature Reviews Physics*, 3, 625–644.
- Li, G., Ding, Y. & Xie, Y. (2019). Tackling the Qubit Mapping Problem for NISQ-Era Quantum Devices. *ASPLOS*, 1001–1014.
- Kandala, A. et al. (2017). Hardware-efficient variational quantum eigensolver for small molecules and quantum magnets. *Nature*, 549, 242–246.
- Goemans, M. X. & Williamson, D. P. (1995). Improved approximation algorithms for maximum cut and satisfiability problems using semidefinite programming. *JACM*, 42, 1115–1145.
- Romero, J. et al. (2018). Strategies for quantum computing molecular energies using the unitary coupled cluster ansatz. *Quantum Science and Technology*, 4, 014008.
