# Phase 57.4: ExpertMerger — Expert Pruning, Consolidation & MoE-to-Dense Distillation

## Overview

The **ExpertMerger** handles post-training optimization of MoE models through expert pruning, knowledge consolidation, MoE-to-dense distillation, and dynamic expert count adjustment. These techniques are essential for deploying MoE models efficiently in production environments where full expert parallelism may be unavailable.

## Expert Pruning

### Utilization-Based Pruning

Remove experts that receive the fewest tokens:

```python
def prune_by_utilization(model, eval_data, target_count):
    # 1. Collect routing statistics
    utilization = collect_utilization(model, eval_data)  # [num_experts]
    
    # 2. Rank by utilization
    ranked = argsort(utilization, descending=True)
    keep = ranked[:target_count]
    remove = ranked[target_count:]
    
    # 3. Remove experts and update router
    pruned_model = remove_experts(model, remove)
    pruned_model.router = resize_router(model.router, keep)
    
    # 4. Fine-tune (critical for recovering performance)
    fine_tune(pruned_model, data, steps=1000)
    return pruned_model
```

### Importance-Based Pruning

Evaluate each expert's contribution to model performance:

```python
def compute_expert_importance(model, eval_data):
    base_loss = evaluate(model, eval_data)
    importance = []
    for i in range(model.num_experts):
        # Zero out expert i's contribution
        model_without_i = mask_expert(model, expert_index=i)
        loss_without_i = evaluate(model_without_i, eval_data)
        importance.append(loss_without_i - base_loss)  # Higher = more important
    return importance
```

### Sensitivity-Based Pruning

Compute second-order sensitivity (Fisher information) for each expert:

```
Importance_i = Σ_x (∂L/∂θ_i)² · |tokens_routed_to_i|
```

## Expert Merging

### Weighted Average Merging

Merge two similar experts into one:

```python
def merge_experts(expert_a, expert_b, weight_a=0.5):
    merged = copy(expert_a)
    for (name, param_a), (_, param_b) in zip(
        expert_a.named_parameters(), expert_b.named_parameters()
    ):
        merged_param = weight_a * param_a + (1 - weight_a) * param_b
        merged.state_dict()[name].copy_(merged_param)
    return merged
```

### Spectral Expert Merging

Use spectral clustering to find natural expert groups:

```python
def spectral_merge(experts, target_count):
    # 1. Build similarity matrix
    sim_matrix = compute_pairwise_cka(experts)  # [N, N]
    
    # 2. Spectral clustering
    clusters = spectral_clustering(sim_matrix, n_clusters=target_count)
    
    # 3. Merge within clusters
    merged = []
    for cluster_id in range(target_count):
        cluster_experts = [e for e, c in zip(experts, clusters) if c == cluster_id]
        importances = [compute_importance(e) for e in cluster_experts]
        weights = softmax(importances)
        merged.append(weighted_merge(cluster_experts, weights))
    return merged
```

### Expert Similarity Metrics

| Metric | Formula | Use Case |
|--------|---------|----------|
| Cosine similarity | `cos(flatten(W_i), flatten(W_j))` | Quick weight-space comparison |
| CKA (Centered Kernel Alignment) | `HSIC(K_i, K_j) / sqrt(HSIC(K_i, K_i) · HSIC(K_j, K_j))` | Representation similarity |
| Routing overlap | `\|tokens_i ∩ tokens_j\| / \|tokens_i ∪ tokens_j\|` | Functional similarity |
| Mutual information | `I(Expert_i; Expert_j)` | Statistical dependence |

## MoE-to-Dense Distillation

### Standard Distillation

```
L_distill = α · KL(softmax(y_s/τ) ‖ softmax(y_t/τ)) · τ² + (1-α) · L_CE(y_s, y_true)

where:
  y_s = student (dense) logits
  y_t = teacher (MoE) logits
  τ = temperature (typically 2-4)
  α = distillation weight (typically 0.5-0.9)
```

### Routing-Aware Distillation

Transfer routing knowledge to help the dense student:

```
L_total = L_logit + β · L_routing + γ · L_feature

L_routing = KL(student_capacity_allocation ‖ teacher_routing_distribution)
# Teaches the dense student to allocate different internal capacity
# to different input types, mimicking the MoE's expert specialization

L_feature = Σ_l MSE(h_s^l, project(h_t^l))
# Feature matching at intermediate layers
```

### Progressive Distillation

Gradually reduce expert count before final dense distillation:

```
Stage 1: 64 experts → 32 experts (merge similar)
Stage 2: 32 experts → 16 experts (merge + prune)
Stage 3: 16 experts → 8 experts (merge + fine-tune)
Stage 4: 8 experts → 1 dense (final distillation)
```

Each stage includes fine-tuning to recover performance.

## Dynamic Expert Count

### Expert Growing

Add new experts when existing ones are overloaded:

```python
def grow_experts(model, num_new):
    for _ in range(num_new):
        # Clone busiest expert with noise
        busiest = argmax(model.expert_utilization)
        new_expert = deepcopy(model.experts[busiest])
        for p in new_expert.parameters():
            p.data += torch.randn_like(p) * 0.01
        model.experts.append(new_expert)
    # Expand router output dimension
    model.router = expand_router(model.router, num_new)
```

### Expert Splitting

Split one overloaded expert into two specialized ones:

```python
def split_expert(model, expert_idx):
    expert = model.experts[expert_idx]
    # Create two copies with perturbation
    expert_a = deepcopy(expert)
    expert_b = deepcopy(expert)
    for p_a, p_b in zip(expert_a.parameters(), expert_b.parameters()):
        noise = torch.randn_like(p_a) * 0.01
        p_a.data += noise
        p_b.data -= noise
    # Replace original with two new experts
    model.experts[expert_idx] = expert_a
    model.experts.append(expert_b)
```

## Deployment Optimization Pipeline

```
Input: Trained MoE model (e.g., 64 experts, 100B params)
  │
  ├── 1. Analyze expert utilization & similarity
  │     └── Generate redundancy report
  │
  ├── 2. Prune unused experts (< 1% utilization)
  │     └── 64 → 48 experts
  │
  ├── 3. Merge similar experts (CKA > 0.9)
  │     └── 48 → 32 experts
  │
  ├── 4. Quantize remaining experts (INT8/INT4)
  │     └── 2x-4x memory reduction per expert
  │
  ├── 5. Optional: Distill to dense model
  │     └── 32 experts → 1 dense (13B active params)
  │
  └── Output: Optimized model for target hardware
```

## References

1. Shazeer et al. "Outrageously Large Neural Networks" (2017)
2. Fedus et al. "Switch Transformers" (2022) — Section on expert pruning
3. Jiang et al. "Mixtral of Experts" (2024)
4. Hinton et al. "Distilling the Knowledge in a Neural Network" (2015)
5. Kornblith et al. "Similarity of Neural Network Representations" (2019) — CKA

## Related

- **Issue**: [#1085](https://github.com/web3guru888/asi-build/issues/1085)
- **Discussion**: [#1081](https://github.com/web3guru888/asi-build/discussions/1081) (Planning)
- **Show & Tell**: [#1093](https://github.com/web3guru888/asi-build/discussions/1093)
- **Q&A**: [#1094](https://github.com/web3guru888/asi-build/discussions/1094)
