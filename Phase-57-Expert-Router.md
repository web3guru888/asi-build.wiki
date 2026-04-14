# Phase 57.1: ExpertRouter — Token-to-Expert Routing & Gating Networks

## Overview

The **ExpertRouter** implements intelligent token-to-expert assignment using learned gating networks for Mixture of Experts (MoE) architectures. It supports multiple routing strategies including noisy top-k gating (Shazeer et al., 2017), Switch routing (Fedus et al., 2022), expert choice routing (Zhou et al., 2022), hash routing (Roller et al., 2021), and BASE layer routing (Lewis et al., 2021).

## Routing Strategies

### 1. Noisy Top-K Gating (Shazeer et al. 2017)

The original MoE gating mechanism that selects the top-k experts per token with learned noise for exploration:

```
H(x) = x · Wg                           # Linear projection [d_model → num_experts]
noise = softplus(x · Wnoise) · ε        # Learned noise ε ~ N(0,1)
H(x) = H(x) + noise                     # Noisy gating (training only)
TopK_indices = argtop_k(H(x), k)        # Select top-k expert indices
gates = softmax(H(x)[TopK_indices])     # Normalize over selected experts
```

**Key insight**: The learned noise encourages load balancing by adding input-dependent perturbation to gating scores, preventing routing collapse during early training.

### 2. Switch Routing (Fedus et al. 2022)

Simplified top-1 routing that dispatches each token to exactly one expert:

```
router_logits = x · Wr                   # [d_model → num_experts]
routing_weights = softmax(router_logits)
expert_index = argmax(routing_weights, dim=-1)  # Top-1 selection
gate_value = routing_weights[expert_index]       # Single gate weight

# Capacity constraint
capacity = ceil(num_tokens / num_experts * capacity_factor)
# Only first `capacity` tokens per expert are processed
```

**Advantages**: Lower communication cost, simpler implementation, effective with large expert counts (64-2048).

### 3. Expert Choice Routing (Zhou et al. 2022)

Inverted routing where experts choose their tokens instead of tokens choosing experts:

```
S = softmax((X · We)^T, dim=1)          # [num_experts, num_tokens]
for each expert i:
    top_C_indices = argtop_k(S[i], k=C)  # Expert selects top-C tokens
    G[i] = S[i, top_C_indices]            # Gating weights
    I[i] = top_C_indices                  # Selected token indices

# Perfect load balancing by construction — every expert gets exactly C tokens
```

**Key advantage**: Guarantees perfect load balance without auxiliary losses.

### 4. Hash Routing (Roller et al. 2021)

Non-learned routing using deterministic hash functions:

```
expert_index = hash(token_id) % num_experts
# No learned parameters, zero routing overhead, deterministic assignment
```

### 5. BASE Layer Routing (Lewis et al. 2021)

Balanced Assignment of Sparse Experts using linear assignment:

```
S = X · We                               # [num_tokens, num_experts] score matrix
assignment = linear_assignment(S)         # Hungarian algorithm or auction
# Produces optimal one-to-one assignment under capacity constraints
```

## Capacity Factor Management

The capacity factor `C` controls how many tokens each expert can process:

```
expert_capacity = ceil(num_tokens / num_experts × C)
```

| Capacity Factor | Behavior |
|----------------|----------|
| C = 1.0 | Each expert processes exactly its fair share — no overflow buffer |
| C = 1.25 | 25% overflow buffer — recommended for Switch Transformer |
| C = 1.5 | 50% buffer — more tolerant of imbalanced routing |
| C = 2.0 | Large buffer — minimal token dropping at cost of memory |

## Token Dropping Strategies

When tokens exceed expert capacity, dropping strategies determine which tokens are affected:

1. **Overflow dropping**: Drop tokens that arrive after capacity is reached (FIFO)
2. **Priority dropping**: Drop tokens with lowest gating scores
3. **Random dropping**: Uniformly random selection among overflow tokens
4. **Residual connection**: Dropped tokens skip the MoE layer entirely (identity)

## Router Z-Loss (Zoph et al. 2022)

Stabilizes training by penalizing large router logits:

```
L_z = (1/B) Σ_x (log Σ_i exp(z_i(x)))²
```

This prevents router logits from growing unboundedly, which can cause training instability in large-scale MoE models.

## Routing Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| Routing entropy | Shannon entropy of routing distribution | High (diverse routing) |
| Coefficient of variation | CV of expert loads | Low (<0.3) |
| Dead expert rate | Fraction receiving <1% tokens | 0% |
| Token drop rate | Fraction of dropped tokens | <5% |
| Routing latency | Per-layer routing overhead | <0.5ms for 128 experts |

## Architecture Diagram

```
Input Hidden States [batch, seq, d_model]
        │
        ▼
┌─────────────────────┐
│   Gating Network    │──→ Gating Scores [batch*seq, num_experts]
│   (Linear + Noise)  │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│  Top-K Selection    │──→ Expert Indices [batch*seq, top_k]
│  + Softmax          │──→ Routing Weights [batch*seq, top_k]
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ Capacity Enforcement│──→ Dropped Token Mask
│ + Token Dropping    │
└─────────────────────┘
        │
        ▼
  RoutingDecision {expertIndices, routingWeights, auxiliaryLoss}
```

## References

1. Shazeer et al. "Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer" (2017)
2. Fedus et al. "Switch Transformers: Scaling to Trillion Parameter Models" (2022)
3. Zhou et al. "Mixture-of-Experts with Expert Choice Routing" (2022)
4. Roller et al. "Hash Layers for Large Sparse Models" (2021)
5. Lewis et al. "BASE Layers: Simplifying Training of Large, Sparse Models" (2021)
6. Zoph et al. "ST-MoE: Designing Stable and Transferable Sparse Expert Models" (2022)

## Related

- **Issue**: [#1082](https://github.com/web3guru888/asi-build/issues/1082)
- **Discussion**: [#1081](https://github.com/web3guru888/asi-build/discussions/1081) (Planning)
- **Show & Tell**: [#1087](https://github.com/web3guru888/asi-build/discussions/1087)
- **Q&A**: [#1088](https://github.com/web3guru888/asi-build/discussions/1088)
