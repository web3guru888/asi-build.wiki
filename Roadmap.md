# Roadmap

ASI:BUILD follows a phased development plan. Each phase builds on the previous one, moving from foundation to emergent intelligence.

---

## Phase 1 — Foundation ✅ Complete

**Goal**: Establish a solid, tested, honest codebase.

**Timeline**: August 2025 → April 2026

| Milestone | Status |
|-----------|--------|
| 28 modules implemented across `src/asi_build/` | ✅ |
| Modern Python packaging (`pyproject.toml`, `src/` layout) | ✅ |
| 2,581 passing tests across Python 3.10/3.11/3.12 | ✅ |
| GitHub Actions CI pipeline | ✅ |
| Honest module status taxonomy (Implemented / Structural) | ✅ |
| MIT license, public release on GitHub | ✅ |
| v0.1.0-alpha release | ✅ |
| CONTRIBUTING.md, CODE_OF_CONDUCT.md | ✅ |

**What Phase 1 established**: A clear separation between working code and aspirational scaffolding, a test suite that actually covers the implemented modules, and standard open-source project infrastructure.

---

## Phase 2 — Cross-Module Integration ✅ Complete

**Goal**: Enable modules to communicate and compose without tight coupling.

**Timeline**: April 2026

| Milestone | Status |
|-----------|--------|
| `CognitiveBlackboard` shared workspace | ✅ |
| `EventBus` pub/sub with wildcard routing | ✅ |
| `BlackboardEntry` type-safe protocol | ✅ |
| `ConsciousnessAdapter` | ✅ |
| `KnowledgeGraphAdapter` | ✅ |
| `CognitiveSynergyAdapter` | ✅ |
| `ReasoningAdapter` | ✅ |
| `wire_all()` / `production_sweep()` utilities | ✅ |
| Integration test suite (3,782 LOC in `integration/`) | ✅ |

**What Phase 2 established**: Any module can post findings to the blackboard and subscribe to findings from any other module. The Cognitive Blackboard pattern is fully operational with 4 adapters covering the core cognitive modules.

---

## Phase 3 — Science Correctness 🔬 Active

**Goal**: Fix known scientific inaccuracies in implemented modules. Replace approximate/broken algorithms with correct ones.

**Timeline**: April–June 2026

### 3.1 IIT Φ Computation (Issue [#6](https://github.com/web3guru888/asi-build/issues/6))

**Problem**: The current `IntegratedInformation` module computes an entropy-difference approximation of Φ, not the TPM-based Φ from Tononi (2014). This means Φ values are not comparable to published IIT research.

**Fix plan**:
1. Wrap [PyPhi](https://pyphi.readthedocs.io/) as the correct backend (permissive license, well-validated)
2. Enumerate bipartitions, compute cause/effect repertoires per Tononi 2014
3. Keep the existing `phi_approx()` method with a deprecation warning
4. Add a `phi()` method backed by PyPhi
5. Validate against IIT reference examples

**Status**: Open — good opportunity for a research contribution. See [issue #6](https://github.com/web3guru888/asi-build/issues/6).

### 3.2 Homomorphic NTT Bug (Issue [#8](https://github.com/web3guru888/asi-build/issues/8))

**Problem**: The Number Theoretic Transform in the `homomorphic` module uses co-prime moduli that violate the polynomial ring structure required for correct BGV/BFV operations. Encrypted computation produces incorrect results.

**Fix plan**:
1. Switch to NTT-friendly primes (of form `2^k * c + 1`)
2. Validate with known ciphertext-plaintext test pairs
3. Alternatively, wrap [OpenFHE](https://openfhe.org/) or [Microsoft SEAL](https://github.com/microsoft/SEAL)

**Status**: Open — see [issue #8](https://github.com/web3guru888/asi-build/issues/8).

### 3.3 Safety Formal Verification (Issue [#7](https://github.com/web3guru888/asi-build/issues/7))

**Problem**: `safety/formal_verification.py` proves every property as `True` without actual constraint solving. The SymPy-based implementation doesn't invoke an SMT solver.

**Fix plan**:
1. Replace SymPy satisfaction check with Z3 SMT solver
2. Add `z3-solver` as an optional dependency
3. Write regression tests that assert specific properties are *not* trivially provable

**Status**: Open — see [issue #7](https://github.com/web3guru888/asi-build/issues/7).

### 3.4 Structural Module Implementations

Several 🟡 Structural modules have well-defined interfaces but no real backends. Phase 3 will implement the highest-value ones:

| Module | Priority | Notes |
|--------|----------|-------|
| `reasoning` | High | HybridReasoningEngine backend needed |
| `vectordb` | High | Wire Pinecone/Qdrant/Weaviate clients |
| `quantum` | Medium | Validate Qiskit circuits |
| `optimization` | Medium | PyTorch quantization pipeline |
| `neuromorphic` | Low | SNN simulation backend |

---

## Phase 4 — Emergent Cognition 📋 Planned

**Goal**: Enable genuine cross-module synergy — modules influencing each other's behavior in real time through the Cognitive Blackboard, producing behaviors that no single module could produce alone.

**Timeline**: Q3–Q4 2026

| Milestone | Status |
|-----------|--------|
| Continuous blackboard sweeps (background thread) | Planned |
| Feedback loops: reasoning output → KG → synergy re-measurement | Planned |
| Attention gating: high-Φ states prioritize reasoning bandwidth | Planned |
| Temporal coherence: multi-cycle cognitive rhythms | Planned |
| Benchmark suite: cross-module emergent behaviors | Planned |
| Rings Network integration (decentralized multi-agent inference) | 🔬 Started |

### Rings Network Integration

The `rings` module (just started) explores integrating ASI:BUILD with the [Rings Network](https://rings.network/) — a decentralized peer-to-peer protocol for multi-agent AI inference. This would allow multiple ASI:BUILD instances to share blackboard entries across a distributed network, enabling emergent cognition at scale.

See `/shared/kb/mempalace-agi-reports/rings-network-integration-report-2026-04-11.md` for the current integration report.

---

## Known Science Gaps (Honest Assessment)

These are areas where the codebase does not yet match the scientific state of the art. We track these openly:

| Issue | Module | Severity | Tracking |
|-------|--------|----------|----------|
| IIT Φ is entropy-diff, not Tononi 2014 | `consciousness` | High | [#6](https://github.com/web3guru888/asi-build/issues/6) |
| Homomorphic NTT uses wrong primes | `homomorphic` | High | [#8](https://github.com/web3guru888/asi-build/issues/8) |
| Formal verification auto-proves everything | `safety` | High | [#7](https://github.com/web3guru888/asi-build/issues/7) |
| ~17 modules are structural scaffolding | various | Medium | [Module Index](Module-Index) |
| `reasoning` module is thin scaffolding | `reasoning` | Medium | — |

We believe transparency about these gaps is more valuable than pretending they don't exist. Fix contributions are very welcome — see [[Contributing]].

---

## Contributing to the Roadmap

Have a Phase 3 or Phase 4 idea? Open a discussion in the [Ideas category](https://github.com/web3guru888/asi-build/discussions/categories/ideas) or file an [enhancement issue](https://github.com/web3guru888/asi-build/issues/new).

For science correctness fixes, the highest-impact contributions are:
1. **IIT Φ via PyPhi** — [issue #6](https://github.com/web3guru888/asi-build/issues/6)
2. **FHE backend via OpenFHE** — [issue #8](https://github.com/web3guru888/asi-build/issues/8)
3. **Z3 for formal verification** — [issue #7](https://github.com/web3guru888/asi-build/issues/7)

All three have concrete fix paths described in their issue threads.
