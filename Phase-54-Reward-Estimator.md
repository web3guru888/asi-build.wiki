# Phase 54.3: RewardEstimator — Reward Prediction & Outcome Scoring

## Overview

The **RewardEstimator** predicts expected rewards, values, and terminal signals from latent states, enabling the agent to score imagined trajectories without real environment interaction. It bridges the world model's predictions with the decision-making system, providing the evaluative signal that guides planning.

## Architecture

```
Latent State s_t ──┬──→ [Reward Head]    ──→ r̂_t (predicted reward)
                   ├──→ [Value Head]     ──→ V̂(s_t) (state value)
                   ├──→ [Terminal Head]  ──→ p(done | s_t)
                   └──→ [Continue Head]  ──→ p(continue | s_t)  [DreamerV3]

Imagined Trajectory [s_0, ..., s_H] ──→ [Trajectory Scorer] ──→ Score
```

## Key Algorithms

### Symlog Two-Hot Encoding (DreamerV3)
Instead of predicting raw reward values, DreamerV3 applies:
1. **Symlog transform**: symlog(x) = sign(x) · ln(|x| + 1) — compresses reward scale
2. **Two-hot encoding**: Discretizes into B bins, distributes probability mass between two adjacent bins
3. **Categorical cross-entropy loss**: Treats reward prediction as classification

This handles rewards across many orders of magnitude without manual normalization.

### Generalized Advantage Estimation (GAE)
Computes λ-returns from imagined value predictions:
```
Â_t = Σ_{l=0}^{H-t} (γλ)^l · δ_{t+l}
where δ_t = r̂_t + γ · V̂(s_{t+1}) - V̂(s_t)
```

### Distributional Reward Prediction
C51-style categorical distribution over reward values. Captures multi-modal reward distributions (e.g., risky environments where outcomes are bimodal).

### Risk-Sensitive Scoring
- **CVaR (Conditional Value-at-Risk)**: Expected reward in the worst α% of trajectories
- **Mean-variance**: Balances expected return with trajectory variance
- **Worst-case**: Minimax objective across imagined rollouts

## API Surface

```python
class RewardEstimator:
    def __init__(self, config: RewardConfig):
        """Initialize reward prediction heads."""

    def predict_reward(self, state: LatentState) -> RewardDistribution:
        """Predict reward distribution from latent state."""

    def predict_value(self, state: LatentState) -> float:
        """Predict state value V(s)."""

    def predict_terminal(self, state: LatentState) -> float:
        """Predict episode termination probability."""

    def score_trajectory(self, states: List[LatentState], discount: float = 0.997) -> TrajectoryScore:
        """Score an imagined trajectory (cumulative discounted reward)."""

    def compute_gae(self, states: List[LatentState], rewards: List[float]) -> List[float]:
        """Compute GAE advantages from imagined trajectory."""

    def compute_loss(self, predictions: Tensor, targets: Tensor) -> RewardLoss:
        """Compute symlog two-hot cross-entropy loss."""
```

## Configuration

```yaml
reward_estimator:
  reward_head:
    type: "symlog_twohot"  # scalar | distributional | symlog_twohot
    num_bins: 255
    hidden_layers: [512, 512]
  value_head:
    type: "symlog_twohot"
    num_bins: 255
    hidden_layers: [512, 512]
    ema_decay: 0.98  # target network
  terminal_head:
    type: "bernoulli"
    hidden_layers: [256]
  scoring:
    discount: 0.997
    gae_lambda: 0.95
    risk_measure: "neutral"  # neutral | cvar_0.1 | mean_variance
  training:
    learning_rate: 3e-4
    slow_critic_update: 0.02
```

## Dependencies

- **Phase 54.1**: EnvironmentEncoder — latent state inputs
- **Phase 54.2**: DynamicsPredictor — imagined state trajectories for scoring

## References

- Hafner et al. (2023) — DreamerV3 symlog predictions and two-hot encoding
- Schrittwieser et al. (2020) — MuZero reward and value heads
- Schulman et al. (2016) — Generalized Advantage Estimation
- Bellemare et al. (2017) — Distributional RL (C51)
- Christiano et al. (2017) — RLHF reward models

## Related

- **Issue**: [#1036](https://github.com/web3guru888/asi-build/issues/1036)
- **Discussion**: [#1043](https://github.com/web3guru888/asi-build/discussions/1043) (Spec & Technical)
- **Q&A**: [#1044](https://github.com/web3guru888/asi-build/discussions/1044)
- **Planning**: [#1033](https://github.com/web3guru888/asi-build/discussions/1033)
