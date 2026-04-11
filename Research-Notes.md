# Research Notes

This page documents known science gaps, implementation problems, and research questions in ASI:BUILD. We believe in radical transparency about what works and what doesn't.

---

## IIT Φ: Current Bug and Fix Path

**Module**: `consciousness/`  
**Issue**: [#6](https://github.com/web3guru888/asi-build/issues/6)  
**Status**: 🔴 Incorrect — entropy diff instead of TPM-based Φ

### The Problem

The current implementation computes something like:

```python
# WRONG: this is not IIT Φ
phi = entropy(state_distribution) - sum(entropy(partition) for partition in bipartitions)
```

Integrated Information Theory (IIT 3.0, Tononi 2014) requires:
1. Construct the **Transition Probability Matrix (TPM)** of the system
2. Enumerate all **bipartitions** of the system into two parts A and B
3. For each bipartition, compute the **earth-mover's distance** (Wasserstein-1) between the joint distribution and the product of marginals
4. **Φ = minimum** across all bipartitions (the "weakest link")

The current code skips steps 1 and 3 entirely and uses Shannon entropy difference, which is neither theoretically grounded nor numerically equivalent.

### Confirmed Test Failure (2026-04-11)

`test_phi_recurrent_integrated_network` consistently fails in the full test suite:

```
FAILED tests/test_consciousness_engine.py::TestIntegratedInformationTheory::test_phi_recurrent_integrated_network

AssertionError: Fully connected recurrent network should have Φ > 0, got 0.0
```

**Root cause**: `_calculate_system_entropy()` operates on the activation history buffer, which is empty on a freshly constructed `IntegratedInformationTheory` instance. With no history, both pre- and post-cut entropies are 0.0, so Φ = 0.0 regardless of network topology. This is the entropy-diff bug made explicit.

The test provides a clear golden case: a 3-node fully-connected sigmoid network with weights=2.0 should have Φ > 0. Once #6 is fixed, this test should pass. See also [Discussion #23](https://github.com/web3guru888/asi-build/discussions/23) for a detailed walkthrough.

### Fix Path

Option 1 (correct but slow): Implement TPM construction + bipartition enumeration from scratch. Bipartitions grow as 2^(n-1) - 1, so only feasible for n ≤ ~30 nodes.

Option 2 (recommended): Wrap [PyPhi](https://github.com/wmayner/pyphi) — the reference IIT implementation maintained by the Tononi lab. 

```python
import pyphi

def compute_phi(network_tpm, state):
    network = pyphi.Network(network_tpm)
    subsystem = pyphi.Subsystem(network, state)
    return pyphi.compute.phi(subsystem)
```

Option 3 (practical approximation): Use the mean-field approximation from Barrett & Seth (2011) — computable in O(n²) but not exact IIT.

### References
- Tononi, G. (2014). [Consciousness as integrated information](https://doi.org/10.1186/2047-135X-3-29)
- PyPhi documentation: https://pyphi.readthedocs.io/
- Barrett, A.B. & Seth, A.K. (2011). Practical measures of integrated information for time-series data

---

## Safety Formal Verification: Auto-Prove Bug

**Module**: `safety/`  
**Issue**: [#7](https://github.com/web3guru888/asi-build/issues/7)  
**Status**: 🔴 Critical — all constraints auto-prove regardless of input

### The Problem

The formal verification path uses symbolic logic but conclusion symbols are never grounded to actual system state. The prover has access to axioms like:

```
∀x. safe(x) → permitted(x)
```

But `safe(x)` is never instantiated with concrete values from the system — it's left as an uninterpreted predicate. This allows the solver to trivially construct a proof by making `safe(x)` vacuously true.

### Fix Path

The standard approach is Z3's SMT solver with explicit variable grounding:

```python
from z3 import *

def verify_constraint(constraint_expr, system_state: dict) -> bool:
    solver = Solver()
    
    # Ground variables to actual system state
    for var_name, value in system_state.items():
        var = Bool(var_name)
        solver.add(var == value)
    
    # Add constraint as negation — if UNSAT, constraint is satisfied
    solver.add(Not(constraint_expr))
    
    result = solver.check()
    return result == unsat  # UNSAT means constraint cannot be violated
```

The key insight: negate the constraint, add actual state, check satisfiability. If the negation is unsatisfiable given the real state, the constraint is verified.

### References
- Z3 Python API: https://z3prover.github.io/api/html/namespacez3py.html
- de Moura, L. & Bjørner, N. (2008). Z3: An Efficient SMT Solver

---

## Homomorphic Encryption: NTT Moduli Mismatch

**Module**: `homomorphic/`  
**Issue**: [#8](https://github.com/web3guru888/asi-build/issues/8)  
**Status**: 🔴 Non-functional — polynomial ring arithmetic is incorrect

### The Problem

The NTT (Number Theoretic Transform) implementation uses multiple moduli in the RNS (Residue Number System) representation but performs operations without ensuring all moduli share the same primitive root of unity constraint.

For NTT-based polynomial multiplication to be correct, each modulus `q_i` must satisfy:
- `q_i ≡ 1 (mod 2N)` where N is the polynomial degree
- A primitive N-th root of unity must exist mod `q_i`

The current code selects moduli based only on size, not on the NTT-friendly constraint, so the computed roots of unity are wrong and the transform is incorrect.

### Fix Path

Use a table of known NTT-friendly primes:

```python
# NTT-friendly primes for degree N=4096 (q ≡ 1 mod 8192)
NTT_PRIMES_4096 = [
    0xffffee001,  # 2^36 - 2^17 + 1
    0xffffc4001,  # 2^36 - 3*2^14 + 1  
    0x1ffffe0001, # 2^37 - 2^17 + 1
]

def select_ntt_moduli(degree: int, num_moduli: int) -> list[int]:
    """Select NTT-friendly primes where q ≡ 1 (mod 2*degree)."""
    primes = []
    candidate = 2 * degree + 1
    while len(primes) < num_moduli:
        if isprime(candidate) and candidate % (2 * degree) == 1:
            primes.append(candidate)
        candidate += 2 * degree
    return primes
```

Alternatively, consider adopting [OpenFHE](https://github.com/openfheorg/openfhe-python) or [Microsoft SEAL](https://github.com/microsoft/SEAL) Python bindings rather than a hand-rolled implementation.

### References
- Longa, P. & Naehrig, M. (2016). [Speeding up the Number Theoretic Transform for Faster Ideal Lattice-Based Cryptography](https://eprint.iacr.org/2016/504)
- OpenFHE: https://openfhe.org/

---

## Open Research Questions

Beyond the known bugs, ASI:BUILD touches several areas where the research consensus is incomplete:

### 1. Consciousness Measurement
Even if we fix IIT Φ to be numerically correct, it's unclear whether Φ is a good proxy for consciousness in artificial systems. Global Workspace Theory (GWT) and Higher-Order Thought (HOT) theories make different predictions. The `consciousness` module should ideally be theory-agnostic with pluggable metrics.

**Discussion thread**: [#10 — Why a Cognitive Blackboard?](https://github.com/web3guru888/asi-build/discussions/10)

### 2. Distributed Coherence
When two ASI:BUILD nodes exchange blackboard entries over Rings Network, they may form inconsistent beliefs. There's no consensus protocol yet. Possible approaches: CRDT-based blackboard, Paxos-style commit, or probabilistic reconciliation.

**Issue**: [#19 — Rings ↔ Blackboard integration](https://github.com/web3guru888/asi-build/issues/19)

### 3. Cross-Module Grounding
29 modules using 29 different internal representations creates a symbol grounding problem. The Cognitive Blackboard provides a common schema but doesn't solve semantic alignment between, e.g., the `vision` module's feature vectors and the `reasoning` module's logical predicates.

**Discussion**: [#12 — Phase 4 Roadmap](https://github.com/web3guru888/asi-build/discussions/12)

---

*Last updated: April 2026. Contributions welcome — see [Contributing](Contributing) for how to add research notes.*
