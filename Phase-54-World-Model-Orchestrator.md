# Phase 54.5: WorldModelOrchestrator — End-to-End World Model Training & Agent Integration

## Overview

The **WorldModelOrchestrator** coordinates all world model components — encoder, dynamics, reward, and imagination — into a unified system. It manages the data pipeline, joint training schedule, model evaluation, the Dyna-style interplay between real and imagined experience, and seamless integration with the autonomous agent loop.

## Architecture

```
Real Environment ◄──────────────────────────────────────────────────► Agent (Phase 53)
       │ observations, rewards                        actions │
       ▼                                                      ▲
┌──────────────────────────────────────────────────────────────────┐
│                     WorldModelOrchestrator                        │
│                                                                  │
│  ┌───────────────┐    ┌───────────────────┐    ┌──────────────┐ │
│  │  Experience    │    │  Training         │    │  Evaluation   │ │
│  │  Manager       │───→│  Coordinator      │───→│  Pipeline     │ │
│  │  (Replay Buf)  │    │  (Joint Training) │    │  (Metrics)    │ │
│  └───────────────┘    └───────────────────┘    └──────────────┘ │
│                               │                                  │
│           ┌───────────────────┼───────────────────┐              │
│           ▼                   ▼                   ▼              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Environment   │  │  Dynamics    │  │   Reward     │          │
│  │ Encoder (54.1)│  │ Predictor   │  │  Estimator   │          │
│  │               │  │  (54.2)     │  │   (54.3)     │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│           │                   │                   │              │
│           └───────────────────┼───────────────────┘              │
│                               ▼                                  │
│                    ┌──────────────────┐                          │
│                    │   Imagination    │                          │
│                    │   Engine (54.4)  │──→ Policy Training       │
│                    └──────────────────┘                          │
│                                                                  │
│  ┌───────────────┐    ┌───────────────────┐                     │
│  │  Deployment    │    │  Curiosity &      │                     │
│  │  Manager       │    │  Exploration      │                     │
│  └───────────────┘    └───────────────────┘                     │
└──────────────────────────────────────────────────────────────────┘
```

## Key Algorithms

### Dyna Architecture (Sutton 1991)
Mix real and imagined experience for policy training:
1. **Real interaction**: Collect transitions (s, a, r, s') from environment
2. **Model update**: Train world model on real transitions
3. **Imagination**: Generate imagined transitions using world model
4. **Policy update**: Train policy on mix of real + imagined data
5. **Ratio control**: Configurable real:imagined ratio (e.g., 1:16 in DreamerV3)

### Joint Training Loop (DreamerV3)
```
for each training step:
    1. Sample batch of sequences from replay buffer
    2. Encode observations → latent states
    3. Compute dynamics loss (KL between prior and posterior)
    4. Compute reconstruction loss (observation decoder)
    5. Compute reward prediction loss (symlog two-hot)
    6. Compute continuation prediction loss (Bernoulli)
    7. Backpropagate joint loss through all components
    8. Imagine trajectories from sampled states
    9. Train actor-critic on imagined trajectories
```

### Curiosity-Driven Exploration
Use world model prediction error as intrinsic reward:
- **Prediction error**: r_intrinsic = ||ŝ_{t+1} - s_{t+1}||
- **Information gain**: r_intrinsic = KL[q(z|x) || p(z)]
- **Ensemble disagreement**: r_intrinsic = Var(ŝ_{t+1}^{(1)}, ..., ŝ_{t+1}^{(K)})
- Plan2Explore: maximize expected information gain

### Distribution Shift Detection
Monitor world model reliability:
- Track prediction error statistics on recent experience
- Flag when current states deviate from training distribution
- Trigger model retraining or cautious behavior when shift detected

## API Surface

```python
class WorldModelOrchestrator:
    def __init__(self, config: WorldModelConfig):
        """Initialize all world model components."""

    def train(self, experience_buffer: ReplayBuffer, steps: int) -> TrainingMetrics:
        """Joint training of encoder + dynamics + reward models."""

    def imagine_and_train_policy(self, policy: Policy, steps: int) -> PolicyMetrics:
        """Train policy in imagination (Dreamer-style)."""

    def plan(self, observation: Observation) -> Action:
        """Plan action using world model imagination."""

    def collect_experience(self, env: Environment, policy: Policy, episodes: int) -> None:
        """Collect real experience and add to replay buffer."""

    def evaluate(self, test_episodes: List[Episode]) -> EvaluationReport:
        """Evaluate world model prediction accuracy."""

    def get_exploration_bonus(self, state: LatentState, action: Action) -> float:
        """Compute curiosity-based exploration bonus."""

    def save_checkpoint(self, path: str) -> None:
        """Save full world model state."""

    def load_checkpoint(self, path: str) -> None:
        """Load world model from checkpoint."""

    def get_training_stats(self) -> Dict[str, float]:
        """Return current training metrics."""
```

## Configuration

```yaml
world_model_orchestrator:
  training:
    batch_size: 64
    sequence_length: 64
    learning_rate: 1e-4
    gradient_clip: 100.0
    mixed_precision: true
    loss_weights:
      reconstruction: 1.0
      dynamics_kl: 0.5
      reward: 1.0
      continuation: 1.0
  imagination:
    ratio: 16  # imagined:real experience ratio
    horizon: 15
    batch_size: 1024
  replay_buffer:
    capacity: 1_000_000
    min_fill: 1000
    priority: "uniform"  # uniform | proportional
    sequence_length: 64
  exploration:
    curiosity_type: "ensemble_disagreement"
    intrinsic_reward_scale: 0.1
    plan2explore: false
  evaluation:
    eval_interval: 10000
    num_eval_episodes: 10
    metrics: ["prediction_error", "reward_correlation", "value_accuracy"]
  deployment:
    checkpoint_interval: 50000
    keep_last_n: 5
    auto_resume: true
```

## Dependencies

- **Phase 54.1**: EnvironmentEncoder
- **Phase 54.2**: DynamicsPredictor
- **Phase 54.3**: RewardEstimator
- **Phase 54.4**: ImaginationEngine
- **Phase 53.5**: AutonomousAgentOrchestrator — agent loop integration

## References

- Hafner et al. (2023) — DreamerV3 end-to-end training
- Schrittwieser et al. (2020) — MuZero training pipeline
- Sutton (1991) — Dyna: integrated planning, acting, learning
- Pathak et al. (2017) — Curiosity-driven exploration
- Sekar et al. (2020) — Plan2Explore active world model learning
- Ha & Schmidhuber (2018) — World Models training

## Related

- **Issue**: [#1038](https://github.com/web3guru888/asi-build/issues/1038)
- **Discussion**: [#1047](https://github.com/web3guru888/asi-build/discussions/1047) (Spec & Technical)
- **Q&A**: [#1048](https://github.com/web3guru888/asi-build/discussions/1048)
- **Planning**: [#1033](https://github.com/web3guru888/asi-build/discussions/1033)
