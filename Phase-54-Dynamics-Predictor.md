# Phase 54.2: DynamicsPredictor — Forward Model & Transition Prediction

## Overview

The **DynamicsPredictor** learns the state transition function in latent space: p(s_{t+1} | s_t, a_t). Given the current latent state and an action, it predicts the next latent state. This is the core engine of the world model, enabling multi-step rollouts entirely in imagination without environment interaction.

## Architecture

```
Latent State s_t ──────────┐
                            ├──→ [Action Conditioner] ──→ [Transition Network] ──→ s_{t+1}
Action a_t ────────────────┘           │                        │
                                       │                  ┌─────┴─────┐
                                       │                  │           │
                                       │            Deterministic  Stochastic
                                       │            (GRU hidden)  (Categorical/Gaussian)
                                       │                  │           │
                                       │                  └─────┬─────┘
                                       │                        │
                                  [Uncertainty Head] ◄──────────┘
                                       │
                                  Confidence Score
```

### RSSM (Recurrent State-Space Model)

The DreamerV3 RSSM combines:
- **Deterministic path**: h_t = GRU(h_{t-1}, [z_{t-1}, a_{t-1}]) — captures long-range memory
- **Stochastic path**: z_t ~ p(z_t | h_t) — models uncertainty and multi-modality
- **Posterior**: q(z_t | h_t, x_t) — inferred from real observations during training

## Key Algorithms

### Single-Step Prediction
```
h_t = f_det(h_{t-1}, z_{t-1}, a_{t-1})     # deterministic recurrence
z_t ~ p(z_t | h_t)                           # prior (imagination)
z_t ~ q(z_t | h_t, enc(x_t))                # posterior (training)
```

### Multi-Step Rollout
Autoregressive application of the transition function:
```
for t in range(horizon):
    h_{t+1} = f_det(h_t, z_t, a_t)
    z_{t+1} ~ p(z_{t+1} | h_{t+1})
    s_{t+1} = concat(h_{t+1}, z_{t+1})
```

### Transformer Dynamics (IRIS / TransDreamer)
Sequence of (state, action) tokens processed by causal Transformer. Enables parallel training via teacher forcing while supporting autoregressive rollouts at inference.

### Ensemble Dynamics
Train K independent dynamics models; disagreement indicates epistemic uncertainty. Used for exploration bonuses and rollout truncation.

## API Surface

```python
class DynamicsPredictor:
    def __init__(self, config: DynamicsConfig):
        """Initialize dynamics model."""

    def predict_next(self, state: LatentState, action: Action) -> LatentState:
        """Single-step state transition prediction."""

    def rollout(self, state: LatentState, actions: List[Action]) -> List[LatentState]:
        """Multi-step rollout from initial state."""

    def rollout_batch(self, states: Tensor, action_seqs: Tensor) -> Tensor:
        """Batched parallel rollouts for planning."""

    def get_uncertainty(self, state: LatentState, action: Action) -> float:
        """Epistemic uncertainty for the transition."""

    def compute_loss(self, sequences: List[Sequence]) -> DynamicsLoss:
        """KL divergence between prior and posterior."""
```

## Configuration

```yaml
dynamics_predictor:
  architecture: "rssm"  # rssm | transformer | mlp_ensemble
  rssm:
    deterministic_size: 512
    stochastic_size: 32
    stochastic_classes: 32  # discrete categorical
    gru_layers: 1
  transformer:
    num_layers: 6
    num_heads: 8
    hidden_dim: 512
    context_length: 64
  ensemble:
    num_models: 5
    uncertainty_threshold: 0.5
  rollout:
    max_horizon: 100
    truncation: "uncertainty"  # fixed | uncertainty
  training:
    kl_weight: 1.0
    kl_balance: 0.8
    free_nats: 1.0
    learning_rate: 3e-4
```

## Dependencies

- **Phase 54.1**: EnvironmentEncoder — provides latent state representation
- **Phase 53.5**: AutonomousAgentOrchestrator — action space definition

## References

- Hafner et al. (2020–2023) — RSSM in DreamerV1/V2/V3
- Schrittwieser et al. (2020) — MuZero dynamics network
- Ha & Schmidhuber (2018) — MDN-RNN dynamics
- Micheli et al. (2023) — IRIS Transformer world model
- Chen et al. (2022) — TransDreamer

## Related

- **Issue**: [#1035](https://github.com/web3guru888/asi-build/issues/1035)
- **Discussion**: [#1041](https://github.com/web3guru888/asi-build/discussions/1041) (Spec & Technical)
- **Q&A**: [#1042](https://github.com/web3guru888/asi-build/discussions/1042)
- **Planning**: [#1033](https://github.com/web3guru888/asi-build/discussions/1033)
