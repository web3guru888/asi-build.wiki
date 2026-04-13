# Phase 40.2 — InterventionEngine

## Overview

The **InterventionEngine** implements Pearl's do-calculus for computing interventional distributions, supporting do-operator semantics, truncated factorization, and identifiability analysis via the ID algorithm (Tian & Pearl 2002).

## Architecture

```
┌──────────────────────────────────────────────┐
│          InterventionEngine                  │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ DoOperator       │  │ IDAlgorithm     │   │
│  │ -do(X=x)         │  │ -identifiable() │   │
│  │ -truncated_factor │  │ -hedge_criterion│   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     InterventionSimulator          │      │
│  │  -atomic_intervention              │      │
│  │  -conditional_intervention         │      │
│  │  -stochastic_intervention          │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Pearl, "Causality" (Cambridge 2009) — do-calculus rules 1-3
- Tian & Pearl, "On the Identification of Causal Effects" (2002)
- Bareinboim & Pearl, "Causal Inference and the Data-Fusion Problem" (PNAS 2016)
