# Phase 57.5: MoEOrchestrator — End-to-End MoE Pipeline & Scaling Orchestration

## Overview

The **MoEOrchestrator** coordinates the entire Mixture of Experts lifecycle — from architecture design and model construction, through distributed training with expert parallelism, to optimized inference deployment. It integrates all Phase 57 components (ExpertRouter, SparseExpertLayer, LoadBalancer, ExpertMerger) into a unified pipeline for building and deploying scalable sparse models.

## Architecture Design

### MoE Layer Placement Strategies

| Strategy | Description | Example |
|----------|-------------|---------|
| **Every layer** | All FFN layers replaced with MoE | Mixtral 8x7B |
| **Every other** | Alternating dense/MoE layers | Switch Transformer |
| **Every 4th** | Sparse placement for efficiency | GShard |
| **Top layers only** | MoE only in upper layers | Some research models |
| **Learned placement** | NAS-based layer selection | ST-MoE experiments |

### Configuration Templates

#### Mixtral-Style (8x7B)
```typescript
{
  numLayers: 32,
  moeLayerFrequency: 1,        // Every layer is MoE
  numExperts: 8,
  expertDim: 14336,
  topK: 2,
  sharedExperts: 0,
  expertType: 'swiglu',
  routerType: 'topk'
}
// Total params: ~46.7B, Active params: ~12.9B per token
```

#### Switch-Style (Large Scale)
```typescript
{
  numLayers: 24,
  moeLayerFrequency: 2,        // Every other layer
  numExperts: 128,
  expertDim: 4096,
  topK: 1,
  sharedExperts: 0,
  expertType: 'ffn',
  routerType: 'switch'
}
// Total params: ~1.6T, Active params: ~3.5B per token
```

#### DeepSeekMoE-Style (Fine-Grained)
```typescript
{
  numLayers: 28,
  moeLayerFrequency: 1,
  numExperts: 64,
  expertDim: 1408,              // Smaller experts, more of them
  topK: 6,                      // Higher top-k for fine-grained routing
  sharedExperts: 2,             // Always-active shared experts
  expertType: 'swiglu',
  routerType: 'topk'
}
// Total params: ~145B, Active params: ~22B per token
```

## Dense-to-MoE Conversion (Upcycling)

Convert a pre-trained dense model to MoE by replicating FFN layers:

```python
def convert_dense_to_moe(dense_model, num_experts, moe_layers):
    moe_model = copy(dense_model)
    for layer_idx in moe_layers:
        ffn = dense_model.layers[layer_idx].ffn
        
        # Create experts by copying the dense FFN
        experts = []
        for i in range(num_experts):
            expert = deepcopy(ffn)
            # Add small perturbation for differentiation
            for param in expert.parameters():
                param.data += torch.randn_like(param) * 0.01
            experts.append(expert)
        
        # Initialize router
        router = nn.Linear(d_model, num_experts, bias=False)
        nn.init.kaiming_uniform_(router.weight)
        
        # Replace FFN with MoE layer
        moe_model.layers[layer_idx].ffn = MoELayer(
            router=router,
            experts=experts,
            top_k=2
        )
    return moe_model
```

**Key insight**: Upcycling preserves the dense model's knowledge while adding expert capacity. The router starts near-uniform, gradually specializing experts during continued training.

## Training Pipeline

### Phase 1: Router Warmup (Steps 0 — 1K)

```python
# Lower learning rate for router, freeze experts initially
optimizer_groups = [
    {'params': router_params, 'lr': base_lr * 0.1},
    {'params': expert_params, 'lr': 0.0},  # Frozen
    {'params': other_params, 'lr': base_lr}
]
# Higher auxiliary loss weight during warmup
aux_loss_weight = 0.1  # 10x normal to establish balanced routing
```

### Phase 2: Main Training (Steps 1K — N)

```python
# Full training with standard hyperparameters
optimizer_groups = [
    {'params': router_params, 'lr': base_lr},
    {'params': expert_params, 'lr': base_lr},
    {'params': other_params, 'lr': base_lr}
]
aux_loss_weight = 0.01  # Standard balancing weight
z_loss_weight = 0.001   # Router z-loss

# Training loop
for batch in data_loader:
    outputs, routing_info = model(batch)
    main_loss = compute_loss(outputs, batch.labels)
    aux_loss = load_balancer.compute_auxiliary_loss(routing_info)
    z_loss = load_balancer.compute_z_loss(routing_info)
    
    total_loss = main_loss + aux_loss_weight * aux_loss + z_loss_weight * z_loss
    total_loss.backward()
    
    # Monitor training health
    if step % 100 == 0:
        health = monitor_training_health(model, routing_info)
        if health.dead_experts > 0:
            revive_dead_experts(model, health.dead_expert_indices)
```

### Expert Parallelism Setup

```python
def setup_expert_parallelism(model, world_size, ep_size, dp_size):
    assert world_size == ep_size * dp_size
    
    # Create process groups
    ep_groups = []  # Expert parallel groups
    dp_groups = []  # Data parallel groups
    
    for dp_rank in range(dp_size):
        ep_ranks = list(range(dp_rank * ep_size, (dp_rank + 1) * ep_size))
        ep_groups.append(dist.new_group(ep_ranks))
    
    for ep_rank in range(ep_size):
        dp_ranks = list(range(ep_rank, world_size, ep_size))
        dp_groups.append(dist.new_group(dp_ranks))
    
    # Distribute experts across EP group
    local_experts = model.num_experts // ep_size
    model.configure_local_experts(
        start_idx=rank_in_ep * local_experts,
        count=local_experts
    )
    
    return ep_groups, dp_groups
```

## Inference Optimization

### Expert Caching

```python
class ExpertCache:
    def __init__(self, max_gpu_experts, total_experts, offload_device='cpu'):
        self.gpu_cache = LRUCache(max_gpu_experts)
        self.cpu_store = {}
        self.prefetch_queue = []
    
    def get_expert(self, expert_idx):
        if expert_idx in self.gpu_cache:
            return self.gpu_cache[expert_idx]  # GPU hit
        else:
            # Load from CPU/NVMe
            expert = self.cpu_store[expert_idx].to('cuda')
            evicted = self.gpu_cache.put(expert_idx, expert)
            if evicted:
                self.cpu_store[evicted[0]] = evicted[1].to('cpu')
            return expert
    
    def prefetch(self, likely_experts):
        """Pre-load experts based on routing prediction"""
        for idx in likely_experts:
            if idx not in self.gpu_cache:
                self.prefetch_queue.append(idx)
```

### Speculative Expert Loading

```python
def speculative_preload(model, context_tokens, cache):
    """Pre-load experts likely needed for next token generation"""
    # Run router on current context to predict next routing
    with torch.no_grad():
        hidden = model.get_hidden_states(context_tokens)
        for layer in model.moe_layers:
            router_logits = layer.router(hidden[-1])
            top_experts = router_logits.topk(k=4).indices.unique()
            cache.prefetch(top_experts.tolist())
```

### Expert Quantization for Inference

| Quantization | Memory Reduction | Quality Impact | Speed Impact |
|-------------|-----------------|----------------|-------------|
| FP32 → FP16 | 2x | Negligible | 1.5-2x faster |
| FP16 → INT8 | 2x | <0.5% loss | 1.5-2x faster |
| FP16 → INT4 | 4x | 1-3% loss | 2-3x faster |
| FP16 → FP8 | 2x | <0.3% loss | 1.5-2x faster |

## Scaling Laws for MoE (Clark et al. 2022)

### Unified Scaling Law

```
L(N, E, D) = a · N^(-α) + b · E^(-β) + c · D^(-γ) + L_∞

where:
  N = active parameters per token (non-embedding)
  E = number of experts
  D = training tokens
  α ≈ 0.35 (parameter scaling exponent)
  β ≈ 0.07 (expert scaling exponent — diminishing returns)
  γ ≈ 0.40 (data scaling exponent)
  L_∞ = irreducible loss
```

### Key Scaling Insights

1. **Expert scaling has diminishing returns**: β << α, meaning doubling experts helps less than doubling active parameters
2. **MoE is most efficient in the "parameter rich, compute poor" regime**
3. **Optimal expert count depends on compute budget**: More experts are beneficial when compute budget allows training on sufficient data
4. **8-64 experts is the sweet spot** for most practical applications

### Architecture Search Under Budget

```python
def find_optimal_architecture(compute_budget_flops, training_tokens):
    best_config = None
    best_loss = float('inf')
    
    for num_experts in [8, 16, 32, 64, 128]:
        for active_params in [1e9, 3e9, 7e9, 13e9, 30e9]:
            estimated_loss = scaling_law(active_params, num_experts, training_tokens)
            estimated_flops = compute_flops(active_params, training_tokens)
            
            if estimated_flops <= compute_budget_flops and estimated_loss < best_loss:
                best_loss = estimated_loss
                best_config = (active_params, num_experts)
    
    return best_config
```

## Full Pipeline

```
┌──────────────────────────────────────────────────────────┐
│                  MoEOrchestrator Pipeline                 │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────┐    ┌─────────────┐    ┌──────────────┐ │
│  │  Scaling Law │───→│ Architecture│───→│    Model      │ │
│  │  Analysis    │    │   Design    │    │ Construction  │ │
│  └─────────────┘    └─────────────┘    └──────────────┘ │
│                                              │            │
│                                              ▼            │
│  ┌─────────────┐    ┌─────────────┐    ┌──────────────┐ │
│  │   Training   │◀──│    Load     │◀──│   Expert      │ │
│  │   Health     │   │  Balancer   │    │  Parallelism  │ │
│  │   Monitor    │   └─────────────┘    │    Setup      │ │
│  └─────────────┘         │             └──────────────┘ │
│         │                ▼                               │
│         │         ┌─────────────┐                        │
│         └────────→│   Trained   │                        │
│                   │  MoE Model  │                        │
│                   └─────────────┘                        │
│                          │                               │
│                          ▼                               │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐    │
│  │   Expert    │  │   Expert    │  │    Expert     │    │
│  │   Pruning   │─→│   Merging   │─→│ Quantization  │    │
│  └─────────────┘  └─────────────┘  └──────────────┘    │
│                                           │              │
│                                           ▼              │
│                   ┌──────────────────────────────┐       │
│                   │  Deployment Bundle            │       │
│                   │  • Expert cache config        │       │
│                   │  • Offloading strategy         │       │
│                   │  • Optimized router            │       │
│                   │  • Quantized experts           │       │
│                   └──────────────────────────────┘       │
└──────────────────────────────────────────────────────────┘
```

## Reference Implementations

| System | Experts | Top-K | Active Params | Total Params | Notes |
|--------|---------|-------|---------------|-------------|-------|
| Switch-Base | 128 | 1 | 0.4B | 7.4B | Every-other-layer MoE |
| Switch-Large | 128 | 1 | 1.1B | 26B | Every-other-layer MoE |
| GShard | 2048 | 2 | 2.3B | 600B | Encoder-decoder |
| Mixtral 8x7B | 8 | 2 | 12.9B | 46.7B | Every-layer SwiGLU MoE |
| DeepSeekMoE | 64 | 6+2shared | 22B | 145B | Fine-grained + shared |
| Mixtral 8x22B | 8 | 2 | 39B | 141B | Scaled Mixtral |
| DBRX | 16 | 4 | 36B | 132B | Fine-grained MoE |

## References

1. Shazeer et al. "Outrageously Large Neural Networks" (2017)
2. Fedus et al. "Switch Transformers" (2022)
3. Lepikhin et al. "GShard" (2021)
4. Jiang et al. "Mixtral of Experts" (2024)
5. Clark et al. "Unified Scaling Laws for Routed Language Models" (2022)
6. Rajbhandari et al. "DeepSpeed-MoE" (2022)
7. Zoph et al. "ST-MoE: Designing Stable and Transferable Sparse Expert Models" (2022)
8. Dai et al. "DeepSeekMoE: Towards Ultimate Expert Specialization" (2024)
9. Zhou et al. "MoE-Mamba: Efficient Selective State Space Models with Mixture of Experts" (2024)

## Related

- **Issue**: [#1086](https://github.com/web3guru888/asi-build/issues/1086)
- **Discussion**: [#1081](https://github.com/web3guru888/asi-build/discussions/1081) (Planning)
- **Show & Tell**: [#1095](https://github.com/web3guru888/asi-build/discussions/1095)
- **Q&A**: [#1096](https://github.com/web3guru888/asi-build/discussions/1096)
