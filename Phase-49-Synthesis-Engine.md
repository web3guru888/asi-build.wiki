# Phase 49.2 — SynthesisEngine

> **Issue**: [#955](https://github.com/web3guru888/asi-build/issues/955) | **Discussions**: [S&T #961](https://github.com/web3guru888/asi-build/discussions/961) · [Q&A #962](https://github.com/web3guru888/asi-build/discussions/962)

## Overview

The SynthesisEngine implements multiple program synthesis strategies — enumerative search, deductive synthesis, sketch-based synthesis, and neural-guided search — to generate programs satisfying specifications from the SpecificationParser (49.1).

## Architecture

```
┌─────────────────────────────────────────────┐
│              SynthesisEngine                  │
│                                              │
│  ┌─────────────────┐  ┌──────────────────┐  │
│  │   Enumerative   │  │    Deductive     │  │
│  │   Synthesizer   │  │   Synthesizer    │  │
│  │  (bottom-up,    │  │  (proof-based,   │  │
│  │   top-down)     │  │   type-driven)   │  │
│  └────────┬────────┘  └────────┬─────────┘  │
│           └────────┬───────────┘             │
│                    ▼                         │
│  ┌─────────────────────────────────┐        │
│  │       Sketch Synthesizer        │        │
│  │  (partial programs, hole-fill)  │        │
│  └────────────┬────────────────────┘        │
│               ▼                              │
│  ┌─────────────────────────────────┐        │
│  │     Neural-Guided Search        │        │
│  │  (learned heuristics, beam)     │        │
│  └────────────┬────────────────────┘        │
│               ▼                              │
│  ┌─────────────────────────────────┐        │
│  │        SyGuS Solver             │        │
│  │  (grammar-constrained search)   │        │
│  └─────────────────────────────────┘        │
└─────────────────────────────────────────────┘
```

## Synthesis Strategies

### Enumerative Synthesis
- **Bottom-up**: Enumerate programs by size, test against examples, prune observationally equivalent
- **Top-down**: Start from goal type, recursively decompose
- **Component-based**: Compose from library of reusable components (Jha et al., 2010)

### Deductive Synthesis
- **Proof-based**: Construct proofs that programs meet specs, extract programs from proof terms (Manna & Waldinger, 1980)
- **Type-driven**: Use refinement types to guide search, eliminating ill-typed candidates (Polikarpova & Sergey, 2019)

### Sketch-Based Synthesis
- **Partial programs with holes**: Developer provides structure, system fills in details
- **SAT/SMT hole-filling**: Encode holes as symbolic variables, solve constraints
- **Partial evaluation**: Reduce sketch complexity with known inputs

### Neural-Guided Search
- **DeepCoder approach**: Train neural network to predict likely components from I/O examples (Balog et al., 2017)
- **Execution-guided**: Use intermediate execution results to guide search
- **Learned search policies**: Train search heuristics from successful synthesis traces

### SyGuS Solving
- **Grammar-constrained**: Restrict search to programs expressible in given grammar (Alur et al., 2013)
- **CEGIS-based**: Counterexample-guided iterative refinement
- **Stochastic**: Random search for very large grammars

## Key Algorithms

| Algorithm | Complexity | Best For |
|-----------|-----------|----------|
| Bottom-Up Enumeration | Exponential in program size | Small DSLs |
| CEGIS | Depends on spec/program space | Constraint-based |
| Sketch Completion (SAT) | NP-complete | Partial programs |
| Neural Beam Search | O(b·k·n) | Large program spaces |
| Version Space Algebra | Polynomial in examples | I/O examples |

## References

1. Solar-Lezama, A. (2008). *Program Synthesis by Sketching*. PhD thesis, UC Berkeley.
2. Balog, M., et al. (2017). *DeepCoder: Learning to Write Programs*. ICLR.
3. Alur, R., et al. (2013). *Syntax-Guided Synthesis*. FMCAD.
4. Polikarpova, N. & Sergey, I. (2019). *Structuring the Synthesis of Heap-Manipulating Programs*. POPL.
5. Gulwani, S. (2011). *Automating String Processing in Spreadsheets Using I/O Examples*. POPL.
6. Jha, S., et al. (2010). *Oracle-Guided Component-Based Program Synthesis*. ICSE.
