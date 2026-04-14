# Phase 57.3: LoadBalancer — Auxiliary Losses & Expert Capacity Management

## Overview

The **LoadBalancer** ensures even expert utilization across MoE layers, preventing routing collapse (all tokens to few experts) and expert starvation (some experts unused). It implements auxiliary balancing losses, capacity management, dead expert detection, and adaptive load redistribution strategies critical for stable MoE training.

## The Load Balancing Problem

Without explicit balancing, MoE models exhibit a **rich-get-richer** dynamic:

```
1. Expert_i receives slightly more tokens by chance
2. Expert_i gets more gradient updates → becomes better
3. Router learns to send even more tokens to Expert_i
4. Other experts stagnate → routing collapse
```

This leads to **effective model size = 1 expert** despite having N experts allocated.

## Auxiliary Loss Functions

### 1. Switch Balancing Loss (Fedus et al. 2022)

The most widely used balancing loss:

```
L_balance = α · N · Σ_{i=1}^{N} f_i · P_i

where:
  f_i = (1/T) Σ_x 1[argmax(router(x)) = i]    # Fraction of tokens to expert i
  P_i = (1/T) Σ_x softmax(router(x))_i          # Mean routing probability for expert i
  N = number of experts
  T = number of tokens in batch
  α = auxiliary loss weight (typically 0.01)
```

**Intuition**: The product `f_i · P_i` is minimized when all experts receive equal tokens (f_i = 1/N) with equal probability (P_i = 1/N). The factor N normalizes so the loss equals 1 when balanced.

### 2. Router Z-Loss (Zoph et al. 2022, ST-MoE)

Prevents router logit explosion for training stability:

```
L_z = (1/B) Σ_x (log Σ_i exp(z_i(x)))²

where z_i(x) = router logits before softmax
```

**Intuition**: Penalizes the log-sum-exp of router logits, preventing any single expert from having a disproportionately large logit. Typically weighted at λ_z = 0.001.

### 3. Importance Loss (Shazeer et al. 2017)

Balances the total importance (sum of gate values) across experts:

```
Importance_i = Σ_x G(x)_i       # Total gate value for expert i across batch
L_importance = CV(Importance)²   # Squared coefficient of variation

CV(X) = std(X) / mean(X)        # Coefficient of variation
```

### 4. Sinkhorn-Knopp Balancing (Lewis et al. 2021, BASE Layers)

Iterative doubly-stochastic normalization for perfect balance:

```python
S = router_scores  # [num_tokens, num_experts]
for _ in range(num_iterations):
    S = S / S.sum(dim=0, keepdim=True)  # Column normalize
    S = S / S.sum(dim=1, keepdim=True)  # Row normalize
# S is now doubly-stochastic: each row and column sums to ~1
assignment = S.argmax(dim=-1)
```

Guarantees exactly balanced assignment but requires multiple iterations (typically 20-30).

## Dead Expert Detection & Revival

### Detection

An expert is considered "dead" if it receives fewer than a threshold fraction of tokens over a sliding window:

```python
def detect_dead_experts(utilization_history, threshold=0.01, window=100):
    recent = utilization_history[-window:]
    avg_utilization = mean(recent, axis=0)  # [num_experts]
    dead_mask = avg_utilization < threshold
    return dead_mask
```

### Revival Strategies

| Strategy | Description | Effectiveness |
|----------|-------------|--------------|
| **Weight copy + noise** | Copy weights from busiest expert, add Gaussian noise | High — proven in Switch Transformer |
| **Router bias boost** | Add temporary positive bias to dead expert's router logit | Medium — may cause oscillation |
| **Random reinit** | Reinitialize dead expert from scratch | Low — slow convergence |
| **Centroid init** | Initialize to mean of all active expert weights | Medium — good generalist starting point |

### Revival Algorithm (Recommended)

```python
def revive_dead_experts(model, dead_indices):
    busiest = argmax(expert_utilization)
    for idx in dead_indices:
        # Copy weights from busiest expert
        model.experts[idx].load_state_dict(
            model.experts[busiest].state_dict()
        )
        # Add noise for differentiation
        for param in model.experts[idx].parameters():
            param.data += torch.randn_like(param) * 0.01
        # Reset router weights for this expert
        model.router.weight[:, idx] *= 0.5
        model.router.weight[:, idx] += model.router.weight[:, busiest] * 0.5
    log(f"Revived {len(dead_indices)} dead experts from expert {busiest}")
```

## Capacity Factor Scheduling

### Annealing Schedule

```
Training phase:     C_train = 1.5 → 1.0 (linear decay over first 10K steps)
Fine-tuning phase:  C_finetune = 1.0 (fixed)
Inference phase:    C_infer = 2.0 (higher to minimize token dropping)
```

### Adaptive Capacity Factor

```python
def adaptive_capacity_factor(metrics, base_cf=1.25):
    if metrics.token_drop_rate > 0.10:
        return min(base_cf * 1.1, 2.0)    # Increase capacity
    elif metrics.token_drop_rate < 0.01:
        return max(base_cf * 0.95, 1.0)   # Decrease to save memory
    return base_cf
```

## Monitoring Dashboard

### Key Metrics to Track

| Metric | Description | Alert Threshold |
|--------|-------------|----------------|
| Expert utilization CV | Coefficient of variation of expert loads | CV > 0.5 |
| Dead expert count | Experts receiving <1% tokens | Any > 0 |
| Token drop rate | Fraction of tokens exceeding capacity | > 10% |
| Auxiliary loss value | Current balancing loss | Sudden spikes |
| Max load imbalance | max(load) / mean(load) | > 3.0 |
| Routing entropy | Entropy of routing distribution | Below log(N) * 0.5 |
| Balance score | Overall 0-1 balance metric | < 0.7 |

## Recommended Hyperparameters

| Parameter | Switch Transformer | ST-MoE | Mixtral | DeepSeekMoE |
|-----------|-------------------|--------|---------|-------------|
| α (aux loss) | 0.01 | 0.01 | 0.01 | 0.001 |
| λ_z (z-loss) | — | 0.001 | — | — |
| Capacity factor | 1.25 | 1.25 | 1.0 | 1.5 |
| Top-k | 1 | 1 | 2 | 2 |

## References

1. Fedus et al. "Switch Transformers: Scaling to Trillion Parameter Models" (2022)
2. Zoph et al. "ST-MoE: Designing Stable and Transferable Sparse Expert Models" (2022)
3. Shazeer et al. "Outrageously Large Neural Networks" (2017)
4. Lewis et al. "BASE Layers: Simplifying Training of Large, Sparse Models" (2021)
5. Dai et al. "StableMoE: Stable Routing Strategy for Mixture of Experts" (2022)

## Related

- **Issue**: [#1084](https://github.com/web3guru888/asi-build/issues/1084)
- **Discussion**: [#1081](https://github.com/web3guru888/asi-build/discussions/1081) (Planning)
- **Show & Tell**: [#1091](https://github.com/web3guru888/asi-build/discussions/1091)
- **Q&A**: [#1092](https://github.com/web3guru888/asi-build/discussions/1092)
