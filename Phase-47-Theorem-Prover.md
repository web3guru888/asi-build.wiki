# Phase 47.2 — TheoremProver

## Overview

The **TheoremProver** provides automated theorem proving capabilities including SAT/SMT solving with modern techniques (CDCL, watched literals, VSIDS), multiple proof search strategies, and formal proof verification and certification.

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                       TheoremProver                           │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐  │
│  │                    SAT Solver Core                      │  │
│  │  DPLL → CDCL (Clause Learning + Non-Chron Backjump)   │  │
│  │  Watched Literals | VSIDS Heuristic | Restarts         │  │
│  └────────────────────────┬───────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼───────────────────────────────┐  │
│  │                  SMT Solver Layer                       │  │
│  │  DPLL(T) Framework | Theory Combination (Nelson-Oppen) │  │
│  │  LIA | EUF | Arrays | Bit-vectors | Quantifiers        │  │
│  └────────────────────────┬───────────────────────────────┘  │
│                           │                                   │
│  ┌──────────────┐  ┌─────▼──────┐  ┌────────────────────┐  │
│  │ Proof Search │  │ Resolution │  │ Natural Deduction  │  │
│  │ BFS/DFS/A*   │  │ Refutation │  │ Intro/Elim Rules   │  │
│  │ Strategies   │  │ Subsumption│  │ Proof Trees         │  │
│  └──────────────┘  └────────────┘  └────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────▼───────────────────────────────┐  │
│  │              Proof Verification & Export                │  │
│  │  DRAT Traces | TPTP Format | SMT-LIB | Compression    │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

## Core Components

### SAT Solver

#### DPLL Algorithm
The foundation of modern SAT solving:
1. **Unit Propagation**: if a clause has one unassigned literal, assign it true
2. **Pure Literal Elimination**: if a variable appears with only one polarity, assign accordingly
3. **Splitting**: choose an unassigned variable, try both polarities

#### CDCL Enhancement
Conflict-Driven Clause Learning extends DPLL with:

| Feature | Description |
|---------|-------------|
| **1UIP Clause Learning** | Learn a clause from conflict analysis using first Unique Implication Point |
| **Non-Chronological Backjumping** | Jump back to the decision level of the asserting literal |
| **Watched Literals** | Track only 2 literals per clause for O(1) unit propagation |
| **VSIDS** | Variable State Independent Decaying Sum for decision heuristic |
| **Restarts** | Luby/geometric restart sequences to escape heavy-tail distributions |
| **Preprocessing** | BVE, subsumption, self-subsuming resolution |

### SMT Solver

#### DPLL(T) Framework
Combines SAT solver with theory-specific solvers:

```
DPLL(T):
  while true:
    result = SAT_solver.propagate()
    if result == CONFLICT:
      if decision_level == 0: return UNSAT
      learned_clause = analyze_conflict()
      backjump(learned_clause)
    elif result == SAT:
      theory_result = T_solver.check(assignment)
      if theory_result == SAT: return SAT(model)
      else:
        theory_lemma = T_solver.explain_conflict()
        add_clause(theory_lemma)
    else:
      decide(next_variable)
```

#### Supported Theories

| Theory | Abbreviation | Key Algorithm |
|--------|-------------|---------------|
| Linear Integer Arithmetic | QF_LIA | Simplex + branch-and-bound |
| Linear Real Arithmetic | QF_LRA | Simplex method |
| Equality + Uninterpreted Functions | QF_UF | Congruence closure |
| Arrays | QF_AX | Read-over-write axioms |
| Bit-vectors | QF_BV | Bit-blasting + algebraic |
| Combined | QF_UFLIA | Nelson-Oppen combination |

### Proof Search Strategies

| Strategy | Completeness | Memory | Best For |
|----------|-------------|--------|----------|
| Breadth-First | ✅ Complete | High | Short proofs |
| Depth-First | ❌ Incomplete | Low | Deep proofs |
| Iterative Deepening | ✅ Complete | Low | General purpose |
| Best-First (heuristic) | ❌ Incomplete | Medium | Guided search |
| A* | ✅ Complete (admissible h) | High | Optimal proofs |
| Set-of-Support | ✅ Complete | Medium | Goal-directed |

### Natural Deduction

Introduction and elimination rules for all connectives:

| Connective | Introduction | Elimination |
|-----------|-------------|-------------|
| ∧ (AND) | From A and B, derive A∧B | From A∧B, derive A (or B) |
| ∨ (OR) | From A, derive A∨B | From A∨B, cases on A and B |
| → (IMPLIES) | Assume A, derive B → A→B | From A→B and A, derive B (MP) |
| ¬ (NOT) | Assume A, derive ⊥ → ¬A | From ¬¬A, derive A (DN) |
| ∀ (FORALL) | From A[x/a] for arbitrary a | From ∀x.A, derive A[x/t] |
| ∃ (EXISTS) | From A[x/t], derive ∃x.A | From ∃x.A, assume A[x/a] |

## References

- de Moura & Bjørner (2008) — Z3 SMT solver
- Marques-Silva, Lynce & Malik (2009) — CDCL SAT solvers
- Moskewicz et al. (2001) — Chaff (VSIDS, watched literals)
- Nieuwenhuis, Oliveras & Tinelli (2006) — DPLL(T) framework
- Fitting (1996) — "First-Order Logic and Automated Theorem Proving"

## Related

- **Issue**: [#922](https://github.com/web3guru888/asi-build/issues/922)
- **Show & Tell**: [#928](https://github.com/web3guru888/asi-build/discussions/928)
- **Q&A**: [#929](https://github.com/web3guru888/asi-build/discussions/929)
- **Previous**: [Phase 47.1 — LogicEngine](Phase-47-Logic-Engine)
- **Next**: [Phase 47.3 — SymbolicReasoner](Phase-47-Symbolic-Reasoner)
