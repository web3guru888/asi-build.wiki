# Phase 47.1 — LogicEngine

## Overview

The **LogicEngine** provides a comprehensive first-order and propositional logic reasoning system with efficient inference through unification and resolution. It serves as the foundational symbolic reasoning substrate for the entire neurosymbolic stack.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      LogicEngine                         │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ FOL Repr.    │  │ Propositional│  │ Unification  │  │
│  │ Terms, Preds │  │ CNF/DNF,     │  │ Robinson MGU │  │
│  │ Quantifiers  │  │ Truth Tables │  │ Occurs Check │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
│         └──────────────────┼─────────────────┘          │
│                            │                             │
│  ┌─────────────────────────▼─────────────────────────┐  │
│  │              Resolution Engine                     │  │
│  │  SLD Resolution | General Resolution | Refutation │  │
│  └─────────────────────────┬─────────────────────────┘  │
│                            │                             │
│  ┌──────────────┐  ┌──────▼───────┐  ┌──────────────┐  │
│  │   Forward    │  │ Horn Clause  │  │  Backward    │  │
│  │  Chaining    │  │  Database    │  │  Chaining    │  │
│  │  (Rete)      │  │  (Indexed)   │  │  (DFS+Memo)  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## Core Components

### First-Order Logic (FOL) Representation

The FOL subsystem provides a complete representation framework:

| Component | Description | Example |
|-----------|-------------|---------|
| **Constants** | Named entities | `alice`, `bob`, `42` |
| **Variables** | Logical variables | `X`, `Y`, `Z` |
| **Functions** | Function applications | `father(X)`, `succ(succ(zero))` |
| **Predicates** | n-ary relations | `parent(X, Y)`, `mortal(X)` |
| **Quantifiers** | ∀ and ∃ with scope | `∀X(human(X) → mortal(X))` |
| **Connectives** | ∧, ∨, ¬, →, ↔ | `p ∧ q → r` |

**Well-Formed Formula (WFF)** validation ensures all formulas are syntactically correct with proper variable scoping and type checking.

### Unification Algorithm

Robinson's Most General Unifier (MGU) with enhancements:

```
UNIFY(s, t, θ):
  if θ = FAILURE then return FAILURE
  if s = t then return θ
  if VARIABLE?(s) then return UNIFY-VAR(s, t, θ)
  if VARIABLE?(t) then return UNIFY-VAR(t, s, θ)
  if COMPOUND?(s) and COMPOUND?(t) then
    if FUNCTOR(s) ≠ FUNCTOR(t) or ARITY(s) ≠ ARITY(t)
      return FAILURE
    return UNIFY(ARGS(s), ARGS(t), θ)
  return FAILURE

UNIFY-VAR(v, x, θ):
  if {v/val} ∈ θ then return UNIFY(val, x, θ)
  if {x/val} ∈ θ then return UNIFY(v, val, θ)
  if OCCURS-CHECK(v, x) then return FAILURE  // prevent infinite terms
  return θ ∪ {v/x}
```

### Resolution-Based Inference

| Strategy | Type | Use Case |
|----------|------|----------|
| **SLD Resolution** | Definite clauses | Prolog-style queries |
| **General Resolution** | Full clausal form | Complete FOL reasoning |
| **Unit Resolution** | Single-literal clauses | Efficient propagation |
| **Ordered Resolution** | With selection function | Restricted search space |
| **Hyperresolution** | Multiple premises | Positive hyper-resolution |

### Forward & Backward Chaining

**Forward Chaining** (Data-Driven):
1. Match rule conditions against working memory (Rete network)
2. Select highest-priority matching rule (conflict resolution)
3. Fire rule: add conclusions to working memory
4. Repeat until goal reached or no rules fire

**Backward Chaining** (Goal-Driven):
1. Start with query goal
2. Find rules whose conclusion unifies with goal
3. Recursively prove rule conditions (sub-goals)
4. Apply backtracking on failure
5. Support memoization (tabling) to avoid recomputation

## Key Algorithms

### Martelli-Montanari Unification
More efficient than Robinson's original algorithm:
- Maintains equation set rather than recursive calls
- O(n) time with union-find data structure
- Handles large term structures efficiently

### Prolog Evaluation Features
- **Cut** (`!`): commits to current choice, prunes search
- **Negation-as-failure** (`\+`): closed-world assumption
- **Assert/Retract**: dynamic knowledge base modification
- **Findall/Bagof**: collecting all solutions

## References

- Robinson (1965) — resolution principle
- Lloyd (1987) — "Foundations of Logic Programming"
- Warren (1983) — Warren Abstract Machine
- Martelli & Montanari (1982) — efficient unification
- Apt & Bol (1994) — logic programming and negation

## Related

- **Issue**: [#921](https://github.com/web3guru888/asi-build/issues/921)
- **Show & Tell**: [#926](https://github.com/web3guru888/asi-build/discussions/926)
- **Q&A**: [#927](https://github.com/web3guru888/asi-build/discussions/927)
- **Next**: [Phase 47.2 — TheoremProver](Phase-47-Theorem-Prover)
