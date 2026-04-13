# Phase 43.2 — NASController

## Overview

The **NASController** implements neural architecture search algorithms including RL-based NAS (Zoph & Le 2017), DARTS (Liu et al. 2019), ENAS (Pham et al. 2018), and one-shot methods with weight sharing for efficient architecture discovery.

## Architecture

```
┌──────────────────────────────────────────────┐
│           NASController                      │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ RLController     │  │ DARTSOptimizer  │   │
│  │ -LSTM_controller │  │ -arch_params α  │   │
│  │ -REINFORCE       │  │ -bilevel_opt    │   │
│  │ -PPO_variant     │  │ -discretize()   │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     OneShotEstimator               │      │
│  │  -supernet training                │      │
│  │  -path_sampling                    │      │
│  │  -weight_sharing                   │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     EvolutionaryNAS                │      │
│  │  -regularized_evolution            │      │
│  │  -tournament_selection             │      │
│  │  -aging_regularization             │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Zoph & Le, "Neural Architecture Search with RL" (ICLR 2017)
- Liu et al., "DARTS: Differentiable Architecture Search" (ICLR 2019)
- Pham et al., "Efficient NAS via Parameter Sharing" (ICML 2018)
- Real et al., "Regularized Evolution for Image Classifier Architecture Search" (AAAI 2019)
