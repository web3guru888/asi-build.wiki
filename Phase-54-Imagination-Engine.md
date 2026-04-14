# Phase 54.4: ImaginationEngine — Dream-Based Planning & Counterfactual Simulation

## Overview

The **ImaginationEngine** uses the learned world model to generate imagined trajectories, perform dream-based planning, and simulate counterfactual scenarios. It enables agents to mentally rehearse actions, compare outcomes, and select optimal strategies before acting in the real environment — the core "thinking" capability of model-based intelligence.

## Architecture

```
Current State s_t ──────────────────────────────────┐
                                                     │
                ┌────────────────────────────────────┤
                │                                    │
    [Dreamer-Style Planner]          [MuZero-Style MCTS]
    ┌───────────────────┐          ┌──────────────────────┐
    │ Actor π(a|s)      │          │ Root: s_t             │
    │ ↓                 │          │ ├── a_1 → s_{t+1}     │
    │ Imagine H steps   │          │ │   ├── a_2 → ...     │
    │ ↓                 │          │ │   └── a_3 → ...     │
    │ Critic V(s)       │          │ ├── a_2 → s_{t+1}'    │
    │ ↓                 │          │ └── a_3 → s_{t+1}''   │
    │ Policy gradient   │          │ UCB selection          │
    └───────────────────┘          └──────────────────────┘
                │                              │
                └──────────┬───────────────────┘
                           │
                  [Action Selection]
                           │
                    Best Action a*

    [Counterfactual Simulator]
    Past State s_{t-k} ──→ Alternative Actions ──→ Divergent Trajectories
                                                          │
                                                  [Contrastive Explanation]
```

## Key Algorithms

### Dream-Based Policy Learning (Dreamer)
Train actor and critic entirely within imagined trajectories:
1. Sample initial states from replay buffer
2. Roll out imagination for H steps using current policy
3. Compute λ-returns from imagined rewards and values
4. Update actor via policy gradient (Reinforce + entropy)
5. Update critic to match λ-return targets

### Monte Carlo Tree Search (MuZero-style)
Planning via tree search with learned dynamics:
1. **Selection**: Traverse tree using PUCT formula: a* = argmax[Q(s,a) + c · P(s,a) · √(N(s)) / (1 + N(s,a))]
2. **Expansion**: Apply dynamics model to expand leaf node
3. **Evaluation**: Use reward + value heads to evaluate new node
4. **Backup**: Propagate values up the tree

### Counterfactual Simulation
Generate "what-if" trajectories:
1. Select a past state from the replay buffer
2. Replace the taken action with alternative actions
3. Roll out dynamics model from the divergence point
4. Compare original vs. counterfactual outcomes
5. Generate contrastive explanations for the divergence

### Adaptive Planning Horizon
- Monitor dynamics model confidence along rollout
- Truncate when uncertainty exceeds threshold
- Allocate more compute to high-uncertainty decisions
- Multi-scale: coarse long-horizon + fine short-horizon plans

## API Surface

```python
class ImaginationEngine:
    def __init__(self, world_model: WorldModel, config: ImaginationConfig):
        """Initialize with world model components."""

    def imagine(self, state: LatentState, horizon: int, num_trajectories: int) -> List[Trajectory]:
        """Generate imagined trajectories from current state."""

    def plan_dreamer(self, state: LatentState, policy: Policy) -> Action:
        """Select action via Dreamer-style imagination + policy."""

    def plan_mcts(self, state: LatentState, budget: int) -> Action:
        """Select action via MCTS with learned dynamics."""

    def counterfactual(self, state: LatentState, original_action: Action,
                       alt_actions: List[Action], horizon: int) -> CounterfactualResult:
        """Simulate counterfactual trajectories."""

    def train_policy_in_imagination(self, policy: Policy, critic: Critic,
                                     num_episodes: int) -> TrainingMetrics:
        """Train policy entirely within imagination (dream learning)."""

    def get_planning_stats(self) -> PlanningStats:
        """Return planning time, rollouts evaluated, horizon used."""
```

## Configuration

```yaml
imagination_engine:
  planner: "dreamer"  # dreamer | mcts | hybrid
  dreamer:
    imagination_horizon: 15
    num_trajectories: 1024
    entropy_scale: 3e-4
    discount: 0.997
  mcts:
    num_simulations: 50
    puct_c: 1.25
    dirichlet_alpha: 0.25
    root_noise_fraction: 0.25
    max_depth: 50
  counterfactual:
    num_alternatives: 5
    horizon: 20
    explanation_mode: "contrastive"
  adaptive_horizon:
    enabled: true
    uncertainty_threshold: 0.5
    min_horizon: 5
    max_horizon: 50
  compute_budget:
    max_time_ms: 100
    anytime: true
```

## Dependencies

- **Phase 54.1**: EnvironmentEncoder — latent state representation
- **Phase 54.2**: DynamicsPredictor — transition model for rollouts
- **Phase 54.3**: RewardEstimator — trajectory scoring
- **Phase 40.3**: CounterfactualReasoner — causal counterfactual integration

## References

- Hafner et al. (2020–2023) — Dreamer dream-based policy training
- Schrittwieser et al. (2020) — MuZero MCTS with learned model
- Silver et al. (2017) — AlphaZero MCTS framework
- Ye et al. (2021) — EfficientZero sample-efficient planning
- Hamrick et al. (2021) — Role of planning in model-based RL
- Ha & Schmidhuber (2018) — Controller training in dream environment

## Related

- **Issue**: [#1037](https://github.com/web3guru888/asi-build/issues/1037)
- **Discussion**: [#1045](https://github.com/web3guru888/asi-build/discussions/1045) (Spec & Technical)
- **Q&A**: [#1046](https://github.com/web3guru888/asi-build/discussions/1046)
- **Planning**: [#1033](https://github.com/web3guru888/asi-build/discussions/1033)
