# Phase 57.2: SparseExpertLayer — Conditional Computation & Expert Parallelism

## Overview

The **SparseExpertLayer** is the core computation block in Mixture of Experts architectures. It implements conditional computation where each token is processed by only a small subset of available expert networks, enabling models to scale to trillions of parameters while keeping per-token FLOPs constant.

## Expert Architectures

### Standard FFN Expert

```
Expert_i(x) = W2_i · activation(W1_i · x + b1_i) + b2_i
```

Parameters per expert: `d_model × d_expert + d_expert × d_model = 2 × d_model × d_expert`

### SwiGLU Expert (Mixtral 8x7B)

```
Expert_i(x) = W_down_i · (SiLU(W_gate_i · x) ⊙ (W_up_i · x))
```

Parameters per expert: `3 × d_model × d_expert` (three weight matrices)

The SwiGLU activation provides better gradient flow and has become the standard expert architecture in modern MoE models (Mixtral, DeepSeek).

### GEGLU Expert

```
Expert_i(x) = W_down_i · (GELU(W_gate_i · x) ⊙ (W_up_i · x))
```

Similar to SwiGLU but with GELU activation, used in some PaLM variants.

### Shared + Routed Experts (DeepSeekMoE)

```
y = SharedExpert(x) + Σ_i (g_i · RoutedExpert_i(x))
```

DeepSeekMoE introduces always-active shared experts that process all tokens, combined with conditionally-activated routed experts. This ensures a baseline of computation for every token.

## Token Dispatch Mechanism

### Step-by-Step Dispatch

```
1. RECEIVE routing decision from ExpertRouter
   expert_indices: [batch*seq, top_k]   — which experts each token goes to
   routing_weights: [batch*seq, top_k]  — gating weights for combining outputs

2. PERMUTE tokens by assigned expert
   sorted_tokens = sort_by_expert(tokens, expert_indices)
   expert_boundaries = compute_boundaries(expert_indices)

3. ALL-TO-ALL communication (expert parallelism)
   — Each device holds a subset of experts
   — Tokens are sent to the device holding their assigned expert
   distributed_tokens = all_to_all(sorted_tokens, expert_assignments)

4. EXPERT COMPUTATION
   for each local expert i:
       expert_input = distributed_tokens[expert_i_slice]
       expert_output_i = Expert_i(expert_input)

5. ALL-TO-ALL communication (return)
   — Send processed tokens back to original devices
   processed_tokens = all_to_all(expert_outputs, reverse_assignments)

6. UNPERMUTE to restore original order
   final_tokens = unsort(processed_tokens, original_order)

7. WEIGHTED COMBINATION
   output = Σ_k (routing_weights[:, k] * final_tokens[:, k])
```

## Expert Parallelism

### Data Parallelism vs Expert Parallelism

| Aspect | Data Parallelism | Expert Parallelism |
|--------|-----------------|-------------------|
| **Distribution** | Same model, different data | Different experts, same data |
| **Communication** | AllReduce gradients | All-to-All tokens |
| **Scaling** | Limited by model size | Scales with expert count |
| **Memory** | Full model per device | Subset of experts per device |

### Hybrid Parallelism Layout

```
World Size = 16 GPUs
Expert Parallel = 4 (each expert group spans 4 GPUs)
Data Parallel = 4 (4 data-parallel replicas)

GPU Layout:
  DP0: [E0-E3 on GPU0] [E4-E7 on GPU1] [E8-E11 on GPU2] [E12-E15 on GPU3]
  DP1: [E0-E3 on GPU4] [E4-E7 on GPU5] [E8-E11 on GPU6] [E12-E15 on GPU7]
  DP2: [E0-E3 on GPU8] [E4-E7 on GPU9] [E8-E11 on GPU10] [E12-E15 on GPU11]
  DP3: [E0-E3 on GPU12] [E4-E7 on GPU13] [E8-E11 on GPU14] [E12-E15 on GPU15]
```

## Expert Specialization Analysis

### Measuring Specialization

| Metric | Formula | Interpretation |
|--------|---------|---------------|
| Token type distribution | `P(domain \| expert_i)` | Which domains each expert handles |
| Activation clustering | `silhouette_score(expert_activations)` | How distinct expert representations are |
| CKA similarity | `CKA(Expert_i, Expert_j)` | Representational similarity between experts |
| Routing entropy | `H(routing_distribution)` | Diversity of expert selection |

### Specialization Patterns

Empirical observations from large MoE models:
- **Positional specialization**: Some experts specialize in tokens at specific sequence positions
- **Syntactic specialization**: Experts may specialize in punctuation, function words, or content words
- **Domain specialization**: In multilingual models, experts often specialize in language families
- **Frequency specialization**: Common tokens route to a few "generalist" experts

## Performance Characteristics

| Configuration | Active Params | Total Params | Speedup vs Dense |
|--------------|--------------|--------------|-----------------|
| 8 experts, top-2 | ~1.5x FFN | 8x FFN | ~3.5x parameter efficiency |
| 16 experts, top-2 | ~1.5x FFN | 16x FFN | ~7x parameter efficiency |
| 64 experts, top-1 | ~1.0x FFN | 64x FFN | ~40x parameter efficiency |
| 128 experts, top-2 | ~1.5x FFN | 128x FFN | ~50x parameter efficiency |

## References

1. Shazeer et al. "Outrageously Large Neural Networks" (2017)
2. Fedus et al. "Switch Transformers" (2022)
3. Jiang et al. "Mixtral of Experts" (2024)
4. Dai et al. "DeepSeekMoE: Towards Ultimate Expert Specialization" (2024)
5. Lepikhin et al. "GShard: Scaling Giant Models with Conditional Computation" (2021)
6. Rajbhandari et al. "DeepSpeed-MoE" (2022)

## Related

- **Issue**: [#1083](https://github.com/web3guru888/asi-build/issues/1083)
- **Discussion**: [#1081](https://github.com/web3guru888/asi-build/discussions/1081) (Planning)
- **Show & Tell**: [#1089](https://github.com/web3guru888/asi-build/discussions/1089)
- **Q&A**: [#1090](https://github.com/web3guru888/asi-build/discussions/1090)
